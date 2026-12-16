## Dashboard
- Answer permission prompts (Allow once, Always in the project, Deny, Deny with a note) from Needs you, the phone notification and one Inbox thread per session; an answer anywhere withdraws the others.
- Sessions & subagents moved into a left panel that docks when there is room, with folds, Collapse all and Expand all, a searchable Repo select, and per-session menus with Move all.
- Preview each worker's chat in the task drawer, follow every chat over one events connection, and stop the shell redrawing on streamed tool updates.
- Show a long turn's check-in on its session; show only the Inbox sections that need you; filter the Issues panel by owner.
- Side panel packs sections as a grid and shows session actions inline.

## Jobs
- Move a session and everything under it to another machine (timmo001/upkeep#144), also from a terminal with upkeep moves.
- Start headless workers on any machine by the session's order, choose where a new session runs, and open another machine's worker in a pane over SSH (timmo001/upkeep#142).
- Check in on long turns and on workers an OpenCode restart left idle; count permission prompts as blocked.

## Server
- Raise protocol to 13: workers answer prompts through a new answerPrompt operation, so older workers are refused until updated.
- Tell an older machine's Upkeep apart from an offline one; send Inbox changes on the status stream.

## Internals
- Dependency updates (docs-kit and Groundwork 0.74.1, marked 18.4.2, cronstrue 3.69.0), more Tear coverage, and the shell steer hook moved to the dotfiles plugin.

**Full Changelog**: https://github.com/timmo001/upkeep/compare/0.77.0...0.78.0
