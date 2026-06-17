# Tuning & Optimasi Performa Ubuntu

> Panduan tuning performa Ubuntu: kernel, I/O, memory, network, dan aplikasi.

## Daftar Isi

- [System Monitoring](#system-monitoring)
- [Kernel Tuning (sysctl)](#kernel-tuning-sysctl)
- [Memory Management](#memory-management)
- [Disk I/O Tuning](#disk-io-tuning)
- [CPU & Process Tuning](#cpu--process-tuning)
- [Network Tuning](#network-tuning)
- [File System Optimization](#file-system-optimization)
- [Swap Optimization](#swap-optimization)
- [GNOME Desktop Optimization](#gnome-desktop-optimization)
- [Services & Startup Optimization](#services--startup-optimization)
- [Docker Optimization](#docker-optimization)
- [Database Optimization (PostgreSQL)](#database-optimization-postgresql)
- [SSD Specific Tuning](#ssd-specific-tuning)
- [Laptop Specific](#laptop-specific)

---

## System Monitoring

### Monitoring Tools

```bash
# Install monitoring tools
sudo apt install -y htop iotop nethogs sysstat glances

# ── htop ──
# Interactive process viewer
htop
# F6: sort by column
# F9: kill process
# F4: filter

# ── iotop ──
# I/O usage per process
sudo iotop

# ── nethogs ──
# Network usage per process
sudo nethogs

# ── glances ──
# All-in-one monitoring
glances

# ── vmstat ──
# Virtual memory stats
vmstat 1        # update setiap 1 detik
vmstat 5 5      # 5 reports, masing2 5 detik interval

# ── iostat ──
# I/O statistics
iostat -x 1     # extended stats, 1 sec interval

# ── dstat ──
# Comprehensive stats
sudo apt install -y dstat
dstat --cpu --mem --net --disk --load --top-cpu --top-mem

# ── sar ──
# System activity reporter (install sysstat)
sudo apt install -y sysstat
sudo systemctl enable sysstat
sudo systemctl start sysstat
sar -u 1 5      # CPU usage, 1s interval, 5 times
sar -r 1 5      # Memory usage
sar -d 1 5      # Disk activity

# ── System resource check ──
# CPU
lscpu
cat /proc/cpuinfo

# Memory
free -h
cat /proc/meminfo

# Disk
df -h
lsblk
sudo fdisk -l

# GPU (Intel)
sudo apt install -y intel-gpu-tools
sudo intel_gpu_top

# GPU (NVIDIA)
nvidia-smi

# GPU (AMD)
sudo apt install -y radeontop
radeontop

# Temperature
sudo apt install -y lm-sensors
sudo sensors-detect
sensors

# Netdata — Real-time web monitoring
sudo apt install -y netdata
sudo systemctl enable netdata
sudo systemctl start netdata
# Buka browser: http://localhost:19999
```

### Benchmarking

```bash
# CPU benchmark
sudo apt install -y sysbench
sysbench cpu --cpu-max-prime=20000 --threads=$(nproc) run

# Memory benchmark
sysbench memory --memory-block-size=1K --memory-total-size=10G run

# Disk benchmark
# Sequential read
sudo hdparm -Tt /dev/sda
# Write speed
dd if=/dev/zero of=~/testfile bs=1G count=1 oflag=direct
# Read speed (after clearing cache)
sudo sh -c "sync && echo 3 > /proc/sys/vm/drop_caches"
dd if=~/testfile of=/dev/null bs=1G count=1 iflag=direct
rm ~/testfile

# FIO — Advanced disk benchmark
sudo apt install -y fio
# Random read IOPS
fio --name=randread --ioengine=libaio --iodepth=16 --rw=randread \
    --bs=4k --direct=1 --size=1G --numjobs=4 --runtime=60 --group_reporting
# Random write IOPS
fio --name=randwrite --ioengine=libaio --iodepth=16 --rw=randwrite \
    --bs=4k --direct=1 --size=1G --numjobs=4 --runtime=60 --group_reporting

# Network speed test
# Install iperf3
sudo apt install -y iperf3
# Server side: iperf3 -s
# Client side: iperf3 -c server_ip

# Internet speed
curl -s https://raw.githubusercontent.com/sivel/speedtest-cli/master/speedtest.py | python3
```

---

## Kernel Tuning (sysctl)

### Apply sysctl Settings

```bash
# Edit sysctl config
sudo nano /etc/sysctl.d/99-performance.conf
```

```ini
# /etc/sysctl.d/99-performance.conf

# ── VIRTUAL MEMORY ──

# Reduce swappiness (favor RAM over swap)
# Default: 60 | SSD: 10-20 | Server: 1-10
vm.swappiness = 10

# Improve cache management
# Default: 100 | Lower = prefer keeping directory/inode cache
vm.vfs_cache_pressure = 50

# Percentage of memory that contains dirty pages before writing to disk
# Default: 20 | Desktop: 15 | Server: 5
vm.dirty_ratio = 15

# Percentage of memory before background writeback starts
# Default: 10
vm.dirty_background_ratio = 5

# Writeback interval (centiseconds)
# Default: 500 (5 seconds)
vm.dirty_writeback_centisecs = 1500

# Enable memory overcommit
# 0 = heuristic (default), 1 = always overcommit, 2 = never overcommit
vm.overcommit_memory = 0

# Overcommit ratio (only matters when overcommit_memory=2)
vm.overcommit_ratio = 80

# ── NETWORK ──

# Increase network backlog
net.core.netdev_max_backlog = 65536
net.core.somaxconn = 65535

# TCP buffer sizes (min, default, max in bytes)
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_rmem = 4096 87380 16777216
net.ipv4.tcp_wmem = 4096 65536 16777216

# TCP congestion control
net.ipv4.tcp_congestion_control = bbr
net.core.default_qdisc = fq

# Increase local port range
net.ipv4.ip_local_port_range = 1024 65535

# Reduce TIME_WAIT
net.ipv4.tcp_fin_timeout = 15

# Enable TCP Fast Open
net.ipv4.tcp_fastopen = 3

# TCP keepalive settings
net.ipv4.tcp_keepalive_time = 600
net.ipv4.tcp_keepalive_intvl = 60
net.ipv4.tcp_keepalive_probes = 5

# Reuse TIME_WAIT sockets
net.ipv4.tcp_tw_reuse = 1

# ── KERNEL ──

# Increase PID limit
kernel.pid_max = 4194304

# Increase file handles
fs.file-max = 2097152
fs.inotify.max_user_watches = 524288

# Scheduler latency (lower = more responsive, more power)
# Desktop: 1000000 (1ms) | Server: 20000000 (20ms)
kernel.sched_latency_ns = 1000000

# Disable kernel printk messages (reduce log spam)
kernel.printk = 3 3 3 3

# Panic behavior: reboot after 10 seconds on kernel panic
kernel.panic = 10
```

```bash
# Apply settings tanpa reboot
sudo sysctl --system

# Verify specific setting
sysctl vm.swappiness
sysctl net.ipv4.tcp_congestion_control
```

---

## Memory Management

### Understanding Memory Usage

```bash
# Lihat memory usage detail
free -h

# Output:
#               total   used   free   shared  buff/cache   available
# Mem:           16Gi  8.2Gi  2.1Gi   512Mi       5.7Gi      7.1Gi
# Swap:         2.0Gi  256Mi  1.7Gi

# ⚠️ JANGAN panikal kalau "free" kecil!
# Yang penting adalah "available" — memori yang bisa digunakan

# Check memory info
cat /proc/meminfo | head -20

# Check OOM kills
dmesg | grep -i "out of memory"
sudo journalctl -k | grep -i "oom"

# Lihat process yang pake memory paling banyak
ps aux --sort=-%mem | head -20

# Check hugepages
cat /proc/meminfo | grep -i huge

# Lihat NUMA topology (multi-socket systems)
numactl --hardware
```

### OOM Killer Tuning

```bash
# OOM score — semakin tinggi, semakin likely di-kill
# Lihat OOM score
cat /proc/<pid>/oom_score

# Adjust OOM score (-1000 = never kill, 1000 = always kill first)
echo -1000 | sudo tee /proc/<pid>/oom_score_adj

# Make it permanent via systemd
sudo systemctl edit postgresql
```
```ini
[Service]
OOMScoreAdjust=-1000
```

### Transparent Huge Pages (THP)

```bash
# Check THP status
cat /sys/kernel/mm/transparent_hugepage/enabled
# [always] madvise never  ← "always" means THP is on

# Disable THP (recommended for databases like PostgreSQL, Redis)
echo never | sudo tee /sys/kernel/mm/transparent_hugepage/enabled
echo never | sudo tee /sys/kernel/mm/transparent_hugepage/defrag

# Make permanent via grub
sudo nano /etc/default/grub
```
```ini
GRUB_CMDLINE_LINUX_DEFAULT="transparent_hugepage=never"
```
```bash
sudo update-grab
sudo reboot
```

---

## Disk I/O Tuning

### I/O Schedulers

```bash
# Check current scheduler
cat /sys/block/sda/queue/scheduler
# [mq-deadline] none ← bracket = active

# Set scheduler for HDD
echo mq-deadline | sudo tee /sys/block/sda/queue/scheduler

# Set scheduler for SSD/NVMe
echo none | sudo tee /sys/block/nvme0n1/queue/scheduler
# NVMe drives: "none" (passthrough) is usually best

# Set scheduler for HDD: BFQ is responsive for desktop
echo bfq | sudo tee /sys/block/sda/queue/scheduler

# Scheduler Guide:
# ┌──────────────┬──────────────────────────────────┐
# │ none         │ NVMe SSD (already fast)          │
# │ mq-deadline  │ SATA SSD, general purpose        │
# │ bfq          │ HDD, desktop (responsive)        │
# │ kyber        │ Fast storage, low latency        │
# └──────────────┴──────────────────────────────────┘
```

### Read-Ahead Tuning

```bash
# Check current read-ahead (in sectors, 1 sector = 512 bytes)
sudo blockdev --getra /dev/sda
# 256 = 128 KB read-ahead

# Set read-ahead (for sequential workloads — larger is better)
sudo blockdev --setra 2048 /dev/sda    # 1 MB read-ahead
sudo blockdev --setra 4096 /dev/sda    # 2 MB read-ahead

# Apply to all block devices
for disk in /sys/block/sd*; do
    echo 2048 | sudo tee $disk/queue/read_ahead_kb
done
```

### Disk Mount Options (fstab)

```bash
# Edit fstab
sudo nano /etc/fstab
```

```ini
# /etc/fstab — Ext4 mount options for SSD
UUID=xxx  /  ext4  defaults,noatime,nodiratime,discard,commit=60  0  1

# /etc/fst4 — Mount options explained:
# noatime    — Don't update access times (reduces writes)
# nodiratime — Don't update directory access times
# discard    — Enable TRIM for SSD
# commit=60  — Sync every 60 seconds instead of 5 (reduces journal writes)
# nofail     — Don't fail boot jika disk tidak ada

# For HDD-only systems (no SSD):
# UUID=xxx  /  ext4  defaults,noatime,nodiratime  0  1

# For data partitions (mostly reads, large files):
# UUID=xxx  /data  ext4  defaults,noatime,nodiratime,lazytime  0  2
```

```bash
# Apply tanpa reboot
sudo mount -o remount /
```

---

## Laptop Specific

### TLP — Advanced Power Management

```bash
# Install TLP
sudo apt install -y tlp tlp-rdw

# Start TLP
sudo tlp start
sudo systemctl enable tlp

# Check status
sudo tlp-stat -s

# Lihat power usage
sudo tlp-stat -b       # Battery

# Lihat temperatures
sudo tlp-stat -t       # Temperatures

# Lihat disk settings
sudo tlp-stat -d       # Disks
```

### CPU Frequency Scaling

```bash
# Check current governor
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor

# Available governors:
# performance — Max frequency always
# powersave    — Min frequency always
# ondemand     — Scales based on load
# conservative — Like ondemand but more gradual
# schedutil    — Kernel-driven (best for most cases)

# Set governor (temporary)
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

# Install cpufrequtils
sudo apt install -y cpufrequtils
sudo systemctl enable cpufrequtils

# Set governor permanently
sudo nano /etc/default/cpufrequtils
```
```
GOVERNOR="performance"
```

### Thermald — Thermal Management

```bash
# Install
sudo apt install -y thermald

# Start
sudo systemctl enable thermald
sudo systemctl start thermald

# Check current temp
sensors

# Monitor thermal
watch -n 1 sensors
```

---

## Docker Optimization

### Daemon Configuration

```json
// /etc/docker/daemon.json
{
    "log-driver": "json-file",
    "log-opts": {
        "max-size": "10m",
        "max-file": "3"
    },
    "storage-driver": "overlay2",
    "default-ulimits": {
        "nofile": {
            "Name": "nofile",
            "Hard": 65536,
            "Soft": 65536
        }
    },
    "live-restore": true,
    "default-address-pools": [
        {"base": "172.17.0.0/16", "size": 16},
        {"base": "172.18.0.0/16", "size": 16},
        {"base": "172.19.0.0/16", "size": 16}
    ],
    "metrics-addr": "0.0.0.0:9323",
    "experimental": true
}
```

```bash
# Apply
sudo systemctl restart docker
```

### Container Resource Limits

```yaml
# docker-compose.yml
services:
  web:
    image: nginx
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 128M
    # Atau via docker run:
    # docker run --cpus=1 --memory=512m nginx
```

### Clean Up

```bash
# Remove unused containers, images, networks, volumes
docker system prune -a --volumes

# Monitor container resources
docker stats
```

---

## Database Optimization (PostgreSQL)

```bash
# Edit PostgreSQL config
sudo nano /etc/postgresql/16/main/postgresql.conf
```

```ini
# /etc/postgresql/16/main/postgresql.conf — Tuning untuk 8GB RAM

# ── CONNECTION ──
max_connections = 200
superuser_reserved_connections = 3

# ── MEMORY ──
# 25% of RAM for shared_buffers
shared_buffers = 2GB

# 75% of RAM for effective_cache_size (OS + PG cache)
effective_cache_size = 6GB

# 1/4 of shared_buffers, min 16MB
work_mem = 32MB

# For maintenance operations (VACUUM, CREATE INDEX)
maintenance_work_mem = 512MB

# ── WAL ──
wal_buffers = 64MB
min_wal_size = 1GB
max_wal_size = 4GB
checkpoint_completion_target = 0.9

# ── QUERY PLANNER ──
random_page_cost = 1.1        # SSD: 1.1, HDD: 4.0
effective_io_concurrency = 200 # SSD: 200, HDD: 2

# ── PARALLEL ──
max_worker_processes = 8
max_parallel_workers_per_gather = 4
max_parallel_workers = 8
max_parallel_maintenance_workers = 4

# ── LOGGING ──
log_min_duration_statement = 1000  # Log queries > 1 second
log_checkpoints = on
log_connections = on
log_lock_waits = on

# ── AUTOVACUUM ──
autovacuum = on
autovacuum_max_workers = 3
autovacuum_naptime = 30s
```

```bash
# Apply
sudo systemctl restart postgresql

# Verify
sudo -u postgres psql -c "SHOW shared_buffers;"
sudo -u postgres psql -c "SHOW work_mem;"
```

---

## Reboot & Verify Semua Settings

```bash
# Reboot untuk apply semua perubahan
sudo reboot

# Setelah reboot, verify
echo "=== CPU ==="
cat /proc/cpuinfo | grep "model name" | head -1
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor

echo "=== Memory ==="
free -h
sysctl vm.swappiness
sysctl vm.vfs_cache_pressure

echo "=== Disk ==="
cat /sys/block/sda/queue/scheduler
mount | grep " / "

echo "=== Network ==="
sysctl net.ipv4.tcp_congestion_control
sysctl net.core.somaxconn

echo "=== Temperature ==="
sensors 2>/dev/null || echo "Install lm-sensors"

echo "=== Services ==="
systemctl list-units --type=service --state=running | wc -l
echo "running services"
```

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
