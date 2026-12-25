# This role manages the lifecycle of Docker container stacks via docker compose (Compose v2)

## Introduction

The `compose` role deploys, undeploys, configures and fetches container stacks on the target host. Stacks are defined by a `docker-compose.yml.j2` template and a `vars.yml` variable file per stack; the role renders them onto the host and drives `community.docker.docker_compose_v2`.

It includes the `common` role for per-stack variables, Infisical secrets and the stack home directory, and imports `docker/tasks/images_prune.yml` for the `redeploy-prune` / `redeploy-all` tags.

References:
- Full setup documentation: [docs/](../docs/README.md)
- Stack anatomy: [docs/adding_a_new_stack.md](../docs/adding_a_new_stack.md)

## Role structure

```text
roles/compose/
├── README.md                     # this file
├── defaults/
│   └── main.yml                  # stack_dirs_create_skip, stack_files_copy_skip, stack_files_dest_path, ansible_config_file, ansible_vault_bin
├── vars/
│   └── main.yml                  # docker_compose_file / dot_env_file path mappings (see path contract below)
└── tasks/
    ├── main.yml                  # dispatcher, ordered by tag
    ├── stack_stop.yml            # docker_compose_v2 state: stopped
    ├── stack_undeploy.yml        # docker_compose_v2 state: absent (+ remove_orphans, optional remove_volumes)
    ├── stack_deploy.yml          # template compose/.env files, docker_compose_v2 state: present (wait 300s)
    ├── stack_start.yml           # docker_compose_v2 state: present (start existing)
    ├── files_install.yml         # create stack_dirs, render stack_templates, copy stack_files
    ├── files_fetch.yml           # fetch fetch_stack_files from host, optional vault encrypt
    ├── all_stacks_deploy.yml     # redeploy-all: variables_load + home_dir_create + files_install + deploy + fetch
    └── all_stacks_undeploy.yml   # redeploy-all: variables_load + undeploy
```

The role has no `templates/` directory — the compose and env templates live in the inventory repository under `files/<domain_path>/<stack>/` (deliberate difference vs. self-contained roles).

## Path contract: `./files/{{ domain_path }}/<stack>/`

`vars/main.yml` maps the inventory layout to the target host — this is the contract between the role and the inventory repository:

| Variable | `src` (local, inventory repo) | `dest` (target host) |
| --- | --- | --- |
| `docker_compose_file` | `./files/{{ domain_path }}/{{ stack['name'] }}/docker-compose.yml.j2` | `{{ stack_files_dest_path }}/{{ stack['name'] }}/docker-compose.yml` (root:root, mode 644) |
| `dot_env_file` | `./files/{{ domain_path }}/{{ stack['name'] }}/dot_env.j2` | `{{ stack_files_dest_path }}/{{ stack['name'] }}/.env` (root:root, mode 644) |

Both are rendered with `ansible.builtin.template` (`decrypt: no`); the `.env` file is only copied when the source `dot_env.j2` exists (checked with `stat` delegated to localhost). The same `./files/{{ domain_path }}/{{ stack['name'] }}/` prefix is used by `common` for `vars.yml` and by the `docker` role for the build context (`build/` subdirectory).

Consequences:

- `domain_path` must be set per host in the inventory (`ini/<domain>/<host>.ini`, e.g. `example/host1`),
- the stack directory name must equal the `name` key in `group_vars/<domain_path>/stacks.yml`,
- `src` paths are relative to the playbook directory (`playbook_dir`), i.e. the root of your inventory repository.

## Variables

### Defaults (`defaults/main.yml`)

| Variable | Default | Purpose |
| --- | --- | --- |
| `stack_dirs_create_skip` | `false` | when `true`, `files_install` skips directory creation, template rendering and file copying |
| `stack_files_copy_skip` | `false` | reserved skip flag (kept for symmetry with `stack_dirs_create_skip`) |
| `stack_files_dest_path` | `{{ hostvars[inventory_hostname].stack_files_dest_path_host \| default('/files') }}` | base directory on the target host where stack files live |
| `ansible_config_file` | `{{ lookup('env', 'HOME') }}/.ansible.cfg` | local `ansible.cfg` passed as `ANSIBLE_CONFIG` when `files_fetch` encrypts fetched files (must define `vault_password_file` for vault decryption) |
| `ansible_vault_bin` | `ansible-vault` | `ansible-vault` binary used to encrypt fetched files; resolved from `PATH` by default, override with an absolute path |

### Per-stack variables (`files/<domain_path>/<stack>/vars.yml`)

| Variable | Used in | Purpose |
| --- | --- | --- |
| `stack_dirs` | `files_install` | `{path, owner, group, mode}` directories to create |
| `stack_templates` | `files_install` | `{src, dest, owner, group, mode}` templates to render |
| `stack_files` | `files_install` | `{src, dest, owner, group, mode, decrypt}` files to copy |
| `stack_envs` | deploy/start/stop/undeploy | environment for the compose process (Infisical secrets merged in by `common`) |
| `profiles_list` | `stack_deploy` | compose profiles to activate |
| `fetch_stack_files` | `files_fetch` | `{src, dest, encrypt}` files to fetch back into the local repo |
| `remove_volumes` | `stack_undeploy` | remove named volumes on `down` (default `false`) |

### Playbook-level overrides

`ansible_docker_cli` (default `/usr/bin/docker`) and `docker_host` (default `unix:///var/run/docker.sock`) are passed to `docker_compose_v2` when defined.

## Task flow (`tasks/main.yml`)

Ordered by tag (each step `when: stack is defined`, except the `redeploy-all` loops):

1. `include_role: common` — variables, Infisical secrets, home dir
2. `stack_stop` — tags `stop`, `backup`
3. `files_fetch` — tag `fetch` (before undeploy)
4. `stack_undeploy` — tags `undeploy`, `redeploy`, `redeploy-prune`
5. `docker/tasks/images_prune` — tag `redeploy-prune` (prune after undeploy)
6. `files_install` — tags `deploy`, `redeploy`, `redeploy-prune`, `configure`
7. `stack_deploy` — tags `deploy`, `redeploy`, `redeploy-prune`
8. `files_fetch` — tags `deploy`, `redeploy`, `redeploy-prune` (after deploy)
9. `all_stacks_undeploy` (reverse loop) + `docker/tasks/images_prune` + `all_stacks_deploy` — tag `redeploy-all`
10. `stack_start` — tags `start`, `backup`

## Examples

```bash
# Deploy one stack
ansible-playbook main.yml -i ./ini/example/host1.ini --tags deploy --extra-vars '{"containers":["arcane"]}'

# Prepare dirs/files only
ansible-playbook main.yml -i ./ini/example/host1.ini --tags configure --extra-vars '{"containers":["arcane"]}'

# Redeploy everything and prune
ansible-playbook main.yml -i ./ini/example/host1.ini --tags redeploy-all
```