# Changelog

All notable changes to this project will be documented in this file. See [release-please](https://github.com/googleapis/release-please) for commit guidelines.

## [0.1.4](https://github.com/capawesome-team/cloud-live-update-action/compare/v0.1.3...v0.1.4) (2026-12-12)


### Features

* accept version names for the native version range of a bundle ([#15](https://github.com/capawesome-team/cloud-live-update-action/issues/15)) ([9d15a4d](https://github.com/capawesome-team/cloud-live-update-action/commit/9d15a4d35ef173aa1aa8ccee602a0d1f3fea6baf))

## [0.1.3](https://github.com/capawesome-team/cloud-live-update-action/compare/v0.1.2...v0.1.3) (2026-11-02)


### Bug Fixes

* update Capawesome CLI to 4.27.3 ([#12](https://github.com/capawesome-team/cloud-live-update-action/issues/12)) ([9c22d72](https://github.com/capawesome-team/cloud-live-update-action/commit/9c22d726a934bc28ff2fffb9d90b37f5103f76e8))

## [0.1.2](https://github.com/capawesome-team/cloud-live-update-action/compare/v0.1.1...v0.1.2) (2026-08-31)


### Bug Fixes

* update CLI version to 4.18.4 ([c34243a](https://github.com/capawesome-team/cloud-live-update-action/commit/c34243a06b863700dc0ac45b5d74680fda879c86))

## [0.1.1](https://github.com/capawesome-team/cloud-live-update-action/compare/v0.1.0...v0.1.1) (2026-07-13)


### Features

* support cloud builds and self-hosted bundles ([bc1af8d](https://github.com/capawesome-team/cloud-live-update-action/commit/bc1af8d6f7ccc4f761fff227c2eb03bd19d0a4ca))

## [0.1.0](https://github.com/capawesome-team/cloud-live-update-action/compare/v0.0.7...v0.1.0) (2026-06-04)


### ⚠ BREAKING CHANGES

* The `commitMessage`, `commitRef` and `commitSha` inputs have
been removed. Use the `gitRef` input instead. See BREAKING.md for details.

Co-Authored-By: Claude Opus 4.8 (1M context) <noreply@anthropic.com>

* fix: escape and mask secrets line-by-line

Address PR review: `::add-mask::` requires escaping `%`/`\r` and only masks
a single line per command, so multi-line PEM private keys leaked into the log.
Add a dedicated "Mask secrets" step that masks each line individually with
proper escaping (add-mask is job-scoped, so it covers all subsequent steps).

Co-Authored-By: Claude Opus 4.8 (1M context) <noreply@anthropic.com>

### Features

* rewrite as composite Bash action and update Capawesome CLI to 4.x ([#8](https://github.com/capawesome-team/cloud-live-update-action/issues/8)) ([37a9015](https://github.com/capawesome-team/cloud-live-update-action/commit/37a9015ec63a0dee70b1ba30f7de2581d6b1f469))

## [0.0.7](https://github.com/capawesome-team/cloud-live-update-action/compare/v0.0.6...v0.0.7) (2025-07-28)

## [0.0.6](https://github.com/capawesome-team/cloud-live-update-action/compare/v0.0.5...v0.0.6) (2025-06-06)


### Bug Fixes

* update CLI version to 1.13.1 ([5126ca1](https://github.com/capawesome-team/cloud-live-update-action/commit/5126ca17b49a90eafc344d227d7d8dd113f7dd7d)), closes [#7](https://github.com/capawesome-team/cloud-live-update-action/issues/7)

## [0.0.5](https://github.com/capawesome-team/cloud-live-update-action/compare/v0.0.4...v0.0.5) (2025-03-18)


### Bug Fixes

* update CLI version to 1.6.2 ([1109b0e](https://github.com/capawesome-team/cloud-live-update-action/commit/1109b0e8837546a5d3bed45b07415cad7ac45cbf))

## [0.0.4](https://github.com/capawesome-team/cloud-live-update-action/compare/v0.0.3...v0.0.4) (2025-03-08)


### Features

* enable git integration ([#5](https://github.com/capawesome-team/cloud-live-update-action/issues/5)) ([623d3eb](https://github.com/capawesome-team/cloud-live-update-action/commit/623d3eb0265c04bccdb500c58070adca8127f7f6))


### Bug Fixes

* improve error handling ([#6](https://github.com/capawesome-team/cloud-live-update-action/issues/6)) ([0ab4a36](https://github.com/capawesome-team/cloud-live-update-action/commit/0ab4a36f6e10f8dbf218abe7b6fd08ce458a30cc))

## [0.0.3](https://github.com/capawesome-team/cloud-live-update-action/compare/v0.0.2...v0.0.3) (2025-01-30)


### Bug Fixes

* update Capawesome CLI to 1.4.0 ([112d953](https://github.com/capawesome-team/cloud-live-update-action/commit/112d953e71ca2e9ad1ee173c8850893d074add3d))

## [0.0.2](https://github.com/capawesome-team/cloud-live-update-action/compare/v0.0.1...v0.0.2) (2024-04-30)

## 0.0.1 (2024-04-30)

Initial release 🎉
