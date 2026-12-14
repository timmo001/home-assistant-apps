## Jobs

- **Coordinator agent workers and waking.** Workers can start, list, read, prompt, focus and stop agent workers either headless on OpenCode's background service or in Herdr panes (local or over `herdr --machine`), and watch coordinator workers to wake quiet sessions in place and notify when a task needs you.
- **Shepherd is opt in and simpler to review.** Pull requests join Shepherd only when handed over; held single-PR fixes ask for their verdict directly through a guided review in the Plannotator Inbox; conflict resolutions in real code push under Standard (marked out); Shepherd no longer posts test evidence on GitHub; stacks rebase themselves and push atomically; and agents can hold and release a stack while working on it.
- **Parked jobs retry themselves** on a spaced schedule and unpark once a retry passes, while Needs you lines in the Inbox are kept to items only a person can settle.
- **Wiki filing retries transient errors** by putting entries back in the queue when a run fails around its agent.

## Dashboard

- **One-page dashboard around the coordinator chat.** The dashboard opens on a multi-session chat with the general agent, with tree session and model pickers, issue launch, a collapsible status/tasks/Inbox side rail, and connected Plannotator Inboxes.
- **One Bring to front button for any worker or session.** Replaces `upkeep://open/<session>` links, `upkeep open`, `attention.resume` and Resume in Herdr with a single button in the app, task sheet, run page and skills page that focuses pane workers with `herdr agent focus` (through `herdr --machine` when remote) and attaches headless sessions in a focused Herdr pane (`opencode --session <id>`).
- **Action tracker fixes.** Each row keeps its own request so clicking buttons on different rows no longer cancels in-flight actions, and tracked failures show the real reason.

## Server

- **Tasks and chat APIs.** Added coordinator tasks with live updates, connected Plannotator Inbox pairings, and the coordinator chat backend talking to OpenCode's background service.
- **Protocol 12.** Bumped the worker protocol to 12 for the unified `open-session` focus/attach command (supporting both pane and headless session targets) and removed the superseded `/api/sessions/:id` admin endpoint. Older workers are refused until updated.
- **Quieter worker announcements and heal fixes.** Workers only announce when their setup changes, runs match repository names case-insensitively, and waiting heals drop once their failures settle.

## CLI

- **Tasks, workers and Shepherd tools.** Added `upkeep tasks` and MCP/Code Mode tools for tasks, workers (including `worker_focus`) and Shepherd holds.
- **Removed `upkeep open`** and its `upkeep-open.desktop` URI handler, superseded by the dashboard's Bring to front button.
- **OpenCode plugin.** Hands every session its repository's wiki summary and decisions, reminds it to file decisions after a push, pairs tailnet review links with public names, and signs new Inbox threads with the session ID, machine and folder.

## Internals

- Added Tear model tests for the run lifecycle, heals and dashboard action tracker.
- Updated dependencies: Groundwork and docs-kit 0.70.0, Blume 2.3.0, Astro 7.5.1, `@effect/tsgo` 0.78.0, Node 26.15.0, Python 3.14.11, uv 0.13.15, wrangler 4.173.1, minimatch 11.0.13, jsonata 2.3.3, cronstrue 3.68.0, `@tanstack/lit-virtual` 3.15.11, and shared workflows.

**Full Changelog**: https://github.com/timmo001/upkeep/compare/0.76.0...0.77.0
