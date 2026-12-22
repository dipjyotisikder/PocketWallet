# Changelog

All notable changes to this project are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org).

## [Unreleased]

### Changed

- README rewritten as a product page: install, quick start, payment flow and roadmap. The contributor guide stays in CONTRIBUTING.md.
- The sample API's `appsettings.json` now says that its credentials are bKash's public sandbox ones.

### Added

- CI build, issue and pull request templates, security policy and this changelog.

## [2.0.0] - 2025-11-29

### Changed

- `Dipjyoti.PocketWallet.Bkash` targets .NET Standard 2.0, so it runs on .NET Framework 4.6.1+, .NET Core 2.0+ and .NET 5+.
- Response mapping moved to the Knot mapping library.
- General code cleanup.
