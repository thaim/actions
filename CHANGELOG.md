# Changelog

## [v3.2.1](https://github.com/thaim/actions/compare/v3.2.0...v3.2.1) - 2027-01-02

### Internal Changes
- chore(deps): update aquaproj/aqua-installer action to v4.1.2 by @renovate[bot] in https://github.com/thaim/actions/pull/102
- chore(deps): update aquaproj/aqua-installer action to v4.2.1 by @renovate[bot] in https://github.com/thaim/actions/pull/104
- chore(deps): update amannn/action-semantic-pull-request action to v6.1.5 by @renovate[bot] in https://github.com/thaim/actions/pull/101

## [v3.2.0](https://github.com/thaim/actions/compare/v3.1.0...v3.2.0) - 2026-11-15

### New Features & Bug Fixes
- feat(reusable-release): expose the created tag as a workflow output by @thaim in https://github.com/thaim/actions/pull/100
### Internal Changes
- chore(deps): update amannn/action-semantic-pull-request action to v6.1.2 by @renovate[bot] in https://github.com/thaim/actions/pull/97
- chore(deps): update songmu/tagpr action to v1.22.0 by @renovate[bot] in https://github.com/thaim/actions/pull/96
- chore(deps): update dependency aqua to v2.66.1 by @renovate[bot] in https://github.com/thaim/actions/pull/95
- chore(deps): update release-drafter/release-drafter action to v7.11.0 by @renovate[bot] in https://github.com/thaim/actions/pull/99

## [v3.1.0](https://github.com/thaim/actions/compare/v3.0.0...v3.1.0) - 2026-10-25

### New Features & Bug Fixes
- feat: add run-pinact composite action to enforce full semver version comments by @thaim in https://github.com/thaim/actions/pull/92
- feat: run pinact in reusable-gha-security by @thaim in https://github.com/thaim/actions/pull/94
### Internal Changes
- chore(deps): update aquaproj/aqua-installer action to v4.1.1 by @renovate[bot] in https://github.com/thaim/actions/pull/91
- chore(deps): update songmu/tagpr action to v1.21.4 by @renovate[bot] in https://github.com/thaim/actions/pull/89
- chore(deps): update dependency aqua to v2.65.2 by @renovate[bot] in https://github.com/thaim/actions/pull/90
- chore(deps): update thaim/action-reviewdog-jactionlint action to v0.1.2 by @renovate[bot] in https://github.com/thaim/actions/pull/88

## [v3.0.0](https://github.com/thaim/actions/compare/v2.1.0...v3.0.0) - 2026-10-11

### Breaking Changes
- feat!: lint workflows with jdx/jactionlint through thaim/action-reviewdog-jactionlint by @thaim in https://github.com/thaim/actions/pull/83
### New Features & Bug Fixes
- fix: bump the minor version for feat PRs in reusable-release by @thaim in https://github.com/thaim/actions/pull/75
- fix: resolve jdx/jactionlint default profile findings in workflows and usage examples by @thaim in https://github.com/thaim/actions/pull/84
- feat: add update_semver_tags input to reusable-release by @thaim in https://github.com/thaim/actions/pull/86
### Internal Changes
- chore(deps): update songmu/tagpr action to v1.21.2 by @renovate[bot] in https://github.com/thaim/actions/pull/72
- chore(deps): update release-drafter/release-drafter action to v7.10.0 by @renovate[bot] in https://github.com/thaim/actions/pull/79
- chore(deps): update aquaproj/aqua-installer action to v4.1.0 by @renovate[bot] in https://github.com/thaim/actions/pull/80
- chore(deps): update dependency aqua to v2.64.0 by @renovate[bot] in https://github.com/thaim/actions/pull/81
- refactor: replace the deprecated -fail-on-error of reviewdog with -fail-level=any by @thaim in https://github.com/thaim/actions/pull/85
- chore: update run-ghalint and run-zizmor in reusable-gha-security to PR#85 by @thaim in https://github.com/thaim/actions/pull/87

## [v2.1.0](https://github.com/thaim/actions/compare/v2.0.0...v2.1.0) - 2026-09-23

### New Features & Bug Fixes
- feat: sync monorepo product labels in sync-pr-labels by @thaim in https://github.com/thaim/actions/pull/73
- feat: support per-product releases in monorepos by @thaim in https://github.com/thaim/actions/pull/74
### Internal Changes
- docs: point the usage examples at v2.0.0 by @thaim in https://github.com/thaim/actions/pull/68
- chore(deps): update songmu/tagpr action to v1.20.3 by @renovate[bot] in https://github.com/thaim/actions/pull/70
- chore(deps): update dependency aqua to v2.63.0 by @renovate[bot] in https://github.com/thaim/actions/pull/71

## [v2.0.0](https://github.com/thaim/actions/compare/v1.4.0...v2.0.0) - 2026-08-09

### Breaking Changes
- fix!: add issues read permission to reusable release workflow by @thaim in https://github.com/thaim/actions/pull/64
### New Features & Bug Fixes
- feat: label PRs whose title marks a breaking change with ! by @thaim in https://github.com/thaim/actions/pull/65
- feat: derive the version bump from the ! breaking marker by @thaim in https://github.com/thaim/actions/pull/67
### Internal Changes
- chore(deps): update actions/checkout action to v7.0.1 by @renovate[bot] in https://github.com/thaim/actions/pull/61
- chore(deps): update songmu/tagpr action to v1.20.1 by @renovate[bot] in https://github.com/thaim/actions/pull/60
- chore(deps): update actions/checkout action to v7.0.1 by @renovate[bot] in https://github.com/thaim/actions/pull/66

## [v1.4.0](https://github.com/thaim/actions/compare/v1.3.4...v1.4.0) - 2026-07-05

### New Features & Bug Fixes
- feat: add reusable workflows for PR check and release by @thaim in https://github.com/thaim/actions/pull/47
- feat: enable label-triggered tagpr re-run in reusable-release by @thaim in https://github.com/thaim/actions/pull/48
- feat: add sync-pr-labels composite action by @thaim in https://github.com/thaim/actions/pull/49
- fix: avoid re-applying unchanged labels in reusable-pr-check by @thaim in https://github.com/thaim/actions/pull/52
- fix: restore tagpr default PR body in release template by @thaim in https://github.com/thaim/actions/pull/59
### Internal Changes
- docs: add development workflow and CLAUDE.md by @thaim in https://github.com/thaim/actions/pull/45
- chore: switch labeler and release workflows to reusable by @thaim in https://github.com/thaim/actions/pull/53
- chore(deps): update actions/github-script action to v9 by @renovate[bot] in https://github.com/thaim/actions/pull/51
- chore(deps): update songmu/tagpr action to v1.20.0 by @renovate[bot] in https://github.com/thaim/actions/pull/54
- chore(deps): update actions/checkout action to v6.0.3 by @renovate[bot] in https://github.com/thaim/actions/pull/55
- chore(deps): update aquaproj/aqua-installer action to v4.0.5 by @renovate[bot] in https://github.com/thaim/actions/pull/57
- chore(deps): update actions/checkout action to v7 by @renovate[bot] in https://github.com/thaim/actions/pull/56
- ci: make tagpr release PR title conventional via TAGPR_TEMPLATE_TEXT by @thaim in https://github.com/thaim/actions/pull/58

## [v1.3.4](https://github.com/thaim/actions/compare/v1.3.3...v1.3.4) - 2026-04-18
### New Features & Bug Fixes
- fix: change Show output step condition from failure() to always() by @thaim in https://github.com/thaim/actions/pull/42
- fix: update composite action refs to include show-output fix by @thaim in https://github.com/thaim/actions/pull/44
### Internal Changes
- chore(deps): update songmu/tagpr action to v1.18.3 by @renovate[bot] in https://github.com/thaim/actions/pull/41

## [v1.3.3](https://github.com/thaim/actions/compare/v1.3.2...v1.3.3) - 2026-04-13
### New Features & Bug Fixes
- fix: show tool output when step has continue-on-error by @thaim in https://github.com/thaim/actions/pull/39

## [v1.3.2](https://github.com/thaim/actions/compare/v1.3.1...v1.3.2) - 2026-04-12
### New Features & Bug Fixes
- fix: update run-npm-dependency-policy SHA to include action by @thaim in https://github.com/thaim/actions/pull/37

## [v1.3.1](https://github.com/thaim/actions/compare/v1.3.0...v1.3.1) - 2026-04-12
### New Features & Bug Fixes
- fix: improve error logging in security workflow by @thaim in https://github.com/thaim/actions/pull/35

## [v1.3.0](https://github.com/thaim/actions/compare/v1.2.0...v1.3.0) - 2026-04-12
### New Features & Bug Fixes
- feat: add dependency policy check workflow by @thaim in https://github.com/thaim/actions/pull/33
### Internal Changes
- chore(deps): update songmu/tagpr action to v1.18.2 by @renovate[bot] in https://github.com/thaim/actions/pull/32

## [v1.2.0](https://github.com/thaim/actions/compare/v1.1.0...v1.2.0) - 2026-04-05
### New Features & Bug Fixes
- fix: avoid broken pipe error in zizmor action on push events by @thaim in https://github.com/thaim/actions/pull/20
- feat: continue running all security checks even when one fails by @thaim in https://github.com/thaim/actions/pull/23
### Internal Changes
- docs: add README by @thaim in https://github.com/thaim/actions/pull/18
- chore: update composite action refs to include zizmor fix by @thaim in https://github.com/thaim/actions/pull/21
- ci: categorize release notes and add auto-labeling workflow by @thaim in https://github.com/thaim/actions/pull/22
- ci: configure renovate to skip pending approval by @thaim in https://github.com/thaim/actions/pull/24
- chore(deps): update actions/checkout action to v6 by @renovate[bot] in https://github.com/thaim/actions/pull/25
- ci: ignore self-referencing dependency in renovate by @thaim in https://github.com/thaim/actions/pull/27
- fix: correct tagpr version comment from v1 to v1.17.1 by @thaim in https://github.com/thaim/actions/pull/28
- chore(deps): update songmu/tagpr action to v1.18.0 by @renovate[bot] in https://github.com/thaim/actions/pull/29

## [v1.1.0](https://github.com/thaim/actions/compare/v1.0.2...v1.1.0) - 2026-04-05
- feat: add reviewdog integration for PR inline comments by @thaim in https://github.com/thaim/actions/pull/15
- refactor: split setup-security-tools into individual actions by @thaim in https://github.com/thaim/actions/pull/17

## [v1.0.2](https://github.com/thaim/actions/compare/v1.0.1...v1.0.2) - 2026-04-05
- ci: add security CI workflow by @thaim in https://github.com/thaim/actions/pull/12
- fix: resolve command not found when calling reusable security workflow by @thaim in https://github.com/thaim/actions/pull/14

## [v1.0.1](https://github.com/thaim/actions/compare/v1.0.0...v1.0.1) - 2026-04-04
- fix: remove major version tag update and resolve ghalint violations by @thaim in https://github.com/thaim/actions/pull/10

## [v1.0.0](https://github.com/thaim/actions/commits/v1.0.0) - 2026-04-04
- chore: improve reusable security workflow by @thaim in https://github.com/thaim/actions/pull/1
- feat: introduce aqua and enhance security checks with ghalint and zizmor by @thaim in https://github.com/thaim/actions/pull/2
- feat: add Renovate configuration for automated dependency updates by @thaim in https://github.com/thaim/actions/pull/3
- chore(deps): update actions/checkout action to v6 by @renovate[bot] in https://github.com/thaim/actions/pull/6
- chore(deps): update aquaproj/aqua-installer action to v4.0.4 by @renovate[bot] in https://github.com/thaim/actions/pull/5
- feat: add tagpr-based release workflow for semantic versioning by @thaim in https://github.com/thaim/actions/pull/8
