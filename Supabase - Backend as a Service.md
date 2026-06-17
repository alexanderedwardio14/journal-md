# Supabase — Backend as a Service

> Dokumentasi Supabase lengkap: autentikasi, database, storage, realtime, edge functions, dan client SDK.

## Daftar Isi

- [Apa itu Supabase?](#apa-itu-supabase)
- [Instalasi & Setup](#instalasi--setup)
- [Database](#database)
- [Row Level Security](#row-level-security)
- [Authentication](#authentication)
- [Storage](#storage)
- [Realtime](#realtime)
- [Edge Functions](#edge-functions)
- [Client SDK](#client-sdk)
- [Server Components Next.js](#server-components-nextjs)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## Apa itu Supabase?

**Supabase** adalah **open-source Backend as a Service (BaaS)** yang dibangun di atas PostgreSQL. Disebut "Firebase alternative" yang open-source.

| Fitur | Detail |
|---|---|
| **Database** | Full PostgreSQL (SQL joins, RLS, triggers, extensions) |
| **Auth** | Email, OAuth, Magic Link, Phone OTP |
| **Storage** | S3-compatible, CDN, image transform |
| **Realtime** | PostgreSQL listen/notify |
| **Edge Functions** | Deno/TypeScript serverless |
| **Auto API** | REST & GraphQL auto-generated |
| **Open source** | ✅ Self-hostable |
| **Free tier** | 500MB DB, 1GB storage, 50K MAU |

### Supabase vs Firebase

| Aspek | Supabase | Firebase |
|---|---|---|
| **Database** | PostgreSQL (SQL) | Firestore (NoSQL) |
| **Open source** | ✅ | ❌ |
| **Self-host** | ✅ | ❌ |
| **SQL joins** | ✅ | ❌ |
| **Vendor lock-in** | Low | High |

---

## Instalasi & Setup

```bash
# Buat project di https://supabase.com
# Pilih region: Singapore (ap-southeast-1)

# Install SDK
npm install @supabase/supabase-js

# Next.js (SSR support)
npm install @supabase/ssr
```

```env
# .env.local
NEXT_PUBLIC_SUPABASE_URL=https://xxxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...   # Server-only, JANGAN expose!
```

```ts
// lib/supabase/client.ts
import { createClient } from "@supabase/supabase-js";

export const supabase = createClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
);
```

---

## Database

Supabase memberikan **full PostgreSQL** — bukan database terbatas.

```sql
-- Buat table via SQL Editor di Dashboard
CREATE TABLE posts (
    id BIGSERIAL PRIMARY KEY,
    user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
    title VARCHAR(500) NOT NULL,
    slug VARCHAR(500) UNIQUE NOT NULL,
    content TEXT,
    status VARCHAR(20) DEFAULT 'draft' CHECK (status IN ('draft','published','archived')),
    published_at TIMESTAMPTZ,
    tags TEXT[] DEFAULT '{}',
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE profiles (
    id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
    username VARCHAR(50) UNIQUE NOT NULL,
    full_name VARCHAR(255),
    avatar_url TEXT,
    bio TEXT,
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE comments (
    id BIGSERIAL PRIMARY KEY,
    post_id BIGINT REFERENCES posts(id) ON DELETE CASCADE,
    user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
    content TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE likes (
    id BIGSERIAL PRIMARY KEY,
    post_id BIGINT REFERENCES posts(id) ON DELETE CASCADE,
    user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
    UNIQUE(post_id, user_id)
);

-- Trigger: buat profile otomatis saat signup
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO public.profiles (id, username, full_name)
    VALUES (
        NEW.id,
        COALESCE(NEW.raw_user_meta_data->>'username', split_part(NEW.email, '@', 1)),
        NEW.raw_user_meta_data->>'full_name'
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
    AFTER INSERT ON auth.users
    FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();
```

---

## Row Level Security

```sql
-- PENTING: Enable RLS di setiap table!
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;
ALTER TABLE comments ENABLE ROW LEVEL SECURITY;
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE likes ENABLE ROW LEVEL SECURITY;

-- posts policies
CREATE POLICY "Anyone can read published posts"
    ON posts FOR SELECT USING (status = 'published');

CREATE POLICY "Users can read own posts"
    ON posts FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can create posts"
    ON posts FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own posts"
    ON posts FOR UPDATE
    USING (auth.uid() = user_id)
    WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can delete own posts"
    ON posts FOR DELETE USING (auth.uid() = user_id);

-- profiles policies
CREATE POLICY "Anyone can read profiles"
    ON profiles FOR SELECT USING (true);

CREATE POLICY "Users can update own profile"
    ON profiles FOR UPDATE
    USING (auth.uid() = id)
    WITH CHECK (auth.uid() = id);

-- comments policies
CREATE POLICY "Anyone can read comments"
    ON comments FOR SELECT USING (true);

CREATE POLICY "Users can create comments"
    ON comments FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can delete own comments"
    ON comments FOR DELETE USING (auth.uid() = user_id);

-- likes policies
CREATE POLICY "Anyone can read likes"
    ON likes FOR SELECT USING (true);

CREATE POLICY "Users can like"
    ON likes FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can unlike"
    ON likes FOR DELETE USING (auth.uid() = user_id);
```

---

## Authentication

### Client-Side Auth

```tsx
// components/auth/sign-up-form.tsx
"use client";
import { useState } from "react";
import { supabase } from "@/lib/supabase/client";

export function SignUpForm() {
    const [email, setEmail] = useState("");
    const [password, setPassword] = useState("");
    const [loading, setLoading] = useState(false);
    const [message, setMessage] = useState("");

    const handleSignUp = async (e: React.FormEvent) => {
        e.preventDefault();
        setLoading(true);
        setMessage("");

        const { error } = await supabase.auth.signUp({
            email,
            password,
            options: {
                data: { username: email.split("@")[0] },
                emailRedirectTo: `${window.location.origin}/auth/callback`,
            },
        });

        if (error) {
            setMessage(error.message);
        } else {
            setMessage("Check your email for the confirmation link!");
        }
        setLoading(false);
    };

    return (
        <form onSubmit={handleSignUp} className="space-y-4">
            <input type="email" value={email} onChange={e => setEmail(e.target.value)} placeholder="Email" required />
            <input type="password" value={password} onChange={e => setPassword(e.target.value)} placeholder="Password (min 6)" minLength={6} required />
            <button type="submit" disabled={loading}>{loading ? "Signing up..." : "Sign Up"}</button>
            {message && <p>{message}</p>}
        </form>
    );
}
```

```tsx
// components/auth/login-form.tsx
"use client";
import { useState } from "react";
import { supabase } from "@/lib/supabase/client";

export function LoginForm() {
    const [email, setEmail] = useState("");
    const [password, setPassword] = useState("");
    const [loading, setLoading] = useState(false);
    const [error, setError] = useState("");

    const handleLogin = async (e: React.FormEvent) => {
        e.preventDefault();
        setLoading(true);
        setError("");

        const { error } = await supabase.auth.signInWithPassword({ email, password });

        if (error) setError(error.message);
        else window.location.href = "/dashboard";

        setLoading(false);
    };

    return (
        <form onSubmit={handleLogin} className="space-y-4">
            <input type="email" value={email} onChange={e => setEmail(e.target.value)} placeholder="Email" required />
            <input type="password" value={password} onChange={e => setPassword(e.target.value)} placeholder="Password" required />
            <button type="submit" disabled={loading}>{loading ? "Logging in..." : "Login"}</button>
            {error && <p className="text-red-500">{error}</p>}
        </form>
    );
}
```

### OAuth Providers

```tsx
// components/auth/oauth-buttons.tsx
"use client";
import { supabase } from "@/lib/supabase/client";

export function OAuthButtons() {
    const handleOAuth = async (provider: "github" | "google") => {
        await supabase.auth.signInWithOAuth({
            provider,
            options: { redirectTo: `${window.location.origin}/auth/callback` },
        });
    };

    return (
        <div className="space-y-2">
            <button onClick={() => handleOAuth("github")}>Continue with GitHub</button>
            <button onClick={() => handleOAuth("google")}>Continue with Google</button>
        </div>
    );
}
```

```ts
// Di Supabase Dashboard → Authentication → Providers:
# GitHub: Setup OAuth App di GitHub → masukkan Client ID + Secret
# Google: Setup OAuth di Google Cloud → masukkan Client ID + Secret
```

### Magic Link

```tsx
const { error } = await supabase.auth.signInWithOtp({
    email,
    options: { emailRedirectTo: `${window.location.origin}/auth/callback` },
});
```

### Auth Callback

```ts
// app/auth/callback/route.ts
import { createClient } from "@/lib/supabase/server";
import { NextRequest, NextResponse } from "next/server";

export async function GET(request: NextRequest) {
    const requestUrl = new URL(request.url);
    const code = requestUrl.searchParams.get("code");

    if (code) {
        const supabase = await createClient();
        await supabase.auth.exchangeCodeForSession(code);
    }

    return NextResponse.redirect(new URL("/dashboard", request.url));
}
```

### Get Session & User

```tsx
"use client";
import { useEffect, useState } from "react";
import { supabase } from "@/lib/supabase/client";
import type { User } from "@supabase/supabase-js";

export function useUser() {
    const [user, setUser] = useState<User | null>(null);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        supabase.auth.getSession().then(({ data: { session } }) => {
            setUser(session?.user ?? null);
            setLoading(false);
        });

        const { data: { subscription } } = supabase.auth.onAuthStateChange((_event, session) => {
            setUser(session?.user ?? null);
        });

        return () => subscription.unsubscribe();
    }, []);

    return { user, loading };
}

// Usage
function Header() {
    const { user, loading } = useUser();
    if (loading) return <div>Loading...</div>;
    return <div>{user ? `Hello, ${user.email}` : "Not logged in"}</div>;
}
```

---

## Storage

```tsx
// Upload file
async function uploadFile(file: File) {
    const fileExt = file.name.split(".").pop();
    const fileName = `${Date.now()}.${fileExt}`;
    const filePath = `avatars/${fileName}`;

    const { data, error } = await supabase.storage
        .from("avatars")
        .upload(filePath, file, { upsert: true });

    if (error) throw error;

    // Get public URL
    const { data: { publicUrl } } = supabase.storage
        .from("avatars")
        .getPublicUrl(filePath);

    return publicUrl;
}

// Download file
const { data, error } = await supabase.storage
    .from("avatars")
    .download("path/to/file.jpg");

// List files
const { data: files, error } = await supabase.storage
    .from("avatars")
    .list("folder", { limit: 10, offset: 0 });

// Delete file
const { error } = await supabase.storage
    .from("avatars")
    .remove(["path/to/file.jpg"]);

// Signed URL (private files)
const { data, error } = await supabase.storage
    .from("private-bucket")
    .createSignedUrl("path/to/file.pdf", 3600);  // 1 hour expiry
```

```sql
-- Storage policies (via SQL)
CREATE POLICY "Anyone can read avatars"
    ON storage.objects FOR SELECT
    USING (bucket_id = 'avatars');

CREATE POLICY "Users can upload avatars"
    ON storage.objects FOR INSERT
    WITH CHECK (bucket_id = 'avatars' AND auth.role() = 'authenticated');

CREATE POLICY "Users can update own avatars"
    ON storage.objects FOR UPDATE
    USING (bucket_id = 'avatars' AND auth.uid()::text = (storage.foldername(name))[1]);
```

---

## Realtime

```tsx
"use client";
import { useEffect, useState } from "react";
import { supabase } from "@/lib/supabase/client";

type Comment = { id: number; content: string; user_id: string; created_at: string };

export function RealtimeComments({ postId }: { postId: number }) {
    const [comments, setComments] = useState<Comment[]>([]);

    useEffect(() => {
        // Initial fetch
        supabase
            .from("comments")
            .select("*")
            .eq("post_id", postId)
            .order("created_at", { ascending: true })
            .then(({ data }) => {
                if (data) setComments(data);
            });

        // Subscribe to realtime changes
        const channel = supabase
            .channel(`comments:${postId}`)
            .on(
                "postgres_changes",
                {
                    event: "*",
                    schema: "public",
                    table: "comments",
                    filter: `post_id=eq.${postId}`,
                },
                (payload) => {
                    if (payload.eventType === "INSERT") {
                        setComments(prev => [...prev, payload.new as Comment]);
                    } else if (payload.eventType === "DELETE") {
                        setComments(prev => prev.filter(c => c.id !== payload.old.id));
                    } else if (payload.eventType === "UPDATE") {
                        setComments(prev => prev.map(c => c.id === payload.new.id ? payload.new as Comment : c));
                    }
                }
            )
            .subscribe();

        return () => {
            supabase.removeChannel(channel);
        };
    }, [postId]);

    return (
        <ul>
            {comments.map(comment => (
                <li key={comment.id}>{comment.content}</li>
            ))}
        </ul>
    );
}
```

---

## Edge Functions

```bash
# Install Supabase CLI
npm install -g supabase

# Login
supabase login

# Init functions
supabase functions new my-function
```

```ts
// supabase/functions/my-function/index.ts
import { serve } from "https://deno.land/std@0.168.0/http/server.ts";
import { createClient } from "https://esm.sh/@supabase/supabase-js@2";

serve(async (req: Request) => {
    try {
        const supabase = createClient(
            Deno.env.get("SUPABASE_URL")!,
            Deno.env.get("SUPABASE_SERVICE_ROLE_KEY")!
        );

        const { name } = await req.json();

        const { data, error } = await supabase
            .from("greetings")
            .insert({ name })
            .select()
            .single();

        if (error) throw error;

        return new Response(JSON.stringify({ data }), {
            headers: { "Content-Type": "application/json" },
            status: 200,
        });
    } catch (err) {
        return new Response(JSON.stringify({ error: err.message }), {
            headers: { "Content-Type": "application/json" },
            status: 400,
        });
    }
});
```

```bash
# Deploy
supabase functions deploy my-function

# Set secrets
supabase secrets set MY_API_KEY=xxx

# Test locally
supabase functions serve my-function
```

```ts
// Call from client
const { data, error } = await supabase.functions.invoke("my-function", {
    body: { name: "John" },
});
```

---

## Client SDK

### CRUD Operations

```ts
import { supabase } from "@/lib/supabase/client";

// ── SELECT ──
const { data, error } = await supabase
    .from("posts")
    .select("*, profiles(username, avatar_url), comments(count)")
    .eq("status", "published")
    .order("published_at", { ascending: false })
    .range(0, 9);  // Pagination: offset 0, limit 10

// ── INSERT ──
const { data, error } = await supabase
    .from("posts")
    .insert({
        title: "My Post",
        slug: "my-post",
        content: "Content...",
        user_id: user.id,
    })
    .select()
    .single();

// ── UPDATE ──
const { data, error } = await supabase
    .from("posts")
    .update({ title: "Updated Title", status: "published" })
    .eq("id", postId)
    .select()
    .single();

// ── DELETE ──
const { error } = await supabase
    .from("posts")
    .delete()
    .eq("id", postId);

// ── UPSERT ──
const { data, error } = await supabase
    .from("likes")
    .upsert(
        { post_id: 1, user_id: user.id },
        { onConflict: "post_id,user_id" }
    );

// ── RPC (stored procedure) ──
const { data, error } = await supabase.rpc("get_user_stats", {
    user_id: user.id,
});
```

### Type-Safe Client

```ts
// types/database.ts — Generate via: npx supabase gen types typescript --project-id xxx > types/database.ts

export type Database = {
    public: {
        Tables: {
            posts: {
                Row: {
                    id: number;
                    user_id: string;
                    title: string;
                    slug: string;
                    content: string | null;
                    status: string;
                    published_at: string | null;
                    tags: string[] | null;
                    metadata: Json;
                    created_at: string;
                    updated_at: string;
                };
                Insert: {
                    id?: number;
                    user_id: string;
                    title: string;
                    slug: string;
                    content?: string | null;
                    status?: string;
                    published_at?: string | null;
                    tags?: string[] | null;
                    metadata?: Json;
                };
                Update: {
                    title?: string;
                    content?: string | null;
                    status?: string;
                    published_at?: string | null;
                };
            };
            profiles: {
                Row: { id: string; username: string; full_name: string | null; avatar_url: string | null; };
                Insert: { id: string; username: string; full_name?: string | null; avatar_url?: string | null; };
                Update: { username?: string; full_name?: string | null; avatar_url?: string | null; };
            };
        };
    };
};

// Type-safe client
import { createClient } from "@supabase/supabase-js";
import type { Database } from "./types/database";

export const supabase = createClient<Database>(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
);

// Sekarang semua query type-checked!
const { data } = await supabase.from("posts").select("*");  // data typed as posts.Row[]
```

---

## Server Components Next.js

```ts
// lib/supabase/server.ts
import { createServerClient } from "@supabase/ssr";
import { cookies } from "next/headers";

export async function createClient() {
    const cookieStore = await cookies();

    return createServerClient(
        process.env.NEXT_PUBLIC_SUPABASE_URL!,
        process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
        {
            cookies: {
                getAll() {
                    return cookieStore.getAll();
                },
                setAll(cookiesToSet) {
                    try {
                        cookiesToSet.forEach(({ name, value, options }) =>
                            cookieStore.set(name, value, options)
                        );
                    } catch {
                        // Server Component — cookies() readonly
                        // Handle di middleware atau server action
                    }
                },
            },
        }
    );
}
```

```tsx
// app/dashboard/page.tsx — Server Component
import { createClient } from "@/lib/supabase/server";
import { redirect } from "next/navigation";

export default async function DashboardPage() {
    const supabase = await createClient();

    const { data: { user } } = await supabase.auth.getUser();
    if (!user) redirect("/login");

    // Fetch data langsung di server — tidak lewat client!
    const { data: posts } = await supabase
        .from("posts")
        .select("*, profiles(username)")
        .eq("user_id", user.id)
        .order("created_at", { ascending: false });

    const { data: profile } = await supabase
        .from("profiles")
        .select("*")
        .eq("id", user.id)
        .single();

    return (
        <div>
            <h1>Dashboard</h1>
            <p>Welcome, {profile?.full_name || user.email}</p>
            <h2>Your Posts ({posts?.length || 0})</h2>
            {posts?.map(post => (
                <div key={post.id}>
                    <h3>{post.title}</h3>
                    <span>By {post.profiles?.username}</span>
                </div>
            ))}
        </div>
    );
}
```

```ts
// app/actions.ts — Server Actions dengan Supabase
"use server";

import { createClient } from "@/lib/supabase/server";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";

export async function createPost(formData: FormData) {
    const supabase = await createClient();
    const { data: { user } } = await supabase.auth.getUser();
    if (!user) throw new Error("Unauthorized");

    const title = formData.get("title") as string;
    const content = formData.get("content") as string;
    const slug = title.toLowerCase().replace(/\s+/g, "-");

    const { error } = await supabase.from("posts").insert({
        title,
        slug,
        content,
        user_id: user.id,
    });

    if (error) throw error;

    revalidatePath("/dashboard");
    redirect("/dashboard");
}

export async function deletePost(postId: number) {
    const supabase = await createClient();
    const { error } = await supabase.from("posts").delete().eq("id", postId);
    if (error) throw error;
    revalidatePath("/dashboard");
}
```

```ts
// middleware.ts — Refresh session
import { createServerClient } from "@supabase/ssr";
import { NextRequest, NextResponse } from "next/server";

export async function middleware(request: NextRequest) {
    const res = NextResponse.next();
    const supabase = createServerClient(
        process.env.NEXT_PUBLIC_SUPABASE_URL!,
        process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
        {
            cookies: {
                getAll: () => request.cookies.getAll(),
                setAll: (cookies) => cookies.forEach(({ name, value, options }) =>
                    res.cookies.set(name, value, options)
                ),
            },
        }
    );

    // Refresh session jika expired
    await supabase.auth.getUser();
    return res;
}

export const config = {
    matcher: ["/dashboard/:path*", "/profile/:path*", "/((?!_next/static|favicon.ico).*)"],
};
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────┐
│                  SUPABASE BEST PRACTICES                      │
│                                                               │
│  SECURITY                                                     │
│  ✅ Enable RLS di SEMUA table (termasuk public)              │
│  ✅ JANGAN pakai service_role key di client                  │
│  ✅ Buat policies sebelum query data                         │
│  ✅ Test RLS dengan anon key, bukan service_role             │
│                                                               │
│  DATABASE                                                     │
│  ✅ Gunakan foreign keys & constraints                       │
│  ✅ Buat indexes untuk columns yang sering di-query          │
│  ✅ Gunakan triggers untuk updated_at                        │
│  ✅ Generate types dari database schema                      │
│                                                               │
│  AUTH                                                         │
│  ✅ Setup email templates di Dashboard                       │
│  ✅ Configure redirect URLs                                   │
│  ✅ Handle auth state changes via onAuthStateChange          │
│  ✅ Pakai middleware untuk protect routes                    │
│                                                               │
│  PERFORMANCE                                                  │
│  ✅ Select hanya columns yang dibutuhkan                     │
│  ✅ Gunakan pagination (.range())                            │
│  ✅ Batasi realtime subscriptions                            │
│  ✅ Gunakan connection pooling (Supabase handle ini)         │
│                                                               │
│  STORAGE                                                      │
│  ✅ Setup CORS untuk custom domains                          │
│  ✅ Gunakan image transformation untuk thumbnails            │
│  ✅ Batasi file size di policies                             │
│                                                               │
│  EDGE FUNCTIONS                                               │
│  ✅ Handle CORS untuk browser requests                       │
│  ✅ Validate input dengan Zod                                │
│  ✅ Set secrets via supabase secrets set                     │
└──────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **Supabase Docs:** https://supabase.com/docs
- **Supabase Dashboard:** https://supabase.com/dashboard
- **JavaScript SDK:** https://supabase.com/docs/reference/javascript
- **Next.js Auth:** https://supabase.com/docs/guides/auth/server-side/nextjs
- **Row Level Security:** https://supabase.com/docs/guides/auth/row-level-security
- **Edge Functions:** https://supabase.com/docs/guides/functions
- **Supabase GitHub:** https://github.com/supabase/supabase

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
