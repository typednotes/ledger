# Changelog

All notable changes to this project are documented in this file. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Releases before 0.3.8 are described in their git tags and in `docs/release-*.md`.

## [Unreleased]

### Added

- Root `run.sh` menu and `run.toml` defaults for building and testing Ledger.

## [0.3.15] — 2026-12-14

### Changed

- Build with [Linen 6.1.0](https://github.com/typednotes/linen/tree/v6.1.0).

## [0.3.14] — 2026-12-10

### Changed

- Build with [Linen 6.0.0](https://github.com/typednotes/linen/tree/v6.0.0).

## [0.3.13] — 2026-12-08

### Changed

- Pin Linen to its [5.4.0 release commit](https://github.com/typednotes/linen/tree/v5.4.0).

## [0.3.12] — 2026-11-27

### Changed

- Build with [Linen 5.0.0](https://github.com/typednotes/linen/releases/tag/v5.0.0).

## [0.3.11] — 2026-11-27

### Changed

- Update the Linen dependency to [4.1.0](https://github.com/typednotes/linen/releases/tag/v4.1.0).

## [0.3.10] — 2026-11-27

### Changed

- Upgrade to Linen 4.0.0 at its [release commit](https://github.com/typednotes/linen/commit/037925bc5068c54efd86690b78b258b9c6787959) and ship its PostgreSQL bridge in the runtime image.
- Restored Lean’s default implicit binders. CI continues to reject compiler warnings.

## [0.3.8] — 2026-11-17

### Changed

- Builds are stricter: implicit auto-bound variables are disabled and CI treats
  every compiler warning as an error. No behavior, schema or migration change.
