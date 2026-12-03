# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Release tags mostly follow the Slip release tags.

## [1.6.2] 2026-12-03
### Changed
- Updated slip version.

## [1.6.1] 2026-10-26
### Changed
- Updated slip version.

## [1.6.0] - 2026-10-25
### Added
- Docker image for slapr (`docker/`, alpine based) and a GitHub Actions
  workflow that builds and pushes it to GHCR.
### Changed
- slapr exits with status 1 when the script fails or cannot be read.
- Removed the `replace` directives from go.mod; the slip modules are public.
- Updated package versions.

## [1.5.1] - 2026-08-29
### Changed
- Updated Slip version to v1.5.1

## [1.5.0] - 2026-06-26
### Changed
- Updated Slip version to v1.5.0

## [1.4.2] - 2026-06-04
### Added
- Added slapper.

## [1.4.1] - 2026-05-14
### Changed
- Updated slip and plugin versions.
- Added slip-message and slip-jet plugins.

## [1.4.0] - 2026-04-21
### Added
- Add slip-fhir to the master branch.
