# SaaS — Software as a Service

> Dokumentasi SaaS lengkap: konsep, architecture, multi-tenancy, billing, deployment, dan best practices.

## Daftar Isi
- [Apa itu SaaS?](#apa-itu-saas)
- [SaaS vs PaaS vs IaaS](#saas-vs-paas-vs-iaas)
- [SaaS Architecture](#saas-architecture)
- [Multi-Tenancy](#multi-tenancy)
- [Authentication & Authorization](#authentication--authorization)
- [Billing & Subscription](#billing--subscription)
- [API Design](#api-design)
- [Deployment](#deployment)
- [Security](#security)
- [Monitoring & Observability](#monitoring--observability)
- [Scaling](#scaling)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## Apa itu SaaS?

**SaaS (Software as a Service)** adalah model software delivery dimana aplikasi di-host secara central dan diakses via internet, biasanya dengan model berlangganan.

```
┌──────────────────────────────────────────────────────────────────┐
│                    SAAS MODEL                                     │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    SaaS Provider                          │   │
│  │                                                            │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │   │
│  │  │Application│  │ Database │  │  Cache   │  │ Storage  │  │   │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘  │   │
│  │                                                            │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐                │   │
│  │  │ Billing  │  │  Auth    │  │Analytics │                │   │
│  │  └──────────┘  └──────────┘  └──────────┘                │   │
│  └──────────────────────────────────────────────────────────┘   │
│                           │                                       │
│              ┌────────────┼────────────┐                         │
│              │            │            │                          │
│         ┌────▼───┐   ┌────▼───┐   ┌────▼───┐                    │
│         │Tenant A│   │Tenant B│   │Tenant C│                    │
│         │(Acme)  │   │(Globex)│   │(Initech)│                   │
│         └────────┘   └────────┘   └────────┘                    │
│                                                                   │
│  CHARACTERISTICS:                                                 │
│  ✅ Centralized hosting & management                             │
│  ✅ Subscription-based pricing                                   │
│  ✅ Automatic updates                                            │
│  ✅ Multi-tenant architecture                                    │
│  ✅ Access via web browser / API                                 │
│  ✅ Pay-as-you-go atau tiered plans                              │
└──────────────────────────────────────────────────────────────────┘
```

### SaaS vs PaaS vs IaaS

```
┌──────────────────────────────────────────────────────────────────┐
│              SAAS vs PAAS vs IAAS                                 │
│                                                                   │
│  IAAS (Infrastructure as a Service)                              │
│  → Provider manage: Hardware, Network, Virtualization            │
│  → You manage: OS, Runtime, App, Data                            │
│  → Contoh: AWS EC2, GCP Compute Engine, Azure VM                │
│  → Most control, most responsibility                             │
│                                                                   │
│  PAAS (Platform as a Service)                                     │
│  → Provider manage: Infrastructure + OS + Runtime                │
│  → You manage: App + Data                                        │
│  → Contoh: Heroku, AWS Elastic Beanstalk, Google App Engine     │
│  → Less infrastructure management                                │
│                                                                   │
│  SAAS (Software as a Service)                                     │
│  → Provider manage: Everything                                   │
│  → You manage: Nothing (just use the software)                   │
│  → Contoh: Gmail, Slack, Salesforce, Notion, Figma              │
│  → Least control, least responsibility                           │
│                                                                   │
│  ┌──────────────────────────────────────────────────────┐        │
│  │ On-Premise    │ IaaS        │ PaaS        │ SaaS    │        │
│  │ ──────────────│─────────────│─────────────│─────────│        │
│  │ App      (you)│ App    (you)│ App    (you)│ Managed │        │
│  │ Data     (you)│ Data   (you)│ Data   (you)│ Managed │        │
│  │ Runtime  (you)│ Runtime(you)│ Managed     │ Managed │        │
│  │ OS       (you)│ Managed     │ Managed     │ Managed │        │
│  │ HW       (you)│ Managed     │ Managed     │ Managed │        │
│  └──────────────────────────────────────────────────────┘        │
└──────────────────────────────────────────────────────────────────┘
```

---

## SaaS Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                      SAAS ARCHITECTURE                                 │
│                                                                       │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                        CDN (CloudFront/Fastly)                  │  │
│  └────────────────────────────┬───────────────────────────────────┘  │
│                               │                                      │
│  ┌────────────────────────────▼───────────────────────────────────┐  │
│  │                     API Gateway / Load Balancer                 │  │
│  └────────────────────────────┬───────────────────────────────────┘  │
│                               │                                      │
│  ┌──────────────┬─────────────┼─────────────┬──────────────┐        │
│  │              │             │             │              │        │
│  ▼              ▼             ▼             ▼              ▼        │
│ ┌──────┐   ┌──────┐   ┌──────────┐   ┌──────┐   ┌──────────┐      │
│ │Auth  │   │App   │   │Billing   │   │Notif │   │Analytics │      │
│ │Svc   │   │Svc   │   │Svc       │   │Svc   │   │Svc       │      │
│ └──┬───┘   └──┬───┘   └────┬─────┘   └──┬───┘   └────┬─────┘      │
│    │          │            │            │            │             │
│ ┌──▼──────────▼────────────▼────────────▼────────────▼──────────┐  │
│ │                    Message Broker (Kafka/SQS)                  │  │
│ └────────────────────────────┬───────────────────────────────────┘  │
│                               │                                      │
│  ┌──────────────┬─────────────┼─────────────┬──────────────┐        │
│  │              │             │             │              │        │
│  ▼              ▼             ▼             ▼              ▼        │
│ ┌──────┐   ┌──────┐   ┌──────────┐   ┌──────┐   ┌──────────┐      │
│ │Postgre│   │Redis │   │Elastic   │   │S3    │   │ClickHouse│      │
│ │SQL   │   │Cache │   │Search    │   │Store │   │Analytics │      │
│ └──────┘   └──────┘   └──────────┘   └──────┘   └──────────┘      │
└──────────────────────────────────────────────────────────────────────┘
```

### Core Components

| Component | Technology Options | Purpose |
|---|---|---|
| **API Gateway** | Kong, AWS API Gateway, Traefik | Routing, rate limiting, auth |
| **Auth Service** | Auth0, Clerk, Supabase Auth, Custom | Authentication & authorization |
| **App Service** | Node.js, Python, Go, Java | Business logic |
| **Billing Service** | Stripe, Chargebee, Recurly | Subscription & payment |
| **Notification** | SendGrid, SES, FCM, Custom | Email, push, SMS |
| **Analytics** | ClickHouse, BigQuery, Mixpanel | Usage tracking, metrics |
| **Database** | PostgreSQL, MySQL, MongoDB | Tenant data |
| **Cache** | Redis, Memcached | Session, rate limit, cache |
| **Storage** | S3, GCS, R2 | File storage |
| **Message Queue** | Kafka, SQS, RabbitMQ | Async processing |
| **Search** | Elasticsearch, Meilisearch | Full-text search |
| **CDN** | CloudFront, Fastly, Cloudflare | Static assets delivery |

---

## Multi-Tenancy

```
┌──────────────────────────────────────────────────────────────────┐
│                    MULTI-TENANCY MODELS                           │
│                                                                   │
│  1. SHARED DATABASE, SHARED SCHEMA (most multi-tenant)           │
│  ┌────────────────────────────────────────────────────────┐     │
│  │                    Database                             │     │
│  │  ┌──────────────────────────────────────────────────┐  │     │
│  │  │  users table                                      │  │     │
│  │  │  id | email | tenant_id | name | ...              │  │     │
│  │  │  1  | a@acme.com | acme | John | ...              │  │     │
│  │  │  2  | b@globex.com | globex | Jane | ...          │  │     │
│  │  │  3  | a@acme.com | acme | Bob | ...                │  │     │
│  │  └──────────────────────────────────────────────────┘  │     │
│  └────────────────────────────────────────────────────────┘     │
│  ✅ Highest density, lowest cost                                │
│  ✅ Simplest to manage                                          │
│  ❌ Data isolation depends on application code                  │
│  ❌ Noisy neighbor risk                                         │
│  → Best untuk: Small-medium tenants, cost-sensitive            │
│                                                                   │
│  2. SHARED DATABASE, SEPARATE SCHEMA                            │
│  ┌────────────────────────────────────────────────────────┐     │
│  │                    Database                             │     │
│  │  ┌────────────────┐  ┌────────────────┐                │     │
│  │  │ acme schema    │  │ globex schema  │                │     │
│  │  │ users table    │  │ users table    │                │     │
│  │  │ projects table │  │ projects table │                │     │
│  │  └────────────────┘  └────────────────┘                │     │
│  └────────────────────────────────────────────────────────┘     │
│  ✅ Good data isolation                                         │
│  ✅ Shared infrastructure cost                                  │
│  ❌ More complex migrations                                     │
│  ❌ Still shared DB resources                                   │
│  → Best untuk: Medium tenants, need data isolation              │
│                                                                   │
│  3. SEPARATE DATABASE (most isolated)                            │
│  ┌────────────────┐  ┌────────────────┐                         │
│  │  Acme DB        │  │  Globex DB      │                        │
│  │  users table    │  │  users table    │                        │
│  │  projects table │  │  projects table │                        │
│  └────────────────┘  └────────────────┘                         │
│  ✅ Best data isolation                                          │
│  ✅ Independent scaling                                         │
│  ✅ Custom schema per tenant                                     │
│  ❌ Highest cost                                                 │
│  ❌ Complex management (many DBs)                                │
│  → Best untuk: Enterprise tenants, compliance requirements       │
│                                                                   │
│  HYBRID APPROACH (recommended):                                  │
│  → Free tier: Shared DB shared schema                           │
│  → Pro tier: Shared DB separate schema                          │
│  → Enterprise: Separate database                                │
└──────────────────────────────────────────────────────────────────┘
```

```typescript
// Multi-Tenant Middleware (Node.js + Express)
import { Request, Response, NextFunction } from 'express';

interface TenantContext {
    tenantId: string;
    plan: string;
    dbConnection: any;
}

declare global {
    namespace Express {
        interface Request {
            tenant: TenantContext;
        }
    }
}

// Resolve tenant from subdomain, header, or JWT
export async function tenantMiddleware(req: Request, res: Response, next: NextFunction) {
    // Get tenant identifier from subdomain
    const host = req.headers.host || '';
    const subdomain = host.split('.')[0];

    // Or from header
    // const tenantId = req.headers['x-tenant-id'] as string;

    // Or from JWT
    // const token = req.headers.authorization?.split(' ')[1];
    // const decoded = jwt.verify(token, SECRET);
    // const tenantId = decoded.tenantId;

    if (!subdomain || subdomain === 'www') {
        return res.status(400).json({ error: 'Tenant identifier required' });
    }

    // Lookup tenant
    const tenant = await tenantService.getBySubdomain(subdomain);
    if (!tenant) {
        return res.status(404).json({ error: 'Tenant not found' });
    }

    if (tenant.status === 'suspended') {
        return res.status(403).json({ error: 'Account suspended' });
    }

    // Set tenant context
    req.tenant = {
        tenantId: tenant.id,
        plan: tenant.plan,
        dbConnection: await getTenantConnection(tenant),
    };

    next();
}

// Row-Level Security (PostgreSQL) untuk shared schema
// Migration
async function setupRLS(tenantId: string) {
    // Enable RLS on tables
    await db.query(`ALTER TABLE projects ENABLE ROW LEVEL SECURITY`);

    // Create policy
    await db.query(`
        CREATE POLICY tenant_isolation ON projects
        USING (tenant_id = current_setting('app.current_tenant_id', true)::uuid)
    `);
}

// Set tenant context per request
async function setTenantContext(req: Request, res: Response, next: NextFunction) {
    await db.query(`SET app.current_tenant_id = '${req.tenant.tenantId}'`);
    next();
}
```

---

## Authentication & Authorization

```typescript
// SaaS Auth Architecture
// → Centralized auth service
// → JWT tokens dengan tenant context
// → RBAC per tenant

// JWT Payload
interface JWTPayload {
    sub: string;              // User ID
    email: string;
    tenantId: string;         // Tenant context
    role: string;             // admin, member, viewer
    permissions: string[];    // ["projects:read", "projects:write"]
    plan: string;             // free, pro, enterprise
    iat: number;
    exp: number;
}

// Auth Service
class AuthService {
    async register(email: string, password: string, tenantName: string) {
        // Create tenant
        const tenant = await this.tenantService.create({ name: tenantName, plan: 'free' });

        // Create user
        const user = await this.userService.create({
            email,
            password: await bcrypt.hash(password, 12),
            tenantId: tenant.id,
            role: 'admin',
        });

        // Create default resources for tenant
        await this.provisionTenant(tenant.id);

        return { user, tenant };
    }

    async login(email: string, password: string) {
        const user = await this.userService.findByEmail(email);
        if (!user) throw new Error('Invalid credentials');

        if (!await bcrypt.compare(password, user.password)) {
            throw new Error('Invalid credentials');
        }

        const tenant = await this.tenantService.getById(user.tenantId);

        const token = jwt.sign({
            sub: user.id,
            email: user.email,
            tenantId: tenant.id,
            role: user.role,
            permissions: await this.getPermissions(user),
            plan: tenant.plan,
        }, process.env.JWT_SECRET, { expiresIn: '7d' });

        return { token, user, tenant };
    }

    async provisionTenant(tenantId: string) {
        // Run tenant-specific migrations
        await this.migrationService.runForTenant(tenantId);

        // Create default data
        await this.seedService.seedDefaults(tenantId);

        // Setup billing
        await this.billingService.createCustomer(tenantId);
    }
}
```

---

## Billing & Subscription

```typescript
// SaaS Billing Architecture
// → Stripe integration
// → Subscription management
│→ Usage-based metering
│→ Plan enforcement

// Subscription Plans
const PLANS = {
    free: {
        name: 'Free',
        price: 0,
        interval: 'month',
        features: {
            users: 3,
            projects: 5,
            storage: '1GB',
            apiCalls: 10000,
            support: 'community',
        },
    },
    pro: {
        name: 'Pro',
        priceId: 'price_xxx',
        price: 29,
        interval: 'month',
        features: {
            users: 10,
            projects: 50,
            storage: '50GB',
            apiCalls: 100000,
            support: 'email',
        },
    },
    enterprise: {
        name: 'Enterprise',
        priceId: 'price_yyy',
        price: 99,
        interval: 'month',
        features: {
            users: Infinity,
            projects: Infinity,
            storage: '500GB',
            apiCalls: 1000000,
            support: 'priority',
        },
    },
};

// Billing Service
class BillingService {
    async createSubscription(tenantId: string, plan: string) {
        const customer = await this.getOrCreateCustomer(tenantId);
        const planConfig = PLANS[plan];

        const subscription = await stripe.subscriptions.create({
            customer: customer.id,
            items: [{ price: planConfig.priceId }],
            payment_behavior: 'default_incomplete',
            expand: ['latest_invoice.payment_intent'],
        });

        await this.subscriptionRepo.create({
            tenantId,
            stripeSubscriptionId: subscription.id,
            plan,
            status: subscription.status,
            currentPeriodEnd: new Date(subscription.current_period_end * 1000),
        });

        return subscription;
    }

    // Usage metering (untuk usage-based pricing)
    async recordUsage(tenantId: string, metric: string, quantity: number) {
        await this.usageRepo.record({ tenantId, metric, quantity, timestamp: new Date() });

        // Check limits
        const usage = await this.getUsage(tenantId, metric);
        const plan = await this.getTenantPlan(tenantId);
        const limit = PLANS[plan].features[metric];

        if (limit !== Infinity && usage >= limit * 0.8) {
            await this.notificationService.send(tenantId, 'usage_warning', {
                metric,
                usage,
                limit,
                percentage: Math.round((usage / limit) * 100),
            });
        }

        if (limit !== Infinity && usage >= limit) {
            await this.enforceLimit(tenantId, metric);
        }
    }

    // Stripe webhook handler
    async handleWebhook(event: Stripe.Event) {
        switch (event.type) {
            case 'customer.subscription.updated':
                await this.handleSubscriptionUpdated(event.data.object);
                break;
            case 'customer.subscription.deleted':
                await this.handleSubscriptionCancelled(event.data.object);
                break;
            case 'invoice.payment_failed':
                await this.handlePaymentFailed(event.data.object);
                break;
        }
    }
}
```

---

## Deployment

```yaml
# docker-compose.yml untuk SaaS
version: '3.8'
services:
  api:
    image: my-saas-api:latest
    deploy:
      replicas: 3
    environment:
      DATABASE_URL: postgresql://user:***@postgres:5432/myapp
      REDIS_URL: redis://redis:6379
      JWT_SECRET: ${JWT_SECRET}
      STRIPE_SECRET_KEY: ${STRIPE_SECRET_KEY}
      STRIPE_WEBHOOK_SECRET: ${STRIPE_WEBHOOK_SECRET}

  worker:
    image: my-saas-worker:latest
    deploy:
      replicas: 2
    environment:
      DATABASE_URL: postgresql://user:***@postgres:5432/myapp
      REDIS_URL: redis://redis:6379

  scheduler:
    image: my-saas-scheduler:latest
    environment:
      DATABASE_URL: postgresql://user:***@postgres:5432/myapp

  postgres:
    image: postgres:16-alpine
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: user
      POSTGRES_PASSWORD: ***
    deploy:
      resources:
        limits:
          memory: 2G

  redis:
    image: redis:7-alpine
    volumes:
      - redisdata:/data
    deploy:
      resources:
        limits:
          memory: 512M

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro

volumes:
  pgdata:
  redisdata:
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────────┐
│                    SAAS BEST PRACTICES                            │
│                                                                   │
│  MULTI-TENANCY                                                    │
│  ✅ Hybrid approach (shared DB for small, separate for enterprise)│
│  ✅ Row-Level Security di database level                        │
│  ✅ Tenant context di setiap request                            │
│  ✅ Data isolation testing                                      │
│                                                                   │
│  AUTH & SECURITY                                                  │
│  ✅ JWT dengan short expiry + refresh tokens                    │
│  ✅ RBAC per tenant                                             │
│  ✅ SSO/SAML untuk enterprise                                   │
│  ✅ Tenant-scoped API keys                                      │
│  ✅ Rate limiting per tenant                                    │
│                                                                   │
│  BILLING                                                          │
│  ✅ Stripe untuk payment processing                             │
│  ✅ Webhook untuk subscription events                           │
│  ✅ Usage metering untuk usage-based pricing                    │
│  → Graceful degradation saat payment failed                      │
│                                                                   │
│  API DESIGN                                                       │
│  ✅ Versioning (/api/v1/, /api/v2/)                             │
│  ✅ Tenant identification (subdomain/header/JWT)                │
│  ✅ Pagination, filtering, sorting                              │
│  → Rate limiting per tenant                                     │
│                                                                   │
│  SCALING                                                          │
│  → Horizontal scaling untuk stateless services                  │
│  ✅ Database connection pooling                                 │
│  ✅ Cache aggressively (Redis)                                  │
│  ✅ Async processing untuk heavy tasks                          │
│                                                                   │
│  MONITORING                                                       │
│  → Per-tenant metrics                                           │
│  → Usage dashboards                                             │
│  → Alert on: errors, latency, usage limits                     │
│                                                                   │
│  DATA                                                             │
│  → Regular backups per tenant                                   │
│  → Data export capability                                       │
│  → GDPR compliance (data deletion)                              │
│  → Encryption at rest dan in transit                            │
└──────────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **SaaS Architecture:** https://aws.amazon.com/saas-factory
- **Stripe Billing:** https://stripe.com/docs/billing
- **Multi-Tenancy:** https://docs.microsoft.com/en-us/azure/architecture/guide/multitenant
- **The Twelve-Factor App:** https://12factor.net
- **SaaS Startup Guide:** https://www.saaspegasus.com

---

*Dibuat: 2026-06-16*
