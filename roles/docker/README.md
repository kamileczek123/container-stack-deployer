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
    ├── image_build.yml           # loop over `builds`: build_path dirs/templates/files, remove old images, prune cache, build, optional push
    └── images_prune.yml          # prune unused images (older than 10 min) and volumes
```

The role has no `templates/` directory — build contexts live in the inventory repository under `files/<domain_path>/<stack>/build/` (deliberate difference vs. self-contained roles).

## Variables

### Defaults (`defaults/main.yml`)

| Variable | Default | Purpose |
| --- | --- | --- |
| `release_registry` | `""` | registry to push built images to; empty = build locally only (push tasks are skipped) |
| `release_repository` | `""` | repository under the registry; empty = build locally only |
| `stack_files_dest_path` | `{{ hostvars[inventory_hostname].stack_files_dest_path_host \| default('/files') }}` | base directory on the target host; each build's context is its own `build_path` (typically under `{{ stack_files_dest_path }}/{{ stack['name'] }}/...`) |

### Per-stack variables (`files/<domain_path>/<stack>/vars.yml`)

`vars/main.yml` is intentionally empty: build behaviour is controlled per stack through a **`builds` list**. Each entry builds and pushes ONE image, so a stack can carry any number of buildable containers (e.g. `runner1/build`, `runner2/build`, each with its own Dockerfile).

| Key | Required | Purpose |
| --- | --- | --- |
| `image_name` | yes | image name; built and tagged `{{ image_name }}:{{ release_version }}` |
| `release_version` | yes | image tag to build |
| `build_path` | yes | host build-context directory; created `root:root 0755` if missing (e.g. `{{ stack_files_dest_path }}/{{ stack['name'] }}/runner1/build`) |
| `build_args` | no | arguments passed to `docker build` |
| `build_templates` | no (defaults to `[]`) | `{src, dest, owner, group, mode}` templates rendered into the build context |
| `build_files` | no (defaults to `[]`) | `{src, dest, owner, group, mode}` files copied into the build context |

> **Stacks without `builds` skip the `build` tag:** every loop task in `image_build.yml` uses `loop: "{{ builds | default([]) }}"` with `when: builds | default([]) | length > 0`, and the template/file maps default missing keys (`map(attribute=..., default=[])`), so a stack that declares no `builds` list is skipped instead of failing the play.

> **`build_args` and the build's own version:** `build_args` cannot reference the entry's `release_version` through Jinja — nested templates inside `builds` are resolved when the loop source is evaluated, before any per-build variable exists. Use a YAML anchor/alias for the version instead (resolved at parse time):
> ```yaml
> builds:
>   - image_name: bounca
>     release_version: &bounca_ver "0.4.5"
>     build_path: "{{ stack_files_dest_path }}/{{ stack['name'] }}/build"
>     build_args:
>       BOUNCA_VERSION: *bounca_ver
>     build_templates: []
>     build_files: []
> ```

## Task flow

### `image_build.yml` (tag `build`)

All tasks loop over the `builds` list (inline — there is no per-build task file):

1. create each build's `build_path` directory (`root:root 0755`),
2. render every build's `build_templates` and copy every build's `build_files` into the build contexts (flattened across `builds`),
3. remove any existing `{{ image_name }}:{{ release_version }}` image for each build (`docker_image` state absent),
4. prune the Docker builder cache once (`docker_prune` builder_cache),
5. build each `{{ image_name }}:{{ release_version }}` from its `build_path` with its `build_args` (`docker_image` source build),
6. if `release_registry` and `release_repository` are non-empty: for each build push `{{ release_registry }}/{{ release_repository }}/{{ image_name }}:{{ release_version }}` and force-tag + push `:latest`.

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