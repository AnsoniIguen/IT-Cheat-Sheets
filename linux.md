# Linux Cheat Sheet

## Navigation & Files

```bash
pwd                     # Current directory
ls -la                  # List all files with details
cd /path/to/dir         # Change directory
cp -r source dest       # Copy folder recursively
mv old new              # Move / rename
rm -rf folder/          # Delete folder (careful!)
find / -name "*.log"    # Find files by name
du -sh /var/log         # Folder size
df -h                   # Disk usage
```

## Users & Permissions

```bash
whoami                          # Current user
sudo useradd -m username        # Create user
sudo passwd username            # Set password
sudo usermod -aG group user     # Add user to group
chmod 755 file                  # Set permissions (rwxr-xr-x)
chown user:group file           # Change owner
cat /etc/passwd                 # List users
groups username                 # Show user groups
```

## Services & Processes

```bash
systemctl status service        # Service status
systemctl start/stop/restart    # Manage service
systemctl enable service        # Start at boot
journalctl -u service -f        # Live service logs
ps aux | grep process           # Find process
top / htop                      # Monitor resources
kill -9 PID                     # Force kill
```

## Logs & Monitoring

```bash
tail -f /var/log/syslog         # Follow logs live
tail -100 /var/log/auth.log     # Last 100 auth lines
grep "error" /var/log/*.log     # Search errors
uptime                          # Uptime & load
free -h                         # RAM usage
vmstat 1 5                      # CPU/memory stats
```

## Network

```bash
ip a                            # Show IP addresses
ss -tulnp                       # Open ports
ping -c 4 host                  # Test connectivity
traceroute host                 # Trace route
curl -I https://site.com        # HTTP headers
netstat -an | grep LISTEN       # Listening ports
hostnamectl                     # Hostname info
```

## SSH & Transfers

```bash
ssh user@host                   # Connect SSH
scp file user@host:/path        # Copy file to remote
rsync -avz source dest          # Sync folders
ssh-keygen -t ed25519           # Generate SSH key
```

## Cron Jobs

```bash
crontab -e                      # Edit cron
crontab -l                      # List cron jobs
# Format: min hour day month weekday command
# Example: every day at 2am
0 2 * * * /scripts/backup.sh
```
