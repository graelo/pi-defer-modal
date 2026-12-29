# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Add `schema.json` for editor completion and validation of extension
  configuration.

## [0.4.0] - 2026-12-29

### Changed

- Upgrade `@graelo/pi-ext-config` to `^0.3.0`. Configuration now lives under
  `.pi/extension-config/` (project) and `<agent-dir>/extension-config/`
  (global), with nested or flat JSON/JSONC filenames. Legacy `extensions/`
  config files are no longer read; move existing configuration to the new
  location.
- Refresh development dependencies: `@earendil-works/pi-coding-agent` to
  `^1.12.0`, `@types/node` to `^22.20.8`, and `tsx` to `^4.23.18`.

## [0.3.0] - 2026-11-06

### Changed

- `maxDeferMs` (the total deferral timer that forces a deferred modal to
  appear even if the user never stops typing) is now optional: set it to
  `null` or `0` in the extension config to disable the cap entirely. With the
  cap disabled, deferred modals wait indefinitely until the user pauses
  typing, submits their input, or empties the editor. The default remains
  30000ms.
- Refresh the development dependency on `@earendil-works/pi-coding-agent` to
  Pi 1.x (`^1.1.0`) in `package.json` and the lockfile.

## [0.2.1] - 2026-10-06

### Changed

- Declare `@earendil-works/pi-coding-agent` as a peer dependency, matching Pi's
  package guidelines: Pi supplies the host package at runtime, so no version
  constraint is imposed on the host.
- Refresh the development dependency on `@earendil-works/pi-coding-agent` to
  v1.0.4 in the lockfile; type checking and tests pass against Pi 1.0.x.

### Fixed

- Correct the README's npm installation command to
  `pi install npm:@graelo/pi-defer-modal`.

## [0.2.0] - 2026-08-09

### Added

- Add trusted and untrusted project-context tests, including extension
  lifecycle coverage for startup, session start, and shutdown.

### Changed

- Require `@graelo/pi-ext-config@^0.2.0` for trust-aware configuration
  resolution.
- Consider project-tier configuration only when Pi reports the project as
  trusted via `ctx.isProjectTrusted()`; global configuration remains available
  for trusted, untrusted, and pre-session contexts.
- Load project-aware configuration during `session_start`, after a session
  context exists, while loading global configuration at extension startup.
- Reset project-derived configuration to the global configuration on session
  shutdown.
- Document project trust requirements and add the test command to the
  development instructions.

## [0.1.4] - 2026-07-10

### Fixed

- Defer `ctx.ui.custom()` modals while typing, fixing interruption from
  pi-permission-system's inline permission dialog in TUI mode.

## [0.1.3] - 2026-07-08

### Fixed

- Serialize deferred modals so at most one is ever in flight, whether parked or
  shown. A deferred modal holds no focus, so a second modal could start and
  clobber pi's single modal slot — this wedged `/subagents:sessions` when a
  subagent permission prompt was deferred mid-typing.

## [0.1.2] - 2026-07-05

### Changed

- Add author and repository metadata to `package.json`.

## [0.1.1] - 2026-07-05

### Changed

- Resolve the global config path from `PI_CODING_AGENT_DIR`, falling back to
  `~/.pi/agent`.

## [0.1.0] - 2026-07-04

### Added

- Initial release: defer `select`, `confirm`, and `input` modals while the user
  is typing, presenting them once typing pauses or the input is submitted.
- Configurable modal types, quiet gap (`quietMs`), and a maximum defer ceiling
  (`maxDeferMs`) so a deferred modal can never hang a tool indefinitely.
- Optional status indicator shown while a modal is pending.
- Configuration via `config.json` (project-local or global), merged over
  built-in defaults.
- Commands: `/defer-modal-toggle`, `/defer-modal-config`, `/defer-modal-reload`.

[0.2.1]: https://github.com/graelo/pi-defer-modal/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/graelo/pi-defer-modal/compare/v0.1.4...v0.2.0
[0.1.4]: https://github.com/graelo/pi-defer-modal/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/graelo/pi-defer-modal/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/graelo/pi-defer-modal/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/graelo/pi-defer-modal/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/graelo/pi-defer-modal/releases/tag/v0.1.0
