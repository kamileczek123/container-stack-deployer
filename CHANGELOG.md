# Changelog

All notable changes to this project are documented in this file. Versions follow semantic
versioning; `latest` is a moving tag on the newest release.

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