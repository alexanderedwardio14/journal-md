# CI/CD — Continuous Integration, Delivery & Deployment

> Dokumentasi mendalam tentang CI/CD: konsep, pipeline design, tools, patterns, dan implementasi praktis.

## Daftar Isi

- [Apa itu CI/CD?](#apa-itu-cicd)
- [Sejarah & Evolusi](#sejarah--evolusi)
- [Continuous Integration (CI)](#continuous-integration-ci)
- [Continuous Delivery vs Continuous Deployment](#continuous-delivery-vs-continuous-deployment)
- [Anatomi Pipeline](#anatomi-pipeline)
- [Pipeline Stages Detail](#pipeline-stages-detail)
- [CI/CD Tools](#cicd-tools)
- [Pipeline Patterns & Branching Strategy](#pipeline-patterns--branching-strategy)
- [Deployment Strategies](#deployment-strategies)
- [Feature Flags](#feature-flags)
- [Rollbacks](#rollbacks)
- [Secret Management di Pipeline](#secret-management-di-pipeline)
- [Pipeline as Code — Best Practices](#pipeline-as-code--best-practices)
- [CI/CD untuk Berbagai Stack](#cicd-untuk-berbagai-stack)
- [Metrics & Optimization](#metrics--optimization)
- [Security di Pipeline](#security-di-pipeline)
- [Troubleshooting](#troubleshooting)
- [Referensi](#referensi)

---

## Apa itu CI/CD?

**CI/CD** adalah praktik DevOps yang mengotomatisasi proses **integrasi code, testing, dan deployment** — dari commit sampai ke production.

```
┌──────────────────────────────────────────────────────────────┐
│                         CI/CD                                 │
│                                                               │
│          CI                    CD                              │
│    ┌──────────────┐     ┌─────────────────────┐               │
│    │  Continuous  │     │  Continuous         │               │
│    │  Integration │────▶│  Delivery            │               │
│    │              │     │         atau         │               │
│    │ Otomasi:     │     │  Continuous          │               │
│    │ - Build      │     │  Deployment          │               │
│    │ - Test       │     │                      │               │
│    │ - Merge      │     │ Otomasi:             │               │
│    │              │     │ - Release            │               │
│    │ Tujuan:      │     │ - Deploy             │               │
│    │ Integritas   │     │ - Rollback           │               │
│    │ code         │     │                      │               │
│    │              │     │ Tujuan:              │               │
│    │              │     │ Fast & safe          │               │
│    │              │     │ releases             │               │
│    └──────────────┘     └─────────────────────┘               │
└──────────────────────────────────────────────────────────────┘
```

### Masalah yang CI/CD Selesaikan

```
TANPA CI/CD (Manual):
━━━━━━━━━━━━━━━━━━━━━
Developer commit ──▶ (...) ──▶ "Siapa yang merge?"
(...) ──▶ Build manual ──▶ "Build error? Masalah siapa?"
(...) ──▶ Test manual ──▶ "Lupa test fitur lama"
(...) ──▶ Deploy manual ──deploy Jumat jam 5 sore ──▶ 💀 DOWN

DENGAN CI/CD (Otomatis):
━━━━━━━━━━━━━━━━━━━━━━━━
Developer push ──▶ Auto build ──▶ Auto test ──▶ Auto deploy
                                           │
                                    Gak lolos? Block merge
                                    Lolos? Siap deploy
```

---

## Sejarah & Evolusi

```
Timeline CI/CD
──────────────────────────────────────────────────────────────▶

1991    Martin Fowler publishes about Continuous Integration
            │
1999    Kent Beck — "Extreme Programming Explained"
            │
2001    CruiseControl — CI tool pertama (Java)
            │
2004    CruiseControl.NET untuk .NET
            │
2007    Hudson CI open source → fork jadi Jenkins (2011)
            │
2010    Jenkins mendominasi — plugin ecosystem massive
            │
2011    Travis CI — CI as a Service, GitHub integration
            │
2013    Docker released — CI/CD landscape berubah drastis
        "Build once, test anywhere"
            │
2014    Kubernetes + Docker → CI/CD becomes standard
            │
2016    GitLab CI/CD integrated into GitLab
        Built-in CI/CD, no separate tool needed
            │
2018    GitHub Actions announced
        Marketplace, workflows as code
            │
2019    Tekton — Kubernetes-native CI/CD (CNCF)
            │
2020    ArgoCD / Flux — GitOps CI/CD
        Declarative, Git as source of truth
            │
2021    Dagger — programmable CI/CD dengan real language
            │
2022    CI/CD + AI — Copilot for CI/CD,
        auto-fix pipeline failures
            │
2023-26 Platform Engineering + IDP
        Self-service CI/CD, golden paths
        AI-assisted testing, auto-remediation
```

---

## Continuous Integration (CI)

**Continuous Integration** = praktik **merge ke Git secara frequent** — setiap merge otomatis di-trigger: build + test.

### 10 Prinsip CI

```
┌─────────────────────────────────────────────────────┐
│              10 PRINSIP CI                           │
│                                                      │
│  1. Single source repository                         │
│  2. Automate the build                               │
│  3. Make build self-testing                          │
│  4. Everyone commits to mainline daily               │
│  5. Every commit triggers a build                    │
│  6. Fix broken builds immediately                    │
│  7. Keep the build fast (<10 min ideal)              │
│  8. Test in a clone of production                    │
│  9. Everyone can see the results                     │
│ 10. Automate deployment                              │
└─────────────────────────────────────────────────────┘
```

### CI Pipeline Flow

```
Developer A  push ─┐
Developer B  push ─┤──▶ Git Push / PR ──▶ Checkout Code
Developer C  push ─┘                           │
                                               ▼
                                        Install Dependencies
                                               │
                                               ▼
                                        Lint & Format Check ──▶ ❌ Block
                                               │
                                               ▼
                                        Compile / Build ──▶ ❌ Block
                                               │
                                               ▼
                                        Unit Tests ──▶ ❌ Block
                                               │
                                               ▼
                                        Integration Tests ──▶ ❌ Block
                                               │
                                               ▼
                                        ✅ All Pass → Ready for merge
                                                         │
                                              After merge → trigger CD
```

---

## Continuous Delivery vs Continuous Deployment

```
CONTINUOUS DELIVERY:
                        
  CI ──▶ Staging ──▶ [Manual Approval] ──▶ Production
                  │
             Semua siap, butuh
             manusia klik "deploy"


CONTINUOUS DEPLOYMENT:

  CI ──▶ Staging ──▶ Production (Otomatis)
                         │
                    Setiap change lolos
                    langsung ke production
```

| Aspek | Continuous Delivery | Continuous Deployment |
|---|---|---|
| **Build** | Auto | Auto |
| **Test** | Auto | Auto |
| **Deploy ke Staging** | Auto | Auto |
| **Deploy ke Prod** | Manual Approval | Auto |
| **Butuh** | Tests bagus + staging | Tests sangat bagus + feature flags |
| **Cocok untuk** | Regulated, enterprise | SaaS, startup, web apps |

---

## Anatomi Pipeline

### Struktur Stage & Job

```
Pipeline
├── Stage 1: Build          (sequential)
│   ├── Job: install-deps
│   └── Job: compile
│
├── Stage 2: Test           (sequential)
│   ├── Job: unit-tests     ─┐
│   ├── Job: lint           ─┤ parallel (lebih cepat)
│   └── Job: type-check     ─┘
│
├── Stage 3: Security       (sequential)
│   ├── Job: sast-scan      ─┐
│   ├── Job: dependency-audit┤ parallel
│   └── Job: secret-scan    ─┘
│
├── Stage 4: Deploy Staging (sequential)
│   ├── Job: build-image
│   ├── Job: push-registry
│   └── Job: deploy-staging
│
└── Stage 5: Deploy Prod    (sequential)
    ├── Job: smoke-tests
    ├── Job: deploy-canary
    ├── Job: monitor-canary
    └── Job: promote-or-rollback
```

### File Layout

```
project/
├── .github/workflows/
│   ├── ci.yml                 # CI: build + test (on PR)
│   ├── cd-staging.yml         # CD: deploy ke staging
│   ├── cd-production.yml      # CD: deploy ke production
│   └── security-scan.yml      # Scheduled security scan
│
├── .gitlab-ci.yml             # (GitLab) Semua di satu file
├── Jenkinsfile                # (Jenkins) Pipeline as code
│
├── Dockerfile
├── docker-compose.yml
└── scripts/
    ├── deploy.sh
    └── smoke-tests.sh
```

---

## Pipeline Stages Detail

### Stage 1: Build

```yaml
build:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4

    - uses: actions/setup-node@v4
      with:
        node-version: 20
        cache: npm

    - run: npm ci
    - run: npm run build

    - uses: actions/upload-artifact@v4
      with:
        name: build-output
        path: dist/
        retention-days: 1
```

**Aktivitas:** Install deps (cached), compile/bundle, upload artifacts.

### Stage 2: Test (Testing Pyramid)

```
            /\
           /  \          E2E Tests
          / E2E\        Sedikit, lambat, expensive
         /------\
        / Integrasi\    Medium amount
       /------------\
      /  Unit Tests   \  Banyak, cepat, murah
     /________________\
```

```yaml
test:
  runs-on: ubuntu-latest
  needs: build
  steps:
    - uses: actions/checkout@v4
    - uses: actions/download-artifact@v4
      with: { name: build-output }

    - uses: actions/setup-node@v4
      with: { node-version: 20, cache: npm }
    - run: npm ci

    # Unit — parallel, fast
    - name: Unit tests
      run: npm test -- --coverage

    # Integration — butuh services
    - name: Integration tests
      run: npm run test:integration
      env:
        DATABASE_URL: postgresql://test:pass@localhost:5432/test

    # E2E — slow, paling sedikit
    - name: E2E tests
      run: npx playwright test

    - uses: codecov/codecov-action@v4
      with: { token: ${{ secrets.CODECOV_TOKEN }} }
```

### Stage 3: Security

```yaml
security:
  runs-on: ubuntu-latest
  needs: build
  steps:
    - uses: actions/checkout@v4

    # Secret scanning
    - uses: trufflesecurity/trufflehog@main
      with: { extra_args: --only-verified }

    # SAST
    - uses: returntocorp/semgrep-action@v1
      with: { config: p/owasp-top-ten }

    # Dependency audit
    - run: npm audit --audit-level=high

    # Container scan
    - run: docker build -t app:${{ github.sha }} .
    - uses: aquasecurity/trivy-action@master
      with:
        image-ref: app:${{ github.sha }}
        severity: CRITICAL,HIGH
        exit-code: 1
```

### Stage 4: Deploy Staging

```yaml
deploy-staging:
  runs-on: ubuntu-latest
  needs: [test, security]
  if: github.ref == 'refs/heads/develop'
  environment: staging
  steps:
    - uses: actions/checkout@v4

    - uses: aws-actions/configure-aws-credentials@v4
      with:
        role-to-assume: arn:aws:iam::123456789:role/github-actions
        aws-region: ap-southeast-1

    - name: Deploy to EKS
      run: |
        aws eks update-kubeconfig --name staging-cluster
        kubectl set image deployment/web \
          app=123456789.dkr.ecr.region.amazonaws.com/app:${{ github.sha }} \
          --namespace=staging

    - name: Wait for rollout
      run: kubectl rollout status deployment/web -n staging --timeout=300s

    - name: Smoke tests
      run: npm run test:smoke -- --url=https://staging.example.com
```

### Stage 5: Deploy Production

```yaml
deploy-production:
  runs-on: ubuntu-latest
  needs: deploy-staging
  if: github.ref == 'refs/heads/main'
  environment:
    name: production
    url: https://example.com
  steps:
    - uses: actions/checkout@v4

    - uses: aws-actions/configure-aws-credentials@v4
      with:
        role-to-assume: arn:aws:iam::123456789:role/github-actions
        aws-region: ap-southeast-1

    - name: Deploy canary (10% traffic)
      run: |
        aws eks update-kubeconfig --name production-cluster
        kubectl set image deployment/web-canary \
          app=123456789.dkr.ecr.region.amazonaws.com/app:${{ github.sha }} \
          --namespace=production

    - name: Monitor canary (5 min)
      run: npm run test:monitor -- --duration=300 --threshold=1

    - name: Promote canary → full
      if: success()
      run: |
        kubectl set image deployment/web \
          app=123456789.dkr.ecr.region.amazonaws.com/app:${{ github.sha }} \
          --namespace=production
        kubectl rollout status deployment/web -n production --timeout=600s

    - name: Rollback on failure
      if: failure()
      run: |
        kubectl rollout undo deployment/web-canary -n production
        kubectl rollout undo deployment/web -n production
```

---

## CI/CD Tools

### Tool Comparison

| Tool | Type | Hosting | Config | Best For |
|---|---|---|---|---|
| **GitHub Actions** | CI/CD | Cloud | YAML | GitHub projects, open source |
| **GitLab CI/CD** | CI/CD | Cloud/Self-hosted | YAML | All-in-one, enterprise |
| **Jenkins** | CI | Self-hosted | Groovy | Legacy, max customization |
| **CircleCI** | CI/CD | Cloud | YAML | Speed, parallelism |
| **ArgoCD** | CD (GitOps) | Self-hosted | YAML | Kubernetes, GitOps |
| **Tekton** | CI/CD | Self-hosted | YAML | K8s-native, cloud-agnostic |
| **Drone** | CI/CD | Cloud/Self | YAML | Lightweight, Docker-native |
| **Buildkite** | CI/CD | Hybrid | YAML | Enterprise, self-hosted agents |
| **Dagger** | CI/CD | Any | Go/Python/TS | Programmable CI/CD |

### GitHub Actions — Contoh Lengkap

```yaml
# .github/workflows/main.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

# Cancel running workflow untuk branch yang sama
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # ── CI: Test ──────────────────────────
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: test
        ports: [5432:5432]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: npm }
      - run: npm ci
      - run: npm run lint
      - run: npm test -- --coverage
      - run: npx playwright install --with-deps
      - run: npx playwright test

  # ── CI: Security ──────────────────────
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: npm }
      - run: npm ci
      - run: npm audit --audit-level=high
      - uses: aquasecurity/trivy-action@master
        with:
          scan-type: fs
          severity: CRITICAL,HIGH
          exit-code: 1

  # ── CD: Build & Push Image ────────────
  build:
    needs: [test, security]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    outputs:
      image-tag: ${{ steps.meta.outputs.tags }}
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=sha,prefix=
            type=raw,value=latest
      - uses: docker/build-push-action@v5
        with:
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  # ── CD: Deploy Staging ────────────────
  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: staging
      url: https://staging.example.com
    steps:
      - uses: actions/checkout@v4
      - uses: azure/k8s-set-context@v3
        with:
          kubeconfig: ${{ secrets.KUBE_CONFIG_STAGING }}
      - run: |
          kubectl set image deployment/web \
            app=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }} \
            -n staging
          kubectl rollout status deployment/web -n staging --timeout=300s

  # ── CD: Deploy Production ─────────────
  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://www.example.com
    steps:
      - uses: actions/checkout@v4
      - uses: azure/k8s-set-context@v3
        with:
          kubeconfig: ${{ secrets.KUBE_CONFIG_PRODUCTION }}
      - name: Canary deploy
        run: |
          kubectl apply -f k8s/canary/ -n production
          kubectl set image deployment/web-canary \
            app=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }} \
            -n production
      - name: Monitor (5 min)
        run: sleep 300 && echo "Check metrics..."
      - name: Full rollout
        if: success()
        run: |
          kubectl set image deployment/web \
            app=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }} \
            -n production
          kubectl rollout status deployment/web -n production
      - name: Rollback
        if: failure()
        run: |
          kubectl rollout undo deployment/web -n production
```

### GitLab CI/CD — Contoh

```yaml
# .gitlab-ci.yml
stages:
  - build
  - test
  - security
  - deploy

variables:
  NODE_VERSION: "20"

cache:
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - node_modules/
    - .npm/

build:
  stage: build
  image: node:20-alpine
  script:
    - npm ci --cache .npm --prefer-offline
    - npm run build
  artifacts:
    paths: [dist/]
    expire_in: 1 hour

unit-test:
  stage: test
  image: node:20-alpine
  script:
    - npm ci --cache .npm --prefer-offline
    - npm test -- --coverage
  coverage: '/Lines\s*:\s*(\d+\.?\d*)%/'

integration-test:
  stage: test
  image: node:20-alpine
  services:
    - postgres:16-alpine
  variables:
    POSTGRES_DB: test
    POSTGRES_USER: test
    POSTGRES_PASSWORD: test
    DATABASE_URL: postgresql://test:test@postgres:5432/test
  script:
    - npm ci --cache .npm --prefer-offline
    - npx prisma migrate deploy
    - npm run test:integration

security-scan:
  stage: security
  image: node:20-alpine
  script:
    - npm audit --audit-level=high
  allow_failure: false

container-scan:
  stage: security
  image: docker:24-dind
  services: [docker:24-dind]
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker run --rm -v /var/run/docker.sock:/var/run/docker.sock
      aquasec/trivy image --exit-code 1 --severity CRITICAL,HIGH
      $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA

deploy-staging:
  stage: deploy
  image: alpine/k8s:1.28.2
  script:
    - kubectl set image deployment/web app=$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA -n staging
    - kubectl rollout status deployment/web -n staging
  environment:
    name: staging
    url: https://staging.example.com
  only: [develop]

deploy-production:
  stage: deploy
  image: alpine/k8s:1.28.2
  script:
    - kubectl set image deployment/web app=$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA -n production
    - kubectl rollout status deployment/web -n production
  environment:
    name: production
    url: https://www.example.com
  when: manual
  only: [main]
```

### Jenkins — Declarative Pipeline

```groovy
// Jenkinsfile
pipeline {
    agent any

    environment {
        DOCKER_REGISTRY = credentials('docker-registry')
        APP_NAME         = 'web-app'
    }

    options {
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {
        stage('Build') {
            steps {
                sh 'npm ci'
                sh 'npm run build'
            }
        }

        stage('Test') {
            parallel {
                stage('Unit') {
                    steps {
                        sh 'npm test -- --coverage'
                        publishHTML([reportDir: 'coverage', reportFiles: 'index.html'])
                    }
                }
                stage('Lint') {
                    steps { sh 'npm run lint' }
                }
                stage('Type Check') {
                    steps { sh 'npx tsc --noEmit' }
                }
            }
        }

        stage('Security') {
            steps {
                sh 'npm audit --audit-level=high'
            }
        }

        stage('Docker') {
            steps {
                script {
                    def image = docker.build("${APP_NAME}:${BUILD_NUMBER}")
                    docker.withRegistry("https://${DOCKER_REGISTRY}", 'registry-creds') {
                        image.push()
                        image.push('latest')
                    }
                }
            }
        }

        stage('Deploy Staging') {
            when { branch 'develop' }
            steps {
                sh """
                    kubectl set image deployment/${APP_NAME} \
                        ${APP_NAME}=${DOCKER_REGISTRY}/${APP_NAME}:${BUILD_NUMBER} \
                        -n staging
                """
            }
        }

        stage('Deploy Production') {
            when { branch 'main' }
            input {
                message "Deploy ke production?"
                ok "Deploy"
            }
            steps {
                sh """
                    kubectl set image deployment/${APP_NAME} \
                        ${APP_NAME}=${DOCKER_REGISTRY}/${APP_NAME}:${BUILD_NUMBER} \
                        -n production
                """
                sh "kubectl rollout status deployment/${APP_NAME} -n production"
            }
        }
    }

    post {
        failure {
            emailext(
                subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "Check: ${env.BUILD_URL}",
                to: "${env.CHANGE_AUTHOR_EMAIL}"
            )
        }
        always {
            cleanWs()
        }
    }
}
```

### ArgoCD — GitOps CD

```yaml
# argocd/application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: web-app
  namespace: argocd
  annotations:
    notifications.argoproj.io/subscribe.on-deployed.slack: deployments
spec:
  project: production
  source:
    repoURL: https://github.com/org/web-app-deploy.git
    targetRevision: HEAD
    path: overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
      allowEmpty: false
    syncOptions:
      - CreateNamespace=true
      - PrunePropagationPolicy=foreground
      - PruneLast=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

---

## Pipeline Patterns & Branching Strategy

### Trunk-Based Development

```
main ──●──●──●──●──●──●──●──●──●──▶
       ↑  ↑  ↑
       │  │  └── Short-lived branch (hours, not days)
       │  └── Short-lived branch
       └── Short-lived branch

Semua orang commit ke main
Feature flags untuk unfinished features
```

**Paling cocok untuk:** Continuous Deployment, tim kecil-menengah

### Feature Branch Workflow

```
main    ──●───────────────────●──────▶
           \                 /
feature     ●──●──●──●──────┘
                    │
                    └── PR → Review → CI checks → Merge
```

**Flow:**
1. Buat branch dari main: `feature/user-auth`
2. Develop + commit
3. Buat PR ke main
4. CI jalan (build + test + security)
5. Code review
6. Merge → CD jalan untuk deploy

### GitFlow

```
main     ──●──────────────────────●──────▶ (production)
           \                    /
release     \    ●──●──●───────┘
             \  /
develop  ──●──●──●──●──●──●──●──●──▶ (integration)
              \     /
feature        ●──●──●

hotfix ─────────────●──●──▶ (langsung ke main)
```

| Branch | Purpose | Lifetime |
|---|---|---|
| `main` | Production code | Permanent |
| `develop` | Integration branch | Permanent |
| `feature/*` | New features | Temporary |
| `release/*` | Release preparation | Temporary |
| `hotfix/*` | Emergency fixes | Temporary |

**Cocok untuk:** Traditional release cycles, bukan continuous deployment.

### Branching Strategy untuk CI/CD

```
┌─────────────────────────────────────────────────────────────┐
│           BRANCH → PIPELINE MAPPING                          │
│                                                              │
│  feature/*  ──▶ CI only (build + test)                      │
│                                                              │
│  develop    ──▶ CI + CD to staging                          │
│                                                              │
│  main       ──▶ CI + CD to production (with approval)       │
│                                                              │
│  hotfix/*   ──▶ CI + fast-track CD to production            │
└─────────────────────────────────────────────────────────────┘
```

---

## Deployment Strategies

### Blue/Green Deployment

```
Before:                    After:
┌──────────┐              ┌──────────┐
│  Blue    │ ← traffic    │  Blue    │ (old, standby)
│  (v1)   │              │  (v1)   │
└──────────┘              └──────────┘
                          ┌──────────┐
                          │  Green   │ ← traffic
                          │  (v2)   │
                          └──────────┘

Switch: instant, zero downtime
Rollback: switch back ke Blue
```

### Canary Deployment

```
Phase 1 (10%):            Phase 2 (50%):           Phase 3 (100%):
┌──────────┐              ┌──────────┐              ┌──────────┐
│ Canary   │ ← 10%        │ Canary   │ ← 50%        │ New      │ ← 100%
│ (v2)    │              │ (v2)    │              │ (v2)    │
└──────────┘              └──────────┘              └──────────┘
┌──────────┐              ┌──────────┐
│ Stable   │ ← 90%        │ Stable   │ ← 50%
│ (v1)    │              │ (v1)    │
└──────────┘              └──────────┘
```

### Rolling Deployment

```
Step 1:                   Step 2:                   Step 3:
┌────┐┌────┐┌────┐┌────┐  ┌────┐┌────┐┌────┐┌────┐  ┌────┐┌────┐┌────┐┌────┐
│ v1 ││ v1 ││ v1 ││ v1 │  │ v2 ││ v1 ││ v1 ││ v1 │  │ v2 ││ v2 ││ v2 ││ v1 │
└────┘└────┘└────┘└────┘  └────┘└────┘└────┘└────┘  └────┘└────┘└────┘└────┘
                           ↑ replace satu per satu ↑
```

### A/B Testing

```
┌──────────┐
│  User    │
│  Request │
└────┬─────┘
     │
┌────▼─────┐
│  Router  │
│  (50/50) │
└────┬─────┘
     │
  ┌──┴──┐
  ▼     ▼
┌────┐ ┌────┐
│ A  │ │ B  │
│ v1 │ │ v2 │
└────┘ └────┘
```

### Strategy Comparison

| Strategy | Downtime | Risk | Complexity | Rollback | Cost |
|---|---|---|---|---|---|
| **Recreate** | Yes | High | Low | Redeploy old | Low |
| **Rolling** | Near-zero | Medium | Medium | Rollback command | Low |
| **Blue/Green** | Zero | Low | High | Switch back | High (2x infra) |
| **Canary** | Zero | Low | High | Remove canary | Medium |
| **A/B** | Zero | Low | High | Route 100% ke A | Medium |

---

## Feature Flags

**Feature flags** (feature toggles) memungkinkan lu **deploy code tanpa mengaktifkan fitur** — aktifkan nanti via config, bukan deploy ulang.

```
┌─────────────────────────────────────────────────────┐
│              FEATURE FLAGS                           │
│                                                      │
│  Code di production:                                 │
│  if (featureFlags.isEnabled('new-checkout')) {       │
│    renderNewCheckout();                              │
│  } else {                                            │
│    renderOldCheckout();                              │
│  }                                                   │
│                                                      │
│  Deploy code → flag OFF → test → flag ON            │
│  Kalau ada masalah → flag OFF (instant rollback)     │
└─────────────────────────────────────────────────────┘
```

### Jenis Feature Flags

| Tipe | Keterangan | Contoh |
|---|---|---|
| **Release** | Toggle fitur selama development | `new-dashboard` |
| **Experiment** | A/B testing | `checkout-flow-variant-b` |
| **Ops** | Toggle operational behavior | `enable-cache-warming` |
| **Permission** | User-based access | `beta-feature-for-vips` |

### Tools

| Tool | Type | Pricing |
|---|---|---|
| **LaunchDarkly** | SaaS | Paid (free tier limited) |
| **Flagsmith** | SaaS / Self-hosted | Open source |
| **Unleash** | SaaS / Self-hosted | Open source |
| **Split** | SaaS | Paid |
| **Flipt** | Self-hosted | Open source |

---

## Rollbacks

### Strategi Rollback

```
1. ROLLBACK VIA KUBERNETES:
   kubectl rollout undo deployment/web
   kubectl rollout undo deployment/web --to-revision=3

2. ROLLBACK VIA GIT:
   git revert <commit-hash>
   → Auto trigger CD pipeline → deploy previous version

3. ROLLBACK VIA FEATURE FLAG:
   featureFlags.disable('new-feature')
   → Instant, no deploy needed

4. ROLLBACK VIA BLUE/GREEN:
   Switch traffic back ke Blue (previous version)

5. ROLLBACK VIA DATABASE:
   Run down migration
   ⚠️ Harus hati-hati — data loss risk
```

### Database Rollback Strategy

```
Forward-only migration (safer):
  - Never rollback DB schema
  - Make migrations backward-compatible
  - Deploy DB change → Deploy code change

Two-phase migration:
  Phase 1: Add new column/table (backward-compatible)
  Phase 2: Deploy code that uses new column
  Phase 3: Remove old column (cleanup, next release)
```

---

## Secret Management di Pipeline

### JANGAN ❌

```yaml
# JANGAN hardcode secrets
- run: deploy --api-key=sk-1234567890abcdef

# JANGAN print secrets ke log
- run: echo ${{ secrets.API_KEY }}

# JANGAN simpan secrets di env vars yang tidak protected
env:
  DATABASE_PASSWORD: supersecret123
```

### HARUS ✅

```yaml
# Pakai built-in secrets
- run: deploy --api-key=${{ secrets.API_KEY }}

# Pakai environment protection rules
environment:
  name: production
  # Butuh approval sebelum secrets di-inject

# Pakai OIDC / short-lived credentials
- uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: arn:aws:iam::123456789:role/github-actions
    aws-region: ap-southeast-1
    # No long-lived AWS keys needed!
```

### Secret Management Tools

| Tool | Type | Best For |
|---|---|---|
| **GitHub Secrets** | Built-in | GitHub Actions |
| **GitLab CI Variables** | Built-in | GitLab CI |
| **HashiCorp Vault** | Self-hosted | Enterprise, multi-tool |
| **AWS Secrets Manager** | Cloud | AWS ecosystem |
| **Doppler** | SaaS | Multi-cloud, team-friendly |
| **1Password Secrets Automation** | SaaS | Teams already using 1Password |

---

## Pipeline as Code — Best Practices

### 1. Keep Pipelines Fast
```
Target: < 10 menit untuk CI
Tips:
  - Cache dependencies (npm, pip, maven)
  - Parallel jobs untuk independent tests
  - Incremental builds
  - Skip unchanged modules
```

### 2. Fail Fast
```
Urutan stage: yang paling cepat gagal dulu
  1. Lint (detik)
  2. Unit tests (menit)
  3. Integration tests (menit)
  4. E2E tests (10+ menit)
  5. Security scan (menit)
```

### 3. Make Pipelines Reproducible
```yaml
# Pin versions
- uses: actions/setup-node@v4        # ✅ Pinned
- uses: actions/setup-node@latest   # ❌ Could break anytime

# Pin Docker images
image: node:20.11.0-alpine          # ✅ Specific
image: node:latest                  # ❌ Unpredictable
```

### 4. Use Matrix Builds
```yaml
strategy:
  matrix:
    node: [18, 20, 22]
    os: [ubuntu-latest, macos-latest]
    # 6 combinations, all tested
```

### 5. Cache Aggressively
```yaml
- uses: actions/cache@v4
  with:
    path: |
      node_modules
      .npm
      ~/.cache/pip
    key: ${{ runner.os }}-deps-${{ hashFiles('package-lock.json') }}
```

### 6. Use Concurrency Control
```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
  # Cancel old runs untuk branch yang sama
```

### 7. Environment Protection Rules
```yaml
environment:
  name: production
  # Config di repo settings:
  # - Required reviewers (approval)
  # - Wait timer
  # - Deployment branch policy (only main)
```

### 8. Notifications
```yaml
- name: Notify Slack on failure
  if: failure()
  uses: slackapi/slack-github-action@v1
  with:
      payload: |
        {"text": "Pipeline failed: ${{ github.workflow }}"}
```

---

## CI/CD untuk Berbagai Stack

### Node.js / Next.js

```yaml
jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: npm }
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check
      - run: npm test -- --coverage
      - run: npm run build
      - run: npx playwright install --with-deps
      - run: npx playwright test
```

### Python / Django

```yaml
jobs:
  ci:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports: [5432:5432]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: '3.12' }
      - run: pip install -r requirements.txt
      - run: flake8 .
      - run: pytest --cov=.
      - run: python manage.py test
```

### Go

```yaml
jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version: '1.22' }
      - run: go build ./...
      - run: go test ./... -race -coverprofile=coverage.out
      - run: go vet ./...
      - uses: golangci/golangci-lint-action@v4
```

### Rust

```yaml
jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - uses: Swatinem/rust-cache@v2
      - run: cargo build --release
      - run: cargo test
      - run: cargo clippy -- -D warnings
      - run: cargo fmt --check
```

### Mobile (React Native / Flutter)

```yaml
# React Native
jobs:
  android:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npm ci
      - run: npm test
      - uses: reactivecircus/android-emulator-runner@v2
        with:
          api-level: 34
          script: ./gradlew connectedCheck

# Flutter
jobs:
  flutter:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with: { flutter-version: '3.22' }
      - run: flutter pub get
      - run: flutter analyze
      - run: flutter test
      - run: flutter build apk --release
```

---

## Metrics & Optimization

### Pipeline Metrics yang Diukur

| Metric | Target | Cara Ukur |
|---|---|---|
| **Pipeline Duration** | < 10 min (CI) | GitHub/GitLab analytics |
| **Build Success Rate** | > 95% | Pipeline dashboard |
| **Mean Time to Recovery** | < 30 min | Incident tracking |
| **Test Coverage** | > 80% | Codecov, SonarQube |
| **Deployment Frequency** | Multiple/day | DORA metrics |
| **Lead Time** | < 1 hour | Commit → production |
| **Queue Time** | < 2 min | Runner availability |

### Optimasi Pipeline

```
1. CACHE DEPENDENCIES
   Before: npm ci (2-3 menit)
   After:  npm ci with cache (10-20 detik)

2. PARALLEL JOBS
   Before: unit → integration → e2e (sequential, 15 min)
   After:  unit ∥ integration ∥ e2e (parallel, 5 min)

3. INCREMENTAL BUILDS
   Before: Build semua modules (5 min)
   After:  Build yang berubah saja (30 detik)

4. SELECTIVE TESTS
   Before: Run semua tests (10 min)
   After:  Run tests yang relevan dengan changes (2 min)

5. FASTER RUNNERS
   Before: GitHub hosted (shared, variable)
   After:  Self-hosted (dedicated, faster)
```

---

## Security di Pipeline

### Security Checklist

```
✅ Secret scanning di setiap commit
✅ SAST (Static Application Security Testing)
✅ Dependency audit (npm audit, pip audit, dll)
✅ Container image scanning
✅ SBOM (Software Bill of Materials) generation
✅ Signed commits & signed container images
✅ OIDC untuk cloud credentials (no long-lived keys)
✅ Environment protection rules (approval untuk production)
✅ Least-privilege permissions untuk pipeline
✅ Audit logging untuk semana pipeline runs
```

### Supply Chain Security

```yaml
# Sign container image
- uses: sigstore/cosign-installer@v3
- run: |
    cosign sign --yes \
      --key env://COSIGN_PRIVATE_KEY \
      ghcr.io/org/app:${{ github.sha }}

# Generate SBOM
- uses: anchore/sbom-action@v0
  with:
    image: ghcr.io/org/app:${{ github.sha }}
    format: spdx-json
    output-file: sbom.spdx.json
```

---

## Troubleshooting

### Common Issues

| Problem | Cause | Solution |
|---|---|---|
| **Pipeline lambat** | No caching, sequential jobs | Add cache, parallelize |
| **Flaky tests** | Race conditions, external deps | Mock external services, retry |
| **Build fails intermittently** | Network, rate limits | Retry logic, mirror registry |
| **Secrets not found** | Wrong env, no approval | Check environment protection |
| **Runner unavailable** | Capacity limits | Self-hosted runners |
| **Cache not working** | Wrong key, size limits | Check key pattern, cache size |
| **Docker build slow** | No layer caching | Use BuildKit, cache-from |
| **OOM kills** | Memory limits | Increase runner memory, optimize |

### Debugging Tips

```yaml
# Enable debug logging
- name: Debug
  env:
    ACTIONS_STEP_DEBUG: true
  run: |
    echo "Debug info..."
    env | sort

# SSH into runner (GitHub Actions)
- uses: mxschmitt/action-tmate@v3
  if: failure()
  # Buka SSH session untuk debug manual
```

---

## Referensi

- **Martin Fowler on CI:** https://martinfowler.com/articles/continuousIntegration.html
- **GitHub Actions Docs:** https://docs.github.com/en/actions
- **GitLab CI/CD Docs:** https://docs.gitlab.com/ee/ci/
- **Jenkins Pipeline:** https://www.jenkins.io/doc/book/pipeline/
- **ArgoCD Docs:** https://argo-cd.readthedocs.io
- **12-Factor App:** https://12factor.net
- **DORA Metrics:** https://dora.dev
- **Pipeline Patterns:** https://www.martinfowler.com/articles/continuousIntegration.html

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
