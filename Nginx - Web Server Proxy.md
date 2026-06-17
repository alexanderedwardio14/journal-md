# Nginx — Web Server & Reverse Proxy

> Dokumentasi Nginx lengkap: instalasi, config, reverse proxy, load balancer, SSL, dan best practices.

## Daftar Isi
- [Apa itu Nginx?](#apa-itu-nginx)
- [Instalasi](#instalasi)
- [Konfigurasi Dasar](#konfigurasi-dasar)
- [Virtual Host (Server Block)](#virtual-host-server-block)
- [Reverse Proxy](#reverse-proxy)
- [Load Balancer](#load-balancer)
- [SSL/TLS](#ssltls)
- [Caching](#caching)
- [Security](#security)
- [Rate Limiting](#rate-limiting)
- [WebSocket Proxy](#websocket-proxy)
- [Microcaching](#microcaching)
- [Monitoring](#monitoring)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## Apa itu Nginx?

**Nginx** adalah **high-performance web server, reverse proxy, dan load balancer**. Dipakai oleh 30%+ website di dunia.

```
┌──────────────────────────────────────────────────────────────┐
│                      NGINX                                    │
│                                                               │
│  ✅ Web server (serve static files)                          │
│  ✅ Reverse proxy (forward ke backend)                       │
│  ✅ Load balancer (distribusi traffic)                       │
│  ✅ SSL/TLS termination                                      │
│  ✅ HTTP/2 & HTTP/3 support                                  │
│  ✅ Caching (proxy cache, fastcgi cache)                     │
│  ✅ Rate limiting                                            │
│  ✅ WebSocket proxy                                          │
│  ✅ Gzip/Brotli compression                                  │
│  ✅ URL rewrite & redirect                                   │
│                                                               │
│  ARCHITECTURE:                                                │
│  ┌──────────┐     ┌──────────┐     ┌──────────┐              │
│  │  Client   │────▶│  NGINX   │────▶│ Backend  │              │
│  │ (browser) │     │ (proxy)  │     │ (app)    │              │
│  └──────────┘     └──────────┘     └──────────┘              │
│                        │                                      │
│                   ┌────▼────┐                                 │
│                   │  Cache   │                                 │
│                   └─────────┘                                 │
│                                                               │
│  Event-driven, asynchronous, non-blocking                    │
│  Handle 10K+ concurrent connections dengan low memory       │
└──────────────────────────────────────────────────────────────┘
```

### Nginx vs Apache vs Traefik vs HAProxy

| Aspek | Nginx | Apache | Traefik | HAProxy |
|---|---|---|---|---|
| **Architecture** | Event-driven | Process/thread | Event-driven | Event-driven |
| **Static files** | Excellent | Good | N/A | N/A |
| **Reverse proxy** | Excellent | Good | Excellent | Excellent |
| **Load balancing** | Good | Basic | Good | Best |
| **Auto SSL** | Manual | Manual | Built-in | Manual |
| **K8s Ingress** | Nginx Ingress | — | Traefik Ingress | — |
| **Config** | Declarative | Declarative | Annotations | Declarative |
| **Best for** | General purpose | .htaccess | Cloud-native | Pure LB |

---

## Instalasi

```bash
# ── UBUNTU/DEBIAN ──
sudo apt update
sudo apt install nginx
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx

# Verify
curl -I http://localhost
# HTTP/1.1 200 OK
# Server: nginx/1.x.x

# ── DOCKER ──
docker run -d --name nginx \
    -p 80:80 -p 443:443 \
    -v ./nginx.conf:/etc/nginx/nginx.conf:ro \
    -v ./html:/usr/share/nginx/html:ro \
    nginx:alpine

# ── DOCKER COMPOSE ──
```

```yaml
# docker-compose.yml
version: '3.8'
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./conf.d:/etc/nginx/conf.d:ro
      - ./html:/usr/share/nginx/html:ro
      - ./ssl:/etc/nginx/ssl:ro
      - ./logs:/var/log/nginx
    restart: unless-stopped
    networks:
      - web

  app:
    image: myapp:latest
    networks:
      - web

networks:
  web:
    driver: bridge
```

```bash
# ── KUBERNETES (Nginx Ingress Controller) ──
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

helm install ingress-nginx ingress-nginx/ingress-nginx \
    --namespace ingress-nginx \
    --create-namespace \
    --set controller.replicaCount=2 \
    --set controller.nodeSelector."kubernetes\.io/os"=linux \
    --set defaultBackend.nodeSelector."kubernetes\.io/os"=linux
```

---

## Konfigurasi Dasar

```nginx
# /etc/nginx/nginx.conf

# ── MAIN CONTEXT ──
user nginx;
worker_processes auto;              # Auto = jumlah CPU cores
worker_rlimit_nofile 65535;         # Max open files per worker
error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
    worker_connections 4096;        # Max connections per worker
    multi_accept on;                # Accept multiple connections
    use epoll;                      # Linux optimal event method
}

http {
    # ── BASIC SETTINGS ──
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # ── LOG FORMAT ──
    log_format main '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent" '
                    '$request_time $upstream_response_time';

    log_format json_combined escape=json
        '{'
            '"time":"$time_iso8601",'
            '"remote_addr":"$remote_addr",'
            '"request":"$request",'
            '"status":$status,'
            '"body_bytes_sent":$body_bytes_sent,'
            '"request_time":$request_time,'
            '"upstream_response_time":"$upstream_response_time",'
            '"http_user_agent":"$http_user_agent"'
        '}';

    access_log /var/log/nginx/access.log main;

    # ── PERFORMANCE ──
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    keepalive_requests 100;
    types_hash_max_size 2048;
    client_max_body_size 50m;       # Max upload size

    # ── GZIP COMPRESSION ──
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_min_length 256;
    gzip_types
        text/plain
        text/css
        text/javascript
        application/json
        application/javascript
        application/xml
        application/rss+xml
        image/svg+xml;

    # ── BROTLI COMPRESSION (kalau module tersedia) ──
    # brotli on;
    # brotli_comp_level 6;
    # brotli_types text/plain text/css text/javascript application/json application/javascript;

    # ── UPSTREAM DEFINITIONS ──
    upstream backend_app {
        least_conn;                 # Load balancing method
        server 10.0.0.1:3000 weight=3;
        server 10.0.0.2:3000 weight=2;
        server 10.0.0.3:3000 backup; # Backup server
        keepalive 32;               # Keepalive connections
    }

    upstream api_backend {
        ip_hash;                    # Session persistence
        server 10.0.0.4:8080;
        server 10.0.0.5:8080;
    }

    # ── RATE LIMITING ZONES ──
    limit_req_zone $binary_remote_addr zone=general:10m rate=10r/s;
    limit_req_zone $binary_remote_addr zone=api:10m rate=100r/s;
    limit_req_zone $binary_remote_addr zone=login:10m rate=1r/s;
    limit_conn_zone $binary_remote_addr zone=addr:10m;

    # ── PROXY CACHE PATH ──
    proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=STATIC:10m
                     inactive=7d max_size=1g use_temp_path=off;

    # ── INCLUDE SERVER BLOCKS ──
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```

---

## Virtual Host (Server Block)

```nginx
# /etc/nginx/sites-available/example.com

# ── HTTP → HTTPS REDIRECT ──
server {
    listen 80;
    listen [::]:80;
    server_name example.com www.example.com;

    # Allow ACME challenge (Let's Encrypt)
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    # Redirect all HTTP to HTTPS
    location / {
        return 301 https://$server_name$request_uri;
    }
}

# ── HTTPS SERVER ──
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name example.com www.example.com;

    # ── SSL CONFIG ──
    ssl_certificate /etc/nginx/ssl/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;
    ssl_stapling on;
    ssl_stapling_verify on;
    resolver 8.8.8.8 8.8.4.4 valid=300s;

    # ── SECURITY HEADERS ──
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self' data:;" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # ── STATIC FILES ──
    root /var/www/example.com/html;
    index index.html index.htm;

    location / {
        try_files $uri $uri/ =404;

        # Cache static assets
        location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2|ttf|eot)$ {
            expires 30d;
            add_header Cache-Control "public, immutable";
            access_log off;
        }
    }

    # ── DENY ACCESS TO HIDDEN FILES ──
    location ~ /\. {
        deny all;
        access_log off;
        log_not_found off;
    }

    # ── CUSTOM ERROR PAGES ──
    error_page 404 /404.html;
    error_page 500 502 503 504 /50x.html;
    location = /50x.html {
        root /usr/share/nginx/html;
    }

    # ── LOGGING ──
    access_log /var/log/nginx/example.com.access.log main;
    error_log /var/log/nginx/example.com.error.log warn;
}

# ── WWW REDIRECT ──
server {
    listen 443 ssl http2;
    server_name www.example.com;
    ssl_certificate /etc/nginx/ssl/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/privkey.pem;
    return 301 https://example.com$request_uri;
}
```

---

## Reverse Proxy

```nginx
# ── BASIC REVERSE PROXY ──
server {
    listen 443 ssl http2;
    server_name api.example.com;

    ssl_certificate /etc/nginx/ssl/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/privkey.pem;

    location / {
        proxy_pass http://backend_app;

        # ── PROXY HEADERS ──
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;

        # ── PROXY SETTINGS ──
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
        proxy_buffering on;
        proxy_buffer_size 4k;
        proxy_buffers 8 4k;
        proxy_busy_buffers_size 8k;

        # ── HANDLE ERRORS ──
        proxy_intercept_errors on;
        error_page 502 503 504 /custom_50x.html;
    }
}

# ── REVERSE PROXY UNTUK NEXT.JS ──
server {
    listen 443 ssl http2;
    server_name app.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }

    # Static files langsung dari Nginx
    location /_next/static/ {
        proxy_pass http://127.0.0.1:3000;
        proxy_cache STATIC;
        proxy_cache_valid 200 365d;
        add_header Cache-Control "public, immutable";
    }
}

# ── REVERSE PROXY UNTUK SUPABASE ──
server {
    listen 443 ssl http2;
    server_name db.example.com;

    location / {
        proxy_pass http://127.0.0.1:5432;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}

# ── MULTI-BACKEND ROUTING ──
server {
    listen 443 ssl http2;
    server_name example.com;

    # Frontend → Next.js
    location / {
        proxy_pass http://frontend:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # API → Backend
    location /api/ {
        proxy_pass http://backend:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # Admin → Admin panel
    location /admin/ {
        proxy_pass http://admin:8000;
        # IP whitelist
        allow 10.0.0.0/8;
        allow 192.168.1.0/24;
        deny all;
    }

    # Grafana
    location /grafana/ {
        proxy_pass http://grafana:3000;
        proxy_set_header Host $host;
    }

    # Static files
    location /static/ {
        alias /var/www/static/;
        expires 30d;
        add_header Cache-Control "public";
    }

    # Media uploads
    location /uploads/ {
        alias /var/www/uploads/;
        client_max_body_size 100m;
        expires 7d;
    }
}
```

---

## Load Balancer

```nginx
# ── LOAD BALANCING METHODS ──

# 1. Round Robin (default)
upstream backend_rr {
    server 10.0.0.1:3000;
    server 10.0.0.2:3000;
    server 10.0.0.3:3000;
}

# 2. Weighted Round Robin
upstream backend_weighted {
    server 10.0.0.1:3000 weight=5;
    server 10.0.0.2:3000 weight=3;
    server 10.0.0.3:3000 weight=2;
}

# 3. Least Connections
upstream backend_least {
    least_conn;
    server 10.0.0.1:3000;
    server 10.0.0.2:3000;
    server 10.0.0.3:3000;
}

# 4. IP Hash (session persistence)
upstream backend_iphash {
    ip_hash;
    server 10.0.0.1:3000;
    server 10.0.0.2:3000;
}

# 5. Generic Hash
upstream backend_hash {
    hash $request_uri consistent;
    server 10.0.0.1:3000;
    server 10.0.0.2:3000;
}

# ── HEALTH CHECKS (Nginx Plus / Open Source dengan third-party) ──
upstream backend_health {
    zone backend 64k;
    server 10.0.0.1:3000 max_fails=3 fail_timeout=30s;
    server 10.0.0.2:3000 max_fails=3 fail_timeout=30s;
    server 10.0.0.3:3000 max_fails=3 fail_timeout=30s;
    server 10.0.0.4:3000 backup;        # Backup, hanya dipakai kalau semua down
}

# ── COMPLETE LOAD BALANCER CONFIG ──
upstream backend {
    least_conn;
    keepalive 32;

    server 10.0.0.1:3000 max_fails=3 fail_timeout=30s weight=5;
    server 10.0.0.2:3000 max_fails=3 fail_timeout=30s weight=3;
    server 10.0.0.3:3000 max_fails=3 fail_timeout=30s weight=2;
    server 10.0.0.4:3000 backup;
}

server {
    listen 443 ssl http2;
    server_name app.example.com;

    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Timeouts
        proxy_connect_timeout 5s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;

        # Error handling
        proxy_next_upstream error timeout http_502 http_503 http_504;
        proxy_next_upstream_tries 3;
        proxy_next_upstream_timeout 10s;
    }
}
```

---

## SSL/TLS

```nginx
# ── LET'S ENCRYPT (Certbot) ──
# Install certbot
sudo apt install certbot python3-certbot-nginx

# Get certificate
sudo certbot --nginx -d example.com -d www.example.com

# Auto-renewal (certbot auto-setup cron)
sudo certbot renew --dry-run

# ── MANUAL SSL CONFIG ──
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name example.com;

    # Certificates
    ssl_certificate /etc/nginx/ssl/fullchain.pem;      # Domain cert + intermediate
    ssl_certificate_key /etc/nginx/ssl/privkey.pem;     # Private key

    # SSL Protocol & Ciphers
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;

    # Session
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;

    # OCSP Stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    ssl_trusted_certificate /etc/nginx/ssl/chain.pem;
    resolver 8.8.8.8 8.8.4.4 valid=300s;
    resolver_timeout 5s;

    # HSTS
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;

    # DH Parameters (generate: openssl dhparam -out /etc/nginx/ssl/dhparam.pem 2048)
    ssl_dhparam /etc/nginx/ssl/dhparam.pem;

    # ECDH Curve
    ssl_ecdh_curve secp384r1;
}

# ── SSL REDIRECT ──
server {
    listen 80;
    server_name example.com www.example.com;
    return 301 https://$server_name$request_uri;
}
```

---

## Caching

```nginx
# ── PROXY CACHE ──
proxy_cache_path /var/cache/nginx
    levels=1:2
    keys_zone=STATIC:10m
    inactive=7d
    max_size=1g
    use_temp_path=off;

proxy_cache_path /var/cache/nginx/api
    levels=1:2
    keys_zone=API:50m
    inactive=1h
    max_size=500m;

server {
    location / {
        proxy_pass http://backend;

        # Enable cache
        proxy_cache STATIC;
        proxy_cache_valid 200 301 302 10m;
        proxy_cache_valid 404 1m;
        proxy_cache_valid any 1m;

        # Cache key
        proxy_cache_key "$scheme$request_method$host$request_uri";

        # Bypass cache
        proxy_cache_bypass $http_cache_control $cookie_nocache;
    }

    # API caching
    location /api/ {
        proxy_pass http://api_backend;
        proxy_cache API;
        proxy_cache_valid 200 5m;
        proxy_cache_valid 404 1m;
        proxy_cache_methods GET HEAD;
        proxy_cache_bypass $http_authorization $cookie_session;
        add_header X-Cache-Status $upstream_cache_status;
    }
}

# ── FASTCGI CACHE (untuk PHP) ──
fastcgi_cache_path /var/cache/nginx/fastcgi
    levels=1:2
    keys_zone=FASTCGI:10m
    inactive=60m;

server {
    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
        fastcgi_cache FASTCGI;
        fastcgi_cache_valid 200 60m;
        fastcgi_cache_bypass $http_authorization;
    }
}

# ── STATIC FILE CACHING ──
location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2|ttf|eot|mp4|webp)$ {
    expires 30d;
    add_header Cache-Control "public, immutable";
    add_header Vary "Accept-Encoding";
    access_log off;
}
```

---

## Security

```nginx
# ── IP WHITELIST / BLACKLIST ──
geo $blocked_ip {
    default 0;
    192.168.1.100 1;     # Block specific IP
    10.0.0.0/8 0;        # Allow internal
}

server {
    if ($blocked_ip) {
        return 403;
    }
}

# ── BASIC AUTH ──
location /admin/ {
    auth_basic "Admin Area";
    auth_basic_user_file /etc/nginx/.htpasswd;
    # Generate htpasswd: htpasswd -c /etc/nginx/.htpasswd admin
}

# ── LIMIT REQUEST METHODS ──
location /api/ {
    limit_except GET POST PUT DELETE {
        deny all;
    }
}

# ── BLOCK BAD BOTS ──
map $http_user_agent $bad_bot {
    default 0;
    ~*(bot|crawl|spider|scan|sqlmap|nikto|nmap) 1;
}

server {
    if ($bad_bot) {
        return 444;    # Close connection without response
    }
}

# ── PREVENT HOTLINKING ──
location ~* \.(jpg|jpeg|png|gif|webp)$ {
    valid_referers none blocked example.com *.example.com;
    if ($invalid_referer) {
        return 403;
    }
}

# ── PREVENT DIRECTORY TRAVERSAL ──
location ~ /\. {
    deny all;
}

# ── BLOCK COMMON EXPLOITS ──
location ~* \.(git|env|sql|bak|old|log|conf|ini|sh|asp|aspx)$ {
    deny all;
}

# ── SIZE LIMITS ──
client_max_body_size 50m;
client_body_buffer_size 128k;
client_header_buffer_size 1k;
large_client_header_buffers 4 8k;

# ── TIMEOUTS (prevent slowloris) ──
client_body_timeout 12s;
client_header_timeout 12s;
send_timeout 10s;

# ── HIDE NGINX VERSION ──
server_tokens off;

# ── PREVENT IFRAME EMBEDDING ──
add_header X-Frame-Options "SAMEORIGIN" always;

# ── CORS ──
location /api/ {
    if ($request_method = 'OPTIONS') {
        add_header 'Access-Control-Allow-Origin' 'https://example.com' always;
        add_header 'Access-Control-Allow-Methods' 'GET, POST, PUT, DELETE, OPTIONS' always;
        add_header 'Access-Control-Allow-Headers' 'Authorization, Content-Type' always;
        add_header 'Access-Control-Max-Age' 86400;
        return 204;
    }
    add_header 'Access-Control-Allow-Origin' 'https://example.com' always;
    add_header 'Access-Control-Allow-Credentials' 'true' always;
}
```

---

## Rate Limiting

```nginx
# ── DEFINE ZONES ──
http {
    limit_req_zone $binary_remote_addr zone=general:10m rate=10r/s;
    limit_req_zone $binary_remote_addr zone=api:10m rate=100r/s;
    limit_req_zone $binary_remote_addr zone=login:10m rate=1r/s;
    limit_req_zone $binary_remote_addr zone=upload:10m rate=5r/m;
    limit_conn_zone $binary_remote_addr zone=addr:10m;
}

server {
    # General rate limit
    location / {
        limit_req zone=general burst=20 nodelay;
        limit_conn addr 10;
        proxy_pass http://backend;
    }

    # API rate limit
    location /api/ {
        limit_req zone=api burst=50 nodelay;
        proxy_pass http://api_backend;
    }

    # Login rate limit (strict)
    location /api/auth/login {
        limit_req zone=login burst=5 nodelay;
        proxy_pass http://api_backend;
    }

    # Upload rate limit
    location /api/upload {
        limit_req zone=upload burst=3 nodelay;
        client_max_body_size 100m;
        proxy_pass http://api_backend;
    }

    # Custom error page for rate limit
    error_page 429 /429.html;
    location = /429.html {
        internal;
        return 429 '{"error": "Too many requests. Please try again later."}';
        add_header Content-Type application/json;
        add_header Retry-After 60;
    }
}
```

---

## WebSocket Proxy

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

upstream websocket_backend {
    server 10.0.0.1:3000;
    server 10.0.0.2:3000;
}

server {
    location /ws/ {
        proxy_pass http://websocket_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # WebSocket timeouts
        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;
    }

    # Socket.IO specific
    location /socket.io/ {
        proxy_pass http://websocket_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_read_timeout 86400s;
    }
}
```

---

## Monitoring

```nginx
# ── STATUS PAGE (stub_status) ──
server {
    listen 8080;
    server_name localhost;

    location /nginx_status {
        stub_status;
        allow 127.0.0.1;
        allow 10.0.0.0/8;
        deny all;
    }
}
```

```bash
# Output stub_status:
# Active connections: 291
# server accepts handled requests
#  16630948 16630948 31070465
# Reading: 6 Writing: 179 Waiting: 106

# ── PROMETHEUS METRICS (nginx-prometheus-exporter) ──
# docker run -d -p 9113:9113 nginx/nginx-prometheus-exporter:latest \
#   -nginx.scrape-uri=http://nginx:8080/nginx_status

# ── LOG ANALYSIS ──
# Top IPs
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -20

# Top URLs
awk '{print $7}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -20

# Error rate
grep '" 50' /var/log/nginx/access.log | wc -l

# Response time analysis
awk '{print $NF}' /var/log/nginx/access.log | sort -n | tail -20

# ── GRAFANA DASHBOARD ──
# Import dashboard ID: 12708 (Nginx Overview)
# Import dashboard ID: 14432 (Nginx Ingress Controller)
```

---

## Troubleshooting

```bash
# ── TEST CONFIG ──
sudo nginx -t
sudo nginx -T                    # Print full config

# ── RELOAD (no downtime) ──
sudo nginx -s reload
sudo systemctl reload nginx

# ── LOGS ──
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log

# Filter errors
sudo grep "502" /var/log/nginx/error.log | tail -20
sudo grep "upstream" /var/log/nginx/error.log | tail -20

# ── COMMON ISSUES ──

# 502 Bad Gateway
# → Backend tidak running / tidak bisa di-reach
# → Cek: curl http://backend:3000 dari Nginx host
# → Cek: firewall, SELinux, backend port

# 504 Gateway Timeout
# → Backend terlalu lambat
# → Naikkan: proxy_read_timeout, proxy_connect_timeout

# 413 Request Entity Too Large
# → Naikkan: client_max_body_size

# 403 Forbidden
# → Permission issue di file/folder
# → Cek: chown -R nginx:nginx /var/www/
# → Cek: chmod -R 755 /var/www/

# 500 Internal Server Error
# → Cek error log
# → Cek backend application log

# ── DEBUG MODE ──
# Tambahkan di server block:
error_log /var/log/nginx/debug.log debug;

# ── CHECK OPEN CONNECTIONS ──
ss -tuln | grep :80
ss -tuln | grep :443
netstat -an | grep :80 | wc -l

# ── BENCHMARK ──
# Install ab (Apache Bench)
sudo apt install apache2-utils
ab -n 10000 -c 100 https://example.com/

# Atau wrk
wrk -t12 -c400 -d30s https://example.com/
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────────┐
│                    NGINX BEST PRACTICES                           │
│                                                                   │
│  PERFORMANCE                                                      │
│  ✅ worker_processes auto (sesuai CPU cores)                     │
│  ✅ worker_connections 4096+                                     │
│  ✅ sendfile on, tcp_nopush on, tcp_nodelay on                  │
│  ✅ Gzip/Brotli compression                                      │
│  ✅ Keepalive connections                                        │
│  ✅ Static file caching dengan expires header                    │
│  ✅ Proxy cache untuk dynamic content                            │
│                                                                   │
│  SECURITY                                                         │
│  ✅ server_tokens off                                            │
│  ✅ SSL: TLS 1.2+ only, strong ciphers                          │
│  ✅ HSTS header                                                  │
│  ✅ Security headers (X-Frame, X-Content-Type, CSP)             │
│  ✅ Rate limiting                                                │
│  ✅ IP whitelist untuk admin areas                               │
│  ✅ Block bad bots                                               │
│  ✅ Hide backend server headers                                  │
│                                                                   │
│  CONFIG ORGANIZATION                                              │
│  ✅ /etc/nginx/nginx.conf → global config                       │
│  ✅ /etc/nginx/conf.d/ → shared configs                         │
│  ✅ /etc/nginx/sites-available/ → vhost configs                 │
│  ✅ /etc/nginx/sites-enabled/ → symlink ke sites-available      │
│  ✅ Include files untuk reusable snippets                        │
│  ✅ nginx -t sebelum reload                                      │
│                                                                   │
│  LOGGING                                                          │
│  ✅ Structured JSON logging untuk production                     │
│  ✅ Separate access/error log per vhost                          │
│  ✅ Log rotation (logrotate)                                     │
│  ✅ Monitor error log                                            │
│                                                                   │
│  SSL                                                               │
│  ✅ Let's Encrypt untuk auto SSL                                 │
│  ✅ OCSP stapling                                                │
│  ✅ HTTP → HTTPS redirect                                        │
│  ✅ HTTP/2 enabled                                               │
│  ✅ DH parameters (2048+ bit)                                    │
│                                                                   │
│  MONITORING                                                       │
│  ✅ stub_status untuk basic metrics                              │
│  ✅ Prometheus exporter untuk Grafana                            │
│  ✅ Alert: 5xx rate, response time, connections                  │
│  ✅ Log analysis (GoAccess, ELK)                                 │
└──────────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **Nginx Docs:** https://nginx.org/en/docs
- **Nginx Admin Guide:** https://docs.nginx.com/nginx/admin-guide
- **Nginx Full Example Config:** https://www.nginx.com/resources/wiki/start/topics/examples/full
- **Mozilla SSL Config Generator:** https://ssl-config.mozilla.org
- **Nginx Prometheus Exporter:** https://github.com/nginxinc/nginx-prometheus-exporter
- **GoAccess (log analyzer):** https://goaccess.io

---

*Dibuat: 2026-06-16*
