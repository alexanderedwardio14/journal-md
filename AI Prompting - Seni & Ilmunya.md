# AI Prompting — Seni & Ilmunya

> Dokumentasi teknik prompt engineering: dari dasar sampai advanced, untuk berbagai use case.

## Daftar Isi

- [Apa itu Prompt Engineering?](#apa-itu-prompt-engineering)
- [Anatomi Prompt](#anatomi-prompt)
- [Teknik Dasar](#teknik-dasar)
- [Teknik Intermediate](#teknik-intermediate)
- [Teknik Advanced](#teknik-advanced)
- [Prompt untuk Tugas Spesifik](#prompt-untuk-tugas-spesifik)
- [Prompt untuk Coding](#prompt-untuk-coding)
- [Prompt untuk Konten Kreatif](#prompt-untuk-konten-kreatif)
- [Common Pitfalls](#common-pitfalls)
- [Prompt Templates](#prompt-templates)
- [Referensi](#referensi)

---

## Apa itu Prompt Engineering?

**Prompt Engineering** adalah seni dan ilmu merancang **input (prompt)** yang efektif untuk mendapatkan output yang diinginkan dari Large Language Model (LLM).

```
┌──────────────────────────────────────────────────────┐
│                                                      │
│   PROMPT (input)          LLM           OUTPUT        │
│  ┌──────────────┐    ┌──────────┐    ┌────────────┐  │
│  │"Jelaskan     │───▶│          │───│ Quantum    │  │
│  │ quantum      │    │  AI      │    │ computing  │  │
│  │ computing    │    │  Model   │    │ adalah..." │  │
│  │ seperti untuk│    │          │    │            │  │
│  │ anak 10      │    │          │    │            │  │
│  │ tahun"       │    │          │    │            │  │
│  └──────────────┘    └──────────┘    └────────────┘  │
│                                                      │
│   Quality prompt = Quality output                    │
└──────────────────────────────────────────────────────┘
```

### Kenapa Penting?

| Aspek | Tanpa Prompt Engineering | Dengan Prompt Engineering |
|---|---|---|
| **Output** | Generik, tidak fokus | Spesifik, sesuai kebutuhan |
| **Akurasi** | Bisa saja salah / halusinasi | Lebih akurat, grounded |
| **Format** | Random, tidak konsisten | Konsisten, terstruktur |
| **Efisiensi** | banyak back-and-forth | Langsung dapat yang dimau |

---

## Anatomi Prompt

### Komponen Prompt yang Baik

```
┌────────────────────────────────────────────────────────────────┐
│                    ANATOMI PROMPT                               │
│                                                                 │
│  1. ROLE                                                        │
│     "Kamu adalah senior backend engineer..."                    │
│                                                                 │
│  2. CONTEXT                                                     │
│     "Saya sedang membuat REST API untuk e-commerce..."          │
│                                                                 │
│  3. TASK / INSTRUCTION                                         │
│     "Tuliskan endpoint untuk proses checkout..."                │
│                                                                 │
│  4. FORMAT / CONSTRAINTS                                        │
│     "Gunakan format JSON. Response maksimal 500 kata..."       │
│                                                                 │
│  5. EXAMPLES (Few-Shot)                                        │
│     "Contoh output yang diharapkan: {...}"                     │
│                                                                 │
│  6. OUTPUT INDICATOR                                            │
│     "Mulai dengan: Berikut adalah endpoint-nya..."             │
└────────────────────────────────────────────────────────────────┘
```

### Contoh Lengkap

```
┌──────────────────────────────────────────────────────┐
│ ROLE:                                                │
│ Kamu adalah expert DevOps engineer dengan pengalaman │
│ 10 tahun di Kubernetes dan AWS.                      │
│                                                      │
│ CONTEXT:                                             │
│ Saya punya aplikasi Node.js microservice yang harus  │
│ di-deploy ke Kubernetes cluster.                     │
│                                                      │
│ TASK:                                                │
│ Buatkan Kubernetes manifest (Deployment + Service +  │
│ Ingress) untuk aplikasi berikut:                     │
│ - Image: myapp:2.1.0                                 │
│ - Port: 3000                                         │
│ - Replicas: 3                                        │
│ - Resource: 250m CPU, 256Mi RAM                      │
│ - Domain: api.example.com                            │
│                                                      │
│ FORMAT:                                              │
│ - Gunakan YAML                                       │
│ - Setiap resource dipisah jelas                      │
│ - Tambahkan comments untuk bagian penting            │
│                                                      │
│ CONSTRAINTS:                                         │
│ - Gunakan Kubernetes 1.28+ syntax                    │
│ - Sertakan health checks                             │
│ - Sertakan HPA                                       │
│                                                      │
│ OUTPUT:                                              │
│ Berikut adalah Kubernetes manifests:                 │
└──────────────────────────────────────────────────────┘
```

---

## Teknik Dasar

### 1. Zero-Shot Prompting

**Apa:** Langsung minta tanpa contoh. Model pakai knowledge yang udah ada.

```text
// Classify sentiment:
"The movie was terrible and I want a refund."

Sentiment: Negative
```

**Kapan pakai:** Task sederhana yang jelas — translate, summarize, classify.

### 2. Few-Shot Prompting

**Apa:** Kasih beberapa contoh di dalam prompt sebelum task-nya.

```text
// Translate to formal Indonesian:
English: "Hey, what's up?"
Formal: "Halo, apa kabar?"

English: "Can you help me?"
Formal: "Bisakah Anda membantu saya?"

English: "I dunno what to do"
```

```
Formal: "Saya tidak tahu harus berbuat apa"
```

**Kapan pakai:** Task yang butuh format/struktur spesifik, pattern matching.

### 3. Role Prompting

**Apa:** Suruh AI memainkan role tertentu.

```text
// Tanpa role:
"Explain microservices"

// Dengan role:
"You are a senior software architect who explains complex 
concepts simply with real-world analogies. Explain microservices 
as if I'm a junior developer with 1 year of experience."

// Output jadi: analogi lebih mudah dipahami,
// bahasa lebih sesuai level junior
```

**Kapan pakai:** Selalu. Role membantu model menyesuaikan tone, depth, dan style.

### 4. Instruction Prompting (Format Berstruktur)

**Apa:** Pisahkan instruksi dengan jelas menggunakan markers.

```text
### INSTRUKSI ###
Review code berikut dan temukan bugs.

### CODE ###
function getTotal(items) {
    let total = 0;
    items.forEach(item => {
        total + item.price;  // <-- ada yang salah
    });
    return total;
}

### FORMAT OUTPUT ###
- Line number
- Bug description
- Fix suggestion
```

### 5. Chain-of-Thought (CoT)

**Apa:** Minta AI "berpikir langkah demi langkah" sebelum menjawab.

```text
// Without CoT:
"If a bat costs $1 more than a ball, and bat + ball = $1.10, 
 how much is the ball?"
// AI might guess wrong

// With CoT:
"If a bat costs $1 more than a ball, and bat + ball = $1.10, 
 how much is the ball? Think step by step."

// Output:
// Let ball = x
// Then bat = x + 1
// x + (x + 1) = 1.10
// 2x + 1 = 1.10
// 2x = 0.10
// x = 0.05
// The ball costs $0.05
```

**Kapan pakai:** Math, logic, debugging, masalah multi-step.

### 6. Output Formatting

**Apa:** Tentukan format output secara eksplisit.

```text
// Generate user stories dalam format tabel markdown.
// Kolom: ID, Title, User Story, Acceptance Criteria, Priority

| ID | Title | User Story | Criteria | Priority |
|----|-------|-----------|----------|----------|
| 1 | Login | As a user I want... | ... | High |
```

---

## Teknik Intermediate

### 1. Self-Consistency

**Apa:** Minta AI jawab pertanyaan yang sama beberapa kali, ambil jawaban yang paling konsisten.

```text
// "Jawab pertanyaan ini 3 kali dengan pendekatan berbeda, 
//  lalu bandingkan dan berikan jawaban terbaik."

// Useful untuk: pertanyaan kompleks, fact-checking internal
```

### 2. ReAct (Reasoning + Acting)

**Apa:** Gabungkan reasoning (berpikir) dengan acting (bertindak/mengambil info).

```text
// "Kamu bisa menggunakan web search. Untuk setiap langkah:
// THOUGHT: [berpikir apa yang harus dilakukan]
// ACTION: [ambil action / cari info]
// OBSERVATION: [hasil dari action]
// THOUGHT: [analisis hasil, lanjut ke langkah berikutnya]
// ...

// Pertanyaan: Siapa CEO perusahaan yang membuat chip M3?"
```

### 3. Structured Chain-of-Thought

**Apa:** CoT tapi dengan template berstruktur.

```text
// Analisis keputusan arsitektur berikut:

TASK: Evaluasi apakah harus pakai microservices atau monolith.

ANALYSIS FRAMEWORK:
1. Problem Definition: [apa masalahnya]
2. Options: [opsi yang tersedia]
3. Trade-offs: [pro/con masing-masing]
4. Context Factors: [faktor yang mempengaruhi]
5. Decision: [keputusan]
6. Risks: [risiko dari keputusan]
7. Mitigasi: [cara mitigasi risiko]
```

### 4. Prompt Chaining

**Apa:** Output dari prompt 1 jadi input untuk prompt 2, dst.

```text
// ── Chain 1: Research ──
// "Riset 5 framework web terpopuler untuk e-commerce. 
//  List kelebihan dan kekurangan masing-masing."

// ── Chain 2: Evaluate ──
// "Dari framework di atas, evaluasi mana yang paling cocok 
//  untuk tim 5 orang dengan deadline 3 bulan. 
//  Input: [output dari chain 1]"

// ── Chain 3: Plan ──
// "Buat learning roadmap minggu pertama untuk framework 
//  yang dipilih. Framework: [output dari chain 2]"
```

### 5. Iterative Refinement

**Apa:** Minta output yang diperbaiki secara bertahap.

```text
// Round 1:
"Buat deskripsi produk untuk smartphone flagship."

// Round 2:
"Tambahkan kompetitor comparison. Buat lebih persuasive."

// Round 3:
"Perbaiki grammar. Tambahkan call-to-action. 
 Buat versi Indonesia."

// Round 4:
"Buat lebih pendek, maksimal 100 kata. 
 Fokus pada 3 fitur utama."
```

### 6. Negative Prompting

**Apa:** Sebutkan apa yang TIDAK boleh ada di output.

```text
// "Jelaskan cara setup PostgreSQL di Ubuntu.
//  JANGAN gunakan Docker. JANGAN copy-paste commands saja 
//  tanpa penjelasan. JANGAN skip langkah verifikasi."
```

### 7. Constraint-Based Prompting

**Apa:** Batasi output dengan constraint yang jelas.

```text
// "Review code ini dengan ketentuan:
//  - Fokus pada security vulnerabilities
//  - Ignore style issues
//  - Max 5 findings
//  - Urutkan dari critical ke low
//  - Setiap finding: severity + line + explanation + fix"
```

---

## Teknik Advanced

### 1. Tree of Thoughts (ToT)

**Apa:** Explore multiple reasoning paths, evaluasi, ambil yang terbaik.

```text
// "Untuk masalah ini, generate 3 pendekatan berbeda.
//  Untuk setiap pendekatan:
//    - Jelaskan logikanya
//    - Evaluasi pro/con
//    - Estimasi complexity (1-10)
//  
//  Kemudian pilih pendekatan terbaik dan jelaskan 
//  mengapa lebih baik dari yang lain.

//  Masalah: Design URL shortener yang bisa handle 
//  100M links dengan 100K requests/detik"
```

### 2. Prompt  Meta-Prompting

**Apa:** Minta AI bantu bikin prompt yang lebih baik.

```text
// "Saya ingin [goal].
//  Tugasmu: buatkan prompt yang optimal untuk mendapatkan
//  hasil terbaik. Tanyakan ke saya hal-hal yang perlu
//  diperjelas sebelum membuat prompt.

//  Goal saya: Saya mau review keamanan web app saya.
//  Informasi yang bisa saya berikan: 
//  - Tech stack: Next.js + Prisma + PostgreSQL
//  - Ada fitur auth, payment, file upload"
```

### 3. Generated Knowledge

**Apa:** Minta AI generate相关知识 dulu sebelum menjawab.

```text
// "Pertanyaan: Apa dampak AI terhadap DevOps?
//  
//  Langkah 1: Generate 10 fakta relevan tentang AI di DevOps
//  Langkah 2: Gunakan fakta-fakta tersebut untuk menjawab 
//              pertanyaan secara comprehensive
//  Langkah 3: Berikan kesimpulan yang actionable"
```

### 4. Retrieval Augmented Generation (RAG) Pattern

**Apa:** Sediakan konteks/data, minta AI jawab berdasarkan konteks itu.

```text
// CONTEXT:
// "Berikut adalah struktur database perusahaan:
// [paste schema SQL]
//  
//  Berikut adalah log error dari 2 jam terakhir:
// [paste error logs]
//  
//  Berikut adalah monitoring dashboard metrics:
// [paste metrics]

// TASK:
// Berdasarkan konteks di atas:
//  1. Identifikasi root cause dari error
//  2. Prioritaskan berdasarkan impact
//  3. Berikan step-by-step fix
//  4. Saran pencegahan untuk masa depan"
```

### 5. Adversarial Prompting

**Apa:** Tantang jawaban AI untuk dapat yang lebih dalam.

```text
// "Jelaskan kenapa microservices buruk untuk startup."

// Setelah dapat jawaban:
// "Sekarang berikan counter-argument untuk setiap poin 
//  yang kamu sebutkan."

// "Berikan skenario di mana pendekatan yang kamu rekomendasikan 
//  justru akan gagal."

// "Apa saja kelemahan dari jawabanmu sendiri?"
```

### 6. Persona Pattern

**Apa:** Minta AI memandang dari berbagai perspektif/orang.

```text
// "Review arsitektur berikut dari perspektif:
//  1. Security engineer — apa yang paling dikhawatirkan?
//  2. Performance engineer — apa bottleneck-nya?
//  3. Junior developer — apa yang paling sulit di-maintain?
//  4. Product manager — apa risiko business-nya?
//  
//  Arsitektur: [deskripsi arsitektur]"
```

### 7. Skeleton of Thoughts (SoT)

**Apa:** Minta AI buat outline dulu, lalu expand.

```text
// "Buat API design untuk sistem booking hotel.
//
//  Langkah 1: Buat daftar semua endpoints yang dibutuhkan
//           (hanya method + path + 1-line description)
//  
//  Langkah 2: Tunjukkan relasi antar endpoints
//
//  Langkah 3: Detailkan setiap endpoint 
//            (params, body, response, error codes)
//
//  Langkah 4: Tunjukkan flow autentikasi & otorisasi
//
//  Langkah 5: Identifikasi potential bottlenecks & solusi"
```

---

## Prompt untuk Tugas Spesifik

### Research & Analisis

```text
ROLE: Kamu adalah research analyst yang detail-oriented.

TASK: Riset tentang [TOPIC] dan buat laporan terstruktur.

FORMAT:
1. Executive Summary (3-5 kalimat)
2. Key Findings (bullet points, max 10)
3. Detailed Analysis (per section)
4. Comparison Table (jika applicable)
5. Pros & Cons
6. Kesimpulan & Rekomendasi

CONSTRAINTS:
- Gunakan data terbaru 2024-2025
- Sertakan sumber untuk klaim penting
- Jika data tidak tersedia, jelaskan "data tidak 
  tersedia" alih-alih mengarang
- Maksimal 1000 kata

TOPIK: Perbandingan PostgreSQL vs MongoDB untuk aplikasi e-commerce
```

### Problem Solving

```text
ROLE: Kamu adalah senior engineer yang ahli troubleshooting.

CONTEXT: [deskripsi masalah secara detail]
SYMPTOMS: [apa yang diamati]
ALREADY TRIED: [apa yang sudah dicoba]

Troubleshoot dengan format:
1. Hypothesis #1
   - Kemungkinan penyebab: [deskripsi]
   - Cara verify: [steps]
   - Cara fix: [steps]
   
2. Hypothesis #2
   - Kemungkinan penyebab: [deskripsi]
   - Cara verify: [steps]
   - Cara fix: [steps]

Urutkan dari kemungkinan terbesar ke terkecil.
```

### Writing & Documentation

```text
ROLE: Kamu adalah technical writer yang jelas dan concise.

Tulis [JENIS DOKUMEN] tentang [TOPIK] dengan spesifikasi:

Audience: [siapa pembaca — developer, PM, end user?]
Tone: [formal / casual / friendly]
Length: [pendek / sedang / panjang]
Language: [Indonesia / English / campuran]
Format: [Markdown]

Structure:
- Overview
- Prerequisites
- Step-by-step guide
- Troubleshooting
- FAQ

CONSTRAINTS:
- Gunakan contoh code yang runnable
- Sertakan diagram Mermaid jika membantu
- Jargon harus dijelaskan
- Setiap section punya "next steps"
```

---

## Prompt untuk Coding

### Code Generation

```text
// TEMPLATE: Generate Code
ROLE: Senior [LANGUAGE] developer yang fokus pada clean code 
      dan best practices.

TASK: [Deskripsi fitur/ fungsi yang dibutuhkan]

CONTEXT:
- Framework: [e.g., Next.js 14, Express, Django]
- Database: [e.g., PostgreSQL dengan Prisma]
- Auth: [e.g., JWT dengan NextAuth]
- Existing patterns: [jelaskan pattern yang dipakai project]

REQUIREMENTS:
1. [Requirement spesifik 1]
2. [Requirement spesifik 2]
3. [Requirement spesifik 3]

CONSTRAINTS:
- Gunakan TypeScript
- Handle errors dengan proper
- Sertakan tests
- Sertakan JSDoc comments
- Follow ESLint rules project
- JANGAN tambahkan dependencies baru tanpa alasan

FORMAT:
Untuk setiap file:
1. Nama file + path
2. Penjelasan singkat
3. Code block (complete, bukan snippet)
4. Contoh penggunaan

// Contoh:
ROLE: Senior Node.js + TypeScript developer.
TASK: Buat Express middleware untuk rate limiting.
CONTEXT: 
- Express 4.x, tidak pakai Redis (in-memory only)
- Rate limit per IP
- Configurable windowMs dan maxRequests

REQUIREMENTS:
1. Sliding window rate limiter
429 status kalau exceeded
2. Response headers: X-RateLimit-Limit, X-RateLimit-Remaining
3. Error message yang informatif
4. Unit tests dengan Jest

CONSTRAINTS:
- TypeScript strict mode
- Zero dependencies (bisa pakai built-in aja)
- Clean, readable code
```

### Code Review

```text
TEMPLATE: Code Review

ROLE: Senior engineer yang strict soal code quality dan security.

Review code berikut dan temukan issues:

[LANGUAGE]: [bahasa pemrograman]
[FRAMEWORK]: [framework yang dipakai]

CODE:
```
[paste code]
```

REVIEW FORMAT:
Untuk setiap issue:
- **Severity**: Critical / Major / Minor / Nitpick
- **Type**: Security / Performance / Readability / Best Practice / Bug
- **Line**: [nomor line]
- **Issue**: [deskripsi masalah]
- **Fix**: [kode yang diperbaiki]
- **Why**: [kenapa ini masalah]

FOCUS AREAS:
1. Security vulnerabilities
2. Performance issues
3. Error handling
4. Type safety
5. Edge cases yang tidak di-handle

JANGAN:
- Review formatting style (kalau ada linter)
- Berikan positive feedback saja — saya mau yang jujur
- Sarankan refactor besar tanpa alasan kuat
```

### Debugging

```text
TEMPLATE: Debugging Task

ROLE: Expert debugger yang sistematis dan thorough.

Saya menghadapi bug berikut:

**Lingkungan:**
- OS: Ubuntu 24.04
- Runtime: Node.js 20
- Framework: Next.js 14

**Error:**
```
[paste error message / stack trace]
```

**Code yang bermasalah:**
```
[paste code]
```

**Yang terjadi:** [deskripsi behavior yang salah]
**Yang diharapkan:** [deskripsi behavior yang benar]
**Reproduksi:** [langkah untuk reproduce]

Langkah debugging:
1. Analisis error message
2. Identifikasi likely cause
3. Sarankan cara verify hypothesis
4. Berikan fix
5. Jelaskan kenapa fix ini bekerja
6. Sarankan cara prevent bug serupa di masa depan
```

### Refactoring

```text
TEMPLATE: Refactoring Task

ROLE: Software architect yang fokus pada code quality dan 
      maintainability.

Refactor code berikut dengan goals:

**GOALS:**
- Improve readability
- Reduce complexity
- Follow SOLID principles
- Improve testability

**CODE:**
```
[paste code]
```

**KEEP:**
- Current API/interface (jangan break existing consumers)
- Core business logic
- Test coverage

**OUTPUT FORMAT:**
1. Issues di code saat ini (prioritized)
2. Refactored code dengan penjelasan perubahan
3. Perubahan yang BREAKING (kalau ada) + migration guide
4. Performance impact analysis
```

### Architecture Design

```text
TEMPLATE: Architecture Design

ROLE: Principal engineer yang ahli distributed systems 
      dan cloud architecture.

Rancang arsitektur untuk sistem berikut:

**REQUIREMENTS:**
- [Functional requirement 1]
- [Functional requirement 2]
- [Non-functional: 10K concurrent users, 99.9% uptime, dll]

**CONSTRAINTS:**
- Budget: [terbatas / unlimited]
- Team size: [jumlah orang]
- Timeline: [deadline]
- Tech stack preference: [preferensi teknologi]
- Compliance: [GDPR, HIPAA, dll]

**OUTPUT:**
1. High-level architecture diagram (Mermaid)
2. Tech stack recommendation dengan justifikasi
3. Data flow diagram
4. API design overview
5. Database schema (high-level)
6. Deployment strategy
7. Scaling strategy
8. Risk assessment & trade-offs
9. Migration plan (dari existing system kalau ada)
10. Timeline estimation per phase
```

---

## Prompt untuk Konten Kreatif

### Blog / Article

```text
Write a blog post with these specifications:

TITLE: [working title — AI bisa suggest alternatif]

SEO:
- Target keywords: [primary] | [secondary]
- Meta description: max 155 characters
- Slug: URL-friendly

STRUCTURE:
- Hook di opening paragraph
- Table of contents
- H2 dan H3 yang jelas dalam sections
- Code blocks dengan syntax highlighting
- Tips/notes dalam blockquote
- Kesimpulan yang actionable
- CTA di akhir

STYLE:
- Tone: conversational tapi informative
- Audience: intermediate developers
- English level: clear, avoid jargon
-sentence: short-medium, easy to scan
- Use analogies untuk konsep abstrak

LENGTH: 1500-2000 words
```

### Social Media

```text
Buat konten social media berikut:

PLATFORM: [LinkedIn / Twitter-X / Instagram]
TOPIC: [topik]
FORMAT: [single post / carousel / thread]
GOAL: [educate / engage / promote / build authority]
AUDIENCE: [siapa target audience-nya]

FORMAT POST:
1. Hook (baris pertama, harus attention-grabbing)
2. Value (inti pesan, educational/entertaining)
3. CTA (call to action)

CONSTRAINTS:
- Character limit: [max karakter]
- Tone: [professional / casual / witty]
- Emoji: [yes/no, how many]
- Hashtags: [jumlah, specific tags]

CONTOH TONE YANG DIINGINKAN:
[paste contoh post yang menurutmu bagus]

Generate 5 variasi, saya akan pilih yang terbaik.
```

---

## Common Pitfalls

### 1. ❌ Vague Prompts

```text
// BAD:
"Tutorial Docker"

// GOOD:
"Tutorial Docker untuk developer yang baru pertama kali 
dengan containerization. Fokus pada concepts dasar + 5 commands 
yang paling sering dipakai daily + 1 mini project: deploy 
nodejs app dengan PostgreSQL di docker compose. 
Audience: junior-mid level developer Indonesia. 
Bahasa: Indonesia dengan istilah teknis tetap English."
```

### 2. ❌ Too Many Tasks in One Prompt

```text
// BAD:
"Buat REST API untuk CRUD users + auth + file upload + 
email notification + dashboard + tests + dokumentasi"

// GOOD:
// Chain 1: "Rancang arsitektur REST API untuk sistem users"
// Chain 2: "Buat CRUD endpoints berdasarkan arsitektur ini"
// Chain 3: "Tambahkan autentikasi JWT"
// Chain 4: "Buat tests"
```

### 3. ❌ No Context

```text
// BAD:
"Buat query SQL untuk report penjualan"

// GOOD:
"Database: PostgreSQL 14. 
Tables: orders(id, user_id, total, status, created_date), 
        order_items(id, order_id, product_name, qty, price), 
        users(id, name, region).

Buat query untuk report: total penjualan per region per bulan 
untuk 6 bulan terakhir, termasuk growth rate dibanding bulan 
sebelum
```

### 4. ❌ Not Specifying Output Format

```text
// BAD:
"Apa saja fitur Next.js 14?"

// GOOD:
"Daftar 10 fitur utama Next.js 14 dalam format:
| Feature | What it does | Why it matters | Example use case |
Sertakan 1 code singkat untuk setiap feature."
```

### 5. ❌ Assuming AI Remembers

```text
// BAD: (di pesan ke-20):
"Ganti yang tadi sama version terbaru"

// GOOD:
"Masih di percobaan yang sama: [singkat konteksnya].
Sekarang ganti output sebelumnya dengan version terbaru."
```

### 6. ❌ Tidak Iterasi

```text
// BEST PRACTICE:
// Round 1: Initial prompt → get draft
// Round 2: "Tambahkan section tentang X"
// Round 3: "Buat bagian Y lebih detail"
// Round 4: "Perbaiki grammar, buat lebih concise"
// Round 5: "Review keseluruhan, pastikan konsisten"
```

---

## Prompt Templates

### Universal Template

```text
// ═══════════════════════════════════════
// UNIVERSAL PROMPT TEMPLATE
// ═══════════════════════════════════════

ROLE:
Kamu adalah [role/title] dengan keahlian di [domain].

CONTEXT:
[Situasi saat ini, background, constraints yang relevan]

TASK:
[Apa yang harus dibuat/dilakukan — spesifik]

INPUT:
[Data/materials/context yang disediakan]

FORMAT OUTPUT:
[Struktur, format, style yang diharapkan]

CONSTRAINTS:
- [Batasan 1]
- [Batasan 2]
- [Batasan 3]

QUALITY CRITERIA:
[Bagaimana mendefinisikan output yang "bagus"]

EXAMPLES:
[KALAU PENTING: contoh output yang diharapkan]
```

### Quick Templates

```text
// ── TEMPLATE: Explain Like I'm Five ──
"Jelaskan [KONSEP] seperti saya berusia 5 tahun. 
Gunakan analogi dari kehidupan sehari-hari. 
Hindari jargon teknis. Maksimal 200 kata."

// ── TEMPLATE: Pros/Cons Analysis ──
"Analisis [TOPIK] dalam format:
PROS (dengan penjelgan dan rating impact 1-5)
CONS (dengan penjelasan dan rating severity 1-5)
VERDICT: situasi kapan pilih vs tidak"

// ── TEMPLATE: Step-by-Step Tutorial ──
"Buat tutorial step-by-step untuk [TASK].
Setiap step: action + apa yang terjadi + cara verify berhasil.
Sertakan troubleshooting untuk common errors yang 
mungkin terjadi."

// ── TEMPLATE: Decision Matrix ──
"Buat decision matrix untuk memilih antara [OPSI A] dan [OPSI B].
Evaluasi berdasarkan kriteria: [K1], [K2], [K3].
Berikan bobot dan skor. Rekomendasikan pilihan terbaik."

// ── TEMPLATE: Code Review Checklist ──
"Review aspek berikut di code:
□ Security (SQL injection, XSS, auth)
□ Performance (unnecessary queries, N+1)
□ Error handling (try/catch, edge cases)
□ Type safety
□ Naming conventions
□ Test coverage
□ Documentation
□ DRY principle
□ SOLID violations
Rate: 🔴 Critical / 🟡 Warning / 🟢 OK per item"

// ── TEMPLATE: Weekly Report Generator ──
"Buat weekly report berdasarkan data berikut:
Completed: [list]
In Progress: [list]
Blockers: [list]
Plans Next Week: [list]

Format: concise, professional, 1 page max.
Fokus pada impact dan outcomes, bukan activity list."
```

---

## Catatan Penting

```
┌──────────────────────────────────────────────────────────────┐
│              PROMPT ENGINEERING CHEAT SHEET                   │
│                                                               │
│  1. Be Specific     → Vague input = vague output             │
│  2. Give Context    → Background helps AI understand         │
│  3. Set Role        → Role shapes the response style          │
│  4. Show Examples   → Few-shot > zero-shot (usually)         │
│  5. Define Format   → Table, list, JSON, code — specify      │
│  6. Add Constraints → Limits focus the output                │
│  7. Think Step      → CoT for complex problems              │
│  8. Iterate         → Refine, don't expect perfect #1        │
│  9. Chain           → Break complex tasks into steps         │
│ 10. Verify          → Always fact-check critical output       │
│                                                               │
│  REMEMBER:                                                    │
│  AI tidak tahu apa yang tidak kamu kasih tahu.               │
│  Semakin banyak context, semakin baik output.                │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **OpenAI Prompt Engineering Guide:** https://platform.openai.com/docs/guides/prompt-engineering
- **Anthropic Prompt Engineering:** https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview
- **Google Prompt Engineering:** https://developers.google.com/machine-learning/resources/prompt-eng
- **Prompt Engineering Guide:** https://www.promptingguide.ai
- **Awesome ChatGPT Prompts:** https://github.com/f/awesome-chatgpt-prompts
- **Learn Prompting:** https://learnprompting.org
- **OpenRouter Docs:** https://openrouter.ai/docs

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
