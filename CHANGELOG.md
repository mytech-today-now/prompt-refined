# Changelog

Notable changes to the repository are recorded here.

## 1.0.0 - 2026-12-05

### Added

- Added a GitHub Actions workflow and explicit FTPS upload script for publishing the shared report stylesheet and JavaScript.
- Documented the required GitHub Actions secrets and variables for asset publishing.
- Updated browser validation to require hosted URLs for newly generated reports while preserving a local compatibility check for the tracked legacy report.
- Fixed the Playwright test-directory path so the configured browser suite is discoverable.

### Changed

- Updated repository guidance and report-generation prompts to use the hosted myTech.Today asset URLs, verify exact endpoints before claiming availability, and clearly explain persistent uninitialized-control status messages.
- Reworked the README into a task-based guide for prompt users and maintainers.
- Updated package metadata to describe the prompt collection and its report assets.
