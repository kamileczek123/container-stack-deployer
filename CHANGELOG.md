# Changelog

All notable changes to this project are documented in this file. Versions follow semantic
versioning; `latest` is a moving tag on the newest release.

## [1.1.1] - 2026-12-24

### Fixed

- `stack_undeploy` now passes `stack_envs` as the environment of the
  `docker_compose_v2` task (like deploy/start/stop); undeploy of stacks whose
  compose file interpolates `${VAR:?...}` no longer fails with a missing
  variable

## [1.1.0] - 2026-12-08

### Added

- Generic multi-image build via the `builds` list (`roles/docker/tasks/image_build.yml`):
  per-entry `image`, `tag`, `build_templates`, `build_files`, `build_args`, with the
  YAML-anchor pattern for `build_args` (Jinja cannot self-reference `release_version`)
- Example `builds:` snippet and per-entry key table in `docs/adding_a_new_stack.md`

### Changed

- Build variables: flat `image_name` / `release_version` / `build_*` replaced by the
  `builds` list; `docs/adding_a_new_stack.md`, `docs/configure_and_run_playbook.md`
  and `roles/common/README.md` updated to the new schema
- `build_templates` / `build_files` are now optional (default `[]`); stacks without
  `builds` skip the `build` tag instead of failing
- Build dirs are created as `root:root 0755` (per-dir owner/group/mode removed)

## [1.0.0] - 2026-12-08

First stable release.

### Added

- `main.yml` tag dispatcher: build, deploy, undeploy, redeploy, redeploy-prune,
  redeploy-all, configure, fetch, backup, prune
- Roles: `common` (stack vars, Infisical secrets, stack home dir), `compose` (stack
  lifecycle via Compose v2), `docker` (image build, prune), `backup` (files + database)
- Example inventory: two hosts (`ini/`) and two Arcane stacks (`files/example/`)
- Secrets: Infisical Machine Identity (REST API) and legacy Ansible Vault file
- Documentation: `docs/` guides and per-role READMEs
- `meta/main.yml` `galaxy_info.version` kept in sync with the release tag

### Notes

- Undeploy keeps named volumes unless the stack sets `remove_volumes: true`
- `infisical_credentials_file` is opt-in; Vault-only setups need no Infisical file