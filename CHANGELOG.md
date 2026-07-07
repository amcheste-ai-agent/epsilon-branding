# Changelog

All notable changes to this project will be documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Slim CI baseline per the [engineering handbook](https://github.com/amcheste/engineering-handbook): `validate.yml` (markdownlint, offline link check, commit lint, semver suggestion) and `gitleaks.yml`, plus the gitleaks pre-commit hook config.
- `SECURITY.md` upgraded to the standard policy: GitHub private vulnerability reporting, 7-day acknowledge, 30-day resolve.
- Branch-model note in `CONTRIBUTING.md`: this repo runs `main`-only, the deliberate docs-repo bend.

### Changed

- Versioning re-baselined from the dated scheme (`2026.05.0`) to semver. `2026.05.0` was relabeled `0.1.0` below with its original date; `0.1.0` is also the first version that actually gets a git tag.

### Fixed

- Recovered four merged-but-lost commits (em-dash sweeps for prose and HTML, badge stack and CHANGELOG, community files). Their PRs (#2, #3, #4) were merged on 2026-05-06 but the merge commits became unreachable after a subsequent force-push, so `main` silently lost them. Cherry-picked back with original authorship.

## [0.1.0] - 2026-05-06

Originally labeled `2026.05.0` under a dated versioning scheme; relabeled during the semver re-baseline. Same content, same date.

### Added

- Initial public release of Epsilon brand system.
- Avatar set (80, 200, 460, 1024 px circle crops + source SVG).
- Social preview card (1280×640 PNG + HTML source).
- CLI splash banner (PNG + HTML source).
- Full interactive branding kit (HTML).
- Documentation: usage rules, design tokens.
- Dual licensing: CC BY 4.0 for art, MIT for code/documentation.
- Brand-system community files (badges, CHANGELOG, CONTRIBUTING, SECURITY, VERSION).
