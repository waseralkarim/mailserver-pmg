# PostgreSQL Recovery

### **Save to `/tmp/`, then move as root** (safer if you want to keep backup directory owned by root)

```bash
sudo -i -u postgres
pg_dump vmail | bzip2 > /tmp/vmail.sql.bz2
pg_dump iredapd | bzip2 > /tmp/iredapd.sql.bz2
pg_dump roundcubemail | bzip2 > /tmp/roundcubemail.sql.bz2
exit
sudo mv /tmp/*.sql.bz2 /mnt/backup/pgsql/
```

### **Backup Mailboxes**

Your mail data is stored under `/var/vmail/vmail1` (or your configured path).

Backup mailboxes with `rsync` or `tar`:

```bash
tar -czf /mnt/backup/vmail1-$(date +%F).tar.gz -C /var/vmail vmail1
```

### **Backup DKIM Keys (Optional but recommended)**

```bash
rsync -aHAX /var/lib/dkim /mnt/backup/
```

### **Transfer Backup Data to DR Server**

Copy your backups (databases + mailboxes + DKIM + configs) to your DR server:

```bash
scp -r /mnt/backup root@DR_SERVER_IP:/mnt/iredmail-backup/
```

### **Restore on DR Server**

On the DR server:

Stop mail services to avoid conflicts:

```bash
systemctl stop clamav-daemon.socket
systemctl stop clamav-daemon.service
systemctl stop postfix dovecot amavis clamav-daemon nginx php8.3-fpm
```

Extract `vmail1-2025-08-04.tar.gz` into the proper location:

```bash
tar -xzf /mnt/iredmail-backup/backup/vmail1-2025-08-04.tar.gz -C /var/vmail/
```

### Set Correct Ownership and Permissions

```bash
chown -R vmail:vmail /var/vmail/vmail1
chmod -R 0700 /var/vmail/vmail1
```

### Drop Existing Databases

Drop databases to remove old data and schema:

```bash
sudo -u postgres psql -c "DROP DATABASE IF EXISTS vmail;"
sudo -u postgres psql -c "DROP DATABASE IF EXISTS iredapd;"
sudo -u postgres psql -c "DROP DATABASE IF EXISTS roundcubemail;"
# If you have iredadmin database backup, drop it too:
# sudo -u postgres psql -c "DROP DATABASE IF EXISTS iredadmin;"
```

---

### 3. Recreate Empty Databases

Create fresh databases to restore data into:

```bash
sudo -u postgres psql -c "CREATE DATABASE vmail;"
sudo -u postgres psql -c "CREATE DATABASE iredapd;"
sudo -u postgres psql -c "CREATE DATABASE roundcubemail;"
# For iredadmin if applicable:
# sudo -u postgres psql -c "CREATE DATABASE iredadmin;"
```

Restore databases:

```bash
cd /mnt/iredmail-backup/backup/pgsql/
bunzip2 *.sql.bz2

sudo -u postgres psql -d vmail -f vmail.sql
sudo -u postgres psql -d iredadmin -f iredadmin.sql
sudo -u postgres psql -d iredapd -f iredapd.sql
sudo -u postgres psql -d roundcubemail -f roundcubemail.sql
```

Restore DKIM keys (if backed up):

```bash
rsync -aHAX /mnt/iredmail-backup/dkim/ /var/lib/dkim/
chown -R amavis:amavis /var/lib/dkim

```

Restart all services:

```bash
systemctl enable clamav-daemon.socket clamav-daemon.service
systemctl start clamav-daemon
systemctl start postfix dovecot amavis clamav-daemon nginx php8.3-fpm
```
