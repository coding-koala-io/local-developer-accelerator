# Changelog

Not affiliated with or endorsed by Optimizely.

## [Unreleased]

## [1.5.0] - 2026-12-07

### Added
- `lda install find` and `lda run find` install and run LDA Local Find (port 8088, service LdaFind) from its GitHub releases, like Local Graph and Local Assets. Local Find is made for CMS 12 sites that use Search & Navigation.
- The tray, the Docker image and `compose.yml` include Local Find; the Docker image exposes port 8088.

### Changed
- The README and help show each tool with its own CMS line: Local Graph and Local Assets are made for CMS 13 sites; Local Find is made for CMS 12 sites that use Search & Navigation.

## [1.4.0] - 2026-11-18

### Added
- The README explains how to run the CLI from source and who maintains it.
- The hub's About page shows the CLI version, CMS 13 compatibility, source, licence, copyright and warranty details.
- The installers show the CLI licence and where to report bugs or suggest ideas.

### Changed
- The CLI credits Coding Koala in terminal output for `--version`, help, About, privacy and startup. The installers show the credit at the start and end. Both skip the credit when output is redirected, in CI or with `LDA_QUIET=1`. The CLI also skips it with `--json` or `--non-interactive` and prints just the version number for quiet or scripted version checks.
- When `CI` is set, even to an empty value, startup prints status instead of opening the interactive screen.
- The hub links to Coding Koala and shows the CLI licence in its footer. The tray's About notice credits Coding Koala.
- Windows service descriptions for Local Graph and Local Assets now say they are for local development and built by Coding Koala.
- The CLI status and help show the Optimizely non-affiliation notice. The documentation and package listing use the updated Coding Koala credit and disclaimer. The package listing links to the issue tracker.
- The README says the CLI is made for CMS 13 and has not been tested with CMS 12. It also points to the licence and the list of network connections.

## [1.3.0] - 2026-11-06

### Added
- Linux: real install with install.sh and `lda run all` proven in CI on Ubuntu (8082 and 8083 healthy, clean stop); Windows-only commands say so on Linux; ZIP releases read with bsdtar (libarchive-tools).
- Docker: Dockerfile and compose.yml (ports on 127.0.0.1 only, one named volume, non-root, healthcheck), proven in CI; see docs/docker.md. Connecting a real CMS 13 site is not verified yet.
- Releases require the Linux and Docker CI jobs to pass.

### Changed
- README: tested on Windows, WSL and Linux (Ubuntu, in CI); macOS not verified yet.

## [1.2.2] - 2026-11-06

### Changed
- README: says where it is tested (Windows, WSL); Linux and macOS not verified yet.

## [1.2.1] - 2026-11-05

### Changed
- README: the 43-second demo and a link to the video on YouTube.

## [1.2.0] - 2026-11-04

### Changed
- Licence changed to Apache 2.0; earlier versions stay under the Business Source License 1.1. Versions up to and including 1.1.0 keep that licence. LICENSE.md is now the standard Apache License 2.0 text, and a NOTICE file ships with every package.
- Product name is now "Local Developer Accelerator (LDA), compatible with Optimizely CMS 13" in the documents, installers, first-run notice, hub and terminal output.
- Legal notice: production wording now reads "Not designed or tested for production use. Provided 'as is', without warranties, under sections 7 and 8 of the Apache License 2.0. Nothing here limits rights you have under law that cannot be excluded.".
- README: title and licence lines updated for Apache 2.0.

## [1.1.0] - 2026-10-16

### Added
- One-line installers that always take the latest release: `install.ps1` for Windows (`irm .../releases/latest/download/install.ps1 | iex`, PowerShell 5.1 and 7, no administrator rights) and `install.sh` for macOS/Linux (`curl -fsSL .../releases/latest/download/install.sh | sh`). They check Node.js 24+ and npm (never install Node.js), verify the tarball against `SHA256SUMS` before `npm i -g`, and accept `LDA_VERSION` and `GITHUB_TOKEN`.
- Every release also carries an unversioned `coding-koala-io-accelerator.tgz` (same bytes as the versioned tarball) and both installers, all listed in `SHA256SUMS`, so `releases/latest/download/<name>` links never change.

### Changed
- `lda self-update` installs from the stable latest-release URL when the CLI is not on npm and the release carries the unversioned tarball.

## [1.0.1] - 2026-10-16

### Fixed
- Second and later elevated runs or dry runs failed with "Windows command failed (exit 1)" because re-locking the plans folder needed the audit privilege; permissions are now written without touching audit settings.
- Errors from Windows PowerShell now show the real reason (secrets removed) instead of a generic message.
- `--dry-run` runs every check read-only, marks checks that need admin, and prints the exact fix for refusals (for example a parent folder that other users can modify).
- Paths with 8.3 short names are compared in their long form.
- The CLI version is read from package.json (single source of truth).

## [1.0.0] - 2026-10-16

- Catalogue-driven LDA Local Graph and LDA Local Assets management.
- Verified GitHub/offline releases, batched Windows elevation and legacy adoption.
- Foreground mode, service diagnostics, Ink terminal screen, tray and local hub.
- Development-only notices, privacy documentation and BSL 1.1 licensing.
- Distributed as a tarball on the GitHub release until the npm package is published; `lda self-update` uses npm when the package exists and otherwise the latest GitHub release tarball.
