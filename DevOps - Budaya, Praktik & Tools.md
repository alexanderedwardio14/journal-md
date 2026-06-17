# DevOps — Budaya, Praktik & Tools

> Dokumentasi lengkap tentang DevOps: filosofi, praktik, toolchain, dan implementasi di dunia nyata.

## Daftar Isi

- [Apa itu DevOps?](#apa-itu-devops)
- [Sejarah & Evolusi](#sejarah--evolusi)
- [Filosofi DevOps](#filosofi-devops)
  - [The Three Ways](#the-three-ways)
  - [CALMS Framework](#calms-framework)
- [Prinsip-Prinsip Utama](#prinsip-prinsip-utama)
- [CI/CD](#cicd)
  - [Continuous Integration](#continuous-integration)
  - [Continuous Delivery](#continuous-delivery)
  - [Continuous Deployment](#continuous-deployment)
- [Infrastructure as Code (IaC)](#infrastructure-as-code-iac)
- [Monitoring & Observability](#monitoring--observability)
- [Containerization & Orchestration](#containerization--orchestration)
- [DevSecOps](#devsecops)
- [GitOps](#gitops)
- [Site Reliability Engineering (SRE)](#site-reliability-engineering-sre)
- [DevOps Toolchain](#devops-toolchain)
  - [Plan](#plan)
  - [Code](#code)
  - [Build](#build)
  - [Test](#test)
  - [Release](#release)
  - [Deploy](#deploy)
  - [Operate](#operate)
  - [Monitor](#monitor)
- [Cloud Platforms](#cloud-platforms)
- [DevOps Metrics (DORA)](#devops-metrics-dora)
- [Jalur Belajar DevOps](#jalur-belajar-devops)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## Apa itu DevOps?

**DevOps** adalah gabungan dari **Dev**elopment dan **Ope**rations — sebuah **budaya, filosofi, dan set of praktik** yang menggabungkan software development dan IT operations untuk memperpendek sistem development lifecycle sambil delivering features, fixes, dan updates secara frequent dan reliable.

> Bukan tools. Bukan job title. **Budaya.**

### Masalah yang DevOps Selesaikan

```
TRADITIONAL SILO:

  Dev Team                          Ops Team
  ┌─────────────┐                  ┌─────────────────┐
  │ "Bikin fitur │    THROW OVER   │ "Deploy & jaga  │
  │  sebanyak2"  │ ──────────────▶ │  biar gak down" │
  └─────────────┘    THE WALL      └─────────────────┘
                                            │
                                     "Salah DEV!"
                                     "Blame game!"

DEVOPS:

  ┌─────────────────────────────────────────┐
  │           SHARED RESPONSIBILITY          │
  │                                          │
  │  Dev + Ops + Security = One Team         │
  │  "We build it, we run it, we fix it"    │
  └─────────────────────────────────────────┘
```

### Definisi dari Para Ahli

| Sumber | Definisi |
|---|---|
| **AWS** | "Kombinasi budaya, praktik, dan tools yang meningkatkan kemampuan organisasi untuk deliver aplikasi dan layanan dengan kecepatan tinggi" |
| **Microsoft** | "Union of people, process, and technology to continuously deliver value to customers" |
| **Atlassian** | "A set of practices that combines software development and IT operations to shorten the systems development lifecycle while delivering features frequently" |
| **Kim, Humble, et al. (The Phoenix Project)** | "Enabling fast flow of work from Development to Operations and the rest of the IT value stream" |

---

## Sejarah & Evolusi

```
Timeline DevOps
─────────────────────────────────────────────────────────────▶

2007-2008   Agile Manifesto matures
            │ "What about Operations?"
            ▼
2008         Patrick Debois coins "DevOps"
            Agile Conference, Toronto
            │
            ▼
2009         John Allspaw & Paul Hammond
            "10+ Deploys Per Day" talk at Velocity Conf
            │ "Dev and Ops Cooperation"
            ▼
2009         Patrick Debois creates first "DevOpsDays" in Ghent
            │
            ▼
2010-2012    DevOps movement gains momentum
            │ Tools: Puppet, Chef, Vagrant, Jenkins
            │ Culture: Blameless postmortems
            ▼
2013         "The Phoenix Project" published
            │ Gene Kim, Kevin Behr, George Spafford
            │ DevOps becomes mainstream
            ▼
2014-2015    Docker revolution begins
            │ Containers change everything
            │ "Build once, run anywhere"
            ▼
2016-2017    Kubernetes dominates orchestration
            │ Cloud-native era begins
            │ Terraform + Ansible + Docker + K8s = DevOps stack
            ▼
2018-2019    DevSecOps emerges
            │ Security shifts left
            │ "Security is everyone's responsibility"
            ▼
2020-2022    GitOps & Platform Engineering
            │ ArgoCD, Flux
            │ Internal Developer Platforms (IDP)
            ▼
2023-2026    AI-assisted DevOps
            │ AI-powered CI/CD, auto-remediation
            │ LLMs for incident response & infrastructure
```

---

## Filosofi DevOps

### The Three Ways

Dari buku **The Phoenix Project**, ada tiga prinsip fundamental:

```
                    THE FIRST WAY
                    Systems Thinking
            ┌───────────────────────────┐
            │ Flow of work:             │
            │ Dev ──▶ Ops ──▶ Customer  │
            │                           │
            │ Optimize the WHOLE system,│
            │ not individual silos      │
            └─────────────┬─────────────┘
                          │
                          ▼
                    THE SECOND WAY
                   Amplify Feedback
            ┌───────────────────────────┐
            │ Fast feedback at all      │
            │ stages:                   │
            │ Ops ◀── Dev ◀── Customer  │
            │                           │
            │ Catch problems early      │
            └─────────────┬─────────────┘
                          │
                          ▼
                    THE THIRD WAY
              Culture of Continual Learning
            ┌───────────────────────────┐
            │ - Experiment & risk-taking│
            │ - Repetition builds mastery│
            │ - Blameless postmortems   │
            │ - Learn from failures     │
            └───────────────────────────┘
```

### CALMS Framework

**CALMS** adalah framework untuk menilai kematangan DevOps organisasi:

| Pilar | Keterangan | Key Actions |
|---|---|---|
| **C**ulture | Budaya kolaborasi, bukan silo | Shared ownership, blameless retros |
| **A**utomation | Otomasi semua yang repetitive | CI/CD, IaC, auto-scaling |
| **L**ean | Eliminasi waste, flow-based | Value stream mapping, small batches |
| **M**easurement | Ukur semua yang penting | DORA metrics, SLIs/SLOs |
| **S**haring | Share knowledge & tools | Open communication, internal wikis |

---

## Prinsip-Prinsip Utama

### 1. Shift Left
"Pindahkan aktivitas ke kiri dalam development lifecycle" —artinya, lakukan lebih awal:
- **Testing** sejak awal development, bukan di akhir
- **Security** dari design phase, bukan sebelum release
- **Operations** planning sejak requirement gathering

```
Traditional:  Dev ──────────────▶ Test ──────────────▶ Deploy ──▶ Ops
              ─────────────────────────────────────────────────────▶

Shift Left:   Dev+Test+Sec ──▶ Dev+Test+Sec ──▶ Dev+Test+Sec ──▶ Ops
              ─────────────────────────────────────────────────────▶
```

### 2. Immutable Infrastructure
Jangan patch/update server yang udah ada. **Replace** dengan yang baru.

```
Mutable Bad:     Server ──▶ patch ──▶ patch ──▶ patch = 💀 "snowflake"

Immutable Good:  Server v1 ──▶ replace ──▶ Server v2 ──▶ replace ──▶ Server v3
                            (consistent, repeatable)
```

### 3. Everything as Code
- Infrastructure as Code (Terraform, Pulumi)
- Configuration as Code (Ansible)
- Policy as Code (OPA, Sentinel)
- CI/CD Pipeline as Code (GitHub Actions, GitLab CI)
- Security as Code (SAST/DAST di pipeline)

### 4. Fail Fast, Learn Fast
- Fail di staging, bukan production
- Feature flags untuk gradual rollout
- Automated rollback kalau ada masalah

### 5. Observability over Monitoring
Monitoring tau **what** break. Observability tau **why** it broke.

---

## CI/CD

### Continuous Integration (CI)

Praktik **merge code ke shared branch secara frequent** (beberapa kali sehari), setiap merge otomatis di-build dan di-test.

```
Developer A ──┐
              ├──▶ Git Merge ──▶ Automated Build ──▶ Automated Tests ──▶ Pass/Fail
Developer B ──┘                    │                        │
                            ┌──────▼──────┐          ┌──────▼──────┐
                            │ Build Image  │          │ Unit Tests  │
                            │ Install Deps │          │ Int. Tests  │
                            │ Lint Check   │          │ Security Scan│
                            └─────────────┘          └─────────────┘
```

**Key practices:**
- Commit minimal, frequent
- Automated test suite
- Fast feedback (<10 menit)
- Fix broken builds immediately

### Continuous Delivery (CD)

Extends CI — setiap perubahan yang lolos CI **siap untuk deploy ke production** kapan aja (manual approval).

```
Code ──▶ Build ──▶ Test ──▶ Staging ──▶ [Manual Approval] ──▶ Production
                                            │
                                     Tim klik "deploy"
                                     kalau udah yakin
```

### Continuous Deployment

Next level — setiap perubahan yang lolos **auto-deploy ke production** tanpa manual intervention.

```
Code ──▶ Build ──▶ Test ──▶ Staging ──▶ Production (auto)
                                            │
                                     Zero touch deployment
```

### Perbandingan

```
CI         : Code ──▶ Build + Test
CI/CD (Del): Code ──▶ Build + Test ──▶ Staging ──▶ [Approval] ──▶ Prod
CI/CD (Dep): Code ──▶ Build + Test ──▶ Staging ──▶ Prod (auto)
```

### Deployment Strategies

| Strategy | Deskripsi | Risk | Downtime |
|---|---|---|---|
| **Blue/Green** | Duatu environment identik, switch traffic | Rendah | Zero |
| **Canary** | Deploy ke kecil user dulu, gradually increase | Rendah | Zero |
| **Rolling** | Replace instance satu per satu | Medium | Near-zero |
| **Recreate** | Stop semua, deploy baru | Tinggi | Yes |
| **A/B Testing** | Split traffic untuk test fitur | Rendah | Zero |

### Contoh Pipeline (GitHub Actions)

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # Stage 1: Lint & Test
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm test -- --coverage
      - uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/

  # Stage 2: Security Scan
  security:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v4
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: fs
          format: sarif
          output: trivy-results.sarif

  # Stage 3: Build & Push
  build:
    runs-on: ubuntu-latest
    needs: [test, security]
    if: github.ref == 'refs/heads/main'
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v5
        with:
          push: true
          tags: |
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}

  # Stage 4: Deploy
  deploy:
    runs-on: ubuntu-latest
    needs: build
    if: github.ref == 'refs/heads/main'
    environment: production
    steps:
      - name: Deploy to production
        run: |
          kubectl set image deployment/web \
            web=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
```

---

## Infrastructure as Code (IaC)

Simpelnya: **kelola infrastructure lewat code, bukti di console.**

### Pendekatan IaC

```
Imperative (How):                  Declarative (What):
─────────────────                  ─────────────────
1. Create VPC                      Desired state:
2. Create subnet                     - VPC: 10.0.0.0/16
3. Create IGW                        - Subnet: 10.0.1.0/24
4. Attach IGW to VPC                 - IGW: attached to VPC
5. Create route table
6. ...                             Terraform/Pulumi/CDK yang
   (50 langkah lagi)               figuring out urutannya
```

### Tool IaC

| Tool | Type | Language | Best For |
|---|---|---|---|
| **Terraform** | Declarative | HCL | Multi-cloud provisioning |
| **Pulumi** | Declarative | TS/Python/Go | Developers who prefer code |
| **AWS CDK** | Declarative | TS/Python/Go | AWS-focused |
| **Ansible** | Procedural+Declarative | YAML | Config management |
| **CloudFormation** | Declarative | YAML/JSON | AWS-only |
| **Crossplane** | Declarative | YAML | Kubernetes-native IaC |

### Terraform + Ansible Combo

```
Terraform creates:          Ansible configures:
─────────────────           ─────────────────
✅ EC2 instances            ✅ Install packages
✅ VPCs & subnets            ✅ Deploy application
✅ Security groups          ✅ Configure services
✅ Load balancers            ✅ Set up monitoring
✅ Databases                ✅ Manage users
✅ DNS records              ✅ Apply security hardening
```

---

## Monitoring & Observability

### Tiga Pilar Observability

```
┌─────────────────────────────────────────────────────┐
│                   OBSERVABILITY                      │
│                                                      │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐    │
│  │   METRICS   │ │   LOGS      │ │   TRACES    │    │
│  │             │ │             │ │             │    │
│  │ Numerical   │ │ Text events │ │ Request     │    │
│  │ time-series │ │ with context│ │ flow across │    │
│  │             │ │             │ │ services    │    │
│  │ "How much?" │ │ "What       │ │ "Where is   │    │
│  │ "How fast?" │ │ happened?"  │ │ the slow    │    │
│  │             │ │             │ │ part?"      │    │
│  └─────────────┘ └─────────────┘ └─────────────┘    │
│                                                      │
│  Tool:      Tool:        Tool:                      │
│  Prometheus  ELK/Loki    Jaeger/Zipkin               │
│  Grafana    Fluentd      OpenTelemetry               │
│  Datadog    Graylog      Datadog APM                 │
└─────────────────────────────────────────────────────┘
```

### Metrics yang Penting

| Kategori | Metrics | Tool |
|---|---|---|
| **Infrastructure** | CPU, Memory, Disk, Network | Prometheus + Node Exporter |
| **Application** | Response time, Error rate, Throughput | APM (Datadog, New Relic) |
| **Business** | Active users, Conversion rate, Revenue | Custom dashboards |
| **SLO/SLI** | Availability 99.9%, Latency P95 < 200ms | Prometheus + Grafana |

### Alerting Philosophy

```
🚨 Alert yang baik:
- Actionable — ada yang harus dilakukan
- Relevant — bukan noise
- Timed — ga bangun orang jam 2 pagi untuk hal yang bisa tunggu besok
- Documented — ada runbook/response procedure

🚫 Alert yang buruk:
- Firehose — terlalu banyak, jadi diabaikan
- Noisy — flapping, resolve sendiri
- Vague — "something is wrong" tanpa konteks
```

### Contoh: Prometheus + Grafana Stack

```
┌──────────┐     ┌──────────────┐     ┌──────────┐
│ App with │────▶│  Prometheus  │────▶│ Grafana  │
│ metrics  │     │  (scrape &   │     │ (visual- │
│ endpoint │     │   store)     │     │  ization)│
└──────────┘     └──────┬───────┘     └──────────┘
                        │
                 ┌──────▼───────┐
                 │ Alertmanager │
                 │  ──────────  │
                 │  → PagerDuty │
                 │  → Slack     │
                 │  → Email     │
                 └──────────────┘
```

---

## Containerization & Orchestration

### Docker

**Docker** — mempackage application dan dependencies-nya ke dalam container yang portable.

```dockerfile
# Dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

### Kubernetes

**Kubernetes (K8s)** — container orchestration platform yang manage deployment, scaling, dan lifecycle containers.

```
┌─────────────────────────────────────────┐
│            KUBERNETES CLUSTER            │
│                                          │
│  ┌──────────┐     ┌──────────────────┐  │
│  │ Control  │     │   Worker Nodes   │  │
│  │ Plane    │     │                  │  │
│  │          │     │  ┌────────────┐  │  │
│  │ API      │     │  │   Pod      │  │  │
│  │ Server   │     │  │ ┌────────┐ │  │  │
│  │          │     │  │ │Container│ │  │  │
│  │ etcd     │     │  │ └────────┘ │  │  │
│  │          │     │  │ ┌────────┐ │  │  │
│  │Scheduler │     │  │ │Container│ │  │  │
│  │          │     │  │ └────────┘ │  │  │
│  │Controller│     │  └────────────┘  │  │
│  │ Manager  │     │  ┌────────────┐  │  │
│  └──────────┘     │  │   Pod      │  │  │
│                   │  └────────────┘  │  │
│                   └──────────────────┘  │
└─────────────────────────────────────────┘
```

### Kubernetes Resources

| Resource | Fungsi |
|---|---|
| **Pod** | Unit terkecil — berisi satu atau lebih container |
| **Deployment** | Manage pod replicas, rolling update, rollback |
| **Service** | Expose pod ke network (internal/eksternal) |
| **Ingress** | HTTP/HTTPS routing ke services |
| **ConfigMap** | Non-sensitive configuration data |
| **Secret** | Sensitive data (password, API keys, TLS certs) |
| **Namespace** | Virtual cluster — isolasi resources |
| **HPA** | Horizontal Pod Autoscaler — auto-scale based on metrics |
| **PVC** | Persistent Volume Claim — storage |
| **Job/CronJob** | One-time atau scheduled tasks |

### Contoh: Deploy ke Kubernetes

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  namespace: production
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
        version: "2.1"
    spec:
      containers:
        - name: web
          image: ghcr.io/user/web:2.1.0
          ports:
            - containerPort: 3000
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi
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

---
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
  namespace: production
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 3000
  type: ClusterIP

---
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
  namespace: production
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  tls:
    - hosts:
        - example.com
      secretName: example-tls
  rules:
    - host: example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-service
                port:
                  number: 80
```

---

## DevSecOps

**"Shift security left"** — integrasi security ke seluruh SDLC, bukan di akhir.

```
Traditional:  Dev ──────────────▶ Test ──▶ Deploy ──▶ [Security review? 😬]

DevSecOps:    Dev+Sec ──▶ Build+Sec ──▶ Test+Sec ──▶ Deploy+Sec ──▶ Monitor+Sec
               │              │              │             │            │
               SAST          Image Scan    DAST          Runtime      Threat
               Secrets       Dependency    Pen Test      Protection   Detection
               scanning      audit         Fuzzing
```

### Security Tools di Pipeline

| Stage | Tools | Tipe |
|---|---|---|
| **Code** | GitLeaks, TruffleHog | Secret scanning |
| **Code** | Semgrep, SonarQube, CodeQL | SAST (Static Analysis) |
| **Build** | Trivy, Snyk Container, Grype | Image vulnerability scan |
| **Build** | Trivy (fs), Snyk, OWASP DC | Dependency audit |
| **Deploy** | OPA, Kyverno | Policy enforcement |
| **Runtime** | Falco, Sysdig | Runtime threat detection |
| **All** | OpenSSF Scorecard | Supply chain security |

### Contoh: Security di GitHub Actions

```yaml
security:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4

    # Secret scanning
    - name: Detect secrets
      uses: trufflesecurity/trufflehog@main
      with:
        extra_args: --only-verified

    # Dependency audit
    - name: Audit dependencies
      run: npm audit --audit-level=high

    # SAST
    - name: Run Semgrep
      uses: returntocorp/semgrep-action@v1
      with:
        config: p/owasp-top-ten

    # Container scan
    - name: Build image
      run: docker build -t app:${{ github.sha }} .
    - name: Scan image
      uses: aquasecurity/trivy-action@master
      with:
        image-ref: app:${{ github.sha }}
        severity: CRITICAL,HIGH
        exit-code: 1
```

---

## GitOps

**GitOps** — Git sebagai **single source of truth** untuk infrastructure dan application deployment.

```
┌──────────┐     ┌───────────────┐     ┌──────────────────┐
│   Git    │────▶│  GitOps       │────▶│  Kubernetes      │
│  Repo    │     │  Operator     │     │  Cluster         │
│          │     │  (ArgoCD/Flux)│     │                  │
│ Desired  │     │               │     │  Actual State    │
│ State    │     │ Reconcile     │     │  ◀── diff ──▶    │
└──────────┘     └───────────────┘     └──────────────────┘
```

### Prinsip GitOps

1. **Declarative** — Sistem state didefinisikan secara declarative di Git
2. **Versioned & Immutable** — Git history = deployment history
3. **Pulled Automatically** — Agent di cluster pull changes dari Git
4. **Continuously Reconciled** — Cluster state di-sync terus-menerus

### ArgoCD vs Flux

| Aspek | ArgoCD | Flux |
|---|---|---|
| **UI** | Rich web UI | CLI-first |
| **Multi-cluster** | Built-in | Built-in |
| **App of Apps** | Yes | Yes |
| **Kustomize** | Yes | Yes |
| **Helm** | Yes | Yes |
| **Learning Curve** | Low (UI helps) | Medium |
| **Community** | Larger | Growing |

---

## Site Reliability Engineering (SRE)

**SRE** — apa yang terjadi kalau lu "treat operations as a software problem" (Google concept).

### Konsep SRE

| Konsep | Keterangan |
|---|---|
| **SLI** (Service Level Indication) | Measurement spesifik (latency, availability, error rate) |
| **SLO** (Service Level Objective) | Target yang diinginkan (availability 99.9%) |
| **SLA** (Service Level Agreement) | Contractual promise ke customer |
| **Error Budget** | Berapa banyak "gagal" yang diizinkan (0.1% = ~43 menit/bulan) |

### Error Budget

```
SLO: 99.9% availability
Error Budget: 0.1% = 43.2 menit downtime/bulan

┌────────────────────────────────────────────┐
│ Error Budget: ████████████░░░░░░░░░░░░░░  │
│                Used       │  Remaining     │
│                           │                │
│  Kalau budget habis:      │  Kalau masih: │
│  - Freeze releases        │  - Ship freely │
│  - Focus on reliability   │  - Experiment  │
└────────────────────────────────────────────┘
```

---

## DevOps Toolchain

### Plan
| Tool | Keterangan |
|---|---|
| Jira | Project management, sprint planning |
| Linear | Modern issue tracking |
| Confluence | Documentation |
| Notion | All-in-one workspace |
| GitHub Issues | Issue tracking terintegrasi dengan code |

### Code
| Tool | Keterangan |
|---|---|
| Git | Version control |
| GitHub / GitLab / Bitbucket | Git hosting, PR review, code review |
| VS Code | Editor |
| ESLint / Prettier | Code quality & formatting |

### Build
| Tool | Keterangan |
|---|---|
| Docker | Containerization |
| Webpack / Vite / esbuild | Frontend bundling |
| Maven / Gradle / NPM | Build tools |
| Make | Task automation |

### Test
| Tool | Keterangan |
|---|---|
| Jest / Vitest | Unit testing |
| Cypress / Playwright | E2E testing |
| k6 / Locust | Load testing |
| SonarQube | Code quality analysis |

### Release
| Tool | Keterangan |
|---|---|
| GitHub Actions | CI/CD |
| GitLab CI/CD | All-in-one CI/CD |
| Jenkins | Self-hosted CI/CD (legacy) |
| ArgoCD / Flux | GitOps CD |
| CircleCI | Cloud CI/CD |

### Deploy
| Tool | Keterangan |
|---|---|
| Kubernetes | Container orchestration |
| Helm | K8s package manager |
| Terraform | Infrastructure provisioning |
| Ansible | Configuration management |
| AWS ECS / Fargate | Serverless containers |

### Operate
| Tool | Keterangan |
|---|---|
| AWS / GCP / Azure | Cloud platforms |
| Kubernetes | Container orchestration |
| Consul | Service mesh & discovery |
| Vault | Secrets management |

### Monitor
| Tool | Keterangan |
|---|---|
| Prometheus | Metrics collection |
| Grafana | Visualization |
| Datadog | Full-stack observability |
| ELK Stack | Log management |
| Jaeger | Distributed tracing |
| PagerDuty | Incident management |
| Slack / Teams | Notifications |

---

## Cloud Platforms

### Big Three

| Layanan | AWS | GCP | Azure |
|---|---|---|---|
| Compute | EC2 | Compute Engine | Virtual Machines |
| Containers (managed K8s) | EKS | GKE | AKS |
| Serverless | Lambda | Cloud Functions | Functions |
| Object Storage | S3 | Cloud Storage | Blob Storage |
| SQL Database | RDS | Cloud SQL | SQL Database |
| NoSQL | DynamoDB | Firestore / Bigtable | Cosmos DB |
| CDN | CloudFront | Cloud CDN | CDN |
| IaC | CloudFormation | Deployment Manager | ARM / Bicep |
| CI/CD | CodePipeline | Cloud Build | Azure DevOps |

### Free Tier Comparison

| Provider | Free Tier |
|---|---|
| **AWS** | 12 bulan free tier + always free tier (Lambda 1M invocations/bulan) |
| **GCP** | $300 credit untuk 90 hari + always free tier |
| **Azure** | $200 credit untuk 30 hari + 12 bulan free tier |

---

## DevOps Metrics (DORA)

**DORA metrics** dikembangkan oleh DevOps Research & Assessment — 4 metrik yang mengukur software delivery performance:

```
┌─────────────────────────────────────────────────────────┐
│                   DORA METRICS                           │
│                                                          │
│                                                          │
│  ┌─────────────────┐     ┌─────────────────┐             │
│  │  DEPLOY         │     │  LEAD TIME      │             │
│  │  FREQUENCY      │     │  FOR CHANGES    │             │
│  │                  │     │                  │             │
│  │  Seberapa sering │     │  Dari commit     │             │
│  │  deploy ke prod  │     │  sampai di prod  │             │
│  └─────────────────┘     └─────────────────┘             │
│                                                          │
│  ┌─────────────────┐     ┌─────────────────┐             │
│  │  MEAN TIME TO   │     │  CHANGE FAILURE │             │
│  │  RECOVER (MTTR) │     │  RATE (CFR)     │             │
│  │                  │     │                  │             │
│  │  Seberapa cepat  │     │  Berapa %       │             │
│  │  recover dari    │     │  deploy yang     │             │
│  │  incident        │     │  break prod      │             │
│  └─────────────────┘     └─────────────────┘             │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### Performance Tiers

| Metric | Elite | High | Medium | Low |
|---|---|---|---|---|
| **Deploy Frequency** | On-demand (multiple/day) | Weekly to monthly | Monthly to yearly | Every 6+ months |
| **Lead Time** | Less than 1 hour | 1 day to 1 week | 1 week to 1 month | 1-6 months |
| **MTTR** | Less than 1 hour | Less than 1 day | 1 day to 1 week | 1 week to 1 month |
| **CFR** | 0-15% | 16-30% | 16-30% | 16-30%+ |

> **Source:** Google State of DORA Reports (annual)

---

## Jalur Belajar DevOps

### Fase 1: Foundations (1-2 bulan)
```
✅ Linux fundamentals — command line, file system, permissions
✅ Networking dasar — TCP/IP, DNS, HTTP/HTTPS, SSH, firewalls
✅ Git & GitHub — version control, branching, PR workflow
✅ Shell scripting — Bash automation
```

### Fase 2: Core DevOps (2-4 bulan)
```
✅ Docker — containerization, Dockerfile, Docker Compose
✅ CI/CD — GitHub Actions atau GitLab CI
✅ Infrastructure as Code — Terraform dasar
✅ Configuration Management — Ansible dasar
✅ Cloud platform — mulai dari satu (AWS recommended)
```

### Fase 3: Intermediate (3-6 bulan)
```
✅ Kubernetes — concepts, deployment, services, ingress
✅ Monitoring — Prometheus + Grafana
✅ Logging — ELK Stack atau Loki
✅ Advanced Terraform — modules, state management, workspaces
✅ Cloud networking — VPC, subnets, security groups, load balancers
```

### Fase 4: Advanced (6+ bulan)
```
✅ GitOps — ArgoCD / Flux
✅ Service Mesh — Istio / Linkerd
✅ Advanced Kubernetes — operators, CRDs, multi-cluster
✅ Security — DevSecOps, policy as code
✅ SRE practices — SLO/SLI, error budgets, chaos engineering
✅ Platform Engineering — Internal Developer Platforms
```

### Sertifikasi (Opsional tapi bermanfaat)

| Sertifikasi | Provider | Level |
|---|---|---|
| AWS Certified Cloud Practitioner | AWS | Entry |
| AWS Solutions Architect Associate | AWS | Intermediate |
| CKA (Certified Kubernetes Administrator) | CNCF | Intermediate |
| CKAD (Certified Kubernetes Application Developer) | CNCF | Intermediate |
| HashiCorp Terraform Associate | HashiCorp | Intermediate |
| AWS DevOps Engineer Professional | AWS | Advanced |
| CKS (Certified Kubernetes Security Specialist) | CNCF | Advanced |

---

## Best Practices

### 1. Automate Everything
Kalau lu melakukan sesuatu lebih dari dua kali, otomasikan.

### 2. Version Control Everything
Code, infrastructure, config, docs — semua di Git.

### 3. Fail Fast, Recover Fast
Detect problems early. Automated recovery > manual heroics.

### 4. Blameless Postmortems
Kalau ada incident, fokus ke **sistem** bukan **orang**. Goal: prevent recurrence.

```
Good postmortem:
  "Deployment pipeline tidak ada automated rollback"
  → Action: implement automated rollback

Bad postmortem:
  "John forgot to run tests"
  → Action: blame John (useless)
```

### 5. Security dari Awal
DevSecOps — security testing di pipeline, bukan di akhir.

### 6. Monitor yang Penting
Jangan monitor semua. Fokus ke metrics yang mempengaruhi user experience dan business.

### 7. Document Everything
Runbooks, architecture diagrams, incident response plans. Knowledge harus accessible.

### 8. Small, Frequent Changes
Satu PR kecil > satu PR ratusan files. Lebih mudah di-review, lebih aman di-deploy.

### 9. Infrastructure as Code
Jangan pernah click di console untuk production. Semua lewat Terraform/Pulumi.

### 10. Continuous Learning
DevOps landscape berubah cepat. Ikuti conference, baca blog, eksperimen.

---

## Buku & Resources

### Buku Wajib Baca

| Buku | Penulis | Fokus |
|---|---|---|
| **The Phoenix Project** | Kim, Humble, Spafford | DevOps culture, Three Ways |
| **The Unicorn Project** | Gene Kim | Developer experience |
| **Accelerate** | Forsgren, Humble, Kim | DORA metrics, DevOps research |
| **Site Reliability Engineering** | Google | SRE practices (free online) |
| **The DevOps Handbook** | Kim, Humble, Debois, Willis | DevOps practical guide |
| **Kubernetes Up & Running** | Hightower, Burns, Beda | K8s fundamentals |
| **Infrastructure as Code** | Kief Morris | IaC principles |

### Online Resources
- **DevOps Roadmap:** https://roadmap.sh/devops
- **CNCF Landscape:** https://landscape.cncf.io
- **Google SRE Books:** https://sre.google/books/
- **DORA Reports:** https://dora.dev
- **AWS Well-Architected:** https://aws.amazon.com/architecture/well-architected/

### Komunitas
- **DevOps Discord** — https://devopsdiscord.com
- **CNCF Slack** — https://slack.cncf.io
- **r/devops** — Reddit community
- **Kubernetes Slack** — https://slack.k8s.io

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
