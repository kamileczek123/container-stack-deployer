# container-stack-deployer

Ansible tooling for deploying and managing Docker container stacks on remote hosts via `docker compose` (Compose v2). The repository contains the framework only — four roles (`common`, `compose`, `docker`, `backup`), the `main.yml` playbook, and an example inventory. Your real host inventory, stack definitions and secrets stay in a private repository and are linked through `ansible.cfg` (`roles_path`).

## Prerequisites

**Target hosts:**

- Docker Engine with the Compose plugin (`docker compose` v2)
- Python 3 (`/usr/bin/python3`) — required by Ansible (`ansible_python_interpreter` in `main.yml`)
- SSH access with a deployed public key (key-based authentication, no password prompt)

**Local workstation:**

- Python 3 + pip, Ansible (core) installed in a virtual environment
- `community.docker` and `ansible.posix` collections (`ansible-galaxy collection install -r requirements.yml`)

See [docs/local_environment_setup.md](docs/local_environment_setup.md) and [docs/target_host_access_setup.md](docs/target_host_access_setup.md) for step-by-step setup.

## Repository structure

```text
container-stack-deployer/
├── main.yml                      # playbook: tag dispatcher (build/deploy/undeploy/...)
├── meta/main.yml                 # galaxy_info.version (kept in sync with the release tag)
├── PROJECT.md                    # project brief: problem, decisions, roadmap, glossary
├── CHANGELOG.md                  # release journal
├── requirements.yml              # Ansible collections (community.docker, ansible.posix)
├── requirements.txt              # Python dependencies (see file comments)
├── config/
│   └── vaultfile.yml             # EXAMPLE vault file with plaintext placeholders
├── ini/
│   ├── hosts.ini                 # example inventory (group with_docker:children)
│   └── example/<host>.ini        # example per-host inventories
├── group_vars/
│   └── example/<host>/
│       ├── main.yml              # include_vars: stacks.yml
│       └── stacks.yml            # example stack list (name/image/tag)
├── files/
│   └── example/<host>/<stack>/   # example stack definitions (docker-compose.yml.j2, vars.yml)
├── roles/
│   ├── common/                   # stack variables, Infisical secrets, stack home dir
│   ├── compose/                  # stack lifecycle: deploy/undeploy/configure/fetch
│   ├── docker/                   # image build and prune
│   └── backup/                   # stack files and database backup
└── docs/                         # full documentation (start at docs/README.md)
```

## Playbook tags

Run the playbook with `ansible-playbook main.yml -i <inventory> --tags <tag>`. All tags process the stacks of the host group selected by the `host` variable (default: `with_docker`); narrow the set with `--extra-vars '{"containers":["<stack>"]}'`.

| Tag | What it does |
| --- | --- |
| `build` | Builds the container image of a stack (`build/Dockerfile`), optionally pushes to a registry |
| `deploy` | Renders and installs stack files, deploys the stack via Compose v2, fetches changed files back |
| `undeploy` | Stops and removes the stack (`docker compose down`, optional volume removal) |
| `redeploy` | Undeploy + deploy (reverse order for undeploy) |
| `redeploy-prune` | Redeploy + prune unused images and volumes |
| `redeploy-all` | Undeploy all stacks, prune, then deploy all stacks |
| `configure` | Prepare directories and files only, without deploy/undeploy |
| `fetch` | Fetch stack configuration from the host into the local repository |
| `backup` | Stop the stack, back up its files and/or database, start it again |
| `prune` | Prune unused container images and volumes |

Examples:

```bash
# Deploy one stack on all hosts of the with_docker group
ansible-playbook main.yml -i ini/example/host1.ini --tags deploy --extra-vars '{"containers":["arcane"]}'

# Deploy everything on a single host group
ansible-playbook main.yml -i ini/example/host1.ini --tags deploy --extra-vars '{"host":"host1_example"}'

# Redeploy and prune afterwards
ansible-playbook main.yml -i ini/example/host1.ini --tags redeploy-prune

# Back up files and database of a stack
ansible-playbook main.yml -i ini/example/host1.ini --tags backup --extra-vars '{"containers":["arcane"]}'
```

## Key defaults (compose role)

The `fetch` tag encrypts fetched files with `ansible-vault`; the paths it uses are role defaults, not hardcodes:

| Variable | Default | Purpose |
| --- | --- | --- |
| `ansible_config_file` | `{{ lookup('env', 'HOME') }}/.ansible.cfg` | ansible.cfg used for the vault password lookup |
| `ansible_vault_bin` | `ansible-vault` (from `PATH`) | ansible-vault binary for the encrypt step |

Override them in `group_vars` or with `--extra-vars` when your vault binary or config lives elsewhere (e.g. a virtualenv: `ansible_vault_bin: /opt/ansible/bin/ansible-vault`). Full list of compose defaults: [roles/compose/README.md](roles/compose/README.md).

## Secrets

Two mechanisms are supported (see [docs/secrets_setup.md](docs/secrets_setup.md)):

- **Infisical (preferred)** — a stack's `vars.yml` declares `infisical_secrets` (project id, environment slug, secret path). The `common` role authenticates with a Machine Identity (credentials file defining `infisical_client_id` / `infisical_client_secret`, path in `infisical_credentials_file`) against `infisical_url` and registers the fetched secrets as variables, merged into `stack_envs` for the compose deployment.
- **Ansible Vault (legacy)** — sensitive variables live in `config/vaultfile.yml`, encrypted with `ansible-vault` and decrypted via `vault_password_file` in `~/.ansible.cfg`. The playbook includes this file for `deploy`, `redeploy*`, `configure` and `backup` tags.

## Versioning

Releases follow semantic versioning (`0.1.0`, `0.2.0`, ... `1.0.0` at first stable) plus a moving `latest` tag. `meta/main.yml` (`galaxy_info.version`) is kept in sync with the release tag. Clone a pinned release:

```bash
git clone --branch 1.0.0 https://github.com/kamileczek123/container-stack-deployer.git
```

## Documentation

Full documentation lives in [docs/](docs/README.md) — local environment setup, target host access, secrets, inventory and host configuration, playbook usage, and adding a new stack. Role implementation details are in each role's `README.md` (`roles/common/`, `roles/compose/`, `roles/docker/`, `roles/backup/`).

## License

[MIT](LICENSE)