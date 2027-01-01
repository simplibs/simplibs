# Changelog

All notable changes to `simplibs` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.0] - 2027-01-01

The first stable release of the map: every library of the ecosystem is now released as 1.x.

### Added
- A "Start here" section in `README.md` with the two most practical entry points: validation and files.
- `docs/DEPENDENCIES.md`: the dependency map of all 27 libraries, layer by layer.
- `docs/THE_ROAD_TO_SIMPLIBS.md`: the story behind the ecosystem and its author.
- `docs/TIMELINE.md`: every release of the first year.

### Changed
- `README.md` and the seven overview READMEs in `docs/` brought up to date with the current releases: versions, the
  status of all 27 libraries (*Production*), direct dependencies and the tables of tools.
- `simplibs-guide` is listed as 1.0.0.
- The notes about libraries still being upgraded and about early designs rewritten to match the current state.
- Development status raised to `Production/Stable`; added the `Programming Language :: Python :: 3.14` classifier.

### Fixed
- Links to helper READMEs of `validate`, `types`, `signature`, `markdown` and `extractor-javascript`.
- Names that no longer match the libraries, among them `validate_str`, `rename_file` and `Flag.LOCALE`.

---

## [0.2.0] - 2026-12-19

### Added
- Seven overview READMEs in `docs/`, one per group of libraries: Core, Object family, Text, patterns and Markdown,
  Paths, files and data, Terminal and logging, Developer utilities and Extractor suite. Each lists the libraries of
  the group with their version and status, what each one builds on, and a table of the tools it offers.

### Changed
- `README.md` rewritten from a five-library overview into the map of the whole ecosystem: what `simplibs` is, how to
  install and import its libraries, why it is built the way it is, all 27 libraries in seven groups with version and
  status, how the groups fit together, where the ecosystem came from, and honest notes about its current state.
- Project description and keywords rewritten so that search engines and tools can tell what the ecosystem is.
- Project URLs corrected to `https://github.com/simplibs` and `https://github.com/simplibs/simplibs`; the former
  `simple-libs` address was wrong. Added `Documentation` and `Changelog` links.
- Added the `Operating System :: OS Independent` classifier.

---

## [0.1.1] - 2026-09-25

### Changed
- Updated primary `README.md` with new ecosystem packages and updated architectural overview.

---

## [0.1.0] - 2026-03-29

### Added
- Namespace root package — reserves the `simplibs` namespace on PyPI.
- README with ecosystem overview and list of available packages.
