# Changelog

Notable changes to this role. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## Unreleased

## 1.1.0 - 2026-12-01

### Added

- A promotion can name its content view version by number (`version`) instead of by environment (`from`), with `force` to promote past the lifecycle path's order, so an earlier version can go back to Test for a rollback. The argument specification refuses a promotion with both or neither.
- A promotion's `description` replaces the promoted version's description, for example with the test summary that cleared it. Set through Katello's API after the promotion, since `theforeman.foreman.content_view_version` sets one only when it publishes; a version that already has it is left alone.

## 1.0.0 - 2026-11-12

### Added

- First release.
- Upload files to Satellite or Foreman Katello repositories with `theforeman.foreman.content_upload`, skipping files already there.
- Publish content views in order when something was uploaded (or always, or never) and promote each new version to lifecycle environments.
- Check each uploaded file is in its repository.
- A `promote` entry point to promote content view versions between lifecycle environments.
- Connection settings from variables or the `FOREMAN_*` environment variables.
- `docs/using-without-galaxy.md`, linked from the README's Installation section: installing the role without Galaxy (git, release archives, requirements files that name their own source), getting its collections with no Galaxy access, keeping a copy on your own git server or artifact store, AWX, Automation Controller and execution environments, and the ansible-core and Python versions it needs.
