# Kubernetes Networking & CNI

> Dokumentasi Kubernetes networking: CNI plugins (Calico, Flannel, Canal, Cilium), NetworkPolicy, Service mesh.

## Daftar Isi
- [Konsep Networking K8s](#konsep-networking-k8s)
- [CNI Plugins](#cni-plugins)
  - [Flannel](#flannel)
  - [Calico](#calico)
  - [Canal](#canal)
  - [Cilium](#cilium)
  - [Perbandingan CNI](#perbandingan-cni)
- [Pod Networking](#pod-networking)
- [NetworkPolicy](#networkpolicy)
- [Service Mesh](#service-mesh)
- [Troubleshooting](#troubleshooting)

---

## Konsep Networking K8s

```
┌──────────────────────────────────────────────────────────────────┐
│                KUBERNETES NETWORKING MODEL                        │
│                                                                   │
│  Setiap pod mendapat IP unik (flat network)                     │
│  Pod-to-pod bisa langsung communicate (tanpa NAT)               │
│  Node-to-pod bisa langsung communicate                          │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────┐     │
│  │                    NODE 1                                │     │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐              │     │
│  │  │  Pod A   │  │  Pod B   │  │  Pod C   │              │     │
│  │  │ 10.0.0.1 │  │ 10.0.0.2 │  │ 10.0.0.3 │              │     │
│  │  └────┬─────┘  └────┬─────┘  └──────────┘              │     │
│  │       │             │                                    │     │
│  │  ─────┴─────────────┴─── cni0 bridge ───                │     │
│  │                         │                                │     │
│  │                    eth0 (node IP)                        │     │
│  └─────────────────────────┼────────────────────────────────┘     │
│                             │                                     │
│                    ┌────────▼────────┐                            │
│                    │  Overlay/VXLAN   │  ← CNI handle ini        │
│                    │  atau Routing    │                            │
│                    └────────┬────────┘                            │
│                             │                                     │
│  ┌─────────────────────────┼────────────────────────────────┐     │
│  │                    NODE 2                                │     │
│  │                    eth0 (node IP)                        │     │
│  │  ┌──────────────────────┴──────────────────────────┐     │     │
│  │  │                cni0 bridge                       │     │     │
│  │  └──┬───────────┬───────────┬───────────────────────┘     │     │
│  │     │           │           │                              │     │
│  │  ┌──▼────┐  ┌──▼────┐  ┌──▼────┐                         │     │
│  │  │ Pod D │  │ Pod E │  │ Pod F │                         │     │
│  │  │10.0.1.1│  │10.0.1.2│  │10.0.1.3│                        │     │
│  │  └───────┘  └───────┘  └───────┘                         │     │
│  └───────────────────────────────────────────────────────────┘     │
└──────────────────────────────────────────────────────────────────┘
```

### 4 Requirement Kubernetes Networking

```
1. Setiap pod punya IP unik
2. Pod bisa communicate dengan pod lain di node yang sama (tanpa NAT)
3. Pod bisa communicate dengan pod di node lain (tanpa NAT)
4. Agent di node (kubelet) bisa communicate dengan pod di node tersebut

CNI (Container Network Interface) yang handle ini semua.
```

---

## CNI Plugins

### Flannel

```
┌──────────────────────────────────────────────────────────────┐
│                      FLANNEL                                  │
│                                                               │
│  Tipe: Overlay network (VXLAN/UDP)                           │
│  Backend: VXLAN (default), UDP, host-gw, AWS VPC, GCE        │
│  Network fisik tidak perlu konfigurasi khusus                │
│  Simple, lightweight, easy setup                             │
│  ❌ Tidak support NetworkPolicy (secara native)              │
│  ❌ Overhead karena encapsulation                            │
│                                                               │
│  Arsitektur:                                                  │
│  ┌──────────┐     VXLAN Tunnel     ┌──────────┐              │
│  │ Node A   │ ═══════════════════▶ │ Node B   │              │
│  │ flannel.1│    Encapsulated      │ flannel.1│              │
│  │ vxlan    │    packets           │ vxlan    │              │
│  └──────────┘                      └──────────┘              │
│       │                                  │                    │
│  ┌────▼────┐                        ┌────▼────┐              │
│  │ cni0    │                        │ cni0    │              │
│  └────┬────┘                        └────┬────┘              │
│       │                                  │                    │
│    Pods                                Pods                   │
└──────────────────────────────────────────────────────────────┘
```

```yaml
# Install Flannel
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml

# Verifikasi
kubectl get pods -n kube-flannel -o wide
kubectl get nodes -o wide

# Cek flannel interface di node
ip addr show flannel.1
ip route show

# Flannel config (ConfigMap)
kubectl get configmap kube-flannel-cfg -n kube-flannel -o yaml
```

```json
{
    "Network": "10.244.0.0/16",
    "Backend": {
        "Type": "vxlan"
    }
}
```

```bash
# Flannel backend options:
# vxlan    → Default, overlay, works everywhere
# host-gw  → No overlay, requires L2 connectivity (better performance)
# udp      → Slowest, fallback only
# aws-vpc  → Native AWS VPC routing (no overlay)
# gce      → Native GCP routing (no overlay)
# wireguard → Encrypted overlay (good for public cloud)

# Change backend to host-gw (better performance)
kubectl edit configmap kube-flannel-cfg -n kube-flannel
# Ubah Type: vxlan → Type: host-gw
# Restart flannel pods
kubectl rollout restart daemonset kube-flannel-ds -n kube-flannel
```

### Calico

```
┌──────────────────────────────────────────────────────────────────┐
│                         CALICO                                    │
│                                                                    │
│  Tipe: BGP routing (default) atau VXLAN overlay                   │
│  Backend: BGP (native routing), VXLAN, IPIP                      │
│  Support NetworkPolicy (native)                                   │
│  Option: eBPF mode (Cilium-like performance)                      │
│  Option: WireGuard encryption                                     │
│  Production-grade, most popular CNI                               │
│                                                                    │
│  Arsitektur (BGP mode):                                           │
│  ┌──────────┐     BGP Peering      ┌──────────┐                   │
│  │ Node A   │ ◄══════════════════▶ │ Node B   │                   │
│  │ bird     │    No encapsulation   │ bird     │                   │
│  │ (BGP)    │    Native routing     │ (BGP)    │                   │
│  └──────────┘                       └──────────┘                   │
│       │                                  │                         │
│  ┌────▼────┐                        ┌────▼────┐                   │
│  │ Route    │                        │ Route    │                   │
│  │ Table    │                        │ Table    │                   │
│  └────┬────┘                        └────┬────┘                   │
│       │                                  │                         │
│    Pods                                 Pods                      │
│                                                                    │
│  Setiap node jadi router BGP — pod route di-advertise ke          │
│  node lain via BGP. Tidak perlu encapsulation.                    │
└──────────────────────────────────────────────────────────────────┘
```

```bash
# Install Calico (default: BGP mode)
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/tigera-operator.yaml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/custom-resources.yaml

# Atau via manifest langsung
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml

# Verifikasi
kubectl get pods -n calico-system -o wide
kubectl get nodes -o wide

# Cek BGP peering (di setiap node)
calicoctl node status

# Cek routing table
ip route show

# Calico config
kubectl get installation -o yaml
```

```yaml
# Calico VXLAN mode (kalau network tidak support BGP)
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    ipPools:
      - blockSize: 26
        cidr: 10.244.0.0/16
        encapsulation: VXLAN        # ← VXLAN mode
        natOutgoing: Enabled
        nodeSelector: all()
```

```yaml
# Calico IPIP mode (transition between BGP networks)
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    ipPools:
      - blockSize: 26
        cidr: 10.244.0.0/16
        encapsulation: IPIP        # ← IPIP mode
        natOutgoing: Enabled
        nodeSelector: all()
```

```bash
# Calico eBPF mode (better performance, requires kernel 5.3+)
# Edit Installation
kubectl edit installation default
# Tambahkan:
# spec:
#   calicoNetwork:
#     linuxDataplane: BPF

# Calico WireGuard encryption
kubectl patch feliconfiguration default --type='json' \
  -p='[{"op": "replace", "path": "/spec/wireguardEnabled", "value": true}]'
```

```yaml
# Calico NetworkPolicy (native support)
apiVersion: crd.projectcalico.org/v1
kind: NetworkPolicy
metadata:
  name: allow-web
  namespace: production
spec:
  selector: app == 'web'
  types:
    - Ingress
    - Egress
  ingress:
    - action: Allow
      protocol: TCP
      source:
        selector: app == 'frontend'
      destination:
        ports: [80, 443]
  egress:
    - action: Allow
      protocol: TCP
      destination:
        selector: app == 'api'
        ports: [3000]
    - action: Allow
      protocol: UDP
      destination:
        ports: [53]                   # DNS
```

---

### Canal

```
┌──────────────────────────────────────────────────────────────────�
│                         CANAL                                     │
│                                                                    │
│  = Calico (NetworkPolicy) + Flannel (networking)                 │
│  Kombinasi Flannel untuk overlay + Calico untuk policy           │
│  Cocok kalau mau Flannel simplicity + Calico policy             │
│  Di-maintain oleh Tigera (yang bikin Calico)                    │
│  Default CNI untuk beberapa managed K8s (Rancher, etc)         │
│                                                                    │
│  Arsitektur:                                                       │
│  Networking: Flannel (VXLAN) → handle pod-to-pod connectivity  │
│  Policy:     Calico Felix → enforce NetworkPolicy               │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │                     Canal Agent                           │    │
│  │                                                            │    │
│  │  ┌─────────────────┐     ┌─────────────────┐             │    │
│  │  │  Flannel         │     │  Calico Felix   │             │    │
│  │  │  (networking)    │     │  (policy)       │             │    │
│  │  │  - VXLAN overlay │     │  - iptables     │             │    │
│  │  │  - Route mgmt    │     │  - eBPF         │             │    │
│  │  └─────────────────┘     └─────────────────┘             │    │
│  └──────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
```

```bash
# Install Canal
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/canal.yaml

# Verifikasi
kubectl get pods -n kube-system -l k8s-app=canal -o wide

# Flannel component
kubectl get pods -n kube-system -l app=flannel

# Calico component
kubectl get pods -n kube-system -l k8s-app=calico-node

# Canal config
kubectl get configmap canal-config -n kube-system -o yaml
```

```yaml
# Canal config
net-conf.json: |
{
    "Network": "10.244.0.0/16",
    "Backend": {
        "Type": "vxlan"
    }
}
```

---

### Cilium

```
┌──────────────────────────────────────────────────────────────────┐
│                         CILIUM                                    │
│                                                                    │
│  Tipe: eBPF-based networking & security                          │
│  Backend: eBPF (replace iptables), native routing                │
│  Support NetworkPolicy (via eBPF)                                │
│  Support L7 policy (HTTP, gRPC, Kafka)                           │
│  Hubble: built-in observability (network flow visibility)        │
│  Service mesh (optional, sidecar-free)                           │
│  Best performance, most advanced                                  │
│  Requires kernel 4.9+ (5+ recommended)                           │
│                                                                    │
│  Arsitektur:                                                       │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │                    Cilium Agent (per node)                │    │
│  │                                                            │    │
│  │  ┌──────────────────────────────────────────────────────┐ │    │
│  │  │                    eBPF Dataplane                     │ │    │
│  │  │                                                        │ │    │
│  │  │  Socket-level: connect(), send(), recv()             │ │    │
│  │  │  Network-level: handle_packet()                       │ │    │
│  │  │  Policy-level: check_policy()                         │ │    │
│  │  └──────────────────────────────────────────────────────┘ │    │
│  │                                                            │    │
│  │  ┌──────────────────────────────────────────────────────┐ │    │
│  │  │                    Hubble (observability)              │ │    │
│  │  │  - Network flow visibility                            │ │    │
│  │  │  - DNS-aware policy                                   │ │    │
│  │  │  - Service dependency graph                           │ │    │
│  │  └──────────────────────────────────────────────────────┘ │    │
│  └──────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
```

```bash
# Install Cilium via Helm
helm repo add cilium https://helm.cilium.io/
helm install cilium cilium/cilium \
    --namespace kube-system \
    --set kubeProxyReplacement=true \
    --set hubble.relay.enabled=true \
    --set hubble.ui.enabled=true

# Atau via cilium CLI
cilium install --version 1.16.0
cilium hubble enable --ui

# Verifikasi
cilium status
kubectl get pods -n kube-system -l k8s-app=cilium -o wide
kubectl get pods -n kube-system -l k8s-app=hubble-relay

# Cek eBPF programs
cilium bpf endpoint list
cilium bpf policy get <endpoint-id>

# Hubble UI (network flow observability)
cilium hubble ui
# Buka browser: http://localhost:12000

# Hubble CLI — lihat network flows
hubble observe --namespace production
hubble observe --pod my-app-xxx --follow
hubble observe --verdict DROPPED      # Lihat dropped traffic
hubble observe --protocol DNS         # Lihat DNS queries
```

```yaml
# Cilium NetworkPolicy (L3/L4)
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: allow-web
  namespace: production
spec:
  endpointSelector:
    matchLabels:
      app: web
  ingress:
    - fromEndpoints:
        - matchLabels:
            app: frontend
      toPorts:
        - ports:
            - port: "80"
              protocol: TCP
            - port: "443"
              protocol: TCP
  egress:
    - toEndpoints:
        - matchLabels:
            app: api
            io.kubernetes.pod.namespace: production
      toPorts:
        - ports:
            - port: "3000"
              protocol: TCP
    - toEndpoints:
        - matchLabels:
            k8s:io.kubernetes.pod.namespace: kube-system
            k8s-app: kube-dns
      toPorts:
        - ports:
            - port: "53"
              protocol: UDP
          rules:
            dns:
              - matchPattern: "*.example.com"
```

```yaml
# Cilium L7 Policy (HTTP aware!)
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: l7-policy
  namespace: production
spec:
  endpointSelector:
    matchLabels:
      app: api
  ingress:
    - fromEndpoints:
        - matchLabels:
            app: frontend
      toPorts:
        - ports:
            - port: "3000"
              protocol: TCP
          rules:
            http:
              - method: GET
                path: "/api/v1/.*"
              - method: POST
                path: "/api/v1/orders"
                headers:
                  - "Authorization: Bearer <token>"

# Cilium DNS-based policy
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: dns-policy
spec:
  endpointSelector:
    matchLabels:
      app: api
  egress:
    - toFQDNs:
        - matchName: "api.stripe.com"
        - matchName: "smtp.gmail.com"
      toPorts:
        - ports:
            - port: "443"
              protocol: TCP
```

---

## Perbandingan CNI

```
┌──────────────────────────────────────────────────────────────────────┐
│                    CNI COMPARISON                                      │
│                                                                       │
│  Feature          │ Flannel │ Calico  │ Canal   │ Cilium            │
│  ──────────────────────────────────────────────────────────────────│
│  Network type     │ Overlay │ Routing │ Overlay │ eBPF              │
│  Default backend  │ VXLAN   │ BGP     │ VXLAN   │ eBPF              │
│  Performance      │ Medium  │ High    │ Medium  │ Highest           │
│  NetworkPolicy    │ ❌       │ ✅       │ ✅       │ ✅                 │
│  L7 Policy        │ ❌       │ ❌       │ ❌       │ ✅                 │
│  Encryption       │ ❌       │ ✅ WG    │ ❌       │ ✅ WireGuard      │
│  Observability    │ ❌       │ Basic   │ Basic   │ ✅ Hubble         │
│  Kernel req       │ Any     │ Any     │ Any     │ 4.9+ (5+ rec)     │
│  Complexity       │ Low     │ Medium  │ Medium  │ High              │
│  Community size   │ Large   │ Largest │ Medium  │ Growing           │
│  Kube proxy repl. │ ❌       │ ❌       │ ❌       │ ✅                 │
│  Service mesh     │ ❌       │ ❌       │ ❌       │ ✅ (sidecar-free) │
│  DNS-aware policy │ ❌       │ ❌       │ ❌       │ ✅                 │
│  Multi-cluster    │ ❌       │ ✅       │ ❌       │ ✅                 │
│                                                                       │
│  PALING COCOK UNTUK:                                                  │
│  Flannel  → Cluster kecil, dev/testing, simplicity                  │
│  Calico   → Production, butuh NetworkPolicy, multi-cloud            │
│  Canal    → Ingin Flannel simplicity + Calico policy                │
│  Cilium   → Production high-perf, observability, L7 security        │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Pod Networking

```bash
# ── CEK POD NETWORK ──
kubectl get pods -o wide -n production

# Cek IP allocation
kubectl get pod <pod> -o jsonpath='{.status.podIP}'
kubectl get pod <pod> -o jsonpath='{.spec.nodeName}'

# Test connectivity antar pod
kubectl exec -it <pod-A> -- ping <pod-B-IP>
kubectl exec -it <pod-A> -- curl http://<pod-B-IP>:3000
kubectl exec -it <pod-A> -- nslookup <service-name>

# Cek DNS
kubectl exec -it <pod> -- cat /etc/resolv.conf
# Harusnya: nameserver 10.96.0.1 (kube-dns), search svc.cluster.local

# Cek routes di dalam container
kubectl exec -it <pod> -- ip route

# Cek di node
ip netns exec <container-id> ip addr
# Find container PID
docker inspect <container-id> | grep Pid
# atau
crictl inspect <container-id> | jq '.info.pid'
```

```bash
# ── CORE DNS TROUBLESHOOTING ──
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl logs -n kube-system -l k8s-app=kube-dns

# Test DNS resolution
kubectl run dns-test --image=busybox:1.36 --rm -it --restart=Never -- sh
nslookup kubernetes.default.svc.cluster.local
nslookup my-service.production.svc.cluster.local

# Cek CoreDNS config
kubectl get configmap coredns -n kube-system -o yaml
```

---

## Troubleshooting Networking

```bash
# ── COMPLETE NETWORK TROUBLESHOOTING FLOW ──

# 1. Pod tidak bisa resolve DNS
kubectl exec -it <pod> -- nslookup google.com
# Fix: Cek CoreDNS, cek /etc/resolv.conf, cek NetworkPolicy egress DNS

# 2. Pod tidak bisa reach service
kubectl exec -it <pod> -- curl http://my-service:80
# Fix: Cek endpoints (kubectl get endpoints), cek label selector

# 3. Pod di node A tidak bisa reach pod di node B
# Fix: Cek CNI running, cek routing table, cek firewall rules

# 4. Cek CNI status
kubectl get pods -n kube-system | grep -E "calico|flannel|cilium|canal"

# 5. Cek network interfaces
ip addr show | grep -E "cni|flannel|cilium|cali"
ip route show

# 6. Cek iptables rules (untuk kube-proxy mode)
iptables -L -n -t nat | grep KUBE

# 7. Cek eBPF programs (Cilium)
cilium bpf endpoint list
cilium bpf tunnel list

# 8. Packet capture
tcpdump -i cni0 -n
tcpdump -i eth0 -n port 443

# 9. Cek CNI logs
kubectl logs -n kube-system -l k8s-app=calico-node
kubectl logs -n kube-system -l app=flannel
kubectl logs -n kube-system -l k8s-app=cilium
```

---

*Dibuat: 2026-06-16*
