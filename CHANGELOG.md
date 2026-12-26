# Changelog

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

The first version that others can use.

### Added

- `hands`: plays a text script to a window on a desktop that nobody sees, saves pictures and compares them.
- `compare`: does the same clicks in two programs and compares their pictures pixel by pixel.
- `bench`: runs two versions of a program in turns and prints time and memory.
- The Apache License 2.0.

### Fixed

- A busy computer could make `hands`, `compare` and `bench` drive a window of Windows in place of the program's own:
  inputs did nothing and the window did not close.

### Changed

- The crates lie in `crates/`.
