# Changelog

All notable changes to this project are documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and releases use
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.0] - 2026-11-29

### Added

- Optional `NGINX_FRONT_CONTROLLER=0` routing for applications that require HTTP 404
  for unknown URLs, with native amd64/arm64 integration regression checks.
- Kubernetes migration example covering port 8080, rootless volume permissions,
  supplemental groups, and application-specific GD font paths.
- A migration guide from richarvey/nginx-php-fpm, a public migration walkthrough,
  and a complete rootless, read-only Docker Compose application example.
- Native CI and release verification of the checked-in Compose example.
- GitHub migration-help and adoption-report forms, a community onboarding guide,
  and a local GitHub traffic/adoption reporting command.

### Changed

- Update the official PHP base to 8.5.13 on Alpine 3.24 and refresh the digest-pinned
  build-only PIE image to 1.6.1 and Dockerfile frontend to 1.29.0.
- Consume nginx 1.30.8 and the current Alpine 3.24 runtime security packages while
  preserving the PHP 8.5, nginx 1.30, and Alpine 3.24 compatibility lines.
- Update dependency-review to 5.0.1, Docker login to 4.8.0, SBOM generation to 0.24.4,
  zizmor-action to 0.9.2 with zizmor 1.33.1, and Trivy to 0.76.2. All Actions retain
  verified full-commit pins; Redis, Kcov, and the pinned shell linters remain current.
- Improve README navigation, positioning, release evidence, and community entry points.
- Align the supported security release line with 0.6.x and document immutable
  security patch releases and the daily main preview policy.
- Check that the security policy supports the current release line during source validation.

### Fixed

- Send nginx bootstrap errors directly to stderr, avoiding permission warnings for
  the system error-log path when running rootless with a read-only filesystem.
- Keep the optional PHP-FPM include glob valid when no application fragments are mounted.
- Preserve the configured HIGH/CRITICAL security threshold when Trivy writes SARIF;
  the action otherwise resets the severity filter and fails on lower-severity findings.
- Apply the same SARIF severity handling to release candidate scans as to regular CI.

## [0.5.0] - 2026-10-23

### Changed

- Upgrade the official PHP image from 8.5.10 to 8.5.12 on Alpine 3.24, retaining
  native amd64 and arm64 support and refreshing Alpine runtime security updates.
- Consume nginx 1.30.6 from Alpine's stable 1.30 package line.
- Refresh the build-only PHP PIE image to 1.5.3 and the Dockerfile frontend to 1.28.0,
  with immutable manifest digests.
- Update Buildx setup to 4.4.1, Docker build/push to 7.4.0, artifact upload/download
  to 7.0.2/8.0.2, and SBOM generation to 0.24.3, retaining full commit pins.
- Update shfmt to 3.14.1 with its verified checksum, Trivy to 0.76.1, and zizmor
  to 1.31.1 with zizmor-action 0.7.1.
- Document two scoped zizmor self-repository audit exceptions while stable
  actionlint 1.7.12 lacks support for GitHub's new `$/` workflow syntax. The
  existing local reusable workflows continue to resolve at the caller's commit.
- Refresh release defaults, validation, integration expectations, and usage examples
  for version 0.5.0. Redis remains at the current stable extension release 6.3.0.
- Describe the CodeOpsMS runtime directly and refresh the repository maintenance checklist
  for ongoing operation after the first stable release.

### Removed

- References to the predecessor project, its startup settings, and unreleased version lines
  from the project documentation.

## [0.4.0] - 2026-09-07

### Added

- Clean, rootless nginx and PHP-FPM implementation based on PHP 8.5.10 and Alpine 3.24.
- Fixed UID/GID 82 runtime, port 8080, PHP-backed health endpoint, validated environment
  configuration, and read-only configuration drop-ins.
- PHP production extension set for common MySQL, PostgreSQL, Redis, internationalization,
  image, archive, and SOAP workloads.
- Native amd64 and arm64 CI, integration tests, 100% first-party configuration coverage,
  vulnerability scanning, SPDX SBOMs, provenance, and attestations.
- Tested-digest GHCR publication, deliberate SemVer releases, and guarded Dependabot
  auto-merge automation.

### Changed

- Pin the available official PHP 8.5.10 multi-architecture image for release validation.
- Verify alternate non-root UID/GID execution and PHP temporary file/session persistence.
- Allow explicit CI candidate publication for external application validation before merge.
- Separate release preparation from publication so application-tested digests are promoted
  without a rebuild.
- Use the image entrypoint, container runtime user settings, dedicated writable volumes,
  and port 8080 when deploying applications.

### Fixed

- Preserve `PATH_INFO` for existing PHP scripts while retaining HTTP 404 for missing scripts.
- Validate PHP-FPM configuration without exposing configured environment values in logs.

[Unreleased]: https://github.com/CodeOpsMS/nginx-php-fpm/compare/0.6.0...HEAD
[0.6.0]: https://github.com/CodeOpsMS/nginx-php-fpm/releases/tag/0.6.0
[0.5.0]: https://github.com/CodeOpsMS/nginx-php-fpm/releases/tag/0.5.0
[0.4.0]: https://github.com/CodeOpsMS/nginx-php-fpm/releases/tag/0.4.0
