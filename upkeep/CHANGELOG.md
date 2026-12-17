## Android app

- Notifications close themselves. Each push says when it runs out, and the app times the notification out then, so an alert you never acted on doesn't sit there for days. Running work closes the moment it finishes, fails or is removed, rather than waiting on its timer.
- Only the kinds of notification you turned on for this phone arrive (see Dashboard).

## Dashboard

- Settings has a **Notifications** part for this device in place of the single **Push notifications** switch: a **Notifications on this device** switch, then each kind with its own switch and **Close after** time, saved for this device as you change them. Each phone and browser keeps its own.
- Out of the box these are on: **Running tasks** (closing 1 hour after its last update), **Permission prompts** and **Inbox questions** (4 hours each). These are off until you turn them on: **Running agent sessions** (1 hour), **Blocked sessions**, **Tasks that need you**, **Needs you items** and **Other Inbox messages** (15 minutes each).
- An Inbox thread counts as a question when the notification can answer it from its buttons, Reply included. Other threads, such as plain messages or questions too big for buttons, are **Other Inbox messages**.
- The browser app closes its notifications once their time runs out too.

## Server

- Each push goes only to the devices that have its kind on, carrying when it closes on each. Devices with the same close time share one push, and the push service drops one that would arrive already expired.
- Work that ends sends its Live Update to the devices with that kind on and to every phone, already expired, so it closes at once. Taking back an alert still goes to every phone.
- New endpoints `GET` and `PUT /api/settings/notifications/:client` keep each device's notification settings by its push client id.

## Worker

- Desktop notifications follow the same kinds and defaults, with a new `notify.categories` setting to change them. `notify-send` is given its close time, and other commands get it as `{expire}` (milliseconds) or `{expireSeconds}`. A question that closed itself isn't asked again.

## Internals

- The push notifier's Tear model covers each push's kind, which devices it reaches and when it closes on each; new tests for addressing, the stored settings and the worker's expiry.
- The dashboard's ChatSettings browser suite covers the notification kinds, their defaults and saving them.
- Docs cover `notify.categories` and `{expire}`.
- Dependency updates (uv 0.13.16, @tanstack/lit-virtual 3.16.1, jdx/mise-action v5.6.2).

**Full Changelog**: https://github.com/timmo001/upkeep/compare/0.83.0...0.84.0
