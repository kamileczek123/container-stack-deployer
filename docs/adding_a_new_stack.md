# Adding a New Stack

Guide for the anatomy of a stack: everything the playbook needs to deploy one stack lives under `files/<domain_path>/<stack>/` in your inventory repository.

## Stack directory

```text
files/<domain_path>/<stack>/
├── docker-compose.yml.j2    # compose definition (Jinja2 template) — required
├── vars.yml                 # per-stack variables — required
├── dot_env.j2               # optional, rendered to <stack>/.env next to the compose file
└── build/                   # optional, Dockerfile context for the build tag
    └── Dockerfile
```

The path contract is enforced by `roles/compose/vars/main.yml` and `roles/common/tasks/variables_load.yml`:

- compose file: `./files/{{ domain_path }}/{{ stack['name'] }}/docker-compose.yml.j2` → rendered to `{{ stack_files_dest_path }}/{{ stack['name'] }}/docker-compose.yml`
- env file: `./files/{{ domain_path }}/{{ stack['name'] }}/dot_env.j2` → rendered to `{{ stack_files_dest_path }}/{{ stack['name'] }}/.env` (only when the source exists)
- stack variables: `./files/{{ domain_path }}/{{ stack['name'] }}/vars.yml`

`domain_path` comes from the host inventory (`ini/<domain>/<host>.ini`, e.g. `example/host1`), and the stack name must match the `name` entry in `group_vars/<domain_path>/stacks.yml`.

## Register the stack

Add the stack to `group_vars/<domain_path>/stacks.yml` (deploy order is top-down):

```yaml
stacks:

  - name: my-stack
    # Releases: <https://github.com/example/my-stack/releases>
    image: registry.example.com/my-stack
    tag: v1.2.3
```

## docker-compose.yml.j2

A Jinja2 template rendered on the target host. `{{ stack['name'] }}`, `{{ stack['image'] }}` and `{{ stack['tag'] }}` are available; Infisical secrets and `stack_envs` are passed to the compose process as environment variables, so use `${SECRET_KEY}` interpolation for them. See the example `files/example/host1/arcane/docker-compose.yml.j2`:

```yaml
services:
  {{ stack['name'] }}:
    image: {{ stack['image'] }}:{{ stack['tag'] }}
    container_name: {{ stack['name'] }}
    hostname: {{ stack['name'] }}
    restart: unless-stopped
    environment:
      - ENCRYPTION_KEY=${my_encryption_key}
    volumes:
      - /files/{{ stack['name'] }}/app/data:/app/data
    ports:
      - "3552:3552"
    networks:
      network-example:
        ipv4_address: 192.168.100.10

networks:
  network-example:
    external: true
```

## vars.yml — full variable list

Per-stack variables (see the examples `files/example/host1/arcane/vars.yml` and `files/example/host2/arcane-agent/vars.yml`):

| Variable | Used by | Purpose |
| --- | --- | --- |
| `stack_dirs` | `compose` (files_install) | list of `{path, owner, group, mode}` directories to create on the target host (skipped when `stack_dirs_create_skip: true`) |
| `stack_templates` | `compose` (files_install) | list of `{src, dest, owner, group, mode}` Jinja2 templates to render onto the host |
| `stack_files` | `compose` (files_install) | list of `{src, dest, owner, group, mode, decrypt}` plain files to copy onto the host |
| `stack_envs` | `compose` (deploy/start/stop) | extra environment variables for the compose process (Infisical secrets are merged into it) |
| `profiles_list` | `compose` (deploy) | compose profiles to activate (`docker compose --profile`) |
| `fetch_stack_files` | `compose` (files_fetch) | list of `{src, dest, encrypt}` files to fetch from the host into the local repository after deploy; entries with `encrypt: true` are encrypted with `ansible-vault` (binary and `ansible.cfg` configurable via the `ansible_vault_bin` / `ansible_config_file` role defaults) |
| `remove_volumes` | `compose` (undeploy) | `true` removes named volumes on `docker compose down` (default `false`) |
| `infisical_secrets` | `common` | list of `{project_id, env_slug, path}` Infisical secret paths to load (see [Secrets Setup](secrets_setup.md)) |
| `backup.stack_home_files` | `backup` | `true` backs up the stack home directory (default `false`) |
| `backup.stack_database` | `backup` | `true` backs up the stack database (default `false`) |
| `backup.db_flavour` | `backup` | database container name; `^pgsql...` uses pg_dump, `^mariadb...` uses mysqldump |
| `backup.db_name` / `backup.db_user` / `backup.db_pass` | `backup` | database credentials for the dump |
| `image_name` | `docker` (build) | image name to build, tagged `{{ image_name }}:{{ release_version }}` |
| `release_version` | `docker` (build) | image tag to build |
| `build_dirs` | `docker` (build) | list of `{path, owner, group, mode}` build directories to create |
| `build_templates` | `docker` (build) | list of `{src, dest, owner, group, mode}` templates for the build context |
| `build_files` | `docker` (build) | list of `{src, dest, owner, group, mode}` files for the build context |
| `build_args` | `docker` (build) | build arguments passed to `docker build` |

Registry push variables `release_registry` and `release_repository` are role defaults (`roles/docker/defaults/main.yml`, empty = build locally only).

## dot_env.j2 (optional)

When `files/<domain_path>/<stack>/dot_env.j2` exists, the `compose` role renders it to `{{ stack_files_dest_path }}/{{ stack['name'] }}/.env` (mode `644`, root:root) next to the compose file; compose picks it up automatically.

## build/Dockerfile (optional, `build` tag)

For stacks with a custom image, put the Dockerfile and context under `files/<domain_path>/<stack>/build/`. The `docker` role's `image_build` tasks create `build_dirs`, copy `build_templates`/`build_files`, remove any existing `{{ image_name }}:{{ release_version }}` image, prune the builder cache, then build from `{{ stack_files_dest_path }}/{{ stack['name'] }}/build` with `build_args`. Set `release_registry`/`release_repository` to also push the image (tagged with both `{{ release_version }}` and `latest`).

## Deploy

```bash
ansible-playbook main.yml -i ./ini/<domain>/<host>.ini --tags deploy --extra-vars '{"containers":["my-stack"]}'
```