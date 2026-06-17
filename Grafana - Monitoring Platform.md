# Grafana — Monitoring & Observability Platform

> Dokumentasi Grafana lengkap: instalasi, dashboard, alerting, data sources, dan best practices.

## Daftar Isi
- [Apa itu Grafana?](#apa-itu-grafana)
- [Instalasi](#instalasi)
- [Data Sources](#data-sources)
- [Dashboard](#dashboard)
- [Alerting](#alerting)
- [Grafana Loki](#grafana-loki)
- [Grafana Tempo](#grafana-tempo)
- [Grafana Mimir](#grafana-mimir)
- [User Management & RBAC](#user-management--rbac)
- [Grafana CLI](#grafana-cli)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## Apa itu Grafana?

**Grafana** adalah **open-source monitoring & observability platform** untuk visualisasi metrics, logs, dan traces.

```
┌──────────────────────────────────────────────────────────────┐
│                      GRAFANA                                  │
│                                                               │
│  ✅ Beautiful dashboards & visualization                     │
│  ✅ 150+ data source plugins                                 │
│  ✅ Powerful alerting engine                                 │
│  ✅ Grafana Loki (logs)                                      │
│  ✅ Grafana Tempo (traces)                                   │
│  ✅ Grafana Mimir (metrics, Prometheus-compatible)           │
│  ✅ Grafana Agent (collector)                                │
│  ✅ RBAC & team management                                   │
│  ✅ Annotation & event tracking                              │
│  ✅ Grafana Cloud (managed)                                  │
│                                                               │
│  USE CASES:                                                   │
│  → Infrastructure monitoring                                  │
│  → Application performance monitoring (APM)                  │
│  → Business dashboards                                        │
│  → Incident response                                          │
│  → SLO/SLO tracking                                           │
└──────────────────────────────────────────────────────────────┘
```

### Grafana Stack (Loki Tempo Mimir)

```
┌──────────────────────────────────────────────────────────────────┐
│                   GRAFANA OBSERVABILITY STACK                     │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                     GRAFANA UI                              │  │
│  │  Dashboards │ Alerting │ Explore │ Annotations             │  │
│  └──────┬─────────────┬─────────────┬─────────────────────────┘  │
│         │             │             │                             │
│  ┌──────▼─────┐ ┌─────▼─────┐ ┌────▼──────┐                    │
│  │   MIMIR    │ │   LOKI    │ │   TEMPO   │                    │
│  │ (Metrics)  │ │  (Logs)   │ │ (Traces)  │                    │
│  │ Prometheus │ │ Log       │ │ OpenTelemetry│                 │
│  │ compatible │ │ aggregation│ │ compatible│                   │
│  └────────────┘ └───────────┘ └───────────┘                    │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │              GRAFANA AGENT / PROMETHEUS                     │  │
│  │  Collect metrics, logs, traces from targets                │  │
│  └────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

---

## Instalasi

```bash
# ── DOCKER (Quick Start) ──
docker run -d \
    --name grafana \
    -p 3000:3000 \
    -v grafana-data:/var/lib/grafana \
    grafana/grafana-oss:latest

# Default login: admin / admin

# ── DOCKER COMPOSE (Full Stack) ──
```

```yaml
# docker-compose.yml
version: '3.8'

services:
  grafana:
    image: grafana/grafana-oss:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=secure_password
      - GF_USERS_ALLOW_SIGN_UP=false
      - GF_SERVER_ROOT_URL=https://grafana.example.com
      - GF_SMTP_ENABLED=true
      - GF_SMTP_HOST=smtp.gmail.com:587
      - GF_SMTP_USER=alerts@example.com
      - GF_SMTP_PASSWORD=***
      - GF_SMTP_FROM_ADDRESS=alerts@example.com
    volumes:
      - grafana-data:/var/lib/grafana
      - ./provisioning:/etc/grafana/provisioning
      - ./dashboards:/var/lib/grafana/dashboards
    restart: unless-stopped

  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=30d'
      - '--web.enable-lifecycle'

  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"
    volumes:
      - ./loki-config.yml:/etc/loki/config.yml
      - loki-data:/loki
    command: -config.file=/etc/loki/config.yml

  promtail:
    image: grafana/promtail:latest
    volumes:
      - /var/log:/var/log:ro
      - ./promtail-config.yml:/etc/promtail/config.yml
    command: -config.file=/etc/promtail/config.yml

  tempo:
    image: grafana/tempo:latest
    ports:
      - "3200:3200"
      - "4317:4317"    # OTLP gRPC
      - "4318:4318"    # OTLP HTTP
    volumes:
      - ./tempo-config.yml:/etc/tempo/config.yml
    command: -config.file=/etc/tempo/config.yml

volumes:
  grafana-data:
  prometheus-data:
  loki-data:
```

```bash
# ── KUBERNETES (Helm) ──
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

# Install Grafana
helm install grafana grafana/grafana \
    --namespace monitoring \
    --create-namespace \
    --set adminPassword=secure_password \
    --set persistence.enabled=true \
    --set persistence.size=10Gi \
    --set service.type=ClusterIP

# Install Loki
helm install loki grafana/loki-stack \
    --namespace monitoring \
    --set promtail.enabled=true \
    --set grafana.enabled=false    # Already installed

# Install Tempo
helm install tempo grafana/tempo \
    --namespace monitoring \
    --set persistence.enabled=true

# Install kube-prometheus-stack (Prometheus + Grafana + exporters)
helm install kube-prom prometheus-community/kube-prometheus-stack \
    --namespace monitoring \
    --set grafana.adminPassword=secure_password \
    --set prometheus.prometheusSpec.retention=30d
```

```bash
# ── UBUNTU/DEBIAN (Native) ──
sudo apt install -y apt-transport-https software-properties-common
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
echo "deb https://packages.grafana.com/oss/deb stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt update
sudo apt install grafana
sudo systemctl enable grafana-server
sudo systemctl start grafana-server
# Access: http://localhost:3000
```

---

## Data Sources

```yaml
# ── PROVISIONING (datasources.yaml) ──
# /etc/grafana/provisioning/datasources/datasources.yaml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
    jsonData:
      timeInterval: 15s
      httpMethod: POST

  - name: Loki
    type: loki
    access: proxy
    url: http://loki:3100
    editable: false
    jsonData:
      maxLines: 1000

  - name: Tempo
    type: tempo
    access: proxy
    url: http://tempo:3200
    editable: false
    jsonData:
      tracesToLogs:
        datasourceUid: loki
        tags: ['pod', 'namespace']
      serviceMap:
        datasourceUid: prometheus

  - name: PostgreSQL
    type: postgres
    url: postgres:5432
    database: myapp
    user: grafana_reader
    secureJsonData:
      password: ${PG_PASSWORD}
    jsonData:
      sslmode: disable
      maxOpenConns: 5
      maxIdleConns: 2

  - name: CloudWatch
    type: cloudwatch
    jsonData:
      defaultRegion: ap-southeast-1
      authType: keys
    secureJsonData:
      accessKey: ${AWS_ACCESS_KEY}
      secretKey: ${AWS_SECRET_KEY}

  - name: InfluxDB
    type: influxdb
    url: http://influxdb:8086
    database: myapp
    user: grafana
    secureJsonData:
      password: ${INFLUX_PASSWORD}
```

```bash
# ── ADD DATA SOURCE VIA API ──
curl -X POST http://admin:admin@localhost:3000/api/datasources \
    -H "Content-Type: application/json" \
    -d '{
        "name": "Prometheus",
        "type": "prometheus",
        "url": "http://prometheus:9090",
        "access": "proxy",
        "isDefault": true
    }'
```

---

## Dashboard

### Membuat Dashboard (JSON Model)

```json
{
    "dashboard": {
        "id": null,
        "uid": "k8s-overview",
        "title": "Kubernetes Overview",
        "tags": ["kubernetes", "infrastructure"],
        "timezone": "browser",
        "refresh": "30s",
        "time": { "from": "now-6h", "to": "now" },
        "panels": [
            {
                "id": 1,
                "title": "CPU Usage by Namespace",
                "type": "timeseries",
                "gridPos": { "h": 8, "w": 12, "x": 0, "y": 0 },
                "datasource": { "type": "prometheus", "uid": "prometheus" },
                "targets": [
                    {
                        "expr": "sum(rate(container_cpu_usage_seconds_total{container!=\"\"}[5m])) by (namespace)",
                        "legendFormat": "{{namespace}}",
                        "refId": "A"
                    }
                ],
                "fieldConfig": {
                    "defaults": {
                        "unit": "percent",
                        "min": 0,
                        "max": 100,
                        "thresholds": {
                            "steps": [
                                { "color": "green", "value": null },
                                { "color": "yellow", "value": 60 },
                                { "color": "red", "value": 80 }
                            ]
                        }
                    }
                }
            },
            {
                "id": 2,
                "title": "Memory Usage by Pod",
                "type": "timeseries",
                "gridPos": { "h": 8, "w": 12, "x": 12, "y": 0 },
                "datasource": { "type": "prometheus", "uid": "prometheus" },
                "targets": [
                    {
                        "expr": "sum(container_memory_working_set_bytes{container!=\"\"}) by (pod)",
                        "legendFormat": "{{pod}}",
                        "refId": "A"
                    }
                ],
                "fieldConfig": {
                    "defaults": { "unit": "bytes" }
                }
            },
            {
                "id": 3,
                "title": "Pod Status",
                "type": "stat",
                "gridPos": { "h": 4, "w": 6, "x": 0, "y": 8 },
                "datasource": { "type": "prometheus", "uid": "prometheus" },
                "targets": [
                    {
                        "expr": "sum(kube_pod_status_phase{phase=\"Running\"})",
                        "legendFormat": "Running",
                        "refId": "A"
                    }
                ]
            },
            {
                "id": 4,
                "title": "HTTP Request Rate",
                "type": "timeseries",
                "gridPos": { "h": 8, "w": 12, "x": 0, "y": 12 },
                "datasource": { "type": "prometheus", "uid": "prometheus" },
                "targets": [
                    {
                        "expr": "sum(rate(http_requests_total[5m])) by (status)",
                        "legendFormat": "{{status}}",
                        "refId": "A"
                    }
                ]
            },
            {
                "id": 5,
                "title": "P99 Latency",
                "type": "gauge",
                "gridPos": { "h": 4, "w": 6, "x": 12, "y": 8 },
                "datasource": { "type": "prometheus", "uid": "prometheus" },
                "targets": [
                    {
                        "expr": "histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))",
                        "refId": "A"
                    }
                ],
                "fieldConfig": {
                    "defaults": {
                        "unit": "s",
                        "min": 0,
                        "max": 5,
                        "thresholds": {
                            "steps": [
                                { "color": "green", "value": null },
                                { "color": "yellow", "value": 1 },
                                { "color": "red", "value": 3 }
                            ]
                        }
                    }
                }
            }
        ],
        "templating": {
            "list": [
                {
                    "name": "namespace",
                    "type": "query",
                    "datasource": { "type": "prometheus", "uid": "prometheus" },
                    "query": "label_values(kube_namespace_labels, namespace)",
                    "includeAll": true,
                    "multi": true,
                    "current": { "text": "All", "value": "$__all" }
                },
                {
                    "name": "pod",
                    "type": "query",
                    "datasource": { "type": "prometheus", "uid": "prometheus" },
                    "query": "label_values(kube_pod_info{namespace=~\"$namespace\"}, pod)",
                    "includeAll": true,
                    "multi": true,
                    "refresh": 2
                }
            ]
        }
    },
    "overwrite": true
}
```

### Dashboard Variables & Repeating Panels

```json
{
    "templating": {
        "list": [
            {
                "name": "datasource",
                "type": "datasource",
                "query": "prometheus",
                "current": { "text": "Prometheus", "value": "prometheus" }
            },
            {
                "name": "cluster",
                "type": "query",
                "datasource": "${datasource}",
                "query": "label_values(kube_node_info, cluster)",
                "includeAll": true,
                "multi": true
            },
            {
                "name": "namespace",
                "type": "query",
                "datasource": "${datasource}",
                "query": "label_values(kube_namespace_labels{cluster=~\"$cluster\"}, namespace)",
                "includeAll": true,
                "multi": true,
                "refresh": 2
            },
            {
                "name": "interval",
                "type": "interval",
                "options": ["5m", "15m", "1h", "6h"],
                "current": { "text": "5m", "value": "5m" }
            },
            {
                "name": "resolution",
                "type": "custom",
                "options": [
                    { "text": "1/1", "value": "1" },
                    { "text": "1/2", "value": "2" },
                    { "text": "1/5", "value": "5" }
                ],
                "current": { "text": "1/1", "value": "1" }
            }
        ]
    }
}
```

---

## Alerting

```yaml
# ── ALERT RULE (Grafana-managed) ──
apiVersion: 1
groups:
  - orgId: 1
    name: kubernetes-alerts
    folder: Kubernetes
    interval: 1m
    rules:
      - uid: high-cpu
        title: High CPU Usage
        condition: C
        data:
          - refId: A
            relativeTimeRange:
              from: 300
              to: 0
            datasourceUid: prometheus
            model:
              expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
              intervalMs: 1000
              maxDataPoints: 43200
              refId: A
          - refId: B
            relativeTimeRange:
              from: 300
              to: 0
            datasourceUid: __expr__
            model:
              type: threshold
              expression: A
              conditions:
                - evaluator:
                    type: gt
                    params: [85]
        noDataState: NoData
        execErrState: Error
        for: 5m
        annotations:
          summary: "High CPU usage on {{ $labels.instance }}"
          description: "CPU usage is {{ $value }}% for more than 5 minutes"
        labels:
          severity: warning
          team: sre

      - uid: pod-crashlooping
        title: Pod Crash Looping
        condition: C
        data:
          - refId: A
            datasourceUid: prometheus
            model:
              expr: rate(kube_pod_container_status_restarts_total[15m]) * 60 * 15
          - refId: B
            datasourceUid: __expr__
            model:
              type: threshold
              expression: A
              conditions:
                - evaluator:
                    type: gt
                    params: [0]
        for: 5m
        annotations:
          summary: "Pod {{ $labels.pod }} is crash looping"
        labels:
          severity: critical

      - uid: high-error-rate
        title: High Error Rate
        condition: C
        data:
          - refId: A
            datasourceUid: prometheus
            model:
              expr: sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m])) * 100
          - refId: B
            datasourceUid: __expr__
            model:
              type: threshold
              expression: A
              conditions:
                - evaluator:
                    type: gt
                    params: [5]
        for: 5m
        annotations:
          summary: "Error rate is {{ $value }}%"
        labels:
          severity: critical
          team: sre

      - uid: disk-space-low
        title: Disk Space Low
        condition: C
        data:
          - refId: A
            datasourceUid: prometheus
            model:
              expr: (1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100
          - refId: B
            datasourceUid: __expr__
            model:
              type: threshold
              expression: A
              conditions:
                - evaluator:
                    type: gt
                    params: [85]
        for: 10m
        annotations:
          summary: "Disk usage > 85% on {{ $labels.instance }}"
        labels:
          severity: warning
```

```yaml
# ── CONTACT POINTS ──
apiVersion: 1
contactPoints:
  - orgId: 1
    name: slack-alerts
    receivers:
      - uid: slack-webhook
        type: slack
        settings:
          url: https://hooks.slack.com/services/xxx/yyy/zzz
          title: '{{ .CommonLabels.alertname }}'
          text: '{{ .CommonAnnotations.summary }}'
          username: Grafana Alerts

  - orgId: 1
    name: pagerduty-critical
    receivers:
      - uid: pagerduty-key
        type: pagerduty
        settings:
          integrationKey: ${PAGERDUTY_KEY}
          severity: critical

  - orgId: 1
    name: email-team
    receivers:
      - uid: email-smtp
        type: email
        settings:
          addresses: team@example.com;sre@example.com
          singleEmail: false
```

```yaml
# ── NOTIFICATION POLICY ──
apiVersion: 1
policies:
  - orgId: 1
    receiver: slack-alerts
    group_by: ['alertname', 'namespace']
    group_wait: 30s
    group_interval: 5m
    repeat_interval: 4h
    routes:
      - receiver: pagerduty-critical
        matchers:
          - severity = critical
        continue: true
      - receiver: email-team
        matchers:
          - severity = warning
        group_wait: 5m
        repeat_interval: 24h
```

---

## Grafana Loki

```yaml
# loki-config.yml
auth_enabled: false

server:
  http_listen_port: 3100

common:
  path_prefix: /loki
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory

ingester:
  wal:
    enabled: true
    dir: /loki/wal
  lifecycler:
    ring:
      kvstore:
        store: inmemory
      replication_factor: 1
  chunk_idle_period: 1h
  max_chunk_age: 2h
  chunk_target_size: 1536000
  chunk_retain_period: 30s

schema_config:
  configs:
    - from: 2024-01-01
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h

storage_config:
  tsdb_shipper:
    active_index_directory: /loki/tsdb-index
    cache_location: /loki/tsdb-cache

limits_config:
  reject_old_samples: true
  reject_old_samples_max_age: 168h
  max_query_length: 721h
  max_query_parallelism: 32
  per_stream_rate_limit: 5MB
  per_stream_rate_limit_burst: 15MB

compactor:
  working_directory: /loki/compactor
  compaction_interval: 10m
  retention_enabled: true
  retention_delete_delay: 2h
  retention_delete_worker_count: 150

table_manager:
  retention_deletes_enabled: true
  retention_period: 336h    # 14 days
```

```yaml
# promtail-config.yml
server:
  http_listen_port: 9080

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: system
    static_configs:
      - targets: [localhost]
        labels:
          job: varlogs
          __path__: /var/log/*.log

  - job_name: kubernetes-pods
    kubernetes_sd_configs:
      - role: pod
    pipeline_stages:
      - docker: {}
      - json:
          expressions:
            level: level
            msg: msg
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_label_app]
        target_label: app
      - source_labels: [__meta_kubernetes_namespace]
        target_label: namespace
      - source_labels: [__meta_kubernetes_pod_name]
        target_label: pod
```

```logql
# ── LOKI QUERIES (LogQL) ──

# Basic log search
{job="varlogs"}

# Filter by label + text
{job="kubernetes-pods", namespace="production"} |= "error"

# JSON parsing
{job="kubernetes-pods", app="my-app"} | json | level="error"

# Line format
{job="kubernetes-pods"} | json | line_format "{{.level}}: {{.msg}}"

# Rate of logs
rate({job="kubernetes-pods", namespace="production"} |= "error" [5m])

# Aggregate with label
sum by (pod) (rate({job="kubernetes-pods"} |= "error" [5m]))

# Count over time
count_over_time({job="kubernetes-pods"} |= "panic" [1h])

# Bytes rate
bytes_over_time({job="kubernetes-pods", namespace="production"} [5m])

# Top error messages
topk(10, sum by (msg) (rate({job="kubernetes-pods"} |= "error" | json [5m])))
```

---

## Grafana Tempo

```yaml
# tempo-config.yml
server:
  http_listen_port: 3200

distributor:
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: 0.0.0.0:4317
        http:
          endpoint: 0.0.0.0:4318

ingester:
  max_block_duration: 5m

compactor:
  compaction:
    block_retention: 336h    # 14 days

storage:
  trace:
    backend: local
    local:
      path: /tmp/tempo/traces
    pool:
      max_workers: 100
      queue_depth: 10000

metrics_generator:
  registry:
    external_labels:
      source: tempo
  storage:
    path: /tmp/tempo/generator/wal
    remote_write:
      - url: http://prometheus:9090/api/v1/write
        send_exemplars: true
```

```yaml
# ── OpenTelemetry Collector Config ──
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 1s
    send_batch_size: 1024
  resource:
    attributes:
      - key: environment
        value: production
        action: upsert

exporters:
  otlp/tempo:
    endpoint: tempo:4317
    tls:
      insecure: true
  prometheus:
    endpoint: 0.0.0.0:8889

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch, resource]
      exporters: [otlp/tempo]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [prometheus]
```

---

## Grafana Mimir

```yaml
# mimir-config.yml (simplified)
multitenancy_enabled: false

blocks_storage:
  backend: filesystem
  filesystem:
    dir: /data/mimir/tsdb

compactor:
  data_dir: /data/mimir/compactor

distributor:
  ring:
    kvstore:
      store: memberlist

ingester:
  ring:
    kvstore:
      store: memberlist
    replication_factor: 1

ruler_storage:
  backend: filesystem
  filesystem:
    dir: /data/mimir/rules

server:
  http_listen_port: 9009

limits:
  max_global_series_per_user: 1500000
  max_global_series_per_metric: 0
  ingestion_rate: 10000
  ingestion_burst_size: 20000
```

---

## User Management & RBAC

```yaml
# ── ORGANIZATIONS ──
# Grafana supports multiple orgs for multi-tenancy
# Each org has its own dashboards, data sources, users

# ── TEAMS ──
# Create teams via UI or API
# Team: sre, team: developers, team: product

# ── ROLES ──
# Viewer: read-only dashboards
# Editor: create/edit dashboards, no admin
# Admin: full access to org
# Grafana Admin: super admin (all orgs)

# ── FOLDER PERMISSIONS ──
# Folder: Kubernetes → Team SRE: Editor, Team Devs: Viewer
# Folder: Business → Team Product: Editor, Team SRE: Viewer
```

```bash
# ── API: Create user ──
curl -X POST http://admin:admin@localhost:3000/api/admin/users \
    -H "Content-Type: application/json" \
    -d '{
        "name": "John Doe",
        "email": "john@example.com",
        "login": "john",
        "password": "secure_password",
        "OrgId": 1
    }'

# ── API: Add user to team ──
curl -X POST http://admin:admin@localhost:3000/api/teams/1/members \
    -H "Content-Type: application/json" \
    -d '{"userId": 2}'

# ── API: Set folder permissions ──
curl -X PUT http://admin:admin@localhost:3000/api/folders/my-folder/permissions \
    -H "Content-Type: application/json" \
    -d '[
        {"teamId": 1, "permission": 4},
        {"teamId": 2, "permission": 1},
        {"userId": 3, "permission": 2}
    ]'
# permission: 1=View, 2=Edit, 4=Admin
```

---

## Grafana CLI

```bash
# ── GRAFANACTL ──
grafana-cli --help

# Reset admin password
grafana-cli admin reset-admin-password new_password

# Install plugins
grafana-cli plugins install grafana-clock-panel
grafana-cli plugins install grafana-piechart-panel
grafana-cli plugins install grafana-worldmap-panel
grafana-cli plugins install grafana-github-datasource
grafana-cli plugins install redis-datasource

# List installed plugins
grafana-cli plugins ls

# Upgrade plugins
grafana-cli plugins update-all

# ── BACKUP ──
# Backup database (SQLite default)
cp /var/lib/grafana/grafana.db /backup/grafana.db

# Backup dashboards via API
curl -s http://admin:admin@localhost:3000/api/search | jq .

# Export dashboard
curl -s http://admin:admin@localhost:3000/api/dashboards/uid/my-dashboard \
    | jq '.dashboard' > dashboard.json

# Import dashboard
curl -X POST http://admin:admin@localhost:3000/api/dashboards/db \
    -H "Content-Type: application/json" \
    -d @dashboard.json
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────────┐
│                    GRAFANA BEST PRACTICES                         │
│                                                                   │
│  DASHBOARD DESIGN                                                 │
│  ✅ Use variables untuk dynamic filtering                       │
│  ✅ Group related panels logically                               │
│  ✅ Use stat/gauge untuk single values, timeseries untuk trends │
│  ✅ Set appropriate Y-axis min/max                               │
│  ✅ Use thresholds untuk visual alerting                        │
│  ✅ Add panel descriptions & documentation                      │
│  ✅ Use repeating panels untuk multi-instance                   │
│  ❌ Jangan terlalu banyak panels per dashboard (max ~20)        │
│                                                                   │
│  ALERTING                                                         │
│  ✅ Every alert must be actionable                               │
│  ✅ Set appropriate for duration (avoid flapping)               │
│  ✅ Group related alerts                                         │
│  ✅ Use labels untuk routing (severity, team)                   │
│  ✅ Test alert rules regularly                                   │
│  ✅ Document runbooks di alert annotations                      │
│  ❌ Jangan alert on everything — focus on user impact           │
│                                                                   │
│  DATA SOURCES                                                     │
│  ✅ Provision data sources via YAML (IaC)                       │
│  ✅ Use read-only DB user untuk Grafana                         │
│  ✅ Set appropriate scrape intervals                            │
│  ✅ Use query caching                                            │
│                                                                   │
│  PERFORMANCE                                                      │
│  ✅ Limit query time range                                       │
│  ✅ Use recording rules untuk expensive queries                 │
│  ✅ Set dashboard refresh appropriately (not too frequent)      │
│  ✅ Use Grafana Mimir untuk long-term metrics storage            │
│                                                                   │
│  SECURITY                                                         │
│  ✅ Enable authentication (SSO preferred)                        │
│  ✅ Use RBAC — least privilege                                  │
│  ✅ Disable anonymous access                                     │
│  ✅ Use HTTPS                                                    │
│  ✅ Audit user activity                                          │
│  ✅ Rotate API keys regularly                                    │
│                                                                   │
│  ORGANIZATION                                                     │
│  ✅ Use folders untuk organize dashboards                       │
│  ✅ Use teams untuk group access                                │
│  ✅ Use organizations untuk multi-tenancy                       │
│  ✅ Tag dashboards untuk searchability                          │
│  ✅ Version control dashboard JSON di Git                       │
└──────────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **Grafana Docs:** https://grafana.com/docs/grafana/latest
- **Grafana Tutorials:** https://grafana.com/tutorials
- **Grafana Dashboards Gallery:** https://grafana.com/grafana/dashboards
- **LogQL (Loki):** https://grafana.com/docs/loki/latest/logql
- **PromQL (Mimir/Prometheus):** https://prometheus.io/docs/prometheus/latest/querying/basics
- **Grafana Cloud:** https://grafana.com/products/cloud

---

*Dibuat: 2026-06-16*
