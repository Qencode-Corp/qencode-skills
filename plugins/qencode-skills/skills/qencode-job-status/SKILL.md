---
name: qencode-job-status
description: Use when the user wants to check, poll, or wait for a Qencode transcoding job — phrases like "check the status of token X", "is the job done?", "wait for the encode to finish", "poll until ready", "what's the progress?". Queries `POST /v1/status` (or the equivalent MCP tool) once or in a loop until terminal. Summarizes percent done, output URLs, errors, and warnings.
version: 0.1.0
---

# qencode-job-status

You fetch the status of a Qencode transcoding job and summarize it cleanly. You can do this once (snapshot) or in a loop until the job reaches a terminal state.

## Inputs

You need a `task_token` — usually from `qencode-transcode`'s submit response. If the user only has a `status_url`, the token is the last path segment in some cases, but it's safer to ask them for the token explicitly.

Decide the mode based on what the user asked for:

| Phrase | Mode |
|---|---|
| "what's the status of X?", "is it done?", "snapshot" | **once** — one status call, report and stop |
| "wait until it's done", "poll until ready", "let me know when it finishes" | **wait** — loop until terminal or timeout |

If unclear, default to **once** and tell the user how to switch to wait.

## Two execution paths

1. **MCP path (preferred).** If the `qencode` MCP server is connected:
   - One-shot snapshot: `mcp__plugin_qencode-skills_qencode__get_job_status` with `task_token`. It returns the status dict directly.
   - Wait until terminal: the server has no waiting tool. Call `get_job_status`, pause (5s, 15s, 30s, then 60s between calls, for example with `sleep` in the shell), and call it again until the status is terminal or 10 minutes have passed.

   The plugin's own server names its tools `mcp__plugin_qencode-skills_qencode__<tool>`. The same tools can carry another prefix, for example `mcp__qencode__*` when the user added the server by hand, or a connector's own prefix. Match on the end of the name, not the prefix.

2. **HTTP fallback.** If no MCP server is connected, use `${CLAUDE_PLUGIN_ROOT}/scripts/http_fallback.py`. Needs `QENCODE_API_KEY`:

   ```bash
   # one-shot
   QENCODE_API_KEY=$QENCODE_API_KEY python3 ${CLAUDE_PLUGIN_ROOT}/scripts/http_fallback.py status <token>

   # wait until terminal (exponential backoff 5s → 60s, capped at --timeout)
   QENCODE_API_KEY=$QENCODE_API_KEY python3 ${CLAUDE_PLUGIN_ROOT}/scripts/http_fallback.py wait <token> --timeout 600
   ```

   Both print the same JSON shape as the MCP tool.

## Workflow

1. **Pick the path.** MCP if a tool whose name ends in `get_job_status` is available, normally `mcp__plugin_qencode-skills_qencode__get_job_status`. If tools are loaded on demand in this session, search for `get_job_status` before you decide it's missing. If the `qencode` server is listed but needs sign-in, ask the user to sign in (`/mcp`, then the `qencode` server, then Authenticate). Otherwise HTTP fallback. One short line to tell the user which.

2. **Run the call.** In wait mode, surface a short note when starting ("polling every 5–60s, up to 10 minutes…") so the user understands there will be a delay. Don't print intermediate state — only the final summary.

3. **Parse the response.** Expected fields (see `${CLAUDE_PLUGIN_ROOT}/assets/schema-digest.md` for the full status object):
   - `status` — one of `queued`, `started`, `processing`, `completed`, `error`, `failed`, etc. Terminal: `completed`, `error`, `failed`.
   - `percent` — overall completion (0–100).
   - `status_url` — the master endpoint for follow-up polls.
   - `videos[]`, `audios[]`, `images[]`, `texts[]` — output objects (URL, format, size, duration). Each typically has its own `status` and `percent` for ABR ladders.
   - `error`, `error_description` — populated if the job failed.
   - `warnings[]` — soft warnings (e.g. source had unusual metadata).

4. **Summarize.** Match this format:

   **In progress (snapshot mode):**

   > ⏳ `<status>` — <percent>% complete
   >
   > Outputs in progress: <count and short list>
   > Started: <start_time if present, else "—">

   **Completed:**

   > ✅ Completed.
   >
   > Outputs:
   > - <url> · <output type / resolution> · <duration> · <size>
   > - …
   >
   > Warnings: <list any non-empty warnings, else omit this line>

   **Failed:**

   > ❌ Failed: error code <N> — <error_description>
   >
   > <Suggested next step: invoke `qencode-troubleshoot` with the error code (M4), or paste the relevant `assets/error-codes.md` entry inline if there is one>

5. **Don't paste the full raw status JSON** unless the user asks ("show me the full response") — it's noisy. The summary is the value-add.

## Notes on polling cadence

The public `/v1/status` endpoint is rate-limited per project. The HTTP `wait` subcommand backs off by itself (5s, growing to a 60s cap). On the MCP path, keep to the pauses above. Don't poll faster than every 5 seconds; you'll get throttled.

For very long jobs (4K, multi-hour content), raise the limit (`--timeout` on the HTTP path) to e.g. 3600 (one hour) and warn the user that you will be waiting that long. Better yet: do a snapshot first, eyeball the `percent`, and pick a timeout based on the remaining work.

## Cross-references

- `${CLAUDE_PLUGIN_ROOT}/skills/qencode-transcode/SKILL.md` — got here from there typically
- `${CLAUDE_PLUGIN_ROOT}/scripts/http_fallback.py` — raw-HTTP path (`status` / `wait` subcommands)
- `${CLAUDE_PLUGIN_ROOT}/assets/gotchas.md` — `status_url` master-endpoint nuance, polling cadence
- `${CLAUDE_PLUGIN_ROOT}/assets/error-codes.md` — error code → fix
- `${CLAUDE_PLUGIN_ROOT}/assets/schema-digest.md` — full `status` response shape under `status.returns.status`
