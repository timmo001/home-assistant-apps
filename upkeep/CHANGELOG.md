## Android

- Added the Upkeep Android app (`dev.timmo.upkeep`) on Groundwork's Android shell (`0.5.0`), published as a signed APK on GitHub Releases and in the F-Droid repository (`https://android.timmo.dev/repo`).
- Scans a one-time QR pairing code from Settings (or takes a server address manually), redeems it for a phone-named admin token, and keeps reverse-proxy sign-in pages (password manager, OTP autofill and passkeys) inside the app.
- Shows Web Push alerts for Needs you items, coordinator tasks turning `needs-you`, permission prompts, blocked workers and Plannotator Inbox questions, with in-place Allow/Always/Reject buttons, single-choice question buttons and inline replies from the lock screen.
- Shows Android Live Updates for working coordinator tasks and running worker sessions, clearing them automatically when work ends. Tapping any notification opens the task, worker session or Inbox thread it is about.

## Server

- Added `--public-url` / `UPKEEP_PUBLIC_URL` (and `public_url` in the Home Assistant app) so pairing codes embed the server's public address.
- Added one-time pairing codes (`POST /api/pairing/code`, `POST /api/pairing/redeem`) that issue individual phone-named admin tokens listed and revocable alongside existing admin tokens.
- Added Web Push persistence and VAPID delivery (`/push/vapid-key`, `/push/subscriptions`, migration `0095_push`) with automatic 404/410 cleanup and subscription removal when a token is revoked.
- Added the server push notifier (`PushNotifier`) for urgent alerts and Live Updates, plus `POST /api/inbox/pairings/:id/quick-answer` for answering Plannotator Inbox questions in place.

## Dashboard

- Expanded the Settings dialog with Notifications (push toggle for both the Android app and installed PWA) and Phone & tokens (one-time QR pairing code, admin token list with per-token revoke, and Android server address switcher).
- Added `?session=<id>&machine=<name>` deep-link routing so notification taps open the exact worker or coordinator session.
- Added Web Push handling to the PWA service worker.

## Internals

- Updated Groundwork packages (`@timmo001/groundwork-*` and `@timmo001/docs-kit`) from `0.75.0` to `0.79.0`.
- Added `sync.json` for Groundwork's `android-shell` and the Android CI and release workflow.

**Full Changelog**: https://github.com/timmo001/upkeep/compare/0.80.1...0.81.0
