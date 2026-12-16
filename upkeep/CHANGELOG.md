## Jobs

- Add the `report` job to run both structured static scanners (`code`, `dependencies`, `github` and `checks` sections with optional AI "What changed" summaries) and prompt-driven OpenCode agent reports directly on Upkeep workers, saving each run for `/reports/<id>` and optionally posting a summary link to Plannotator Inbox.
- Settle a heal or change agent's run once its session goes idle, including after an OpenCode reload, and retry the model check when starting an agent run.
- Never move a dependency pin back to an older release in `bump`.
- Discard uncommitted leftovers before rebasing a wiki branch and explain why a wiki rebase stopped.
- Flag a working task with no live workers and wake its coordinator when a worker is archived or gone; count child/subagent sessions and taken-on open sessions as live workers.
- Archive a settled permission prompt's Inbox thread, name its task and close its pop-up when answered elsewhere; describe permission calls even when the agent said nothing before asking.

## Dashboard

- Add the Reports dashboard (`/reports` and `/reports/:id`), linked from the rail and quick search, with an editor modal for creating and editing both agent and structured reports, live run controls, history switching, and native Groundwork rendering for structured tables, meters, stat tiles, blockers and checks.
- Check New session's Close confirms before discarding while a run streams, and isolate browser suite dashboard builds into separate output directories.

## Server

- Raise `protocol` to `14`: add `reports` and `report_entries` tables (`0094_reports`), REST endpoints (`/api/reports`), worker report endpoints (`reportContext` / `putReportEntry`), SSE `reports` topic and a dynamic per-report 5-field cron scheduler.

## CLI

- Add `reports`, `report_get`, `report_add`, `report_edit`, `report_delete` and `report_run` MCP / Code Mode tools and `upkeep reports list|run|delete` CLI subcommands.

## Internals

- Update `@timmo001/groundwork-*` and `@timmo001/docs-kit` to `0.74.6`, update shared skills, and expand Tear property test coverage for worker status, model check retries, wiki rebases, worktree discards and report scanners/store.

**Full Changelog**: https://github.com/timmo001/upkeep/compare/0.78.0...0.79.0
