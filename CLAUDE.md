# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is an Ansible repository for managing Ubuntu-based Linux hosts. It targets servers in a homelab/self-hosted environment (Proxmox) and assumes SSH access with privilege escalation (`become: true`). Playbook execution is automated via **Semaphore UI** using the `maintenance` user.

## Setup

Install required Ansible collections before running any playbook:

```bash
ansible-galaxy collection install -r requirements.yml
```

All sensitive variables live in `group_vars/all/vault.yml` (auto-loaded for all hosts). Fill in the values and encrypt before use:

```bash
ansible-vault encrypt group_vars/all/vault.yml
ansible-vault edit group_vars/all/vault.yml   # edit after encryption
```

## Running Playbooks (CLI)

```bash
# Full first installation on new hosts
ansible-playbook first-installation/main.yml --ask-vault-pass

# Routine system updates
ansible-playbook updates/main.yml --ask-vault-pass

# Reboot UniFi switches
ansible-playbook unifi/reboot.yml -i inventory/localhost.yml --ask-vault-pass

# Dry run
ansible-playbook first-installation/main.yml --check --ask-vault-pass

# Lint
ansible-lint
```

## Semaphore UI Setup

### 1. Key Store

Create these entries under **Key Store**:

| Name | Type | Value |
|------|------|-------|
| `maintenance-ssh-key` | SSH Key | Private key paired with `vault_maintenance_ssh_public_key` in vault.yml |
| `vault-password` | Login with password | Password used to encrypt `group_vars/all/vault.yml` |

### 2. Repository

Point Semaphore to this git repository (SSH or HTTPS). Branch: `main`.

### 3. Inventory

Create two inventory entries:

| Name | Type | Path |
|------|------|------|
| `hosts` | File | `inventory/hosts.yml` |
| `localhost` | File | `inventory/localhost.yml` |

### 4. Task Templates

| Template name | Playbook | Inventory | SSH Key | Vault Key |
|---|---|---|---|---|
| Update Systems | `updates/main.yml` | `hosts` | `maintenance-ssh-key` | `vault-password` |
| First Installation | `first-installation/main.yml` | `hosts` | `maintenance-ssh-key` | `vault-password` |
| UniFi Reboot | `unifi/reboot.yml` | `localhost` | *(none)* | `vault-password` |

## Architecture

Playbooks are thin and delegate to **roles** under `roles/`. Roles are resolved
via `roles_path = ./roles` in `ansible.cfg` (relative to the repo root, where
Semaphore runs playbooks).

Three entry points for managed hosts:

- **`first-installation/main.yml`** — Full setup for new hosts. Runs roles in order:
  1. `update` — apt upgrade + conditional reboot
  2. `docker` — Docker CE + Portainer Agent (port 9001)
  3. `packages` — monitoring, diagnostics, and utility tools
  4. `security` — ufw firewall, fail2ban, unattended-upgrades
  5. `users` — `maintenance`/admin users + SSH keys + SSH hardening

- **`updates/main.yml`** — Routine patching only (runs the `update` role), scheduled via Semaphore.

- **`unifi/reboot.yml`** — Reboots UniFi switches across 3 sites via REST API. Runs on localhost, no SSH needed. Uses `inventory/localhost.yml`. Kept as a flat playbook (not a role).

### Key notes

- All secrets in `group_vars/all/vault.yml` — one vault file, one password for Semaphore.
- Role tunables live in each role's `defaults/main.yml` (e.g. `system_packages`, `ufw_rules`, `portainer_agent_version`).
- Docker apt repo added via `ansible.builtin.deb822_repository` + keyring at `/etc/apt/keyrings/docker.asc` (idempotent, no shell). Requires ansible-core ≥ 2.15.
- ufw open ports: 22 (SSH), 3000 (Grafana), 9001 (Portainer Agent), 9090 (Prometheus), 9100 (node exporter); outgoing 514 UDP/TCP (syslog).
- `maintenance` user: passwordless sudo, in `docker` group, SSH key from vault.
- SSH hardening (`users` role) deploys `/etc/ssh/sshd_config.d/99-hardening.conf` and reloads sshd. It sets `PasswordAuthentication no`: both `maintenance` and `vault_admin_user` need keys in vault (`vault_maintenance_ssh_public_key`, `vault_admin_ssh_public_keys`) before a real run, or they lose SSH access (Proxmox console is the fallback).
- Portainer Agent pinned to `2.21.0` in `roles/docker/defaults/main.yml`.
- NTP and timezone in the `packages` role are commented out pending internal NTP server.
