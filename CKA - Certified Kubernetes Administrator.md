# CKA — Certified Kubernetes Administrator

> Panduan lengkap persiapan CKA exam: curriculum, tips, dan cheat sheet.

## Daftar Isi

- [Apa itu CKA?](#apa-itu-cka)
- [Exam Format](#exam-format)
- [Curriculum & Bobot](#curriculum--bobot)
- [Cluster Architecture (15%)](#cluster-architecture)
- [Workloads & Scheduling (20%)](#workloads--scheduling)
- [Services & Networking (20%)](#services--networking)
- [Storage (15%)](#storage)
- [Troubleshooting (30%)](#troubleshooting)
- [Tips Ujian](#tips-ujian)
- [Referensi](#referensi)

---

## Apa itu CKA?

**Certified Kubernetes Administrator (CKA)** adalah sertifikasi resmi dari **CNCF** yang menguji kemampuan mengelola Kubernetes cluster di production.

| Aspek | Detail |
|---|---|
| **Organizer** | CNCF (Linux Foundation) |
| **Duration** | 2 jam |
| **Format** | Praktik (hands-on lab) |
| **Platform** | PSI Browser-based |
| **Passing Score** | 66% |
| **Harga** | $395 (include 1 retake) |
| **Masa berlaku** | 3 tahun |
| **Bahasa** | English |
| **Open book** | Boleh buka kubernetes.io/docs (1 tab) |

---

## Exam Format

```
✅ 15-20 soal hands-on
✅ 2 jam pengerjaan
✅ Browser-based (terminal di browser)
✅ Boleh buka kubernetes.io/docs (1 tab saja)
❌ Tidak boleh buka tab lain / search engine
❌ Tidak boleh copy-paste dari luar
✅ Bookmark soal untuk skip & kembali
✅ Notepad tersedia untuk catatan

Contoh soal:
"Buat deployment bernama web dengan image nginx, 3 replicas, di namespace production"
"Troubleshoot mengapa pod tidak jalan di node worker-1"
"Setup persistent volume 10Gi dan mount ke pod"
```

---

## Curriculum & Bobot

| Topik | Bobot |
|---|---|
| Cluster Architecture, Installation & Configuration | 15% |
| Workloads & Scheduling | 20% |
| Services & Networking | 20% |
| Storage | 15% |
| Troubleshooting | 30% |

---

## Cluster Architecture (15%)

### Instalasi kubeadm

```bash
# ── PREREQUISITES (semua node) ──
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system

# ── INSTALL CONTAINERD ──
sudo apt update && sudo apt install -y containerd
sudo mkdir -p /etc/containerd
sudo containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd && sudo systemctl enable containerd

# ── INSTALL kubeadm, kubelet, kubectl ──
sudo apt install -y apt-transport-https ca-certificates curl gpg
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.31/deb/Release.key | \
    sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
  https://pkgs.k8s.io/core:/stable:/v1.31/deb/ /" | \
    sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

# ── INIT CONTROL PLANE ──
sudo kubeadm init --pod-network-cidr=10.244.0.0/16

mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# ── JOIN WORKER ──
sudo kubeadm join <control-plane-ip>:6443 --token <token> \
    --discovery-token-ca-cert-hash sha256:<hash>

# ── INSTALL CNI ──
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml
```

### Upgrade Cluster

```bash
# CONTROL PLANE
sudo apt install -y kubeadm=1.31.x-00
kubectl drain <master-node> --ignore-daemonsets
sudo kubeadm upgrade apply v1.31.x
sudo apt install -y kubelet=1.31.x-00 kubectl=1.31.x-00
sudo systemctl daemon-reload && sudo systemctl restart kubelet
kubectl uncordon <master-node>

# WORKER (satu per satu)
kubectl drain <worker-node> --ignore-daemonsets
# Di worker:
sudo apt install -y kubeadm=1.31.x-00 kubelet=1.31.x-00 kubectl=1.31.x-00
sudo kubeadm upgrade node
sudo systemctl daemon-reload && sudo systemctl restart kubelet
# Di control plane:
kubectl uncordon <worker-node>
```

### etcd Backup & Restore

```bash
# BACKUP
sudo ETCDCTL_API=3 etcdctl snapshot save /tmp/etcd-backup.db \
    --endpoints=https://127.0.0.1:2379 \
    --cacert=/etc/kubernetes/pki/etcd/ca.crt \
    --cert=/etc/kubernetes/pki/etcd/server.crt \
    --key=/etc/kubernetes/pki/etcd/server.key

# RESTORE
sudo ETCDCTL_API=3 etcdctl snapshot restore /tmp/etcd-backup.db \
    --data-dir=/var/lib/etcd-from-backup \
    --name=<node-name> \
    --initial-cluster=<node-name>=https://<ip>:2380 \
    --initial-cluster-token=etcd-cluster-0 \
    --initial-advertise-peer-urls=https://<ip>:2380
```

---

## Workloads & Scheduling (20%)

```bash
# ── DEPLOYMENT ──
kubectl create deployment web --image=nginx --replicas=3 -n production
kubectl scale deployment web --replicas=5 -n production
kubectl set image deployment/web nginx=nginx:1.25 -n production
kubectl rollout status deployment/web -n production
kubectl rollout history deployment/web -n production
kubectl rollout undo deployment/web -n production

# ── JOB ──
kubectl create job pi --image=perl:5.40 -- perl -Mbignum=bpi -wle 'print bpi(2000)'

# ── CRONJOB ──
kubectl create cronjob backup --image=mysql:8 --schedule="0 */6 * * *" -- \
    mysqldump -h db -u root -p$PASS mydb > /backup/backup.sql

# ── LABEL & SELECTOR ──
kubectl label nodes worker-1 disktype=ssd
kubectl get nodes --show-labels | grep disktype

# ── TAINTS & TOLERATIONS ──
kubectl taint nodes worker-1 dedicated=special:NoSchedule
kubectl taint nodes worker-1 dedicated:NoSchedule-  # Remove
kubectl describe node worker-1 | grep Taints
```

---

## Services & Networking (20%)

```bash
# ── SERVICE ──
kubectl expose deployment web --port=80 --target-port=8080 --name=web-svc
kubectl expose deployment web --port=80 --type=NodePort --name=web-np
kubectl expose deployment web --port=80 --type=LoadBalancer --name=web-lb

# ── PORT FORWARD ──
kubectl port-forward pod/<pod> 8080:80
kubectl port-forward svc/web-svc 8080:80

# ── DEBUG NETWORK ──
kubectl run debug --image=busybox --rm -it --restart=Never -- sh
wget -qO- http://web-svc.production.svc.cluster.local:80
nslookup web-svc.production.svc.cluster.local

# ── ENDPOINTS ──
kubectl get endpoints web-svc -n production
# Kalau empty → selector tidak match pod labels
```

```yaml
# Ingress
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
    - hosts: [app.example.com]
      secretName: app-tls
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api
                port: { number: 80 }

# NetworkPolicy
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-netpol
spec:
  podSelector:
    matchLabels: { app: api }
  policyTypes: [Ingress, Egress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels: { purpose: ingress }
      ports: [{ protocol: TCP, port: 3000 }]
  egress:
    - to:
        - podSelector:
            matchLabels: { app: postgres }
      ports: [{ protocol: TCP, port: 5432 }]
    - to: []
      ports: [{ protocol: UDP, port: 53 }]
```

---

## Storage (15%)

```yaml
# PV
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-10gi
spec:
  capacity: { storage: 10Gi }
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Retain
  hostPath: { path: /mnt/data }

# PVC
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-5gi
  namespace: production
spec:
  accessModes: [ReadWriteOnce]
  resources: { requests: { storage: 5Gi } }

# Pod dengan PVC
apiVersion: v1
kind: Pod
metadata:
  name: app-with-pvc
spec:
  containers:
    - name: app
      image: nginx
      volumeMounts:
        - name: data
          mountPath: /usr/share/nginx/html
  volumes:
    - name: data
      persistentVolumeClaim: { claimName: pvc-5gi }
```

```bash
kubectl get pv
kubectl get pvc -A
kubectl describe pvc <name> -n <namespace>
```

---

## Troubleshooting (30%)

```bash
# ── POD ISSUES ──
kubectl get pods -n production
kubectl describe pod <pod> -n production  # Cek Events!
kubectl logs <pod>
kubectl logs <pod> --previous  # Container sebelumnya

# ImagePullBackOff  → Image tidak ada / credential salah
# CrashLoopBackOff  → Container crash berulang → cek logs
# Pending           → Tidak ada node cocok / insufficient resources
# OOMKilled         → Memory limit terlampaui
# ContainerCreating → Pulling image / mounting volumes

# ── SERVICE ISSUES ──
kubectl get endpoints <svc> -n production
# Empty? → selector tidak match pod labels
kubectl get pods --show-labels -n production
kubectl get svc <svc> -o yaml | grep -A5 selector

# Test dari dalam cluster
kubectl run debug --image=busybox --rm -it --restart=Never -- sh
wget -qO- http://<svc>.<namespace>.svc.cluster.local:<port>

# ── NODE ISSUES ──
kubectl get nodes
kubectl describe node <node>
ssh <node>
sudo systemctl status kubelet
sudo journalctl -u kubelet --no-pager -l | tail -50
sudo systemctl restart kubelet

kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl uncordon <node>

# ── CONTROL PLANE ──
kubectl get pods -n kube-system
sudo kubeadm certs check-expiry
sudo kubeadm certs renew all

# ── INGRESS ISSUES ──
kubectl get ingress -n production
kubectl describe ingress <ingress> -n production
kubectl get pods -n ingress-nginx
kubectl get secret <tls-secret> -n production
```

---

## Tips Ujian

```
┌──────────────────────────────────────────────────────────────┐
│                    CKA EXAM TIPS                              │
│                                                               │
│  SEBELUM UJIAN                                                │
│  ✅ Latihan di killer.sh (2 free session, mirip exam)        │
│  ✅ Latihan di KodeKloud CKA course                          │
│  ✅ Hapal imperative commands (kubectl create/apply)         │
│  ✅ Setup bookmark folder kubernetes.io/docs                  │
│  ✅ Baca soal dengan teliti — perhatikan namespace!          │
│                                                               │
│  SAAT UJIAN                                                   │
│  ✅ Baca soal lengkap sebelum mulai                          │
│  ✅ Kerjakan soal mudah dulu, skip yang sulit                │
│  ✅ Gunakan bookmark untuk skip soal                         │
│  ✅ Selalu specify namespace (-n) dengan explicit            │
│  ✅ Gunakan imperative commands untuk speed:                 │
│     kubectl create deployment                                 │
│     kubectl expose deployment                                 │
│     kubectl run                                               │
│  ✅ Untuk complex config, pakai kubectl apply -f - <<EOF     │
│  ✅ Verify jawaban: kubectl get/describe                     │
│  ✅ Jangan lupa set context kalau multi-cluster              │
│  ✅ Sisa waktu: review semua soal yang di-bookmark           │
│                                                               │
│  YANG SERING DI-TEST                                          │
│  ✅ Buat deployment + service + scale                        │
│  ✅ etcd backup/restore                                       │
│  ✅ kubeadm upgrade                                           │
│  ✅ Troubleshoot pod/node yang tidak jalan                   │
│  ✅ Setup PVC + mount ke pod                                 │
│  ✅ NetworkPolicy                                             │
│  ✅ Ingress                                                   │
│  ✅ RBAC (Role, RoleBinding, ServiceAccount)                 │
│  ✅ Taints & Tolerations                                      │
│  ✅ Resource requests/limits                                  │
│                                                               │
│  IMPERATIVE COMMANDS CHEAT SHEET                              │
│  kubectl create ns <name>                                    │
│  kubectl create deploy <name> --image=<img> --replicas=N    │
│  kubectl expose deploy <name> --port=N --target-port=N      │
│  kubectl run <name> --image=<img> --restart=Never           │
│  kubectl scale deploy <name> --replicas=N                   │
│  kubectl set image deploy/<name> <container>=<new-image>    │
│  kubectl rollout undo deploy/<name>                          │
│  kubectl taint nodes <node> <key>=<val>:<effect>            │
│  kubectl label nodes <node> <key>=<val>                     │
│  kubectl drain <node> --ignore-daemonsets                    │
│  kubectl uncordon <node>                                     │
│  kubectl config use-context <context>                        │
│  kubectl config set-context --current --namespace=<ns>      │
└──────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **Exam Curriculum:** https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka
- **Kubernetes Docs:** https://kubernetes.io/docs (boleh buka saat exam!)
- **killer.sh:** https://killer.sh/cka (simulator, 2 free session)
- **KodeKloud CKA:** https://kodekloud.com/courses/certified-kubernetes-administrator-cka
- **Killer Shell (Udemy):** CKA practice tests
- **Kubernetes the Hard Way:** https://github.com/kelseyhightower/kubernetes-the-hard-way
- **kubectl Cheat Sheet:** https://kubernetes.io/docs/reference/kubectl/cheatsheet

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
