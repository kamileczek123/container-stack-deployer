# Inventory and Host Configuration

Guide for building the inventory and per-host configuration that the playbook processes.

## Inventory layout

```text
ini/
├── hosts.ini                 # all example hosts, batch processing
└── example/
    ├── host1.ini             # single host (domain: example, host: host1)
    └── host2.ini             # single host (domain: example, host: host2)
```

`ini/hosts.ini` groups every example host and defines the default processing group:

```ini
[host1_example]
host1.example.com ansible_host=192.0.2.10 ansible_port=22

[host2_example]
host2.example.com ansible_host=192.0.2.11 ansible_port=22

[with_docker:children]
host1_example
host2_example
```

The playbook runs against `hosts: "{{ host | default('with_docker') }}"` (`main.yml`), so:

- without `host` extra var, every host in the `with_docker` group is processed;
- with `--extra-vars '{"host":"host1_example"}'`, only that group is processed.

## Per-host inventory file

`ini/example/host1.ini` shows the full per-host form:

```ini
[host1_example]
host1.example.com ansible_host=192.0.2.10 ansible_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa ansible_ssh_common_args='-o StrictHostKeyChecking=no'

[host1_example:vars]
domain_path=example/host1
stack_files_dest_path_host=/files

[with_docker:children]
host1_example
```

Key variables:

| Variable | Purpose |
| --- | --- |
| `domain_path` | path under `files/` and `group_vars/` for this host: `<domain>/<host>`; used to locate the stack list and the stack definitions |
| `stack_files_dest_path_host` | base directory on the target host where stack files live (default `/files`, see `roles/*/defaults/main.yml`) |

## Host configuration: group_vars

Per-host variables live under `group_vars/<domain_path>/`:

```text
group_vars/example/host1/
├── main.yml        # include_vars: "stacks.yml"
└── stacks.yml      # the stack list of this host
```

`main.yml` is minimal:

```yaml
---

include_vars: "stacks.yml"
```

`stacks.yml` defines the stacks in **deploy order (top-down)**:

```yaml
stacks:

  - name: arcane
    # Releases: <https://github.com/getarcaneapp/arcane/releases>
    image: ghcr.io/getarcaneapp/manager
    tag: v2.17.1
```

Each stack entry needs:

| Key | Purpose |
| --- | --- |
| `name` | stack (and compose project) name; also the directory name under `files/<domain_path>/<stack>/` |
| `image` | container image |
| `tag` | image tag; keep the `# Releases:` link next to it |

The playbook includes `group_vars/{{ domain_path }}/stacks.yml` in pre_tasks (tag `always`) and filters it with the `containers` extra var when given:

```bash
ansible-playbook main.yml -i ini/example/host1.ini --tags deploy --extra-vars '{"containers":["arcane"]}'
```

## Stack definitions

The stack definitions themselves (`docker-compose.yml.j2`, `vars.yml`, optional `dot_env.j2`, `build/Dockerfile`) live under `files/<domain_path>/<stack>/` — see [Adding a New Stack](adding_a_new_stack.md). The example repository ships two: `files/example/host1/arcane/` (manager) and `files/example/host2/arcane-agent/` (headless agent).