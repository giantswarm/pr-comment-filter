# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Removed

- Remove the `generate-mc` fallback to the `mc-bootstrap` namespace; mc-bootstrap is retired.

## [0.12.0] - 2026-10-21

### Added

- Allow the `giantswarm-release` GitHub App bot (user ID `342014845`) to trigger pipelines by user ID. Configurable with the new `ALLOWED_BOT_USER_IDS` environment variable.

### Fixed

- Adapt to the go-github v92/v93 API (`NewClient` options, `IssueCommentRequest`) so the module builds again.
- Bump `golang.org/x/net` to v0.60.0 and the OpenTelemetry OTLP gRPC and HTTP exporters to v1.45.0 for GO-2026-6505, GO-2026-6603, GO-2026-6610, GO-2026-6611, GO-2026-6612 and GO-2026-6617. GO-2023-1901 in `tektoncd/pipeline` has no fix and is excluded in `.govulncheck-ignore`.

## [0.11.0] - 2026-01-29

### Added

- Support `NAMESPACE` parameter for cross-namespace pipeline routing.
- Add pipeline-specific fallback namespaces (`generate-mc` falls back to `mc-bootstrap`).

### Fixed

- Fix linting issues.

## [0.10.0] - 2024-11-08

### Changed

- Go: Upgrade to v1.23.2.
- Main: Implement pagination.
- Main: Report triggers with unknown arguments.

## [0.9.0] - 2024-09-16

### Changed

- Upgraded Go to v1.23.1
- Upgraded Kubernetes dependencies to latest

## [0.8.1] - 2024-09-05

### Fixed

- Correctly handle user logins with `[bot]` in their name

## [0.8.0] - 2024-08-30

### Added

- Add the GitHub username as a label on the PipelineRun
-
## [0.7.1] - 2024-07-22

### Fixed

- Correctly check for draft

## [0.7.0] - 2024-07-22

### Added

- Handle draft PRs and if triggered from opening add a comment stating that the trigger was ignored

## [0.6.0] - 2024-07-18

## [0.5.0] - 2024-04-05

### Added

- Added gsociprivate-pull-secret imagePullSecret to task run template

## [0.4.1] - 2024-04-04

### Changed

- Update RegEx to support optional whitespace infront of `/run` commands

## [0.4.0] - 2024-03-11

### Changed

- Updated Tekton Pipelines to latest release
- Updated the base Dockerfile to Go v1.22

## [0.3.0] - 2024-02-05

### Changed

- Added `securityContext` to task pod

## [0.2.0] - 2023-12-08

## [0.1.0] - 2023-10-23

## [0.0.1] - 2023-10-18


[Unreleased]: https://github.com/giantswarm/pr-comment-filter/compare/v0.12.0...HEAD
[0.12.0]: https://github.com/giantswarm/pr-comment-filter/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/giantswarm/pr-comment-filter/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/giantswarm/pr-comment-filter/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/giantswarm/pr-comment-filter/compare/v0.8.1...v0.9.0
[0.8.1]: https://github.com/giantswarm/pr-comment-filter/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/giantswarm/pr-comment-filter/compare/v0.7.1...v0.8.0
[0.7.1]: https://github.com/giantswarm/pr-comment-filter/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/giantswarm/pr-comment-filter/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/giantswarm/pr-comment-filter/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/giantswarm/pr-comment-filter/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/giantswarm/pr-comment-filter/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/giantswarm/pr-comment-filter/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/giantswarm/pr-comment-filter/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/giantswarm/pr-comment-filter/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/giantswarm/pr-comment-filter/compare/v0.0.1...v0.1.0
[0.0.1]: https://github.com/giantswarm/pr-comment-filter/releases/tag/v0.0.1
