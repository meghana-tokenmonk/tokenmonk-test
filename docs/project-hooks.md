# Project hooks

How [`.cursor/hooks.json`](../.cursor/hooks.json) is wired, what it covers, and how to operate it.

## Architecture

```text
Cursor agent event
        │
        ▼
.cursor/hooks.json  (project hooks, schema version 1)
        │  timeout: 10s, type: command
        ▼
.cursor/hooks/project-probe.sh
        │
        ├── append  → $TM_SPIKE_DIR/project-hook-fired.log
        │             (default: <repo>/.tm-spike/)
        │
        └── if probe.js exists under
            ~/.cursor/plugins/cache/meghud-tokenmonk-throwaway
              stdin → node probe.js --strategy=project-hook --source=project
            else
              stdout → {"continue":true,"permission":"allow"}
```

Cursor loads `.cursor/hooks.json` from the repo root. Cloud agents use these project hooks; they do **not** load `~/.cursor/hooks.json`.

The committed shell script exists so a missing plugin cache cannot be confused with Cursor not invoking the hook. The heartbeat is written before any `probe.js` lookup.

## Registered events

All ten entries run the same command. Every event below is supported on cloud agents ([Cursor hooks](https://cursor.com/docs/hooks)).

| Event | When it fires |
| --- | --- |
| `beforeSubmitPrompt` | After send, before the backend request |
| `preToolUse` | Before any tool runs |
| `postToolUse` | After a tool succeeds |
| `beforeShellExecution` | Before a shell command runs |
| `afterShellExecution` | After a shell command finishes |
| `beforeReadFile` | Before a file read |
| `afterFileEdit` | After a write/edit tool changes a file |
| `afterAgentThought` | After a thinking block completes |
| `afterAgentResponse` | After the assistant message completes |
| `stop` | Agent loop ends (`loop_limit: 1`) |

Cloud-supported events that are **not** registered here: `postToolUseFailure`, `subagentStart`, `subagentStop`, `preCompact`.

Events that do not run in cloud agents (and are not registered): `sessionStart`, `sessionEnd`, `beforeMCPExecution`, `afterMCPExecution`, Tab hooks (`beforeTabFileRead` / `afterTabFileEdit`), and `workspaceOpen`.

HTTP MCP tools still go through `preToolUse` / `postToolUse` (with `tool_name` like `MCP:<tool>`). Those hooks can deny the call; Cursor ignores `updated_input` and redacts `tool_output` for backend MCP servers.

## Command contract

Each hook is:

```json
{
  "type": "command",
  "timeout": 10,
  "command": ".cursor/hooks/project-probe.sh"
}
```

`stop` also sets `"loop_limit": 1`.

Verified behavior of [`project-probe.sh`](../.cursor/hooks/project-probe.sh):

- Reads hook JSON from stdin, then always exits `0`.
- Resolves the spike directory as `TM_SPIKE_DIR`, else `$CURSOR_PROJECT_DIR/.tm-spike`, else `$PWD/.tm-spike`.
- Appends one heartbeat line:

  ```text
  <ISO-8601-UTC> event=<hook_event_name|unknown> cwd=<pwd> home=<HOME> cursor_project_dir=<CURSOR_PROJECT_DIR> stdin_bytes=<n>
  ```

- Looks up the first `probe.js` under `~/.cursor/plugins/cache/meghud-tokenmonk-throwaway`.
- If that file is present, forwards the original stdin to:

  ```bash
  node <probe.js> --strategy=project-hook --source=project
  ```

- If `probe.js` is missing, or that `node` invocation fails, prints `{"continue":true,"permission":"allow"}`.
- Does not return `deny`, `continue: false`, or `followup_message`.

`.tm-spike/` is gitignored. Treat the log as local telemetry: the heartbeat stores event name and byte counts, not payload text, but stdin still flows through the process.

## Local verification

```bash
test -x .cursor/hooks/project-probe.sh || chmod +x .cursor/hooks/project-probe.sh

printf '%s' '{"hook_event_name":"preToolUse","session_id":"local-smoke"}' \
  | .cursor/hooks/project-probe.sh
```

| Check | Expected |
| --- | --- |
| stdout (no `probe.js`) | `{"continue":true,"permission":"allow"}` |
| exit code | `0` |
| heartbeat | Last line of `.tm-spike/project-hook-fired.log` has `event=preToolUse` |

To confirm Cursor (not just the smoke test) is invoking hooks, run an agent turn that reads a file or executes a shell command, then re-read the heartbeat log.

| Signal | Meaning |
| --- | --- |
| `event=beforeReadFile` or `event=beforeShellExecution` with `cursor_project_dir` set | Cursor loaded project hooks |
| `cursor_project_dir=` empty | Manual smoke test. Cursor-invoked hooks set `CURSOR_PROJECT_DIR`; the cloud-agent Shell tool does not. |
| Only a heartbeat you just created by piping JSON | Probe works; Cursor has not been observed yet |

## Cloud-agent notes

- Cloud agents run **command-based project hooks** only. User-level `~/.cursor/hooks.json` is not available.
- This repo ships only project hooks. On Enterprise plans, Cursor can also load team and enterprise dashboard hooks; those are a different source and are not configured here ([Cursor hooks](https://cursor.com/docs/hooks)).
- Hooks do not run during early read-only exploratory turns. They start once the environment is writable ([Cursor hooks](https://cursor.com/docs/hooks)).
- Cursor loads `hooks.json` at session start. Repairing invalid JSON later in the **same** session does not produce invocations. Start a new agent from a revision that already has valid JSON.
- Installed plugins are not a project-hook substitute. The cloud plugin set varies by image: `tokenmonk-capture` has been required-and-static on some Mondays and absent on others (including 2026-09-21, 2026-10-26, 2026-11-09, 2026-11-23, 2026-11-30, and 2026-12-14). Earlier "plugin absent" Mondays still had `gmail` (`static`). On 2026-11-23 the VM had **no** `~/.cursor/plugins` directory at all. On 2026-11-30 only `gmail` (`static`) returned. On 2026-12-07 `tokenmonk-capture` returned as well (`0.10.0` / `013f9a2d`, `static` plus declared skills and `hooks/hooks.json`), alongside `gmail` (`static`). On 2026-12-14 it was gone again: only `gmail` (`static`, resolved `bcb1b6a7`) under `~/.cursor/plugins/cache/cursor-public`. Project heartbeats increment in every case.
- Agent-prompt skill listings can name a TokenMonk plugin cache path even when that path is not on disk. On 2026-12-14 the prompt listed `meghud-tokenmonk-cursor-plugin/.../013f9a2d` skills after `tokenmonk-capture` left the image; `ls ~/.cursor/plugins/cache` showed only `cursor-public`. Treat that directory listing as the inventory, not the advertised skill list.
- The committed probe looks only for `meghud-tokenmonk-throwaway/**/probe.js`. A `hooks.json` under `meghud-tokenmonk-cursor-plugin` is a different load path. Cloud manifests that set `enabledCapabilities` to `["static"]` do not enable that plugin's hooks.

### Recorded measurements

| Session | Boot `hooks.json` | Project hooks fired? | Notes |
| --- | --- | --- | --- |
| [`bc-abc4fe2f`](../spike-results/cloud-agent-bc-abc4fe2f-project-hooks.json) | Invalid JSON in the snapshot (`51eec9c`) | No | Fast-forwarding to valid JSON mid-session did not recover hooks. |
| [`bc-64a8fb5c`](../spike-results/cloud-agent-bc-64a8fb5c-project-hooks.json) | Valid JSON at `65ad7bc` | Yes | Writable session; throwaway `probe.js` cache absent, so the script fail-opened. |
| [`bc-850afbde`](../spike-results/cloud-agent-bc-850afbde-project-hooks.json) | Valid JSON at `65ad7bc` | Yes | Repeat on 2026-09-14. Same fail-open path; team plugin still `static` only. |
| [`bc-74851520`](../spike-results/cloud-agent-bc-74851520-project-hooks.json) | Valid JSON at `65ad7bc` | Yes | Repeat on 2026-09-21. Throwaway cache still absent. No TokenMonk team plugin on this image (only `gmail`, `static`). |
| [`bc-095c33a4`](../spike-results/cloud-agent-bc-095c33a4-project-hooks.json) | Valid JSON at `65ad7bc` | Yes | Repeat on 2026-09-28. Throwaway cache still absent. Required team plugin `tokenmonk-capture` is back (`static` plus declared skills); plugin hook artifacts still absent. |
| [`bc-04343d8a`](../spike-results/cloud-agent-bc-04343d8a-project-hooks.json) | Valid JSON at `65ad7bc` | Yes | Repeat on 2026-10-12. Same fail-open path. Team plugin `tokenmonk-capture` still `static` plus declared skills; `gmail` also present. |
| [`bc-ae7a3f41`](../spike-results/cloud-agent-bc-ae7a3f41-project-hooks.json) | Valid JSON at `65ad7bc` | Yes | Repeat on 2026-10-19. Throwaway cache still absent. Team plugin `tokenmonk-capture` is `0.10.0` (`013f9a2d`) and ships `hooks/hooks.json`, but `enabledCapabilities` remains `["static"]` only. |
| [`bc-36f7a86b`](../spike-results/cloud-agent-bc-36f7a86b-project-hooks.json) | Valid JSON at `65ad7bc` | Yes | Repeat on 2026-10-26. Throwaway cache still absent. Team plugin `tokenmonk-capture` is **absent** again (same plugin set as 2026-09-21: `gmail` `static` only). Project heartbeats still increment. |
| [`bc-301ee371`](../spike-results/cloud-agent-bc-301ee371-project-hooks.json) | Valid JSON at `65ad7bc` | Yes | Repeat on 2026-11-02. Throwaway cache still absent. Team plugin `tokenmonk-capture` is **back** (`0.10.0` / `013f9a2d`, `static` plus declared skills and `hooks/hooks.json`) after the 2026-10-26 gap. |
| [`bc-167459d5`](../spike-results/cloud-agent-bc-167459d5-project-hooks.json) | Valid JSON at `65ad7bc` | Yes | Repeat on 2026-11-09. Throwaway cache still absent. Team plugin `tokenmonk-capture` is **absent** again (same plugin set as 2026-09-21 and 2026-10-26: `gmail` `static` only) after the 2026-11-02 return. |
| [`bc-9ad65c7b`](../spike-results/cloud-agent-bc-9ad65c7b-project-hooks.json) | Valid JSON at `65ad7bc` | Yes | Repeat on 2026-11-16. Throwaway cache still absent. Team plugin `tokenmonk-capture` is **back** (`0.10.0` / `013f9a2d`, `static` plus declared skills and `hooks/hooks.json`) after the 2026-11-09 gap. |
| [`bc-b8b03705`](../spike-results/cloud-agent-bc-b8b03705-project-hooks.json) | Valid JSON at `65ad7bc` | Yes | Repeat on 2026-11-23. Throwaway cache still absent. `~/.cursor/plugins` is **missing entirely** (no `gmail`, no `tokenmonk-capture`) after last week's plugin return. Project heartbeats still increment. |
| [`bc-77fba484`](../spike-results/cloud-agent-bc-77fba484-project-hooks.json) | Valid JSON at `65ad7bc` | Yes | Repeat on 2026-11-30. Throwaway cache still absent. `gmail` (`static`) is **back** after last week's empty plugin cache; team plugin `tokenmonk-capture` remains absent (same plugin set as 2026-09-21, 2026-10-26, and 2026-11-09). |
| [`bc-0e4b844a`](../spike-results/cloud-agent-bc-0e4b844a-project-hooks.json) | Valid JSON at `65ad7bc` | Yes | Repeat on 2026-12-07. Throwaway cache still absent. Team plugin `tokenmonk-capture` is **back** (`0.10.0` / `013f9a2d`, `static` plus declared skills and `hooks/hooks.json`) after two Mondays without it (2026-11-23 empty plugin cache, 2026-11-30 `gmail` only). |
| [`bc-868e6929`](../spike-results/cloud-agent-bc-868e6929-project-hooks.json) | Valid JSON at `65ad7bc` | Yes | Repeat on 2026-12-14. Throwaway cache still absent. Team plugin `tokenmonk-capture` is **absent** again (`gmail` `static` only; same set as 2026-09-21, 2026-10-26, 2026-11-09, and 2026-11-30) after last week's return. Advertised skills still named `meghud-tokenmonk-cursor-plugin/.../013f9a2d` though that cache path is not on disk. |

Observed Cursor-invoked events in the successful sessions: `preToolUse`, `postToolUse`, `beforeReadFile`, `beforeShellExecution`, `afterShellExecution`, `afterFileEdit`.

Not observed in those same documentation turns: `beforeSubmitPrompt` (the kickoff prompt can be submitted before hooks load), `afterAgentThought`, `afterAgentResponse`, `stop` (session still running when counted). Missing those names is not proof the registrations failed.

## Troubleshooting

| Symptom | Likely cause | What to check |
| --- | --- | --- |
| No heartbeat after an agent turn | Hooks did not load, or the turn was still read-only | Confirm `.cursor/hooks.json` is valid JSON **at session start**; run the smoke test above |
| Heartbeat present, but no `probe.js` side effects | Throwaway plugin cache missing | `ls ~/.cursor/plugins/cache/meghud-tokenmonk-throwaway`. The `meghud-tokenmonk-cursor-plugin` cache is a different path and is not consulted |
| Team plugin missing, `static` only, ships `hooks/hooks.json`, skills listed with no plugin hook log, or `~/.cursor/plugins` missing entirely | Cloud plugin inventory is independent of project hooks | Project heartbeats can still increment. `ls ~/.cursor/plugins/cache` is the inventory. `enabledCapabilities: ["static"]` means the plugin's own hooks are not enabled. Do not use plugin logs (for example `~/.tokenmonk-hooks.log`) or advertised skills as the project-hook signal |
| `hooks.json` looks right but nothing fires | Invalid JSON (trailing comma historically broke `afterAgentResponse`) | `python3 -m json.tool .cursor/hooks.json` |
| Hook times out at 10s | `python3` or `node` blocked | Run the smoke test; `command -v python3`; if forwarding, `command -v node` |
| Events from the wrong plugin build | Multiple throwaway cache dirs; `find \| head -1` picks the first path | List matching `probe.js` files and compare the chosen path |
| Hook ran but the agent still proceeded after a crash | `failClosed` is unset (fail-open for crash/timeout) | Expected. This fixture must not block the agent. Permission hooks can still block if stdout is invalid JSON — keep the allow payload. |
| `stop` appears to re-enter the loop | Follow-up from another hook source | This file caps `loop_limit` at `1` and the committed probe does not emit `followup_message` |

## Constraints

- Keep this fixture observation-only. Adding `failClosed: true`, `deny`, or `followup_message` would change the M0 spike contract.
- Do not put credentials in `command`, `args`, or `env` blocks.
- Prefer editing the existing `hooks.json` and `project-probe.sh` over adding a second project hook file.
- User-level hooks cannot replace this file for cloud coverage.
- Keep `hooks.json` strict JSON. Cursor will not load project hooks from a file that fails to parse.
