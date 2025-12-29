# LDAP Server Administration

This page provides detailed documentation for administering the LDAP server (`baunames`) that provides centralized authentication for the baulab.us cluster.

## Quick Reference

| Property | Value |
|----------|-------|
| Server | `baunames` (10.200.205.143) |
| Base DN | `dc=baulab,dc=us` |
| Admin DN | `cn=admin,dc=baulab,dc=us` |
| phpLDAPadmin Port | 8877 (via SSH tunnel) |

## Understanding LDAP

LDAP (Lightweight Directory Access Protocol) is a centralized database for storing user accounts, groups, and other organizational information. Instead of each computer maintaining its own `/etc/passwd` and `/etc/shadow` files, they all query the LDAP server.

### How Login Works

When a user logs into any cluster machine:

1. **NSS** (Name Service Switch) asks LDAP: "Who is this user?"
2. **SSSD** queries the LDAP server and returns: uid, gid, home directory
3. **PAM** asks LDAP to verify the password
4. If successful, the user session starts

All client machines run SSSD (System Security Services Daemon) which:
- Connects to the LDAP server
- Caches credentials locally (so logins work briefly if LDAP is down)
- Provides user/group information to the system

### Directory Structure

```
dc=baulab,dc=us
├── cn=admin                    # Directory administrator
├── ou=people                   # User accounts (~23 users)
│   ├── uid=davidbau
│   ├── uid=arnab
│   └── ...
└── ou=groups                   # POSIX groups
    ├── cn=admin
    ├── cn=research (gid=1025)  # Default group
    └── cn=lighting
```

## Accessing phpLDAPadmin

phpLDAPadmin is a web-based interface for managing LDAP. It's not exposed to the internet - you must use an SSH tunnel.

### Setup SSH Tunnel

Add to your laptop's `~/.ssh/config`:

```
Host baunames
    ProxyJump login.khoury.northeastern.edu
    User localdavidbau
    LocalForward 8877 localhost:8877

Host login.khoury.northeastern.edu
    User YOUR_KHOURY_USERNAME
```

### Connect

1. SSH to baunames: `ssh baunames`
2. Open browser: `http://localhost:8877/`
3. Click "login" in left sidebar
4. Login DN: `cn=admin,dc=baulab,dc=us`
5. Password: (ask David or Arnab)

## Common Tasks

### Adding a New User

1. In phpLDAPadmin, navigate to `ou=people`
2. Click on an existing user (e.g., the last one added)
3. Click "Copy or move this entry"
4. Set new DN: `uid=NEWUSERNAME,ou=people,dc=baulab,dc=us`
5. Click "Copy"
6. Edit the new entry:
   - `cn`: User's full name
   - `homeDirectory`: `/share/u/NEWUSERNAME`
   - `uidNumber`: Increment by 1 from previous user
   - `gidNumber`: Keep as 1025 (research)
   - `userPassword`: Set initial password
7. Click "Update Object"

**Remember**: Also add the same user to baukit.org cluster!

### Changing a Password

1. Navigate to the user in `ou=people`
2. Click on `userPassword` attribute
3. Enter new password
4. Select hash type (SSHA)
5. Click "Update Object"

### Adding User to Group

1. Navigate to `ou=groups` → `cn=GROUPNAME`
2. Click "Add new attribute"
3. Select `memberUid`
4. Enter the username
5. Click "Update Object"

## Command-Line Administration

You can also manage LDAP from the command line:

```bash
# List all users
ldapsearch -x -H ldap://localhost -b "ou=people,dc=baulab,dc=us" uid cn

# List all groups
ldapsearch -x -H ldap://localhost -b "ou=groups,dc=baulab,dc=us" cn

# Search for specific user
ldapsearch -x -H ldap://localhost -b "dc=baulab,dc=us" "(uid=username)"

# Change password (as admin)
ldappasswd -x -D "cn=admin,dc=baulab,dc=us" -W -S "uid=username,ou=people,dc=baulab,dc=us"
```

## Backup Procedures

**WARNING**: No automated backups are currently configured!

### Manual Backup

```bash
# Backup configuration
sudo slapcat -n 0 -l /share/backup/config/ldap-config-$(date +%Y%m%d).ldif

# Backup data
sudo slapcat -n 1 -l /share/backup/config/ldap-data-$(date +%Y%m%d).ldif

# Backup certificates
sudo cp /etc/ldap/baunames_slapd_*.pem /share/backup/config/
```

### Setting Up Automated Backups

Add to root's crontab on baunames:
```bash
sudo crontab -e
# Add:
0 3 * * 0 /home/localdavidbau/admin/lab/scripts/backup_ldap_full.sh >> /var/log/ldap-backup.log 2>&1
```

## Troubleshooting

### User Can't Log In

1. Check SSSD on the client:
   ```bash
   sudo systemctl status sssd
   ```

2. Test LDAP connectivity:
   ```bash
   ldapsearch -x -H ldap://baunames -b "dc=baulab,dc=us" "(uid=username)"
   ```

3. Clear SSSD cache:
   ```bash
   sudo sss_cache -E
   sudo systemctl restart sssd
   ```

4. Check if user exists:
   ```bash
   getent passwd username
   ```

### slapd Not Running

```bash
# Check status
sudo systemctl status slapd

# View logs
sudo journalctl -u slapd -n 50

# Start service
sudo systemctl start slapd
```

### phpLDAPadmin Issues

| Problem | Solution |
|---------|----------|
| Can't connect to localhost:8877 | Ensure SSH tunnel is active |
| "Unable to connect to LDAP server" | Check slapd: `sudo systemctl status slapd` |
| Login fails | Test: `ldapwhoami -x -D "cn=admin,dc=baulab,dc=us" -W` |

## Server Details

### Key Files

| File | Purpose |
|------|---------|
| `/etc/ldap/slapd.d/` | Server configuration |
| `/var/lib/ldap/data.mdb` | Database file |
| `/etc/ldap/baunames_slapd_cert.pem` | TLS certificate |
| `/etc/ldap/baunames_slapd_key.pem` | TLS private key |
| `/etc/phpldapadmin/config.php` | phpLDAPadmin config |

### Services

```bash
# LDAP server
sudo systemctl {start|stop|restart|status} slapd

# Apache (for phpLDAPadmin)
sudo systemctl {start|stop|restart|status} apache2
```

## Migration

For migrating to new hardware, see [[Server-Migration-Guide]].

Detailed documentation is available at:
`/home/localdavidbau/admin/lab/openldap-documentation.md`
