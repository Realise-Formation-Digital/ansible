<!-- Guidance for AI agents working on this Ansible repo. Mirrors CLAUDE.md. -->
# Repo overview

Ansible repository for provisioning and maintaining Ubuntu-based VMs in a
Proxmox homelab. Each VM runs Docker, managed remotely via a Portainer Agent.
Playbooks are executed by **Semaphore UI** using the `maintenance` user.

# Architecture

Playbooks are thin; logic lives in **roles** under `roles/` (resolved via
`roles_path = ./roles` in `ansible.cfg`, relative to the repo root where
Semaphore runs).

Entry points:

- `first-installation/main.yml` — full setup for new hosts. Runs roles in order:
  `update` → `docker` → `packages` → `security` → `users`.
- `updates/main.yml` — routine patching only. Runs the `update` role.
- `unifi/reboot.yml` — reboots UniFi switches across sites via REST API on
  localhost (no SSH). Uses `inventory/localhost.yml` and `unifi/tasks/reboot_site.yml`.

Roles:

- `update` — apt upgrade (`name: "*"`), reboot if `/var/run/reboot-required`
  exists (`test_command: whoami`), autoremove.
- `docker` — adds the Docker apt repo via `ansible.builtin.deb822_repository`
  + a keyring at `/etc/apt/keyrings/docker.asc` (no shell, idempotent),
  installs docker-ce + plugins, creates the `docker` group, deploys the
  Portainer Agent (version pinned in `defaults/main.yml`).
- `packages` — installs the tools listed in `defaults/main.yml:system_packages`;
  enables qemu-guest-agent and sysstat.
- `security` — fail2ban, ufw (rules looped from `defaults/main.yml:ufw_rules`,
  default-deny incoming), unattended-upgrades.
- `users` — creates `maintenance` (Semaphore, passwordless sudo, docker group)
  and deploys SSH keys; SSH hardening via a validated drop-in
  `/etc/ssh/sshd_config.d/99-hardening.conf` that notifies a `Reload sshd` handler.

# Conventions

- Prefer native modules over `shell`/`command`; keep tasks idempotent.
- Use FQCN for every module (`ansible.builtin.*`, `community.docker.*`,
  `community.general.*`, `ansible.posix.*`).
- Tunables go in each role's `defaults/main.yml`; secrets go in
  `group_vars/all/vault.yml` (ansible-vault encrypted).
- New behavior = new/edited role, not inline playbook tasks.

# Dependencies

- Collections: `community.docker`, `community.general`, `ansible.posix`
  (`ansible-galaxy collection install -r requirements.yml`).
- `deb822_repository` requires ansible-core ≥ 2.15 (or
  `community.general.deb822_repository`).
- Targets are apt-based (Ubuntu) and reached with `become: true`.

# Workflows

- Lint: `ansible-lint`
- Syntax: `ansible-playbook first-installation/main.yml --syntax-check`
- Dry run: `ansible-playbook first-installation/main.yml --check --ask-vault-pass`
- Run: `ansible-playbook updates/main.yml --ask-vault-pass`

# Gotchas

- SSH hardening sets `PasswordAuthentication no`. Both `maintenance` and the
  admin user (`vault_admin_user`) must have keys in vault
  (`vault_maintenance_ssh_public_key`, `vault_admin_ssh_public_keys`) before a
  real run, or they lose SSH access (Proxmox console is the fallback).
- Inventory `inventory/hosts.yml` currently has one host (`test`,
  192.168.100.240); add hosts there.
