# Kubernetes — Container Orchestration

> Dokumentasi Kubernetes lengkap: konsep, workloads, networking, storage, RBAC, Helm, monitoring, dan operasi produksi.

## Daftar Isi

- [Apa itu Kubernetes?](#apa-itu-kubernetes)
- [Arsitektur](#arsitektur-kubernetes)
- [Workloads](#workloads)
- [Networking](#networking)
- [Storage](#storage)
- [Configuration](#configuration)
- [RBAC](#rbac)
- [Helm](#helm)
- [Monitoring](#monitoring)
- [kubectl Cheat Sheet](#kubectl-cheat-sheet)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## Apa itu Kubernetes?

**Kubernetes (K8s)** adalah **open-source container orchestration platform** yang mengotomatisasi deployment, scaling, dan management aplikasi container. Dibuat oleh Google, dikelola oleh CNCF.

| Fitur | Detail |
|---|---|
| **Auto deployment** | Rolling update tanpa downtime |
| **Self-healing** | Restart failed container, reschedule pod |
| **Scaling** | HPA (Horizontal Pod Autoscaler) |
| **Load balancing** | Service discovery & traffic distribution |
| **Storage** | Persistent volume orchestration |
| **Config** | ConfigMap & Secret management |
| **Security** | RBAC, NetworkPolicy, Pod Security |
| **Multi-cloud** | AWS EKS, GCP GKE, Azure AKS, on-prem |

---

## Arsitektur Kubernetes

```
┌──────────────────────────────────────────────────────────────────────┐
│                     KUBERNETES CLUSTER                                │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │                      CONTROL PLANE                               │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │  │
│  │  │ API Server   │  │    etcd     │  │  Scheduler  │              │  │
│  │  │ (entry point)│  │ (state DB)  │  │ (pod→node)  │              │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘              │  │
│  │  ┌──────────────────────────────────┐                            │  │
│  │  │ Controller Manager                │                            │  │
│  │  │ (replica, node, endpoint ctrl)    │                            │  │
│  │  └──────────────────────────────────┘                            │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                       │
│  ┌─────────────────────────┐  ┌─────────────────────────┐            │
│  │      WORKER NODE 1       │  │      WORKER NODE 2       │            │
│  │  ┌───────────────────┐  │  │  ┌───────────────────┐  │            │
│  │  │     kubelet        │  │  │  │     kubelet        │  │            │
│  │  │  (node agent)      │  │  │  │  (node agent)      │  │            │
│  │  └───────────────────┘  │  │  └───────────────────┘  │            │
│  │  ┌───────────────────┐  │  │  ┌───────────────────┐  │            │
│  │  │   kube-proxy       │  │  │  │   kube-proxy       │  │            │
│  │  │  (network proxy)   │  │  │  │  (network proxy)   │  │            │
│  │  └───────────────────┘  │  │  └───────────────────┘  │            │
│  │  ┌───────────────────┐  │  │  ┌───────────────────┐  │            │
│  │  │  Container Runtime │  │  │  │  Container Runtime │  │            │
│  │  │  (containerd)      │  │  │  │  (containerd)      │  │            │
│  │  └───────────────────┘  │  │  └───────────────────┘  │            │
│  │  ┌──────┐ ┌──────┐     │  │  ┌──────┐ ┌──────┐     │            │
│  │  │ Pod  │ │ Pod  │     │  │  │ Pod  │ │ Pod  │     │            │
│  │  └──────┘ └──────┘     │  │  └──────┘ └──────┘     │            │
│  └─────────────────────────┘  └─────────────────────────┘            │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Workloads

### Pod

```yaml
# pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  namespace: production
  labels:
    app: my-app
    version: "2.1"
spec:
  containers:
    - name: app
      image: myapp:2.1.0
      ports:
        - containerPort: 3000
      env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: database-url
      resources:
        requests:
          cpu: "100m"
          memory: "128Mi"
        limits:
          cpu: "500m"
          memory: "512Mi"
      livenessProbe:
        httpGet:
          path: /health
          port: 3000
        initialDelaySeconds: 30
        periodSeconds: 10
      readinessProbe:
        httpGet:
          path: /ready
          port: 3000
        initialDelaySeconds: 5
        periodSeconds: 5
      volumeMounts:
        - name: config
          mountPath: /app/config
          readOnly: true
  volumes:
    - name: config
      configMap:
        name: app-config
  restartPolicy: Always
```

### Deployment

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: production
spec:
  replicas: 3
  revisionHistoryLimit: 5
  selector:
    matchLabels:
      app: my-app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: my-app
        version: "2.1"
    spec:
      serviceAccountName: my-app-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    app: my-app
                topologyKey: kubernetes.io/hostname
      containers:
        - name: app
          image: registry.example.com/myapp:2.1.0
          ports:
            - name: http
              containerPort: 3000
          env:
            - name: NODE_ENV
              value: "production"
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: database-url
          envFrom:
            - configMapRef:
                name: app-config
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
          livenessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready
              port: http
            initialDelaySeconds: 5
            periodSeconds: 5
          lifecycle:
            preStop:
              exec:
                command: ["/bin/sh", "-c", "sleep 10"]
      terminationGracePeriodSeconds: 60
```

### HPA (Horizontal Pod Autoscaler)

```yaml
# hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 3
  maxReplicas: 20
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
        - type: Percent
          value: 50
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Percent
          value: 25
          periodSeconds: 120
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
```

### StatefulSet

```yaml
# statefulset.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: production
spec:
  serviceName: postgres-headless
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgres-secrets
                  key: password
          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"
            limits:
              cpu: "1000m"
              memory: "1Gi"
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: fast-ssd
        resources:
          requests:
            storage: 50Gi
```

### Job & CronJob

```yaml
# job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migrate
spec:
  backoffLimit: 3
  ttlSecondsAfterFinished: 86400
  template:
    spec:
      restartPolicy: OnFailure
      containers:
        - name: migrate
          image: myapp:2.1.0
          command: ["npx", "prisma", "migrate", "deploy"]
          envFrom:
            - secretRef:
                name: app-secrets

---
# cronjob.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: backup-database
spec:
  schedule: "0 2 * * *"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: backup
              image: postgres:16-alpine
              command:
                - /bin/sh
                - -c
                - pg_dump $DATABASE_URL | gzip > /backup/backup-$(date +%Y%m%d).sql.gz
              envFrom:
                - secretRef:
                    name: app-secrets
```

---

## Networking

### Service

```yaml
# ClusterIP (default, internal)
apiVersion: v1
kind: Service
metadata:
  name: my-app
spec:
  type: ClusterIP
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 3000

---
# NodePort
apiVersion: v1
kind: Service
metadata:
  name: my-app-nodeport
spec:
  type: NodePort
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 3000
      nodePort: 30080

---
# Headless (untuk StatefulSet)
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
    - port: 5432
```

### Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app
  namespace: production
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "50m"
    nginx.ingress.kubernetes.io/rate-limit: "100"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - api.example.com
      secretName: api-tls
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: my-app
                port:
                  number: 80
```

### NetworkPolicy

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: my-app-netpol
spec:
  podSelector:
    matchLabels:
      app: my-app
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              purpose: ingress
        - podSelector:
            matchLabels:
              app: my-app
      ports:
        - protocol: TCP
          port: 3000
  egress:
    - to: []
      ports:
        - protocol: UDP
          port: 53
    - to:
        - namespaceSelector:
            matchLabels:
              purpose: database
      ports:
        - protocol: TCP
          port: 5432
```

---

## Storage

```yaml
# PVC
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-data
  namespace: production
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: fast-ssd
  resources:
    requests:
      storage: 50Gi

---
# StorageClass (AWS EBS)
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  iops: "3000"
  encrypted: "true"
reclaimPolicy: Retain
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

---

## Configuration

### ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: production
data:
  NODE_ENV: "production"
  PORT: "3000"
  REDIS_URL: "redis://redis:6379"
  LOG_LEVEL: "info"
  nginx.conf: |
    server {
        listen 80;
        location / {
            proxy_pass http://localhost:3000;
        }
    }
```

### Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
  namespace: production
type: Opaque
data:
  database-url: cG9zdGdyZXM6Ly91c2VyOnBhc3NAcG9zdGdyZXM6NTQzM
  api-key: c2VjcmV0LWFwaS1rZXk=

# Atau pakai stringData (tidak perlu base64)
stringData:
  database-url: "postgresql://user:pass@postgres:5432/myapp"
  api-key: "secret-api-key"

# Generate secret via CLI
# kubectl create secret generic app-secrets \
#   --from-literal=database-url='postgresql://...' \
#   --from-literal=api-key='secret' \
#   -n production

# TLS secret
# kubectl create secret tls api-tls \
#   --cert=cert.pem --key=key.pem -n production
```

---

## RBAC

```yaml
# ServiceAccount
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app-sa
  namespace: production

---
# Role (namespace-scoped)
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: production
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get"]

---
# ClusterRole (cluster-wide)
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-reader
rules:
  - apiGroups: [""]
    resources: ["nodes"]
    verbs: ["get", "list", "watch"]

---
# RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: production
subjects:
  - kind: ServiceAccount
    name: my-app-sa
    namespace: production
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io

---
# ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: read-nodes
subjects:
  - kind: ServiceAccount
    name: my-app-sa
    namespace: production
roleRef:
  kind: ClusterRole
  name: node-reader
  apiGroup: rbac.authorization.k8s.io
```

---

## Helm

```bash
# Install Helm
brew install helm          # macOS
sudo apt install helm      # Ubuntu

# Buat chart baru
helm create my-app
```

```
my-app/
├── Chart.yaml          # Chart metadata
├── values.yaml         # Default values
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── configmap.yaml
│   ├── secret.yaml
│   ├── hpa.yaml
│   ├── serviceaccount.yaml
│   ├── _helpers.tpl     # Template helpers
│   └── NOTES.txt        # Post-install notes
└── charts/              # Sub-charts
```

```yaml
# Chart.yaml
apiVersion: v2
name: my-app
description: My application Helm chart
type: application
version: 1.0.0
appVersion: "2.1.0"
dependencies:
  - name: postgresql
    version: 13.x.x
    repository: https://charts.bitnami.com/bitnami
    condition: postgresql.enabled
```

```yaml
# values.yaml
replicaCount: 3

image:
  repository: registry.example.com/myapp
  tag: "2.1.0"
  pullPolicy: Always

service:
  type: ClusterIP
  port: 80
  targetPort: 3000

ingress:
  enabled: true
  className: nginx
  hosts:
    - host: api.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: api-tls
      hosts:
        - api.example.com

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 512Mi

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 20
  targetCPUUtilization: 70

config:
  nodeEnv: production
  logLevel: info

secrets:
  databaseUrl: ""
  apiKey: ""

postgresql:
  enabled: true
  auth:
    database: myapp
    username: myapp
  primary:
    persistence:
      size: 50Gi
```

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "my-app.fullname" . }}
  labels:
    {{- include "my-app.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "my-app.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "my-app.selectorLabels" . | nindent 8 }}
    spec:
      serviceAccountName: {{ include "my-app.fullname" . }}
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: {{ .Values.service.targetPort }}
          env:
            - name: NODE_ENV
              value: {{ .Values.config.nodeEnv | quote }}
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: {{ include "my-app.fullname" . }}-secrets
                  key: database-url
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          livenessProbe:
            httpGet:
              path: /health
              port: http
          readinessProbe:
            httpGet:
              path: /ready
              port: http
```

```bash
# Helm commands
helm install my-app ./my-app -n production -f values-prod.yaml
helm upgrade my-app ./my-app -n production -f values-prod.yaml
helm rollback my-app 1 -n production
helm uninstall my-app -n production
helm list -n production
helm status my-app -n production
helm get values my-app -n production
helm template my-app ./my-app -f values-prod.yaml  # Preview rendered YAML
helm diff upgrade my-app ./my-app -f values-prod.yaml  # See changes before apply
```

---

## Monitoring

```yaml
# ServiceMonitor (Prometheus Operator)
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: my-app
  namespaceSelector:
    matchNames:
      - production
  endpoints:
    - port: http
      path: /metrics
      interval: 30s

---
# PrometheusRule (alerts)
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: my-app-alerts
  namespace: monitoring
spec:
  groups:
    - name: my-app
      rules:
        - alert: HighErrorRate
          expr: rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) > 0.05
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "High error rate on {{ $labels.service }}"
            description: "Error rate is {{ $value | humanizePercentage }}"

        - alert: PodCrashLooping
          expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "Pod {{ $labels.pod }} is crash looping"

        - alert: HighMemoryUsage
          expr: container_memory_usage_bytes / container_spec_memory_limit_bytes > 0.9
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "High memory usage on {{ $labels.pod }}"
```

---

## kubectl Cheat Sheet

```bash
# ── CLUSTER ──
kubectl cluster-info
kubectl get nodes
kubectl get nodes -o wide
kubectl describe node <node-name>
kubectl top nodes

# ── NAMESPACES ──
kubectl get namespaces
kubectl create namespace staging
kubectl config set-context --current --namespace=production

# ── PODS ──
kubectl get pods
kubectl get pods -n production
kubectl get pods -o wide
kubectl get pods --show-labels
kubectl get pods -l app=my-app
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl logs <pod-name> -f                    # Follow
kubectl logs <pod-name> --previous            # Previous container logs
kubectl logs <pod-name> -c <container-name>   # Specific container
kubectl exec -it <pod-name> -- /bin/sh
kubectl exec -it <pod-name> -c app -- psql -U postgres
kubectl cp <pod-name>:/path/to/file ./local/file
kubectl port-forward pod/<pod-name> 8080:3000
kubectl delete pod <pod-name>
kubectl delete pods -l app=my-app

# ── DEPLOYMENTS ──
kubectl get deployments
kubectl describe deployment my-app
kubectl rollout status deployment/my-app
kubectl rollout history deployment/my-app
kubectl rollout undo deployment/my-app
kubectl rollout undo deployment/my-app --to-revision=3
kubectl rollout restart deployment/my-app
kubectl scale deployment my-app --replicas=5
kubectl set image deployment/my-app app=myapp:2.2.0
kubectl edit deployment my-app

# ── SERVICES ──
kubectl get services
kubectl describe service my-app
kubectl port-forward svc/my-app 8080:80

# ── INGRESS ──
kubectl get ingress
kubectl describe ingress my-app

# ── CONFIGMAP & SECRET ──
kubectl get configmaps
kubectl get configmap app-config -o yaml
kubectl create configmap app-config --from-file=config.json
kubectl get secrets
kubectl get secret app-secrets -o jsonpath='{.data.database-url}' | base64 -d

# ── PVC ──
kubectl get pvc
kubectl get pv
kubectl describe pvc postgres-data

# ── RBAC ──
kubectl get serviceaccounts
kubectl get roles
kubectl get rolebindings
kubectl get clusterroles
kubectl get clusterrolebindings
kubectl auth can-i create pods --as=system:serviceaccount:production:my-app-sa

# ── HPA ──
kubectl get hpa
kubectl describe hpa my-app

# ── EVENTS ──
kubectl get events --sort-by='.lastTimestamp'
kubectl get events --field-selector type=Warning

# ── APPLY & DELETE ──
kubectl apply -f deployment.yaml
kubectl apply -f .
kubectl apply -f https://raw.githubusercontent.com/...
kubectl delete -f deployment.yaml
kubectl delete -f .

# ── DEBUG ──
kubectl debug node/<node-name> -it --image=busybox
kubectl debug pod/<pod-name> -it --image=nicolaka/netshoot --target=app
kubectl top pods
kubectl top pods -n production --sort-by=cpu
kubectl api-resources
kubectl explain pod.spec.containers.resources

# ── CONTEXT ──
kubectl config get-contexts
kubectl config use-context production
kubectl config current-context
kubectl config set-context --current --namespace=production
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────┐
│                KUBERNETES BEST PRACTICES                      │
│                                                               │
│  RESOURCES                                                    │
│  ✅ Selalu set requests & limits                             │
│  ✅ Pakai HPA untuk auto-scaling                             │
│  ✅ Liveness + Readiness + Startup probes                    │
│  ✅ terminationGracePeriod untuk graceful shutdown           │
│                                                               │
│  SECURITY                                                     │
│  ✅ runAsNonRoot: true                                       │
│  ✅ readOnlyRootFilesystem: true                             │
│  ✅ drop ALL capabilities, add only needed                   │
│  ✅ NetworkPolicy untuk setiap namespace                     │
│  ✅ RBAC — least privilege principle                         │
│  ✅ Secret encryption at rest                                │
│  ✅ ImagePullPolicy: Always untuk production                 │
│  ✅ Scan images dengan Trivy                                 │
│                                                               │
│  RELIABILITY                                                  │
│  ✅ minReplicas >= 3 untuk production                        │
│  ✅ PodDisBudget untuk availability                          │
│  ✅ Anti-affinity untuk sebarkan pod ke node berbeda         │
│  ✅ Topology spread constraints untuk multi-zone             │
│  ✅ ResourceQuota per namespace                              │
│  ✅ LimitRange untuk default resource limits                 │
│                                                               │
│  NETWORKING                                                   │
│  ✅ Ingress untuk HTTP/HTTPS (bukan NodePort)                │
│  ✅ cert-manager untuk auto SSL                              │
│  ✅ Rate limiting di ingress                                 │
│  ✅ Internal services pakai ClusterIP                        │
│                                                               │
│  STORAGE                                                      │
│  ✅ StatefulSet + PVC untuk database                         │
│  ✅ Retain policy untuk data penting                         │
│  ✅ Backup PVC secara berkala                                │
│  ✅ StorageClass sesuai kebutuhan (SSD vs HDD)               │
│                                                               │
│  OPERATIONS                                                   │
│  ✅ Helm untuk package management                            │
│  ✅ GitOps (ArgoCD/Flux) untuk deployment                    │
│  ✅ Prometheus + Grafana untuk monitoring                    │
│  ✅ Centralized logging (ELK/Loki)                           │
│  ✅ Namespace per environment (dev/staging/prod)             │
└──────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **Kubernetes Docs:** https://kubernetes.io/docs
- **kubectl Reference:** https://kubernetes.io/docs/reference/kubectl
- **Helm Docs:** https://helm.sh/docs
- **CNCF Landscape:** https://landscape.cncf.io
- **Kubernetes the Hard Way:** https://github.com/kelseyhightower/kubernetes-the-hard-way
- **Lens IDE:** https://k8slens.dev — Kubernetes IDE
- **k9s:** https://k9scli.io — Terminal UI for Kubernetes

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
