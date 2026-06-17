# HAProxy — Load Balancer & Proxy

> Dokumentasi HAProxy lengkap: instalasi, config, load balancing, SSL, health checks, dan best practices.

## Daftar Isi
- [Apa itu HAProxy?](#apa-itu-haproxy)
- [Instalasi](#instalasi)
- [Konfigurasi Dasar](#konfigurasi-dasar)
- [Load Balancing Algorithms](#load-balancing-algorithms)
- [SSL/TLS Termination](#ssltls-termination)
- [Health Checks](#health-checks)
- [Stickiness & Session Persistence](#stickiness--session-persistence)
- [ACL & Routing](#acl--routing)
- [Rate Limiting](#rate-limiting)
- [Logging](#logging)
- [Stats Dashboard](#stats-dashboard)
- [High Availability (Keepalived)](#high-availability-keepalived)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## Apa itu HAProxy?

**HAProxy (High Availability Proxy)** adalah **high-performance TCP/HTTP load balancer** dan proxy. Digunakan oleh GitHub, Stack Overflow, Twitter, dan banyak site besar.

```
┌──────────────────────────────────────────────────────────────┐
│                      HAProxy                                   │
│                                                               │
│  ✅ Layer 4 (TCP) & Layer 7 (HTTP) load balancing           │
│  ✅ SSL/TLS termination                                       │
│  ✅ Health checks (TCP, HTTP, HTTPS, custom)                 │
│  ✅ Session persistence (stickiness)                         │
│  ✅ ACL-based routing                                         │
│  ✅ Rate limiting & connection limiting                      │
│  ✅ Gzip compression                                          │
│  ✅ HTTP/2 support                                            │
│  ✅ gRPC support                                              │
│  ✅ Real-time stats dashboard                                 │
│  ✅ Hitless reload (zero-downtime config change)             │
│                                                               │
│  USE CASES:                                                   │
│  → Load balancer untuk web applications                      │
│  → API gateway (dengan ACL)                                  │
│  → Database load balancer (MySQL, PostgreSQL, Redis)         │
│  → Kubernetes ingress (alternative to Nginx Ingress)         │
│  → Message queue load balancer (Kafka, RabbitMQ)             │
│                                                               │
│  PERFORMANCE:                                                  │
│  → 100K+ concurrent connections                              │
│  → 10Gbps+ throughput                                        │
│  → Sub-millisecond latency                                    │
│  → Event-driven, single-process, non-blocking                │
└──────────────────────────────────────────────────────────────┘
```

### HAProxy vs Nginx vs AWS ALB

| Aspek | HAProxy | Nginx | AWS ALB |
|---|---|---|---|
| **Type** | Dedicated LB | Web server + LB | Managed LB |
| **L4 (TCP)** | ✅ Excellent | ✅ Good | ✅ (NLB) |
| **L7 (HTTP)** | ✅ Excellent | ✅ Excellent | ✅ Good |
| **Performance** | Highest | High | Managed |
| **Config** | Declarative | Declarative | AWS API/Console |
| **SSL** | ✅ | ✅ | ✅ |
| **Health checks** | Most flexible | Good | Basic |
| **ACL** | Most powerful | Good | Limited |
| **Cost** | Free (OSS) | Free | Pay per use |
| **Best for** | High-perf LB, multi-protocol | Web + LB | AWS-native |

---

## Instalasi

```bash
# ── UBUNTU/DEBIAN ──
sudo apt update
sudo apt install haproxy

# Verify
haproxy -v
sudo systemctl enable haproxy
sudo systemctl start haproxy

# ── RHEL/ROCKY/ALMA ──
sudo dnf install haproxy
sudo systemctl enable --now haproxy

# ── DOCKER ──
docker run -d --name haproxy \
    -p 80:80 -p 443:443 -p 8404:8404 \
    -v ./haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro \
    -v ./ssl:/etc/haproxy/ssl:ro \
    --sysctl net.core.somaxconn=65535 \
    haproxy:2.9-alpine

# ── COMPILE FROM SOURCE (latest) ──
wget https://www.haproxy.org/download/2.9/src/haproxy-2.9.0.tar.gz
tar xzf haproxy-2.9.0.tar.gz
cd haproxy-2.9.0
make TARGET=linux-glibc USE_OPENSSL=1 USE_ZLIB=1 USE_PCRE=1
sudo make install
```

---

## Konfigurasi Dasar

```bash
# /etc/haproxy/haproxy.cfg

# ══════════════════════════════════════════════════════════════
# GLOBAL SETTINGS
# ══════════════════════════════════════════════════════════════
global
    # Process management
    maxconn 50000                   # Max concurrent connections
    nbthread 4                      # Number of threads (match CPU cores)

    # Logging
    log /dev/log local0 info
    log /dev/log local1 notice

    # Security
    chroot /var/lib/haproxy
    user haproxy
    group haproxy
    daemon

    # SSL settings
    ssl-default-bind-ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384
    ssl-default-bind-ciphersuites TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256
    ssl-default-bind-options ssl-min-ver TLSv1.2 no-tls-tickets
    tune.ssl.default-dh-param 2048

    # Performance
    tune.bufsize 32768
    tune.maxrewrite 1024
    tune.ssl.cachesize 1000000
    tune.ssl.lifetime 600

    # Stats socket (for runtime API)
    stats socket /var/lib/haproxy/stats level admin expose-fd listeners
    stats timeout 30s

# ══════════════════════════════════════════════════════════════
# DEFAULTS
# ══════════════════════════════════════════════════════════════
defaults
    mode http                       # Default mode: http (or tcp)
    log global
    option httplog
    option dontlognull
    option http-server-close
    option forwardfor except 127.0.0.0/8
    option redispatch

    # Timeouts
    timeout connect 5s
    timeout client 30s
    timeout server 30s
    timeout http-request 10s
    timeout http-keep-alive 10s
    timeout check 5s
    timeout queue 30s
    timeout tunnel 3600s

    # Error files
    errorfile 400 /etc/haproxy/errors/400.http
    errorfile 403 /etc/haproxy/errors/403.http
    errorfile 408 /etc/haproxy/errors/408.http
    errorfile 500 /etc/haproxy/errors/500.http
    errorfile 502 /etc/haproxy/errors/502.http
    errorfile 503 /etc/haproxy/errors/503.http
    errorfile 504 /etc/haproxy/errors/504.http

    # Max connections per backend server
    default-server inter 3s fall 3 rise 2

    # Compression
    compression algo gzip
    compression type text/html text/plain text/css application/json application/javascript

# ══════════════════════════════════════════════════════════════
# STATS DASHBOARD
# ══════════════════════════════════════════════════════════════
frontend stats
    bind *:8404
    mode http
    stats enable
    stats uri /stats
    stats refresh 10s
    stats show-legends
    stats show-node
    stats admin if TRUE
    # Optional: auth
    # stats auth admin:secure_password

# ══════════════════════════════════════════════════════════════
# FRONTEND — HTTP (redirect to HTTPS)
# ══════════════════════════════════════════════════════════════
frontend http_front
    bind *:80

    # ACME challenge (Let's Encrypt)
    acl is_acme path_beg /.well-known/acme-challenge/
    use_backend acme if is_acme

    # Redirect all HTTP to HTTPS
    http-request redirect scheme https unless { ssl_fc }

# ══════════════════════════════════════════════════════════════
# FRONTEND — HTTPS
# ══════════════════════════════════════════════════════════════
frontend https_front
    bind *:443 ssl crt /etc/haproxy/ssl/ alpn h2,http/1.1

    # ── HEADERS ──
    http-request set-header X-Forwarded-Proto https
    http-request set-header X-Real-IP %[src]
    http-request set-header X-Request-ID %[uuid()]
    http-response del-header Server
    http-response del-header X-Powered-By

    # ── SECURITY HEADERS ──
    http-response set-header X-Frame-Options "SAMEORIGIN"
    http-response set-header X-Content-Type-Options "nosniff"
    http-response set-header X-XSS-Protection "1; mode=block"
    http-response set-header Strict-Transport-Security "max-age=31536000; includeSubDomains"
    http-response set-header Referrer-Policy "strict-origin-when-cross-origin"

    # ── ACLs ──
    acl is_api path_beg /api/
    acl is_admin path_beg /admin/
    acl is_websocket hdr(Upgrade) -i WebSocket
    acl is_static path_end .jpg .jpeg .png .gif .css .js .svg .woff .woff2 .ico
    acl is_letsencrypt path_beg /.well-known/acme-challenge/
    acl is_health path /health

    # ── ROUTING ──
    use_backend api_servers if is_api
    use_backend admin_servers if is_admin
    use_backend websocket_servers if is_websocket
    use_backend static_servers if is_static
    use_backend acme if is_letsencrypt
    use_backend web_servers

# ══════════════════════════════════════════════════════════════
# BACKENDS
# ══════════════════════════════════════════════════════════════
backend web_servers
    balance roundrobin
    option httpchk GET /health HTTP/1.1\r\nHost:\ localhost
    http-check expect status 200

    cookie SERVERID insert indirect nocache

    server web1 10.0.0.1:3000 check cookie web1 inter 3s fall 3 rise 2
    server web2 10.0.0.2:3000 check cookie web2 inter 3s fall 3 rise 2
    server web3 10.0.0.3:3000 check cookie web3 inter 3s fall 3 rise 2 backup

backend api_servers
    balance leastconn
    option httpchk GET /api/health
    http-check expect status 200

    # Rate limiting
    stick-table type ip size 100k expire 30s store http_req_rate(10s)
    http-request track-sc0 src
    http-request deny deny_status 429 if { sc_http_req_rate(0) gt 100 }

    server api1 10.0.0.4:8080 check inter 3s fall 3 rise 2
    server api2 10.0.0.5:8080 check inter 3s fall 3 rise 2
    server api3 10.0.0.6:8080 check inter 3s fall 3 rise 2

backend websocket_servers
    balance source
    option httpchk GET /ws/health
    timeout tunnel 3600s

    server ws1 10.0.0.7:3000 check inter 3s fall 3 rise 2
    server ws2 10.0.0.8:3000 check inter 3s fall 3 rise 2

backend static_servers
    balance roundrobin
    compression algo gzip
    compression type text/html text/css application/javascript image/svg+xml

    server static1 10.0.0.9:80 check
    server static2 10.0.0.10:80 check

backend admin_servers
    balance roundrobin
    # IP whitelist
    acl allowed_admin src 10.0.0.0/8 192.168.1.0/24
    http-request deny unless allowed_admin

    server admin1 10.0.0.11:8000 check
    server admin2 10.0.0.12:8000 check

backend acme
    server certbot 127.0.0.1:63400
```

---

## Load Balancing Algorithms

```bash
# ── AVAILABLE ALGORITHMS ──

# 1. roundRobin (default)
# Distribusi bergiliran ke setiap server
balance roundrobin

# 2. leastConn
# Kirim ke server dengan koneksi paling sedikit
balance leastconn

# 3. source
# Hash dari client IP → selalu ke server yang sama (session persistence)
balance source

# 4. uri
# Hash dari URL → cache-friendly (same URL → same server)
balance uri
balance uri depth 2              # Hash first 2 path segments

# 5. hdr
# Hash dari header value
balance hdr(X-Forwarded-For)
balance hdr(Authorization)

# 6. random
# Random distribution
balance random
balance random(16)               # 16 nodes for consistent hashing

# 7. first
# Kirim ke server pertama yang available
balance first

# ── WEIGHTED LOAD BALANCING ──
server web1 10.0.0.1:3000 weight 100 check    # 50% traffic
server web2 10.0.0.2:3000 weight 50 check     # 25% traffic
server web3 10.0.0.3:3000 weight 50 check     # 25% traffic

# ── DYNAMIC WEIGHT (agent check) ──
server web1 10.0.0.1:3000 weight 100 check agent-check agent-port 8080
# Backend bisa report weight via agent check
```

---

## SSL/TLS Termination

```bash
# ── SSL TERMINATION (decrypt at HAProxy, forward as HTTP) ──
frontend https_front
    bind *:443 ssl crt /etc/haproxy/ssl/example.com.pem alpn h2,http/1.1

    # Forward as HTTP to backend
    default_backend web_servers

# ── SSL PASSTHROUGH (forward encrypted traffic) ──
frontend tcp_ssl
    bind *:443
    mode tcp
    tcp-request inspect-delay 5s
    tcp-request content accept if { req_ssl_hello_type 1 }

    use_backend ssl_backend

backend ssl_backend
    mode tcp
    server web1 10.0.0.1:443 check-ssl verify none

# ── SSL BRIDGE (decrypt at HAProxy, re-encrypt to backend) ──
frontend https_in
    bind *:443 ssl crt /etc/haproxy/ssl/example.com.pem

backend https_out
    server web1 10.0.0.1:443 check-ssl verify required ca-file /etc/haproxy/ssl/ca.crt

# ── CERTIFICATE MANAGEMENT ──
# Combine cert + key + chain into single PEM
cat example.com.crt example.com.key ca-chain.crt > /etc/haproxy/ssl/example.com.pem

# Multiple certificates (SNI)
bind *:443 ssl crt /etc/haproxy/ssl/    # Folder with .pem files
# HAProxy auto-selects certificate based on SNI

# OCSP stapling
bind *:443 ssl crt /etc/haproxy/ssl/example.com.pem ocsp-update on

# ── LET'S ENCRYPT INTEGRATION ──
# Using certbot with HAProxy
certbot certonly --standalone --preferred-challenges http -d example.com
cat /etc/letsencrypt/live/example.com/fullchain.pem \
    /etc/letsencrypt/live/example.com/privkey.pem > /etc/haproxy/ssl/example.com.pem
sudo systemctl reload haproxy

# Auto-renewal hook
# /etc/letsencrypt/renewal-hooks/post/haproxy.sh
#!/bin/bash
cat /etc/letsencrypt/live/example.com/fullchain.pem \
    /etc/letsencrypt/live/example.com/privkey.pem > /etc/haproxy/ssl/example.com.pem
systemctl reload haproxy
```

---

## Health Checks

```bash
# ── TCP HEALTH CHECK (default) ──
server web1 10.0.0.1:3000 check

# ── HTTP HEALTH CHECK ──
option httpchk GET /health HTTP/1.1\r\nHost:\ localhost
http-check expect status 200
server web1 10.0.0.1:3000 check

# ── HTTP HEALTH CHECK dengan body match ──
option httpchk GET /health
http-check expect string healthy
server web1 10.0.0.1:3000 check

# ── HTTPS HEALTH CHECK ──
option httpchk GET /health
http-check expect status 200
server web1 10.0.0.1:3000 check check-ssl verify none

# ── CUSTOM HEALTH CHECK PORT ──
server web1 10.0.0.1:3000 check port 8080

# ── HEALTH CHECK INTERVALS ──
# inter = interval antara checks
# fall = consecutive failures before marking down
# rise = consecutive successes before marking up
server web1 10.0.0.1:3000 check inter 3s fall 3 rise 2

# ── AGENT CHECK (dynamic weight) ──
server web1 10.0.0.1:3000 agent-check agent-port 8080 agent-inter 2s
# Backend reports weight via agent (0-255, where 100 = normal)

# ── EXTERNAL CHECK ──
option external-check
external-check command /opt/scripts/health_check.sh
server web1 10.0.0.1:3000 check inter 5s
```

---

## Stickiness & Session Persistence

```bash
# ── COOKIE-BASED STICKINESS ──
backend web_servers
    balance roundrobin
    cookie SERVERID insert indirect nocache httponly secure

    server web1 10.0.0.1:3000 check cookie web1
    server web2 10.0.0.2:3000 check cookie web2

# ── SOURCE IP STICKINESS ──
backend api_servers
    balance source
    hash-type consistent

# ── STICK TABLE (advanced) ──
backend api_servers
    # Track clients, enforce limits
    stick-table type ip size 100k expire 30m store http_req_rate(10s),conn_cur,conn_rate(10s)

    http-request track-sc0 src

    # Limit connections per IP
    http-request deny deny_status 429 if { sc_conn_cur(0) gt 50 }

    # Limit connection rate
    http-request deny deny_status 429 if { sc_conn_rate(0) gt 20 }

    # Limit request rate
    http-request deny deny_status 429 if { sc_http_req_rate(0) gt 100 }

    server api1 10.0.0.4:8080 check
    server api2 10.0.0.5:8080 check
```

---

## ACL & Routing

```bash
# ── ACL EXAMPLES ──
frontend https_front
    bind *:443 ssl crt /etc/haproxy/ssl/

    # Path-based ACLs
    acl is_api path_beg /api/
    acl is_admin path_beg /admin/
    acl is_static path_end .jpg .png .css .js .svg .woff2

    # Header-based ACLs
    acl is_websocket hdr(Upgrade) -i WebSocket
    acl is_mobile hdr_sub(User-Agent) -i mobile|android|iphone
    acl is_json req.hdr(Accept) -i application/json

    # Source IP ACLs
    acl is_internal src 10.0.0.0/8 192.168.0.0/16
    acl is_blocked src 203.0.113.0/24

    # Method ACLs
    acl is_post method POST
    acl is_delete method DELETE

    # Query string ACLs
    acl has_debug url_param(debug) -i true

    # Cookie ACLs
    acl has_session_cookie cook(JSESSIONID) -m found

    # Combined ACLs
    acl is_api_write is_api is_post OR is_api is_delete

    # ── ROUTING ──
    use_backend api_servers if is_api
    use_backend admin_servers if is_admin is_internal
    use_backend static_servers if is_static
    use_backend websocket_servers if is_websocket
    use_backend mobile_servers if is_mobile
    use_backend blocked if is_blocked
    default_backend web_servers

    # ── DENY / ERROR ──
    http-request deny if is_blocked
    http-request deny if is_admin !is_internal

    # ── REQUEST MODIFICATION ──
    http-request set-header X-API-Version v2 if is_api
    http-request set-path %[path,regsub(^/v1/,/v2/)] if is_api
    http-request deny if is_api !is_internal is_api_write
```

---

## Rate Limiting

```bash
# ── RATE LIMITING WITH STICK TABLES ──
frontend https_front
    bind *:443 ssl crt /etc/haproxy/ssl/

    # Define stick tables
    stick-table type ip size 200k expire 30s store http_req_rate(10s),conn_cur

    # Track all requests
    http-request track-sc0 src

    # Global rate limit: 100 req/10s per IP
    http-request deny deny_status 429 if { sc_http_req_rate(0) gt 100 }

    # Connection limit: 50 concurrent per IP
    http-request deny deny_status 429 if { sc_conn_cur(0) gt 50 }

    # Different limits for API
    acl is_api path_beg /api/
    http-request deny deny_status 429 if is_api { sc_http_req_rate(0) gt 200 }

    # Whitelist internal IPs
    acl is_internal src 10.0.0.0/8
    http-request allow if is_internal

    default_backend web_servers

# ── RATE LIMITING PER BACKEND ──
backend api_servers
    stick-table type ip size 100k expire 1m store http_req_rate(1m)
    http-request track-sc1 src
    http-request deny deny_status 429 if { sc_http_req_rate(1) gt 60 }
    server api1 10.0.0.4:8080 check
    server api2 10.0.0.5:8080 check
```

---

## Logging

```bash
# ── RSYSLOG CONFIGURATION ──
# /etc/rsyslog.d/49-haproxy.conf
$AddUnixListenSocket /var/lib/haproxy/dev/log

local0.* /var/log/haproxy/haproxy.log
local1.* /var/log/haproxy/haproxy-admin.log
& stop

# ── HAProxy GLOBAL LOGGING ──
global
    log /dev/log local0 info
    log /dev/log local1 notice

# ── CUSTOM LOG FORMAT ──
defaults
    log-format "%ci:%cp [%tr] %ft %b/%s %TR/%Tw/%Tc/%Tr/%Ta %ST %B %CC %CS %tsc %ac/%fc/%bc/%sc/%rc %sq/%bq %hr %hs %{+Q}r"

# ── LOG LEVELS ──
# option httplog    → HTTP-style logs (recommended)
# option tcplog     → TCP-style logs (for TCP mode)
# option dontlognull → Don't log keep-alive connections

# ── CONDITIONAL LOGGING ──
frontend https_front
    # Don't log health checks
    acl is_health path /health
    http-request set-log-level silent if is_health

    # Log only errors
    http-request set-log-level silent unless { status gt 400 }
```

---

## Stats Dashboard

```bash
# ── STATS CONFIGURATION ──
listen stats
    bind *:8404
    mode http
    stats enable
    stats uri /stats
    stats refresh 5s
    stats show-legends
    stats show-node
    stats admin if TRUE
    stats auth admin:secure_password
    stats hide-version

# ── ADVANCED STATS ──
frontend stats
    bind *:8404
    mode http
    stats enable
    stats uri /stats
    stats refresh 10s
    stats show-legends
    stats show-node
    stats admin if LOCALHOST          # Only from localhost

    # Custom page
    stats realm HAProxy\ Statistics
    stats uri /haproxy?stats
    stats auth admin:secret
    stats auth operator:readonly

    # Hide specific backends
    stats hide-version
    stats show-desc "Production Load Balancer"
```

---

## High Availability (Keepalived)

```bash
# ── KEEPALIVED CONFIG ──
# /etc/keepalived/keepalived.conf (MASTER)

vrrp_script chk_haproxy {
    script "/usr/bin/killall -0 haproxy"    # Check if HAProxy is running
    interval 2                              # Check every 2 seconds
    weight 2                                # Add 2 points if OK
    fall 3                                  # Require 3 failures for KO
    rise 2                                  # Require 2 successes for OK
}

vrrp_instance VI_1 {
    state MASTER
    interface eth0
    virtual_router_id 51
    priority 100                            # Higher = master
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass secret_password
    }
    virtual_ipaddress {
        10.0.0.100/24                       # VIP (Virtual IP)
    }
    track_script {
        chk_haproxy
    }
    notify_master "/opt/scripts/notify.sh master"
    notify_backup "/opt/scripts/notify.sh backup"
    notify_fault  "/opt/scripts/notify.sh fault"
}

# BACKUP server: state BACKUP, priority 90
```

---

## Troubleshooting

```bash
# ── CHECK CONFIG ──
haproxy -c -f /etc/haproxy/haproxy.cfg

# ── RELOAD (zero downtime) ──
sudo systemctl reload haproxy
# Atau via socket
echo "reload" | socat stdio /var/lib/haproxy/stats

# ── RUNTIME COMMANDS (via stats socket) ──
# Show server status
echo "show servers state" | socat stdio /var/lib/haproxy/stats

# Show stats
echo "show stat" | socat stdio /var/lib/haproxy/stats

# Show info
echo "show info" | socat stdio /var/lib/haproxy/stats

# Disable server (graceful)
echo "disable server web_servers/web1" | socat stdio /var/lib/haproxy/stats

# Enable server
echo "enable server web_servers/web1" | socat stdio /var/lib/haproxy/stats

# Set server weight
echo "set server web_servers/web1 weight 50" | socac stdio /var/lib/haproxy/stats

# Set server state to DRAIN (stop new connections, keep existing)
echo "set server web_servers/web1 state drain" | socat stdio /var/lib/haproxy/stats

# Show sessions
echo "show sess" | socat stdio /var/lib/haproxy/stats

# Show errors
echo "show errors" | socat stdio /var/lib/haproxy/stats

# Show table contents
echo "show table web_servers" | socat stdio /var/lib/haproxy/stats

# ── LOG ANALYSIS ──
# View recent errors
tail -f /var/log/haproxy/haproxy.log | grep -E "502|503|504"

# Count HTTP status codes
awk '{print $10}' /var/log/haproxy/access.log | sort | uniq -c | sort -rn

# Find slow requests
awk -F'"' '{print $2, $NF}' /var/log/haproxy/access.log | sort -t' ' -k2 -rn | head -20

# ── DEBUG MODE ──
# Run HAProxy in debug mode (foreground, verbose)
haproxy -d -f /etc/haproxy/haproxy.cfg

# ── TCPDUMP ──
tcpdump -i eth0 port 80 or port 443 -nn
tcpdump -i eth0 dst host 10.0.0.1 and port 3000 -nn
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────────┐
│                    HAProxy BEST PRACTICES                         │
│                                                                   │
│  PERFORMANCE                                                      │
│  ✅ nbthread = number of CPU cores                               │
│  ✅ maxconn sesuai kebutuhan (test dengan load test)             │
│  ✅ tune.ssl.cachesize untuk SSL performance                     │
│  ✅ compression untuk text content                               │
│  ✅ option http-server-close untuk connection reuse              │
│                                                                   │
│  HEALTH CHECKS                                                    │
│  ✅ Always enable health checks (check option)                   │
│  ✅ Use HTTP health checks (bukan hanya TCP)                     │
│  ✅ Set appropriate inter/fall/rise values                       │
│  ✅ Use agent-check untuk dynamic weight                         │
│                                                                   │
│  SSL                                                               │
│  ✅ TLS 1.2+ only                                                │
│  ✅ OCSP stapling                                                │
│  ✅ Combine cert+key into single PEM file                        │
│  ✅ Use ssl-min-ver TLSv1.2                                      │
│  ✅ Auto-renewal dengan certbot hook                             │
│                                                                   │
│  SECURITY                                                         │
│  ✅ chroot + drop privileges                                     │
│  ✅ Rate limiting dengan stick tables                            │
│  ✅ IP whitelist untuk admin areas                               │
│  ✅ Security headers                                             │
│  ✅ Hide version (stats hide-version)                            │
│                                                                   │
│  HIGH AVAILABILITY                                                │
│  ✅ Keepalived untuk VIP failover                                │
│  ✅ Backup servers di setiap backend                             │
│  ✅ Monitoring HAProxy sendiri                                   │
│                                                                   │
│  CONFIG MANAGEMENT                                                │
│  ✅ Always test config: haproxy -c -f                            │
│  ✅ Use reload (bukan restart) untuk zero downtime               │
│  ✅ Version control haproxy.cfg                                  │
│  ✅ Use stats socket untuk runtime management                    │
│                                                                   │
│  MONITORING                                                       │
│  ✅ Enable stats dashboard                                       │
│  ✅ Log ke remote syslog                                         │
│  ✅ Alert on: backend down, high error rate, high latency        │
│  ✅ Track: connections, sessions, bytes, errors                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **HAProxy Docs:** https://www.haproxy.com/documentation
- **HAProxy Configuration Manual:** https://cbonte.github.io/haproxy-dconv/2.9/configuration.html
- **HAProxy Blog:** https://www.haproxy.com/blog
- **HAProxy GitHub:** https://github.com/haproxy/haproxy

---

*Dibuat: 2026-06-16*
