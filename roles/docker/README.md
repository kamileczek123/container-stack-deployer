# This role builds container images for stacks and prunes unused Docker images/volumes

## Introduction

The `docker` role covers the image lifecycle: building a custom image for a stack (tag `build`) and pruning unused images and volumes (tag `prune`, and automatically after undeploy in `redeploy-prune` / `redeploy-all`). It includes the `common` role for per-stack variables.

References:
- Full setup documentation: [docs/](../docs/README.md)
- Stack anatomy: [docs/adding_a_new_stack.md](../docs/adding_a_new_stack.md)

## Role structure

```text
roles/docker/
├── README.md                     # this file
├── defaults/
│   └── main.yml                  # release_registry, release_repository, stack_files_dest_path
├── vars/
│   └── main.yml                  # empty by design (build behaviour is per-stack)
└── tasks/
    ├── main.yml                  # dispatcher: image_build (build), images_prune (prune)
    ├── image_build.yml           # build dirs/templates/files, remove old image, prune cache, build, optional push
    └── images_prune.yml          # prune unused images (older than 10 min) and volumes
```

The role has no `templates/` directory — build contexts live in the inventory repository under `files/<domain_path>/<stack>/build/` (deliberate difference vs. self-contained roles).

## Variables

### Defaults (`defaults/main.yml`)

| Variable | Default | Purpose |
| --- | --- | --- |
| `release_registry` | `""` | registry to push built images to; empty = build locally only (push tasks are skipped) |
| `release_repository` | `""` | repository under the registry; empty = build locally only |
| `stack_files_dest_path` | `{{ hostvars[inventory_hostname].stack_files_dest_path_host \| default('/files') }}` | base directory on the target host; the build context is `{{ stack_files_dest_path }}/{{ stack['name'] }}/build` |

### Per-stack variables (`files/<domain_path>/<stack>/vars.yml`)

`vars/main.yml` is intentionally empty: build behaviour is controlled per stack:

| Variable | Purpose |
| --- | --- |
| `image_name` | image name; built and tagged `{{ image_name }}:{{ release_version }}` |
| `release_version` | image tag to build |
| `build_dirs` | `{path, owner, group, mode}` build directories to create |
| `build_templates` | `{src, dest, owner, group, mode}` templates for the build context |
| `build_files` | `{src, dest, owner, group, mode}` files for the build context |
| `build_args` | arguments passed to `docker build` |

## Task flow

### `image_build.yml` (tag `build`)

1. create `build_dirs` directories,
2. render `build_templates` and copy `build_files` into the build context,
3. remove any existing `{{ image_name }}:{{ release_version }}` image (`docker_image` state absent),
4. prune the Docker builder cache (`docker_prune` builder_cache),
5. build `{{ image_name }}:{{ release_version }}` from `{{ stack_files_dest_path }}/{{ stack['name'] }}/build` with `build_args` (`docker_image` source build),
6. if `release_registry` and `release_repository` are non-empty: push the image as `{{ release_registry }}/{{ release_repository }}/{{ image_name }}:{{ release_version }}` and force-tag + push `:latest`.

### `images_prune.yml` (tags `prune`, `redeploy-prune`, `redeploy-all`)

1. prune unused images not used for more than 10 minutes (`docker_prune`, `images_filters: {dangling: false, until: 10m}`),
2. prune unused volumes.

## Examples

```bash
# Build the image of one stack (locally)
ansible-playbook main.yml -i ./ini/example/host1.ini --tags build --extra-vars '{"containers":["my-stack"]}'

# Build and push to a registry (set in group_vars or extra vars)
ansible-playbook main.yml -i ./ini/example/host1.ini --tags build \
  --extra-vars '{"containers":["my-stack"],"release_registry":"registry.example.com","release_repository":"library"}'

# Prune unused images and volumes on all hosts
ansible-playbook main.yml -i ./ini/hosts.ini --tags prune
```