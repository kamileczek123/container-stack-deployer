# This role loads per-stack variables, Infisical secrets and creates the stack home directory

## Introduction

The `common` role is the shared preparation layer for the other three roles (`compose`, `docker`, `backup` each `include_role: common`). It does three things:

1. loads the per-stack variables file `./files/{{ domain_path }}/{{ stack['name'] }}/vars.yml`,
2. fetches secrets from Infisical (when the stack declares `infisical_secrets` and Infisical credentials are available) and merges them into `stack_envs`,
3. creates the stack home directory on the target host.

It is never invoked directly from `main.yml` — only through the other roles.

References:
- [Infisical universal auth](https://infisical.com/docs/api-reference/universal-auth/login)
- Full setup documentation: [docs/](../docs/README.md)

## Role structure

```text
roles/common/
├── README.md                     # this file
├── defaults/
│   └── main.yml                  # infisical_url, stack_files_dest_path, stack_dest
└── tasks/
    ├── main.yml                  # dispatcher: variables_load, infisical_secrets_load (loop), home_dir_create
    ├── variables_load.yml        # include_vars of the stack's vars.yml
    ├── infisical_secrets_load.yml # authenticate, fetch raw secrets, register as variables, merge into stack_envs
    └── home_dir_create.yml       # stat + create {{ stack_dest.path }} if missing
```

The role has no `templates/` directory — stack templates live in the inventory repository under `files/<domain_path>/<stack>/` (deliberate difference vs. self-contained roles).

## Variables

### Defaults (`defaults/main.yml`)

| Variable | Default | Purpose |
| --- | --- | --- |
| `infisical_url` | `https://infisical.example.com` | Infisical server URL; override per environment in `group_vars` |
| `infisical_credentials_file` | *(no default — opt-in)* | file defining `infisical_client_id` / `infisical_client_secret` (Machine Identity); set in `group_vars` to enable the credentials include, skipped when undefined |
| `stack_files_dest_path` | `{{ hostvars[inventory_hostname].stack_files_dest_path_host \| default('/files') }}` | base directory on the target host where stack files live |
| `stack_dest` | `{path: <stack_files_dest_path>/<stack name>, owner: root, group: root, mode: 775}` | stack home directory on the target host |

### Per-stack variables (`files/<domain_path>/<stack>/vars.yml`)

Loaded by `variables_load.yml`; see [docs/adding_a_new_stack.md](../docs/adding_a_new_stack.md) for the full list (`stack_dirs`, `stack_templates`, `stack_files`, `stack_envs`, `profiles_list`, `fetch_stack_files`, `remove_volumes`, `infisical_secrets`, `backup.*`, `builds` — the list of per-image build entries for the `docker` role's `build` tag).

### Infisical secrets

`infisical_secrets_load.yml` runs per entry of `infisical_secrets` (list of `{project_id, env_slug, path}`), only when `infisical_client_id` is defined:

1. POST `{{ infisical_url }}/api/v1/auth/universal-auth/login` with the client credentials (delegated to localhost, no become),
2. GET `{{ infisical_url }}/api/v3/secrets/raw` for the project/environment/path with the bearer token,
3. `set_fact` every `secretKey`/`secretValue` pair as an Ansible variable (`no_log: true`),
4. merge all secrets into `stack_envs` (combined with any existing `stack_envs` from `vars.yml`).

## Task flow (`tasks/main.yml`)

| Task file | Tags | Notes |
| --- | --- | --- |
| `variables_load.yml` | build, deploy, undeploy, redeploy, redeploy-prune, configure, fetch, backup | always first |
| `infisical_secrets_load.yml` | same as above | looped over `infisical_secrets`; skipped when the list is empty or credentials are undefined |
| `home_dir_create.yml` | build, deploy, redeploy, redeploy-prune | creates `{{ stack_dest.path }}` only when missing |

## Example

Minimal `vars.yml` of a stack that loads one Infisical path:

```yaml
---

remove_volumes: false

infisical_secrets:
  - project_id: "<infisical-project-id>"
    env_slug: "prod"
    path: "/example/host1/my-stack"

stack_envs:

stack_dirs:
- path: "{{ stack_files_dest_path }}/{{ stack['name'] }}/app/data"
  owner: 65532
  group: 65532
  mode: "755"
```