# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.3] - 2026-12-09

### Changed

- deps-dev(deps-dev): bump globals from 17.14.0 to 17.15.0 (#124)
- deps-dev(deps-dev): bump the dev-tools group with 2 updates (#123)
- deps-dev(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2 (#121)
- deps-dev(deps-dev): bump minimatch from 11.0.9 to 11.0.10 (#122)
- align .github files and scripts with the template (#120)
- keep approvals on develop when a PR branch is updated (#119)

## [0.1.2] - 2026-12-02

### Changed

- deps-dev(deps-dev): bump typescript-eslint from 8.73.0 to 8.74.0 (#116)
- bump @winccoa-tools-pack/npm-winccoa-core (#117)
- deps-dev(deps-dev): bump @types/node (#115)

## [0.1.1] - 2026-11-26

### Changed

- Maintenance release

## [Unreleased]

### Documentation

- Align README CLI/API examples with actual tool behavior (in-place conversion, required version).

## [0.1.0] - 2026-02-28

### Added

- Core converter `PnlXmlConverter` wrapping WinCC OA `WCCOAui` `-xmlConvert`.
- CLI `winccoa-pnl-xml` with `convert pnl-to-xml` / `convert xml-to-pnl`.
- TypeScript API convenience functions `pnlToXml()` and `xmlToPnl()`.
- Unit tests covering CLI parsing, API wrappers, and converter arguments.
