# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-09

### Changed

- Trademark notice for UptimeRobot (no logo: its terms grant no right to reproduce or use its trademarks)

## [0.1.3] - 2026-12-04

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-10-23

## [0.1.1] - 2026-10-19

### Added

- UptimeRobot monitors through the official API (v2): one Gladys device per
  monitor with its online state, status, latest response time (ms) and uptime
  of the last 24 hours, 7 and 30 days; type and host in the device
  parameters (never the full URL).
- Scene triggers "Monitor down" and "Monitor back up", never on the first
  reading nor after a long gap.
- Optional Pause and Resume buttons, off by default (main API key needed).
- A request budget of 8 per minute (free plan: 10); HTTP 429 and 5xx pauses
  kept across restarts; a refused key is never retried alone.
- Button "Test the connection"; documentation in English and French.
- The next reading keeps its planned time across a reconnection to Gladys
  and a restart; clear statuses when the request budget is spent and when
  the API v2 answers 404 / 410.

[Unreleased]: https://github.com/LM1LC3N7/gladys-uptimerobot/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-uptimerobot/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-uptimerobot/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-uptimerobot/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-uptimerobot/releases/tag/v0.1.1
