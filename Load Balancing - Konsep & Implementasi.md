# Load Balancing — Konsep & Implementasi (Part 2)

> Health Checks, SSL Termination, Implementasi HAProxy/Nginx/Cloud, dan Best Practices.

---

## Health Checks

```
┌──────────────────────────────────────────────────────────────────┐
│                      HEALTH CHECKS                                │
│                                                                   │
│  PASSIVE HEALTH CHECK                                             │
│  → Monitor actual traffic                                        │
│  → Mark server down kalau N consecutive requests fail            │
│  ✅ No extra traffic                                             │
│  ❌ Slow to detect failures                                      │
│                                                                   │
│  ACTIVE HEALTH CHECK                                              │
│  → Periodic check ke server                                      │
│  → Mark down kalau check fails                                   │
│  ✅ Fast failure detection                                       │
│  ❌ Extra traffic overhead                                       │
│                                                                   │
│  TYPES:                                                           │
│  TCP Check    → Cek apakah port terbuka                         │
│  HTTP Check   → Cek HTTP response (expect 200 OK)               │
│  HTTPS Check  → Cek HTTPS response                              │
│  Custom Check → Cek aplikasi-specific endpoint                   │
│  Agent Check  → Backend report weight/capacity                   │
│                                                                   │
│  PARAMETERS:                                                      │
│  interval  → Berapa sering check (contoh: 5s)                   │
│  fall      → Berapa consecutive failures before marking down    │
│  rise      → Berapa consecutive successes before marking up     │
│  timeout   → Timeout untuk setiap check                          │
│                                                                   │
│  BEST PRACTICE:                                                   │
│  interval=3s, fall=3, rise=2, timeout=5s                        → Deteksi dalam ~9s, recovery dalam ~6s
└──────────────────────────────────────────────────────────────────┘
```

```nginx
# Nginx Health Check
upstream backend {
    server 10.0.0.1:3000 max_fails=3 fail_timeout=30s;
    server 10.0.0.2:3000 max_fails=3 fail_timeout=30s;
    server 10.0.0.3:3000 max_fails=3 fail_timeout=30s backup;
}

# Nginx Plus (active health check)
upstream backend {
    zone backend 64k;
    server 10.0.0.1:3000;
    server 10.0.0.2:3000;

    health_check interval=5s fails=3 passes=2 uri=/health;
}
```

```bash
# HAProxy Health Check
backend web_servers
    option httpchk GET /health HTTP/1.1\r\nHost:\ localhost
    http-check expect status 200

    server web1 10.0.0.1:3000 check inter 3s fall 3 rise 2
    server web2 10.0.0.2:3000 check inter 3s fall 3 rise 2
    server web3 10.0.0.3:3000 check inter 3s fall 3 rise 2 backup
```

---

## SSL Termination

```
┌──────────────────────────────────────────────────────────────────┐
│                    SSL TERMINATION PATTERNS                       │
│                                                                   │
│  1. SSL TERMINATION (most common)                                │
│     Client ──HTTPS──▶ LB ──HTTP──▶ Backend                      │
│     ✅ LB handle SSL (backend bebas)                            │
│     ✅ Backend tidak perlu cert                                  │
│     ✅ LB bisa inspect content                                   │
│     ❌ Traffic LB→Backend tidak encrypted                        │
│                                                                   │
│  2. SSL PASSTHROUGH                                              │
│     Client ──HTTPS──▶ LB ──HTTPS──▶ Backend                     │
│     ✅ End-to-end encryption                                     │
│     ❌ LB tidak bisa inspect content                             │
│     ❌ Backend harus handle SSL                                  │
│                                                                   │
│  3. SSL BRIDGE (re-encrypt)                                      │
│     Client ──HTTPS──▶ LB ──HTTPS──▶ Backend                     │
│     ✅ End-to-end encryption                                     │
│     ✅ LB bisa inspect content                                   │
│     ❌ Higher CPU overhead                                       │
│     → Best untuk regulated industries                            │
│                                                                   │
│  4. END-TO-END dengan mTLS (service mesh)                       │
│     Client ──mTLS──▶ Sidecar ──mTLS──▶ Sidecar ──▶ App         │
│     ✅ Maximum security                                          │
│     ✅ Automatic certificate rotation                            │
│     ❌ Operational complexity                                    │
└──────────────────────────────────────────────────────────────────┘
```

---

## Implementasi

### HAProxy (Layer 4 + Layer 7)

```bash
# HAProxy — Layer 4 (TCP) Load Balancer
frontend mysql_front
    bind *:3306
    mode tcp
    default_backend mysql_back

backend mysql_back
    mode tcp
    balance leastconn
    option mysql-check user haproxy_check
    server mysql1 10.0.0.1:3306 check inter 3s fall 3 rise 2
    server mysql2 10.0.0.2:3306 check inter 3s fall 3 rise 2

# HAProxy — Layer 7 (HTTP) Load Balancer
frontend https_front
    bind *:443 ssl crt /etc/haproxy/ssl/ alpn h2,http/1.1

    # ACLs
    acl is_api path_beg /api/
    acl is_static path_end .jpg .png .css .js

    # Routing
    use_backend api_servers if is_api
    use_backend static_servers if is_static
    default_backend web_servers

backend web_servers
    balance roundrobin
    option httpchk GET /health
    cookie SERVERID insert indirect

    server web1 10.0.0.1:3000 check cookie web1
    server web2 10.0.0.2:3000 check cookie web2
```

### Nginx (Layer 7)

```nginx
# Nginx — HTTP Load Balancer
upstream backend {
    least_conn;
    keepalive 32;

    server 10.0.0.1:3000 max_fails=3 fail_timeout=30s weight=3;
    server 10.0.0.2:3000 max_fails=3 fail_timeout=30s weight=2;
    server 10.0.0.3:3000 max_fails=3 fail_timeout=30s backup;
}

server {
    listen 443 ssl http2;
    server_name app.example.com;

    ssl_certificate /etc/nginx/ssl/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/privkey.pem;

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
    }
}

# Nginx — Layer 4 (TCP) Load Balancer
stream {
    upstream mysql_back {
        least_conn;
        server 10.0.0.1:3306;
        server 10.0.0.2:3306;
    }

    server {
        listen 3306;
        proxy_pass mysql_back;
        proxy_connect_timeout 5s;
    }
}
```

### AWS ALB/NLB

```yaml
# AWS ALB (Application Load Balancer) via Kubernetes Ingress
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:...
    alb.ingress.kubernetes.io/healthcheck-path: /health
    alb.ingress.kubernetes.io/healthcheck-interval-seconds: '15'
    alb.ingress.kubernetes.io/success-codes: '200'
    alb.ingress.kubernetes.io/actions.weighted-routing: >
      {"Type":"forward","ForwardConfig":{"TargetGroups":[{"ServiceName":"app-v1","ServicePort":"80","Weight":90},{"ServiceName":"app-v2","ServicePort":"80","Weight":10}]}}
spec:
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app-service
                port:
                  number: 80

---
# AWS NLB (Network Load Balancer) — Layer 4
apiVersion: v1
kind: Service
metadata:
  name: tcp-service
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: nlb
    service.beta.kubernetes.io/aws-load-balancer-cross-zone-load-balancing-enabled: "true"
spec:
  type: LoadBalancer
  selector:
    app: tcp-app
  ports:
    - port: 3306
      targetPort: 3306
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────────┐
│                  LOAD BALANCING BEST PRACTICES                    │
│                                                                   │
│  ARCHITECTURE                                                     │
│  ✅ Multiple LB untuk HA (active-passive atau active-active)     │
│  ✅ Health checks untuk semua backends                           │
│  ✅ Backup servers untuk failover                                │
│  ✅ Monitor LB metrics (connections, errors, latency)            │
│                                                                   │
│  ALGORITHM SELECTION                                              │
│  → Round Robin: Equal capacity servers                           │
│  → Weighted: Different capacity servers                          │
│  → Least Connections: Long-lived connections (WebSocket, DB)     │
│  → IP Hash: Session persistence needed                           │
│  → Response Time: Latency-sensitive apps                         │
│                                                                   │
│  SESSION PERSISTENCE                                              │
│  ✅ Stateless design (preferred)                                 │
│  ✅ Centralized session store (Redis)                            │
│  ✅ Cookie-based stickiness (HTTP apps)                          │
│  ❌ Avoid IP hash (NAT issues)                                   │
│                                                                   │
│  SSL                                                               │
│  ✅ SSL termination di LB (simplify backends)                    │
│  ✅ TLS 1.2+ only                                                │
│  ✅ OCSP stapling                                                │
│  ✅ Auto certificate rotation                                    │
│  ✅ Consider mTLS untuk regulated industries                     │
│                                                                   │
│  PERFORMANCE                                                      │
│  ✅ Connection keepalive                                         │
│  ✅ Compression (gzip/brotli)                                    │
│  ✅ Caching di LB level                                          │
│  ✅ Tune buffer sizes                                            │
│  ✅ Use connection pooling                                       │
│                                                                   │
│  MONITORING                                                       │
│  ✅ Track: requests/sec, error rate, latency, connections        │
│  ✅ Alert on: backend down, high error rate, high latency        │
│  ✅ Log access for debugging                                     │
│  ✅ Monitor LB health itself                                     │
│                                                                   │
│  DEPLOYMENT                                                       │
│  ✅ Blue-green atau canary deployment                            │
│  ✅ Graceful shutdown (drain connections)                        │
│  ✅ Automated health-based failover                              │
│  ✅ Hitless config reload                                        │
└──────────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **HAProxy:** https://www.haproxy.com/documentation
- **Nginx:** https://nginx.org/en/docs
- **AWS ALB:** https://docs.aws.amazon.com/elasticloadbalancing/latest/application
- **AWS NLB:** https://docs.aws.amazon.com/elasticloadbalancing/latest/network
- **Google Cloud LB:** https://cloud.google.com/load-balancing/docs
- **Load Balancing Guide:** https://www.nginx.com/resources/glossary/load-balancing

---

*Dibuat: 2026-06-16*
