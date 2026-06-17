# SRE — Site Reliability Engineering

> Dokumentasi SRE lengkap: konsep, SLI/SLO/SLA, error budget, observability, incident response, dan best practices.

## Daftar Isi

- [Apa itu SRE?](#apa-itu-sre)
- [Konsep Inti](#konsep-inti)
- [SLI / SLO / SLA](#sli--slo--sla)
- [Error Budget](#error-budget)
- [Observability](#observability)
  - [Metrics](#metrics)
  - [Logs](#logs)
  - [Traces](#traces)
- [Incident Response](#incident-response)
- [Toil Reduction](#toil-reduction)
- [Chaos Engineering](#chaos-engineering)
- [Production Readiness](#production-readiness)
- [SRE Tools](#sre-tools)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## Apa itu SRE?

**Site Reliability Engineering (SRE)** adalah disiplin engineering yang menerapkan **software engineering practices pada operations problems**. Diciptakan oleh Google pada tahun 2003.

```
┌──────────────────────────────────────────────────────────────┐
│                   PHILOSOPHY SRE                              │
│                                                               │
│  "SRE is what happens when you ask a software engineer      │
│   to design an operations team."                              │
│                                   — Ben Treynor, Google     │
│                                                               │
│  → Treat operations as a software problem                   │
│  → Automate everything that can be automated                │
│  → Measure everything (SLI/SLO)                              │
│  → Accept failure as normal                                  │
│  → Blameless postmortems                                     │
└──────────────────────────────────────────────────────────────┘
```

### SRE vs DevOps vs Platform Engineering

| Aspek | DevOps | SRE | Platform Engineering |
|---|---|---|---|
| **Focus** | Culture & collaboration | Reliability & automation | Internal developer platform |
| **Goal** | Fast & safe delivery | Reliable systems | Developer productivity |
| **Approach** | Shared responsibility | Software engineering for ops | Self-service platform |
| **Tools** | CI/CD, IaC | SLO, monitoring, automation | IDP, golden paths |

---

## Konsep Inti

```
┌──────────────────────────────────────────────────────────────┐
│                    SRE PRINCIPLES                             │
│                                                               │
│  1. SERVICE LEVEL OBJECTIVES (SLO)                           │
│     Define reliability targets based on user needs           │
│     "99.9% availability" means ~8.7 hours downtime/year    │
│                                                               │
│  2. ERROR BUDGET                                              │
│     SLO 99.9% → 0.1% error budget = ~43 min/month          │
│     Kalau budget habis → freeze releases, focus on reliability│
│                                                               │
│  3. ELIMINATE TOIL                                            │
│     Automate repetitive manual work                          │
│     Target: < 50% of time on toil                            │
│                                                               │
│  4. MONITOR EVERYTHING                                        │
│     4 Golden Signals: Latency, Traffic, Errors, Saturation  │
│     RED Method: Rate, Errors, Duration                       │
│     USE Method: Utilization, Saturation, Errors              │
│                                                               │
│  5. RELIABILITY VIA AUTOMATION                               │
│     Self-healing systems                                      │
│     Automated rollouts & rollbacks                           │
│     Capacity planning automation                             │
│                                                               │
│  6. BLEMORTEMS                                               │
│     Focus on process, not people                             │
│     What went wrong → how to prevent → action items         │
│                                                               │
│  7. SHARED OWNERSHIP                                          │
│     "You build it, you run it"                               │
│     Dev + SRE collaborate on reliability                     │
└──────────────────────────────────────────────────────────────┘
```

---

## SLI / SLO / SLA

### Definisi

```
┌──────────────────────────────────────────────────────────────┐
│              SLI vs SLO vs SLA                                │
│                                                               │
│  SLI (Service Level Indicator)                               │
│  → Measurement aktual (real data)                            │
│  → "99.95% of requests succeeded in the last 30 days"       │
│                                                               │
│  SLO (Service Level Objective)                               │
│  → Target internal (jangan bikin SLA lebih ketat dari SLO)   │
│  → "Target: 99.9% availability"                              │
│                                                               │
│  SLA (Service Level Agreement)                               │
│  → Contractual promise ke customer (ada penalty)             │
│  → "We guarantee 99.9%, credit if we miss"                   │
│                                                               │
│  CONTOH:                                                      │
│  SLI: 99.95% (current measurement)                           │
│  SLO: 99.9% (internal target)                                │
│  SLA: 99.5% (contractual, with 10% credit if breached)       │
│                                                               │
│  SLA harus LEBIH LONGGAR dari SLO supaya ada buffer          │
└──────────────────────────────────────────────────────────────┘
```

### Availability Table

```
┌──────────────────────────────────────────────────────────────┐
│              AVAILABILITY DOWNTIME TABLE                      │
│                                                               │
│  Availability   │ Per Year   │ Per Month  │ Per Week         │
│  ───────────────────────────────────────────────────────────│
│  99%            │ 3.65 days  │ 7.3 hours  │ 1.68 hours      │
│  99.9%          │ 8.76 hours │ 43.8 min   │ 10.1 min        │
│  99.95%         │ 4.38 hours │ 21.9 min   │ 5.04 min        │
│  99.99%         │ 52.6 min   │ 4.38 min   │ 1.01 min        │
│  99.999%        │ 5.26 min   │ 26.3 sec   │ 6.05 sec        │
│  99.9999%       │ 31.5 sec   │ 2.63 sec   │ 0.60 sec        │
└──────────────────────────────────────────────────────────────┘
```

### SLI Examples

```promql
# ── AVAILABILITY SLI ──
# Percentage of successful requests
sum(rate(http_requests_total{status!~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
* 100

# ── LATENCY SLI ──
# Percentage of requests under 200ms
sum(rate(http_request_duration_seconds_bucket{le="0.2"}[5m]))
/
sum(rate(http_request_duration_seconds_count[5m]))
* 100

# ── THROUGHPUT SLI ──
# Requests per second
sum(rate(http_requests_total[5m]))

# ── ERROR RATE ──
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
* 100
```

```yaml
# SLO definition (Prometheus recording rules)
groups:
  - name: slo-rules
    rules:
      # Availability SLO: 99.9%
      - record: slo:availability:ratio_rate5m
        expr: |
          sum(rate(http_requests_total{status!~"5.."}[5m]))
          /
          sum(rate(http_requests_total[5m]))

      # Latency SLO: 99% of requests < 200ms
      - record: slo:latency:p99_under_200ms
        expr: |
          sum(rate(http_request_duration_seconds_bucket{le="0.2"}[5m]))
          /
          sum(rate(http_request_duration_seconds_count[5m]))

      # Error budget remaining
      - record: slo:error_budget:remaining
        expr: |
          1 - (
            1 - slo:availability:ratio_rate30d
          ) / (1 - 0.999)  # 0.999 = 99.9% SLO
```

---

## Error Budget

```
┌──────────────────────────────────────────────────────────────────┐
│                       ERROR BUDGET                                │
│                                                                   │
│  SLO: 99.9% availability                                        │
│  Error Budget: 0.1% = ~43.8 minutes/month                       │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                                                            │  │
│  │  100% ┤──────────────────────────────────────              │  │
│  │       │                                     ╱              │  │
│  │       │                                   ╱                │  │
│  │       │                                 ╱                  │  │
│  │       │                               ╱                    │  │
│  │       │                             ╱                      │  │
│  │   50% ┤──────────────────────────╱──────── Budget Used     │  │
│  │       │                         ╱                          │  │
│  │       │                       ╱                            │  │
│  │       │                     ╱                              │  │
│  │       │                   ╱                                │  │
│  │    0% ┤─────────────────╱──────────────── Budget Exhausted │  │
│  │       └────────────────────────────────────────────────────│  │
│  │       Week 1    Week 2    Week 3    Week 4                │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  KALAU BUDGET MASIH BANYAK (>50%):                               │
│  → OK untuk ship features, lelucha berexperiment                │
│  → Accept some risk                                               │
│                                                                   │
│  KALAU BUDGET MENIPIS (<25%):                                    │
│  → Slow down releases                                             │
│  → Focus on reliability work                                     │
│  → Add canary deployments                                        │
│                                                                   │
│  KALAU BUDGET HABIS (0%):                                        │
│  → FREEZE all non-critical releases                              │
│  → All hands on reliability                                      │
│  → Only bug fixes & reliability improvements                     │
│  → Budget resets monthly/quarterly                               │
└──────────────────────────────────────────────────────────────────┘
```

```promql
# Error Budget Calculations

# Budget remaining (as percentage)
(1 - (1 - slo:availability:ratio_rate30d) / (1 - 0.999)) * 100

# Budget burn rate
# How fast we're consuming the budget
# Burn rate > 1 = will exhaust budget before period ends

# Time to exhaust budget (hours)
(1 - 0.999) / (1 - slo:availability:ratio_rate5m) * 730
# 730 = hours in a month
```

---

## Observability

### The Three Pillars

```
┌──────────────────────────────────────────────────────────────────┐
│                  OBSERVABILITY PILLARS                            │
│                                                                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │   METRICS   │  │    LOGS     │  │   TRACES    │              │
│  │             │  │             │  │             │              │
│  │ Numerical   │  │ Text events │  │ Request     │              │
│  │ time-series │  │ with context│  │ flow across │              │
│  │             │  │             │  │ services    │              │
│  │ "How much?" │  │ "What       │  │ "Where is   │              │
│  │ "How fast?" │  │  happened?" │  │  the slow   │              │
│  │             │  │             │  │  part?"     │              │
│  │             │  │             │  │             │              │
│  │ Prometheus  │  │ ELK / Loki  │  │ Jaeger /    │              │
│  │ Datadog     │  │ Datadog     │  │ Zipkin /    │              │
│  │ CloudWatch  │  │ Splunk      │  │ Tempo       │              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
└──────────────────────────────────────────────────────────────────┘
```

### Four Golden Signals

```
┌──────────────────────────────────────────────────────────────────┐
│                  FOUR GOLDEN SIGNALS                              │
│                                                                   │
│  1. LATENCY                                                       │
│     Time to serve a request                                       │
│     → Track P50, P95, P99                                        │
│     → Separate successful vs failed request latency               │
│                                                                   │
│  2. TRAFFIC                                                       │
│     Demand on the system                                          │
│     → Requests per second                                        │
│     → Bandwidth consumption                                       │
│     → Concurrent users                                            │
│                                                                   │
│  3. ERRORS                                                        │
│     Rate of failed requests                                       │
│     → HTTP 5xx rate                                               │
│     → Application errors                                          │
│     → Failed health checks                                        │
│                                                                   │
│  4. SATURATION                                                    │
│     How "full" is the system                                      │
│     → CPU, Memory, Disk, Network utilization                     │
│     → Queue depth                                                 │
│     → Connection pool usage                                       │
└──────────────────────────────────────────────────────────────────┘
```

### RED vs USE Method

```
RED Method (per service):
  Rate    → Requests per second
  Errors  → Failed requests per second
  Duration → Request latency distribution

USE Method (per resource):
  Utilization → % of resource used (CPU %, Memory %)
  Saturation  → Queue length, wait time
  Errors      → Error count (disk errors, network errors)
```

### Metrics with Prometheus

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "alert-rules.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager:9093"]

scrape_configs:
  - job_name: "prometheus"
    static_configs: [{ targets: ["localhost:9090"] }]

  - job_name: "node-exporter"
    static_configs: [{ targets: ["node-exporter:9100"] }]

  - job_name: "app"
    static_configs: [{ targets: ["app:3000"] }]
    metrics_path: /metrics
```

```yaml
# alert-rules.yml
groups:
  - name: slo-alerts
    rules:
      # Error budget burn rate alert
      - alert: ErrorBudgetBurnRateHigh
        expr: |
          (
            1 - (
              sum(rate(http_requests_total{status!~"5.."}[1h]))
              / sum(rate(http_requests_total[1h]))
            )
          ) / (1 - 0.999) > 14.4
        for: 5m
        labels:
          severity: critical
          team: sre
        annotations:
          summary: "High error budget burn rate"
          description: "Error budget burn rate is {{ $value }}x — will exhaust budget in < 6 hours"

      # High latency
      - alert: HighLatency
        expr: |
          histogram_quantile(0.99,
            sum(rate(http_request_duration_seconds_bucket[5m])) by (le)
          ) > 2
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "P99 latency > 2 seconds"

      # High error rate
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
          / sum(rate(http_requests_total[5m])) > 0.01
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Error rate > 1%"

      # Pod crash looping
      - alert: PodCrashLooping
        expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Pod {{ $labels.pod }} is crash looping"

      # High CPU
      - alert: HighCPU
        expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 85
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "CPU usage > 85% for 10 minutes"

      # High memory
      - alert: HighMemory
        expr: (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100 > 90
        for: 10m
        labels:
          severity: critical
        annotations:
          summary: "Memory usage > 90%"

      # Disk space
      - alert: DiskSpaceLow
        expr: (1 - node_filesystem_avail_bytes / node_filesystem_size_bytes) * 100 > 85
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Disk usage > 85% on {{ $labels.instance }}"
```

### Distributed Tracing

```ts
// OpenTelemetry setup (Node.js)
import { NodeSDK } from "@opentelemetry/sdk-node";
import { JaegerExporter } from "@opentelemetry/exporter-jaeger";
import { getNodeAutoInstrumentations } from "@opentelemetry/auto-instrumentations-node";

const sdk = new NodeSDK({
    traceExporter: new JaegerExporter({
        endpoint: "http://jaeger:14268/api/traces",
    }),
    instrumentations: [getNodeAutoInstrumentations()],
});

sdk.start();

// Manual span
import { trace } from "@opentelemetry/api";

const tracer = trace.getTracer("order-service");

async function processOrder(orderId: string) {
    return tracer.startActiveSpan("process-order", async (span) => {
        span.setAttribute("order.id", orderId);

        try {
            const order = await getOrder(orderId);
            span.setAttribute("order.total", order.total);

            await processPayment(order);
            await sendNotification(order);

            span.setStatus({ code: SpanStatusCode.OK });
            return order;
        } catch (error) {
            span.setStatus({ code: SpanStatusCode.ERROR, message: error.message });
            span.recordException(error);
            throw error;
        } finally {
            span.end();
        }
    });
}
```

---

## Incident Response

```
┌──────────────────────────────────────────────────────────────────┐
│                  INCIDENT RESPONSE PROCESS                        │
│                                                                   │
│  1. DETECT                                                        │
│     Alert fires → PagerDuty/Slack notification                   │
│     On-call engineer acknowledges                                 │
│                                                                   │
│  2. TRIAGE (0-5 min)                                             │
│     Assess severity: SEV1 / SEV2 / SEV3                          │
│     SEV1: Complete outage, data loss → all hands on deck         │
│     SEV2: Degraded service, workaround exists → on-call handles  │
│     SEV3: Minor issue, no user impact → fix in next sprint       │
│                                                                   │
│  3. MITIGATE (5-30 min)                                          │
│     Stop the bleeding first                                       │
│     Rollback deployment?                                          │
│     Scale up?                                                     │
│     Feature flag off?                                             │
│     Failover to DR?                                               │
│                                                                   │
│  4. RESOLVE                                                       │
│     Root cause fix                                                │
│     Verify fix works                                              │
│     Monitor for recurrence                                        │
│                                                                   │
│  5. POST-INCIDENT (within 48 hours)                              │
│     Blameless postmortem                                          │
│     Timeline of events                                            │
│     Root cause analysis (5 Whys)                                  │
│     Action items with owners & deadlines                         │
└──────────────────────────────────────────────────────────────────┘
```

### Incident Severity Levels

```
┌──────────────────────────────────────────────────────────────────┐
│                  SEVERITY LEVELS                                  │
│                                                                   │
│  SEV1 — Critical                                                  │
│  → Complete service outage                                        │
│  → Data loss or corruption                                        │
│  → Security breach                                                │
│  → Response: < 15 min, all hands, war room                      │
│  → Communication: Every 30 min to stakeholders                   │
│                                                                   │
│  SEV2 — High                                                      │
│  → Significant degradation                                        │
│  → No workaround available                                        │
│  → Response: < 30 min, on-call engineer                          │
│  → Communication: Every 1 hour                                   │
│                                                                   │
│  SEV3 — Medium                                                    │
│  → Minor degradation, workaround exists                          │
│  → Response: < 2 hours, during business hours                    │
│  → Communication: Daily update                                   │
│                                                                   │
│  SEV4 — Low                                                       │
│  → Cosmetic issues, minor bugs                                   │
│  → Response: Next sprint                                          │
│  → Communication: Weekly update                                  │
└──────────────────────────────────────────────────────────────────┘
```

### Blameless Postmortem Template

```markdown
# Postmortem: [Incident Title]

**Date:** 2024-06-15
**Severity:** SEV2
**Duration:** 45 minutes (14:30 - 15:15 UTC)
**Author:** John Doe
**Status:** Draft

## Summary
Payment service was unavailable for 45 minutes due to database connection
exhaustion, affecting ~10,000 users who couldn't complete purchases.

## Impact
- 10,000 users unable to complete purchases
- Estimated $50,000 revenue loss
- 500 support tickets created

## Timeline (UTC)
- 14:25 — Deployment v2.3.0 to production
- 14:28 — Error rate spike detected by monitoring
- 14:30 — Alert fired, on-call acknowledged
- 14:35 — Identified database connection pool exhaustion
- 14:40 — Attempted to increase connection limit — didn't help
- 14:50 — Rolled back to v2.2.0
- 14:55 — Error rate returned to normal
- 15:15 — All systems green, incident closed

## Root Cause
Deployment v2.3.0 introduced a bug where database connections were not
being released back to the pool. Over time, all connections were exhausted,
causing new requests to fail with "too many connections" errors.

## Contributing Factors
1. Connection leak in new payment processing code
2. No connection pool monitoring/alerting
3. Deployment didn't include canary phase

## What Went Well
- Alert fired within 3 minutes
- Rollback was fast (5 minutes)
- Clear communication to stakeholders

## What Went Wrong
- No canary deployment for payment service
- Connection pool metrics not monitored
- Load testing didn't catch the leak

## Action Items
| Action | Owner | Deadline | Priority |
|--------|-------|----------|----------|
| Add connection pool monitoring | Jane | 2024-06-22 | P0 |
| Implement canary deployments for payment | Bob | 2024-06-29 | P0 |
| Add connection leak detection to CI | Alice | 2024-07-06 | P1 |
| Update runbook for DB connection issues | John | 2024-06-20 | P1 |
```

---

## Toil Reduction

```
┌──────────────────────────────────────────────────────────────────┐
│                    TOIL MANAGEMENT                                │
│                                                                   │
│  TOIL = Repetitive, manual, automatable operational work         │
│                                                                   │
│  EXAMPLES OF TOIL:                                                │
│  ❌ Manually restarting failed services                          │
│  ❌ Manually scaling up/down                                     │
│  ❌ Manually rotating certificates                               │
│  ❌ Manually running database migrations                         │
│  ❌ Manually cleaning up old resources                           │
│  ❌ Manually responding to the same alert repeatedly             │
│  ❌ Manually provisioning new environments                       │
│                                                                   │
│  SRE TARGET: < 50% of time on toil                              │
│  Remaining > 50% on engineering work                             │
│                                                                   │
│  HOW TO REDUCE TOIL:                                              │
│  1. Identify — track time spent on repetitive tasks             │
│  2. Measure — quantify toil (hours/week)                        │
│  3. Automate — write scripts, use IaC, self-healing            │
│  4. Eliminate — remove the need for the task entirely            │
│                                                                   │
│  AUTOMATION EXAMPLES:                                             │
│  → Auto-restart failed pods (Kubernetes)                        │
│  → Auto-scaling (HPA/VPA)                                       │
│  → Auto certificate rotation (cert-manager)                     │
│  → Auto database backup (cron jobs)                             │
│  → Auto cleanup (TTL controllers)                               │
│  → Self-healing (liveness probes + restart policy)              │
│  → ChatOps (Slack bot for common operations)                    │
└──────────────────────────────────────────────────────────────────┘
```

---

## Chaos Engineering

```
┌──────────────────────────────────────────────────────────────────┐
│                   CHAOS ENGINEERING                               │
│                                                                   │
│  "The only way to build confidence in your system's ability      │
│   to withstand turbulent conditions is to test it."              │
│                                                                   │
│  PRINCIPLES:                                                      │
│  1. Build a hypothesis about steady state                        │
│  2. Introduce real-world failure scenarios                       │
│  3. Run experiments in production (with safety)                  │
│  4. Minimize blast radius                                        │
│  5. Automate experiments to run continuously                     │
│                                                                   │
│  EXPERIMENT TYPES:                                                │
│                                                                   │
│  Infrastructure:                                                  │
│  → Kill random pods                                              │
│  → Terminate nodes                                               │
│  → Network partition between services                            │
│  → Fill up disk / memory                                         │
│  → CPU stress                                                    │
│                                                                   │
│  Application:                                                     │
│  → Inject latency between services                               │
│  → Return errors from dependencies                               │
│  → Database failover                                             │
│  → Cache eviction                                                 │
│  → Clock skew                                                    │
│                                                                   │
│  TOOLS:                                                           │
│  → Chaos Monkey (Netflix)                                        │
│  → Litmus (Kubernetes-native)                                    │
│  → Gremlin (commercial)                                          │
│  → AWS Fault Injection Simulator                                 │
│  → Chaos Mesh (Kubernetes)                                       │
└──────────────────────────────────────────────────────────────────┘
```

```yaml
 # Litmus Chaos Experiment — Pod Kill
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: pod-kill
  namespace: litmus
spec:
  appinfo:
    appns: production
    applabel: "app=my-app"
    appkind: deployment
  chaosServiceAccount: litmus-admin
  experiments:
    - name: pod-delete
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: "30"
            - name: CHAOS_INTERVAL
              value: "10"
            - name: FORCE
              value: "false"
            - name: PODS_AFFECTED_PERC
              value: "25"
```

---

## Production Readiness

```
┌──────────────────────────────────────────────────────────────────┐
│               PRODUCTION READINESS CHECKLIST                      │
│                                                                   │
│  RELIABILITY                                                      │
│  □ SLOs defined and measured                                     │
│  □ Error budget policy in place                                  │
│  □ Health checks (liveness + readiness)                          │
│  □ Graceful shutdown handling                                    │
│  □ Circuit breakers for external dependencies                    │
│  □ Retry with exponential backoff                                │
│  □ Timeout on all external calls                                 │
│                                                                   │
│  OBSERVABILITY                                                    │
│  □ Metrics: 4 Golden Signals tracked                             │
│  □ Logs: structured, correlated with trace IDs                   │
│  □ Traces: distributed tracing enabled                           │
│  □ Alerts: actionable, with runbooks                             │
│  □ Dashboards: key metrics visible                               │
│                                                                   │
│  SCALABILITY                                                      │
│  □ Horizontal scaling configured (HPA)                           │
│  □ Database connection pooling                                   │
│  □ Caching strategy implemented                                  │
│  □ Rate limiting in place                                        │
│  □ Load testing completed                                        │
│                                                                   │
│  SECURITY                                                         │
│  □ Secrets management (not in code)                              │
│  □ Network policies / security groups                            │
│  □ Input validation                                              │
│  □ Authentication & authorization                                │
│  □ Dependency vulnerability scanning                             │
│                                                                   │
│  DEPLOYMENT                                                       │
│  □ CI/CD pipeline with automated tests                           │
│  □ Canary / blue-green deployment                                │
│  □ Automated rollback capability                                 │
│  □ Database migration strategy                                   │
│  □ Feature flags for gradual rollout                             │
│                                                                   │
│  INCIDENT RESPONSE                                                │
│  □ On-call rotation defined                                      │
│  □ Runbooks for common failures                                  │
│  □ Incident severity levels defined                              │
│  □ Communication channels established                            │
│  □ Postmortem process in place                                   │
│                                                                   │
│  DOCUMENTATION                                                    │
│  □ Architecture diagram                                          │
│  □ API documentation                                             │
│  □ Runbooks for common operations                                │
│  □ Onboarding guide for new engineers                            │
└──────────────────────────────────────────────────────────────────┘
```

---

## SRE Tools

```
┌──────────────────────────────────────────────────────────────────┐
│                     SRE TOOLING                                   │
│                                                                   │
│  MONITORING & ALERTING                                           │
│  Prometheus + Grafana    → Metrics & dashboards                  │
│  Datadog                 → Full-stack observability              │
│  New Relic               → APM + infrastructure                 │
│  PagerDuty               → Incident management & on-call        │
│  Opsgenie                → Alert routing & escalation            │
│                                                                   │
│  LOGGING                                                         │
│  ELK Stack               → Elasticsearch + Logstash + Kibana    │
│  Loki + Grafana          → Lightweight log aggregation           │
│  Splunk                  → Enterprise log management             │
│                                                                   │
│  TRACING                                                         │
│  Jaeger                  → Open-source distributed tracing       │
│  Zipkin                  → Lightweight tracing                   │
│  Tempo + Grafana         → Trace storage & visualization         │
│                                                                   │
│  INFRASTRUCTURE                                                   │
│  Terraform               → Infrastructure as Code                │
│  Kubernetes              → Container orchestration               │
│  Ansible                 → Configuration management              │
│                                                                   │
│  INCIDENT MANAGEMENT                                             │
│  PagerDuty               → On-call & incident response           │
│  FireHydrant             → Incident management platform          │
│  Rootly                  → Incident response in Slack            │
│  Jira Service Management → Incident tracking                     │
│                                                                   │
│  CHAOS ENGINEERING                                               │
│  Litmus                  → Kubernetes chaos engineering          │
│  Chaos Mesh              → Cloud-native chaos                    │
│  Gremlin                 → Commercial chaos platform             │
│                                                                   │
│  RUNBOOKS & DOCS                                                 │
│  Notion / Confluence     → Runbook documentation                 │
│  GitBook                 → Technical documentation               │
│  Backstage               → Developer portal                      │
└──────────────────────────────────────────────────────────────────┘
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────────┐
│                    SRE BEST PRACTICES                             │
│                                                               │
│  1. DEFINE SLOs FOR EVERY USER-FACING SERVICE                  │
│     → Based on user needs, not internal metrics                │
│     → Review SLOs quarterly                                    │
│                                                               │
│  2. IMPLEMENT ERROR BUDGET POLICY                              │
│     → Budget exhausted → freeze releases                       │
│     → Budget healthy → ship features                          │
│     → Make it a team decision, not just SRE                   │
│                                                               │
│  3. AUTOMATE TOIL AGGRESSIVELY                                 │
│     → Target < 50% toil                                        │
│     → Track toil metrics                                       │
│     → Prioritize automation projects                          │
│                                                               │
│  4. BLEMORTEMS FOR EVERY INCIDENT                              │
│     → Within 48 hours of incident                             │
│     → Focus on process, not blame                             │
│     → Action items with owners & deadlines                    │
│                                                               │
│  5. PRACTICE CHAOS ENGINEERING                                 │
│     → Start small (kill pods)                                  │
│     → Increase scope gradually                                 │
│     → Run in production with safety controls                   │
│                                                               │
│  6. EVERY ALERT MUST BE ACTIONABLE                             │
│     → If alert fires, someone must do something                │
│     → No "informational" alerts that are ignored               │
│     → Every alert has a runbook                               │
│                                                               │
│  7. DESIGN FOR FAILURE                                         │
│     → Assume everything will fail                             │
│     → Circuit breakers, retries, timeouts                     │
│     → Graceful degradation                                     │
│     → Multi-region / multi-AZ                                  │
│                                                               │
│  8. SHARE ON-CALL ACROSS TEAMS                                 │
│     → Developers share on-call with SRE                       │
│     → "You build it, you run it"                               │
│     → Reduces handoffs, improves ownership                    │
│                                                               │
│  9. CAPACITY PLANNING                                          │
│     → Plan for 2-3x current load                              │
│     → Regular load testing                                     │
│     → Auto-scaling as safety net, not primary strategy        │
│                                                               │
│  10. DOCUMENT EVERYTHING                                       │
│      → Runbooks for common scenarios                           │
│      → Architecture decision records (ADRs)                    │
│      → Postmortem database (searchable)                       │
│      → Onboarding guides                                       │
└──────────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **Google SRE Books (free):** https://sre.google/books
  - Site Reliability Engineering
  - The Site Reliability Workbook
- **Implementing Service Level Objectives:** https://sre.google/sre-book/implementing-slos
- **PagerDuty Incident Response:** https://response.pagerduty.com
- **Chaos Engineering:** https://principlesofchaos.org
- **SRE Weekly:** https://sreweekly.com
- **Awesome SRE:** https://github.com/dastergon/awesome-sre

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
