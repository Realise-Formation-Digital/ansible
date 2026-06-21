# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Role-based Ansible project provisioning and maintaining an **Ubuntu** home
server cluster. Three concerns are split into roles — `common` (base packages),
`security` (user/key, firewall, intrusion prevention, auto-updates, SSH
hardening), `docker` (engine + default containers) — orchestrated by `site.yml`.
`update.yml` handles routine package maintenance.

## Commands

```bash
# Prereqs (only ansible-lint is installed here; install ansible-core to run plays)
pipx install --include-deps ansible
ansible-galaxy collection install -r requirements.yml

# First-time bootstrap (password auth still on; pushes key then locks down)
ansible-playbook site.yml --ask-pass --ask-become-pass --ask-vault-pass

# Normal run (key auth from ansible.cfg; vault password only)
ansible-playbook site.yml --ask-vault-pass

# Maintenance: apt upgrade + conditional reboot + autoremove
ansible-playbook update.yml --ask-vault-pass

# Dry run / syntax
ansible-playbook site.yml --check --diff --ask-vault-pass
ansible-playbook site.yml --syntax-check

# Lint (must stay green — profile: production)
ansible-lint

# Vault
ansible-vault edit inventory/group_vars/all/vault.yml
```

`ansible.cfg` sets `inventory = inventory/hosts.yml`, `remote_user =
marcotribuzio`, `private_key_file = ~/.ssh/homelab_ed25519`, and `become = True`
— so no `-i`/`-u`/`-b` flags are needed.

## Architecture

`site.yml` runs `roles: [common, security, docker]` against the `homelab` group.

- **roles/common** — installs `common_base_packages`, enables `qemu-guest-agent`.
- **roles/security** — ordering is deliberate: create user → grant sudo →
  **deploy SSH key** → harden sshd (disable root + password auth) → UFW (deny
  incoming, allow OpenSSH + `security_allowed_ports`) → fail2ban → unattended-
  upgrades. The key is installed *before* password auth is disabled so a single
  bootstrap run never locks you out. Config files are templates with
  `{{ ansible_managed | comment }}` headers and `validate:` where applicable.
- **roles/docker** — Ubuntu docker-ce via signed keyring + apt repo built from
  `ansible_facts['distribution_release']` / `['architecture']` (not hardcoded).
  Adds `docker_users` to the `docker` group, pulls `docker_default_image`,
  creates `docker_container_count` containers via `loop: range(...)`.

## Conventions

- **FQCN everywhere**, every play/task named, role-prefixed variables
  (`common_`, `security_`, `docker_`). `ansible-lint` runs at `profile:
  production` and must pass — keep it at 0 failures.
- **Install roles use `state: present`**, never `latest`. The one exception is
  `update.yml`, which intentionally uses `state: latest` for an explicit
  upgrade (lint-suppressed inline).
- **Secrets**: the `marcotribuzio` password lives in
  `inventory/group_vars/all/vault.yml` (ansible-vault encrypted) as
  `vault_marcotribuzio_password`; `vars.yml` references it indirectly via
  `security_user_password`. The real `vault.yml` is **git-ignored**; only
  `vault.yml.example` (fake value) is tracked. Never commit the plaintext
  password or a vault password file (`.vault_pass` is git-ignored too).
- **Inventory** `inventory/hosts.yml` ships placeholder IPs (`10.0.0.x`) under
  `managers`/`workers` children of `homelab` — edit to real addresses.

## Gotchas

- `ansible`/`ansible-galaxy`/`ansible-playbook` are **not** installed on this
  control machine; only `ansible-lint` is. Lint works; running plays needs
  `ansible-core` installed first.
- SSH-hardening run disables root and password login — verify key login in a
  separate terminal before ending a bootstrap session (see README).
- The docker role adds the primary user to the `docker` group (was a hardcoded
  `realise` user pre-refactor).
