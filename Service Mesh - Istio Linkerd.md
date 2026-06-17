# Service Mesh — Arsitektur & Patterns

> Dokumentasi Service Mesh lengkap: konsep, Istio, Linkerd, traffic management, security, dan observability.

## Daftar Isi
- [Apa itu Service Mesh?](#apa-itu-service-mesh)
- [Arsitektur](#arsitektur)
- [Istio](#istio)
- [Linkerd](#linkerd)
- [Traffic Management](#traffic-management)
- [Security (mTLS)](#security-mtls)
- [Observability](#observability)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## Apa itu Service Mesh?

**Service Mesh** adalah **infrastruktur layer** yang mengelola komunikasi antar microservices secara transparent. Dipakai untuk traffic management, security (mTLS), dan observability tanpa mengubah application code.

```
┌──────────────────────────────────────────────────────────────────┐
│                    SERVICE MESH ARCHITECTURE                       │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                    Application Layer                        │  │
│  │                                                            │  │
│  │  ┌──────────┐    ┌──────────┐    ┌──────────┐            │  │
│  │  │  Order   │    │ Payment  │    │Inventory │            │  │
│  │  │ Service  │    │ Service  │    │ Service  │            │  │
│  │  │ ┌──────┐ │    │ ┌──────┐ │    │ ┌──────┐ │            │  │
│  │  │ │ App  │ │    │ │ App  │ │    │ │ App  │ │            │  │
│  │  │ └──────┘ │    │ └──────┘ │    │ └──────┘ │            │  │
│  │  └────┬─────┘    └────┬─────┘    └────┬─────┘            │  │
│  │       │               │               │                   │  │
│  └───────┼───────────────┼───────────────┼────────────────────┘  │
│          │               │               │                        │
│  ┌───────▼───────────────▼───────────────▼────────────────────┐  │
│  │                   DATA PLANE (Sidecar Proxy)               │  │
│  │                                                            │  │
│  │  ┌──────────┐    ┌──────────┐    ┌──────────┐            │  │
│  │  │ Envoy/   │    │ Envoy/   │    │ Envoy/   │            │  │
│  │  │ Sidecar  │    │ Sidecar  │    │ Sidecar  │            │  │
│  │  └──────────┘    └──────────┘    └──────────┘            │  │
│  └────────────────────────┬───────────────────────────────────┘  │
│                           │                                      │
│  ┌────────────────────────▼───────────────────────────────────┐  │
│  │                   CONTROL PLANE                             │  │
│  │                                                            │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐                 │  │
│  │  │ Pilot/   │  │ Citadel/ │  │ Mixer/   │                 │  │
│  │  │ istiod   │  │ Istiod   │  │ Telemetry│                 │  │
│  │  │(routing) │  │(certs)   │  │(metrics) │                 │  │
│  │  └──────────┘  └──────────┘  └──────────┘                 │  │
│  └────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

### Kenapa Service Mesh?

```
TANPA SERVICE MESH:
  → Developer implement: retry, timeout, circuit breaker, mTLS, tracing
  → Different implementation per bahasa/framework
  → Hard to maintain & update
  → Inconsistent security policies

DENGAN SERVICE MESH:
  → All concerns di-handle oleh sidecar proxy
  → Consistent across all services
  → Update policy tanpa touch application code
  → Unified observability
```

### Service Mesh Comparison

| Aspek | Istio | Linkerd | Consul Connect |
|---|---|---|---|
| **Proxy** | Envoy (heavy) | Linkerd2-proxy (lightweight) | Envoy |
| **Resource usage** | High | Low | Medium |
| **Features** | Most comprehensive | Essential only | Good |
| **Complexity** | High | Low | Medium |
| **Control Plane** | istiod | linkerd-controller | consul-server |
| **mTLS** | ✅ Automatic | ✅ Automatic | ✅ |
| **Traffic split** | ✅ Advanced | ✅ Basic | ✅ |
| **Multi-cluster** | ✅ | ✅ | ✅ |
| **Best for** | Complex enterprise | Simple, fast | HashiCorp ecosystem |

---

## Istio

```bash
# ── INSTALL ISTIO ──
curl -L https://istio.io/downloadIstio | sh -
cd istio-1.20.0
export PATH=$PWD/bin:$PATH

# Install dengan profile default
istioctl install --set profile=default -y

# Atau dengan custom config
istioctl install -f istio-config.yaml -y

# Verify
istioctl verify-install
kubectl get pods -n istio-system

# ── ENABLE SIDECAR INJECTION ──
kubectl label namespace default istio-injection=enabled

# Verify injection
kubectl run test --image=nginx -n default
kubectl describe pod test -n default | grep -A5 "istio-proxy"
```

```yaml
# istio-config.yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
metadata:
  name: istio-control-plane
spec:
  profile: default
  meshConfig:
    accessLogFile: /dev/stdout
    accessLogEncoding: JSON
    enableTracing: true
    defaultConfig:
      tracing:
        sampling: 100.0
      holdApplicationUntilProxyStarts: true
  components:
    pilot:
      k8s:
        resources:
          requests:
            cpu: 500m
            memory: 2Gi
  values:
    global:
      proxy:
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 2000m
            memory: 1Gi
    pilot:
      env:
        PILOT_ENABLE_STATUS: "true"
```

### Istio Traffic Management

```yaml
# ── VIRTUAL SERVICE — Traffic Routing ──
apiVersion: networking.istio.io/v1alpha1
kind: VirtualService
metadata:
  name: order-service
  namespace: production
spec:
  hosts:
    - order-service
  http:
    # Route by header (canary)
    - match:
        - headers:
            x-canary:
              exact: "true"
      route:
        - destination:
            host: order-service
            subset: v2
          weight: 100

    # Route by user
    - match:
        - headers:
            x-user-tier:
              exact: "premium"
      route:
        - destination:
            host: order-service
            subset: v2

    # Default route (weighted)
    - route:
        - destination:
            host: order-service
            subset: v1
          weight: 90
        - destination:
            host: order-service
            subset: v2
          weight: 10

      # Retry policy
      retries:
        attempts: 3
        perTryTimeout: 2s
        retryOn: gateway-error,connect-failure,refused-stream

      # Timeout
      timeout: 10s

      # Fault injection (for testing)
      fault:
        delay:
          percentage:
            value: 0.1    # 0.1% of requests
          fixedDelay: 5s

---
# ── DESTINATION RULE — Subset & Load Balancing ──
apiVersion: networking.istio.io/v1alpha1
kind: DestinationRule
metadata:
  name: order-service
  namespace: production
spec:
  host: order-service
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
        connectTimeout: 30ms
      http:
        h2UpgradePolicy: DEFAULT
        http1MaxPendingRequests: 100
        http2MaxRequests: 1000
        maxRequestsPerConnection: 10
        maxRetries: 3

    loadBalancer:
      simple: LEAST_CONN
      # Options: ROUND_ROBIN, LEAST_CONN, RANDOM, PASSTHROUGH
      # localityLbSetting:
      #   enabled: true
      #   failover:
      #     - from: us-east-1
      #       to: us-west-2

    outlierDetection:
      consecutive5xxErrors: 5
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 50

    # mTLS
    tls:
      mode: ISTIO_MUTUAL

  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
```

### Istio Security (mTLS)

```yaml
# ── PEER AUTHENTICATION — mTLS ──
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT    # Require mTLS for all traffic

---
# ── AUTHORIZATION POLICY ──
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: order-service-policy
  namespace: production
spec:
  selector:
    matchLabels:
      app: order-service
  action: ALLOW
  rules:
    # Allow traffic from frontend service
    - from:
        - source:
            principals: ["cluster.local/ns/production/sa/frontend"]
      to:
        - operation:
            methods: ["GET", "POST"]
            paths: ["/api/v1/orders/*"]

    # Allow traffic from admin service
    - from:
        - source:
            principals: ["cluster.local/ns/production/sa/admin"]
      to:
        - operation:
            methods: ["*"]
            paths: ["/api/v1/admin/*"]

    # Deny traffic from other namespaces
    - from:
        - source:
            notNamespaces: ["production"]
      to:
        - operation:
            methods: ["DELETE"]
      action: DENY

---
# ── REQUEST AUTHENTICATION (JWT) ──
apiVersion: security.istio.io/v1beta1
kind: RequestAuthentication
metadata:
  name: jwt-auth
  namespace: production
spec:
  selector:
    matchLabels:
      app: order-service
  jwtRules:
    - issuer: "https://auth.example.com"
      jwksUri: "https://auth.example.com/.well-known/jwks.json"
      audiences: ["order-service"]
      forwardOriginalToken: true
      outputPayloadToHeader: "x-jwt-payload"
```

### Istio Observability

```yaml
# ── ACCESS LOGGING ──
apiVersion: telemetry.istio.io/v1alpha1
kind: Telemetry
metadata:
  name: mesh-default
  namespace: istio-system
spec:
  accessLogging:
    - providers:
        - name: envoy
      filter:
        expression: "response.code >= 400 || connection.mtls"

  tracing:
    - providers:
        - name: zipkin
      randomSamplingPercentage: 10.0

  metrics:
    - providers:
        - name: prometheus
      overrides:
        - match:
            metric: ALL_METRICS
          disabled: false
```

---

## Linkerd

```bash
# ── INSTALL LINKERD ──
curl --proto '=https' --tlsv1.2 -sSfL https://run.linkerd.io/install | sh
export PATH=$HOME/.linkerd2/bin:$linkerd

# Pre-check
linkerd check --pre

# Install control plane
linkerd install --crds | kubectl apply -f -
linkerd install | kubectl apply -f -

# Verify
linkerd check
kubectl get pods -n linkerd

# ── ENABLE SIDEAR INJECTION ──
kubectl label namespace default linkerd.io/inject=enabled

# Atau per pod
# annotations: linkerd.io/inject: enabled

# ── INSTALL VIZ DASHBOARD ──
linkerd viz install | kubectl apply -f -
linkerd viz dashboard &
# Buka browser untuk dashboard
```

```yaml
# ── TRAFFIC SPLIT (Canary) ──
apiVersion: split.smi-spec.io/v1alpha4
kind: TrafficSplit
metadata:
  name: order-service
  namespace: production
spec:
  service: order-service
  backends:
    - service: order-service-v1
      weight: 90
    - service: order-service-v2
      weight: 10

---
# ── SERVICE PROFILE ──
apiVersion: linkerd.io/v1alpha2
kind: ServiceProfile
metadata:
  name: order-service.production.svc.cluster.local
  namespace: production
spec:
  routes:
    - condition:
        method: GET
        pathRegex: /api/v1/orders/[^/]+
      name: get_order
    - condition:
        method: POST
        pathRegex: /api/v1/orders
      name: create_order
      timeout: 5s
      isRetryable: true
    - condition:
        method: DELETE
        pathRegex: /api/v1/orders/[^/]+
      name: delete_order
      isRetryable: false
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────────┐
│                  SERVICE MESH BEST PRACTICES                      │
│                                                                   │
│  GETTING STARTED                                                  │
│  ✅ Start dengan Linkerd kalau mau simplicity                    │
│  ✅ Start dengan Istio kalau butuh advanced features             │
│  ✅ Enable per namespace (bukan whole cluster sekaligus)         │
│  ✅ Test di staging dulu sebelum production                     │
│                                                                   │
│  TRAFFIC MANAGEMENT                                               │
│  ✅ Virtual Service untuk routing                                │
│  ✅ Destination Rule untuk load balancing & circuit breaker      │
│  ✅ Gunakan canary deployment untuk release baru                 │
│  ✅ Set timeout & retry policies                                 │
│  ✅ Gunakan fault injection untuk testing                        │
│                                                                   │
│  SECURITY                                                         │
│  ✅ Enable mTLS (STRICT mode) sejak awal                         │
│  ✅ Gunakan AuthorizationPolicy untuk zero trust                 │
│  ✅ Least privilege — hanya allow yang diperlukan               │
│  ✅ Rotate certificates secara berkala                           │
│                                                                   │
│  OBSERVABILITY                                                    │
│  ✅ Enable access logging untuk debugging                        │
│  ✅ Set sampling rate untuk tracing (10-100%)                   │
│  ✅ Monitor proxy metrics (CPU, memory, latency)                 │
│  ✅ Alert on: error rate, latency, proxy health                  │
│                                                                   │
│  PERFORMANCE                                                      │
│  ✅ Limit sidecar resource (CPU, memory)                         │
│  ✅ Gunakan holdApplicationUntilProxyStarts                      │
│  ✅ Disable mesh untuk internal独角 traffic yang tidak perlu     │
│  ✅ Monitor proxy overhead                                       │
│                                                                   │
│  OPERATIONS                                                       │
│  ✅ Version control semua mesh configs                           │
│  ✅ Use GitOps (ArgoCD/Flux) untuk manage mesh resources         │
│  ✅ Test mesh upgrade di staging                                 │
│  ✅ Have rollback plan                                           │
└──────────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **Istio Docs:** https://istio.io/latest/docs
- **Linkerd Docs:** https://linkerd.io/2/overview
- **Consul Service Mesh:** https://www.consul.io/docs/connect
- **Service Mesh Interface (SMI):** https://smi-spec.io
- **Istio in Action:** Christian Posta (buku)
- **The Service Mesh:** William Morgan (Linkerd creator)

---

*Dibuat: 2026-06-16*
