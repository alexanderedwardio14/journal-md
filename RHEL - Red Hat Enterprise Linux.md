# RHEL — Red Hat Enterprise Linux

> Dokumentasi RHEL lengkap: instalasi, manajemen, security, SELinux, dan operasi production.

## Daftar Isi
- [Apa itu RHEL?](#apa-itu-rhel)
- [Perbedaan RHEL vs CentOS vs Rocky vs Alma](#perbedaan-rhel-vs-centos-vs-rocky-vs-alma)
- [Instalasi](#instalasi)
- [Manajemen Paket (DNF/YUM)](#manajemen-paket-dnfyum)
- [User & Group Management](#user--group-management)
- [SELinux](#selinux)
- [Firewall (firewalld)](#firewall-firewalld)
- [Systemd](#systemd)
- [Storage Management (LVM)](#storage-management-lvm)
- [Network Management (NetworkManager)](#network-management-networkmanager)
- **Kernel Tuning (sysctl)**
- **Security Hardening**
- **Subscription & Registration**
- **Monitoring**
- **Troubleshooting**
- **Best Practices**
- **Referensi**

---

## Apa itu RHEL?

**Red Hat Enterprise Linux (RHEL)** adalah **enterprise-grade Linux distribution** dari Red Hat. Standar industri untuk production server.

```
┌──────────────────────────────────────────────────────────────┐
│                    RHEL (Red Hat Enterprise Linux)            │
│                                                               │
│  ✅ Enterprise-grade stability & support                     │
│  ✅ 10+ tahun lifecycle support                              │
│  ✅ SELinux (Mandatory Access Control)                       │
│  ✅ FIPS 140-2 compliance                                    │
│  ✅ Common Criteria certification                            │
│  ✅ Red Hat Satellite untuk manajemen banyak server         │
│  ✅ Ansible Automation Platform integration                  │
│  ✅ OpenShift (Kubernetes) certified                         │
│  ✅ RHEL for Edge (IoT)                                      │
│  ✅ Developer subscription gratis (16 server)                │
│                                                               │
│  USE CASES:                                                   │
│  → Enterprise production servers                             │
│  → Government & defense systems                              │
│  → Financial services                                         │
│  → Healthcare systems                                         │
│  → Telco infrastructure                                       │
└──────────────────────────────────────────────────────────────┘
```

### Perbedaan RHEL vs CentOS vs Rocky vs Alma

| Aspek | RHEL | CentOS Stream | Rocky Linux | AlmaLinux |
|---|---|---|---|---|
| **Vendor** | Red Hat | Red Hat | Rocky Community | Alma Community |
| **Cost** | Paid subscription | Free | Free | Free |
| **Stability** | Most stable | Rolling (upstream RHEL) | RHEL clone | RHEL clone |
| **Support** | 10+ years | ~5 years | ~10 years | ~10 years |
| **Certification** | Full | Limited | Most certifications | Most certifications |
| **Best for** | Enterprise production | Dev/testing | RHEL replacement | RHEL replacement |

---

## Instalasi

```bash
# ── DOWNLOAD ISO ──
# https://developers.redhat.com/products/rhel/download
# Developer subscription gratis → bisa download ISO

# ── BOOT FROM USB ──
# Buat bootable USB (Rufus/Etcher/Ventoy)
# Boot dari USB → "Install Red Hat Enterprise Linux"

# ── INSTALLATION WIZARD ──
# 1. Language: English
# 2. Installation Destination:
#    - Automatic partitioning (default)
#    - Custom partitioning (recommended untuk production):
#      /boot     1 GB    xfs
#      /boot/efi 512 MB  efi
#      /         50 GB   xfs
#      /var      20 GB   xfs
#      /var/log  10 GB   xfs
#      /home     sisa    xfs
#      swap      2-8 GB  swap

# 3. Network & Hostname:
#    - Enable network
#    - Set hostname: server1.example.com

# 4. Software Selection:
#    - Minimal Install (recommended untuk server)
#    - Server with GUI (kalau butuh desktop)

# 5. Root Password: set strong password
# 6. User Creation: buat admin user, centang "Make administrator"

# 7. Begin Installation → Reboot

# ── POST-INSTALLATION ──
# Login sebagai root atau admin user

# Register subscription
sudo subscription-manager register --username <redhat_user> --password <password>

# Attach subscription
sudo subscription-manager attach --auto

# Verify
sudo subscription-manager status
sudo subscription-manager list
```

---

## Manajemen Paket (DNF/YUM)

```bash
# ── DNF (Dandified YUM) — Default di RHEL 8+ ──

# Update semua packages
sudo dnf update -y

# Search package
dnf search nginx
dnf search "web server"

# Info package
dnf info nginx

# Install package
sudo dnf install nginx

# Remove package
sudo dnf remove nginx

# List installed
dnf list installed
dnf list installed | grep nginx

# List available
dnf list available

# Check updates
dnf check-update

# Show package dependencies
dnf repoquery --requires nginx

# Show what package provides a file
dnf provides /usr/sbin/nginx
dnf provides "*/nginx.conf"

# ── MODULE STREAMS (RHEL 8+) ──
# List available modules
dnf module list

# List available streams untuk specific module
dnf module list nodejs
# nodejs    10    [d]    common [d]    ...
# nodejs    12    ...    common [d]    ...
# nodejs    14    ...    common [d]    ...

# Enable specific stream
sudo dnf module enable nodejs:16

# Install dari module
sudo dnf module install nodejs:16

# Reset module
sudo dnf module reset nodejs

# Switch stream
sudo dnf module switch-to nodejs:18

# ── REPOSITORIES ──
# List enabled repos
dnf repolist

# List all repos
dnf repolist all

# Enable/disable repo
sudo dnf config-manager --set-enabled rhel-9-for-x86_64-appstream-rpms
sudo dnf config-manager --set-disabled rhel-9-for-x86_64-appstream-rpms

# Add EPEL repo (Extra Packages for Enterprise Linux)
sudo dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm

# Add custom repo
sudo dnf config-manager --add-repo https://example.com/repo/example.repo

# ── PACKAGE GROUPS ──
# List groups
dnf group list

# Install group
sudo dnf group install "Development Tools"
sudo dnf group install "Server with GUI"

# ── HISTORY & ROLLBACK ──
# View transaction history
dnf history

# Undo specific transaction
sudo dnf history undo 15

# Redo
sudo dnf history redo 15

# ── CLEANUP ──
sudo dnf clean all
sudo dnf autoremove
```

---

## User & Group Management

```bash
# ── USER MANAGEMENT ──
# Create user
sudo useradd -m -c "John Doe" -s /bin/bash john

# Set password
sudo passwd john

# Create user dengan specific UID, groups
sudo useradd -m -u 1500 -G wheel,docker -s /bin/bash deploy

# Modify user
sudo usermod -aG docker john        # Add to group
sudo usermod -l newname john        # Rename
sudo usermod -s /sbin/nologin john  # Disable login
sudo usermod -L john                # Lock account
sudo usermod -U john                # Unlock account

# Delete user
sudo userdel -r john                # Delete user + home directory

# View user info
id john
finger john
getent passwd john

# ── GROUP MANAGEMENT ──
# Create group
sudo groupadd -g 2000 developers

# Modify group
sudo groupmod -n newname developers
sudo groupmod -g 2001 developers

# Delete group
sudo groupdel developers

# Add user to group
sudo usermod -aG developers john

# Remove user from group
sudo gpasswd -d john developers

# View group members
getent group developers
groups john

# ── SUDO CONFIGURATION ──
# Edit sudoers
sudo visudo

# Allow user to run all commands
john ALL=(ALL) ALL

# Allow group to run all commands tanpa password
%developers ALL=(ALL) NOPASSWD: ALL

# Allow specific commands
john ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx, /usr/bin/systemctl status nginx

# ── PASSWORD POLICY ──
# Set password expiry
sudo chage -M 90 john              # Max 90 days
sudo chage -W 14 john              # Warn 14 days before
sudo chage -I 7 john               # Inactive after 7 days
sudo chage -E 2025-12-31 john      # Expire date

# View password policy
sudo chage -l john

# ── PAM CONFIGURATION ──
# /etc/security/pwquality.conf
minlen = 14
dcredit = -1        # Min 1 digit
ucredit = -1        # Min 1 uppercase
lcredit = -1        # Min 1 lowercase
ocredit = -1        # Min 1 special char
maxrepeat = 3       # Max 3 repeated chars
```

---

## SELinux

```
┌──────────────────────────────────────────────────────────────────┐
│                         SELinux                                   │
│                                                                   │
│  Security-Enhanced Linux = Mandatory Access Control (MAC)        │
│  Dikembangkan oleh NSA, diintegrasikan ke kernel Linux           │
│                                                                   │
│  MODES:                                                           │
│  Enforcing  → Enforce SELinux policies (default)                 │
│  Permissive → Log violations but don't enforce                   │
│  Disabled   → SELinux turned off                                 │
│                                                                   │
│  CONTEXTS:                                                        │
│  Every file, process, port has a SELinux context                 │
│  Format: user:role:type:level                                    │
│  Contoh: system_u:system_r:httpd_sys_content_t:s0               │
│                                                                   │
│  BOOLEANS:                                                        │
│  On/Off switches untuk SELinux policies                          │
│  Contoh: httpd_can_network_connect                               │
└──────────────────────────────────────────────────────────────────┘
```

```bash
# ── CHECK SELinux STATUS ──
getenforce                          # Current mode
sestatus                            # Detailed status
cat /etc/selinux/config             # Persistent config

# ── CHANGE MODE ──
# Temporary (until reboot)
sudo setenforce 0                   # Permissive
sudo setenforce 1                   # Enforcing

# Persistent (edit config)
sudo nano /etc/selinux/config
# SELINUX=enforcing
# SELINUXTYPE=targeted

# ── CONTEXT MANAGEMENT ──
# View file context
ls -Z /var/www/html/
# system_u:object_r:httpd_sys_content_t:s0 index.html

# View process context
ps auxZ | grep httpd
# system_u:system_r:httpd_t:s0  1234 ?  00:00:00 httpd

# View port context
semanage port -l | grep http
# http_port_t    tcp    80, 443, 8080, 8443

# Change file context
sudo chcon -t httpd_sys_content_t /var/www/html/index.html
sudo chcon -R -t httpd_sys_content_t /var/www/html/

# Restore default context
sudo restorecon -Rv /var/www/html/

# ── BOOLEAN MANAGEMENT ──
# List all booleans
getsebool -a
getsebool -a | grep httpd

# Check specific boolean
getsebool httpd_can_network_connect
# httpd_can_network_connect --> off

# Set boolean (temporary)
sudo setsebool httpd_can_network_connect on

# Set boolean (persistent)
sudo setsebool -P httpd_can_network_connect on

# Common booleans untuk web server
sudo setsebool -P httpd_can_network_connect on
sudo setsebool -P httpd_can_sendmail on
sudo setsebool -P httpd_read_user_content on

# ── PORT MANAGEMENT ──
# Allow non-standard port untuk httpd
sudo semanage port -a -t http_port_t -p tcp 8080
sudo semanage port -a -t http_port_t -p tcp 8443

# Remove port
sudo semanage port -d -t http_port_t -p tcp 8080

# ── TROUBLESHOOTING ──
# Check SELinux denials
sudo ausearch -m avc -ts recent
sudo sealert -a /var/log/audit/audit.log

# Generate custom policy module dari denial logs
sudo ausearch -m avc -ts recent | audit2allow -M mypolicy
sudo semodule -i mypolicy.pp

# List loaded modules
sudo semodule -l

# ── PERMISSIVE MODE UNTUK SPECIFIC DOMAIN ──
# Kalau satu service terus-terusan di-block, bikin permissive
sudo semanage permissive -a httpd_t
# Ini bikin httpd di Permissive mode, tapi sistem tetap Enforcing
```

---

## Firewall (firewalld)

```bash
# ── STATUS & BASICS ──
sudo firewall-cmd --state
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --get-default-zone
sudo firewall-cmd --list-all

# ── ZONE MANAGEMENT ──
# List all zones
sudo firewall-cmd --get-zones
sudo firewall-cmd --list-all-zones

# Create custom zone
sudo firewall-cmd --permanent --new-zone=webserver
sudo firewall-cmd --permanent --zone=webserver --set-target=default

# Assign interface to zone
sudo firewall-cmd --permanent --zone=public --change-interface=eth0
sudo firewall-cmd --permanent --zone=internal --change-interface=eth1

# ── SERVICE & PORT RULES ──
# List available services
sudo firewall-cmd --get-services

# Allow service
sudo firewall-cmd --permanent --zone=public --add-service=http
sudo firewall-cmd --permanent --zone=public --add-service=https
sudo firewall-cmd --permanent --zone=public --add-service=ssh

# Allow port
sudo firewall-cmd --permanent --zone=public --add-port=8080/tcp
sudo firewall-cmd --permanent --zone=public --add-port=3000-3010/tcp

# Remove rule
sudo firewall-cmd --permanent --zone=public --remove-service=http
sudo firewall-cmd --permanent --zone=public --remove-port=8080/tcp

# ── RICH RULES (advanced) ──
# Allow from specific IP
sudo firewall-cmd --permanent --zone=public --add-rich-rule='
    rule family="ipv4"
    source address="10.0.0.0/8"
    service name="ssh"
    accept'

# Rate limit
sudo firewall-cmd --permanent --zone=public --add-rich-rule='
    rule family="ipv4"
    service name="ssh"
    accept value="10/m"'

# Block IP
sudo firewall-cmd --permanent --zone=public --add-rich-rule='
    rule family="ipv4"
    source address="192.168.1.100"
    reject'

# Port forwarding
sudo firewall-cmd --permanent --zone=public --add-forward-port='
    port=80:proto=tcp:toport=8080'

# ── RELOAD & VERIFY ──
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
sudo firewall-cmd --list-all --zone=public

# ── DIRECT RULES (iptables-like) ──
sudo firewall-cmd --permanent --direct --add-rule ipv4 filter INPUT 0 \
    -s 10.0.0.0/8 -j ACCEPT
sudo firewall-cmd --reload
```

---

## Systemd

```bash
# ── SERVICE MANAGEMENT ──
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx           # Reload config tanpa restart
sudo systemctl status nginx
sudo systemctl enable nginx           # Auto-start on boot
sudo systemctl disable nginx          # Disable auto-start
sudo systemctl is-active nginx
sudo systemctl is-enabled nginx

# List services
systemctl list-units --type=service --state=running
systemctl list-units --type=service --state=failed
systemctl list-unit-files --type=service

# ── JOURNAL (logging) ──
sudo journalctl -u nginx              # Logs untuk service
sudo journalctl -u nginx -f           # Follow logs
sudo journalctl -u nginx --since "1 hour ago"
sudo journalctl -u nginx --since "2024-06-15" --until "2024-06-16"
sudo journalctl -p err -u nginx       # Error logs only
sudo journalctl -u nginx -n 50        # Last 50 lines
sudo journalctl -u nginx --no-pager | grep "error"

# Disk usage
sudo journalctl --disk-usage
sudo journalctl --vacuum-size=500M    # Keep only 500MB
sudo journalctl --vacuum-time=7d      # Keep only 7 days

# ── CUSTOM SERVICE ──
sudo nano /etc/systemd/system/my-app.service
```

```ini
# /etc/systemd/system/my-app.service
[Unit]
Description=My Application
After=network.target postgresql.service
Wants=postgresql.service

[Service]
Type=simple
User=app_user
Group=app_user
WorkingDirectory=/opt/my-app
ExecStart=/opt/my-app/bin/start
ExecStop=/opt/my-app/bin/stop
Restart=on-failure
RestartSec=5
StandardOutput=journal
StandardError=journal
SyslogIdentifier=my-app

# Security hardening
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
ReadWritePaths=/opt/my-app/data /var/log/my-app
PrivateTmp=yes

# Environment
Environment=NODE_ENV=production
Environment=PORT=3000
EnvironmentFile=/opt/my-app/.env

[Install]
WantedBy=multi-user.target
```

```bash
# Enable & start custom service
sudo systemctl daemon-reload
sudo systemctl enable my-app
sudo systemctl start my-app
sudo systemctl status my-app

# ── TIMERS (alternative ke cron) ──
sudo nano /etc/systemd/system/backup.timer
```

```ini
# /etc/systemd/system/backup.timer
[Unit]
Description=Daily backup timer

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true
RandomizedDelaySec=300

[Install]
WantedBy=timers.target
```

```ini
# /etc/systemd/system/backup.service
[Unit]
Description=Daily backup

[Service]
Type=oneshot
ExecStart=/opt/scripts/backup.sh
User=root
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable backup.timer
sudo systemctl start backup.timer
sudo systemctl list-timers
```

---

## Storage Management (LVM)

```bash
# ── PHYSICAL VOLUMES ──
sudo pvcreate /dev/sdb /dev/sdc
sudo pvs                              # List PVs
sudo pvdisplay /dev/sdb

# ── VOLUME GROUPS ──
sudo vgcreate data_vg /dev/sdb /dev/sdc
sudo vgs                              # List VGs
sudo vgdisplay data_vg

# Extend VG
sudo vgextend data_vg /dev/sdd

# ── LOGICAL VOLUMES ──
# Create LV
sudo lvcreate -L 50G -n app_lv data_vg
sudo lvcreate -l 100%FREE -n data_lv data_vg

# List LVs
sudo lvs
sudo lvdisplay

# Format
sudo mkfs.xfs /dev/data_vg/app_lv
sudo mkfs.ext4 /dev/data_vg/data_lv

# Mount
sudo mkdir /mnt/app
sudo mount /dev/data_vg/app_lv /mnt/app

# Add to /etc/fstab
echo '/dev/data_vg/app_lv /mnt/app xfs defaults 0 0' | sudo tee -a /etc/fstab

# ── EXTEND LV ──
# Extend LV
sudo lvextend -L +20G /dev/data_vg/app_lv
# Atau extend dengan semua free space
sudo lvextend -l +100%FREE /dev/data_vg/app_lv

# Resize filesystem (XFS)
sudo xfs_growfs /mnt/app

# Resize filesystem (ext4)
sudo resize2fs /dev/data_vg/app_lv

# ── SNAPSHOTS ──
# Create snapshot
sudo lvcreate -L 10G -s -n app_snap /dev/data_vg/app_lv

# Mount snapshot (read-only)
sudo mkdir /mnt/snap
sudo mount -o ro /dev/data_vg/app_snap /mnt/snap

# Restore from snapshot
sudo umount /mnt/app
sudo lvconvert --merge /dev/data_vg/app_snap
sudo mount /dev/data_vg/app_lv /mnt/app

# ── STRIDING (performance) ──
sudo lvcreate -L 100G -i 2 -I 64 -n fast_lv data_vg
# -i 2 = 2 stripes (mirror-like performance)
# -I 64 = stripe size 64KB
```

---

## Network Management (NetworkManager)

```bash
# ── nmcli (CLI) ──
# Show connections
nmcli connection show
nmcli connection show --active

# Show device status
nmcli device status

# Create static IP connection
sudo nmcli connection add \
    type ethernet \
    con-name "static-eth0" \
    ifname eth0 \
    ipv4.method manual \
    ipv4.addresses 10.0.0.10/24 \
    ipv4.gateway 10.0.0.1 \
    ipv4.dns "8.8.8.8,8.8.4.4"

# Modify connection
sudo nmcli connection modify "static-eth0" +ipv4.dns "1.1.1.1"
sudo nmcli connection modify "static-eth0" ipv4.addresses "10.0.0.20/24"

# Activate/deactivate
sudo nmcli connection up "static-eth0"
sudo nmcli connection down "static-eth0"

# Delete connection
sudo nmcli connection delete "static-eth0"

# ── BONDING (link aggregation) ──
# Create bond
sudo nmcli connection add \
    type bond \
    con-name bond0 \
    ifname bond0 \
    bond.options "mode=active-backup,miimon=100"

# Add slave interfaces
sudo nmcli connection add \
    type ethernet \
    con-name bond0-slave-eth0 \
    ifname eth0 \
    master bond0

sudo nmcli connection add \
    type ethernet \
    con-name bond0-slave-eth1 \
    ifname eth1 \
    master bond0

# Configure IP
sudo nmcli connection modify bond0 ipv4.method manual ipv4.addresses 10.0.0.10/24
sudo nmcli connection up bond0

# ── BRIDGE ──
sudo nmcli connection add type bridge con-name br0 ifname br0
sudo nmcli connection modify br0 ipv4.method manual ipv4.addresses 10.0.0.10/24
sudo nmcli connection add type ethernet con-name br0-slave-eth0 ifname eth0 master br0
sudo nmcli connection up br0

# ── nmtui (TUI interface) ──
sudo nmtui
```

---

## Kernel Tuning (sysctl)

```bash
# ── APPLY TEMPORARY ──
sudo sysctl -w net.ipv4.ip_forward=1
sudo sysctl -w vm.swappiness=10

# ── PERSISTENT ──
sudo nano /etc/sysctl.d/99-custom.conf
```

```ini
# /etc/sysctl.d/99-custom.conf

# ── NETWORK ──
net.ipv4.ip_forward = 1
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_keepalive_time = 600
net.ipv4.tcp_keepalive_intvl = 60
net.ipv4.tcp_keepalive_probes = 5
net.core.somaxconn = 65535
net.core.netdev_max_backlog = 65536
net.ipv4.tcp_max_syn_backlog = 65536
net.ipv4.tcp_rmem = 4096 87380 16777216
net.ipv4.tcp_wmem = 4096 65536 16777216
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_congestion_control = bbr
net.core.default_qdisc = fq

# ── MEMORY ──
vm.swappiness = 10
vm.dirty_ratio = 15
vm.dirty_background_ratio = 5
vm.overcommit_memory = 1
vm.max_map_count = 262144

# ── FILE SYSTEM ──
fs.file-max = 2097152
fs.inotify.max_user_watches = 524288

# ── KERNEL ──
kernel.pid_max = 4194304
kernel.threads-max = 2097152
```

```bash
# Apply
sudo sysctl --system
# Verify
sysctl net.ipv4.ip_forward
sysctl vm.swappiness
```

---

## Security Hardening

```bash
# ── CIS BENCHMARK CHECK ──
# Install openscap
sudo dnf install openscap-scanner scap-security-guide

# Scan
sudo oscap xccdf eval \
    --profile xccdf_org.ssgproject.content_profile_cis \
    --results scan-results.xml \
    --report scan-report.html \
    /usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml

# ── SSH HARDENING ──
sudo nano /etc/ssh/sshd_config
```

```ini
# /etc/ssh/sshd_config
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
LoginGraceTime 60
AllowUsers admin deploy
Port 2222
Protocol 2
X11Forwarding no
AllowTcpForwarding no
```

```bash
# ── AUDIT (auditd) ──
sudo systemctl enable auditd
sudo systemctl start auditd

# Add audit rules
sudo nano /etc/audit/rules.d/custom.rules
```

```ini
# /etc/audit/rules.d/custom.rules
# Monitor sudoers file
-w /etc/sudoers -p wa -k sudoers_changes
-w /etc/sudoers.d/ -p wa -k sudoers_changes

# Monitor passwd file
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/group -p wa -k identity

# Monitor SSH config
-w /etc/ssh/sshd_config -p wa -k sshd_config

# Monitor login/logout
-w /var/log/lastlog -p wa -k logins
-w /var/run/faillock/ -p wa -k logins

# Monitor privilege escalation
-a always,exit -F arch=b64 -S execve -C uid!=euid -k privilege_escalation

# Monitor file integrity
-w /usr/bin/ -p wa -k binaries
-w /usr/sbin/ -p wa -k binaries
```

```bash
# Reload audit rules
sudo augenrules --load

# Search audit logs
sudo ausearch -k sudoers_changes
sudo ausearch -m avc -ts recent
sudo aureport --summary
sudo aureport --auth

# ── FILE INTEGRITY (AIDE) ──
sudo dnf install aide
sudo aide --init
sudo mv /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz

# Check integrity
sudo aide --check

# Update database setelah legitimate changes
sudo aide --update
sudo mv /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz

# ── AUTOMATED SECURITY UPDATES ──
sudo dnf install dnf-automatic
sudo nano /etc/dnf/automatic.conf
```

```ini
# /etc/dnf/automatic.conf
[commands]
upgrade_type = security
apply_updates = yes
random_sleep = 360

[emitters]
system_name = server1
emit_via = email,stdio

[email]
email_from = root@server1.example.com
email_to = admin@example.com
email_host = localhost
```

```bash
sudo systemctl enable --now dnf-automatic-install.timer
```

---

## Monitoring

```bash
# ── BUILT-IN TOOLS ──
top                                  # Real-time process monitor
htop                                 # Enhanced top (install: dnf install htop)
vmstat 1 10                          # Virtual memory stats
iostat -x 1 10                       # I/O stats
sar -u 1 10                          # CPU usage
sar -r 1 10                          # Memory usage
sar -n DEV 1 10                      # Network stats
nethogs                              # Per-process network usage
ss -tlnp                             # Listening ports

# ── PERFORMANCE COUNTERS ──
# Install sysstat
sudo dnf install sysstat
sudo systemctl enable --now sysstat

# Historical data
sar -u                              # CPU history
sar -r                              # Memory history
sar -d                              # Disk history
sar -n DEV                          # Network history

# ── PROCESS MONITORING ──
ps aux --sort=-%mem | head -20      # Top memory consumers
ps aux --sort=-%cpu | head -20      # Top CPU consumers
pidstat -u 1 5                      # Per-process CPU
pidstat -d 1 5                      # Per-process I/O

# ── NETWORK MONITORING ──
ss -s                               # Socket statistics
ss -tlnp                            # Listening connections
ss -tnp                             # Active connections
nstat -az                           # Network stats
tcpdump -i eth0 -c 100              # Packet capture

# ── LOG MONITORING ──
# Install rsyslog (default)
sudo systemctl status rsyslog

# Remote logging
sudo nano /etc/rsyslog.conf
# *.* @@log-server.example.com:514    # TCP
# *.* @log-server.example.com:514     # UDP

# ── PROMETHEUS NODE EXPORTER ──
# Install
sudo dnf install golang-github-prometheus-node-exporter
sudo systemctl enable --now prometheus-node-exporter

# Atau manual
wget https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz
tar xvf node_exporter-*.tar.gz
sudo cp node_exporter-*/node_exporter /usr/local/bin/

sudo nano /etc/systemd/system/node-exporter.service
```

```ini
[Unit]
Description=Prometheus Node Exporter
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/node_exporter \
    --collector.systemd \
    --collector.processes \
    --web.listen-address=:9100

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now node-exporter
# Metrics: http://localhost:9100/metrics
```

---

## Troubleshooting

```bash
# ── BOOT ISSUES ──
# Recovery mode: Edit GRUB → tambahkan "rd.break" atau "single"
# Reset root password:
mount -o remount,rw /sysroot
chroot /sysroot
passwd root
touch /.autorelabel
exit
reboot

# ── DISK FULL ──
df -h                               # Check disk usage
du -sh /* | sort -rh | head -20     # Find large directories
du -sh /var/log/* | sort -rh        # Check log sizes
journalctl --disk-usage             # Journal size
lsof +L1                            # Deleted but open files

# Clean up
sudo dnf clean all
sudo journalctl --vacuum-size=500M
sudo rm -rf /var/log/*.gz /var/log/*.[0-9]

# ── NETWORK ISSUES ──
ip addr show                        # IP addresses
ip route show                       # Routing table
ss -tlnp                            # Listening ports
ss -tnp                             # Active connections
ping -c 4 8.8.8.8                   # Connectivity
traceroute 8.8.8.8                  # Route trace
nslookup example.com                # DNS resolution
dig example.com                     # Detailed DNS
tcpdump -i eth0 -c 100              # Packet capture

# ── PERFORMANCE ISSUES ──
top                                 # CPU/memory per process
vmstat 1 10                         # System-wide stats
iostat -x 1 10                      # Disk I/O
sar -u 1 10                         # CPU history
perf top                            # Kernel-level profiling

# ── SERVICE ISSUES ──
sudo systemctl status <service>
sudo journalctl -u <service> -f
sudo systemctl list-dependencies <service>

# ── SELinux ISSUES ──
getenforce                          # Check mode
sestatus                            # Detailed status
sudo ausearch -m avc -ts recent     # Recent denials
sudo sealert -a /var/log/audit/audit.log  # Human-readable denials
sudo restorecon -Rv /path           # Fix context
sudo setsebool -P httpd_can_network_connect on  # Enable boolean

# ── PACKAGE ISSUES ──
sudo dnf history                    # Transaction history
sudo dnf history undo <id>          # Undo transaction
rpm -qf /path/to/file               # Find package for file
rpm -Va                             # Verify all packages
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────────┐
│                    RHEL BEST PRACTICES                            │
│                                                                   │
│  INSTALLATION                                                     │
│  ✅ Minimal install untuk server                                 │
│  ✅ Separate partitions: /var, /var/log, /home, /tmp            │
│  ✅ Use LVM untuk flexibility                                    │
│  ✅ Register subscription segera setelah install                 │
│                                                                   │
│  SECURITY                                                         │
│  ✅ SELinux Enforcing (jangan disable!)                          │
│  ✅ Firewall aktif dengan minimal ports                          │
│  ✅ SSH: disable root login, key-only, non-standard port        │
│  ✅ Regular security updates (dnf-automatic)                     │
│  ✅ Auditd untuk compliance                                      │
│  ✅ AIDE untuk file integrity                                    │
│  ✅ Password policy via PAM                                      │
│                                                                   │
│  MAINTENANCE                                                      │
│  ✅ Automated security updates                                   │
│  ✅ Regular backup & test restore                                │
│  ✅ Monitor disk space, memory, CPU                              │
│  ✅ Log rotation & cleanup                                       │
│  ✅ Keep system updated                                          │
│                                                                   │
│  MONITORING                                                       │
│  ✅ Node Exporter + Prometheus + Grafana                        │
│  ✅ Centralized logging (rsyslog remote)                         │
│  ✅ Alert on: disk, memory, CPU, failed services                │
│                                                                   │
│  COMPLIANCE                                                       │
│  ✅ CIS Benchmark scan secara berkala                            │
│  ✅ STIG compliance untuk government                             │
│  ✅ Document semua changes                                       │
└──────────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **RHEL Docs:** https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux
- **Red Hat Developer:** https://developers.redhat.com (free subscription)
- **CIS Benchmark:** https://www.cisecurity.org/cis-benchmarks
- **Red Hat Security Guide:** https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/security_hardening

---

*Dibuat: 2026-06-16*
