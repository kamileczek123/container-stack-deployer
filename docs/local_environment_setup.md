# Local Environment Setup

Guide for configuring a local workstation to run the `container-stack-deployer` playbook against target hosts. It is ready for macOS or Linux; for Windows, the described steps require adjustments.

## Prerequisites

| Component  | Minimum Version | Notes                              |
|------------|-----------------|------------------------------------|
| Python 3   | 3.9+            | required by Ansible                |
| pip        | latest          | Python package manager             |
| Ansible    | 2.14+           | configuration management           |

## Setup Python Virtual Environment

1. Clone this `container-stack-deployer` repository with a release tag, adjust the tag to the specific release you need:

```bash
git clone --branch 1.0.0 https://github.com/kamileczek123/container-stack-deployer.git
```

2. Create and activate a dedicated virtual environment for the project:

```bash
cd container-stack-deployer

python3 -m venv .venv
source .venv/bin/activate
```

## Install Python Packages

Install the packages listed in `requirements.txt`:

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

The roles use only Ansible builtin, `community.docker` and `ansible.posix` modules; the playbook itself needs `ansible-core`, installed with the virtual environment (or system-wide) beforehand:

```bash
pip install ansible
```

## Install Ansible Collections

Install the collections listed in `requirements.yml`:

```bash
ansible-galaxy collection install -r requirements.yml
```

This installs:

| Collection | Purpose |
| --- | --- |
| `community.docker` (>=3.4.0) | provides `docker_compose_v2`, `docker_image` and `docker_prune` modules used by the `compose` and `docker` roles |
| `ansible.posix` (>=1.5.0) | provides the `synchronize` module used by the `backup` role (`files_backup.yml`) |

## Ansible Configuration

The playbook expects Ansible to locate the vault password file automatically (used to decrypt `config/vaultfile.yml`, see [Secrets Setup](secrets_setup.md)).
Create (or verify) `~/.ansible.cfg`:

```ini
[defaults]
vault_password_file = ~/.ansible.vault_container-stack-deployer
```

Then store the vault password in the referenced file:

```bash
echo 'YOUR_VAULT_PASSWORD' > ~/.ansible.vault_container-stack-deployer
chmod 600 ~/.ansible.vault_container-stack-deployer
```

## Linking Your Private Inventory Repository

The public repository contains the framework and an example inventory only. Keep your real inventory (`ini/`, `group_vars/`, `files/`, encrypted `config/vaultfile.yml`) in a private repository and link the roles through `ansible.cfg` in that repository:

```ini
[defaults]
roles_path = roles:../../../github/kamileczek123/container-stack-deployer/roles
```

Then run the playbook from your private repository, pointing at the enclosed `main.yml` (or a symlink to it):

```bash
ansible-playbook <path-to-clone>/main.yml -i ./ini/<domain>/<host>.ini --tags configure --check
```