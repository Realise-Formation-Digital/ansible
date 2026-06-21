# Home Server Cluster — Ansible

Role-based Ansible to provision and maintain an **Ubuntu** home server cluster:
base packages, security hardening (UFW + fail2ban + unattended-upgrades + SSH
key-only auth), and Docker.

## Layout

```
ansible.cfg              # inventory path, ssh key, become defaults
requirements.yml         # collection dependencies
inventory/
  hosts.yml              # cluster nodes (edit the placeholder IPs)
  group_vars/all/
    vars.yml             # non-secret variables
    vault.yml            # ENCRYPTED password (ansible-vault)
roles/
  common/                # base utility packages + qemu-guest-agent
  security/              # user + SSH key, UFW, fail2ban, unattended-upgrades, sshd hardening
  docker/                # docker-ce install + default containers
site.yml                 # full provision: common -> security -> docker
update.yml               # apt upgrade + conditional reboot + autoremove
```

## Prerequisites

`ansible-core` is **not** installed on this control machine — only
`ansible-lint`. Install it first:

```bash
pipx install --include-deps ansible        # or: sudo apt install ansible
ansible-galaxy collection install -r requirements.yml
```

## 1. Generate the SSH key

```bash
ssh-keygen -t ed25519 -C "marcotribuzio@homelab" -f ~/.ssh/homelab_ed25519
```

This creates `~/.ssh/homelab_ed25519` (private) and `~/.ssh/homelab_ed25519.pub`
(public). `ansible.cfg` already points `private_key_file` at the private key,
and `group_vars/all/vars.yml` points `security_user_pubkey_path` at the public
key. Change those paths if you used a different filename.

## 2. Create and encrypt the password vault

The real secrets file is **git-ignored** — only `vault.yml.example` is tracked.
Copy it, set the real password, then encrypt in place:

```bash
cp inventory/group_vars/all/vault.yml.example inventory/group_vars/all/vault.yml
# edit vault.yml -> set vault_marcotribuzio_password
ansible-vault encrypt inventory/group_vars/all/vault.yml
```

Edit later with `ansible-vault edit inventory/group_vars/all/vault.yml`.
To avoid typing the vault password every run, put it in a file and uncomment
`vault_password_file = .vault_pass` in `ansible.cfg` (`.vault_pass` is
git-ignored).

## 3. Fill in your IPs

Edit `inventory/hosts.yml` — replace the `10.0.0.x` placeholders with your real
node addresses, and adjust the `managers` / `workers` groups to match your
cluster.

## 4. Bootstrap run (first time)

The target still has password auth enabled and no key yet. The `security` role
installs the key **before** disabling password auth, so this one run both sets
up and locks down:

```bash
ansible-playbook site.yml --ask-pass --ask-become-pass --ask-vault-pass
```

> ⚠️ **Avoid lock-out:** before closing this session, open a second terminal
> and confirm `ssh -i ~/.ssh/homelab_ed25519 marcotribuzio@<node>` works. After
> this run, root login and password login over SSH are disabled.

## 5. Subsequent runs

Key auth is automatic from `ansible.cfg`; you only need the vault password:

```bash
ansible-playbook site.yml --ask-vault-pass
```

## Maintenance

```bash
ansible-playbook update.yml --ask-vault-pass
```

Upgrades all packages and reboots a node only if `/var/run/reboot-required`
exists.

## Lint

```bash
ansible-lint
```

## Verify a provisioned node

```bash
ssh -i ~/.ssh/homelab_ed25519 marcotribuzio@<node>   # key login works
sudo ufw status verbose                              # deny incoming, SSH allowed
sudo fail2ban-client status sshd                     # jail active
ssh root@<node>                                      # must be refused
```
