# NFS Storage Administration

This page documents the NFS storage infrastructure for the baulab.us cluster.

## Storage Overview

The cluster uses two Synology NAS servers for shared storage:

| Server | IP | Capacity | Used | Purpose |
|--------|-----|----------|------|---------|
| baushare | 10.200.205.57 | 84TB | **98%** | User homes, projects, backups |
| baunas24 | 10.200.204.169 | 98TB | 56% | Large datasets |

**WARNING**: baushare is nearly full! Use baunas24 (/share/datasets) for large files.

## Directory Structure

```
/share/                          <- Autofs mount point
├── u/                           <- User home directories
│   ├── davidbau/
│   ├── arnab/
│   └── ... (30+ users)
│
├── projects/                    <- Shared project directories
│   ├── demystify/
│   ├── iclgrok/
│   ├── engine/
│   └── ...
│
├── backup/                      <- System backups
│   ├── ansible/
│   ├── config/
│   └── letsencrypt/
│
└── datasets/                    <- Large datasets (on baunas24)
    └── ...
```

## How Autofs Works

Autofs automatically mounts NFS shares on demand. Configuration:

**`/etc/auto.master`**:
```
/share    /etc/auto.share
```

**`/etc/auto.share`**:
```
*          -rw,hard,bg,timeo=30    baushare.khoury.northeastern.edu:/volume1/&
datasets   -rw,hard,bg,timeo=30    baunas24.khoury.northeastern.edu:/volume1/datasets
```

When you access `/share/u/username`, autofs automatically mounts `baushare:/volume1/u`.

## Checking Storage

```bash
# View current mounts
mount | grep share

# Check disk usage
df -h /share/u /share/projects /share/datasets

# Check autofs status
systemctl status autofs

# Force remount
sudo systemctl restart autofs

# List NAS exports
showmount -e baushare.khoury.northeastern.edu
```

## Best Practices

### Storage Location Guidelines

| Type of Data | Location | Reason |
|--------------|----------|--------|
| Code repositories | `/share/u/USERNAME/` | Accessible from all machines |
| Small datasets | `/share/projects/` | Shared with collaborators |
| Large datasets | `/share/datasets/` | baunas24 has more space |
| Model checkpoints | `/share/projects/` or `/disk/` | Depends on size |
| Temporary files | `/disk/` or `/tmp` | Local disk is faster |

### For Remote Machines (Nagoya/Hakone)

These machines are far from the NFS server. Use local disk:

```bash
# Create local workspace
mkdir -p /disk/u/$(whoami)

# Optionally set as home
export HOME=/disk/u/$(whoami)

# Link conda cache to local disk
mkdir -p /disk/u/$(whoami)/dotconda
ln -sf /disk/u/$(whoami)/dotconda ~/.conda
```

### Making Project Directories Group-Writable

```bash
# Make project accessible to research group
chmod -R g+rwX /share/projects/myproject
```

## NAS Administration

The Synology NAS servers are administered via their web interface:

| Server | Web UI |
|--------|--------|
| baushare | https://baushare.khoury.northeastern.edu:5001 |
| baunas24 | https://baunas24.khoury.northeastern.edu:5001 |

NFS exports are configured in DSM under:
**Control Panel → Shared Folder → Edit → NFS Permissions**

## Troubleshooting

### Mount Not Working

1. Check autofs:
   ```bash
   sudo systemctl status autofs
   sudo systemctl restart autofs
   ```

2. Test NFS connectivity:
   ```bash
   ping baushare.khoury.northeastern.edu
   showmount -e baushare.khoury.northeastern.edu
   ```

3. Manual mount test:
   ```bash
   sudo mount -t nfs baushare.khoury.northeastern.edu:/volume1/u /mnt
   ls /mnt
   sudo umount /mnt
   ```

### Slow Performance

- NFS is slower than local disk, especially for small file operations
- For heavy I/O, copy data to local `/disk` first
- Remote machines (nagoya, hakone) have significant latency to NAS

### "Stale file handle" Error

```bash
# Force autofs to remount
sudo systemctl restart autofs

# Or manually unmount and remount
sudo umount -l /share/u
# Then access the path again
```

### Permission Denied

- Check that your uid matches the file owner (LDAP uid)
- Verify group membership: `id username`
- Check NFS export permissions on the NAS

## Backup Information

System backups are stored on `/share/backup/`:

| Directory | Contents |
|-----------|----------|
| `/share/backup/ansible/` | Ansible playbook backups |
| `/share/backup/config/` | System configuration (LDAP, etc.) |
| `/share/backup/letsencrypt/` | SSL certificate backups |

## Related Pages

- [[Filesystems-on-bau-clusters]] - User guide to filesystems
- [[Network-Architecture]] - Network overview
- [[Using-Nagoya]] - Tips for remote machines
