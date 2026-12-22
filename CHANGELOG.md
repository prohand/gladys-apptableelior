# Changelog

All notable changes to this integration are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[semantic versioning](https://semver.org/), bumped by the Release workflow.

Describe each change under `## [Unreleased]` as you make it. The Release workflow
moves that section under the version it ships, and the section becomes the notes of
the version's GitHub Release.

## [Unreleased]

## [0.0.5] - 2026-12-22

### Fixed

- An error of Gladys right after the connection (restart, too many requests) no
  longer stops the integration.

## [0.0.4] - 2026-11-16

- Maintenance release, no functional change.

## [0.0.3] - 2026-11-16

- Update `@gladysassistant/integration-sdk` to 0.16.1 (security update).

## [0.0.2] - 2026-11-16

- Maintenance release, no functional change.

## [0.0.1] - 2026-10-29

### Added

- First version of the AppTable Elior integration (Elior school canteens).
- One device per child: meal booked today and tomorrow, menu of today and tomorrow.
- One device for the account: amount due and number of invoices to pay.
- Children who eat in the same restaurant and section share one menu: it is fetched
  once and shown once, with their first names together.
- Scene triggers: a new invoice is available, a meal booking changed.
- Scene actions: get a child's menu (today, tomorrow or next meal), refresh now.
- Dashboard widgets: canteen menu, canteen account.
- "Test the connection" button in the Configuration screen.
- English, French, German and Spanish texts and documentation.
- CI (Prettier, ESLint, tests on Node 22 and 24, store checks, Docker build), UI-driven
  release, multi-arch image build, GitHub Releases, Dependabot.

[Unreleased]: https://github.com/prohand/gladys-apptable-elior/compare/v0.0.5...HEAD
[0.0.5]: https://github.com/prohand/gladys-apptable-elior/compare/v0.0.4...v0.0.5
[0.0.4]: https://github.com/prohand/gladys-apptable-elior/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/prohand/gladys-apptable-elior/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/prohand/gladys-apptable-elior/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/prohand/gladys-apptable-elior/releases/tag/v0.0.1
