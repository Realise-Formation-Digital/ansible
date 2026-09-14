# Homelab Ansible

Ansible automation for provisioning and maintaining Ubuntu virtual machines in a
Proxmox homelab. Each VM runs Docker, managed remotely through a Portainer Agent.
Playbooks are executed both from the CLI and, in production, by **Semaphore UI**.

---

## Table of contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Repository layout](#repository-layout)
- [Accounts](#accounts)
- [Roles](#roles)
- [Variables and secrets](#variables-and-secrets)
- [Inventory](#inventory)
- [Tags](#tags)
- [Running from the CLI](#running-from-the-cli)
- [Semaphore UI](#semaphore-ui)
- [Read before the first run](#read-before-the-first-run)
- [Linting and verification](#linting-and-verification)

---

## Overview

Four entry points:

| Playbook | Purpose | Inventory | Connects as |
|---|---|---|---|
| `bootstrap/main.yml` | **Run once** on a brand-new host | `inventory/hosts.yml` | `realise` + factory password |
| `first-installation/main.yml` | Full setup of a bootstrapped host | `inventory/hosts.yml` | `ansible` (key) |
| `updates/main.yml` | Routine patching only | `inventory/hosts.yml` | `ansible` (key) |
| `unifi/reboot.yml` | Reboot UniFi switches via REST API | `inventory/localhost.yml` | localhost, no SSH |

Playbooks are intentionally thin — all logic lives in **roles** under `roles/`,
resolved via `roles_path = ./roles` in `ansible.cfg`.

`bootstrap/main.yml` runs `preflight` then `users`. It is the only playbook that
authenticates with a password, and the only one that can reach a host where the
`ansible` service account does not exist yet.

`first-installation/main.yml` runs:

1. **preflight** — assert-only validation gate (tagged `always`)
2. **update** — apt upgrade + gated reboot
3. **docker** — Docker CE + Portainer Agent (port 9001)
4. **packages** — monitoring, diagnostics and utility tools
5. **security** — ufw firewall, fail2ban, unattended-upgrades
6. **users** — service/admin accounts, password rotation, SSH hardening

`updates/main.yml` runs `preflight` + `update` and is scheduled by Semaphore.

---

## Requirements

- Ansible core >= **2.15** (required for `ansible.builtin.deb822_repository`).
- The collections in `requirements.yml`:

  ```bash
  ansible-galaxy collection install -r requirements.yml
  ```

  - `community.docker` — Portainer Agent container
  - `community.general` — ufw
  - `ansible.posix` — authorized_key, profile_tasks callback

- `sshpass` on the controller (and in the Semaphore runner image) — only for
  `bootstrap/main.yml`, which authenticates with a password.
- Target hosts: Ubuntu (apt-based), reachable with `become: true`.

No `ansible` locally? `uv tool install "ansible-core>=2.16,<2.19"` and
`uv tool install ansible-lint yamllint`.

---

## Repository layout

```
ansible.cfg                       # inventory, remote_user, roles_path, ssh_args
requirements.yml                  # Galaxy deps (CLI + docs)
collections/requirements.yml      # the copy Semaphore actually installs
local-secrets.example.yml         # CLI stand-in for the Semaphore secrets
.ansible-lint                     # profile: production

docs/SEMAPHORE.md                 # full Semaphore setup guide

inventory/
  hosts.yml                       # managed VMs
  localhost.yml                   # local-only playbooks (UniFi)
  group_vars/all/main.yml         # non-secret config for BOTH inventories

bootstrap/main.yml                # run once per new host (password auth)
first-installation/main.yml       # full provisioning
updates/main.yml                  # routine patching

unifi/
  reboot.yml                      # reboot UniFi switches via API
  tasks/reboot_site.yml           # per-site task file

roles/
  preflight/ tasks/ defaults/ meta/                     # assert-only gate
  update/    tasks/ defaults/ meta/                     # apt upgrade + gated reboot
  docker/    tasks/ defaults/ meta/                     # repo, docker-ce, Portainer Agent
  packages/  tasks/ defaults/ handlers/ meta/           # system packages, sysstat
  security/  tasks/ defaults/ meta/                     # fail2ban, ufw, unattended-upgrades
  users/     tasks/ defaults/ handlers/ templates/ meta/ # accounts + SSH hardening
```

### Why `group_vars/` lives under `inventory/`

Ansible auto-loads `group_vars/` **only** from the directory of the inventory
source and from the directory of the playbook. A `group_vars/` at the repo root
is adjacent to neither `inventory/` nor `bootstrap/`, `first-installation/`,
`updates/`, `unifi/` — so it would be silently ignored and every variable would
be undefined at runtime. `inventory/group_vars/all/` is loaded for **both**
`hosts.yml` and `localhost.yml` from a single copy.

This also means the Semaphore inventory type must stay **File**. A static/inline
inventory materialises a temp file in the repo root, which changes
`inventory_dir` and therefore where the vars are loaded from.

---

## Accounts

| Account | Role | Password | SSH | sudo |
|---|---|---|---|---|
| `ansible` | service — runs every playbook here | **locked** (`!`) | key only (Semaphore Key Store) | `NOPASSWD: ALL` |
| `realise` | human — interactive access, Proxmox console | rotated away from the factory value | key only | `sudo` group, **with** password |
| `root` | — | locked | `PermitRootLogin no` | — |

Both asymmetries are deliberate:

- The service account needs `NOPASSWD` because a non-interactive run cannot
  answer a prompt, but its password is **locked**, so that `NOPASSWD` is only
  reachable by whoever holds the private key.
- The human account keeps sudo behind a password, so a stolen SSH key does not
  grant root by itself. The password serves sudo and the Proxmox console, not SSH
  (`PasswordAuthentication no` stays on).

The sshd drop-in also sets `AllowUsers ansible realise` — no other account can
log in over SSH.

**Password rotation.** Every machine ships with `realise` / password `realise`.
`bootstrap/main.yml` rotates it to a value supplied through the environment:

```bash
# generate once; salt is embedded in the hash, so the task stays idempotent
mkpasswd -m sha-512 -S "$(openssl rand -base64 12 | tr -dc './A-Za-z0-9' | head -c 16)"
export ADMIN_PASSWORD_HASH='$6$...'      # single quotes: do not expand $
```

A plaintext fallback exists (`ADMIN_PASSWORD` + a **fixed** `ADMIN_PASSWORD_SALT`),
but supplying the hash is preferred: no plaintext ever exists, and without a fixed
salt `password_hash` draws a new random salt every run, so the password would
change on every run. The `preflight` role rejects the factory value, passwords
under 16 characters, and a missing or malformed salt.

The previous automation account `maintenance` was renamed to `ansible`. Removing
the old one is opt-in: `users_remove_legacy_maintenance: true` for one cleanup run.

---

## Roles

### preflight
Assert-only, no changes, safe under `--check`. Listed first in every playbook and
tagged `always`, so `--tags docker` cannot skip it. Validates: account vars are
present, every SSH public key is real (rejects truncated keys and placeholders),
the OS is apt-based, and exactly one admin-password source is configured and safe.

`updates/main.yml` passes `preflight_check_admin_password: false` — it does not
touch accounts, so it must not require the password secret.

### update
Upgrades all apt packages, then reboots **only** if `/var/run/reboot-required`
exists **and** `reboot_allowed` is true **and** the target host's local hour is
inside `update_reboot_window_start_hour`..`_end_hour`. A skipped-but-pending
reboot is printed as `REBOOT PENDING` so it is never silently lost. Defaults are
safe: a schedule that passes nothing does not reboot.

### docker
Adds the Docker apt repository the modern, idempotent way — no shell:

- `python3-debian` installed first (`deb822_repository` needs it and it is absent
  from minimal cloud images)
- GPG key via `get_url` to `/etc/apt/keyrings/docker.asc`
- repo registered with `ansible.builtin.deb822_repository` (`suites` from the
  host's Ubuntu codename)
- `docker-ce` + CLI + containerd + buildx/compose plugins
- `python3-docker` + `python3-requests` — the Docker SDK that
  `community.docker.docker_container` requires and that `docker-ce` does not pull
- docker daemon started and enabled
- Portainer Agent on port 9001, gated by `docker_deploy_portainer_agent`

Tunables: `docker_portainer_agent_version` (pinned `2.21.0`),
`docker_portainer_agent_port`, `docker_deploy_portainer_agent`.

### packages
Installs `packages_list` on every host, plus `packages_list_kvm_guest`
(`qemu-guest-agent`) only inside a KVM/QEMU guest and
`packages_list_intel_baremetal` (`intel-microcode`, `iucode-tool`) only on Intel
bare metal — neither is valid everywhere. Enables sysstat collection; the
boot-time `enabled: true` lives in a task, not in the handler, because a handler
would only run it on the single run where the config actually changed.

### security
- **fail2ban** — installed, enabled (default jail protects SSH).
- **ufw** — rules looped from `security_ufw_rules`, applied in order **before**
  default-deny incoming, so the SSH rule is always in place first. Open: 22 (SSH,
  from `security_ssh_port`), 3000 (Grafana), 9001 (Portainer), 9090 (Prometheus),
  9100 (node-exporter); outgoing 514 UDP/TCP (syslog).
- **unattended-upgrades** — installed and enabled.

### users
Creates the two accounts described in [Accounts](#accounts), rotates the admin
password, locks root, optionally removes the legacy `maintenance` account, then
deploys the validated sshd drop-in `/etc/ssh/sshd_config.d/99-hardening.conf` and
reloads sshd via handler.

**Lockout interlock.** Before `PasswordAuthentication no` is written, the role
slurps `~/.ssh/authorized_keys` of **both** managed accounts and asserts each
holds at least one valid key. Checking only the connecting user would not do:
during bootstrap the connecting user authenticates with the factory *password*
and may have no key yet.

---

## Variables and secrets

**There is no vault.** Non-secret configuration is plaintext and reviewable in
`inventory/group_vars/all/main.yml`; secrets come from the environment.

| Variable | Where | Purpose |
|---|---|---|
| `automation_user`, `automation_ssh_public_key` | `group_vars/all/main.yml` | service account + its public key |
| `admin_user`, `admin_ssh_public_keys`, `admin_groups` | `group_vars/all/main.yml` | human account |
| `users_authorized_keys_exclusive`, `users_harden_ssh` | `group_vars/all/main.yml` | rotation / hardening switches |
| `unifi_validate_certs`, `unifi_reboot_console` | `group_vars/all/main.yml` | non-secret UniFi settings |
| `ADMIN_PASSWORD_HASH` | env var (Semaphore Environment) | new admin password, pre-hashed |
| `unifi_host`, `unifi_username`, `unifi_password`, `unifi_sites` | Semaphore Secrets, or `-e @local-secrets.yml` | UniFi API credentials |

SSH **public** keys stay in the repo on purpose: they are public by definition,
and keeping them readable makes the anti-placeholder check reviewable in a PR.

For CLI runs: `cp local-secrets.example.yml local-secrets.yml` (gitignored) and
`export ADMIN_PASSWORD_HASH=...`.

---

## Inventory

`inventory/hosts.yml` — managed VMs, `ansible_user: ansible`. Add hosts under the
`vms` group:

```yaml
all:
  children:
    vms:
      hosts:
        myvm:
          ansible_host: 192.168.x.x
```

`ansible_python_interpreter` is deliberately not pinned: hardcoding it defeats
`interpreter_python = auto_silent`, and on `localhost.yml` it would force a
virtualenv-based run onto the system Python.

---

## Tags

`preflight` (`always`, cannot be skipped) · `patch` / `update` · `docker` ·
`packages` · `security` · `users` · `harden`

```bash
# only re-run the docker and packages roles on one host
ansible-playbook first-installation/main.yml --limit test --tags docker,packages

# touch the accounts but leave sshd alone
ansible-playbook first-installation/main.yml --limit test --tags users --skip-tags harden
```

Targeting is done with `--limit`, or with the `target` variable
(`hosts: "{{ target | default('all') }}"`) which is what Semaphore survey vars set.

---

## Running from the CLI

```bash
# install collections first
ansible-galaxy collection install -r requirements.yml

export ADMIN_PASSWORD_HASH='$6$...'
cp local-secrets.example.yml local-secrets.yml   # then fill it in

# ONCE per new host: connects as realise with the factory password
ansible-playbook bootstrap/main.yml --limit myvm \
  -e ansible_user=realise --ask-pass --ask-become-pass

# full provisioning of a bootstrapped host
ansible-playbook first-installation/main.yml --limit myvm

# routine updates
ansible-playbook updates/main.yml

# reboot UniFi switches (destructive: confirmation required)
ansible-playbook unifi/reboot.yml -i inventory/localhost.yml \
  -e @local-secrets.yml -e unifi_confirm=true

# dry run
ansible-playbook first-installation/main.yml --limit myvm --check --diff
```

---

## Semaphore UI

Full setup guide: **[docs/SEMAPHORE.md](docs/SEMAPHORE.md)** — Key Store,
Environments, inventories, the seven templates with their survey variables,
schedules, alerts, Galaxy dependency paths, first-run sequence and a
symptom-to-fix troubleshooting table.

Three things that bite silently and are covered there:

- **`ANSIBLE_CONFIG=ansible.cfg` is mandatory** in the Semaphore Environment.
  Ansible silently ignores an `ansible.cfg` found in a world-writable cwd, and
  Semaphore works under `/tmp/semaphore/...`. When that triggers you lose
  `remote_user`, `roles_path` (→ `the role 'update' was not found`) and
  `ssh_args` at once, with only a warning.
- **Semaphore never installs the root `requirements.yml`.** It probes
  `collections/requirements.yml` (which this repo provides — keep the two in
  sync) and `roles/requirements.yml`, which must **not** be created here.
- **A schedule does not present the survey.** Per-schedule behaviour comes from
  a dedicated Environment, never from survey answers.

---

## Read before the first run

- **The factory password is identical across the fleet**, so it is one credential
  that opens every machine. Bootstrap every host before treating it as
  production, and delete the `bootstrap-factory` Key Store entry once done.
- **Put the full SSH public keys in `inventory/group_vars/all/main.yml` first.**
  The shipped values are `AAAAREPLACE_WITH_FULL_KEY` placeholders and `preflight`
  will refuse to run until they are real. This is deliberate: the `users` role
  disables password authentication, and a truncated key written verbatim would
  lock you out with only the Proxmox console left.
- **`bootstrap` must not run as `ansible`.** The playbook asserts this: that
  account does not exist yet on a new host.
- **Do not schedule `unifi/reboot.yml`.** It reboots every switch on every site
  and requires `unifi_confirm=true`, so a scheduled run fails by design.

---

## Linting and verification

```bash
ansible-lint                                   # profile: production
yamllint .

# every playbook parses
for pb in bootstrap/main.yml first-installation/main.yml updates/main.yml; do
  ansible-playbook "$pb" --syntax-check; done
ansible-playbook unifi/reboot.yml -i inventory/localhost.yml --syntax-check

# the vars actually load (empty output means group_vars is in the wrong place)
ansible-inventory -i inventory/hosts.yml --host test | grep automation_user
ansible-inventory -i inventory/localhost.yml --host localhost | grep unifi_validate_certs

# ansible.cfg is really being honoured
ansible-config dump --only-changed | grep -E 'ROLES_PATH|REMOTE_USER|FORCE_HANDLERS'

# preflight only, zero side effects
ansible-playbook first-installation/main.yml --limit test --tags preflight --check --diff

# idempotency: the second run must report changed=0
ansible-playbook first-installation/main.yml --limit test | tail -5
```
