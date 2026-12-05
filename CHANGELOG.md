# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Added

- Added agent-oriented architecture documentation (`AGENTS.md`, `docs/ARCHITECTURE.md`, `docs/decisions.md`)

### Changed

- Restructured the agent documentation in the MAPL3 style: `AGENTS.md` holds status, rules, known traps and build notes, `docs/ARCHITECTURE.md` is a map of the repository, and `docs/decisions.md` is removed
- Updated CI for the MAPL3 line: CircleCI and GitHub Actions build GEOSgcm `release/MAPL-v3` without `mepo develop`; CircleCI runs the regression tests

### Fixed
### Removed
### Deprecated

## [1.2.2] - 2026-11-04

### Added

- Added 'mask' as an option for snk_horiz, allowing depletion of the tracer in an arbitrary set of gridboxes; added 'mca' tracer as an example of usage

### Changed

- Update GitHub actions to v5 orb

## [1.2.1] - 2026-04-16

### Changed

- Update GitHub actions to use v4
- Added clarification to YAML ExtData file

### Fixed

- Changed default SF6 emissions; instead of just repeating 2008 we now use 1969-2008 EDGAR values

### Removed

- Removed references to w_c; requires Chem_Settling2 routine in Chem_Shared (GEOSchem_GridComp v1.16.2)


## [1.2.0] - 2024-06-20

### Added

- Added a timer for each tracer, and the option of 'strict' timing (with a barrier before and after each tracer)

### Changed

- Reformatted the YAML ExtData file, zero diff
- Changed Be and Pb species to use GOCART convection (instead of MOIST), and GOCART approach (instead of GMI) for settling, dry dep and wet removal; these are now the default settings
- Updated the resistance temperature dependence in the GMI DryDep routine

### Fixed

- Update CI to use v2 orb
- Bug fix for GMI dry deposition, related to solar zenith angle


## [1.1.0] - 2023-06-09

### Changed

- Instead of calling the GMI routine for Solar Zenith Angle, now call a wrapper for the MAPL version
- Update CI to use Baselibs 7.13.0

## [1.0.0] - 2023-01-18

### Added

- Initial release of TR based on TR_GridComp code from GEOSchem_GridComp v1.11.0
