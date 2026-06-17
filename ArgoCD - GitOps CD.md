# ArgoCD — GitOps Continuous Delivery

> Dokumentasi ArgoCD lengkap: instalasi, configuration, sync policies, multi-cluster, dan best practices.

## Daftar Isi
- [Apa itu ArgoCD?](#apa-itu-argocd)
- [Konsep GitOps](#konsep-gitops)
- [Arsitektur](#arsitektur)
- [Instalasi](#instalasi)
- [Application](#application)
- [Sync Policies](#sync-policies)
- [Multi-Cluster](#multi-cluster)
- [RBAC](#rbac)
- [Notifications](#notifications)
- [ArgoCD CLI](#argocd-cli)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## Apa itu ArgoCD?

**ArgoCD** adalah **declarative, GitOps continuous delivery tool** untuk Kubernetes. Ia memantau Git repository dan secara otomatis mengapply perubahan ke cluster.

```
┌──────────────────────────────────────────────────────────────┐
│                      ARGOCD                                   │
│                                                               │
│  ✅ Declarative — definisin manifest di Git                  │
│  ✅ Continuous — auto-sync dari Git ke cluster               │
│  ✅ Auto-healing — detect drift & auto-correct              │
│  ✅ Multi-cluster — manage banyak cluster dari 1 UI         │
│  ✅ RBAC — role-based access control                         │
│  ✅ SSO — OIDC, LDAP, SAML integration                      │
│  ✅ Web UI — visual dashboard untuk semua apps               │
│  ✅ Rollback — revert ke previous Git commit                 │
│  ✅ Diff — lihat perubahan sebelum sync                      │
│                                                               │
│  FLOW:                                                        │
│  Developer → Push ke Git → ArgoCD detect → Sync ke K8s      │
└──────────────────────────────────────────────────────────────┘
```

### ArgoCD vs Flux CD

| Aspek | ArgoCD | Flux CD |
|---|---|---|
| **UI** | Rich web UI | CLI-first (optional UI) |
| **Multi-cluster** | Built-in, excellent | Built-in |
| **Learning curve** | Low (UI helps) | Medium |
| **Enterprise** | More features | Simpler |
| **Community** | Larger | Growing |
| **Best for** | Teams wanting UI + GitOps | CLI-first, lightweight |

---

## Konsep GitOps

```
┌──────────────────────────────────────────────────────────────────┐
│                       GITOPS FLOW                                 │
│                                                                   │
│  ┌──────────┐    Push     ┌──────────┐    Watch    ┌──────────┐  │
│  │ Developer │───────────▶│ Git Repo │───────────▶│ ArgoCD   │  │
│  └──────────┘            └──────────┘            └────┬─────┘  │
│                                                        │         │
│                                                        │ sync    │
│                                                        ▼         │
│                                                 ┌──────────┐    │
│                                                 │Kubernetes │    │
│                                                 │  Cluster  │    │
│                                                 └──────────┘    │
│                                                                   │
│  Git = Single Source of Truth                                    │
│  ArgoCD = Ensures cluster state matches Git                      │
│  Drift Detection = ArgoCD auto-correct kalau ada perubahan      │
│                                                                   │
│  PRINSIP:                                                         │
│  1. Declarative — state di-definisikan di Git                   │
│  2. Versioned — Git history = deployment history                │
│  3. Automated — ArgoCD auto-sync                                 │
│  4. Continuous — selalu monitor Git & cluster                   │
└──────────────────────────────────────────────────────────────────┘
```

---

## Arsitektur

```
┌──────────────────────────────────────────────────────────────────┐
│                    ARGOCD ARCHITECTURE                            │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                   ArgoCD Server (Namespace: argocd)        │  │
│  │                                                            │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │  │
│  │  │ API Server    │  │ Repo Server  │  │ Application  │     │  │
│  │  │              │  │              │  │ Controller   │     │  │
│  │  │ - REST/gRPC  │  │ - Git clone  │  │ - Watch apps │     │  │
│  │  │ - Web UI     │  │ - Helm/Kustomize│ - Sync watch │     │  │
│  │  │ - SSO        │  │ - Manifest   │  │ - Health     │     │  │
│  │  │              │  │   generation │  │   check      │     │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘     │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                    External Components                       │  │
│  │                                                            │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐                 │  │
│  │  │Git Repo  │  │Kubernetes│  │ Dex SSO  │                 │  │
│  │  │(source)  │  │ Cluster  │  │(optional)│                 │  │
│  │  └──────────┘  └──────────┘  └──────────┘                 │  │
│  └────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

### Components

| Component | Fungsi |
|---|---|
| **API Server** | REST API, Web UI, authentication |
| **Repo Server** | Clone Git repo, generate manifests (Helm/Kustomize) |
| **Application Controller** | Monitor apps, sync state, health check |
| **Dex** | SSO connector (OIDC, LDAP, GitHub, GitLab) |

---

## Instalasi

```bash
# ── STANDARD INSTALL ──
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for ready
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=argocd-server -n argocd --timeout=300s

# Verify
kubectl get pods -n argocd
kubectl get svc -n argocd

# ── GET INITIAL ADMIN PASSWORD ──
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 -d
# Atau ubah password admin
argocd admin initial-password -n argocd

# ── ACCESS UI ──
# Port forward
kubectl port-forward svc/argocd-server -n argocd 8080:443
# Buka: https://localhost:8080

# Atau expose via Ingress
kubectl apply -f - <<EOF
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: argocd-server
  namespace: argocd
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/ssl-passthrough: "true"
    nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
spec:
  ingressClassName: nginx
  tls:
    - hosts: [argocd.example.com]
      secretName: argocd-tls
  rules:
    - host: argocd.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: argocd-server
                port: { number: 443 }
EOF

# ── INSTALL ARGOCD CLI ──
# macOS
brew install argocd

# Linux
curl -sSL -o /usr/local/bin/argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
chmod +x /usr/local/bin/argocd

# Login
argocd login argocd.example.com --username admin --password <password> --insecure
```

---

## Application

### Membuat Application (CLI)

```bash
# ── FROM GIT REPO ──
argocd app create my-app \
    --repo https://github.com/my-org/my-repo.git \
    --path k8s/overlays/production \
    --dest-server https://kubernetes.default.svc \
    --dest-namespace production \
    --sync-policy auto \
    --auto-prune \
    --self-heal

# ── FROM HELM CHART ──
argocd app create nginx \
    --repo https://charts.bitnami.com/bitnami \
    --helm-chart nginx \
    --helm-set service.type=ClusterIP \
    --dest-server https://kubernetes.default.svc \
    --dest-namespace default

# ── FROM HELM VALUES FILE ──
argocd app create my-app \
    --repo https://github.com/my-org/charts.git \
    --helm-chart my-chart \
    --helm-set-file values=values/production.yaml \
    --dest-server https://kubernetes.default.svc

# ── FROM KUSTOMIZE ──
argocd app create my-app \
    --repo https://github.com/my-org/my-repo.git \
    --path k8s/overlays/production \
    --dest-server https://kubernetes.default.svc \
    --dest-namespace production

# ── FROM DIRECTORY ──
argocd app create my-app \
    --repo https://github.com/my-org/my-repo.git \
    --path manifests \
    --dest-server https://kubernetes.default.svc \
    --dest-namespace default

# ── SYNC MANUAL ──
argocd app sync my-app
argocd app sync my-app --force          # Force sync
argocd app sync my-app --dry-run        # Preview changes

# ── VIEW STATUS ──
argocd app get my-app
argocd app list
argocd app history my-app

# ── ROLLBACK ──
argocd app rollback my-app 0           # Rollback ke revision 0 (previous)

# ── DELETE ──
argocd app delete my-app --yes
```

### Membuat Application (YAML Manifest)

```yaml
# application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io    # Cascade delete
spec:
  project: production

  source:
    repoURL: https://github.com/my-org/my-repo.git
    targetRevision: main          # Branch, tag, atau commit hash
    path: k8s/overlays/production

    # Atau Helm
    # helm:
    #   valueFiles:
    #     - values-production.yaml
    #   parameters:
    #     - name: image.tag
    #       value: "2.1.0"

  destination:
    server: https://kubernetes.default.svc
    namespace: production

  syncPolicy:
    automated:
      prune: true                   # Hapus resources yang tidak ada di Git
      selfHeal: true                # Auto-correct drift
      allowEmpty: false
    syncOptions:
      - CreateNamespace=true
      - PrunePropagationPolicy=foreground
      - PruneLast=true
      - ServerSideApply=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

### App of Apps Pattern

```yaml
# root-application.yaml → manage semua applications
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/my-org/infra.git
    targetRevision: main
    path: apps                      # Folder berisi Application manifests
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

```yaml
# apps/frontend-application.yaml (dibuat oleh root-app)
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: frontend
  namespace: argocd
spec:
  project: production
  source:
    repoURL: https://github.com/my-org/frontend.git
    targetRevision: main
    path: k8s/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true

---
# apps/backend-application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: backend
  namespace: argocd
spec:
  project: production
  source:
    repoURL: https://github.com/my-org/backend.git
    targetRevision: main
    path: k8s/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### ApplicationSet (Multi-Cluster / Multi-Env)

```yaml
# applicationset.yaml — generate applications secara dinamis
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: my-app
  namespace: argocd
spec:
  generators:
    # ── GENERATOR: LIST ──
    - list:
        elements:
          - cluster: staging
            url: https://staging-cluster:6443
            branch: develop
          - cluster: production
            url: https://production-cluster:6443
            branch: main

    # ── GENERATOR: GIT (auto-discover folders) ──
    # - git:
    #     repoURL: https://github.com/my-org/services.git
    #     revision: main
    #     directories:
    #       - path: services/*

    # ── GENERATOR: CLUSTER (auto-discover registered clusters) ──
    # - clusters:
    #     selector:
    #       matchLabels:
    #         environment: production

  template:
    metadata:
      name: "my-app-{{cluster}}"
    spec:
      project: default
      source:
        repoURL: https://github.com/my-org/my-app.git
        targetRevision: "{{branch}}"
        path: k8s/overlays/{{cluster}}
      destination:
        server: "{{url}}"
        namespace: default
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
          - CreateNamespace=true
```

---

## Sync Policies

```yaml
# ── SYNC OPTIONS ──
syncOptions:
  - CreateNamespace=true              # Auto-create namespace
  - PrunePropagationPolicy=foreground # Delete dependents first
  - PruneLast=true                     # Delete resources last
  - ServerSideApply=true               # Use server-side apply
  - RespectIgnoreDifferences=true      # Respect ignore diff config
  - ApplyOutOfSyncOnly=true            # Only sync out-of-sync resources

# ── IGNORE DIFFERENCES ──
# Ignore fields yang di-set oleh K8s (misalnya HPA scaled replicas)
spec:
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas              # Ignore replica count (HPA manages this)
    - group: ""
      kind: Secret
      jsonPointers:
        - /data/tls.crt              # Ignore cert rotation

# ── SYNC WAVES ──
# Control order of resource creation
# metadata.annotations.argocd.argoproj.io/sync-wave: "-1"  → Run first (CRDs)
# metadata.annotations.argocd.argoproj.io/sync-wave: "0"   → Default
# metadata.annotations.argocd.argoproj.io/sync-wave: "1"   → Run after
# metadata.annotations.argocd.argoproj.io/sync-wave: "2"   → Run last

# ── HOOKS ──
# PreSync: run before sync (e.g., database migration)
# PostSync: run after sync (e.g., smoke test)
# SyncFail: run on sync failure
# Skip: skip resource

# Example: PreSync hook for DB migration
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migrate
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: myapp:2.1.0
          command: ["npx", "prisma", "migrate", "deploy"]
```

---

## Multi-Cluster

```bash
# ── REGISTER CLUSTER ──
# Get kubeconfig dari target cluster
kubectl config use-context target-cluster

# Register ke ArgoCD
argocd cluster add target-cluster --name production-cluster

# Verify
argocd cluster list

# ── CREATE APP UNTUK REMOTE CLUSTER ──
argocd app create my-app-prod \
    --repo https://github.com/my-org/my-repo.git \
    --path k8s/overlays/production \
    --dest-server https://production-cluster:6443 \
    --dest-namespace production \
    --sync-policy auto

# ── CLUSTER SECRET (manual registration) ──
kubectl create secret generic my-cluster-secret \
    -n argocd \
    --from-literal=name=production \
    --from-literal.server=https://prod-cluster:6443 \
    --from-literal.config='{
        "bearerToken": "eyJ...",
        "tlsClientConfig": {
            "caData": "LS0t...",
            "certData": "LS0t...",
            "keyData": "LS0t..."
        }
    }'

# Label untuk ApplicationSet cluster generator
kubectl label secret my-cluster-secret -n argocd \
    argocd.argoproj.io/secret-type=cluster \
    environment=production
```

---

## RBAC

```yaml
# ── PROJECT — isolate applications ──
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: production
  namespace: argocd
spec:
  description: Production applications

  # Allowed source repos
  sourceRepos:
    - https://github.com/my-org/*
    - https://charts.bitnami.com/bitnami

  # Allowed destination clusters & namespaces
  destinations:
    - server: https://production-cluster:6443
      namespace: production
    - server: https://production-cluster:6443
      namespace: staging

  # Allowed resource kinds
  clusterResourceWhitelist:
    - group: ""
      kind: Namespace
    - group: networking.k8s.io
      kind: Ingress

  namespaceResourceWhitelist:
    - group: apps
      kind: Deployment
    - group: ""
      kind: Service
    - group: ""
      kind: ConfigMap

  # Sync windows (only allow sync during business hours)
  syncWindows:
    - kind: allow
      schedule: "0 8 * * 1-5"       # 8 AM weekdays
      duration: 10h
      applications:
        - "*-production"
    - kind: deny
      schedule: "0 0 * * 0"         # All day Sunday
      duration: 24h
      applications:
        - "*-production"

  # Roles within project
  roles:
    - name: developer
      description: Developer can sync but not delete
      policies:
        - p, proj:production:developer, applications, sync, production/*, allow
        - p, proj:production:developer, applications, get, production/*, allow
      groups:
        - my-org-developers

    - name: admin
      description: Full access
      policies:
        - p, proj:production:admin, applications, *, production/*, allow
      groups:
        - my-org-sre
```

```yaml
# ── CASBIN POLICY (argocd-rbac-cm ConfigMap) ──
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-rbac-cm
  namespace: argocd
data:
  policy.csv: |
    # Admin
    g, my-org:admins, role:admin

    # SRE team — full access
    g, my-org:sre, role:admin

    # Developer — read-only by default
    g, my-org:developers, role:readonly

    # Custom role: can sync but not delete
    p, role:syncer, applications, sync, */*, allow
    p, role:syncer, applications, get, */*, allow
    p, role:syncer, applications, action/*, */*, allow

    g, my-org:junior-devs, role:syncer

  policy.default: role:readonly
  scopes: "[groups, email]"
```

---

## Notifications

```yaml
# ── TRIGGER & TEMPLATE ──
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-notifications-cm
  namespace: argocd
data:
  trigger.on-sync-status-unknown: |
    - description: Application status is Unknown
      send:
        - slack-notification
      when: app.status.sync.status == 'Unknown'

  trigger.on-sync-failed: |
    - description: Application sync has failed
      send:
        - slack-notification
        - email-notification
      when: app.status.sync.status == 'Synced' and app.status.operationState.phase in ['Error', 'Failed']

  trigger.on-health-degraded: |
    - description: Application has degraded health
      send:
        - slack-notification
      when: app.status.health.status == 'Degraded'

  trigger.on-deployed: |
    - description: Application has been synced
      send:
        - slack-notification
      when: app.status.operationState.phase == 'Succeeded' and app.status.health.status == 'Healthy'

  template.slack-notification: |
    message: |
      Application {{.app.metadata.name}} sync {{.app.status.sync.status}}.
      {{if eq .app.status.operationState.phase "Succeeded"}}✅{{else}}❌{{end}}
      Health: {{.app.status.health.status}}

  service.slack: |
    token: $slack-token
    channel: deployments

  service.email: |
    host: smtp.gmail.com
    port: 587
    from: argocd@example.com
    username: $email-username
    password: $email-password
```

---

## ArgoCD CLI

```bash
# ── AUTH ──
argocd login argocd.example.com --username admin --password <pass>
argocd login argocd.example.com --sso
argocd account list
argocd account get-user-info

# ── APPLICATION MANAGEMENT ──
argocd app list                                    # List all apps
argocd app get my-app                              # App details
argocd app create my-app --repo URL --path PATH    # Create app
argocd app delete my-app                           # Delete app

# ── SYNC ──
argocd app sync my-app                             # Sync
argocd app sync my-app --force                     # Force sync
argocd app sync my-app --dry-run                   # Preview
argocd app sync my-app --local ./manifests         # Sync from local
argocd app sync my-app --resource 'apps:Deployment:my-app'  # Sync specific resource

# ── ROLLBACK ──
argocd app history my-app                          # View history
argocd app rollback my-app 0                       # Rollback to previous

# ── HEALTH & STATUS ──
argocd app wait my-app --health                    # Wait for healthy
argocd app wait my-app --operation                 # Wait for sync
argocd app diff my-app                             # Show diff
argocd app manifests my-app                        # Show generated manifests

# ── CLUSTER ──
argocd cluster list                                # List clusters
argocd cluster add <context>                       # Add cluster
argocd cluster rm <context>                        # Remove cluster

# ── REPO ──
argocd repo list                                   # List repos
argocd repo add https://github.com/my-org/repo.git --username user --password pass
argocd repo add https://github.com/my-org/repo.git --ssh-private-key-path ~/.ssh/id_rsa

# ── PROJECT ──
argocd proj list                                   # List projects
argocd proj create production                      # Create project
argocd proj get production                         # Project details
argocd proj delete production                      # Delete project

# ── SETTINGS ──
argocd settings resource-overrides list            # List resource overrides
argocd settings resource-overrides ignore-differences ./deployment.yaml

# ── ACCOUNT ──
argocd account update-password                     # Change password
argocd account generate-token --account developer  # Generate API token

# ── CERTIFICATES ──
argocd cert list                                   # List certs
argocd cert add-tls --cert-file cert.pem --key-file key.pem github.com

# ── GPG KEYS ──
argocd gpg list                                    # List GPG keys
argocd gpg add --from key.gpg                      # Add GPG key
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────────┐
│                    ARGOCD BEST PRACTICES                          │
│                                                                   │
│  REPOSITORY STRUCTURE                                             │
│  ✅ Separate app code dari K8s manifests                        │
│     repo-app/  → application source code                        │
│     repo-infra/ → K8s manifests (ArgoCD watches this)           │
│                                                                   │
│  ✅ Atau mono-repo dengan clear separation:                     │
│     /apps/frontend/k8s/                                          │
│     /apps/backend/k8s/                                           │
│     /infrastructure/                                             │
│                                                                   │
│  APPLICATION DESIGN                                               │
│  ✅ 1 ArgoCD Application = 1 deployable unit                   │
│  ✅ Use App of Apps untuk bootstrap                             │
│  ✅ Use ApplicationSet untuk multi-cluster/multi-env            │
│  ✅ Set finalizers untuk cascade delete                         │
│                                                                   │
│  SYNC POLICY                                                      │
│  ✅ auto + selfHeal untuk production                             │
│  ✅ prune: true untuk cleanup orphaned resources                 │
│  ✅ manual sync untuk critical services (payment, auth)         │
│  ✅ sync windows untuk restrict deployment time                 │
│                                                                   │
│  SECURITY                                                         │
│  ✅ RBAC — least privilege principle                            │
│  ✅ Projects untuk isolate teams/environments                   │
│  ✅ SSO integration (GitHub, GitLab, OIDC)                      │
│  ✅ Disable admin account setelah setup SSO                     │
│  ✅ Use project-scoped tokens, not admin token                  │
│                                                                   │
│  DRIFT DETECTION                                                  │
│  ✅ selfHeal: true untuk auto-correct drift                     │
│  ✅ ignoreDifferences untuk fields managed by K8s (HPA, etc)    │
│  ✅ Regular audit: argocd app diff                              │
│                                                                   │
│  SECRETS MANAGEMENT                                               │
│  ❌ Jangan store secrets di Git (plain text)                    │
│  ✅ Use Sealed Secrets, External Secrets, atau Vault           │
│  ✅ ArgoCD Vault Plugin untuk inject secrets                    │
│                                                                   │
│  MONITORING                                                       │
│  ✅ Monitor ArgoCD sendiri (meta-monitoring)                    │
│  ✅ Alert on sync failures                                       │
│  ✅ Track sync duration                                          │
│  ✅ Monitor repo server disk usage                               │
│                                                                   │
│  UPGRADE                                                          │
│  ✅ Test ArgoCD upgrade di staging dulu                         │
│  ✅ Backup ArgoCD resources sebelum upgrade                     │
│  ✅ Follow upgrade path (jangan skip major versions)            │
└──────────────────────────────────────────────────────────────────┘
```

### Secrets Management

```yaml
# ── OPTION 1: Sealed Secrets ──
# Install sealed-secrets controller
kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.24.5/controller.yaml

# Encrypt secret
kubeseal --format=yaml --cert=pub-cert.pem < secret.yaml > sealed-secret.yaml

# Apply sealed secret (ArgoCD akan apply ke cluster)
# kubectl apply -f sealed-secret.yaml

---
# ── OPTION 2: External Secrets Operator ──
# Sync dari AWS Secrets Manager / GCP Secret Manager / Vault
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: app-secrets
  namespace: production
spec:
  refreshInterval: 1h
  secretStoreRef:
    kind: ClusterSecretStore
    name: aws-secrets-manager
  target:
    name: app-secrets
    creationPolicy: Owner
  data:
    - secretKey: database-url
      remoteRef:
        key: production/myapp/database
        property: url
    - secretKey: api-key
      remoteRef:
        key: production/myapp/api
        property: key

---
# ── OPTION 3: ArgoCD Vault Plugin ──
# argocd-cm ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
data:
  configManagementPlugins: |
    - name: argocd-vault-plugin
      generate:
        command: ["argocd-vault-plugin"]
        args: ["generate", "./"]
```

```yaml
# Menggunakan Vault plugin di Application
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  source:
    repoURL: https://github.com/my-org/my-repo.git
    path: k8s
    plugin:
      name: argocd-vault-plugin
```

---

## Referensi

- **ArgoCD Docs:** https://argo-cd.readthedocs.io
- **ArgoCD GitHub:** https://github.com/argoproj/argo-cd
- **ArgoCD Best Practices:** https://argo-cd.readthedocs.io/en/stable/user-guide/best_practices
- **ApplicationSet:** https://argo-cd.readthedocs.io/en/stable/user-guide/application-set
- **Sealed Secrets:** https://github.com/bitnami-labs/sealed-secrets
- **External Secrets:** https://external-secrets.io

---

*Dibuat: 2026-06-16*
