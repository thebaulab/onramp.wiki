# Network Architecture

This page documents the network infrastructure for the baulab.us cluster at Khoury College.

## Overview

```
                           INTERNET
                              │
              ┌───────────────▼───────────────────┐
              │   login.khoury.northeastern.edu   │
              │         (Jump Host)               │
              └──────────────┬────────────────────┘
                             │ SSH
    ═════════════════════════╪═════════════════════════════════════
              Khoury Internal Network (10.200.0.0/16)
    ═════════════════════════╪═════════════════════════════════════
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│   baunames    │    │   baushare    │    │   bauserver   │
│ 10.200.205.143│    │ 10.200.205.57 │    │ 10.200.205.142│
├───────────────┤    ├───────────────┤    ├───────────────┤
│ • LDAP Server │    │ • NFS Server  │    │ • Apache Web  │
│ • Ansible Hub │    │ • 84TB total  │    │ • baulab.us   │
│ • phpLDAPadmin│    │ • /share/*    │    │ • shell.baulab│
└───────────────┘    └───────────────┘    └───────────────┘
        │                    │
        │ LDAP Auth          │ NFS
        ▼                    ▼
┌─────────────────────────────────────────────────────────┐
│              GPU Workstations (~25 machines)            │
│  tokyo, osaka, karakuri, nagoya, hakone, etc.           │
└─────────────────────────────────────────────────────────┘
```

## Infrastructure Servers

| Server | IP | Role |
|--------|-----|------|
| baunames | 10.200.205.143 | LDAP server, Ansible controller, phpLDAPadmin |
| baunames24 | 10.200.205.100 | New LDAP server (Ubuntu 24.04) |
| bauserver | 10.200.205.142 | Web server (baulab.us), shell.baulab.us |
| bauserver24 | 10.200.205.111 | New web server (Ubuntu 24.04) |
| baushare | 10.200.205.57 | Primary NAS (Synology) - /share/u, /share/projects |
| baunas24 | 10.200.204.169 | Secondary NAS - /share/datasets |

## GPU Workstations

| Hostname | IP | GPU | Primary User |
|----------|-----|-----|--------------|
| tokyo | 10.200.205.97 | A6000 | Eric |
| karasuno | 10.200.205.139 | A6000 | Koyena |
| umibozu | 10.200.205.169 | A6000 | Arnab |
| hawaii | 10.200.205.185 | A6000 | Nikhil |
| karakuri | 10.200.205.17 | A6000 | Shared |
| kyoto | 10.200.205.136 | 2x A6000 | Masters/Shared |
| saitama | 10.200.205.49 | 2x A6000 | Shared |
| hokkaido | 10.200.205.103 | A6000 | Shared |
| andromeda | 10.200.205.162 | A6000 | Alex |
| ei | 129.10.112.50 | A6000 | David A |
| kobe | 10.200.205.179 | A6000 | Rohit |
| macondo | 10.200.205.25 | A6000 | Sheridan |
| naoshima | 10.200.204.124 | A6000 | Hendrik |
| bippu | 10.200.205.70 | A6000 | Visiting |
| osaka | 10.200.205.9 | A6000 | Michael |
| hamada | 10.200.205.141 | A6000 | NDIF team |
| kumamoto | 10.200.205.184 | A6000 | Adam |
| fukuyama | 10.200.205.56 | A6000 | NDIF team |
| sendai | 10.200.205.47 | A6000 | Shared |
| cancun | 10.200.206.177 | A6000 | Can |
| kameoka | 10.200.206.178 | A6000 | Shared |
| kawasaki | 10.200.206.66 | A6000 | Andy |
| sapporo | 10.200.205.29 | A6000 | - |

### Remote GPU Servers (MGHPCC)

These machines are at the Massachusetts Green High Performance Computing Center in Holyoke:

| Hostname | IP | GPU | Notes |
|----------|-----|-----|-------|
| nagoya | 10.201.22.179 | 8x A100 | Shared - use local /disk |
| hakone | 10.201.16.108 | 8x A100 | Shared - use local /disk |

See [[Using-Nagoya]] for tips on these remote machines.

## Storage Architecture

### NAS Servers

| Server | Capacity | Used | Mount Points |
|--------|----------|------|--------------|
| baushare | 84TB | 98% | /share/u, /share/projects, /share/backup |
| baunas24 | 98TB | 56% | /share/datasets |

**WARNING**: baushare is at 98% capacity! Use baunas24 for large datasets.

### Mount Points

All machines automount NFS shares under `/share/`:

| Path | NFS Source | Purpose |
|------|------------|---------|
| `/share/u/` | baushare:/volume1/u | User home directories |
| `/share/projects/` | baushare:/volume1/projects | Shared projects |
| `/share/backup/` | baushare:/volume1/backup | System backups |
| `/share/datasets/` | baunas24:/volume1/datasets | Large datasets |

See [[NFS-Storage-Administration]] for details.

## Authentication Flow

All machines authenticate users via LDAP:

1. User attempts login (SSH, console, etc.)
2. SSSD on client queries baunames LDAP server
3. LDAP returns user info (uid, gid, home directory)
4. SSSD verifies password against LDAP
5. PAM creates session with returned uid/gid
6. Autofs mounts `/share/u/username` as home directory

See [[LDAP-Server-Administration]] for details.

## Web Services

### baulab.us

| URL | Service |
|-----|---------|
| https://baulab.us/ | Main website |
| https://baulab.us/u/USERNAME/ | User web directories |
| https://baulab.us/p/PROJECT/ | Project web directories |
| https://shell.baulab.us/ | Web-based SSH (shellinabox) |

### Comparison with baukit.org

| Aspect | baulab.us (Lab) | baukit.org (Personal) |
|--------|-----------------|----------------------|
| Location | Khoury College | David's house |
| LDAP Server | baunames | names |
| Domain | dc=baulab,dc=us | dc=thevisible,dc=net |
| Jump Host | login.khoury.northeastern.edu | baukit.org |
| phpLDAPadmin | Port 8877 | Port 8876 |

## Related Pages

- [[LDAP-Server-Administration]] - LDAP server details
- [[NFS-Storage-Administration]] - Storage management
- [[Ansible-Playbook-Reference]] - Configuration management
- [[Server-Migration-Guide]] - Hardware migration
