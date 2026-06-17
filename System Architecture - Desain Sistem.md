# System Architecture — Desain Sistem Skalabel

> Dokumentasi system architecture: konsep, pattern, best practices, dan contoh arsitektur.

## Daftar Isi

- [Apa itu System Architecture?](#apa-itu-system-architecture)
- [Prinsip-Prinsip Dasar](#prinsip-prinsip-dasar)
- [Arsitektur Monolith](#arsitektur-monolith)
- [Microservices](#microservices)
- [Event-Driven Architecture](#event-driven-architecture)
- [Serverless Architecture](#serverless-architecture)
- [API Design](#api-design)
- [Caching Strategy](#caching-strategy)
- [Database Patterns](#database-patterns)
- [Message Queue](#message-queue)
- [Load Balancing](#load-balancing)
- [Contoh Arsitektur Real-World](#contoh-arsitektur-real-world)
- [Referensi](#referensi)

---

## Apa itu System Architecture?

**System Architecture** adalah desain tingkat tinggi dari sebuah sistem yang mendefinisikan:

```
┌──────────────────────────────────────────────────────────────┐
│                 SYSTEM ARCHITECTURE                           │
│                                                               │
│  → Struktur sistem (komponen & hubungannya)                 │
│  → Cara komponen berkomunikasi                               │
│  → Prinsip desain & keputusan teknis                         │
│  → Trade-offs yang diterima                                  │
│  → Scalability, reliability, maintainability                 │
└──────────────────────────────────────────────────────────────┘
```

### Untuk Apa?

| Aspek | Tujuan |
|---|---|
| **Komunikasi** | Stakeholder align tentang desain sistem |
| **Decision record** | Dokumentasi keputusan teknis + alasan |
| **Onboarding** | Engineer baru cepat paham sistem |
| **Planning** | Roadmap scaling & improvement |

---

## Prinsip-Prinsip Dasar

```
┌──────────────────────────────────────────────────────────────┐
│              ARCHITECTURE PRINCIPLES                          │
│                                                               │
│  1. SEPARATION OF CONCERNS                                    │
│     Pisahkan concern — setiap komponen punya tanggung jawab   │
│     tunggal                                                   │
│                                                               │
│  2. SINGLE RESPONSIBILITY                                    │
│     1 service = 1 domain = 1 reason to change                │
│                                                               │
│  3. LOOSE COUPLING                                            │
│     Komponen bergantung pada abstraction, bukan implmentasi  │
│                                                               │
│  4. HIGH COHESION                                             │
│     Fungsi yang berada di satu tempat                        │
│                                                               │
│  5. SCALABILITY                                               │
│     Horizontal scaling > Vertical scaling                    │
│     Design for 10x current load                               │
│                                                               │
│  6. FAULT TOLERANCE                                           │
│     Assume failure — design for graceful degradation          │
│     Circuit breaker, retry, fallback                         │
│                                                               │
│  7. OBSERVABILITY                                             │
│     Logs + Metrics + Traces = observability                  │
│     You can't fix what you can't see                         │
│                                                               │
│  8. SECURITY BY DESIGN                                        │
│     Defense in depth                                          │
│     Least privilege                                           │
│     Zero trust                                                │
│                                                               │
│  9. EVOLVABILITY                                              │
│     Design for change                                         │
│     Start simple, iterate                                     │
│     YAGNI — You Aren't Gonna Need It                         │
│                                                               │
│ 10. TRADE-OFFS                                                │
│     Every decision has a cost                                 │
│     Consistency vs Availability (CAP theorem)                │
│     Latency vs Throughput                                     │
│     Complexity vs Simplicity                                  │
└──────────────────────────────────────────────────────────────┘
```

---

## Arsitektur Monolith

```
┌───────────────────────────────────────────────────────────────┐
│                      MONOLITH                                  │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    Single Application                      │  │
│  │                                                            │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐    │  │
│  │  │   Auth   │ │  Orders  │ │ Payment  │ │ Inventory│    │  │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘    │  │
│  │                                                            │  │
│  │  ┌──────────────────────────────────────────────────────┐  │  │
│  │  │              Shared Database                         │  │  │
│  │  └──────────────────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  ✅ Simple to develop & deploy                                │
│  ✅ Easy testing (single codebase)                            │
│  ✅ No network latency between modules                        │
│  ❌ Hard to scale individual components                       │
│  ❌ Tight coupling                                            │
│  ❌ Long deployment cycles                                    │
│  ❌ Technology lock-in                                        │
└───────────────────────────────────────────────────────────────┘
```

### Kapan Pakai Monolith?

```
✅ Tim kecil (< 10 engineer)
✅ MVP / startup awal
✅ Domain yang belum jelas
✅ Traffic rendah-menengah
✅ Time to market penting

Contoh tools:
  - Next.js (full-stack)
  - Ruby on Rails
  - Django
  - Laravel
  - Express.js
```

---

## Microservices

```
┌───────────────────────────────────────────────────────────────────┐
│                       MICROSERVICES                                │
│                                                                    │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐              │
│  │  Auth   │  │  Order  │  │ Payment │  │Inventory│              │
│  │ Service │  │ Service │  │ Service │  │ Service │              │
│  │ ┌─────┐ │  │ ┌─────┐ │  │ ┌─────┐ │  │ ┌─────┐ │              │
│  │ │ DB  │ │  │ │ DB  │ │  │ │ DB  │ │  │ │ DB  │ │              │
│  │ └─────┘ │  │ └─────┘ │  │ └─────┘ │  │ └─────┘ │              │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘              │
│       │            │            │            │                    │
│       └────────────┼────────────┼────────────┘                    │
│                    │            │                                  │
│              ┌─────▼────────────▼─────┐                           │
│              │     Message Broker     │                           │
│              │   (Kafka / RabbitMQ)   │                           │
│              └────────────────────────┘                           │
│                                                                    │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │                      API Gateway                             │  │
│  │              (Kong / Nginx / AWS ALB)                       │  │
│  └─────────────────────────┬───────────────────────────────────┘  │
│                             │                                      │
│                        Clients                                     │
└───────────────────────────────────────────────────────────────────┘
```

### Microservices Patterns

```
1. SERVICE DECOMPOSITION
   - Pisahkan per business domain (DDD - Domain Driven Design)
   - 1 service = 1 bounded context
   - Database per service

2. API GATEWAY
   - Single entry point
   - Rate limiting, auth, routing
   - Response aggregation

3. SERVICE DISCOVERY
   - Consul, etcd, Eureka
   - Kubernetes Services (built-in)

4. CIRCUIT BREAKER
   - Hystrix, Resilience4j
   - Fail fast, fallback gracefully

5. SAGA PATTERN (distributed transactions)
   - Choreography: services communicate via events
   - Orchestration: central coordinator

6. CQRS (Command Query Responsibility Segregation)
   - Separate read & write models
   - Write DB optimized for writes, read DB for reads

7. EVENT SOURCING
   - Store events instead of current state
   - Rebuild state by replaying events
```

### Kapan Pakai Microservices?

```
✅ Tim besar (> 20 engineer)
✅ Domain yang jelas & kompleks
✅ Butuh scale individual components
✅ Different tech stack per service
✅ Independent deployment cycles

Trade-offs:
  ❌ Complex distributed system
  ❌ Network latency
  ❌ Operational overhead
  ❌ Data consistency challenges
  ❌ Debugging lebih sulit
```

---

## Event-Driven Architecture

```
┌───────────────────────────────────────────────────────────────────┐
│                  EVENT-DRIVEN ARCHITECTURE                         │
│                                                                    │
│  ┌──────────┐    ┌─────────────────────────┐    ┌──────────────┐  │
│  │  Order   │───▶│     Message Broker       │───▶│   Payment   │  │
│  │ Service  │    │   (Kafka / RabbitMQ)     │    │   Service   │  │
│  └──────────┘    │                          │    └──────────────┘  │
│                  │  Topics:                  │                      │
│  ┌──────────┐    │  - order.created         │    ┌──────────────┐  │
│  │  Auth    │───▶│  - payment.completed    │───▶│Notification │  │
│  │ Service  │    │  - user.registered      │    │  Service    │  │
│  └──────────┘    │                          │    └──────────────┘  │
│                  │                          │                      │
│                  │  Consumer Groups:        │    ┌──────────────┐  │
│                  │  - email-service         │───▶│  Analytics  │  │
│                  │  - sms-service           │    │   Service   │  │
│                  │  - push-service          │    └──────────────┘  │
│                  └─────────────────────────┘                       │
└───────────────────────────────────────────────────────────────────┘
```

```tsx
// Event-Driven Pattern dengan Kafka
// Producer (Order Service)
async function createOrder(orderData: OrderData) {
    const order = await db.orders.create(orderData);

    // Publish event
    await kafka.producer.send({
        topic: 'order.created',
        messages: [{
            key: order.id,
            value: JSON.stringify({
                event: 'order.created',
                data: {
                    orderId: order.id,
                    userId: order.userId,
                    total: order.total,
                    items: order.items,
                },
                timestamp: new Date().toISOString(),
            }),
        }],
    });

    return order;
}

// Consumer (Payment Service)
await kafka.consumer.subscribe({ topic: 'order.created' });
await kafka.consumer.run({
    eachMessage: async ({ message }) => {
        const event = JSON.parse(message.value!.toString());
        if (event.event === 'order.created') {
            await processPayment(event.data);
        }
    },
});

// Consumer (Notification Service) — consumer group sendiri
await kafka.consumer.subscribe({ topic: 'order.created', groupId: 'notification-service' });
await kafka.consumer.run({
    eachMessage: async ({ message }) => {
        const event = JSON.parse(message.value!.toString());
        await sendOrderConfirmation(event.data);
    },
});
```

---

## Serverless Architecture

```
┌───────────────────────────────────────────────────────────────────┐
│                    SERVERLESS ARCHITECTURE                         │
│                                                                    │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐              │
│  │  Auth   │  │ Process │  │Notifier │  │  CRUD   │              │
│  │Function │  │Payment  │  │Function │  │Function │              │
│  │(Lambda) │  │(Lambda) │  │(Lambda) │  │(Lambda) │              │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘              │
│       │            │            │            │                    │
│  ┌────▼────────────▼────────────▼────────────▼────┐              │
│  │              API Gateway                        │              │
│  │           (AWS / Vercel / Cloudflare)          │              │
│  └────────────────────────────────────────────────┘              │
│                                                                    │
│  ✅ No server management                                          │
│  ✅ Auto scaling (0 → 1000+ concurrent)                          │
│  ✅ Pay per execution                                             │
│  ✅ Fast deployment                                               │
│  ⚠️ Cold start latency                                            │
│  ⚠️ Vendor lock-in                                                │
│  ⚠️ Execution time limits (15 min Lambda)                        │
│  ⚠️ Complex debugging                                             │
└───────────────────────────────────────────────────────────────────┘
```

```ts
// AWS Lambda (Node.ts
import { APIGatewayProxyHandler } from "aws-lambda";
import { createClient } from "@supabase/supabase-js";

export const handler: APIGatewayProxyHandler = async (event) => {
    const { userId, title, content } = JSON.parse(event.body || "{}");

    const supabase = createClient(
        process.env.SUPABASE_URL!,
        process.env.SUPABASE_SERVICE_ROLE_KEY!
    );

    const { data, error } = await supabase
        .from("posts")
        .insert({ user_id: userId, title, content })
        .select()
        .single();

    if (error) {
        return { statusCode: 400, body: JSON.stringify({ error: error.message }) };
    }

    return { statusCode: 201, body: JSON.stringify(data) };
};
```

```ts
// Vercel Edge Function
import { NextRequest, NextResponse } from "next/server";
export const config = { runtime: "edge" };

export default async function handler(req: NextRequest) {
    const { searchParams } = new URL(req.url);
    const name = searchParams.get("name") || "World";

    return NextResponse.json(
        { message: `Hello, ${name}!` },
        {
            status: 200,
            headers: {
                "Cache-Control": "s-maxage=60",
                "Content-Type": "application/json",
            },
        }
    );
}
```

---

## API Design

### REST API Best Practices

```
┌──────────────────────────────────────────────────────────────┐
│                   REST API DESIGN                             │
│                                                               │
│  RESOURCES (nouns, bukan verbs)                              │
│  GET    /api/v1/users          → List users                  │
│  GET    /api/v1/users/:id      → Get user                    │
│  POST   /api/v1/users          → Create user                 │
│  PUT    /api/v1/users/:id      → Replace user                │
│  PATCH  /api/v1/users/:id      → Update user partial         │
│  DELETE /api/v1/users/:id      → Delete user                 │
│                                                               │
│  NESTED RESOURCES                                             │
│  GET    /api/v1/users/:id/posts → User's posts              │
│  POST   /api/v1/users/:id/posts → Create post for user      │
│  GET    /api/v1/posts/:id/comments                          │
│                                                               │
│  FILTERING & PAGINATION                                      │
│  GET /api/v1/posts?status=published&page=2&limit=20         │
│  GET /api/v1/posts?search=nextjs&sort=-created_at           │
│                                                               │
│  RESPONSE FORMAT                                              │
│  {                                                            │
│    "data": [...],                                             │
│    "meta": {                                                  │
│      "page": 2,                                               │
│      "limit": 20,                                             │
│      "total": 150,                                            │
│      "totalPages": 8                                          │
│    },                                                         │
│    "links": {                                                 │
│      "self": "/api/v1/posts?page=2",                         │
│      "next": "/api/v1/posts?page=3",                         │
│      "prev": "/api/v1/posts?page=1",                         │
│      "first": "/api/v1/posts?page=1",                        │
│      "last": "/api/v1/posts?page=8"                          │
│    }                                                          │
│  }                                                            │
│                                                               │
│  ERROR FORMAT                                                 │
│  {                                                            │
│    "error": {                                                 │
│      "code": "VALIDATION_ERROR",                             │
│      "message": "Invalid input data",                        │
│      "details": [                                            │
│        { "field": "email", "message": "Invalid email" }     │
│      ]                                                        │
│    }                                                          │
│  }                                                            │
│                                                               │
│  HTTP STATUS CODES                                            │
│  200 OK                  201 Created                         │
│  204 No Content          400 Bad Request                     │
│  401 Unauthorized        403 Forbidden                       │
│  404 Not Found           409 Conflict                        │
│  422 Unprocessable       429 Too Many Requests              │
│  500 Internal Error                                         │
│                                                               │
│  VERSIONING                                                   │
│  /api/v1/...  /api/v2/...  (URI versioning)                  │
│  Accept: application/vnd.example.v2+json (header)            │
└──────────────────────────────────────────────────────────────┘
```

### GraphQL

```graphql
type User {
    id: ID!
    name: String!
    email: String!
    posts: [Post!]!
    createdAt: String!
}

type Post {
    id: ID!
    title: String!
    content: String!
    author: User!
    comments: [Comment!]!
    status: PostStatus!
    createdAt: String!
    updatedAt: String!
}

enum PostStatus {
    DRAFT
    PUBLISHED
    ARCHIVED
}

type Query {
    users(page: Int, limit: Int): UserConnection!
    user(id: ID!): User
    posts(filter: PostFilter, page: Int): PostConnection!
    post(id: ID!): Post
}

input PostFilter {
    status: PostStatus
    authorId: ID
    search: String
}

type Mutation {
    createPost(input: CreatePostInput!): Post!
    updatePost(id: ID!, input: UpdatePostInput!): Post!
    deletePost(id: ID!): Boolean!
}

input CreatePostInput {
    title: String!
    content: String!
    status: PostStatus
}
```

---

## Caching Strategy

```
┌───────────────────────────────────────────────────────────────────┐
│                    CACHING STRATEGIES                              │
│                                                                    │
│  1. CACHE-ASIDE (Lazy Loading)                                    │
│     App → Check Cache → Miss → Fetch DB → Store Cache → Return   │
│     ✅ Lazy — only cache what's accessed                          │
│     ❌ Cache miss = slow first request                            │
│     ❌ Stale data possible                                        │
│                                                                    │
│  2. WRITE-THROUGH                                                 │
│     App → Write DB + Write Cache simultaneously                   │
│     ✅ Read always fast                                           │
│     ❌ Write slower (2 operations)                                │
│     ❌ Cache may have unused data                                │
│                                                                    │
│  3. WRITE-BEHIND (Write-Back)                                     │
│     App → Write Cache → Async Write DB                           │
│     ✅ Fast write                                                 │
│     ❌ Risk of data loss kalau cache down                        │
│                                                                    │
│  4. READ-THROUGH                                                  │
│     App → Cache (auto fetch from DB on miss) → Return            │
│     ✅ Transparent to application                                 │
│                                                                    │
│  TTL (Time To Live):                                              │
│     - Session data: 15-30 menit                                  │
│     - User profile: 1-24 jam                                     │
│     - Product catalog: 1-6 jam                                   │
│     - Static content: 24-72 jam                                  │
│                                                                    │
│  CACHE INVALIDATION:                                               │
│     - TTL-based expiration                                        │
│     - Write-time invalidation (update cache on write)             │
│     - Event-based (invalidate on data change)                     │
│     - Manual (purge specific keys)                                │
│                                                                    │
│  LAYERS:                                                           │
│     Browser Cache → CDN Cache → App Cache (Redis) → DB           │
└───────────────────────────────────────────────────────────────────┘
```

```ts
// Redis Cache Pattern (Node.js + ioredis)
import Redis from "ioredis";

const redis = new Redis(process.env.REDIS_URL);

// Cache-Aside Pattern
async function getPost(postId: string) {
    const cacheKey = `post:${postId}`;

    // 1. Check cache
    const cached = await redis.get(cacheKey);
    if (cached) return JSON.parse(cached);

    // 2. Cache miss → fetch from DB
    const post = await db.posts.findUnique({
        where: { id: postId },
        include: { author: true, comments: true },
    });

    if (!post) return null;

    // 3. Store in cache (TTL 1 jam)
    await redis.setex(cacheKey, 3600, JSON.stringify(post));

    return post;
}

// Write-Through: update cache saat write
async function updatePost(postId: string, data: any) {
    const post = await db.posts.update({ where: { id: postId }, data });

    // Update cache
    await redis.setex(`post:${postId}`, 3600, JSON.stringify(post));

    return post;
}

// Invalidate cache saat delete
async function deletePost(postId: string) {
    await db.posts.delete({ where: { id: postId } });

    // Invalidate
    await redis.del(`post:${postId}`);
    await redis.del(`posts:list`);
}

// Cache warming (pre-populate cache)
async function warmPostCache() {
    const recentPosts = await db.posts.findMany({
        where: { status: "published" },
        take: 100,
        orderBy: { publishedAt: "desc" },
    });

    const pipeline = redis.pipeline();
    for (const post of recentPosts) {
        pipeline.setex(`post:${post.id}`, 3600, JSON.stringify(post));
    }
    await pipeline.exec();
}
```

---

## Database Patterns

```
┌───────────────────────────────────────────────────────────────────┐
│                    DATABASE PATTERNS                               │
│                                                                    │
│  1. DATABASE PER SERVICE                                           │
│     Setiap microservice punya database sendiri                     │
│     ✅ Loose coupling                                              │
│     ✅ Independent scaling                                        │
│     ❌ No cross-service joins                                     │
│     ❌ Data duplication                                           │
│                                                                    │
│  2. CQRS (Command Query Responsibility Segregation)               │
│     Write DB (normalized) → Read DB (denormalized)               │
│     ✅ Optimized read performance                                 │
│     ✅ Independent scaling read vs write                         │
│     ❌ Eventual consistency                                       │
│     ❌ Complexity                                                 │
│                                                                    │
│  3. EVENT SOURCING                                                 │
│     Store events, bukan state                                     │
│     ✅ Full audit trail                                           │
│     ✅ Rebuild state from events                                  │
│     ❌ Complex querying                                           │
│     ❌ Event versioning nightmare                                 │
│                                                                    │
│  4. SHARDING                                                       │
│     Split data across multiple DB instances                       │
│     ✅ Horizontal scaling                                         │
│     ❌ Cross-shard queries sulit                                 │
│     ❌ Rebalancing complexity                                     │
│                                                                    │
│  5. REPLICATION                                                    │
│     Primary (write) → Replica (read)                              │
│     ✅ Read scaling                                               │
│     ✅ High availability                                         │
│     ❌ Replication lag                                            │
│                                                                    │
│  POLYGLOT PERSISTENCE:                                             │
│     PostgreSQL untuk transaksi                                    │
│     MongoDB untuk content/document                               │
│     Redis untuk cache/session                                    │
│     Elasticsearch untuk search                                   │
│     ClickHouse untuk analytics                                   │
└───────────────────────────────────────────────────────────────────┘
```

---

## Message Queue

```
┌───────────────────────────────────────────────────────────────────┐
│                      MESSAGE QUEUES                               │
│                                                                    │
│  KAFKA vs RABBITMQ vs SQS vs REDIS                                │
│                                                                    │
│  KAFKA                                                            │
│  ✅ High throughput (millions msg/sec)                            │
│  ✅ Persistent log (replay events)                                │
│  ✅ Event sourcing                                                │
│  ⚠️ Operational complexity                                       │
│  ⚠️ Overkill untuk simple use cases                              │
│                                                                    │
│  RABBITMQ                                                         │
│  ✅ Flexible routing (exchanges, bindings)                        │
│  ✅ Message acknowledgment                                        │
│  ✅ Dead letter queues                                            │
│  ⚠️ Lower throughput vs Kafka                                    │
│                                                                    │
│  AWS SQS                                                          │
│  ✅ Fully managed                                                 │
│  ✅ Easy to use                                                   │
│  ✅ Auto scaling                                                  │
│  ⚠️ Vendor lock-in                                               │
│  ⚠️ No message ordering (standard queue)                         │
│                                                                    │
│  REDIS PUBSUB / STREAMS                                          │
│  ✅ Ultra low latency                                             │
│  ✅ Simple                                                        │
│  ⚠️ No persistence guarantee (pubsub)                            │
│  ⚠️ Limited features                                              │
│                                                                    │
│  KAPAN PAKAI APA:                                                 │
│  Kafka    → Event sourcing, high throughput, log aggregation     │
│  RabbitMQ → Task queues, flexible routing, complex workflows     │
│  SQS      → Simple task queues, AWS ecosystem                    │
│  Redis    → Real-time pub/sub, simple queues, caching           │
└───────────────────────────────────────────────────────────────────┘
```

---

## Load Balancing

```
┌───────────────────────────────────────────────────────────────────┐
│                     LOAD BALANCING                                 │
│                                                                    │
│  ALGORITHMS:                                                       │
│  Round Robin        → Distribusi bergiliran                       │
│  Weighted Round Robin → Distribusi berdasarkan kapasitas          │
│  Least Connections  → Kirim ke server paling sinyal              │
│  IP Hash            → Client IP → specific server (session)      │
│  Least Response Time → Kirim ke server paling cepat              │
│                                                                    │
│  LAYERS:                                                           │
│  L4 (Transport)     → IP + port based (NLB)                      │
│  L7 (Application)   → HTTP header, path based (ALB/nginx)        │
│                                                                    │
│  HEALTH CHECKS:                                                    │
│  HTTP GET /health → expect 200 OK                                │
│  Interval: 10s                                                    │
│  Timeout: 5s                                                      │
│  Healthy threshold: 3 consecutive successes                      │
│  Unhealthy threshold: 3 consecutive failures                     │
│                                                                    │
│  SESSION PERSISTENCE (Sticky Sessions):                           │
│  → IP hash atau cookie-based                                     │
│  → Stateful apps yang butuh session di server spesifik            │
└───────────────────────────────────────────────────────────────────┘
```

---

## Contoh Arsitektur Real-World

### E-Commerce Platform

```
┌────────────────────────────────────────────────────────────────────────┐
│                    E-COMMERCE ARCHITECTURE                              │
│                                                                         │
│  Users ──▶ CDN (Cloudflare) ──▶ Load Balancer (ALB)                    │
│                                            │                            │
│                    ┌───────────────────────┼───────────────────────┐    │
│                    │                       │                       │    │
│              ┌─────▼─────┐          ┌─────▼─────┐          ┌─────▼──┐ │
│              │  Frontend  │          │   API     │          │ Admin  │ │
│              │  (Next.js) │          │  Gateway  │          │ Panel  │ │
│              │  SSR/SSG   │          │  (Kong/   │          │(React) │ │
│              └─────┬──────┘          │   Nginx)  │          └────────┘ │
│                    │                 └─────┬─────┘                     │
│                    │                       │                           │
│         ┌──────────┼───────────────────────┼──────────┐               │
│         │          │                       │          │               │
│   ┌─────▼────┐ ┌──▼──────┐ ┌──────────┐ ┌▼────┐ ┌───▼────┐         │
│   │Product   │ │  Order  │ │ Payment  │ │User │ │Notif.  │         │
│   │Service   │ │ Service │ │ Service  │ │Svc  │ │Service │         │
│   │(Node.js) │ │ (Node)  │ │ (Node)   │ │(Go) │ │(Node)  │         │
│   └────┬─────┘ └──┬──────┘ └────┬─────┘ └┬───┘ └───┬────┘         │
│        │          │            │         │         │               │
│   ┌────▼────┐ ┌──▼──────┐ ┌──▼─────┐ ┌─▼───┐ ┌──▼──────┐        │
│   │Product  │ │ Order   │ │Payment │ │User │ │Notif.   │        │
│   │DB (PG)  │ │ DB (PG) │ │ DB(PG) │ │DB(PG)│ │DB(PG)   │        │
│   └─────────┘ └─────────┘ └────────┘ └─────┘ └─────────┘         │
│        │          │            │         │         │               │
│   ┌────▼──────────▼────────────▼─────────▼─────────▼──────┐        │
│   │              Message Broker (Kafka)                     │        │
│   └────────────────────────────────────────────────────────┘        │
│        │          │            │         │         │               │
│   ┌────▼────┐ ┌──▼──────┐ ┌──▼─────┐ ┌─▼─────────▼──┐            │
│   │Elastic  │ │ Redis   │ │Stripe  │ │Email/SMS/Push │            │
│   │Search   │ │ Cache   │ │Webhook │ │Providers      │            │
│   └─────────┘ └─────────┘ └────────┘ └───────────────┘            │
└────────────────────────────────────────────────────────────────────────┘
```

### URL Shortener (Simple)

```
┌──────────────────────────────────────────────────────────────┐
│                URL SHORTENER ARCHITECTURE                     │
│                                                               │
│  User ──▶ CDN ──▶ Load Balancer                             │
│                        │                                      │
│              ┌─────────▼─────────┐                           │
│              │   API Server      │                           │
│              │   (Node.js/Go)    │                           │
│              └─────────┬─────────┘                           │
│                        │                                      │
│              ┌─────────▼─────────┐                           │
│              │   Redis Cache     │ ← Check cache first       │
│              │   (short→long)    │                           │
│              └─────────┬─────────┘                           │
│                        │ cache miss                           │
│              ┌─────────▼─────────┐                           │
│              │   PostgreSQL      │                           │
│              │   (url mappings)  │                           │
│              └────────────────────┘                           │
└──────────────────────────────────────────────────────────────┘
```

### Blog Platform (Serverless)

```
┌──────────────────────────────────────────────────────────────┐
│              BLOG PLATFORM (SERVERLESS)                       │
│                                                               │
│  User ──▶ Cloudflare CDN                                     │
│                │                                               │
│       ┌────────▼────────┐                                    │
│       │  Next.js (Vercel)│ ← SSG for blog posts             │
│       │  Frontend       │ ← SSR for dynamic pages           │
│       └────────┬────────┘                                    │
│                │                                               │
│       ┌────────▼────────┐                                    │
│       │  API Routes     │ ← Vercel Edge Functions           │
│       │  (Vercel)       │                                    │
│       └────────┬────────┘                                    │
│                │                                               │
│  ┌─────────────┼─────────────┐                               │
│  │             │             │                               │
│  ▼             ▼             ▼                               │
│ Supabase    Redis        S3/R2                              │
│ (Postgres)  (Cache)      (Images)                           │
│  - Auth                                                  │
│  - Posts                                                 │
│  - Comments                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **System Design Primer:** https://github.com/donnemartin/system-design-primer
- **High Scalability:** http://highscalability.com
- **AWS Architecture Center:** https://aws.amazon.com/architecture
- **Google Cloud Architecture:** https://cloud.google.com/architecture
- **Martin Fowler — Architecture:** https://martinfowler.com/architecture
- **The Twelve-Factor App:** https://12factor.net
- **Designing Data-Intensive Applications:** Martin Kleppmann (buku wajib)
- **System Design Interview:** Alex Xu (buku)
- **ByteByteGo:** https://bytebytego.com

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
