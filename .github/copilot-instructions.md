<!-- Guidance for AI agents working on this Ansible repo. Mirrors CLAUDE.md. -->
# Repo overview

Ansible repository for provisioning and maintaining Ubuntu-based VMs in a
Proxmox homelab. Each VM runs Docker, managed remotely via a Portainer Agent.
Playbooks are executed by **Semaphore UI** using the `ansible` service account.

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
- `packages` — installs the tools listed in `defaults/main.yml:packages_list`;
  enables qemu-guest-agent and sysstat.
- `security` — fail2ban, ufw (rules looped from `defaults/main.yml:security_ufw_rules`,
  default-deny incoming), unattended-upgrades.
- `users` — creates `ansible` (service: locked password, key-only, NOPASSWD sudo,
  docker group) and manages `realise` (human: password rotated from the factory
  value, sudo with password)
  and deploys SSH keys; SSH hardening via a validated drop-in
  `/etc/ssh/sshd_config.d/99-hardening.conf` that notifies a `Reload sshd` handler.

# Conventions

- Prefer native modules over `shell`/`command`; keep tasks idempotent.
- Use FQCN for every module (`ansible.builtin.*`, `community.docker.*`,
  `community.general.*`, `ansible.posix.*`).
- Tunables go in each role's `defaults/main.yml`; non-secret config goes in
  `inventory/group_vars/all/main.yml`. There is no vault: secrets come from the
  environment (Semaphore Environment, or `local-secrets.yml` +
  `ADMIN_PASSWORD_HASH` locally).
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
- Dry run: `ansible-playbook first-installation/main.yml --check --diff`
- Run: `ansible-playbook updates/main.yml`
- Preflight only, no side effects:
  `ansible-playbook first-installation/main.yml --limit <host> --tags preflight --check`

# Gotchas

- SSH hardening sets `PasswordAuthentication no` and `AllowUsers`. Both
  `automation_user` and `admin_user` need full public keys in
  `inventory/group_vars/all/main.yml` before a real run. The `preflight` role and
  the `users` role's lockout interlock both refuse to proceed otherwise; without
  them the Proxmox console would be the only way back.
- A brand-new host is NOT reachable as `ansible` — run `bootstrap/main.yml` first,
  authenticating as `realise` with the factory password.
- Inventory `inventory/hosts.yml` currently has one host (`test`); add hosts
  under the `vms` group there.

## Conventions added in the Semaphore refactor

- `group_vars/` lives under `inventory/` and must stay there: Ansible only
  auto-loads it from the inventory source's directory or the playbook's
  directory. A repo-root `group_vars/` is silently ignored.
- There is no vault. Secrets come from the environment (Semaphore Environment,
  or `local-secrets.yml` + `ADMIN_PASSWORD_HASH` locally).
- Accounts: `ansible` (service, locked password, key-only, NOPASSWD sudo) and
  `realise` (human, password rotated from the factory value, sudo with password).
- Every playbook lists the `preflight` role first, tagged `always`. Put new
  validation there, not inline in playbooks.
- Role-level tags: `patch`, `docker`, `packages`, `security`, `users`, `harden`.
  Targeting uses `--limit` or the `target` variable.
- `no_log` goes on the individual secret-bearing task, never on a play or block.
- Add hosts under the `vms` group in `inventory/hosts.yml`.
