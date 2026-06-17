# Instalasi Ubuntu — Panduan Lengkap

> Panduan instalasi Ubuntu Desktop & Server dari nol sampai siap pakai.

## Daftar Isi

- [Persiapan](#persiapan)
- [Download ISO](#download-iso)
- [Bootable USB](#bootable-usb)
- [Instalasi Ubuntu Desktop](#instalasi-ubuntu-desktop)
- [Instalasi Ubuntu Server](#instalasi-ubuntu-server)
- [Post-Installation Setup](#post-installation-setup)
- [Instalasi Aplikasi Essential](#instalasi-aplikasi-essential)
- [Suspend/Hibernate Fix](#suspendhibernate-fix)

---

## Persiapan

### Minimum Requirements

| Komponen | Desktop | Server |
|---|---|---|
| **CPU** | 2 GHz dual-core | 1 GHz single-core |
| **RAM** | 4 GB | 512 MB (min), 2 GB (recommended) |
| **Storage** | 25 GB | 2.5 GB (min), 25 GB (recommended) |
| **GPU** | VGA 1024x768 | Tidak perlu |
| **Boot** | USB / DVD | USB / DVD / Network (PXE) |

### Backup Data Sebelum Instalasi

```
⚠️ PENTING: Instalasi akan FORMAT partisi yang dipilih!

Yang harus di-backup:
  - Documents, Pictures, Videos, Desktop
  - ~/.ssh/ (SSH keys)
  - ~/.gnupg/ (GPG keys)
  - ~/.config/ (app configurations)
  - /etc/ (system configs kalau migrasi)
  - Database dumps
  - Browser bookmarks & passwords
```

---

## Download ISO

```bash
# Ubuntu Desktop (Latest LTS)
# https://ubuntu.com/download/desktop

# Ubuntu Server (Latest LTS)
# https://ubuntu.com/download/server

# Verify download (contoh untuk Ubuntu 24.04 LTS)
sha256sum ubuntu-24.04-desktop-amd64.iso
# Bandingkan output dengan checksum di website Ubuntu
```

### Pilih Versi

| Versi | Support | Kapan Pakai |
|---|---|---|
| **24.04 LTS** | 5 years (2029) | Recommended — stable, long-term |
| **24.10** | 9 months | Enthusiast, latest features |
| **22.04 LTS** | 5 years (2027) | Kalau butuh versi lebih mature |

> **LTS = Long Term Support** — pakai LTS untuk production & daily driver.

---

## Bootable USB

### Via Rufus (Windows)

```
1. Download Rufus: https://rufus.ie
2. Insert USB (min 4 GB)
3. Buka Rufus
4. Device: pilih USB drive
5. Boot selection: pilih ISO Ubuntu
6. Partition scheme:
   - GPT untuk UEFI systems
   - MBR untuk Legacy BIOS
7. File system: FAT32
8. Klik START
9. Pilih "Write in ISO Image mode"
10. Tunggu selesai
```

### Via balenaEtcher (Windows/macOS/Linux)

```
1. Download: https://etcher.balena.io
2. Flash from file → pilih ISO
3. Select target → pilih USB
4. Flash! → tunggu selesai
```

### Via Command Line (Linux/macOS)

```bash
# Cari device USB (HATI-HATI: jangan pilih disk system!)
lsblk
# atau
sudo fdisk -l

# Contoh USB: /dev/sdb (BUKAN /dev/sda!)

# Unmount kalau mounted
sudo umount /dev/sdb*

# Buat bootable (HATI-HATI dengan device!)
sudo dd if=ubuntu-24.04-desktop-amd64.iso of=/dev/sdb bs=4M status=progress conv=fsync

# Atau pakai ventoy (lebih fleksibel):
# Download Ventoy: https://ventoy.net
# Install Ventoy ke USB, terus copy ISO ke USB
```

### Via Ventoy (Recommended untuk Multi-ISO)

```
1. Download Ventoy: https://ventoy.net
2. Install Ventoy ke USB drive
3. Copy semua ISO yang mau dipakai ke USB
4. Boot → Ventoy menu → pilih ISO
5. Bisa simpan banyak ISO di satu USB!
```

---

## Instalasi Ubuntu Desktop

### Boot dari USB

```
1. Insert USB
2. Restart komputer
3. Tekan boot menu key:
   - Dell: F12
   - HP: F9 / Esc
   - Lenovo: F12 / Fn+F12
   - Asus: Esc / F8
   - Acer: F12
   - Generic: F12 / F10 / Esc
4. Pilih USB drive dari boot menu
5. GRUB menu muncul → pilih "Try or Install Ubuntu"
```

### Installation Wizard

```
Step 1: Pilih Bahasa
  - Bahasa Indonesia / English
  - Klik "Install Ubuntu"

Step 2: Keyboard Layout
  - Pilih layout keyboard (default biasanya OK)
  - Atau klik "Detect Keyboard Layout"

Step 3: Wireless
  - Connect ke WiFi (opsional, bisa skip)
  - Kalau pakai Ethernet, langsung connect

Step 4: Installation Type
  ┌──────────────────────────────────────────────────┐
  │  A. "Install Ubuntu alongside Windows"          │
  │     (dual boot — recommended untuk pemula)       │
  │                                                  │
  │  B. "Erase disk and install Ubuntu"             │
  │     (hapus semua data — fresh install)           │
  │                                                  │
  │  C. "Something else"                             │
  │     (manual partitioning — for advanced users)   │
  └──────────────────────────────────────────────────┘

Step 5: Disk Configuration (kalau pilih "Something else")
  ┌──────────────────────────────────────────────────┐
  │  Partisi Manual (Recommended):                   │
  │                                                  │
  │  /boot/efi   512 MB   FAT32    (UEFI partition) │
  │  /           50+ GB   ext4     (root)            │
  │  /home       sisa     ext4     (user data)       │
  │  swap        2-8 GB   swap     (see below)       │
  │                                                  │
  │  Swap size guide:                                │
  │  RAM < 2 GB  → swap = 2x RAM                     │
  │  RAM 2-8 GB  → swap = RAM                        │
  │  RAM > 8 GB  → swap = 2-4 GB (or none)          │
  │                                                  │
  │  For hibernation: swap = RAM + 2 GB             │
  └──────────────────────────────────────────────────┘

Step 6: Timezone
  - Click peta untuk pilih timezone
  - WIB = Asia/Jakarta

Step 7: User Account
  - Your name: nama lengkap
  - Username: lowercase, no spaces
  - Password: strong password
  - "Log in automatically" vs "Require password"

Step 8: Tunggu instalasi selesai
  - Bisa lihat slideshow tentang Ubuntu
  - Biasanya 10-30 menit tergantung hardware

Step 9: Restart
  - Klik "Restart Now"
  - Cabut USB kalau diminta
```

---

## Instalasi Ubuntu Server

### Boot & Initial Screen

```
1. Boot dari USB
2. GRUB menu → pilih "Try or Install Ubuntu Server"
3. Pilih bahasa
4. Keyboard layout
```

### Network Configuration

```
Step 1: Network Connections
  - DHCP otomatis assign IP via Ethernet
  - Kalau WiFi: pilih "Configure wireless network"
  - Biasanya sudah dapat IP dari router
```

### Proxy & Mirror

```
Step 2: Proxy (skip kalau tidak ada)
Step 3: Archive Mirror
  - Default: archive.ubuntu.com
  - Ganti kalau ada mirror lokal lebih cepat
  - Contoh: mirrors.diklat.info/ubuntu
```

### Disk Configuration

```
Step 4: Storage Configuration
  ┌──────────────────────────────────────────────────┐
  │  A. Use an entire disk (simple)                  │
  │     - Otomatis buat partisi                      │
  │     - Bisa centang "Set up as LVM"              │
  │                                                  │
  │  B. Manual partitioning                          │
  │     - Full control                               │
  │     - Recommended setup:                         │
  │       /boot    1 GB    ext4                     │
  │       /boot/efi 512 MB  fat32                   │
  │       /        30 GB   ext4                     │
  │       /home    sisa    ext4                     │
  │       swap     2 GB    swap                     │
  │                                                  │
  │     Dengan LVM:                                  │
  │       /boot    1 GB    ext4                     │
  │       /boot/efi 512 MB  fat32                   │
  │       VG: ubuntu-vg                              │
  │         /        30 GB   ext4                   │
  │         /home    sisa    ext4                   │
  │         swap     2 GB    swap                   │
  └──────────────────────────────────────────────────┘
```

### Profile Setup

```
Step 5: Profile Setup
  - Your name: Admin
  - Server name: myserver
  - Username: admin
  - Password: strong_password
```

### SSH Setup

```
Step 6: SSH Setup
  - Centang "Install OpenSSH server"
  - Import SSH identity: No (kecuali punya existing key)
```

### Featured Server Snaps

```
Step 7: Featured Server Snaps
  - Pilih sesuai kebutuhan:
    ☐ docker
    ☐ microk8s
    ☐ nextcloud
    ☐ canonical-livepatch
  - Bisa install nanti, jadi skip juga OK
```

### Tunggu & Restart

```
Step 8: Tunggu instalasi selesai
Step 9: Reboot
  - Cabut USB
  - Login dengan username/password yang dibuat
```

---

## Post-Installation Setup

### Update System

```bash
# Update package list & upgrade semua packages
sudo apt update && sudo apt upgrade -y

# Kalau ada kernel update, restart
sudo reboot

# Hapus packages yang tidak dibutuhkan
sudo apt autoremove -y
```

### Enable Additional Repositories

```bash
# Enable universe, multiverse, restricted
sudo add-apt-repository universe
sudo add-apt-repository multiverse
sudo add-apt-repository restricted

# Update lagi
sudo apt update
```

### Install Build Essentials

```bash
# Compiler & build tools
sudo apt install -y build-essential gcc make cmake

# Git
sudo apt install -y git

# curl, wget, dll
sudo apt install -y curl wget unzip zip tar

# Text editors
sudo apt install -y vim nano

# Network tools
sudo apt install -y net-tools dnsutils iputils-ping

# System monitoring
sudo apt install -y htop iotop nethogs
```

### Configure Firewall (UFW)

```bash
# Enable firewall
sudo ufw enable

# Default policy
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH
sudo ufw allow ssh
# Atau specific port
sudo ufw allow 22/tcp

# Allow HTTP/HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Allow specific IP
sudo ufw allow from 192.168.1.0/24

# Check status
sudo ufw status verbose
```

### SSH Hardening (Server)

```bash
# Edit SSH config
sudo nano /etc/ssh/sshd_config
```

```ini
# /etc/ssh/sshd_config — Security hardening

# Disable root login
PermitRootLogin no

# Use SSH key only (disable password auth)
PasswordAuthentication no
PubkeyAuthentication yes

# Change default port (opsional, security by obscurity)
Port 2222

# Limit users
AllowUsers admin deploy

# Idle timeout (5 minutes)
ClientAliveInterval 300
ClientAliveCountMax 2

# Disable X11 forwarding
X11Forwarding no

# Limit authentication attempts
MaxAuthTries 3
```

```bash
# Restart SSH
sudo systemctl restart sshd

# ⚠️ JANGAN tutup session SSH yang ada!
# Test dulu di terminal baru sebelum disconnect
ssh -p 2222 admin@server_ip
```

### Setup SSH Key Authentication

```bash
# Di LOCAL machine (bukan server)
ssh-keygen -t ed25519 -C "your_email"

# Copy public key ke server
ssh-copy-id -i ~/.ssh/id_ed25519.pub admin@server_ip

# Test login (harusnya tanpa password)
ssh admin@server_ip

# Kalau sudah yakin, disable password auth di server
sudo nano /etc/ssh/sshd_config
# PasswordAuthentication no
sudo systemctl restart sshd
```

### Configure Timezone & NTP

```bash
# Set timezone
sudo timedatectl set-timezone Asia/Jakarta

# Enable NTP
sudo timedatectl set-ntp on

# Check status
timedatectl status

# Install chrony untuk better NTP
sudo apt install -y chrony
sudo systemctl enable chrony
sudo systemctl start chrony
```

### Create Swap File (kalau tidak buat saat instalasi)

```bash
# Check existing swap
swapon --show
free -h

# Buat swap file (contoh 2 GB)
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Make permanent
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# Verify
swapon --show
free -h
```

---

## Instalasi Aplikasi Essential

### Web Browser

```bash
# Firefox (default, sudah terinstall)

# Google Chrome
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo dpkg -i google-chrome-stable_current_amd64.deb
sudo apt install -f -y

# Brave Browser
sudo apt install -y curl
sudo curl -fsSLo /usr/share/keyrings/brave-browser-archive-keyring.gpg \
  https://brave-browser-apt-release.s3.brave.com/brave-browser-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/brave-browser-archive-keyring.gpg arch=amd64] \
  https://brave-browser-apt-release.s3.brave.com/ stable main" | \
  sudo tee /etc/apt/sources.list.d/brave-browser-release.list
sudo apt update
sudo apt install -y brave-browser
```

### Development Tools

```bash
# Node.js (via NodeSource)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Python
sudo apt install -y python3 python3-pip python3-venv

# Docker
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin
sudo usermod -aG docker $USER

# Docker Compose
sudo apt install -y docker-compose-plugin

# VS Code
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -D -o root -g root -m 644 packages.microsoft.gpg /etc/apt/keyrings/packages.microsoft.gpg
echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/keyrings/packages.microsoft.gpg] \
  https://packages.microsoft.com/repos/code stable main" | \
  sudo tee /etc/apt/sources.list.d/vscode.list > /dev/null
sudo apt update
sudo apt install -y code
```

### Media & Utilities

```bash
# VLC
sudo apt install -y vlc

# GIMP
sudo apt install -y gimp

# OBS Studio
sudo apt install -y obs-studio

# LibreOffice (Desktop)
sudo apt install -y libreoffice

# Archive tools
sudo apt install -y p7zip-full p7zip-rar unrar

# Syncthing (file sync)
sudo apt install -y syncthing
```

---

## Suspend/Hibernate Fix

### Fix Suspend Issues (Common on Laptops)

```bash
# Check current suspend status
systemctl status sleep.target

# Edit grub untuk fix suspend
sudo nano /etc/default/grub
```

```ini
# Tambah parameter ini ke GRUB_CMDLINE_LINUX_DEFAULT
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash acpi_sleep=nonvs"
```

```bash
# Update grub
sudo update-grub

# Restart
sudo reboot
```

### Enable Hibernate

```bash
# Check swap UUID
sudo blkid | grep swap

# Edit grub
sudo nano /etc/default/grub
```

```ini
# Tambah resume parameter
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash resume=UUID=your-swap-uuid"
```

```bash
# Edit initramfs
sudo nano /etc/initramfs-tools/conf.d/resume
```
```
RESUME=UUID=your-swap-uuid
```

```bash
# Update
sudo update-grub
sudo update-initramfs -u

# Test hibernate
sudo systemctl hibernate
```

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
