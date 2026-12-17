## Android app

- Back closes an open sheet, dialog or menu first, as it does in a browser, and only then steps back through the page or leaves the app.
- The status and navigation bar icons follow the page's theme, dark over a light page and light over a dark one, rather than the phone's dark mode.
- No more gap above the keyboard: the navigation bar under it no longer pads the page's bottom as well.
- Push alerts are taken back once what they're about no longer needs you, such as a permission prompt answered elsewhere, a task moving on or an Inbox thread answered, even when that happened while the server was down. The app now uses Groundwork 0.83.1's `PushClose` for this rather than a local copy.
- Updated to Groundwork's Android shell 0.7.0 and Groundwork 0.83.1.

## Jobs

- Source reviews no longer ask in the Inbox themselves. A worker that runs them asks you about each waiting proposal in an `Upkeep: <repository> proposals` thread, once, and your answer goes to the server as the dashboard's does. **Start in Upkeep** queues the `proposal` job from worker code, **Start locally** keeps it approved for you to build, and a note with no choice has it rewritten and asked again. What came of your answer is said in the thread, which is archived once nothing in it waits on you.
- The source review's agent is told never to write in the Inbox, ask anything, open issues or pull requests, or start work itself, since its session ends with the run.
- A `write-up` repository's proposals now wait like `held` ones, with the question recommending you start each locally.
- Attention reads each item afresh: when one of its searches fails, it rechecks the items no search found by their own page, so a closed or merged one goes rather than lingering until every search works. A mention or unread notification is settled once you reply on the item, even from `gh` or an agent.
- Agents that ask in the Inbox (heals, changes, branch drift, **Ask me in the Inbox**) are told their session will have ended when you answer, so they say in the thread everything needed to carry on without them.

## Server

- Replies to finished runs' Inbox threads go to a coordinator on that machine rather than waking the ended session, which would leave an agent with nobody to answer its permission prompts. The coordinator acts on your answer with Upkeep, such as queueing a `change` job, then answers you and dismisses the run. With no coordinator there, the thread is told so.
- The server sends a close for a phone push alert once what it's about is settled, even when that happened while it was down. Browsers' web push alerts aren't taken back, since a push that leaves nothing on screen makes them show a notice of their own.
- New worker endpoints for the Inbox proposal questions: listing proposals to ask about, taking one so only one worker asks, recording where it was asked and passing on your answer.

## Dashboard

- Proposals have **Start in Upkeep** and **Start locally** in place of **Approve**, and a proposal started locally shows as "started locally, yours to build".
- Dropped the idle animation workaround now Groundwork stops idle animations itself.
- Updated to Groundwork 0.83.1.

## CLI

- `proposal_answer` takes `local` beside `approve`, `revise`, `drop` and `later`.
- The `upkeep` skill says your answer to a change job's question goes to Upkeep's coordinator.

## Internals

- Tear models for push notifications and coordinators cover closing alerts and passing replies on; new tests for proposal questions, attention rechecks and the store.
- Docs cover taken-back alerts, replies going to a coordinator, proposal questions in the Inbox and attention's rechecks.

**Full Changelog**: https://github.com/timmo001/upkeep/compare/0.82.0...0.83.0
