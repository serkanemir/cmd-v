# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

### Added

- README: section links, a command reference table covering every command and alias, a "How it works" section with the poll interval, accepted formats, size limit, and file naming, and a Troubleshooting section covering `cmd-v doctor` output, log locations, log messages, Gatekeeper quarantine, and `PATH`.
- README: a documentation index that links every doc in the repository.
- README and docs: log file locations for source and Homebrew installs.
- README: how to remove the cache and logs after uninstalling.

### Fixed

- Docs: state the actual cache retention (24 hours, at most 25 files, pruned on each conversion) instead of "keeps the current prepared image" in the README and "a small number" in `SECURITY.md`.
- Docs: note that uninstalling does not delete the cache, in `PRIVACY.md`, `SECURITY.md`, and `docs/THREAT_MODEL.md`.

## [0.1.2] - 2026-05-14

### Changed

- Switch the Homebrew distribution path to a prebuilt universal macOS binary.
- Clarify that manual testing has only been done on macOS 26.4.1 so far.
- Document that other macOS versions have not been manually verified yet.

## [0.1.1] - 2026-05-14

### Changed

- Install source builds to `~/.local/bin/cmd-v` instead of Homebrew-owned directories.
- Document verified macOS versions more precisely.
- Treat Homebrew as the source of truth for Homebrew formula distribution.

### Added

- Add community issue and pull request templates.
- Add supported versions to the security policy.
- Add graceful `SIGTERM` and `SIGINT` shutdown for the clipboard monitor.
- Add release and installer coverage checks.

## [0.1.0] - 2026-05-14

- Initial public alpha.
- Convert clipboard images into Finder-pasteable file references.
- Install and run as a per-user LaunchAgent.
- Add local-only privacy and security posture.
- Normalize pasteboard output to image data plus generated file reference.
- Store generated PNGs with private file permissions.
- Add tests for cache permissions, payload shape, filename generation, and size limits.

[Unreleased]: https://github.com/serkanemir/cmd-v/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/serkanemir/cmd-v/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/serkanemir/cmd-v/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/serkanemir/cmd-v/releases/tag/v0.1.0
