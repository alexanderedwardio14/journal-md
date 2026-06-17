# Vercel — Deployment Platform

> Dokumentasi Vercel: deployment, konfigurasi, Edge Functions, Analytics, dan best practices.

## Daftar Isi

- [Apa itu Vercel?](#apa-itu-vercel)
- [Instalasi & Setup](#instalasi--setup)
- [Deployment](#deployment)
- [Konfigurasi Proyek](#konfigurasi-proyek)
- [Environment Variables](#environment-variables)
- [Custom Domains](#custom-domains)
- [Edge Functions](#edge-functions)
- [Edge Config](#edge-config)
- [Analytics](#analytics)
- [Logs & Monitoring](#logs--monitoring)
- [Vercel CLI](#vercel-cli)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## Apa itu Vercel?

**Vercel** adalah **cloud platform untuk frontend frameworks** yang dibuat oleh tim di balik Next.js. Vercel menyediakan zero-config deployment untuk Next.js, React, Vue, Svelte, dan banyak framework lain.

```
┌──────────────────────────────────────────────────────────────┐
│                      VERCEL                                   │
│                                                               │
│  ✅ Zero-config deployment untuk 35+ frameworks              │
│  ✅ Global Edge Network (100+ locations)                     │
│  ✅ Automatic HTTPS / SSL                                    │
│  ✅ Preview deployments untuk setiap PR                      │
│  ✅ Edge Functions (serverless)                              │
│  ✅ Edge Middleware                                           │
│  ✅ Analytics (Web Vitals)                                   │
│  ✅ Speed Insights (Real User Monitoring)                    │
│  ✅ Cron Jobs                                                 │
│  ✅ Image Optimization                                       │
│  ✅ Blob Storage                                              │
│  ✅ KV Storage                                                │
│  ✅ PostgreSQL / Integration marketplace                      │
└──────────────────────────────────────────────────────────────┘
```

### Pricing

| Plan | Price | Key Limits |
|---|---|---|
| **Hobby** | Free | 100GB bandwidth, 6000 build minutes, 1 concurrent build |
| **Pro** | $20/mo | 1TB bandwidth, 6000 build minutes, 3 concurrent builds, Analytics |
| **Enterprise** | Custom | Unlimited, SSO, SLA, dedicated support |

---

## Instalasi & Setup

```bash
# Install Vercel CLI globally
npm install -g vercel

# Login
vercel login

# Link project (kalau sudah ada di Vercel dashboard)
vercel link
```

---

## Deployment

### Deploy via Git (Recommended)

```
1. Push code ke GitHub / GitLab / Bitbucket
2. Kunjungi https://vercel.com/new
3. Import repository
4. Pilih framework (Next.js, React, Vue, dll)
5. Configure project:
   - Root Directory
   - Build Command
   - Output Directory
6. Set Environment Variables
7. Deploy!

Setiap push ke main → auto deploy production
Setiap push ke branch / PR → auto deploy preview
```

### Deploy via CLI

```bash
# Deploy (otomatis detect framework)
vercel

# Deploy ke production
vercel --prod

# Deploy specific directory
vercel --cwd ./my-app

# Deploy dengan env vars
vercel --env DATABASE_URL=xxx --env API_KEY=yyy
```

### Connect Git & Auto Deploy

```bash
# Via Dashboard:
# Project Settings → Git → Connect Repository

# Branch mapping:
# main        → Production (my-app.vercel.app)
# develop     → Preview (my-app-git-develop-user.vercel.app)
# Pull Request → Preview (my-app-git-pr-123-user.vercel.app)
```

---

## Konfigurasi Proyek

### vercel.json

```json
{
    "framework": "nextjs",
    "buildCommand": "npm run build",
    "outputDirectory": ".next",
    "installCommand": "npm install",
    "regions": ["sin1"],

    "headers": [
        {
            "source": "/(.*)",
            "headers": [
                { "key": "X-Content-Type-Options", "value": "nosniff" },
                { "key": "X-Frame-Options", "value": "DENY" },
                { "key": "X-XSS-Protection", "value": "1; mode=block" },
                { "key": "Referrer-Policy", "value": "strict-origin-when-cross-origin" },
                { "key": "Permissions-Policy", "value": "camera=(), microphone=(), geolocation=()" }
            ]
        },
        {
            "source": "/api/(.*)",
            "headers": [
                { "key": "Cache-Control", "value": "no-store, max-age=0" }
            ]
        },
        {
            "source": "/_next/static/(.*)",
            "headers": [
                { "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }
            ]
        },
        {
            "source": "/images/(.*)",
            "headers": [
                { "key": "Cache-Control", "value": "public, max-age=86400" }
            ]
        }
    ],

    "redirects": [
        { "source": "/old-page", "destination": "/new-page", "permanent": true },
        { "source": "/blog/:slug", "destination": "/posts/:slug", "permanent": true },
        { "source": "/docs", "destination": "https://docs.example.com", "permanent": false }
    ],

    "rewrites": [
        { "source": "/api/:path*", "destination": "https://api.example.com/:path*" },
        { "source": "/assets/:path*", "destination": "https://cdn.example.com/:path*" }
    ],

    "cleanUrls": true,
    "trailingSlash": false
}
```

### next.config.ts (Vercel-specific)

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
    // Vercel-specific optimizations
    output: "standalone",           // Untuk Docker deployment

    images: {
        remotePatterns: [
            { protocol: "https", hostname: "example.com" },
            { protocol: "https", hostname: "*.supabase.co" },
        ],
        formats: ["image/avif", "image/webp"],
    },

    // Headers
    async headers() {
        return [
            {
                source: "/(.*)",
                headers: [
                    {
                        key: "Content-Security-Policy",
                        value: "default-src 'self'; script-src 'self' 'unsafe-eval' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self' data:; connect-src 'self' https://api.supabase.co;"
                    }
                ],
            },
        ];
    },

    // Redirects
    async redirects() {
        return [
            { source: "/home", destination: "/", permanent: true },
        ];
    },
};

export default nextConfig;
```

---

## Environment Variables

```bash
# Via CLI
vercel env add DATABASE_URL
# Pilih environment: Production / Preview / Development
# Masukkan value

# Via Dashboard:
# Project Settings → Environment Variables

# Pull env vars ke local
vercel env pull .env.local
```

```
Environment types:
  Production   → main branch deploys
  Preview      → branch/PR deploys
  Development  → vercel dev (local)
```

```
┌──────────────────────────────────────────────────────────┐
│  ENV VAR PREFIX        │  Available In                    │
├──────────────────────────────────────────────────────────┤
│  NEXT_PUBLIC_          │  Browser + Server (client bundle) │
│  (no prefix)           │  Server only (API, SSR)           │
└──────────────────────────────────────────────────────────┘
```

### Menggunakan di Next.js

```ts
// Server-side only (API routes, Server Components, Server Actions)
const dbUrl = process.env.DATABASE_URL;
const apiKey = process.env.API_KEY;

// Client + Server (exposed to browser)
const publicUrl = process.env.NEXT_PUBLIC_SUPABASE_URL;

// Edge Functions/Middleware
export const config = { runtime: 'edge' };
export default function middleware(req: Request) {
    const secret = process.env.EDGE_SECRET;
}
```

---

## Custom Domains

```
Dashboard → Project Settings → Domains → Add Domain

1. Masukkan domain: example.com
2. Vercel kasih DNS records yang harus di-set di DNS provider

DNS Setup (di domain registrar):
  Type:  A
  Name:  @
  Value: 76.76.21.21

  Type:  CNAME
  Name:  www
  Value: cname.vercel-dns.com

3. Tunggu propagation (bisa sampai 48 jam, biasanya 5-10 menit)
4. Vercel auto-provision SSL certificate (Let's Encrypt)
```

```bash
# Via CLI
vercel domains add example.com
vercel domains ls
vercel domains rm example.com

# Inspect domain
vercel domains inspect example.com
```

### Redirect apex ke www (atau sebaliknya)

```
DNS Setup:
  Type:  URL redirect (kalau ada di DNS provider)
  Name:  @
  Value: https://www.example.com

Atau pakai redirect vercel.json:
  { "source": "/", "destination": "https://www.example.com", "permanent": true }
```

---

## Edge Functions

```ts
// app/api/edge/route.ts
export const config = {
    runtime: "edge",
};

export default async function handler(request: Request) {
    const { searchParams } = new URL(request.url);
    const name = searchParams.get("name") || "World";

    return new Response(
        JSON.stringify({ message: `Hello, ${name}!` }),
        {
            status: 200,
            headers: {
                "Content-Type": "application/json",
                "Cache-Control": "s-maxage=60",  // Cache di edge 60 detik
            },
        }
    );
}
```

### Edge Middleware

```ts
// middleware.ts (root project)
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export const config = {
    matcher: ["/dashboard/:path*", "/admin/:path*", "/((?!api|_next/static).*)"],
};

export function middleware(request: NextRequest) {
    // ── AUTH CHECK ──
    const token = request.cookies.get("token")?.value;

    if (!token && request.nextUrl.pathname.startsWith("/dashboard")) {
        const loginUrl = new URL("/login", request.url);
        loginUrl.searchParams.set("from", request.nextUrl.pathname);
        return NextResponse.redirect(loginUrl);
    }

    // ── GEOLOCATION ──
    const country = request.geo?.country || "US";
    const city = request.geo?.city || "Unknown";

    const response = NextResponse.next();
    response.headers.set("x-country", country);
    response.headers.set("x-city", city);

    // ── A/B TESTING ──
    const bucket = request.cookies.get("bucket")?.value || Math.random() < 0.5 ? "a" : "b";
    const response2 = NextResponse.rewrite(
        new URL(`/${bucket}${request.nextUrl.pathname}`, request.url)
    );
    response2.cookies.set("bucket", bucket);
    return response2;
}
```

### Edge vs Node.js

| Aspek | Edge Functions | Node.js (Serverless) |
|---|---|---|
| **Cold start** | ~1ms | ~100-500ms |
| **Max duration** | 30s (Pro) | 60s (Hobby) / 300s (Pro) |
| **Memory** | 128MB | Up to 1024MB |
| **Node.js APIs** | Limited (Web APIs) | Full Node.js |
| **npm packages** | Limited | All |
| **Best for** | Auth, redirect, geo, A/B | Complex logic, DB queries |

---

## Edge Config

```bash
npm install @vercel/edge-config
```

```ts
// lib/edge-config.ts
import { get } from "@vercel/edge-config";

// Read dari Edge Functions / Middleware / Edge API Routes
export async function isFeatureEnabled(feature: string): Promise<boolean> {
    const flags = await get<{ [key: string]: boolean }>("feature-flags");
    return flags?.[feature] ?? false;
}
```

```
# Setup:
# Dashboard → Storage → Edge Config → Create
# Atau connect dari Supabase Integration

# Edge Config content (JSON):
{
  "feature-flags": {
    "new-dashboard": true,
    "beta-feature": false
  },
  "maintenance-mode": false
}
```

---

## Analytics

```
Dashboard → Analytics → Enable

Vercel Analytics memberikan:
  - Page views
  - Unique visitors
  - Top pages & referrers
  - Country data
  - Web Vitals (LCP, FID, CLS, FCP, TTFB, INP)
  - Speed Insights (real user monitoring)
```

```bash
# Install
npm install @vercel/analytics
```

```tsx
// app/layout.tsx
import { Analytics } from "@vercel/analytics/react";
import { SpeedInsights } from "@vercel/speed-insights/next";

export default function RootLayout({ children }) {
    return (
        <html>
            <body>
                {children}
                <Analytics />
                <SpeedInsights />
            </body>
        </html>
    );
}
```

```tsx
// Track custom events
import { track } from "@vercel/analytics";

function handlePurchase() {
    track("Purchase", { product: "Pro Plan", price: 20 });
}
```

---

## Logs & Monitoring

```bash
# Stream production logs
vercel logs

# Filter
vercel logs --filter="/api/users"
vercel logs --filter="status=500"
vercel logs --follow  # Real-time

# Via Dashboard:
# Project → Logs → Real-time logs
```

```
Log types:
  Function Logs    → Output dari API routes, SSR, Edge Functions
  Build Logs       → Build output
  Access Logs      → HTTP requests (status, path, duration)
```

---

## Vercel CLI

```bash
# ── AUTH ──
vercel login              # Login
vercel logout             # Logout
vercel whoami             # Cek user

# ── PROJECT ──
vercel                    # Deploy current directory
vercel --prod             # Deploy ke production
vercel --cwd ./my-app     # Deploy specific directory
vercel link               # Link ke existing project

# ── ENVIRONMENT ──
vercel env ls             # List env vars
vercel env add NAME       # Add env var
vercel env remove NAME    # Remove env var
vercel env pull           # Pull ke .env.local

# ── DOMAINS ──
vercel domains ls         # List domains
vercel domains add DOMAIN # Add domain
vercel domains inspect DOMAIN
vercel domains rm DOMAIN  # Remove domain

# ── DEPLOYMENTS ──
vercel ls                 # List deployments
vercel inspect DEPLOY_ID  # Inspect specific deployment
vercel rollback           # Rollback ke previous deployment

# ── ALIASES ──
vercel alias              # List aliases
vercel alias set DEPLOY_URL example.com  # Set alias

# ── LOGS ──
vercel logs               # Production logs
vercel logs --follow      # Real-time

# ── DEV ──
vercel dev                # Local dev (simulate Vercel)

# ── HELP ──
vercel --help
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────┐
│                  VERCEL BEST PRACTICES                        │
│                                                               │
│  DEPLOYMENT                                                   │
│  ✅ Connect Git untuk auto-deploy                            │
│  ✅ Review preview deployments sebelum merge ke main         │
│  ✅ Gunakan branch protection di main                        │
│  ✅ Set Environment Variables per environment                │
│                                                               │
│  PERFORMANCE                                                  │
│  ✅ Image: next/image dengan width/height                   │
│  ✅ Font: next/font (zero layout shift)                      │
│  ✅ Static assets: Cache-Control header                      │
│  ✅ Lazy load heavy components dengan dynamic import         │
│  ✅ pakai Edge Middleware untuk auth/redirect                │
│                                                               │
│  SECURITY                                                     │
│  ✅ JANGAN expose service keys ke NEXT_PUBLIC_ vars          │
│  ✅ Set security headers (CSP, X-Frame-Options, dll)         │
│  ✅ Limit CORS di API routes                                 │
│  ✅ Rate limiting di API routes                              │
│  ✅ Validasi input di Server Actions                         │
│                                                               │
│  MONITORING                                                   │
│  ✅ Enable Analytics + Speed Insights                        │
│  ✅ Monitor Web Vitals (LCP, CLS, INP)                       │
│  ✅ Set up alerts untuk error rate                           │
│  ✅ Check build logs untuk warnings                          │
│                                                               │
│  COST                                                         │
│  ✅ Monitor bandwidth usage (Hobby: 100GB/bulan)             │
│  ✅ Optimize image sizes                                     │
│  ✅ Cache API responses                                       │
│  ✅ Pakai Edge Functions untuk lightweight logic             │
│  ⚠️ Bandwidth exceeded = $40/100GB (Pro) / $0.40/GB (Enterprise)│
└──────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **Vercel Docs:** https://vercel.com/docs
- **Vercel CLI:** https://vercel.com/docs/cli
- **Edge Functions:** https://vercel.com/docs/functions
- **Edge Middleware:** https://vercel.com/docs/functions/edge-middleware
- **Analytics:** https://vercel.com/docs/analytics
- **Deploy Hooks:** https://vercel.com/docs/deployments/deploy-hooks
- **Cron Jobs:** https://vercel.com/docs/cron-jobs
- **Vercel Storage (Blob/KV/Postgres):** https://vercel.com/docs/storage

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
