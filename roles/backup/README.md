# This role backs up stack home directories and stack databases

## Introduction

The `backup` role creates a timestamped backup of a stack's home directory and/or its database on the target host. It stops the stack first (via `compose/tasks/stack_stop.yml`), performs the backup, then starts the stack again (via `compose/tasks/stack_start.yml`), and includes the `common` role for per-stack variables.

References:
- Full setup documentation: [docs/](../docs/README.md)

## Role structure

```text
roles/backup/
├── README.md                     # this file
├── defaults/
│   └── main.yml                  # backup.stack_home_files, backup.stack_database, stack_files_dest_path
├── vars/
│   └── main.yml                  # stack_backup_folder_name, stack_backup_dest
└── tasks/
    ├── main.yml                  # dispatcher: stop -> dir create -> files backup -> db backup -> start
    ├── backup_dir_create.yml     # stat + create the backup directory if missing
    ├── files_backup.yml          # ansible.posix.synchronize of the stack home directory
    └── database_backup.yml       # pg_dump (pgsql*) / mysqldump (mariadb*) + dump log
```

## Variables

### Defaults (`defaults/main.yml`)

| Variable | Default | Purpose |
| --- | --- | --- |
| `backup.stack_home_files` | `false` | back up the stack home directory (`{{ stack_files_dest_path }}/{{ stack['name'] }}/`) |
| `backup.stack_database` | `false` | back up the stack database |
| `stack_files_dest_path` | `{{ hostvars[inventory_hostname].stack_files_dest_path_host \| default('/files') }}` | base directory on the target host where stack files live |

### Role vars (`vars/main.yml`)

| Variable | Value | Purpose |
| --- | --- | --- |
| `stack_backup_folder_name` | `{{ stack['name'] }}_{{ run_timestamp }}` | backup directory name (`run_timestamp` is set in `main.yml` pre_tasks, format `%Y-%m-%d_%H%M%S`) |
| `stack_backup_dest` | `{path: {{ stack_files_dest_path }}/{{ stack_backup_folder_name }}, owner: root, group: root, mode: 775}` | backup directory on the target host |

### Per-stack variables (`files/<domain_path>/<stack>/vars.yml`)

Enable and configure the backup inside the stack's `vars.yml`:

```yaml
backup:
  stack_home_files: true
  stack_database: true
  db_flavour: pgsql-my-stack    # container name; ^pgsql* -> pg_dump, ^mariadb* -> mysqldump
  db_name: my_stack
  db_user: my_stack
  db_pass: "{{ my_stack_db_pass }}"   # from Infisical or the vault file
```

| Variable | Purpose |
| --- | --- |
| `backup.db_flavour` | database container name; the `^pgsql` / `^mariadb` prefix selects the dump tool |
| `backup.db_name` | database name |
| `backup.db_user` | database user |
| `backup.db_pass` | database password |

## Task flow (`tasks/main.yml`)

1. `include_role: common` — per-stack variables (and Infisical secrets, so `db_pass` can come from Infisical),
2. `compose/tasks/stack_stop.yml` — stop the stack (`docker_compose_v2` state stopped),
3. `backup_dir_create.yml` — create `{{ stack_backup_dest.path }}` when missing (only when `backup.stack_home_files` or `backup.stack_database`),
4. `files_backup.yml` — `ansible.posix.synchronize` (archive) of `{{ stack_files_dest_path }}/{{ stack['name'] }}/` into the backup directory (only when `backup.stack_home_files`),
5. `database_backup.yml` — run the dump inside the database container:
   - `db_flavour` matching `^pgsql`: `pg_dump --format=c --blobs` → `<flavour>_<db>_<timestamp>.dump` + `.log` (stderr lines),
   - `db_flavour` matching `^mariadb`: `mysqldump | gzip` → `<flavour>_<db>_<timestamp>.gz` + `.log`,
   - both only when `db_flavour`, `db_name`, `db_user`, `db_pass` are all defined and non-empty,
6. `compose/tasks/stack_start.yml` — start the stack again.

## Examples

```bash
# Back up files and database of one stack
ansible-playbook main.yml -i ./ini/example/host1.ini --tags backup --extra-vars '{"containers":["my-stack"]}'
```

Backups land on the target host under `{{ stack_files_dest_path }}/<stack>_<timestamp>/`, e.g. `/files/my-stack_2026-12-06_143000/`.