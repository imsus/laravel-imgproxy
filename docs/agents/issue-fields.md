# Issue fields

How the engineering skills fill each field when they create an issue. Read by the `filling-tracker-fields` skill. Discovered from the local-markdown tracker (`.scratch/`) on 2026-12-15; re-run `/setup-matt-pocock-skills` to refresh.

**Kinds**: `spec` (from `/to-spec`), `ticket` (from `/to-tickets`), `bug` and `follow-up` (from `diagnosing-bugs`), `map` (from `/wayfinder`).

**Fill rules**: `fixed: <value>`, `infer`, `inherit` (from the parent item), `ask`, `skip`.

The tracker is local markdown, so every field is a `Key: value` line near the top of the file.

| Field | Kinds | Allowed values | Fill rule |
| ----- | ----- | -------------- | --------- |
| `Status:` | ticket / bug / follow-up | the triage roles in `triage-labels.md`, plus `done` | fixed: `needs-triage` for bug and follow-up; `ready-for-agent` for tickets from `/to-tickets` |
| `Blocked by:` | ticket | numbers of other tickets in the same feature folder | infer (from the ticket's blocking edges) |
| `Type:` | map children | `research` / `prototype` / `grilling` / `task` | infer |
| `Status:` | map children | `claimed` / `resolved` | set by `/wayfinder` |

GitHub Issues stays the public channel for user bug reports and feature requests (`.github/ISSUE_TEMPLATE/`). The skills do not create GitHub issues.

## Templates

| Kind | Template |
| ---- | -------- |
| spec | skill default (`/to-spec`) |
| ticket | skill default (`/to-tickets`) |
| bug | skill default (`diagnosing-bugs`) |
| follow-up | skill default (`diagnosing-bugs`) |
| map | skill default (`/wayfinder`) |
