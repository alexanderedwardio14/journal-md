# Networking — Fundamental & Praktis

> Dokumentasi lengkap tentang networking: konsep, protokol, arsitektur, dan troubleshooting.

## Daftar Isi

- [Apa itu Networking?](#apa-itu-networking)
- [Sejarah Singkat](#sejarah-singkat)
- [Model OSI & TCP/IP](#model-osi--tcpip)
- [IP Addressing](#ip-addressing)
  - [IPv4](#ipv4)
  - [IPv6](#ipv6)
  - [Subnetting](#subnetting)
- [Protokol Jaringan](#protokol-jaringan)
  - [HTTP/HTTPS](#httphttps)
  - [DNS](#dns)
  - [DHCP](#dhcp)
  - [TCP vs UDP](#tcp-vs-udp)
  - [TLS/SSL](#tlsssl)
  - [SSH](#ssh)
  - [FTP/SFTP](#ftpsftp)
  - [WebSocket](#websocket)
- [Network devices](#network-devices)
  - [Router](#router)
  - [Switch](#switch)
  - [Firewall](#firewall)
  - [Load Balancer](#load-balancer)
  - [Proxy](#proxy)
  - [CDN](#cdn)
- [Network Topologies](#network-topologies)
- [DNS Deep Dive](#dns-deep-dive)
- [Load Balancing](#load-balancing)
- [Firewall & Security](#firewall--security)
- [VPN](#vpn)
- [Network Troubleshooting](#network-troubleshooting)
- [Cloud Networking](#cloud-networking)
- [Referensi](#referensi)

---

## Apa itu Networking?

**Networking** adalah praktik **menghubungkan dua atau lebih device** agar bisa berkomunikasi dan berbagi resources. Networking adalah backbone dari internet, infrastruktur cloud, dan DevOps.

```
┌──────────────────────────────────────────────────────────┐
│                    NETWORKING                             │
│                                                          │
│   Device A ◀────────▶ Router ◀────────▶ Device B        │
│      │                  │                    │           │
│      └────── LAN ───────┘          ┌───────┘           │
│         (Local Area                │                     │
│          Network)        Internet / WAN                   │
│                           (Wide Area                      │
│                            Network)                       │
└──────────────────────────────────────────────────────────┘
```

### Jenis Network

| Tipe | Jangkauan | Contoh |
|---|---|---|
| **PAN** (Personal) | ~1 meter | Bluetooth keyboard |
| **LAN** (Local) | Gedung/kantor | Kantor WiFi |
| **MAN** (Metropolitan) | Kota | City-wide fiber |
| **WAN** (Wide) | Negara/dunia | Internet |
| **VPN** (Virtual) | Anywhere | Remote work tunnel |

---

## Sejarah Singkat

```
┌──────────────────────────────────────────────────────────┐
│ 1969  — ARPANET, 4 nodes (UCLA, Stanford, UCSB, Utah)  │
│          Packet-switching network                        │
│ 1973  — TCP/IP dikembangkan (Cerf & Kahn)              │
│ 1983  — ARPANET adopsi TCP/IP (birth of Internet)       │
│ 1989  — Tim Berners-Lee: World Wide Web (HTTP)           │
│ 1990  — DNS system formalized                            │
│ 1993  — Mosaic browser → Web goes mainstream              │
│ 1995  — IPv6 standard published                           │
│ 1998  — Google founded                                   │
│ 2000s — Broadband, WiFi (802.11), 3G                     │
│ 2010s — Cloud computing, SDN, containers networking      │
│ 2020s — 5G, edge computing, zero trust                   │
└──────────────────────────────────────────────────────────┘
```

---

## Model OSI & TCP/IP

### OSI Model (7 Layers)

```
┌─────────────────────────────────────────────────────────────┐
│                      OSI MODEL                               │
│                                                              │
│  Layer 7  │ Application  │ HTTP, DNS, SMTP, FTP, SSH        │
│  Layer 6  │ Presentation │ SSL/TLS, JPEG, ASCII             │
│  Layer 5  │ Session      │ NetBIOS, RPC, PPTP               │
│  Layer 4  │ Transport    │ TCP, UDP, SCTP                   │
│  Layer 3  │ Network      │ IP, ICMP, ARP, OSPF, BGP         │
│  Layer 2  │ Data Link    │ Ethernet, Wi-Fi, MAC addressing  │
│  Layer 1  │ Physical     │ Cables, radio waves, signals     │
│           │              │                                   │
│           │  APPLI-      │ Data unit: Data                  │
│           │  CATION      │ Data unit: Data                  │
│           │  TRANS-      │ Data unit: Segment / Datagram    │
│           │  PORT        │ Data unit: Packet                │
│           │  DATA LINK   │ Data unit: Frame                 │
│           │  PHYSICAL    │ Data unit: Bits                  │
└─────────────────────────────────────────────────────────────┘
```

### TCP/IP Model (4 Layers)

```
┌─────────────────────────────────────────────────┐
│               TCP/IP MODEL                       │
│                                                  │
│  Layer 4  │ Application  │ ≈ OSI 5-7            │
│  Layer 3  │ Transport    │ ≈ OSI 4              │
│  Layer 2  │ Internet     │ ≈ OSI 3              │
│  Layer 1  │ Network      │ ≈ OSI 1-2            │
│           │ Access       │                       │
└─────────────────────────────────────────────────┘
```

### Perbandingan

```
OSI:        Application → Presentation → Session → Transport → Network → Data Link → Physical
TCP/IP:     Application  ------------------------→ Transport → Internet → Network Access
```

### Encapsulation

```
SEND:
  Data → Segment → Packet → Frame → Bits
  (Layer 7→1: each layer adds its header)

RECEIVE:
  Bits → Frame → Packet → Segment → Data
  (Layer 1→7: each layer strips its header)
```

---

## IP Addressing

### IPv4

```
Format:    xxx.xxx.xxx.xxx (4 octets, dipisah titik)
           Setiap octet: 0-255
           Total: ~4.3 miliar addresses

Contoh:    192.168.1.100
           10.0.0.1
           172.16.254.1

Binary:    192.168.1.100 =
           11000000.10101000.00000001.01100100
```

### IP Classes (Legacy)

| Class | Range | Default Subnet | Private Range |
|---|---|---|---|
| **A** | 1.0.0.0 – 126.255.255.255 | 255.0.0.0 (/8) | 10.0.0.0/8 |
| **B** | 128.0.0.0 – 191.255.255.255 | 255.255.0.0 (/16) | 172.16.0.0/12 |
| **C** | 192.0.0.0 – 223.255.255.255 | 255.255.255.0 (/24) | 192.168.0.0/16 |
| **D** | 224.0.0.0 – 239.255.255.255 | Multicast | — |
| **E** | 240.0.0.0 – 255.255.255.255 | Reserved | — |

### Private IP Ranges (RFC 1918)

| Range | CIDR | Jumlah |
|---|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | 16.7 juta |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | 1 juta |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | 65 ribu |

### IPv6

```
Format:     8 groups dari 4 hex digits, dipisah titik dua
            2001:0db8:85a3:0000:0000:8a2e:0370:7334

Shortened:  2001:db8:85a3::8a2e:370:7334
            (leading zeros bisa dihilangkan, :: = consecutive zeros)

Total:      3.4 × 10^38 addresses (essentially unlimited)

Types:
  - Unicast:     One-to-one
  - Multicast:   One-to-many
  - Anycast:     One-to-nearest
  - (No broadcast in IPv6)
```

### CIDR Notation

```
/8    = 255.0.0.0       = 16,777,214 hosts
/16   = 255.255.0.0     = 65,534 hosts
/24   = 255.255.255.0   = 254 hosts
/25   = 255.255.255.128 = 126 hosts
/26   = 255.255.255.192 = 62 hosts
/27   = 255.255.255.224 = 30 hosts /28   = 255.255.255.240 = 14 hosts
/29   = 255.255.255.248 = 6 hosts
/30   = 255.255.255.252 = 2 hosts (point-to-point)
/32   = 255.255.255.255 = 1 host (specific IP)
```

### Subnetting

```
Contoh: Network 192.168.10.0/24, pecah jadi 4 subnet

/24 = 255.255.255.0
/26 = 255.255.255.192  (tambah 2 bits ke network)

Subnet 1: 192.168.10.0/26
  Network:   192.168.10.0
  First:     192.168.10.1
  Last:      192.168.10.62
  Broadcast: 192.168.10.63
  Hosts:     62

Subnet 2: 192.168.10.64/26
  Network:   192.168.10.64
  First:     192.168.10.65
  Last:      192.168.10.126
  Broadcast: 192.168.10.127
  Hosts:     62

Subnet 3: 192.168.10.128/26
  Network:   192.168.10.128
  First:     192.168.10.129
  Last:      192.168.10.190
  Broadcast: 192.168.10.191
  Hosts:     62

Subnet 4: 192.168.10.192/26
  Network:   192.168.10.192
  First:     192.168.10.193
  Last:      192.168.10.254
  Broadcast: 192.168.10.255
  Hosts:     62
```

---

## Protokol Jaringan

### HTTP/HTTPS

```
HTTP/1.1 (1997):
  - Text-based
  - One request per connection (keep-alive helps)
  - Headers not compressed

HTTP/2 (2015):
  - Binary framing
  - Multiplexing (multiple requests per connection)
  - Header compression (HPACK)
  - Server push

HTTP/3 (2022):
  - Based on QUIC (UDP-based)
  - Zero-RTT connection establishment
  - Better performance on lossy connections
```

#### HTTP Methods

| Method | Deskripsi | Idempotent | Safe |
|---|---|---|---|
| `GET` | Read resource | ✅ | ✅ |
| `POST` | Create resource | ❌ | ❌ |
| `PUT` | Replace resource | ✅ | ❌ |
| `PATCH` | Partial update | ❌ | ❌ |
| `DELETE` | Delete resource | ✅ | ❌ |
| `HEAD` | Headers only | ✅ | ✅ |
| `OPTIONS` | Allowed methods | ✅ | ✅ |

#### HTTP Status Codes

```
1xx Informational
  100 Continue
  101 Switching Protocols

2xx Success
  200 OK
  201 Created
  204 No Content

3xx Redirection
  301 Moved Permanently
  302 Found (temporary redirect)
  304 Not Modified (cache)

4xx Client Error
  400 Bad Request
  401 Unauthorized (not authenticated)
  403 Forbidden (authenticated, not allowed)
  404 Not Found
  405 Method Not Allowed
  409 Conflict
  422 Unprocessable Entity
  429 Too Many Requests

5xx Server Error
  500 Internal Server Error
  502 Bad Gateway
  503 Service Unavailable
  504 Gateway Timeout
```

### DNS

```
┌──────────────────────────────────────────────────────┐
│                   DNS RESOLUTION                      │
│                                                       │
│  Client ──▶ Recursive ──▶ Root (.)                   │
│  Browser   Resolver     ──▶ TLD (.com)               │
│                            ──▶ Authoritative          │
│                                (example.com)         │
│                                                       │
│  Returns: 93.184.216.34                               │
└──────────────────────────────────────────────────────┘
```

#### Record Types

| Record | Fungsi | Contoh |
|---|---|---|
| **A** | Domain → IPv4 | `example.com → 93.184.216.34` |
| **AAAA** | Domain → IPv6 | `example.com → 2606:2800:220:1::` |
| **CNAME** | Alias → Domain | `www.example.com → example.com` |
| **MX** | Mail server | `example.com → mail.example.com` |
| **TXT** | Text info (SPF, DKIM, verification) | `v=spf1 include:_spf.google.com ~all` |
| **NS** | Name server | `example.com → ns1.example.com` |
| **SRV** | Service location | `_sip._tcp.example.com → sipserver:5060` |
| **SOA** | Start of authority | Primary nameserver info |
| **PTR** | Reverse DNS (IP → Domain) | `34.216.184.93 → example.com` |

### DHCP

```
DORA Process:
  Discover ──▶ Offer ──▶ Request ──▶ Acknowledge

┌──────────┐
│  Client   │──── DHCP Discover (broadcast) ────
└──────────┘
                                              ┌──────────┐
                                 ◀──────────│   DHCP   │
            DHCP Offer ◀─────────────       │  Server  │
                                              └──────────┘
┌──────────┐                                  192.168.1.100
│  Client   │──── DHCP Request ──────────────▶  Lease: 86400s
└──────────┘                                  Gateway: 192.168.1.1
            DHCP ACK ◀────────────────────── DNS: 8.8.8.8
```

### TCP vs UDP

| Aspek | TCP | UDP |
|---|---|---|
| **Connection** | Connection-oriented | Connectionless |
| **Reliability** | Guaranteed delivery | No guarantee |
| **Ordering** | Ordered | No ordering |
| **Speed** | Slower | Faster |
| **Header** | 20-60 bytes | 8 bytes |
| **Handshake** | 3-way (SYN, SYN-ACK, ACK) | None |
| **Use Cases** | Web, email, SSH, FTP | Video, gaming, DNS, VoIP |

#### TCP Three-Way Handshake

```
Client                    Server
  │                         │
  │──── SYN (seq=x) ──────▶│
  │                         │
  │◀── SYN-ACK (seq=y,     │
  │    ack=x+1) ──────────│
  │                         │
  │──── ACK (ack=y+1) ───▶│
  │                         │
  └─── Connection Established ──┘
```

#### TCP Four-Way Termination

```
Client                    Server
  │                         │
  │──── FIN ──────────────▶│
  │                         │
  │◀── ACK ────────────────│
  │                         │
  │◀── FIN ────────────────│
  │                         │
  │──── ACK ──────────────▶│
  │                         │
  └─── Connection Closed ──────┘
```

### TLS/SSL

```
TLS 1.3 Handshake:
Client                                    Server
  │                                         │
  │──── ClientHello ───────────────────────▶│
  │     (supported cipher suites, key share) │
  │                                         │
  │◀── ServerHello ────────────────────────│
  │     (selected cipher, certificate,      │
  │      key share, finished)               │
  │                                         │
  │──── Finished + Encrypted Data ─────────▶│
  │                                         │
  │◀── Encrypted Data ─────────────────────│
  │                                         │
  └─── Secure Channel Established ────────────┘

Versi:
  SSL 2.0, 3.0 — BROKEN, jangan pakai
  TLS 1.0, 1.1 — Deprecated
  TLS 1.2 — Still widely used (2018)
  TLS 1.3 — Current standard, faster + more secure
```

### SSH

```
SSH Port: 22 (default)

# Connect
ssh user@hostname
ssh -i ~/.ssh/id_rsa user@192.168.1.100

# Generate key pair
ssh-keygen -t ed25519 -C "your_email"

# Copy public key to server
ssh-copy-id user@hostname

# Port forwarding
ssh -L 8080:localhost:80 user@hostname  # Local forward
ssh -R 9090:localhost:3000 user@hostname # Remote forward

# Config file (~/.ssh/config)
Host myserver
    HostName 192.168.1.100
    User admin
    IdentityFile ~/.ssh/id_ed25519
    ForwardAgent yes
```

### FTP/SFTP

| Aspek | FTP | SFTP |
|---|---|---|
| **Port** | 20, 21 | 22 |
| **Security** | Plain text | Encrypted (SSH) |
| **Authentication** | Basic | SSH keys |

```bash
# SFTP (recommended)
sftp user@hostname
# put file.txt
# get file.txt
# ls, cd, mkdir, dll

# scp (simple secure copy)
scp file.txt user@hostname:/path/
scp -r user@hostname:/path/ local/

# rsync (efficient sync, delta transfer)
rsync -avz --progress local/ user@hostname:/path/
rsync -avz --delete --exclude='.git/' src/ user@hostname:/var/www/
```

### WebSocket

```
Client                                    Server
  │                                         │
  │──── HTTP Upgrade Request ──────────────▶│
  │     GET /ws HTTP/1.1                    │
  │     Upgrade: websocket                  │
  │                                         │
  │◀── 101 Switching Protocols ────────────│
  │                                         │
  │◀═══ Full-duplex WebSocket connection ══▶│
  │     (real-time, bidirectional)          │
  │                                         │
  │──── Frame: "Hello" ────────────────────▶│
  │◀── Frame: "World" ─────────────────────│
  │──── Frame: {action: "update"} ─────────▶│
  │◀── Frame: {status: "ok"} ──────────────│
```

---

## Network Devices

### Router
```
Fungsi:    Menghubungkan antar networks
           Forward packet berdasarkan IP address
           NAT (Network Address Translation)
           Run routing protocols (OSPF, BGP)

Contoh:    Home router (TP-Link, Asus)
           Cisco ISR, Juniper MX
```

### Switch
```
Fungsi:    Menghubungkan devices dalam LAN
           Forward frame berdasarkan MAC address
           VLAN support (Layer 2 / Layer 3)

Contoh:    Cisco Catalyst, Aruba
           Unmanaged switch (simple)
           Managed switch (configurable)
```

### Firewall
```
Fungsi:    Filter traffic berdasarkan rules
           Block/allow berdasarkan IP, port, protocol
           Stateful inspection
           WAF (Web Application Firewall) untuk HTTP

Contos:    iptables/nftables (Linux)
           UFW (Uncomplicated Firewall)
           AWS Security Groups / NACL
           Cloudflare WAF
           Palo Alto, Fortinet (hardware)
```

### Load Balancer
```
Fungsi:    Distribusi traffic ke multiple backend
           Health checks
           SSL termination
           Session persistence

Types:
  Layer 4 (Transport): IP + port based
  Layer 7 (Application): HTTP header, path based

Tools:     nginx, HAProxy
           AWS ALB/NLB, GCP Load Balancer
           Traefik, Envoy
```

### Proxy
```
Forward Proxy (Client side):
  Client ──▶ Proxy ──▸ Internet
  (Hide client IP, content filtering)

Reverse Proxy (Server side):
  Internet ──▶ Proxy ──▶ Backend Servers
  (Hide server, load balancing, SSL termination)

Tools:     nginx, HAProxy, Traefik, Caddy
           Squid, Privoxy
```

### CDN
```
              ┌─── Edge (Jakarta) ───┐
              │                       │
User ──▶ CDN─┼─── Edge (Singapore) ──┼──▶ Origin Server
              │                       │
              └─── Edge (Mumbai) ────┘

Fungsi:    Cache static content di edge servers
           Reduce latency
           DDoS protection
           SSL termination

Tools:     Cloudflare, AWS CloudFront
           Fastly, Akamai, BunnyCDN
```

---

## Network Topologies

```
Star:              Bus:              Ring:
    ●                 ●──●──●──●         ●──●
    │                  (single cable)   │     │
  ●─★─●                               ●     ●
    │                                   \   /
  ●─●─●                                  ●─●

Mesh:                Tree:
  ●─●─●              ●
  │╳│││             / \
  ●─●─●            ●   ●
  │╳│││           /|\  |\
  ●─●─●          ● ● ● ● ●

Hybrid:             Full Mesh:
  ★─★─★              ●─●
  │╳│││              │╳│
  ★─★─★              ●─●
                     │╳│
                     ●─●
```

---

## DNS Deep Dive

### DNS Resolution Flow

```
1. User ketik "www.example.com" di browser

2. Browser cache
   │
   │ miss
   ▼
3. OS cache (hosts file)
   │
   │ miss
   ▼
4. Recursive Resolver (ISP / 8.8.8.8)
   │
   │ miss
   ▼
5. Root Name Server (.)
   │ "Ask .com TLD server"
   ▼
6. TLD Server (.com)
   │ "Ask ns1.example.com"
   ▼
7. Authoritative Name Server (example.com)
   │ "www.example.com = 93.184.216.34"
   ▼
8. Resolver return IP ke client
   (cached dengan TTL)
```

### DNS TTL

```
TTL (Time To Live): berapa lama DNS record di-cache

  TTL=300    → 5 minutes  (frequent changes)
  TTL=3600   → 1 hour     (common)
  TTL=86400  → 24 hours   (stable records)

Saat DNS migration:
  1. Lower TTL to 60 di awal (before change)
  2. Change DNS record
  3. Raise TTL back ke normal
```

---

## Load Balancing

### Algorithms

| Algoritma | Keterangan | Best For |
|---|---|---|
| **Round Robin** | Distribusi bergiliran | Servers sama kapasitas |
| **Weighted Round Robin** | Giliran dengan bobot | Servers beda kapasitas |
| **Least Connections** | Kirim ke server paling sinyal | Variable request duration |
| **IP Hash** | Client IP → specific server | Session persistence |
| **Random** | Random selection | Simple distribution |
| **Least Response Time** | Ke server paling cepat | Latency-sensitive |

### Health Checks

```
Load Balancer ──▶ Backend health check:
  HTTP: GET /health → expect 200 OK
  TCP:  Connect to port → expect connection
  gRPC: Health check protocol

  Interval:  10 seconds
  Timeout:   5 seconds
  Threshold: 3 consecutive failures = unhealthy
```

---

## Firewall & Security

### iptables / nftables

```bash
# Lihat rules
sudo iptables -L -n -v

# Block IP
sudo iptables -A INPUT -s 192.168.1.100 -j DROP

# Allow SSH
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Allow HTTP/HTTPS
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Allow established connections
sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Default: drop all
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP

# Save rules
sudo iptables-save > /etc/iptables/rules.v4
```

### UFW (Uncomplicated Firewall)

```bash
# Enable
sudo ufw enable

# Default
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow
sudo ufw allow ssh
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow from 192.168.1.0/24 to any port 5432

# Deny
sudo ufw deny from 10.0.0.5

# Status
sudo ufw status verbose
sudo ufw status numbered

# Delete
sudo ufw delete allow 80/tcp
sudo ufw delete 3

# Disable
sudo ufw disable
```

### Common Ports

```
20    FTP Data
21    FTP Control
22    SSH/SFTP/SCP
23    Telnet (insecure)
25    SMTP (email)
53    DNS
67    DHCP
68    DHCP
80    HTTP
110   POP3
143   IMAP
443   HTTPS
465   SMTPS
587   SMTP (submission)
993   IMAPS
995   POP3S
3306  MySQL
5432  PostgreSQL
6379  Redis
27017 MongoDB
8443  HTTPS (alt)
```

---

## VPN

### Protokol VPN

| Protokol | Deskripsi | Kelebihan |
|---|---|---|
| **WireGuard** | Modern, fast, sederhana | Best |
| **OpenVPN** | Mature, configurable | Tested, flexible |
| **IPsec/IKEv2** | Built-in di most OS | Mobile-friendly |
| **L2TP/IPsec** | Legacy | Wide support |
| **PPTP** | Old | JANGAN PAKAI (insecure) |

### WireGuard Setup

```bash
# Install
sudo apt install wireguard

# Generate keys
wg genkey | tee privatekey | wg pubkey > publickey

# Server config (/etc/wireguard/wg0.conf)
[Interface]
PrivateKey = <server-private-key>
Address = 10.0.0.1/24
ListenPort = 51820
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

[Peer]
PublicKey = <client-public-key>
AllowedIPs = 10.0.0.2/32

# Client config
[Interface]
PrivateKey = <client-private-key>
Address = 10.0.0.2/24
DNS = 1.1.1.1

[Peer]
PublicKey = <server-public-key>
Endpoint = server_ip:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25

# Start
sudo wg-quick up wg0
sudo wg-quick down wg0
sudo wg show
```

---

## Network Troubleshooting

### Diagnostic Commands

```bash
# ── Connectivity ──
ping google.com               # Test basic connectivity
ping -c 4 8.8.8.8             # 4 pings to DNS

# ── DNS ──
nslookup google.com           # DNS lookup
dig google.com                # DNS detail
dig google.com A              # Specific record
dig +short google.com         # Short output
host google.com               # Simple DNS lookup

# ── Routing ──
traceroute google.com         # Trace packet path
mtr google.com                # Continuous traceroute
ip route show                 # Routing table
ip route get 8.8.8.8          # Route ke specific IP
netstat -rn                   # Routing table (alt)

# ── Ports & Connections ──
netstat -tlnp                 # Listening ports + PID
ss -tlnp                      # Modern replacement of netstat
lsof -i :80                   # Process using port 80
telnet host 22               # Test port connectivity
curl -v https://example.com   # HTTP debug

# ── Packet Capture ──
tcpdump -i eth0               # Capture on interface
tcpdump -i eth0 port 80       # Filter by port
tcpdump -i eth0 host 10.0.0.1 # Filter by host
sudo tcpdump -i eth0 -w capture.pcap  # Save to file

# ── Interfaces ──
ip addr show                  # All interfaces + IP
ip link show                  # Interface status
ifconfig                      # Legacy interface info
ethtool eth0                  # NIC hardware info

# ── Bandwidth ──
iftop -i eth0                # Real-time bandwidth by connection
nethogs eth0                  # Bandwidth by process
iperf3 -c server              # Throughput test
speedtest-cli                 # Internet speed test

# ── ARP ──
arp -a                         # ARP cache
ip neigh show                  # Neighbor table (modern)

# ── SSL/TLS ──
openssl s_client -connect example.com:443  # SSL info
curl -Iv https://example.com   # SSL certificate info
```

### Troubleshooting Flowchart

```
No internet?
  │
  ├─ ping 8.8.8.8 (fails)
  │    └─ ping gateway (fails)
  │         └─ Check physical: cable, WiFi, ip addr
  │
  ├─ ping 8.8.8.8 (works), but DNS fails
  │    └─ Check /etc/resolv.conf, dig @1.1.1.1
  │
  ├─ DNS works, website won't load
  │    └─ curl -v https://... check TCP + TLS
  │         ├─ TCP fails → Firewall / port?
  │         └─ TLS fails → Certificate / HTTPS issue
  │
  ├─ Website loads slow
  │    └─ mtr to see where latency occurs
  │         ├─ Early hops → ISP issue
  │         └─ Later hops → Server/CDN issue
  │
  └─ Service unreachable
       └─ netstat -tlnp | grep :port
            ├─ Port not listening → Service down
            └─ Port listening → Firewall / security group
```

---

## Cloud Networking

### AWS Networking

```
VPC (Virtual Private Cloud)
├── Region (e.g., ap-southeast-1)
│   ├── AZ-a
│   │   ├── Public Subnet (10.0.1.0/24)
│   │   │   ├── Internet Gateway (IGW)
│   │   │   └── NAT Gateway
│   │   └── Private Subnet (10.0.2.0/24)
│   │       └── EC2 instances (no public IP)
│   └── AZ-b
│       ├── Public Subnet (10.0.3.0/24)
│       └── Private Subnet (10.0.4.0/24)
│
├── Security Groups (instance-level firewall)
├── NACL (subnet-level firewall)
├── Route Tables (routing per subnet)
└── VPC Peering / Transit Gateway
```

### Kubernetes Networking

```
┌─────────────────────────────────────────────────────┐
│                KUBERNETES NETWORKING                 │
│                                                      │
│  Pod-to-Pod:    Every pod gets its own IP           │
│                 Pods can communicate directly        │
│                 (flat network, no NAT)               │
│                                                      │
│  Service:       Virtual IP that load balances        │
│                 to backend pods                      │
│                                                      │
│  Ingress:       HTTP/HTTPS routing to services       │
│                 based on host/path                   │
│                                                      │
│  CNI:           Container Network Interface          │
│                 (Calico, Cilium, Flannel, Weave)     │
│                                                      │
│  NetworkPolicy: Firewall rules for pods              │
│                 (allow/deny traffic between pods)    │
└─────────────────────────────────────────────────────┘
```

### Container Networking

```
Bridge (default):
  Container ──▶ docker0 bridge ──▶ Host network

Host:
  Container ──▶ Directly uses host network

Overlay:
  Container ──▶ Overlay network ──▶ Cross-host communication
  (used in Docker Swarm, K8s)

None:
  Container ──▶ No network (isolated)
```

---

## Referensi

- **RFC 791 (IP):** https://tools.ietf.org/html/rfc791
- **RFC 793 (TCP):** https://tools.ietf.org/html/rfc793
- **RFC 768 (UDP):** https://tools.ietf.org/html/rfc768
- **RFC 2616 (HTTP/1.1):** https://tools.ietf.org/html/rfc2616
- **Cloudflare Learning:** https://www.cloudflare.com/learning/
- **AWS Networking:** https://docs.aws.amazon.com/vpc/
- **Wireshark:** https://www.wireshark.org — Packet analyzer
- **Subnet Calculator:** https://www.subnet-calculator.com
- **Practical Networking:** https://www.practicalnetworking.net

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
