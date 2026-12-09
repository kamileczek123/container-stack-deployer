# Secrets Setup

Guide for configuring how sensitive variables reach the stacks: Infisical (preferred) and the legacy Ansible Vault file.

## Infisical (preferred)

The `common` role fetches secrets from an [Infisical](https://infisical.com) server at runtime and registers them as Ansible variables, merged into `stack_envs` used by the compose deployment.

### 1. Machine Identity and credentials file

Create a Machine Identity in your Infisical project and store its credentials in a file on the local workstation. The file must define two variables:

```yaml
infisical_client_id: "<machine-identity-client-id>"
infisical_client_secret: "***"
```

Point the playbook at that file with `infisical_credentials_file` — set it in `group_vars` (the framework sets no default, so the include is skipped when the variable is undefined and Vault-only setups need no Infisical file):

```yaml
infisical_credentials_file: "~/.ansible.infisical-credentials"
```

The playbook includes this file for tags `deploy`, `redeploy`, `redeploy-prune`, `redeploy-all`, `configure` and `backup` (see `main.yml` pre_tasks), but only when the variable is defined.

### 2. Server URL

Set `infisical_url` (role default: `https://infisical.example.com`) to your Infisical server URL, e.g. in `group_vars` or extra vars:

```yaml
infisical_url: "https://infisical.example.com"
```

### 3. Declare secrets per stack

In the stack's `vars.yml` (under `files/<domain_path>/<stack>/`), declare which Infisical paths to load — see the example `files/example/host1/arcane/vars.yml`:

```yaml
infisical_secrets:
  - project_id: "<infisical-project-id>"   # Infisical dashboard > Project Settings > Project ID
    env_slug: "prod"                       # environment slug
    path: "/example/host1/arcane"          # secret path inside the environment
```

For each entry the `common` role (`tasks/infisical_secrets_load.yml`):

1. authenticates against `{{ infisical_url }}/api/v1/auth/universal-auth/login` with the client id/secret (delegated to localhost),
2. fetches raw secrets from `{{ infisical_url }}/api/v3/secrets/raw` for the project/environment/path,
3. registers every secret key as an Ansible variable (`no_log: true`) and merges them into `stack_envs`.

Reference the fetched secrets in `docker-compose.yml.j2` with compose variable interpolation — the secrets are passed to the compose process through `stack_envs` (`environment:` of the `docker_compose_v2` task), so `${SECRET_KEY}` in the compose file resolves at deploy time:

```yaml
environment:
  - ENCRYPTION_KEY=${my_encryption_key}
```

> Note: the Infisical collection is deliberately not used (`requirements.yml` comment) — the native SDK crashes in Ansible forked workers on macOS, so the REST API is called directly via `ansible.builtin.uri`.

## Ansible Vault (legacy)

Sensitive variables can also live in `config/vaultfile.yml`, encrypted with Ansible Vault. The playbook includes this file for tags `deploy`, `redeploy`, `redeploy-prune`, `redeploy-all`, `configure` and `backup` (see `main.yml` pre_tasks).

The repository ships `config/vaultfile.yml` as an **example with plaintext placeholders**. In a real deployment:

1. Encrypt the file:

```bash
ansible-vault encrypt ./config/vaultfile.yml
```

2. Edit it (decrypt, change, re-encrypt):

```bash
ansible-vault edit ./config/vaultfile.yml
```

3. Add a single encrypted string to another file:

```bash
ansible-vault encrypt_string 'secret_string' --name 'variable_name'
```

4. Make sure the vault password file configured in `~/.ansible.cfg` (`vault_password_file`, see [Local Environment Setup](local_environment_setup.md)) contains the password.

Variables defined in the vault file are usable in templates and `vars.yml` like any other variable, e.g. `{{ example_secret_1 }}`.

> Keep the real (encrypted) `config/vaultfile.yml` in your private inventory repository — never commit real secrets to the public framework repository.