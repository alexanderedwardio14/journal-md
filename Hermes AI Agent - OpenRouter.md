# Hermes AI Agent — OpenRouter Model

> Dokumentasi konfigurasi dan penggunaan Hermes AI Agent dengan model via OpenRouter.

## Daftar Isi

- [Apa itu Hermes AI Agent?](#apa-itu-hermes-ai-agent)
- [OpenRouter sebagai Provider](#openrouter-sebagai-provider)
- [Model yang Tersedia](#model-yang-tersedia)
- [Konfigurasi](#konfigurasi)
- [Fitur Utama](#fitur-utama)
- [Skills System](#skills-system)
- [Persistent Memory](#persistent-memory)
- [Cron Jobs](#cron-jobs)
- [Delegation / Sub-agents](#delegation--sub-agents)
- [Tips & Best Practices](#tips--best-practices)

---

## Apa itu Hermes AI Agent?

Hermes AI Agent adalah CLI-based AI agent yang dikembangkan oleh **Nous Research**. Bukan cuma chatbot — Hermes adalah agen yang bisa:

- Menjalankan perintah shell langsung di mesin lu
- Baca/tulis/edit file
- Browsing dan scraping web
- Manage background processes
- Schedule tugas otomatis (cron jobs)
- Spawn sub-agents untuk kerja paralel
- Ingat konteks antar session (persistent memory)

Hermes dirancang sebagai **Technical Swiss Army Knife** — satu agent yang bisa handle development, DevOps, database, security, dan UI/UX.

---

## OpenRouter sebagai Provider

[OpenRouter](https://openrouter.ai) adalah API gateway yang menyediakan akses ke berbagai LLM dari satu endpoint. Dengan OpenRouter, lu bisa pakai model dari:

- **Anthropic** (Claude)
- **OpenAI** (GPT)
- **Google** (Gemini)
- **Meta** (Llama)
- **DeepSeek**
- **Dan banyak lainnya**

### Kenapa OpenRouter?

| Keuntungan | Keterangan |
|---|---|
| **Satu API, banyak model** | Gak perlu setup API key per provider |
| **Model fallback** | Kalau satu model down, bisa auto-switch |
| **Transparansi harga** | Lihat cost per token langsung |
| **Custom model** | Bisa pakai fine-tuned model sendiri |

---

## Model yang Tersedia

Beberapa model populer yang bisa dipakai via OpenRouter:

| Model | Provider | Keterangan |
|---|---|---|
| `openrouter/owl-alpha` | ZOO | Model default untuk Hermes |
| `openrouter/anthropic/claude-sonnet-4` | Anthropic | Claude Sonnet — balanced |
| `openrouter/anthropic/claude-opus-4` | Anthropic | Claude Opus — paling powerful |
| `openrouter/openai/gpt-4o` | OpenAI | GPT-4o — multimodal |
| `openrouter/deepseek/deepseek-r1` | DeepSeek | Reasoning-focused |
| `openrouter/google/gemini-2.0-flash` | Google | Cepat & murah |

> **Note:** Nama model di OpenRouter bisa berubah. Cek [openrouter.ai/models](https://openrouter.ai/models) untuk list terbaru.

---

## Konfigurasi

### Setup OpenRouter di Hermes

1. **Dapatkan API Key** dari [openrouter.ai/keys](https://openrouter.ai/keys)

2. **Set API key** di Hermes config:
   ```bash
   hermes config set providers.openrouter.api_key "sk-or-v1-..."
   ```

3. **Set model default:**
   ```bash
   hermes config set model "openrouter/owl-alpha"
   ```

4. **Atau set per-job** di cron:
   ```yaml
   model:
     provider: openrouter
     model: openrouter/anthropic/claude-sonnet-4
   ```

### Struktur Config

File config Hermes biasanya ada di `~/.hermes/config.yaml`:

```yaml
model: openrouter/owl-alpha
providers:
  openrouter:
    api_key: sk-or-v1-...
    base_url: https://openrouter.ai/api/v1
```

---

## Fitur Utama

### 1. Terminal & File System
Hermes bisa langsung jalanin perintah shell, baca/tulis file, dan manage proses di mesin lu.

```bash
# Hermes bisa jalanin ini langsung:
ls -la ~/projects/
cat /etc/nginx/nginx.conf
git status
```

### 2. Web Search & Extract
Browsing web, search Google, dan extract konten dari URL/PDF.

### 3. Background Processes
Jalanin long-running tasks di background (server, build, tests) dan notifikasi kalau udah selesai.

### 4. Code Execution
Jalanin Python script yang bisa call Hermes tools secara programmatic — buat workflow kompleks yang butuh looping, conditional, atau multi-step processing.

---

## Skills System

Skills adalah **procedural memory** Hermes — file `SKILL.md` yang berisi instruksi untuk task tertentu. Skills otomatis loaded kalau relevan dengan task.

### Kategori Skills yang Tersedia

| Kategori | Contoh Skills |
|---|---|
| **autonomous-ai-agents** | claude-code, codex, opencode |
| **creative** | ascii-art, excalidraw, p5js, comfyui |
| **data-science** | jupyter-live-kernel |
| **devops** | ansible-project-scaffolding, supabase-database |
| **github** | github-pr-workflow, github-code-review, github-issues |
| **media** | gif-search, youtube-content |
| **mlops** | huggingface-hub, llama-cpp, vllm |
| **productivity** | notion, airtable, google-workspace |
| **research** | arxiv, blogwatcher |
| **software-development** | plan, prd-driven-development, tdd, spike |
| **social-media** | xurl (Twitter/X) |

### Cara Pakai Skills

Skills **otomatis aktif** kalau relevan dengan task lu. Contoh:

- Lu bilang "bikin PR di GitHub" → `github-pr-workflow` skill auto-load
- Lu bilang "setup Next.js project" → `nextjs-project-scaffolding` skill auto-load
- Lu bilang "search paper di arXiv" → `arxiv` skill auto-load

### Custom Skills

Lu bisa bikin skills sendiri di `~/.hermes/skills/<nama>/SKILL.md`.

---

## Persistent Memory

Hermes punya **persistent memory** yang bertahan antar session. Dua tipe:

| Target | Isi | Contoh |
|---|---|---|
| `user` | Profil user — nama, preferensi, style | "User prefers concise responses" |
| `memory` | Catatan environment & project | "Project uses pytest with xdist" |

Memory di-inject ke setiap session, jadi Hermes gak perlu nanya ulang hal yang sama.

### Memory Commands

```
# Hermes auto-save memory kalau:
- User corrects something
- User shares preference
- New environment facts discovered
- Non-trivial workflow found
```

---

## Cron Jobs

Hermes bisa schedule tugas otomatis yang jalan di background:

| Schedule | Format | Contoh |
|---|---|---|
| Interval | `30m`, `every 2h` | Setiap 30 menit |
| Cron expression | `0 9 * * *` | Setiap jam 9 pagi |
| One-shot | ISO timestamp | `2026-06-01T09:00:00` |

### Contoh Use Cases

- **Daily briefing** — kumpulin email, calendar, dan task setiap pagi
- **Health check** — monitor server uptime
- **Content monitoring** — cek RSS feed / blog untuk update baru
- **Automated backup** — backup database secara berkala

---

## Delegation / Sub-agents

Hermes bisa **spawn sub-agents** untuk kerja paralel. Berguna untuk:

- **Reasoning-heavy tasks** — debugging, code review, research
- **Parallel workstreams** — research A dan B bersamaan
- **Isolated contexts** — task yang gak boleh ganggu main session

### Mode Delegation

| Mode | Keterangan |
|---|---|
| **Single task** | Satu sub-agent dengan goal spesifik |
| **Batch (parallel)** | Hingga 3 sub-agent jalan bersamaan |

---

## Tips & Best Practices

### 1. Pakai PRD-driven Workflow
Untuk project web, bikin `PRD.md` dulu di root project sebelum coding. Hermes bakal clarify dulu, baru execute.

### 2. Manfaatkan Skills
Gak perlu nyeritain step-by-step kalau udah ada skill yang relevan. Skills otomatis loaded.

### 3. Persistent Memory
Kasih tau Hermes preferensi lu sekali, bakal diingat selamanya:
- "Gak usah jelasin detail kecuali gw minta"
- "Pakai bahasa campuran ID+EN"
- "Dark theme untuk semua UI"

### 4. Cron untuk Repetitive Tasks
Kalau lu sering ngulang task yang sama, jadikan cron job. Hemat waktu.

### 5. Background Processes
Untuk task lama (build, test, deploy), pakai background process dengan `notify_on_complete=True` biar Hermes kasih tau kalau udah selesai.

---

## Referensi

- **Hermes Docs:** https://hermes-agent.nousresearch.com/docs
- **OpenRouter:** https://openrouter.ai
- **OpenRouter Models:** https://openrouter.ai/models
- **GitHub Hermes:** https://github.com/NousResearch/hermes-agent

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
