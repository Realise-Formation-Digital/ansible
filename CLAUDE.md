# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Ansible repository for managing Ubuntu hosts in a Proxmox homelab. Assumes SSH
access with privilege escalation (`become: true`). Playbook execution is
automated via **Semaphore UI**. Full Semaphore setup: `docs/SEMAPHORE.md`.

## Setup

```bash
ansible-galaxy collection install -r requirements.yml
```

**There is no vault.** Non-secret config is plaintext in
`inventory/group_vars/all/main.yml`; secrets come from the environment
(Semaphore Environment, or `local-secrets.yml` + `ADMIN_PASSWORD_HASH` on the CLI).

```bash
cp local-secrets.example.yml local-secrets.yml    # gitignored
export ADMIN_PASSWORD_HASH='$6$...'               # single quotes
```

## Running playbooks (CLI)

```bash
# ONCE per new host: connects as realise with the factory password (needs sshpass)
ansible-playbook bootstrap/main.yml --limit myvm \
  -e ansible_user=realise --ask-pass --ask-become-pass

ansible-playbook first-installation/main.yml --limit myvm
ansible-playbook updates/main.yml
ansible-playbook unifi/reboot.yml -i inventory/localhost.yml \
  -e @local-secrets.yml -e unifi_confirm=true

# dry run / lint
ansible-playbook first-installation/main.yml --check --diff
ansible-lint
```

## Architecture

Playbooks are thin and delegate to **roles** under `roles/`, resolved via
`roles_path = ./roles` in `ansible.cfg` (relative to the repo root, where
Semaphore runs playbooks).

Four entry points:

- **`bootstrap/main.yml`** — run ONCE on a brand-new host. The only playbook that
  authenticates with a password, and the only one that can reach a host where the
  `ansible` service account does not exist yet. Runs `preflight` then `users`.
- **`first-installation/main.yml`** — full setup of a bootstrapped host:
  `preflight` → `update` → `docker` → `packages` → `security` → `users`
- **`updates/main.yml`** — `preflight` + `update`, scheduled via Semaphore.
- **`unifi/reboot.yml`** — reboots UniFi switches across sites via REST API on
  localhost. Uses `inventory/localhost.yml`. Kept flat, not a role.

### Key notes

- **`group_vars/` MUST stay under `inventory/`.** Ansible auto-loads `group_vars/`
  only from the inventory source's directory and the playbook's directory. A
  repo-root `group_vars/` is adjacent to neither and is silently ignored, making
  every variable undefined at runtime. `inventory/group_vars/all/` is loaded for
  both `hosts.yml` and `localhost.yml`. For the same reason the Semaphore
  inventory type must stay **File**, not static/inline.
- **Account model:** `ansible` = service account (locked password, key-only,
  `NOPASSWD` sudo); `realise` = human (password rotated from the factory value
  `realise`, key-only SSH, sudo *with* password); root locked. The sshd drop-in
  sets `AllowUsers ansible realise`. The previous `maintenance` account was
  renamed; removal is opt-in via `users_remove_legacy_maintenance`.
- **Admin password** is supplied pre-hashed as the `ADMIN_PASSWORD_HASH`
  environment variable. Plaintext fallback needs `ADMIN_PASSWORD` plus a **fixed**
  `ADMIN_PASSWORD_SALT`, otherwise `password_hash` draws a new salt every run and
  the password changes every run. The source vars live in
  `inventory/group_vars/all/main.yml`, not in `roles/users/defaults/`, because
  `preflight` validates them and a role's defaults are not visible to an earlier role.
- **`preflight` is tagged `always`** and listed first in every playbook, so
  `--tags` cannot skip the validation gate. It rejects truncated/placeholder SSH
  keys before anything destructive runs.
- **Lockout interlock** in the `users` role slurps `authorized_keys` of *both*
  managed accounts and asserts each has a valid key before writing
  `PasswordAuthentication no`. Checking the connecting user is not enough: at
  bootstrap that user authenticates with a password.
- Role tunables live in each role's `defaults/main.yml`: `packages_list`,
  `packages_list_kvm_guest`, `packages_list_intel_baremetal`,
  `security_ufw_rules`, `security_ssh_port`, `docker_portainer_agent_version`,
  `docker_deploy_portainer_agent`, `update_reboot_allowed`,
  `update_reboot_window_start_hour`/`_end_hour`.
- Docker apt repo via `ansible.builtin.deb822_repository` + keyring at
  `/etc/apt/keyrings/docker.asc`. Requires ansible-core >= 2.15, plus
  `python3-debian` on the target. `community.docker` modules additionally need
  `python3-docker` on the target — both are installed by the `docker` role.
- ufw open ports: 22 (SSH), 3000 (Grafana), 9001 (Portainer Agent), 9090
  (Prometheus), 9100 (node exporter); outgoing 514 UDP/TCP (syslog). Rules are
  applied before the default-deny policy.
- `update` role reboots only when required AND `reboot_allowed` AND inside the
  reboot window (target host local time). Defaults are safe: a schedule passing
  nothing does not reboot.
- `unifi/reboot.yml` requires `-e unifi_confirm=true` and checks
  `meta.rc == 'ok'`, because the UniFi API answers HTTP 200 on failure.
- **Semaphore installs `collections/requirements.yml`, never the root
  `requirements.yml`.** Keep the two in sync. Do not create
  `roles/requirements.yml` — Semaphore installs it with `-p roles --force` and
  would overwrite this repo's own roles.
- `no_log` is scoped to individual secret-bearing tasks only, never a play or
  block: a failed task under `no_log` prints nothing useful and makes the
  Semaphore alert arrive blank. Diagnostics live in a following un-suppressed
  `assert`.
- NTP and timezone in the `packages` role are commented out pending an internal
  NTP server.
