# Target Host Access Setup

Guide for preparing a target host so the Ansible playbook can reach it and manage Docker stacks on it.

## Prerequisites

| Component   | Minimum Version | Notes                                                                  |
|-------------|-----------------|------------------------------------------------------------------------|
| Docker Engine | any recent    | with the Compose plugin (`docker compose` v2)                         |
| Python 3    | 3.x             | required by Ansible (`ansible_python_interpreter: /usr/bin/python3`)  |
| SSH client  | any             | OpenSSH bundled with macOS / Linux, PuTTY on Windows                   |
| SSH keypair | ed25519/rsa     | keypair generated with ssh-keygen (macOS / Linux) or PuTTYgen on Windows |

## Docker Engine and Compose Plugin

The `compose` role deploys stacks with `community.docker.docker_compose_v2`, which drives the Docker CLI Compose v2 plugin. Install Docker Engine following the official documentation for your distribution, then verify:

```bash
docker --version
docker compose version
```

Both commands must succeed for the deployment user. The role also accepts overrides: `ansible_docker_cli` (default `/usr/bin/docker`) and `docker_host` (default `unix:///var/run/docker.sock`).

## Python 3

Ansible executes modules on the target through `/usr/bin/python3` (set in `main.yml`). On Debian/Ubuntu:

```bash
sudo apt-get install -y python3
```

On CentOS/RHEL:

```bash
sudo yum install -y python3
```

The `community.docker` modules additionally need the Docker SDK for Python on the target:

```bash
# Debian/Ubuntu
sudo apt-get install -y python3-docker python3-pip

# CentOS/RHEL
sudo yum install -y python3-docker python3-pip
# or, if the package is unavailable:
sudo pip3 install docker
```

## SSH Access

The playbook connects with `become: true` (see `main.yml`), so the connecting user must be able to escalate privileges (sudo). Make sure your public SSH key, from the machine from which you will be calling this Ansible playbook, is deployed on the target host and that you can connect without a password prompt:

```bash
ssh <user>@<host_ip> -p <port>
```

Deploy the key with `ssh-copy-id`:

```bash
ssh-copy-id -p <port> <user>@<host_ip>
```

## Ansible Inventory

Two inventory example files are provided:

| File | Scope | Hosts |
| --- | --- | --- |
| `ini/hosts.ini` | collection of multiple hosts processed in a batch, example file | host1.example.com, host2.example.com |
| `ini/example/<host>.ini` | single host, example file | one host per file |

Edit the network connection parameters in one or both inventory files so Ansible can reach the target host. The following parameters can be used:

- `ansible_host` - hostname or ip address of the target
- `ansible_port` - ssh port, default `22`
- `ansible_ssh_private_key_file` - path to the private key
- `ansible_ssh_common_args` - extra ssh options, e.g. `'-o StrictHostKeyChecking=no'`

Hosts that should be processed by default belong to the `with_docker` group (the playbook default, see `main.yml`: `hosts: "{{ host | default('with_docker') }}"`). See [Inventory and Host Configuration](inventory_and_host_configuration.md) for the full inventory layout.