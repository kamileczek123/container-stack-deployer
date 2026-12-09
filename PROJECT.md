# PROJECT.md

## Problem

Deploying and managing Docker container stacks on remote hosts with Ansible re-solves the
same plumbing every time: tag dispatch, per-stack file layout, secrets delivery, backup.
`container-stack-deployer` extracts that plumbing into a reusable framework, so each
deployment repository carries only its inventory, stack definitions and secrets.

## Considered and Rejected

- One monolithic playbook per deployment — every repo re-forks the same tasks and fixes diverge.
- Self-contained roles with bundled templates — stack files belong to the inventory repo,
  not the framework; the `./files/<domain_path>/<stack>/` contract keeps them decoupled
  (linked via `ansible.cfg` `roles_path`).
- `infisical.vault` collection — its native SDK crashes in Ansible forked workers on macOS;
  the Infisical REST API is called directly via `ansible.builtin.uri` instead.

## Users and Use Cases

- Operator — deploys, redeploys, configures, fetches and backs up stacks on target hosts
  by running `main.yml` with tags from a workstation.
- Maintainer — adds a stack by editing the private inventory repo; no framework change.

## Requirements

### Functional
- [x] Tag dispatcher: build, deploy, undeploy, redeploy, redeploy-prune, redeploy-all,
      configure, fetch, backup, prune
- [x] Per-stack contract: `docker-compose.yml.j2` + `vars.yml` under
      `files/<domain_path>/<stack>/`, rendered to the stack home dir on the host
- [x] Secrets: Infisical (preferred) and legacy Ansible Vault file
- [x] Fetch stack files back to the local repo, optional vault encryption
- [x] Timestamped file/database backup with stack stop/start

### Non-functional
- No secrets in the framework repo (placeholders only)
- Compose v2 only; undeploy keeps volumes unless the stack opts in (`remove_volumes: true`)

## Assumptions

- Target hosts run Docker Engine with the Compose v2 plugin and Python 3 at
  `/usr/bin/python3`; the connecting user has passwordless sudo.
- Real inventory, stacks and secrets live in a private repository linked through
  `ansible.cfg` (`roles_path`); this repo is the framework only.

## Key Decisions

| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-12-08 | Compose v2 module only (`docker_compose_v2`) | Compose v1 is EOL; v1/shell fallbacks removed |
| 2026-12-08 | `infisical_credentials_file` opt-in (no default) | the `is defined` guard must skip the include for Vault-only setups |
| 2026-12-08 | `remove_volumes` defaults to `false` | undeploy must not destroy data the docs do not warn about |
| 2026-12-08 | `ansible_vault_bin` / `ansible_config_file` as role defaults | fetch encryption must not hardcode local paths |

## Roadmap

- 1.0.0 (2026-12-08) — first stable public release: framework, example inventory, docs
- Post-1.0 — CI (ansible-lint + syntax-check), project overlay skill with private-patterns file

## Glossary

- Stack — one containerised application; may consist of multiple containers, with working
  directory and storage under `files/<domain_path>/<stack>/`, plus an entry in the host's
  `stacks.yml`
- `domain_path` — `<domain>/<host>` path locating a host's stacks and files
- Fetch — copying stack configuration from the target host back into the local repo