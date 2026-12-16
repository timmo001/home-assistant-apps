## Android

- Updated Groundwork's Android shell to `0.5.2`: pick several attachments at once, of mixed file types, and side and bottom sheets sit clear of the status bar and navigation bar.
- Reordered the launcher shortcuts so the daily pages come first: Chat, Attention, Capture, Activity, then Jobs and Releases.

## Dashboard

- Moved New session, Issues, Catch up and Settings into the chat header's ⋮ menu, which now sits just before the side panel toggle at every width. The menu lists New session, Issues, Catch up and Settings, then the session actions that don't fit the header, then Archive session last. Issues, Catch up and Settings are gone from the side panel's Upkeep block, and the duplicate Issues button is gone from the chat header. Links (n) is now a ⋮ item too, shown when links are open.
- Gave phone headers room: the top bar shows only the logo, and the chat header keeps to the session picker, its details, +, ⋮ and the panel toggle, without the machine and project chips.
- Send now sends straight away. Hold it, or right-click it, for Steer and Queue. Compact moved to the session's details.
- Pressing Enter while a message is still sending no longer does nothing: every Enter or Send empties the box at once and messages go out in the order they were sent. If one fails, it and anything queued after it go back into the box in order.
- Typing in the composer does much less work per key: the box sizes itself in CSS, the chat redraws only when Send gains or loses something to send, and the draft saves after a short pause (and when the page closes). Attachments are kept as files rather than text, and drafts saved the old way still restore.
- Settings now closes from its backdrop after an instant-save setting changes.
- Drawers and sheets close from a tap on the scrim, and open and close about three times faster on phones: Groundwork's hidden loading rings and scrollbar-edge animations no longer run all the time.
- The dashboard draws under a phone's status bar and camera cutout (`viewport-fit=cover`).

## Internals

- Updated Groundwork packages (`@timmo001/groundwork-*` and `@timmo001/docs-kit`) from `0.79.0` to `0.82.0`, and synced Groundwork's `android-shell` to `0.82.0`.
- Updated OpenTUI and Astro `7.5.2` (docs), and marked Plannotator `v0.29.37` as reviewed.

**Full Changelog**: https://github.com/timmo001/upkeep/compare/0.81.0...0.82.0
