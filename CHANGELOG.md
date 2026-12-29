# Changelog

All notable changes to HyperBatteryHealthCalc-bat are documented here.

## [Unreleased]

### Security
- Enforce the charge_logger member-size cap on outer ZIP entries before parsing CSV/TXT/LOG/TAR payloads, not only on files nested inside TAR archives.

### Security
- Bound ZIP central-directory member counts and nested-diagnostic archive counts before parsing/decompression to limit memory and repeated-work abuse.

### Tests
- Add synthetic ZIP regressions for excessive member counts and nested ZIP counts.

### Added
- Repository governance, security disclosure and review ownership files.
- Windows CI coverage for the Python analysis core and browser-side parsing logic.

### Compatibility and evidence
- Keep the documented Windows x64 portable-release acceptance boundary accurate.
- Distinguish automated CI from physical Windows 10/11, device and diagnostic-source validation.
