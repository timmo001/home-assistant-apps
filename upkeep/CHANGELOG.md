## Internals

- Fixed the container image build for the Home Assistant app: the Dockerfile now copies `packages/report-page/package.json`, so `bun install --frozen-lockfile` no longer fails. 0.80.0's image failed to build for this reason, so this release is the first to publish the 0.80 app image.

0.80.1 contains everything in 0.80.0 (the stalled-task fix, report export, permission prompt details and more).

**Full Changelog**: https://github.com/timmo001/upkeep/compare/0.80.0...0.80.1
