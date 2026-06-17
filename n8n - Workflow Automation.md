# n8n — Workflow Automation

> Dokumentasi lengkap tentang n8n: konsep, instalasi, nodes, workflows, dan use cases automation.

## Daftar Isi

- [Apa itu n8n?](#apa-itu-n8n)
- [Sejarah](#sejarah)
- [Kenapa n8n?](#kenapa-n8n)
- [Arsitektur n8n](#arsitektur-n8n)
- [Instalasi](#instalasi)
- [Konsep Inti](#konsep-inti)
  - [Workflows](#workflows)
  - [Nodes](#nodes)
  - [Connections](#connections)
  - [Triggers](#triggers)
  - [Expressions](#expressions)
  - [Credentials](#credentials)
- [Node Categories](#node-categories)
  - [Trigger Nodes](#trigger-nodes)
  - [Action Nodes](#action-nodes)
  - [Data Transformation Nodes](#data-transformation-nodes)
  - [Core Nodes](#core-nodes)
- [Contoh Workflows](#contoh-workflows)
- [Self-Hosting Production](#self-hosting-production)
- [n8n vs Alternatif](#n8n-vs-alternatif)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## Apa itu n8n?

**n8n** (pronounced "n-eight-n") adalah **open-source workflow automation tool** yang berbasis **node-based visual workflow editor**. Mirip Zapier/Make (Integromat), tapi bisa **self-hosted** — artinya data lu tetap di server lu.

```
┌─────────────────────────────────────────────────────────┐
│                      n8n                                 │
│                                                          │
│   ┌──────┐      ┌──────┐      ┌──────┐      ┌──────┐   │
│   │Trigger│────▶│ Node │────▶│ Node │────▶│ Node │   │
│   │ Node  │      │  A   │      │  B   │      │  C   │   │
│   └──────┘      └──────┘      └──────┘      └──────┘   │
│                                                          │
│   "Ketika trigger terjadi,                            │
│    jalankan action yang diurutkan dalam nodes"        │
└─────────────────────────────────────────────────────────┘
```

### Karakteristik

| Aspek | Detail |
|---|---|
| **Lisensi** | Fair-code (n8n Source Available License) |
| **Dikembangkan oleh** | n8n.io (Jan Oberhauser) |
| **Bahasa** | TypeScript / Node.js |
| **Frontend** | Vue.js |
| **Database** | PostgreSQL / SQLite / MySQL |
| **Deployment** | Self-hosted atau Cloud |
| **Integrasi** | 400+ built-in integrations |

---

## Sejarah

```
┌──────────────────────────────────────────────────────┐
│ 2019  — Jan Oberhauser memulai n8n                  │
│         "node nod eof" (end of flow)                 │
│         Fokus: self-hosted, developer-friendly       │
│                                                      │
│ 2020  — Open source, cepat mendapat traction         │
│         Komunitas mulai berkembang                    │
│                                                      │
│ 2021  — 100+ integrations                            │
│         Enterprise features ditambahkan               │
│         Raised seed funding                           │
│                                                      │
│ 2022  — Custom nodes dukungan penuh                  │
│         AI/ML integrations                            │
│         $55M Series B                                 │
│                                                      │
│ 2023  — Workflow templates marketplace               │
│         Advanced error handling                       │
│         Execution data retention controls             │
│                                                      │
│ 2024+ — AI nodes, LangChain integration              │
│         Enterprise SSO, LDAP                          │
│         Multi-instance / scaling                      │
└──────────────────────────────────────────────────────┘
```

---

## Kenapa n8n?

### vs Zapier / Make

| Aspek | n8n | Zapier | Make |
|---|---|---|---|
| **Self-hosting** | ✅ Yes | ❌ No | ❌ No |
| **Data privacy** | ✅ Data di server lu | ❌ Data di cloud mereka | ❌ Data di cloud mereka |
| **Price** | Free (self-hosted) | Limited free tier | Limited free tier |
| **Custom code** | ✅ JavaScript/Python | ❌ Limited | ✅ Limited |
| **Custom nodes** | ✅ Full custom nodes | ❌ No | ❌ No |
| **Execution limit** | Unlimited (own infra) | Limited per plan | Limited per plan |
| **Complexity** | Medium | Low | Medium |
| **Learning curve** | Medium | Low | Medium |

### Keunggulan n8n

```
✅ Self-hosted — data tetap di infra lu
✅ Fair-code — source available, bisa modifikasi
✅ 400+ built-in integrations
✅ Custom nodes — bikin integration sendiri dengan code
✅ Branching & conditional logic (IF, Switch)
✅ Error handling per node
✅ Webhook triggers
✅ API call ke service apapun (HTTP Request node)
✅ Execute custom JavaScript/Code
✅ Community nodes (npm packages)
```

---

## Arsitektur n8n

```
┌──────────────────────────────────────────────────────────────┐
│                     n8n ARCHITECTURE                          │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐     │
│  │                   n8n Editor (UI)                    │     │
│  │                   Vue.js / Browser                   │     │
│  └──────────────────────────┬──────────────────────────┘     │
│                             │ REST API                       │
│  ┌──────────────────────────▼──────────────────────────┐     │
│  │                  n8n Server (Node.js)                │     │
│  │                                                       │     │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐    │     │
│  │  │ Workflow   │  │ Execution  │  │ Webhook     │    │     │
│  │  │ Manager    │  │ Engine     │  │ Handler     │    │     │
│  │  └────────────┘  └────────────┘  └────────────┘    │     │
│  │  ┌────────────┐  ┌────────────┐                     │     │
│  │  │ Credential │  │ Node       │                     │     │
│  │  │ Store      │  │ Registry   │                     │     │
│  │  └────────────┘  └────────────┘                     │     │
│  └──────────────────────────┬──────────────────────────┘     │
│                             │                                │
│  ┌──────────────────────────▼──────────────────────────┐     │
│  │                   Database                           │     │
│  │              PostgreSQL / SQLite / MySQL             │     │
│  │  — Workflow definitions                              │     │
│  │  — Execution history                                 │     │
│  │  — Credentials (encrypted)                           │     │
│  └─────────────────────────────────────────────────────┘     │
└──────────────────────────────────────────────────────────────┘
```

### Execution Modes

| Mode | Keterangan | Use Case |
|---|---|---|
| **Main** | Semua jalan di satu process | Simple, single-instance |
| **Queue** | Worker processes terpisah | High volume, scaling |
| **Scaling** | Multiple instances + queue | Enterprise, HA |

---

## Instalasi

### Via npm

```bash
# Install globally
npm install n8n -g

# Run
n8n start

# Atau langsung
npx n8n start
```

### Via Docker (Recommended)

```bash
# Quick start
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n

# Dengan PostgreSQL
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -e DB_TYPE=postgresdb \
  -e DB_POSTGRESDB_HOST=postgres \
  -e DB_POSTGRESDB_PORT=5432 \
  -e DB_POSTGRESDB_DATABASE=n8n \
  -e DB_POSTGRESDB_USER=n8n \
  -e DB_POSTGRESDB_PASSWORD=n8n \
  -e N8N_BASIC_AUTH_ACTIVE=true \
  -e N8N_BASIC_AUTH_USER=admin \
  -e N8N_BASIC_AUTH_PASSWORD=securepassword \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

### Docker Compose (Production)

```yaml
# docker-compose.yml
version: '3.8'

services:
  postgres:
    image: postgres:16-alpine
    restart: always
    environment:
      POSTGRES_DB: n8n
      POSTGRES_USER: n8n
      POSTGRES_PASSWORD: n8n_password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U n8n']
      interval: 10s
      timeout: 5s
      retries: 5

  n8n:
    image: docker.n8n.io/n8nio/n8n
    restart: always
    ports:
      - "5678:5678"
    environment:
      # Database
      DB_TYPE: postgresdb
      DB_POSTGRESDB_HOST: postgres
      DB_POSTGRESDB_PORT: 5432
      DB_POSTGRESDB_DATABASE: n8n
      DB_POSTGRESDB_USER: n8n
      DB_POSTGRESDB_PASSWORD: n8n_password

      # Auth
      N8N_BASIC_AUTH_ACTIVE: "true"
      N8N_BASIC_AUTH_USER: admin
      N8N_BASIC_AUTH_PASSWORD: securepassword

      # Security
      N8N_ENCRYPTION_KEY: your-encryption-key-here
      N8N_HOST: n8n.example.com
      N8N_PORT: "5678"
      N8N_PROTOCOL: https
      WEBHOOK_URL: https://n8n.example.com/

      # Execution
      EXECUTIONS_DATA_PRUNE: "true"
      EXECUTIONS_DATA_MAX_AGE: 168  # 7 days

    volumes:
      - n8n_data:/home/node/.n8n

    depends_on:
      postgres:
        condition: service_healthy

volumes:
  postgres_data:
  n8n_data:
```

```bash
docker compose up -d
```

### Via n8n.cloud

```
1. Kunjungi https://n8n.io/cloud
2. Sign up
3. Pilih region
4. Done — n8n handle semua infra
```

---

## Konsep Inti

### Workflows

**Workflow** adalah automation yang terdiri dari nodes yang dihubungkan. Setiap workflow:

- Punya **nama**
- Bisa **active** atau **inactive**
- Punya **trigger** (jika ada)
- Bisa **manual trigger** atau **event-triggered**

```
Trigger ──▶ Node A ──▶ Node B ──▶ Node C
  │           │           │           │
  └─ Start    └─ Process  └─ Filter  └─ Action
```

### Nodes

**Node** adalah building block workflow. Setiap node melakukan satu tindakan:

- **Trigger node**: memulai workflow
- **Action node**: melakukan sesuatu (send email, insert DB, dll)
- **Transform node**: memanipulasi data
- **Logic node**: IF/Switch untuk conditional branching

### Connections

**Connection** menghubungkan output satu node ke input node berikutnya. Data mengalir dari kiri ke kanan.

```
Node A (output) ────────────────────▶ Node B (input)
                 │
                 │ Data berupa JSON items:
                 │ [{ json: {...}, pairedItems: ... }]
```

### Triggers

Trigger memulai workflow. Jenis trigger:

| Tipe | Keterangan |
|---|---|
| **Manual** | Klik "Execute Workflow" |
| **Webhook** | HTTP request datang |
| **Cron/Schedule** | Interval berkala |
| **Event** | Event dari service lain (GitHub, Stripe, dll) |
| **Polling** | Cek perubahan secara berkala |

### Expressions

**Expression** adalah template syntax `{{ }}` untuk akses dan manipulasi data di dalam nodes:

```
# Akses data dari node sebelumnya
{{ $json.email }}
{{ $json.user.name }}

# Akses data dari specific node
{{ $node["Set"].json.result }}

# JavaScript expressions
{{ $json.name.toUpperCase() }}
{{ Math.round($json.price * 0.9) }}
{{ new Date().toISOString() }}
{{ $json.items.length }}

# Conditional
{{ $json.status === "active" ? "Active" : "Inactive" }}

# Array operations
{{ $json.items.map(i => i.name) }}
{{ $json.items.filter(i => i.price > 100) }}
{{ $json.items.reduce((sum, i) => sum + i.price, 0) }}
```

### Credentials

Credentials disimpan **terenkripsi** di database. Bikin sekali, pakai di banyak nodes/t workflows:

| Tipe | Contoh |
|---|---|
| HTTP Basic Auth | Username + Password |
| API Key | Header/Query parameter |
| OAuth2 | Google, GitHub, dll |
| Database | PostgreSQL, MySQL |
| SSH | Private key |

---

## Node Categories

### Trigger Nodes

| Node | Fungsi |
|---|---|
| **Manual Trigger** | Jalankan workflow manual |
| **Cron / Schedule** | Jalankan tiap interval |
| **Webhook** | Trigger via HTTP request |
| **Email Trigger** | Trigger saat email masuk |
| **GitHub Trigger** | Trigger dari GitHub event |
| **Stripe Trigger** | Trigger dari Stripe event |

### Action Nodes

| Node | Fungsi |
|---|---|
| **Gmail** | Send/read email |
| **Slack** | Send message to channel |
| **Discord** | Send embed/message |
| **Telegram** | Send message via bot |
| **Google Sheets** | Read/write spreadsheets |
| **Google Drive** | Upload/download files |
| **GitHub** | Create issue, PR, comment |
| **Notion** | Create/update pages |
| **PostgreSQL** | Query database |
| **HTTP Request** | Call any API |
| **Twilio** | Send SMS |
| **SendGrid** | Send email |

### Data Transformation Nodes

| Node | Fungsi |
|---|---|
| **Set** | Set / edit fields |
| **IF** | Conditional branching (true/false) |
| **Switch** | Multi-way branching |
| **Merge** | Gabungkan data dari 2 nodes |
| **Split Out** | Pisahkan array jadi individual items |
| **Aggregate** | Gabungkan items jadi satu |
| **Limit** | Batasi jumlah items |
| **Sort** | Urutkan items |
| **Filter** | Filter berdasarkan kondisi |
| **Code** | Execute JavaScript/Python |

### Core Nodes

| Node | Fungsi |
|---|---|
| **Execute Workflow** | Panggil workflow lain |
| **Wait** | Delay execution |
| **Error Trigger** | Handle error |
| **Stop and Throw Error** | Throw error |
| **No Operation** | Do nothing (bookmark) |

---

## Contoh Workflows

### 1. GitHub Issue → Slack Notification

```
[GitHub Trigger: Issues]
        │
        ▼
[Set: Format Message]
  message = "New issue: {{ $json.title }}"
  url = "{{ $json.url }}"
        │
        ▼
[Slack: Send Message]
  channel: #engineering
  text: "{{ $json.message }}"
```

Konfigurasi:
```
GitHub Trigger:
  - Events: issues
  - Repository: my-org/my-repo
  - Credential: GitHub OAuth2

Set Node:
  - message = "🐛 New Issue: {{ $json.issue.title }} by {{ $json.issue.user.login }}"
  - url = "{{ $json.issue.html_url }}"

Slack:
  - Channel: #engineering
  - Text: "{{ $json.message }}\n{{ $json.url }}"
```

### 2. Form Submission → PostgreSQL + Gmail

```
[Webhook: Receive Form]
        │
        ▼
[Set: Transform Data]
  name = "{{ $json.body.name }}"
  email = "{{ $json.body.email }}"
  message = "{{ $json.body.message }}"
        │
        ├──▶ [PostgreSQL: Insert Row]
        │      table: contact_submissions
        │
        └──▶ [Gmail: Send Email]
               to: admin@example.com
               subject: "New contact from {{ $json.name }}"
               text: "{{ $json.message }}"
```

### 3. Daily Weather Report via Telegram

```
[Cron: 8:00 AM Daily]
        │
        ▼
[HTTP Request: Get Weather]
  URL: https://api.openweathermap.org/data/2.5/weather?q=Jakarta&appid={{ $credentials.openWeather.apiKey }}
        │
        ▼
[Set: Format Message]
  text = "☀️ Jakarta Weather:\\nTemp: {{ $json.main.temp }}°C\\nHumidity: {{ $json.main.humidity }}%"
        │
        ▼
[Telegram: Send Message]
  chatId: "123456789"
  text: "{{ $json.text }}"
```

### 4. E-commerce Order Processing (Complex)

```
[Stripe Trigger: New Charge]
        │
        ▼
[Set: Extract Order Data]
        │
        ▼
[IF: Check Amount > $100]{{ $json.amount > 10000 }}
   │                    (amount in cents)
   │ TRUE                  │ FALSE
   ▼                       ▼
[Gmail: Send to VIP]    [Gmail: Standard]
   │                       │
   └───────────┬───────────┘
               ▼
[PostgreSQL: Insert Order]
               │
               ▼
[Google Sheets: Log]
               │
               ▼
[Slack: Notify #sales]
```

### 5. Auto Backup Database (Self-Hosted)

```
[Cron: Daily 2:00 AM]
        │
        ▼
[Execute Command]
  command: pg_dump -h localhost -U postgres myapp | gzip > /backup/myapp_$(date +%Y%m%d).sql.gz
        │
        ▼
[IF: Check if > 7 days]{{ $now - 7days }}
   │
   ▼
[Execute Command]
  command: find /backup -name "*.sql.gz" -mtime +7 -delete
        │
        ▼
[Slack: Notify #infra]
  text: "✅ Backup completed: myapp_{{ $now.format('YYYYMMDD') }}.sql.gz"
```

### 6. Content: Blog RSS → Social Media

```
[RSS Feed Trigger: New Item]
        │
        ▼
[Set: Format Content]
  tweet = "{{ $json.title }}\\n{{ $json.link }}"
        │
        ├──▶ [Twitter/X: Post Tweet]
        │      text: "{{ $json.tweet }}"
        │
        ├──▶ [Telegram: Post to Channel]
        │      text: "{{ $json.title }}\\n{{ $json.link }}"
        │
        └──▶ [Discord: Send to #blog]
               text: "New post: {{ $json.title }}\\n{{ $json.link }}"
```

---

## Code Node — Custom JavaScript/Python

Code node memungkinkan lu nulis logic custom:

```javascript
// JavaScript Code Node
const items = $input.all();
const results = [];

for (const item of items) {
    // Transform
    results.push({
        json: {
            original: item.json,
            transformed: {
                upperName: item.json.name.toUpperCase(),
                priceWithTax: Math.round(item.json.price * 1.11),
                priceCategory: item.json.price > 1000 ? 'expensive' : 'cheap',
                processedAt: new Date().toISOString(),
            }
        }
    });
}

return results;
```

```python
# Python Code Node (n8n >= 1.0)
items = _input.all()
results = []

for item in items:
    price = item.json["price"]
    results.append({
        "json": {
            "original_price": price,
            "discounted": round(price * 0.9, 2),
            "formatted": f"Rp {price:,.0f}",
        }
    })

return results
```

---

## Self-Hosting Production

### Environment Variables

```bash
# Required
N8N_ENCRYPTION_KEY=your-32-char-encryption-key
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=secure_password

# Database
DB_TYPE=postgresdb
DB_POSTGRESDB_HOST=localhost
DB_POSTGRESDB_PORT=5432
DB_POSTGRESDB_DATABASE=n8n
DB_POSTGRESDB_USER=n8n
DB_POSTGRESDB_PASSWORD=n8n_pass

# URL
N8N_HOST=n8n.example.com
N8N_PORT=5678
N8N_PROTOCOL=https
WEBHOOK_URL=https://n8n.example.com/

# Executions
EXECUTIONS_DATA_PRUNE=true
EXECUTIONS_DATA_MAX_AGE=168      # 7 days
EXECUTIONS_DATA_PRUNE_TIMEOUT=3600000

# Performance
N8N_DEFAULT_BINARY_DATA_MODE=filesystem
N8N_PAYLOAD_SIZE_MAX=16
N8N_FORMDATA_FILE_SIZE_MAX=200
```

### Queue Mode (High Volume)

```yaml
# docker-compose.yml
services:
  postgres:
    image: postgres:16-alpine
    # ... same as before

  n8n-main:
    image: docker.n8n.io/n8nio/n8n
    restart: always
    environment:
      - EXECUTIONS_MODE=queue
      - QUEUE_BULL_REDIS_HOST=redis
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
      # ... other env
    ports:
      - "5678:5678"

  n8n-worker:
    image: docker.n8n.io/n8nio/n8n
    restart: always
    command: worker
    environment:
      - EXECUTIONS_MODE=queue
      - QUEUE_BULL_REDIS_HOST=redis
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
    deploy:
      replicas: 3    # scale workers

  redis:
    image: redis:7-alpine
    restart: always
    volumes:
      - redis_data:/data
```

### Reverse Proxy (nginx)

```nginx
server {
    listen 443 ssl;
    server_name n8n.example.com;

    ssl_certificate /etc/letsencrypt/live/n8n.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/n8n.example.com/privkey.pem;

    location / {
        proxy_pass http://localhost:5678;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_buffering off;
        proxy_cache off;
        chunked_transfer_encoding off;
    }
}
```

### Backup n8n

```bash
# Backup workflows + credentials
docker exec n8n n8n export:workflow --all --output=/backup/workflows.json
docker exec n8n n8n export:credentials --all --output=/backup/credentials.json

# Restore
docker exec n8n n8n import:workflow --input=/backup/workflows.json
docker exec n8n n8n import:credentials --input=/backup/credentials.json
```

---

## n8n vs Alternatif

| Aspek | n8n | Zapier | Make | Activepieces | Huginn |
|---|---|---|---|---|---|
| **Open source** | Fair-code | No | No | Yes | Yes |
| **Self-hosted** | ✅ | ❌ | ❌ | ✅ | ✅ |
| **Integrations** | 400+ | 6000+ | 1000+ | 100+ | Limited |
| **Custom code** | JS/Python | Limited (Code by Zapier) | JS | JS | Ruby |
| **AI/LLM** | Built-in | Built-in | Built-in | Growing | ❌ |
| **Free tier** | Unlimited (self-hosted) | 100 tasks/mo | 1000 ops/mo | Unlimited (self-hosted) | Unlimited (self-hosted) |
| **Learning curve** | Medium | Low | Medium | Medium | High |
| **Community** | Large | Large | Large | Growing | Small |
| **Enterprise** | ✅ | ✅ | ✅ | ❌ | ❌ |

---

## Best Practices

### 1. Gunakan Error Handling
```
Setiap workflow yang penting harus punya error handler:
  - Webhook/Trigger → (main flow) → [Error Trigger → Notify]
  - Set "Continue On Fail" untuk node yang non-critical
  - Gunakan "Stop and Throw Error" untuk critical failures
```

### 2. Jangan Hardcode Values
```
✅ Pakai Credentials untuk API keys
✅ Pakai Environment Variables
✅ Pakai Set node untuk konstanta

❌ Jangan hardcode API keys di dalam nodes
```

### 3. Naming Convention
```
Workflow: [Project] - [Action] - [Trigger]
  - "CRM - Sync Contacts - Hourly"
  - "Blog - Publish Post - Webbox"

Credentials: [Service] - [Environment] - [User]
  - "PostgreSQL - Production"
  - "Slack - Company Workspace"
```

### 4. Pakai Sub-workflows
```
Jangan bikin satu workflow 50 nodes.
Pecah jadi sub-workflows:
  - Main workflow → Execute Workflow: "Process Data"
                               → Execute Workflow: "Send Notifications"
                               → Execute Workflow: "Log to Database"
```

### 5. Manage Execution Data
```
# Set retention untuk execution data
EXECUTIONS_DATA_MAX_AGE=168         # 7 hari
EXECUTIONS_DATA_PRUNE=true

# Production: matikan save execution data di non-critical workflows
# Settings per workflow → "Save Execution Progress" = No
# Settings per workflow → "Save Manual Executions" = No
# Settings per workflow → "Save Data Error Execution" = Only
```

### 6. Version Control
```
Export workflows secara bikin/periodic:
n8n export:workflow --all --output=workflows.json

Commit ke Git:
workflows/
  github-to-slack.json
  daily-backup.json
  form-to-db.json
```

### 7. Webhook Security
```
✅ Validasi payload signature
✅ Gunakan webhook ID yang unik per webhook
✅ Rate limiting di nginx
✅ Jangan expose webhook URL tanpa auth
```

---

## Referensi

- **Official Docs:** https://docs.n8n.io
- **Workflow Templates:** https://n8n.io/workflows
- **Community Forum:** https://community.n8n.io
- **GitHub:** https://github.com/n8n-io/n8n
- **n8n Nodes:** https://docs.n8n.io/integrations/
- **YouTube Tutorials:** n8n official channel
- **n8n Self-Hosting Guide:** https://docs.n8n.io/hosting/

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
