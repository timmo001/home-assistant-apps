## Jobs

- **Shepherd fixes a stack in one run.** A pull request in a stack now brings every other pull request Shepherd looks after in that stack into the same fix, bottom first, with everything waiting on each. One agent sees the whole stack, fixes each thing on the layer its code is on and carries it up with `gh stack rebase --upstack`. Upkeep checks every layer holds the one below, decides the stack once by its strictest row, and pushes it with `gh stack push` or holds it whole. No other fix runs on a stack while one is under way, so layers can't fall out of step. A stack that isn't a GitHub stack, or is on a fork, is fixed one pull request at a time in the same run.
- **One report and one approval per stack.** A stack's fix is one Inbox message with a line for each layer and each layer's own commits in the diff. Approving pushes every changed layer in one atomic push, each leased on the commit the fix started from, so a layer that moved on GitHub since stops all of it rather than being overwritten.
- **Shepherd's agent knows its stack.** Even fixing one pull request, the agent is told every pull request in its stack and which layer it's on, and keeps each fix to its own layer.
- **The bottom of a stack is rebased, not merged.** The bottom pull request of a GitHub stack, merging into the default branch, is now brought up to date through `gh stack rebase` like the rest, rather than taking a merge commit that would keep the stack from merging.
- **Shepherd fixes can run on a set model.** The worker's new `shepherd.agent` setting sets the model and variant every fix runs on, a copy of your session too. Without it, a copy keeps its own model and a fix with no session takes the first of `heal.agents`.
- **Reading the wiki is part of every agent's work.** Every Upkeep agent is told to read the wiki's pages on the repository and what the work touches before changing anything, and to search it before any research.
- **Wiki filing in batches.** Wiki entries are filed a prompt-sized batch at a time, entries sent together are filed in one run, and a filing that never ran is failed rather than left. Wiki surveys have a lane of their own and land onto other wiki pushes.
- **Several runs per lane.** A lane can run several runs at once without doubling up, and two runs of a job for one repository count as the same work.
- **Pausing a job asks why**, with User request given from the CLI.
- **Merged pull request notifications** are kept on GitHub, marked read rather than done.

## Dashboard

- **Shepherd shows stacks.** A new Stacks section shows each stack bottom first, with each layer's state and what waits on it. The pull request table says where each one sits in its stack, each pull request's page links the rest of its stack, and a stack's held fix is one item under Waiting on you with a line for each layer.
- **Review queue.** Pull requests are held out of the review queue until their parent merges, and others' pull requests Shepherd looks after stay in it.
- **Attention** leaves out repositories tracked only for the wiki.
- **Needs you** permission threads lead with the session link, and a session whose worktree is gone opens in the nearest folder still there.

## Server

- Shepherd keeps a fix for each pull request a run takes, keyed by run and pull request, with its place in the stack. The worker protocol is now 11, so workers older than this release are refused until they update.

## Internals

- Dependency updates: OpenCode 2, OpenTUI, oxlint, wrangler, groundwork and docs-kit 0.64.0, `@plannotator/sem-jiff`, jsonata, marked, minimatch, cronstrue, svgpath, `@effect/tsgo` and `jdx/mise-action`.

**Full Changelog**: https://github.com/timmo001/upkeep/compare/0.75.0...0.76.0
