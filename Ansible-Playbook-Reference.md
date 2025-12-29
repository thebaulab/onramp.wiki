# Ansible Playbook Reference

This page documents the Ansible playbooks used to manage the baulab.us cluster.

## Overview

Ansible is used to configure all machines in the cluster consistently. Playbooks are stored on `baunames` in:

| Directory | Purpose |
|-----------|---------|
| `/srv/ansible/` | Playbooks for Ubuntu 20.04 machines |
| `/srv/ansible24/` | Playbooks for Ubuntu 24.04 machines |

The inventory of managed hosts is in `/etc/ansible/hosts`.

## Running Ansible

SSH to baunames as a local admin, then:

```bash
cd /srv/ansible

# Run all playbooks on all hosts
ansible-playbook main.yml

# Run on a specific host
ansible-playbook main.yml -l saitama

# Run a specific playbook
ansible-playbook cuda.yml -l gpus

# Dry run (check mode)
ansible-playbook packages.yml --check
```

## Inventory Groups

```ini
[ldapserver]
baunames
baunames24

[webservers]
bauserver
bauserver24

[gpus]
tokyo
karasuno
umibozu
hawaii
karakuri
kyoto
saitama
nagoya.research
hokkaido
andromeda
# ... and more
```

## Playbook Reference

### main.yml

The main playbook that runs all others in sequence:

```yaml
- import_playbook: ldapclient.yml
- import_playbook: localadmin.yml
- import_playbook: autofs.yml
- import_playbook: packages.yml
- import_playbook: eternal.yml
- import_playbook: webserver.yml
- import_playbook: cuda.yml
- import_playbook: nvidiadocker.yml
- import_playbook: miniconda.yml
```

### All Hosts

| Playbook | Description |
|----------|-------------|
| `ldapclient.yml` | Configure SSSD for LDAP authentication |
| `localadmin.yml` | Create local admin accounts (localdavidbau, localarnab) |
| `autofs.yml` | Configure NFS automounting |
| `packages.yml` | Install standard packages (vim, emacs, git, tmux, etc.) |
| `eternal.yml` | Install Eternal Terminal |

### GPU Workstations Only

| Playbook | Description |
|----------|-------------|
| `cuda.yml` | Install NVIDIA drivers and CUDA toolkit |
| `nvidiadocker.yml` | Install Docker with GPU support |
| `miniconda.yml` | Install Miniconda to /opt/miniconda3 |
| `driver.yml` | Fix NVIDIA driver issues |
| `gcloud.yml` | Install Google Cloud SDK |
| `grubipv6.yml` | Disable IPv6 via GRUB |
| `reboot.yml` | Reboot hosts |

### Server-Specific

| Playbook | Description |
|----------|-------------|
| `ldapserver.yml` | Configure LDAP server |
| `webserver.yml` | Install Apache, mod_wsgi, Let's Encrypt |

## Playbook Details

### ldapclient.yml

Configures machines to authenticate via LDAP:

1. Copies CA certificate to `/usr/local/share/ca-certificates/`
2. Installs: sssd, sssd-ldap, ldap-utils, libnss-sss, libpam-sss
3. Deploys `/etc/sssd/sssd.conf`
4. Deploys `/etc/ldap/ldap.conf`
5. Deploys `/etc/nsswitch.conf`
6. Enables pam_mkhomedir for auto home directory creation
7. Restarts SSSD

**Applies to**: All hosts except ldapserver

### localadmin.yml

Creates local admin accounts for emergency access:

1. Creates `localdavidbau` and `localarnab` users
2. Installs SSH public keys
3. Grants passwordless sudo access
4. Disables password login (SSH key only)

**Applies to**: All hosts

### autofs.yml

Configures NFS automounting:

1. Installs autofs package
2. Copies `/etc/auto.master` and `/etc/auto.share`
3. Restarts autofs

**Applies to**: All hosts

### packages.yml

Installs standard development tools:

- Editors: vim, emacs
- Terminals: tmux, screen, mosh, zsh
- Network: openssh-server, curl, aria2
- Monitoring: htop, glances
- Development: git, python3-distutils
- Documentation: texlive-full, pandoc
- Utilities: jq, tree, ncdu, strace, tcpdump

Also removes tracker/tracker-extract (file indexing).

**Applies to**: All hosts

### cuda.yml

Installs NVIDIA drivers and CUDA:

1. Fixes broken apt installations
2. Removes conflicting old drivers
3. Runs `ubuntu-drivers autoinstall`
4. Installs nvidia-cuda-toolkit

**Applies to**: gpus group

### miniconda.yml

Installs Miniconda Python:

- Version: 23.11.0 with Python 3.11
- Location: `/opt/miniconda3`
- Disables auto-update

After installation, users run: `/opt/miniconda3/bin/conda init`

**Applies to**: gpus group

## Common Tasks

### Adding a New Host

1. Get machine on network with Khoury IP
2. Create local admin account manually:
   ```bash
   sudo adduser localdavidbau
   sudo usermod -aG sudo localdavidbau
   ```
3. Copy SSH key from your laptop:
   ```bash
   ssh-copy-id -o ProxyJump=login.khoury.northeastern.edu localdavidbau@newhostname
   ```
4. Add to `/etc/ansible/hosts` on baunames
5. Run ansible:
   ```bash
   ansible-playbook main.yml -l newhostname
   ```

### Updating a GPU Workstation

```bash
ssh baunames
cd /srv/ansible

# Update packages
ansible-playbook packages.yml -l hostname

# Update CUDA (may require reboot)
ansible-playbook cuda.yml -l hostname
ansible-playbook reboot.yml -l hostname
```

### Updating LDAP Client Config

1. Edit files in `/srv/ansible/ldap-client/`
2. Run:
   ```bash
   ansible-playbook ldapclient.yml
   ```

## Configuration Files

### On baunames

| Path | Purpose |
|------|---------|
| `/srv/ansible/` | All playbooks |
| `/srv/ansible/ldap-client/` | SSSD/LDAP client configs |
| `/srv/ansible/slapd-config/` | LDAP server configs |
| `/srv/ansible/pubkeys/` | SSH public keys for admins |
| `/etc/ansible/hosts` | Inventory |

### Distributed to Clients

| File | Purpose |
|------|---------|
| `/etc/sssd/sssd.conf` | SSSD configuration |
| `/etc/ldap/ldap.conf` | LDAP client config |
| `/etc/nsswitch.conf` | Name service switch |
| `/etc/auto.master` | Autofs master map |
| `/etc/auto.share` | Autofs share map |

## GitHub Repository

A backup of ansible scripts is maintained at:
https://github.com/thebaulab/khoury-ansible-scripts

## Related Pages

- [[Server-Administration-Notes]] - Admin overview
- [[LDAP-Server-Administration]] - LDAP details
- [[Network-Architecture]] - Network overview
