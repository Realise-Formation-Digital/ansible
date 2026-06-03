# Homelab Ansible

Ansible automation for provisioning and maintaining Ubuntu virtual machines in a
Proxmox homelab. Each VM runs Docker, managed remotely through a Portainer Agent.
Playbooks are executed both from the CLI and, in production, by **Semaphore UI**
using a dedicated `maintenance` user.

---

## Table of contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Repository layout](#repository-layout)
- [Roles](#roles)
- [Variables and secrets (vault)](#variables-and-secrets-vault)
- [Inventory](#inventory)
- [Running from the CLI](#running-from-the-cli)
- [Semaphore UI setup](#semaphore-ui-setup)
- [SSH hardening — read before first run](#ssh-hardening--read-before-first-run)
- [Linting and verification](#linting-and-verification)

---

## Overview

Three entry points:

| Playbook | Purpose | Inventory |
|---|---|---|
| `first-installation/main.yml` | Full setup for a brand-new host | `inventory/hosts.yml` |
| `updates/main.yml` | Routine patching only | `inventory/hosts.yml` |
| `unifi/reboot.yml` | Reboot UniFi switches via REST API (localhost, no SSH) | `inventory/localhost.yml` |

Playbooks are intentionally thin — all logic lives in **roles** under `roles/`,
resolved via `roles_path = ./roles` in `ansible.cfg`.

`first-installation/main.yml` runs the roles in this order:

1. **update** — apt upgrade + conditional reboot
2. **docker** — Docker CE + Portainer Agent (port 9001)
3. **packages** — monitoring, diagnostics and utility tools
4. **security** — ufw firewall, fail2ban, unattended-upgrades
5. **users** — `maintenance`/admin users, SSH keys, SSH hardening

`updates/main.yml` runs only the **update** role and is scheduled by Semaphore.

---

## Requirements

- Ansible (core ≥ **2.15** — required for `ansible.builtin.deb822_repository`).
- The collections listed in `requirements.yml`:

  ```bash
  ansible-galaxy collection install -r requirements.yml
  ```

  - `community.docker` — Portainer Agent container
  - `community.general` — ufw, (timezone)
  - `ansible.posix` — authorized_key

- Target hosts: Ubuntu (apt-based), reachable with `become: true`.
- SSH access with privilege escalation.

---

## Repository layout

```
ansible.cfg                      # defaults: inventory, remote_user, roles_path, pipelining
requirements.yml                 # Galaxy collection dependencies
.ansible-lint                    # lint config (profile: production)

inventory/
  hosts.yml                      # managed VMs
  localhost.yml                  # local-only playbooks (UniFi)

group_vars/all/vault.yml         # ALL secrets (ansible-vault encrypted)

first-installation/main.yml      # full provisioning playbook (roles)
updates/main.yml                 # routine patching playbook (update role)

unifi/
  reboot.yml                     # reboot UniFi switches via API
  tasks/reboot_site.yml          # per-site task file

roles/
  update/    tasks/                         # apt upgrade + reboot + autoremove
  docker/    tasks/  defaults/              # repo, docker-ce, Portainer Agent
  packages/  tasks/  defaults/  handlers/   # system packages, sysstat
  security/  tasks/  defaults/              # fail2ban, ufw, unattended-upgrades
  users/     tasks/  defaults/  handlers/  templates/   # users + SSH hardening
```

---

## Roles

### update
Upgrades all apt packages (`name: "*"`, `state: latest`), reboots only if
`/var/run/reboot-required` exists (`test_command: whoami` confirms the host is
back), then autoremoves orphaned dependencies.

### docker
Adds the Docker apt repository the modern, idempotent way — no shell:

- downloads the GPG key with `get_url` to `/etc/apt/keyrings/docker.asc`
- registers the repo with `ansible.builtin.deb822_repository`
  (`suites` derived from the host's Ubuntu codename)
- installs `docker-ce` + CLI + containerd + buildx/compose plugins (`state: present`)
- creates the `docker` group, adds `vault_admin_user` to it
- deploys the Portainer Agent on port 9001

Tunables in `roles/docker/defaults/main.yml`:
`docker_portainer_agent_version` (pinned `2.21.0`), `docker_portainer_agent_port`.

### packages
Installs the tools in `roles/packages/defaults/main.yml:packages_list`
(node-exporter, qemu-guest-agent, htop, smartmontools, …), enables
qemu-guest-agent, and turns on sysstat collection (handler-driven restart).

### security
- **fail2ban** — installed, enabled (default jail protects SSH).
- **ufw** — rules looped from `security_ufw_rules`, default-deny incoming.
  Open: 22 (SSH), 3000 (Grafana), 9001 (Portainer), 9090 (Prometheus),
  9100 (node-exporter); outgoing 514 UDP/TCP (syslog).
- **unattended-upgrades** — installed and enabled for automatic security patches.

### users
- creates `maintenance` (Semaphore): passwordless sudo (visudo-validated),
  member of `docker` group, SSH key from vault
- deploys the admin user's SSH key
- applies SSH hardening through a validated drop-in
  `/etc/ssh/sshd_config.d/99-hardening.conf`, then reloads sshd via handler

**Key ordering guarantee:** authorized keys are deployed *before* the hardening
drop-in disables password authentication — so a correctly populated vault never
locks you out.

---

## Variables and secrets (vault)

All secrets live in a single encrypted file: `group_vars/all/vault.yml`
(auto-loaded for every host). One file, one password — used both on the CLI and
in Semaphore.

| Variable | Purpose |
|---|---|
| `vault_maintenance_ssh_public_key` | SSH public key for the `maintenance` user |
| `vault_admin_user` | Primary admin username (added to `docker` group) |
| `vault_admin_ssh_public_keys` | List of SSH public keys for the admin user (required before hardening) |
| `vault_unifi_host` / `_username` / `_password` | UniFi console API credentials |
| `vault_unifi_validate_certs` | `false` for self-signed certs |
| `vault_unifi_sites` | List of `{name, id}` sites to reboot |
| `vault_unifi_reboot_console` | Reboot the console itself (default `false`) |

```bash
# generate the maintenance key
ssh-keygen -t ed25519 -C "semaphore"

# encrypt / edit
ansible-vault encrypt group_vars/all/vault.yml
ansible-vault edit group_vars/all/vault.yml
```

---

## Inventory

`inventory/hosts.yml` — managed VMs. Sets `ansible_user: maintenance` and the
Python interpreter for all hosts. Add hosts under the `vms` group:

```yaml
all:
  children:
    vms:
      hosts:
        myvm:
          ansible_host: 192.168.100.x
```

`inventory/localhost.yml` — used only by `unifi/reboot.yml` (runs locally,
no SSH).

---

## Running from the CLI

```bash
# install collections first
ansible-galaxy collection install -r requirements.yml

# full first installation on new hosts
ansible-playbook first-installation/main.yml --ask-vault-pass

# routine updates
ansible-playbook updates/main.yml --ask-vault-pass

# reboot UniFi switches
ansible-playbook unifi/reboot.yml -i inventory/localhost.yml --ask-vault-pass

# dry run
ansible-playbook first-installation/main.yml --check --ask-vault-pass
```

Idempotency check: run `first-installation/main.yml` twice — the second run
should report `changed=0`.

---

## Semaphore UI setup

### 1. Key Store

| Name | Type | Value |
|---|---|---|
| `maintenance-ssh-key` | SSH Key | Private key paired with `vault_maintenance_ssh_public_key` |
| `vault-password` | Login with password | Password used to encrypt `group_vars/all/vault.yml` |

### 2. Repository

Point Semaphore at this git repo (SSH or HTTPS). Branch: `main`.

### 3. Inventory

| Name | Type | Path |
|---|---|---|
| `hosts` | File | `inventory/hosts.yml` |
| `localhost` | File | `inventory/localhost.yml` |

### 4. Task Templates

| Template name | Playbook | Inventory | SSH Key | Vault Key |
|---|---|---|---|---|
| Update Systems | `updates/main.yml` | `hosts` | `maintenance-ssh-key` | `vault-password` |
| First Installation | `first-installation/main.yml` | `hosts` | `maintenance-ssh-key` | `vault-password` |
| UniFi Reboot | `unifi/reboot.yml` | `localhost` | *(none)* | `vault-password` |

> Semaphore runs playbooks from the repo root, so `roles_path = ./roles` in
> `ansible.cfg` makes the roles resolve correctly even though the playbooks live
> in subdirectories. No per-template changes are needed when roles change.

---

## SSH hardening — read before first run

The `users` role deploys `/etc/ssh/sshd_config.d/99-hardening.conf` which sets,
among others, **`PasswordAuthentication no`**. Before running against a real host:

1. Populate `vault_maintenance_ssh_public_key` (already used by Semaphore).
2. Populate `vault_admin_ssh_public_keys` with the admin user's public key(s).
3. Keep the Proxmox VM console available — it is the fallback if you ever lock
   yourself out of SSH.

Keys are injected **before** password auth is disabled (task order in
`roles/users/tasks/main.yml`), so a correct vault never causes a lockout.

If you are not ready to manage the admin key yet, remove the
`PasswordAuthentication no` line from
`roles/users/templates/99-hardening.conf.j2` until keys are in place.

---

## Linting and verification

```bash
ansible-lint                                          # profile: production
ansible-playbook first-installation/main.yml --syntax-check
ansible-playbook updates/main.yml --syntax-check
```
