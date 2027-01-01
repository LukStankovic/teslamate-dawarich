# Changelog

All release notes are auto-generated from commits by `make release`.
See the [GitHub Releases](https://github.com/LukStankovic/teslamate-dawarich/releases) page for the canonical source.

<!-- new releases inserted below this line -->

## v0.2.3 — 2027-01-01

Maintenance: updated MQTT library with a reconnect fix, newer PostgreSQL driver, Go 1.27.5 and Alpine 3.25. Works with Dawarich 1.26 and TeslaMate 4.6.

**Full Changelog**: https://github.com/LukStankovic/teslamate-dawarich/compare/v0.2.2...v0.2.3


## v0.2.2 — 2026-10-25

Maintenance release, no behaviour change. Built with Go 1.27.3, which fixes security issues in `crypto/x509`, and with updated dependencies (pgx 5.11.0, paho.mqtt.golang 1.5.1).


## What's Changed
* build: move to Go 1.27.3, cover a historical backfill by @LukStankovic in https://github.com/LukStankovic/teslamate-dawarich/pull/3
* build: update dependencies by @LukStankovic in https://github.com/LukStankovic/teslamate-dawarich/pull/4


**Full Changelog**: https://github.com/LukStankovic/teslamate-dawarich/compare/v0.2.1...v0.2.2


## v0.2.1 — 2026-10-10

Presence check: a drive with no phone points now waits for the phone to upload (up to , 6h by default) instead of being skipped right away.

## What's Changed
* Wait for a phone that has not uploaded yet by @LukStankovic in https://github.com/LukStankovic/teslamate-dawarich/pull/2


**Full Changelog**: https://github.com/LukStankovic/teslamate-dawarich/compare/v0.2.0...v0.2.1


## v0.2.0 — 2026-10-10

Optionally skip drives you were not on, using a Home Assistant entity (e.g. phone Bluetooth connected to the car) or your phone's tracker in Dawarich. Off unless configured. Built with Go 1.27.

## What's Changed
* Skip drives the owner was not on by @LukStankovic in https://github.com/LukStankovic/teslamate-dawarich/pull/1

## New Contributors
* @LukStankovic made their first contribution in https://github.com/LukStankovic/teslamate-dawarich/pull/1

**Full Changelog**: https://github.com/LukStankovic/teslamate-dawarich/compare/v0.1.4...v0.2.0


## v0.1.4 — 2026-08-19

**Full Changelog**: https://github.com/LukStankovic/teslamate-dawarich/compare/v0.1.3...v0.1.4


## v0.1.3 — 2026-08-19

**Full Changelog**: https://github.com/LukStankovic/teslamate-dawarich/compare/v0.1.2...v0.1.3


## v0.1.2 — 2026-08-18

**Full Changelog**: https://github.com/LukStankovic/teslamate-dawarich/compare/v0.1.1...v0.1.2


## v0.1.1 — 2026-08-18

**Full Changelog**: https://github.com/LukStankovic/teslamate-dawarich/compare/v0.1.0...v0.1.1


## v0.1.0 — 2026-08-18

**Full Changelog**: https://github.com/LukStankovic/teslamate-dawarich/commits/v0.1.0

