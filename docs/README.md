# container-stack-deployer — Documentation

This documentation guides you through the full setup required to manage Docker container stacks on remote hosts with the Ansible roles enclosed in this repository. It covers local workstation setup, target host prerequisites, secrets delivery, inventory construction, playbook execution and adding new stacks.

## Overview

The `container-stack-deployer` repository contains the deployment framework only: four roles (`common`, `compose`, `docker`, `backup`), the `main.yml` playbook and an example inventory. Your real hosts, stack definitions and secrets live in a private inventory repository linked through `ansible.cfg` (`roles_path`).

The setup follows these sequential steps:

1. **Install Ansible and dependencies on the local environment** — set up a Python virtual environment, install Ansible and the `community.docker` collection, configure the vault password file. See [Local Environment Setup](local_environment_setup.md).

2. **Configure access to target hosts** — install Docker Engine with the Compose plugin and Python 3 on the target host, deploy your SSH public key. See [Target Host Access Setup](target_host_access_setup.md).

3. **Configure secrets delivery** — set up Infisical Machine Identity (preferred) and/or the legacy Ansible Vault file. See [Secrets Setup](secrets_setup.md).

4. **Build the inventory and host configuration** — create `ini/<domain>/<host>.ini` and `group_vars/<domain>/<host>/stacks.yml`. See [Inventory and Host Configuration](inventory_and_host_configuration.md).

5. **Configure and run the playbook** — run `main.yml` with the appropriate tags. See [Configure and Run Playbook](configure_and_run_playbook.md).

6. **Add a new stack** — anatomy of a stack directory under `files/<domain_path>/<stack>/`. See [Adding a New Stack](adding_a_new_stack.md).

7. **Appendix** — implementation documentation of each role: [common](../roles/common/README.md), [compose](../roles/compose/README.md), [docker](../roles/docker/README.md), [backup](../roles/backup/README.md).

## Conclusion

Once all steps are complete, stacks are managed via Ansible tags: `deploy`, `undeploy`, `redeploy`, `redeploy-prune`, `redeploy-all`, `configure`, `fetch`, `backup`, `build` and `prune`. Configuration changes — new stacks, image tags, environment variables, backups — are applied by editing the private inventory and re-running the playbook with the appropriate tag.