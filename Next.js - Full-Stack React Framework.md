# Next.js — Full-Stack React Framework

> Dokumentasi Next.js lengkap: App Router, SSR/SSG/ISR, API Routes, dan best practices.

## Daftar Isi

- [Apa itu Next.js?](#apa-itu-nextjs)
- [Instalasi & Setup](#instalasi--setup)
- [App Router](#app-router)
- [Routing](#routing)
- [Rendering Strategies](#rendering-strategies)
- [Data Fetching](#data-fetching)
- [Server Components vs Client Components](#server-components-vs-client-components)
- [Server Actions](#server-actions)
- [API Routes](#api-routes)
- [Middleware](#middleware)
- [Styling](#styling)
- [Image & Font Optimization](#image--font-optimization)
- [Metadata & SEO](#metadata--seo)
- [Authentication](#authentication)
- [Deployment](#deployment)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## Apa itu Next.js?

**Next.js** adalah **full-stack React framework** dari Vercel yang menyediakan:

```
┌──────────────────────────────────────────────────────────────┐
│                      NEXT.JS                                 │
│                                                               │
│  ✅ App Router (file-based routing)                          │
│  ✅ Server Components (RSC)                                  │
│  ✅ SSR / SSG / ISR (rendering strategies)                   │
│  ✅ API Routes (backend dalam satu project)                  │
│  ✅ Server Actions (mutations tanpa API route)               │
│  ✅ Image / Font optimization                                │
│  ✅ Middleware (auth, redirect, rewrite)                     │
│  ✅ File-based routing dengan layouts, nested routes         │
│  ✅ Streaming & Suspense                                     │
│  ✅ Turbopak (fast bundler)                                  │
│  ✅ Deploy ke Vercel (zero config)                           │
└──────────────────────────────────────────────────────────────┘
```

### Next.js vs React Murni

| Aspek | React (CRA/Vite) | Next.js |
|---|---|---|
| **Routing** | Perlu React Router | Built-in (file-based) |
| **Rendering** | CSR only | SSR, SSG, ISR, CSR |
| **SEO** | Kurang baik (CSR) | Excellent (SSR/SSG) |
| **API** | Perlu backend terpisah | Built-in API routes |
| **Image** | Manual optimization | Auto optimization |
| **Performance** | Perlu manual setup | Built-in optimizations |

---

## Instalasi & Setup

```bash
# Buat project baru
npx create-next-app@latest my-app

# Pilihan saat setup:
# ✔ Would you like to use TypeScript? → Yes
# ✔ Would you like to use ESLint? → Yes
# ✔ Would you like to use Tailwind CSS? → Yes
# ✔ Would you like to use `src/` directory? → Yes
# ✔ Would you like to use App Router? → Yes (recommended)
# ✔ Would you like to customize the default import alias? → Yes
# ✔ What import alias would you like configured? → @/*

cd my-app
npm run dev        # http://localhost:3000
npm run build      # Production build
npm run start      # Run production build
```

### Struktur Project

```
my-app/
├── src/
│   ├── app/                    # App Router
│   │   ├── layout.tsx          # Root layout
│   │   ├── page.tsx            # Home page (/)
│   │   ├── loading.tsx         # Loading UI
│   │   ├── error.tsx           # Error boundary
│   │   ├── not-found.tsx       # 404 page
│   │   ├── globals.css         # Global styles
│   │   ├── about/
│   │   │   └── page.tsx        # /about
│   │   ├── blog/
│   │   │   ├── page.tsx        # /blog
│   │   │   ├── [slug]/
│   │   │   │   └── page.tsx    # /blog/:slug (dynamic)
│   │   │   └── loading.tsx     # Loading state
│   │   ├── dashboard/
│   │   │   ├── layout.tsx      # Dashboard layout (nested)
│   │   │   ├── page.tsx        # /dashboard
│   │   │   ├── settings/
│   │   │   │   └── page.tsx    # /dashboard/settings
│   │   │   └── @analytics/     # Parallel routes
│   │   └── api/
│   │       ├── users/
│   │       │   └── route.ts    # GET/POST /api/users
│   │       └── auth/
│   │           └── [...nextauth]/
│   │               └── route.ts
│   ├── components/             # React components
│   │   ├── ui/                 # Shared UI components
│   │   └── forms/              # Form components
│   ├── lib/                    # Utilities, configs
│   │   ├── db.ts               # Database connection
│   │   ├── auth.ts             # Auth config
│   │   └── utils.ts            # Helper functions
│   ├── hooks/                  # Custom hooks
│   ├── types/                  # TypeScript types
│   └── middleware.ts           # Next.js middleware
├── public/                     # Static assets
├── next.config.ts              # Next.js config
├── tailwind.config.ts          # Tailwind config
├── tsconfig.json
└── package.json
```

---

## App Router

### Layouts

```tsx
// src/app/layout.tsx — Root Layout (wajib)
import { Inter } from "next/font/google";
import "./globals.css";
import { AuthProvider } from "@/components/auth-provider";

const inter = Inter({ subsets: ["latin"] });

export const metadata = {
    title: "My App",
    description: "Built with Next.js",
};

export default function RootLayout({
    children,
}: {
    children: React.ReactNode;
}) {
    return (
        <html lang="id" suppressHydrationWarning>
            <body className={inter.className}>
                <AuthProvider>
                    {children}
                </AuthProvider>
            </body>
        </html>
    );
}
```

```tsx
// src/app/dashboard/layout.tsx — Nested Layout
import { Sidebar } from "@/components/sidebar";

export default function DashboardLayout({
    children,
}: {
    children: React.ReactNode;
}) {
    return (
        <div className="flex min-h-screen">
            <Sidebar />
            <main className="flex-1 p-6">{children}</main>
        </div>
    );
}
```

```tsx
// src/app/blog/layout.tsx — Blog Layout
export default function BlogLayout({
    children,
}: {
    children: React.ReactNode;
}) {
    return (
        <div className="max-w-4xl mx-auto px-4 py-8">
            <header className="mb-8">
                <h1 className="text-3xl font-bold">Blog</h1>
            </header>
            {children}
        </div>
    );
}
```

### Pages

```tsx
// src/app/page.tsx — Home Page (Server Component by default)
import { Suspense } from "react";
import { Hero } from "@/components/hero";
import { PostList } from "@/components/post-list";
import { PostListSkeleton } from "@/components/post-list-skeleton";

export default function HomePage() {
    return (
        <main>
            <Hero />
            <section className="max-w-6xl mx-auto px-4 py-12">
                <h2 className="text-2xl font-bold mb-6">Latest Posts</h2>
                <Suspense fallback={<PostListSkeleton />}>
                    <PostList />
                </Suspense>
            </section>
        </main>
    );
}
```

```tsx
// src/app/about/page.tsx
export const metadata = {
    title: "About Us",
    description: "Learn more about our company",
};

export default function AboutPage() {
    return (
        <main className="max-w-4xl mx-auto px-4 py-12">
            <h1 className="text-3xl font-bold mb-6">About Us</h1>
            <p>Company description...</p>
        </main>
    );
}
```

```tsx
// src/app/blog/[slug]/page.tsx
import { notFound } from "next/navigation";
import { Metadata } from "next";

interface PageProps {
    params: Promise<{ slug: string }>;
}

// Generate static params untuk SSG
export async function generateStaticParams() {
    const posts = await fetch("https://api.example.com/posts").then(r => r.json());
    return posts.map((post: { slug: string }) => ({ slug: post.slug }));
}

// Dynamic metadata
export async function generateMetadata({ params }: PageProps): Promise<Metadata> {
    const { slug } = await params;
    const post = await getPost(slug);
    if (!post) return { title: "Not Found" };

    return {
        title: post.title,
        description: post.excerpt,
        openGraph: {
            title: post.title,
            description: post.excerpt,
            images: [{ url: post.image }],
        },
    };
}

export default async function BlogPostPage({ params }: PageProps) {
    const { slug } = await params;
    const post = await getPost(slug);

    if (!post) notFound();

    return (
        <article className="max-w-3xl mx-auto px-4 py-12">
            <header className="mb-8">
                <h1 className="text-4xl font-bold mb-4">{post.title}</h1>
                <div className="flex items-center gap-4 text-gray-500">
                    <span>{post.author}</span>
                    <time>{new Date(post.date).toLocaleDateString("id-ID")}</time>
                </div>
            </header>
            <div className="prose prose-lg max-w-none">
                <div dangerouslySetInnerHTML={{ __html: post.content }} />
            </div>
        </article>
    );
}
```

### Loading & Error States

```tsx
// src/app/blog/loading.tsx
export default function BlogLoading() {
    return (
        <div className="max-w-4xl mx-auto px-4 py-8">
            <div className="animate-pulse space-y-4">
                {[1, 2, 3].map(i => (
                    <div key={i} className="h-32 bg-gray-200 rounded-lg" />
                ))}
            </div>
        </div>
    );
}
```

```tsx
// src/app/blog/error.tsx — Error boundary (harus Client Component)
"use client";

import { useEffect } from "react";

export default function BlogError({
    error,
    reset,
}: {
    error: Error & { digest?: string };
    reset: () => void;
}) {
    useEffect(() => {
        console.error(error);
    }, [error]);

    return (
        <div className="max-w-4xl mx-auto px-4 py-8 text-center">
            <h2 className="text-2xl font-bold mb-4">Something went wrong!</h2>
            <button
                onClick={reset}
                className="px-4 py-2 bg-blue-500 text-white rounded-lg"
            >
                Try again
            </button>
        </div>
    );
}
```

```tsx
// src/app/blog/[slug]/not-found.tsx
import Link from "next/link";

export default function PostNotFound() {
    return (
        <div className="max-w-4xl mx-auto px-4 py-16 text-center">
            <h1 className="text-6xl font-bold mb-4">404</h1>
            <p className="text-xl text-gray-600 mb-8">Post not found</p>
            <Link href="/blog" className="text-blue-500 hover:underline">
                ← Back to Blog
            </Link>
        </div>
    );
}
```

### Route Groups & Parallel Routes

```
src/app/
├── (marketing)/          # Route group (tidak affect URL)
│   ├── layout.tsx
│   ├── page.tsx          # /
│   ├── about/
│   │   └── page.tsx      # /about
│   └── pricing/
│       └── page.tsx      # /pricing
├── (dashboard)/          # Route group lain
│   ├── layout.tsx
│   ├── dashboard/
│   │   └── page.tsx      # /dashboard
│   └── settings/
│       └── page.tsx      # /settings
└── layout.tsx            # Root layout
```

```tsx
// src/app/dashboard/layout.tsx — Parallel Routes
export default function DashboardLayout({
    children,
    analytics,
    notifications,
}: {
    children: React.ReactNode;
    analytics: React.ReactNode;
    notifications: React.ReactNode;
}) {
    return (
        <div className="flex">
            <aside className="w-64">
                <nav>Dashboard Nav</nav>
            </aside>
            <main className="flex-1">{children}</main>
            <div className="w-80 space-y-4">
                <div>{analytics}</div>
                <div>{notifications}</div>
            </div>
        </div>
    );
}
```

---

## Routing

### Navigation

```tsx
// ── LINK COMPONENT (Client-side navigation) ──
import Link from "next/link";

<nav>
    <Link href="/">Home</Link>
    <Link href="/about">About</Link>
    <Link href="/blog/my-post">Blog Post</Link>

    // Active link styling
    <Link
        href="/dashboard"
        className="nav-link"
        // Otomatis tau kalau active via usePathname
    >
        Dashboard
    </Link>

    // Scroll to top (default: true)
    <Link href="/page" scroll={false}>No scroll reset</Link>

    // Replace history (no back button)
    <Link href="/login" replace>Login</Link>

    // Prefetch (default: true di viewport)
    <Link href="/heavy-page" prefetch={false}>No prefetch</Link>
</nav>

// ── PROGRAMMATIC NAVIGATION ──
"use client";
import { useRouter, usePathname, useSearchParams } from "next/navigation";

function SearchBar() {
    const router = useRouter();
    const pathname = usePathname();
    const searchParams = useSearchParams();

    const handleSearch = (query: string) => {
        const params = new URLSearchParams(searchParams);
        params.set("q", query);
        router.push(`${pathname}?${params.toString()}`);
    };

    const currentQuery = searchParams.get("q") || "";

    return (
        <input
            value={currentQuery}
            onChange={e => handleSearch(e.target.value)}
            placeholder="Search..."
        />
    );
}

// ── REDIRECT (Server-side) ──
import { redirect } from "next/navigation";

async function createPost(formData: FormData) {
    "use server";
    await db.posts.create({ title: formData.get("title") });
    redirect("/blog");  // Server-side redirect
}

// ── NOTFOUND ──
import { notFound } from "next/navigation";

async function PostPage({ params }: { params: Promise<{ id: string }> }) {
    const { id } = await params;
    const post = await db.posts.findUnique({ where: { id } });
    if (!post) notFound();  // Tampilkan not-found.tsx
    return <div>{post.title}</div>;
}
```

### Dynamic Routes

```
src/app/
├── blog/
│   ├── page.tsx              # /blog
│   ├── [slug]/
│   │   └── page.tsx          # /blog/:slug
│   └── category/
│       └── [category]/
│           └── page.tsx      # /blog/category/:category
├── shop/
│   ├── [...slug]/
│   │   └── page.tsx          # /shop/a, /shop/a/b, /shop/a/b/c (catch-all)
│   └── [[...slug]]/
│       └── page.tsx          # /shop, /shop/a, /shop/a/b (optional catch-all)
```

```tsx
// src/app/shop/[...slug]/page.tsx
interface PageProps {
    params: Promise<{ slug: string[] }>;
}

export default async function ShopPage({ params }: PageProps) {
    const { slug } = await params;
    // /shop/clothes → slug = ["clothes"]
    // /shop/clothes/tshirts → slug = ["clothes", "tshirts"]

    return <div>Category path: {slug.join(" / ")}</div>;
}
```

---

## Rendering Strategies

```
┌──────────────────────────────────────────────────────────────┐
│                RENDERING STRATEGIES                           │
│                                                               │
│  SSG (Static Site Generation)                                │
│  ├── Build time: generate HTML                               │
│  ├── Runtime: serve static HTML                              │
│  ├── Best for: blog, docs, marketing pages                   │
│  └── export async function generateStaticParams()            │
│                                                               │
│  SSR (Server-Side Rendering)                                 │
│  ├── Build time: nothing special                             │
│  ├── Runtime: generate HTML per request                      │
│  ├── Best for: dynamic data, user-specific content           │
│  └── Default untuk Server Components dengan fetch            │
│                                                               │
│  ISR (Incremental Static Regeneration)                       │
│  ├── Build time: generate HTML                               │
│  ├── Runtime: revalidate after interval                      │
│  ├── Best for: semi-dynamic content (product catalog)        │
│  └── fetch(..., { next: { revalidate: 60 } })               │
│                                                               │
│  CSR (Client-Side Rendering)                                 │
│  ├── Build time: bundle JS                                   │
│  ├── Runtime: render di browser                              │
│  ├── Best for: interactive widgets, dashboards               │
│  └── "use client" + useEffect + fetch                        │
└──────────────────────────────────────────────────────────────┘
```

```tsx
// ── SSG: Static Generation ──
// Semua page di App Router yang tidak pakai dynamic functions = SSG by default

// Generate static params untuk dynamic routes
export async function generateStaticParams() {
    const posts = await db.posts.findAll();
    return posts.map(post => ({ slug: post.slug }));
}

// ── SSR: Dynamic Rendering ──
// Pakai dynamic functions: cookies(), headers(), searchParams
import { cookies } from "next/headers";

export default async function DashboardPage() {
    const cookieStore = await cookies();
    const token = cookieStore.get("token");
    // Ini membuat page jadi SSR (dynamic)

    const data = await fetch(`https://api.example.com/data?token=${token}`);
    return <div>{/* render data */}</div>;
}

// ── ISR: Revalidation ──
// Revalidate data setelah interval tertentu
async function getProducts() {
    return fetch("https://api.example.com/products", {
        next: { revalidate: 60 },  // Revalidate setiap 60 detik
    }).then(r => r.json());
}

// On-demand revalidation
// app/api/revalidate/route.ts
import { revalidatePath, revalidateTag } from "next/cache";

export async function POST(request: Request) {
    const { path, tag } = await request.json();

    if (path) revalidatePath(path);
    if (tag) revalidateTag(tag);

    return Response.json({ revalidated: true });
}
```

---

## Data Fetching

```tsx
// ── SERVER COMPONENT DATA FETCHING ──
// Di App Router, fetch langsung di Server Component!

// app/blog/page.tsx
export default async function BlogPage() {
    // Fetch langsung — tidak perlu useEffect!
    const posts = await fetch("https://api.example.com/posts", {
        cache: "force-cache",           // SSG (default)
        // cache: "no-store",           // SSR (always fresh)
        // next: { revalidate: 60 },    // ISR
        // next: { tags: ["posts"] },   // Tag untuk on-demand revalidation
    }).then(r => r.json());

    return (
        <div>
            {posts.map(post => (
                <PostCard key={post.id} post={post} />
            ))}
        </div>
    );
}

// ── PARALLEL DATA FETCHING ──
export default async function DashboardPage() {
    // Fetch secara paralel (bukan sequential)
    const [users, posts, stats] = await Promise.all([
        fetch("/api/users").then(r => r.json()),
        fetch("/api/posts").then(r => r.json()),
        fetch("/api/stats").then(r => r.json()),
    ]);

    return (
        <div>
            <UserList users={users} />
            <PostList posts={posts} />
            <Stats data={stats} />
        </div>
    );
}

// ── SEQUENTIAL DATA FETCHING (kalau butuh data sebelumnya) ──
export default async function PostPage({ params }: PageProps) {
    const { slug } = await params;
    const post = await getPost(slug);
    const author = await getAuthor(post.authorId);  // Butuh post dulu
    const comments = await getComments(post.id);     // Butuh post dulu

    return (
        <article>
            <h1>{post.title}</h1>
            <p>By {author.name}</p>
            <div>{post.content}</div>
            <Comments comments={comments} />
        </article>
    );
}

// ── STREAMING DENGAN SUSPENSE ──
import { Suspense } from "react";

export default function BlogPage() {
    return (
        <div>
            <h1>Blog</h1>
            <Suspense fallback={<PostListSkeleton />}>
                <PostList />           {/* Fetch di sini, stream saat ready */}
            </Suspense>
            <Suspense fallback={<SidebarSkeleton />}>
                <Sidebar />            {/* Fetch di sini, stream saat ready */}
            </Suspense>
        </div>
    );
}
```

---

## Server Components vs Client Components

```
┌──────────────────────────────────────────────────────────────┐
│          SERVER COMPONENTS vs CLIENT COMPONENTS               │
│                                                               │
│  SERVER COMPONENT (default)          CLIENT COMPONENT         │
│  ─────────────────────────           ──────────────────       │
│  ✅ Fetch data directly              ✅ useState, useEffect  │
│  ✅ Access DB directly               ✅ Event handlers       │
│  ✅ Keep secrets (API keys)          ✅ Browser APIs         │
│  ✅ Large dependencies (0 KB to      ✅ Interactivity        │
│     client)                          ✅ Custom hooks          │
│  ✅ SEO-friendly                     ❌ Cannot fetch data    │
│  ❌ No interactivity                    directly             │
│  ❌ No browser APIs                  ❌ JS bundle to client  │
│  ❌ No useState/useEffect                                  │
│                                                               │
│  Tambahkan "use client" di atas file untuk Client Component  │
└──────────────────────────────────────────────────────────────┘
```

```tsx
// ── SERVER COMPONENT (default, tanpa "use client") ──
// app/posts/page.tsx
import { db } from "@/lib/db";

export default async function PostsPage() {
    // Langsung query database!
    const posts = await db.post.findMany({
        include: { author: true },
        orderBy: { createdAt: "desc" },
    });

    return (
        <div>
            {posts.map(post => (
                <PostCard key={post.id} post={post} />
            ))}
        </div>
    );
}
```

```tsx
// ── CLIENT COMPONENT ("use client") ──
// app/components/search-bar.tsx
"use client";

import { useState, useTransition } from "react";
import { useRouter } from "next/navigation";

export function SearchBar() {
    const [query, setQuery] = useState("");
    const [isPending, startTransition] = useTransition();
    const router = useRouter();

    const handleSearch = (value: string) => {
        setQuery(value);
        startTransition(() => {
            router.push(`/search?q=${value}`);
        });
    };

    return (
        <div>
            <input
                value={query}
                onChange={e => handleSearch(e.target.value)}
                placeholder="Search..."
            />
            {isPending && <span>Searching...</span>}
        </div>
    );
}
```

```tsx
// ── MIXING SERVER + CLIENT COMPONENTS ──
// Server Component
import { ClientButton } from "./client-button";

export default async function Page() {
    const data = await getData();  // Server-side

    return (
        <div>
            <h1>{data.title}</h1>     {/* Server-rendered */}
            <ClientButton />           {/* Client-rendered */}
        </div>
    );
}

// Pass Server Component as children (recommended pattern)
// components/client-wrapper.tsx
"use client";
export function ClientWrapper({ children }: { children: React.ReactNode }) {
    const [open, setOpen] = useState(false);
    return (
        <div>
            <button onClick={() => setOpen(!open)}>Toggle</button>
            {open && children}  {/* Server Component passed as prop */}
        </div>
    );
}
```

---

## Server Actions

```tsx
// ── SERVER ACTION (pengganti API routes untuk mutations) ──

// app/actions/posts.ts
"use server";

import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";
import { db } from "@/lib/db";
import { auth } from "@/lib/auth";
import { z } from "zod";

const PostSchema = z.object({
    title: z.string().min(3).max(200),
    content: z.string().min(10),
    published: z.boolean().default(false),
});

export async function createPost(prevState: any, formData: FormData) {
    const session = await auth();
    if (!session) throw new Error("Unauthorized");

    const validated = PostSchema.safeParse({
        title: formData.get("title"),
        content: formData.get("content"),
        published: formData.get("published") === "on",
    });

    if (!validated.success) {
        return { errors: validated.error.flatten().fieldErrors };
    }

    await db.post.create({
        data: {
            ...validated.data,
            authorId: session.user.id,
        },
    });

    revalidatePath("/blog");
    redirect("/blog");
}

// app/actions/delete-post.ts
"use server";

export async function deletePost(id: string) {
    const session = await auth();
    if (!session) throw new Error("Unauthorized");

    await db.post.delete({ where: { id } });
    revalidatePath("/blog");
}
```

```tsx
// ── USING SERVER ACTION IN FORM ──
// app/blog/new/page.tsx
import { createPost } from "@/app/actions/posts";
import { useActionState } from "react";

export default function NewPostPage() {
    const [state, formAction, isPending] = useActionState(createPost, null);

    return (
        <form action={formAction} className="space-y-4">
            <div>
                <label htmlFor="title">Title</label>
                <input id="title" name="title" type="text" />
                {state?.errors?.title && (
                    <p className="text-red-500">{state.errors.title}</p>
                )}
            </div>

            <div>
                <label htmlFor="content">Content</label>
                <textarea id="content" name="content" rows={10} />
                {state?.errors?.content && (
                    <p className="text-red-500">{state.errors.content}</p>
                )}
            </div>

            <div>
                <label>
                    <input type="checkbox" name="published" />
                    Publish immediately
                </label>
            </div>

            <button type="submit" disabled={isPending}>
                {isPending ? "Creating..." : "Create Post"}
            </button>
        </form>
    );
}
```

```tsx
// ── SERVER ACTION DENGAN useOptimistic ──
"use client";

import { useOptimistic } from "react";
import { toggleTodo } from "@/app/actions/todos";

export function TodoList({ todos }: { todos: Todo[] }) {
    const [optimisticTodos, addOptimistic] = useOptimistic(
        todos,
        (state, updated: Todo) =>
            state.map(t => t.id === updated.id ? { ...t, done: !t.done } : t)
    );

    return (
        <ul>
            {optimisticTodos.map(todo => (
                <li key={todo.id}>
                    <form action={async () => {
                        addOptimistic(todo);
                        await toggleTodo(todo.id);
                    }}>
                        <button>{todo.done ? "✅" : "⬜"} {todo.text}</button>
                    </form>
                </li>
            ))}
        </ul>
    );
}
```

---

## API Routes

```tsx
// src/app/api/users/route.ts
import { NextRequest, NextResponse } from "next/server";
import { db } from "@/lib/db";
import { auth } from "@/lib/auth";

// GET /api/users
export async function GET(request: NextRequest) {
    const session = await auth();
    if (!session) {
        return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
    }

    const searchParams = request.nextUrl.searchParams;
    const page = parseInt(searchParams.get("page") || "1");
    const limit = parseInt(searchParams.get("limit") || "10");
    const search = searchParams.get("search") || "";

    const users = await db.user.findMany({
        where: search ? { name: { contains: search } } : {},
        skip: (page - 1) * limit,
        take: limit,
        select: { id: true, name: true, email: true },
    });

    return NextResponse.json({ users, page, limit });
}

// POST /api/users
export async function POST(request: NextRequest) {
    const session = await auth();
    if (!session) {
        return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
    }

    const body = await request.json();

    const user = await db.user.create({
        data: body,
        select: { id: true, name: true, email: true },
    });

    return NextResponse.json(user, { status: 201 });
}
```

```tsx
// src/app/api/users/[id]/route.ts
import { NextRequest, NextResponse } from "next/server";

type Context = { params: Promise<{ id: string }> };

// GET /api/users/:id
export async function GET(request: NextRequest, context: Context) {
    const { id } = await context.params;
    const user = await db.user.findUnique({ where: { id } });

    if (!user) {
        return NextResponse.json({ error: "Not found" }, { status: 404 });
    }

    return NextResponse.json(user);
}

// PATCH /api/users/:id
export async function PATCH(request: NextRequest, context: Context) {
    const { id } = await context.params;
    const body = await request.json();

    const user = await db.user.update({
        where: { id },
        data: body,
    });

    return NextResponse.json(user);
}

// DELETE /api/users/:id
export async function DELETE(request: NextRequest, context: Context) {
    const { id } = await context.params;
    await db.user.delete({ where: { id } });
    return NextResponse.json({ success: true });
}
```

---

## Middleware

```ts
// src/middleware.ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
    // ── AUTH CHECK ──
    const token = request.cookies.get("token")?.value;
    const isAuthPage = request.nextUrl.pathname.startsWith("/login");

    if (!token && !isAuthPage) {
        const loginUrl = new URL("/login", request.url);
        loginUrl.searchParams.set("callbackUrl", request.nextUrl.pathname);
        return NextResponse.redirect(loginUrl);
    }

    if (token && isAuthPage) {
        return NextResponse.redirect(new URL("/dashboard", request.url));
    }

    // ── ROLE-BASED ACCESS ──
    const userRole = request.cookies.get("role")?.value;
    if (request.nextUrl.pathname.startsWith("/admin") && userRole !== "admin") {
        return NextResponse.redirect(new URL("/unauthorized", request.url));
    }

    // ── RATE LIMITING (simple) ──
    const ip = request.ip ?? "127.0.0.1";
    const rateLimit = checkRateLimit(ip);
    if (rateLimit.exceeded) {
        return NextResponse.json(
            { error: "Too many requests" },
            { status: 429 }
        );
    }

    // ── ADD HEADERS ──
    const response = NextResponse.next();
    response.headers.set("x-pathname", request.nextUrl.pathname);
    return response;
}

// Jalankan middleware hanya di path tertentu
export const config = {
    matcher: [
        "/dashboard/:path*",
        "/admin/:path*",
        "/api/:path*",
        "/((?!_next/static|_next/image|favicon.ico).*)",
    ],
};
```

---

## Image & Font Optimization

```tsx
// ── IMAGE OPTIMIZATION ──
import Image from "next/image";

// Local image
import hero from "./hero.jpg";

export default function Page() {
    return (
        <>
            {/* Local image — auto optimize */}
            <Image src={hero} alt="Hero" priority />

            {/* Remote image — harus whitelist domain */}
            <Image
                src="https://example.com/photo.jpg"
                alt="Photo"
                width={800}
                height={600}
                priority              /* Preload (above the fold) */
                placeholder="blur"    /* Blur placeholder */
                blurDataURL="data:image/..."  /* Custom blur */
            />

            {/* Responsive fill */}
            <div className="relative h-64 w-full">
                <Image
                    src="/hero.jpg"
                    alt="Hero"
                    fill
                    className="object-cover"
                    sizes="(max-width: 768px) 100vw, 50vw"
                />
            </div>

            {/* Quality */}
            <Image src="/photo.jpg" alt="" width={400} height={300} quality={75} />
        </>
    );
}
```

```ts
// next.config.ts — Whitelist remote image domains
const nextConfig = {
    images: {
        remotePatterns: [
            { protocol: "https", hostname: "example.com" },
            { protocol: "https", hostname: "*.amazonaws.com" },
        ],
    },
};
```

```tsx
// ── FONT OPTIMIZATION ──
import { Inter, JetBrains_Mono } from "next/font/google";

const inter = Inter({
    subsets: ["latin"],
    display: "swap",
    variable: "--font-inter",
});

const mono = JetBrains_Mono({
    subsets: ["latin"],
    variable: "--font-mono",
});

// layout.tsx
export default function RootLayout({ children }) {
    return (
        <html lang="id" className={`${inter.variable} ${mono.variable}`}>
            <body className={inter.className}>{children}</body>
        </html>
    );
}

// CSS
// globals.css
body {
    font-family: var(--font-inter), system-ui, sans-serif;
}

code {
    font-family: var(--font-mono), monospace;
}
```

---

## Metadata & SEO

```tsx
// ── STATIC METADATA ──
import { Metadata } from "next";

export const metadata: Metadata = {
    title: {
        default: "My App",
        template: "%s | My App",  // "About | My App"
    },
    description: "My awesome Next.js app",
    keywords: ["nextjs", "react", "web"],
    authors: [{ name: "John Doe" }],
    openGraph: {
        title: "My App",
        description: "My awesome Next.js app",
        url: "https://example.com",
        siteName: "My App",
        images: [{ url: "/og-image.jpg", width: 1200, height: 630 }],
        locale: "id_ID",
        type: "website",
    },
    twitter: {
        card: "summary_large_image",
        title: "My App",
        images: ["/twitter-image.jpg"],
    },
    robots: {
        index: true,
        follow: true,
    },
};

// ── DYNAMIC METADATA ──
export async function generateMetadata({ params }: PageProps): Promise<Metadata> {
    const { slug } = await params;
    const post = await getPost(slug);

    return {
        title: post.title,
        description: post.excerpt,
        openGraph: {
            title: post.title,
            description: post.excerpt,
            images: [{ url: post.image }],
        },
    };
}

// ── STRUCTURED DATA ──
export default function PostPage() {
    const jsonLd = {
        "@context": "https://schema.org",
        "@type": "Article",
        headline: post.title,
        author: { "@type": "Person", name: post.author },
        datePublished: post.date,
    };

    return (
        <>
            <script
                type="application/ld+json"
                dangerouslySetInnerHTML={{ __html: JSON.stringify(jsonLd) }}
            />
            <article>...</article>
        </>
    );
}
```

---

## Authentication (NextAuth.js v5)

```bash
npm install next-auth@beta
```

```ts
// src/lib/auth.ts
import NextAuth from "next-auth";
import GitHub from "next-auth/providers/github";
import Google from "next-auth/providers/google";
import { PrismaAdapter } from "@auth/prisma-adapter";
import { db } from "./db";

export const { handlers, auth, signIn, signOut } = NextAuth({
    adapter: PrismaAdapter(db),
    providers: [
        GitHub({
            clientId: process.env.GITHUB_ID!,
            clientSecret: process.env.GITHUB_SECRET!,
        }),
        Google({
            clientId: process.env.GOOGLE_ID!,
            clientSecret: process.env.GOOGLE_SECRET!,
        }),
    ],
    session: { strategy: "jwt" },
    callbacks: {
        async session({ session, token }) {
            session.user.id = token.sub!;
            return session;
        },
    },
});
```

```ts
// src/app/api/auth/[...nextauth]/route.ts
import { handlers } from "@/lib/auth";
export const { GET, POST } = handlers;
```

```tsx
// src/app/components/auth-buttons.tsx
"use client";

import { signIn, signOut } from "next-auth/react";

export function SignInButton() {
    return <button onClick={() => signIn("github")}>Sign in with GitHub</button>;
}

export function SignOutButton() {
    return <button onClick={() => signOut()}>Sign out</button>;
}

// Server Component
import { auth } from "@/lib/auth";

export async function UserProfile() {
    const session = await auth();
    if (!session) return <SignInButton />;

    return (
        <div>
            <p>Hello, {session.user.name}</p>
            <SignOutButton />
        </div>
    );
}
```

---

## Deployment

```bash
# ── VERCEL (Recommended) ──
npm i -g vercel
vercel

# Atau connect GitHub repo → auto deploy on push

# ── SELF-HOSTED ──
npm run build
npm run start    # Runs on port 3000

# ── DOCKER ──
```

```dockerfile
# Dockerfile
FROM node:20-alpine AS base

FROM base AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM base AS runner
WORKDIR /app
ENV NODE_ENV=production

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static

USER nextjs
EXPOSE 3000
ENV PORT=3000

CMD ["node", "server.js"]
```

```ts
// next.config.ts — Enable standalone output
const nextConfig = {
    output: "standalone",
};
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────┐
│                  NEXT.JS BEST PRACTICES                       │
│                                                               │
│  COMPONENTS                                                   │
│  ├── Default: Server Component (no "use client")             │
│  ├── "use client" hanya kalau perlu interactivity            │
│  ├── Pass Server Components as children ke Client            │
│  │   Components                                              │
│  └── Keep Client Components as leaf nodes                    │
│                                                               │
│  DATA FETCHING                                                │
│  ├── Fetch di Server Component (bukan useEffect)             │
│  ├── Parallel fetching dengan Promise.all                    │
│  ├── Streaming dengan Suspense                               │
│  ├── ISR untuk semi-dynamic content                          │
│  └── On-demand revalidation untuk real-time                  │
│                                                               │
│  SERVER ACTIONS                                               │
│  ├── Pakai untuk form mutations                              │
│  ├── revalidatePath setelah mutation                         │
│  ├── useOptimistic untuk instant UI updates                  │
│  └── Validasi dengan Zod                                     │
│                                                               │
│  PERFORMANCE                                                  │
│  ├── Image: next/image dengan width/height                   │
│  ├── Font: next/font (zero layout shift)                     │
│  ├── Script: next/script dengan strategy                     │
│  ├── Dynamic import untuk heavy components                   │
│  └── Link prefetch (default: true)                           │
│                                                               │
│  SEO                                                          │
│  ├── Metadata API untuk setiap page                          │
│  ├── generateMetadata untuk dynamic pages                    │
│  ├── Structured data (JSON-LD)                               │
│  ├── Sitemap.ts untuk sitemap.xml                            │
│  └── robots.txt untuk robots                                 │
│                                                               │
│  SECURITY                                                     │
│  ├── Middleware untuk auth check                             │
│  ├── Server Actions untuk mutations (bukan API routes)       │
│  ├── Environment variables (NEXT_PUBLIC_ untuk client)       │
│  └── CSP headers di next.config.ts                           │
└──────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **Next.js Docs:** https://nextjs.org/docs
- **Next.js Learn:** https://nextjs.org/learn (free course)
- **NextAuth.js:** https://authjs.dev
- **Vercel Docs:** https://vercel.com/docs
- **Next.js Examples:** https://github.com/vercel/next.js/tree/canary/examples

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
