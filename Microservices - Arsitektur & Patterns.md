# Microservices — Arsitektur & Patterns

> Dokumentasi microservices lengkap: konsep, patterns, communication, deployment, dan best practices.

## Daftar Isi
- [Apa itu Microservices?](#apa-itu-microservices)
- [Monolith vs Microservices](#monolith-vs-microservices)
- [Service Decomposition](#service-decomposition)
- [Inter-Service Communication](#inter-service-communication)
  - [Synchronous (REST/gRPC)](#synchronous-restgrpc)
  - [Asynchronous (Message Queue)](#asynchronous-message-queue)
- [Service Discovery](#service-discovery)
- [API Gateway](#api-gateway)
- [Circuit Breaker](#circuit-breaker)
- [Saga Pattern](#saga-pattern)
- [CQRS](#cqrs)
- [Event Sourcing](#event-sourcing)
- [Distributed Tracing](#distributed-tracing)
- [Deployment Patterns](#deployment-patterns)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## Apa itu Microservices?

**Microservices** adalah pendekatan arsitektur dimana aplikasi dibangun sebagai **kumpulan kecil, independen services** yang masing-masing punya tanggung jawab spesifik dan berkomunikasi via network.

```
┌──────────────────────────────────────────────────────────────────┐
│                    MICROSERVICES ARCHITECTURE                     │
│                                                                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐         │
│  │  Auth    │  │  Order   │  │ Payment  │  │Inventory │         │
│  │ Service  │  │ Service  │  │ Service  │  │ Service  │         │
│  │ ┌──────┐ │  │ ┌──────┐ │  │ ┌──────┐ │  │ ┌──────┐ │         │
│  │ │ DB   │ │  │ │ DB   │ │  │ │ DB   │ │  │ │ DB   │ │         │
│  │ └──────┘ │  │ └──────┘ │  │ └──────┘ │  │ └──────┘ │         │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘         │
│       │             │             │             │                 │
│       └─────────────┼─────────────┼─────────────┘                 │
│                     │             │                               │
│              ┌──────▼─────────────▼──────┐                       │
│              │      Message Broker       │                       │
│              │    (Kafka / RabbitMQ)     │                       │
│              └──────────────────────────┘                       │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                      API Gateway                            │  │
│  │         (Kong / Nginx / AWS API Gateway)                   │  │
│  └─────────────────────────┬──────────────────────────────────┘  │
│                             │                                     │
│                        Clients                                    │
└──────────────────────────────────────────────────────────────────┘
```

### Karakteristik Microservices

```
1. Single Responsibility → 1 service = 1 business capability
2. Independently Deployable → Deploy tanpa affect service lain
3. Database per Service → Setiap service punya database sendiri
4. Decentralized → Tim autonomous per service
5. Failure Isolated → 1 service down tidak bikin semua down
6. Technology Agnostic → Bisa pakai bahasa/framework berbeda
7. Communication via API → REST, gRPC, atau message queue
```

---

## Monolith vs Microservices

```
┌──────────────────────────────────────────────────────────────────┐
│                    MONOLITH                                        │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                   Single Application                       │   │
│  │                                                            │   │
│  │  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐            │   │
│  │  │ Auth │ │Order │ │Paymnt│ │Invntry│ │Notif │            │   │
│  │  └──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘            │   │
│  │     └────────┼────────┼────────┼────────┘                 │   │
│  │              │        │        │                           │   │
│  │         ┌────▼────────▼────────▼────┐                     │   │
│  │         │      Shared Database       │                     │   │
│  │         └───────────────────────────┘                     │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                   │
│  ✅ Simple development & deployment                             │
│  ✅ Easy testing (single codebase)                              │
│  ✅ No network latency between modules                          │
│  ❌ Tight coupling                                               │
│  ❌ Scale all-or-nothing                                        │
│  ❌ Technology lock-in                                           │
│  ❌ Long deployment cycles                                       │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│                    MICROSERVICES                                  │
│                                                                   │
│  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐                │
│  │ Auth   │  │ Order  │  │Payment │  │Inventory│               │
│  │Service │  │Service │  │Service │  │Service │                │
│  │ ┌────┐ │  │ ┌────┐ │  │ ┌────┐ │  │ ┌────┐ │                │
│  │ │DB  │ │  │ │DB  │ │  │ │DB  │ │  │ │DB  │ │                │
│  │ └────┘ │  │ └────┘ │  │ └────┘ │  │ └────┘ │                │
│  └───┬────┘  └───┬────┘  └───┬────┘  └───┬────┘                │
│      └───────────┼───────────┼───────────┘                      │
│                  │           │                                    │
│           ┌──────▼───────────▼──────┐                            │
│           │    Message Broker       │                            │
│           └────────────────────────┘                            │
│                                                                   │
│  ✅ Independent scaling                                          │
│  ✅ Technology freedom                                           │
│  ✅ Independent deployment                                       │
│  ✅ Fault isolation                                              │
│  ❌ Distributed system complexity                               │
│  ❌ Network latency                                              │
│  ❌ Data consistency challenges                                 │
│  ❌ Operational overhead                                         │
│  ❌ Testing complexity                                           │
└──────────────────────────────────────────────────────────────────┘
```

### Kapan Pakai Monolith vs Microservices?

| Kondisi | Monolith | Microservices |
|---|---|---|
| Tim kecil (< 10 engineer) | ✅ | ❌ |
| Domain belum jelas | ✅ | ❌ |
| MVP / startup awal | ✅ | ❌ |
| Time to market penting | ✅ | ❌ |
| Tim besar (> 20 engineer) | ❌ | ✅ |
| Domain kompleks & jelas | ❌ | ✅ |
| Butuh scale individual | ❌ | ✅ |
| Different tech per service | ❌ | ✅ |
| Independent deployment | ❌ | ✅ |

---

## Service Decomposition

### Domain-Driven Design (DDD)

```
┌──────────────────────────────────────────────────────────────────┐
│                 DOMAIN-DRIVEN DESIGN (DDD)                        │
│                                                                   │
│  E-COMMERCE EXAMPLE:                                              │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    E-Commerce Platform                       │ │
│  │                                                              │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │ │
│  │  │   ORDER      │  │   CATALOG    │  │   CUSTOMER   │      │ │
│  │  │   BOUNDED    │  │   BOUNDED    │  │   BOUNDED    │      │ │
│  │  │   CONTEXT    │  │   CONTEXT    │  │   CONTEXT    │      │ │
│  │  │              │  │              │  │              │      │ │
│  │  │ - Order      │  │ - Product    │  │ - Customer   │      │ │
│  │  │ - OrderItem  │  │ - Category   │  │ - Address    │      │ │
│  │  │ - Shipping   │  │ - Inventory  │  │ - Profile    │      │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘      │ │
│  │                                                              │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │ │
│  │  │   PAYMENT    │  │ NOTIFICATION │  │   ANALYTICS  │      │ │
│  │  │   BOUNDED    │  │   BOUNDED    │  │   BOUNDED    │      │ │
│  │  │   CONTEXT    │  │   CONTEXT    │  │   CONTEXT    │      │ │
│  │  │              │  │              │  │              │      │ │
│  │  │ - Payment    │  │ - Email      │  │ - Reports    │      │ │
│  │  │ - Refund     │  │ - SMS        │  │ - Dashboard  │      │ │
│  │  │ - Invoice    │  │ - Push       │  │ - Metrics    │      │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘      │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  Setiap Bounded Context = 1 Microservice                        │
│  Setiap service punya: own DB, own API, own deployment          │
└──────────────────────────────────────────────────────────────────┘
```

### Decomposition Strategies

```
1. BY BUSINESS CAPABILITY
   Order Service, Payment Service, Inventory Service
   → Paling umum, align dengan business

2. BY SUBDOMAIN (DDD)
   Catalog Subdomain → Catalog Service
   Order Subdomain → Order Service
   → Lebih granular, align dengan domain experts

3. BY TRANSACTION
   Pisahkan services yang punya transaction boundaries berbeda
   → Menghindari distributed transactions

4. BY DATA OWNERSHIP
   Setiap service own data-nya
   → Tidak ada shared database

5. STRANGLER FIGURE PATTERN (migrasi dari monolith)
   → Secara bertahap extract services dari monolith
   → API Gateway route traffic ke service baru atau monolith lama
```

---

## Inter-Service Communication

### Synchronous (REST/gRPC)

```
┌──────────────────────────────────────────────────────────────────┐
│              SYNCHRONOUS COMMUNICATION                            │
│                                                                   │
│  Request-Response pattern                                        │
│  Client menunggu response sebelum lanjut                         │
│                                                                   │
│  ┌────────┐   HTTP/gRPC    ┌────────┐                            │
│  │ Order  │ ─────────────▶ │Payment │                            │
│  │Service │   POST /pay    │Service │                            │
│  │        │ ◀───────────── │        │                            │
│  │        │   200 OK       │        │                            │
│  └────────┘                └────────┘                            │
│                                                                   │
│  PROTOCOLS:                                                       │
│  → REST/HTTP: Simple, universal, text-based (JSON)              │
│  → gRPC: Fast, binary, strongly-typed, streaming                │
│  → GraphQL: Flexible queries, single endpoint                   │
│                                                                   │
│  ✅ Simple & straightforward                                     │
│  ✅ Immediate response                                           │
│  ❌ Tight coupling (client harus tau service tersedia)           │
│  ❌ Cascading failures                                           │
│  ❌ Latency adds up (chain of calls)                            │
└──────────────────────────────────────────────────────────────────┘
```

```yaml
# REST API Example (OpenAPI 3.0)
openapi: 3.0.0
info:
  title: Order Service API
  version: 1.0.0
paths:
  /api/v1/orders:
    post:
      summary: Create order
      requestBody:
        content:
          application/json:
            schema:
              type: object
              required: [userId, items]
              properties:
                userId:
                  type: string
                items:
                  type: array
                  items:
                    type: object
                    properties:
                      productId:
                        type: string
                      quantity:
                        type: integer
      responses:
        '201':
          description: Order created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Order'
        '400':
          description: Invalid input
        '500':
          description: Internal error

  /api/v1/orders/{orderId}:
    get:
      summary: Get order by ID
      parameters:
        - name: orderId
          in: path
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Order found
        '404':
          description: Order not found
```

```protobuf
// gRPC Example (order_service.proto)
syntax = "proto3";

package orders;

service OrderService {
    rpc CreateOrder (CreateOrderRequest) returns (OrderResponse);
    rpc GetOrder (GetOrderRequest) returns (OrderResponse);
    rpc StreamOrders (StreamOrdersRequest) returns (stream OrderResponse);
}

message CreateOrderRequest {
    string user_id = 1;
    repeated OrderItem items = 2;
}

message OrderItem {
    string product_id = 1;
    int32 quantity = 2;
    double price = 3;
}

message OrderResponse {
    string order_id = 1;
    string status = 2;
    double total = 3;
    string created_at = 4;
}

message GetOrderRequest {
    string order_id = 1;
}

message StreamOrdersRequest {
    string user_id = 1;
}
```

### Asynchronous (Message Queue)

```
┌──────────────────────────────────────────────────────────────────┐
│              ASYNCHRONOUS COMMUNICATION                           │
│                                                                   │
│  Fire-and-forget / Event-driven                                  │
│  Client tidak menunggu response                                  │
│                                                                   │
│  ┌────────┐   publish    ┌────────┐   consume    ┌────────┐     │
│  │ Order  │ ───────────▶ │ Kafka  │ ───────────▶ │Payment │     │
│  │Service │   "order.   │ Topic  │   "order.   │Service │     │
│  │        │   created"  │        │   created"  │        │     │
│  └────────┘             └────────┘             └────────┘     │
│                               │                                  │
│                               │ consume                         │
│                               ▼                                  │
│                        ┌────────┐                                │
│                        │Notif.  │                                │
│                        │Service │                                │
│                        └────────┘                                │
│                                                                   │
│  ✅ Loose coupling                                               │
│  ✅ Better resilience (message queued kalau service down)       │
│  ✅ Event-driven architecture                                    │
│  ❌ Eventual consistency                                         │
│  ❌ Complex debugging                                            │
│  ❌ Message ordering challenges                                  │
└──────────────────────────────────────────────────────────────────┘
```

```typescript
// Event-Driven Pattern (Node.js + Kafka)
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
                metadata: {
                    timestamp: new Date().toISOString(),
                    correlationId: uuid(),
                    source: 'order-service',
                },
            }),
        }],
    });

    return order;
}

// Consumer (Payment Service)
await kafka.consumer.subscribe({ topic: 'order.created', fromBeginning: false });
await kafka.consumer.run({
    eachMessage: async ({ topic, partition, message }) => {
        const event = JSON.parse(message.value!.toString());

        // Idempotent processing
        const processed = await db.processedEvents.findOne({ eventId: event.metadata.correlationId });
        if (processed) return;  // Skip duplicate

        try {
            await processPayment(event.data);
            await db.processedEvents.create({ eventId: event.metadata.correlationId });
        } catch (error) {
            // Send to dead letter queue
            await kafka.producer.send({
                topic: 'order.created.dlq',
                messages: [{ value: message.value }],
            });
        }
    },
});
```

---

## Service Discovery

```
┌──────────────────────────────────────────────────────────────────┐
│                    SERVICE DISCOVERY                              │
│                                                                   │
│  Problem: Service A perlu tau IP:port Service B                  │
│  Solution: Service Registry                                      │
│                                                                   │
│  ┌────────┐  register   ┌──────────────┐                        │
│  │ Order  │ ──────────▶ │   Service    │                        │
│  │Service │             │   Registry   │                        │
│  └────────┘             │ (Consul /    │                        │
│       │                 │  Eureka /    │                        │
│       │ lookup          │  K8s DNS)    │                        │
│       │ ◀────────────── │              │                        │
│       │                 └──────────────┘                        │
│       │                                                         │
│       ▼                                                         │
│  ┌────────┐                                                     │
│  │Payment │                                                     │
│  │Service │                                                     │
│  └────────┘                                                     │
│                                                                   │
│  TOOLS:                                                           │
│  → Kubernetes DNS (built-in): service-name.namespace.svc        │
│  → Consul: Full-featured, health checks, KV store                │
│  → Eureka: Netflix, Spring Cloud ecosystem                       │
│  → etcd: Kubernetes backing store, lightweight                   │
└──────────────────────────────────────────────────────────────────┘
```

```yaml
# Kubernetes Service Discovery (built-in)
# Service A discover Service B via DNS: payment-service.production.svc.cluster.local

apiVersion: v1
kind: Service
metadata:
  name: payment-service
  namespace: production
spec:
  selector:
    app: payment
  ports:
    - port: 80
      targetPort: 3000
  type: ClusterIP

# Di dalam pod, bisa akses:
# http://payment-service.production.svc.cluster.local:80
# Atau singkat: http://payment-service (kalau same namespace)
```

```bash
# Consul Service Registration (JSON)
{
    "service": {
        "name": "order-service",
        "id": "order-service-1",
        "address": "10.0.0.1",
        "port": 3000,
        "tags": ["v1", "production"],
        "checks": [
            {
                "http": "http://10.0.0.1:3000/health",
                "interval": "10s",
                "timeout": "5s"
            }
        ]
    }
}

# Query services
curl http://consul:8500/v1/catalog/service/order-service
curl http://consul:8500/v1/health/service/order-service?passing
```

---

## API Gateway

```
┌──────────────────────────────────────────────────────────────────┐
│                      API GATEWAY                                  │
│                                                                   │
│  Single entry point untuk semua client requests                  │
│                                                                   │
│  Clients ──▶ API Gateway ──▶ Microservices                      │
│                                                                   │
│  ┌────────┐   ┌──────────────────────────────────────────────┐  │
│  │ Web    │   │              API Gateway                      │  │
│  │ Mobile │   │                                                │  │
│  │ 3rd    │──▶│  → Routing    → Auth    → Rate Limit         │  │
│  │ Party  │   │  → Load Balancing → SSL Termination           │  │
│  └────────┘   │  → Request/Response Transform                  │  │
│               │  → Caching → Logging → Circuit Breaker        │  │
│               └────┬──────────┬──────────┬──────────┬─────────┘  │
│                    │          │          │          │             │
│               ┌────▼───┐ ┌───▼───┐ ┌───▼───┐ ┌───▼───┐          │
│               │ Order  │ │Payment│ │  Auth │ │Notif. │          │
│               │Service │ │Service│ │Service│ │Service│          │
│               └────────┘ └───────┘ └───────┘ └───────┘          │
│                                                                   │
│  TOOLS: Kong, Nginx, AWS API Gateway, Traefik, Envoy            │
└──────────────────────────────────────────────────────────────────┘
```

```yaml
# Kong API Gateway (declarative config)
_format_version: "3.0"
services:
  - name: order-service
    url: http://order-service.production.svc.cluster.local:3000
    routes:
      - name: orders
        paths: ["/api/v1/orders"]
        methods: ["GET", "POST", "PUT", "DELETE"]
    plugins:
      - name: rate-limiting
        config:
          minute: 100
          policy: local
      - name: jwt
      - name: correlation-id
        config:
          header_name: X-Correlation-ID
          generator: uuid

  - name: payment-service
    url: http://payment-service.production.svc.cluster.local:3000
    routes:
      - name: payments
        paths: ["/api/v1/payments"]
    plugins:
      - name: rate-limiting
        config:
          minute: 50
      - name: request-transformer
        config:
          add:
            headers: ["X-Request-Source: api-gateway"]

consumers:
  - username: mobile-app
    jwt_secrets:
      - algorithm: RS256
        rsa_public_key: "${JWT_PUBLIC_KEY}"
```

---

## Circuit Breaker

```
┌──────────────────────────────────────────────────────────────────┐
│                    CIRCUIT BREAKER                                │
│                                                                   │
│  Mencegah cascading failures                                     │
│                                                                   │
│  STATES:                                                          │
│                                                                   │
│  CLOSED (normal)                                                  │
│  ┌────────┐  ──────▶  ┌────────┐                                 │
│  │ Order  │  request  │Payment │                                 │
│  │Service │  ◀──────  │Service │                                 │
│  └────────┘  response └────────┘                                 │
│       │ failures > threshold                                      │
│       ▼                                                           │
│  OPEN (blocking)                                                  │
│  ┌────────┐  ──X──▶  ┌────────┐                                  │
│  │ Order  │  fail    │Payment │  (return fallback/cached)        │
│  │Service │  fast    │Service │                                  │
│  └────────┘          └────────┘                                  │
│       │ after timeout                                             │
│       ▼                                                           │
│  HALF-OPEN (testing)                                              │
│  ┌────────┐  ──────▶  ┌────────┐                                 │
│  │ Order  │  test     │Payment │  (allow limited requests)       │
│  │Service │  ◀──────  │Service │                                 │
│  └────────┘  success  └────────┘                                 │
│       │ success → CLOSED, failure → OPEN                         │
│                                                                   │
│  TOOLS: Resilience4j, Hystrix, Istio, Polly (.NET)              │
└──────────────────────────────────────────────────────────────────┘
```

```typescript
// Circuit Breaker Pattern (TypeScript + opossum)
import CircuitBreaker from 'opossum';

const options = {
    timeout: 3000,                // 3 detik timeout
    errorThresholdPercentage: 50, // Open setelah 50% error
    resetTimeout: 30000,          // Coba lagi setelah 30 detik
    volumeThreshold: 10,          // Minimal 10 requests sebelum evaluate
};

const paymentBreaker = new CircuitBreaker(callPaymentService, options);

// Fallback kalau circuit open
paymentBreaker.fallback(() => ({
    status: 'pending',
    message: 'Payment service unavailable, queued for processing',
});

// Events
paymentBreaker.on('open', () => console.warn('Circuit OPEN'));
paymentBreaker.on('halfOpen', () => console.info('Circuit HALF-OPEN'));
paymentBreaker.on('close', () => console.info('Circuit CLOSED'));
paymentBreaker.on('fallback', (result) => console.warn('Fallback executed'));

// Usage
async function processOrder(order: Order) {
    try {
        const payment = await paymentBreaker.fire(order);
        return { ...order, payment };
    } catch (error) {
        // Circuit open atau service error
        return { ...order, payment: paymentBreaker.fallback() };
    }
}
```

---

## Saga Pattern

```
┌──────────────────────────────────────────────────────────────────┐
│                    SAGA PATTERN                                    │
│                                                                   │
│  Manage distributed transactions across services                 │
│                                                                   │
│  CHOREOGRAPHY (event-driven):                                    │
│                                                                   │
│  ┌────────┐  order   ┌────────┐  payment ┌────────┐             │
│  │ Order  │ .created │Payment │ .completed│Inventory│            │
│  │Service │ ────────▶│Service │ ────────▶│Service │             │
│  └────────┘          └────────┘          └────────┘             │
│       │                    │                    │                 │
│       │                    │ payment.failed     │                 │
│       │                    ▼                    │                 │
│       │  ┌────────┐  order  ┌────────┐         │                 │
│       └─▶│Payment │ .cancelled│Inventory│        │                 │
│          │Service │ ────────▶│Service │         │                 │
│          └────────┘  release └────────┘         │                 │
│                                                                   │
│  ORCHESTRATION (central coordinator):                            │
│                                                                   │
│  ┌──────────────┐                                                │
│  │   Saga       │                                                │
│  │ Orchestrator │                                                │
│  └──────┬───────┘                                                │
│         │ 1. createOrder()                                      │
│         ▼                                                        │
│  ┌────────┐  2. processPayment()  ┌────────┐                    │
│  │ Order  │ ────────────────────▶ │Payment │                    │
│  │Service │                       │Service │                    │
│  └────────┘                       └────────┘                    │
│         │ 3. reserveInventory()                                  │
│         ▼                                                        │
│  ┌────────┐                                                      │
│  │Inventory│                                                     │
│  │Service │                                                      │
│  └────────┘                                                      │
│                                                                   │
│  Kalau step 3 gagal → compensate step 2, then compensate step 1 │
└──────────────────────────────────────────────────────────────────┘
```

```typescript
// Saga Orchestrator (TypeScript)
class OrderSaga {
    async execute(orderData: OrderData) {
        const sagaId = uuid();
        const steps: SagaStep[] = [];

        try {
            // Step 1: Create Order
            const order = await this.orderService.create(orderData);
            steps.push({ service: 'order', action: 'create', data: order });

            // Step 2: Process Payment
            const payment = await this.paymentService.process({
                orderId: order.id,
                amount: order.total,
            });
            steps.push({ service: 'payment', action: 'process', data: payment });

            // Step 3: Reserve Inventory
            await this.inventoryService.reserve({
                orderId: order.id,
                items: order.items,
            });
            steps.push({ service: 'inventory', action: 'reserve' });

            // Step 4: Confirm Order
            await this.orderService.confirm(order.id);

            return { success: true, orderId: order.id };

        } catch (error) {
            // Compensate (rollback) in reverse order
            for (const step of steps.reverse()) {
                try {
                    await this.compensate(step);
                } catch (compError) {
                    // Log for manual intervention
                    await this.alertService.send({
                        severity: 'critical',
                        message: `Saga ${sagaId} compensation failed`,
                        step: step,
                        error: compError,
                    });
                }
            }

            return { success: false, error: error.message };
        }
    }

    private async compensate(step: SagaStep) {
        switch (`${step.service}:${step.action}`) {
            case 'order:create':
                await this.orderService.cancel(step.data.id);
                break;
            case 'payment:process':
                await this.paymentService.refund(step.data.id);
                break;
            case 'inventory:reserve':
                await this.inventoryService.release(step.data.orderId);
                break;
        }
    }
}
```

---

## CQRS

```
┌──────────────────────────────────────────────────────────────────┐
│                    CQRS (Command Query Responsibility Segregation)│
│                                                                   │
│  Separate read and write models                                  │
│                                                                   │
│  WRITE SIDE (Commands)           READ SIDE (Queries)            │
│  ┌────────────────────┐         ┌────────────────────┐          │
│  │   Command Model     │         │   Query Model       │          │
│  │   (Normalized DB)   │  sync  │   (Denormalized DB) │          │
│  │                     │ ─────▶ │                     │          │
│  │   PostgreSQL        │  event │   Redis / Elastic   │          │
│  │   - Orders table    │        │   - Order views     │          │
│  │   - OrderItems      │        │   - Search index    │          │
│  │   - Payments        │        │   - Aggregations    │          │
│  └────────────────────┘         └────────────────────┘          │
│                                                                   │
│  ✅ Optimized read performance (denormalized, cached)           │
│  ✅ Independent scaling read vs write                           │
│  ✅ Different DB technologies untuk read vs write               │
│  ❌ Eventual consistency                                        │
│  ❌ Complexity                                                  │
│  ❌ Data synchronization logic                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## Event Sourcing

```
┌──────────────────────────────────────────────────────────────────┐
│                    EVENT SOURCING                                 │
│                                                                   │
│  Store events, bukan current state                               │
│  Rebuild state by replaying events                               │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                    Event Store                              │  │
│  │                                                            │  │
│  │  Event 1: OrderCreated { orderId: 1, userId: 1001, ... }  │  │
│  │  Event 2: PaymentProcessed { orderId: 1, amount: 99.99 }  │  │
│  │  Event 3: OrderShipped { orderId: 1, tracking: "ABC" }    │  │
│  │  Event 4: OrderDelivered { orderId: 1 }                   │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  Current State = Replay all events for orderId: 1                │
│                                                                   │
│  ✅ Full audit trail                                             │
│  ✅ Rebuild state dari point-in-time                             │
│  ✅ Event replay untuk debugging                                 │
│  ❌ Complex querying (need projections/read models)              │
│  ❌ Event versioning                                             │
│  ❌ Storage growth                                               │
└──────────────────────────────────────────────────────────────────┘
```

---

## Distributed Tracing

```
┌──────────────────────────────────────────────────────────────────┐
│                 DISTRIBUTED TRACING                               │
│                                                                   │
│  Track request flow across multiple services                     │
│                                                                   │
│  Request: POST /api/v1/orders                                    │
│                                                                   │
│  ┌────────┐   ┌────────┐   ┌────────┐   ┌────────┐             │
│  │ API    │──▶│ Order  │──▶│Payment │──▶│Inventory│             │
│  │Gateway │   │Service │   │Service │   │Service │             │
│  │ 50ms   │   │ 120ms  │   │ 200ms  │   │ 80ms   │             │
│  └────────┘   └────────┘   └────────┘   └────────┘             │
│                                                                   │
│  Trace ID: abc123                                                │
│  ├── Span 1: API Gateway (50ms)                                 │
│  │   ├── Span 2: Order Service (120ms)                          │
│  │   │   ├── Span 3: Payment Service (200ms) ← SLOW!           │
│  │   │   └── Span 4: Inventory Service (80ms)                   │
│  │   └── Span 5: Database Query (30ms)                          │
│                                                                   │
│  TOOLS: Jaeger, Zipkin, Tempo, Datadog APM, New Relic          │
└──────────────────────────────────────────────────────────────────┘
```

---

## Deployment Patterns

```
1. BLUE-GREEN DEPLOYMENT
   ┌──────────┐         ┌──────────┐
   │  Blue    │ ← traffic│  Green   │
   │ (v1)     │         │ (v2)     │
   └──────────┘         └──────────┘
   Switch traffic instant, zero downtime

2. CANARY DEPLOYMENT
   ┌──────────┐ 90%    ┌──────────┐ 10%
   │  Stable  │ ──────▶│  Canary  │
   │ (v1)     │        │ (v2)     │
   └──────────┘        └──────────┘
   Gradual rollout, monitor metrics

3. ROLLING DEPLOYMENT
   Pod v1: ████████████ → ████████ → ████ → 0
   Pod v2: 0 → ████ → ████████ → ████████████
   Gradual replacement

4. A/B TESTING
   ┌──────────┐ 50%    ┌──────────┐ 50%
   │ Variant A│       │ Variant B│
   └──────────┘       └──────────┘
   Route based on headers/cookies
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────────┐
│                 MICROSERVICES BEST PRACTICES                      │
│                                                                   │
│  DESIGN                                                           │
│  ✅ Database per service (no shared DB)                          │
│  ✅ API per service (clear contracts)                            │
│  ✅ Single Responsibility per service                            │
│  ✅ Design for failure (circuit breaker, retry, fallback)       │
│  ✅ Async communication untuk long-running operations           │
│                                                                   │
│  COMMUNICATION                                                     │
│  ✅ Use API Gateway untuk external clients                      │
│  ✅ Service-to-service: gRPC untuk internal, REST untuk external│
│  ✅ Event-driven untuk decoupling                                │
│  ✅ Idempotent operations (handle duplicate messages)            │
│                                                                   │
│  DATA                                                              │
│  ✅ Eventual consistency (accept it)                             │
│  ✅ Saga pattern untuk distributed transactions                 │
│  ✅ CQRS untuk complex read/write patterns                      │
│  ✅ Event sourcing untuk audit-critical domains                  │
│                                                                   │
│  DEPLOYMENT                                                       │
│  ✅ Independent deployment per service                           │
│  ✅ CI/CD pipeline per service                                   │
│  ✅ Canary deployment untuk critical services                    │
│  ✅ Feature flags untuk gradual rollout                          │
│                                                                   │
│  OBSERVABILITY                                                    │
│  ✅ Distributed tracing (Jaeger/Tempo)                           │
│  ✅ Centralized logging (ELK/Loki)                               │
│  ✅ Metrics per service (Prometheus)                             │
│  ✅ Health check endpoints                                       │
│  ✅ Correlation IDs across services                              │
│                                                                   │
│  SECURITY                                                         │
│  ✅ mTLS between services (service mesh)                        │
│  ✅ API Gateway untuk authentication                             │
│  ✅ Service-to-service auth (JWT, mTLS)                         │
│  ✅ Secret management (Vault, External Secrets)                  │
│                                                                   │
│  TESTING                                                          │
│  ✅ Contract testing (Pact)                                      │
│  ✅ Integration testing per service                              │
│  ✅ End-to-end testing untuk critical paths                     │
│  ✅ Chaos testing (Gremlin, Litmus)                              │
└──────────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **Microservices.io:** https://microservices.io (Martin Fowler)
- **Building Microservices:** Sam Newman (buku)
- **Microservices Patterns:** Chris Richardson (buku)
- **Saga Pattern:** https://microservices.io/patterns/data/saga.html
- **CQRS:** https://martinfowler.com/bliki/CQRS.html
- **Event Sourcing:** https://martinfowler.com/eaaDev/EventSourcing.html

---

*Dibuat: 2026-06-16*
