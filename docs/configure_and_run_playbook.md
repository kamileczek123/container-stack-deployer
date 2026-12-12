# Configure and Run Playbook

Finally, this guide covers usage of the enclosed `main.yml` playbook to manage Docker container stacks on target hosts.

## How the playbook selects hosts and stacks

- **Hosts**: `hosts: "{{ host | default('with_docker') }}"` — by default every host of the `with_docker` inventory group; narrow with `--extra-vars '{"host":"<group>"}'`.
- **Stacks**: the `stacks` list from `group_vars/{{ domain_path }}/stacks.yml` (deploy order is top-down); narrow with `--extra-vars '{"containers":["<stack>", ...]}'`.
- **Pre_tasks** (before any tag): set `run_timestamp` (for `backup`), include the host's `stacks.yml`, include `config/vaultfile.yml` and the Infisical credentials file (for deploy/redeploy*/configure/backup tags), and build the `stacks_to_process` list.

## Tags

| Tag | Role / tasks | Effect |
| --- | --- | --- |
| `build` | `docker` (`image_build`) | loop over the stack's `builds` list: create each build's `build_path`, copy its `build_templates`/`build_files`, remove the old images, prune builder cache, build each `{{ image_name }}:{{ release_version }}`, optionally push to `release_registry/release_repository`; a stack without `builds` skips the tag |
| `deploy` | `compose` | render `docker-compose.yml` (and `.env` if present), install `stack_dirs`/`stack_templates`/`stack_files`, `docker compose up -d` (wait, 300s timeout), fetch changed files back |
| `undeploy` | `compose` | `docker compose down` (`state: absent`, remove orphans, optional `remove_volumes`) |
| `redeploy` | `compose` | undeploy + deploy (undeploy iterates the stack list in reverse) |
| `redeploy-prune` | `compose` + `docker` | redeploy + prune unused images (older than 10 min) and volumes |
| `redeploy-all` | `compose` | undeploy **all** stacks (reverse order), prune, then deploy **all** stacks |
| `configure` | `compose` | prepare directories and files only — no deploy/undeploy |
| `fetch` | `compose` | fetch `fetch_stack_files` from the host into the local repository (before deploy/undeploy when combined); entries with `encrypt: true` are encrypted locally with `ansible-vault` — the binary and the `ansible.cfg` used come from the `ansible_vault_bin` / `ansible_config_file` defaults in `roles/compose/defaults/main.yml` |
| `backup` | `backup` | stop the stack, create `<stack>_<timestamp>` backup dir, back up stack files and/or database, start the stack again |
| `prune` | `docker` (`images_prune`) | prune unused container images and volumes |

## Examples

Run from your private inventory repository (see [Local Environment Setup](local_environment_setup.md) for the `roles_path` link):

```bash
# Deploy one stack on all with_docker hosts
ansible-playbook main.yml -i ./ini/example/host1.ini --tags deploy --extra-vars '{"containers":["arcane"]}'

# Deploy everything on a single host group
ansible-playbook main.yml -i ./ini/example/host1.ini --tags deploy --extra-vars '{"host":"host1_example"}'

# Redeploy a stack and prune afterwards
ansible-playbook main.yml -i ./ini/example/host1.ini --tags redeploy-prune --extra-vars '{"containers":["arcane"]}'

# Undeploy a stack (keeps volumes unless the stack sets remove_volumes: true)
ansible-playbook main.yml -i ./ini/example/host1.ini --tags undeploy --extra-vars '{"containers":["arcane"]}'

# Prepare dirs/files without touching running containers
ansible-playbook main.yml -i ./ini/example/host1.ini --tags configure --extra-vars '{"containers":["arcane"]}'

# Fetch stack configuration from the host
ansible-playbook main.yml -i ./ini/example/host1.ini --tags fetch --extra-vars '{"containers":["arcane"]}'

# Back up stack files and database (enable backup.stack_home_files / backup.stack_database in the stack vars.yml)
ansible-playbook main.yml -i ./ini/example/host1.ini --tags backup --extra-vars '{"containers":["arcane"]}'

# Build the stack image(s) (uses the builds list from the stack vars.yml — see docs/adding_a_new_stack.md)
ansible-playbook main.yml -i ./ini/example/host1.ini --tags build --extra-vars '{"containers":["arcane"]}'

# Prune unused images and volumes on all hosts
ansible-playbook main.yml -i ./ini/hosts.ini --tags prune

# Dry run
ansible-playbook main.yml -i ./ini/example/host1.ini --tags configure --check
```

## Deploy order

`main.yml` iterates `stacks_to_process` top-down for deploy (dependencies first, as listed in `stacks.yml`) and in reverse for undeploy/redeploy. The `redeploy-all` tag undeploys all stacks in reverse order, prunes, then deploys all stacks in order.

## Secrets at runtime

For `deploy`, `redeploy*`, `configure` and `backup` tags the playbook includes `config/vaultfile.yml` and (when `infisical_credentials_file` is defined) the Infisical credentials file before processing stacks — see [Secrets Setup](secrets_setup.md).