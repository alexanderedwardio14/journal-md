# Redis — In-Memory Data Store

> Dokumentasi Redis lengkap: data structures, commands, persistence, replication, cluster, dan best practices.

## Daftar Isi
- [Apa itu Redis?](#apa-itu-redis)
- [Instalasi](#instalasi)
- [Data Structures](#data-structures)
  - [String](#string)
  - [Hash](#hash)
  - [List](#list)
  - [Set](#set)
  - [Sorted Set](#sorted-set)
  - [Stream](#stream)
  - [Bitmap](#bitmap)
  - [HyperLogLog](#hyperloglog)
- [Commands Penting](#commands-penting)
- [Persistence](#persistence)
- [Replication](#replication)
- [Redis Cluster](#redis-cluster)
- [Sentinel](#sentinel)
- [Pub/Sub](#pubsub)
- [Lua Scripting](#lua-scripting)
- [Memory Management](#memory-management)
- [Security](#security)
- [Monitoring](#monitoring)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## Apa itu Redis?

**Remote Dictionary Server (Redis)** adalah **in-memory data store** yang dipakai sebagai cache, message broker, session store, dan database.

```
┌──────────────────────────────────────────────────────────────┐
│                      REDIS                                   │
│                                                               │
│  ✅ In-memory → ultra fast (< 1ms)                          │
│  ✅ Rich data structures (String, Hash, List, Set, ZSet)   │
│  ✅ Persistence (RDB + AOF)                                 │
│  ✅ Replication (master-replica)                             │
│  ✅ Cluster (auto-sharding, HA)                              │
│  ✅ Pub/Sub messaging                                        │
│  ✅ Lua scripting                                             │
│  ✅ TTL (Time To Live) untuk keys                            │
│  ✅ Atomic operations                                         │
│  ✅ Lua scripting                                             │
│                                                               │
│  USE CASES:                                                   │
│  → Session store                                              │
│  → Caching layer                                              │
│  → Rate limiting                                              │
│  → Leaderboard / ranking                                      │
│  → Real-time analytics                                        │
│  → Message queue (Streams)                                    │
│  → Distributed locks                                          │
│  → Geospatial indexing                                        │
└──────────────────────────────────────────────────────────────┘
```

### Redis vs Memcached

| Aspek | Redis | Memcached |
|---|---|---|
| **Data types** | Rich (String, Hash, List, Set, ZSet, Stream) | String only |
| **Persistence** | ✅ RDB + AOF | ❌ |
| **Replication** | ✅ Master-replica | ❌ |
| **Cluster** | ✅ Native | ❌ (client-side sharding) |
| **Threading** | Single-threaded (6.0+ I/O threads) | Multi-threaded |
| **Memory** | More overhead | More efficient for simple KV |
| **Best for** | Complex data, caching, sessions | Simple KV cache |

---

## Instalasi

```bash
# ── UBUNTU/DEBIAN ──
sudo apt update
sudo apt install redis-server
sudo systemctl enable redis-server
sudo systemctl start redis-server

# Verify
redis-cli ping          # PONG
redis-cli info server   # Server info

# ── DOCKER ──
docker run -d --name redis -p 6379:6379 redis:7-alpine

# Dengan persistence
docker run -d --name redis \
    -p 6379:6379 \
    -v redis-data:/data \
    redis:7-alpine \
    redis-server --appendonly yes --requirepass mypassword

# ── REDIS STACK (dengan modules) ──
docker run -d --name redis-stack \
    -p 6379:6379 -p 8001:8001 \
    redis/redis-stack:latest
# Includes: RedisJSON, RediSearch, RedisGraph, RedisTimeSeries, RedisBloom

# ── CONFIG ──
sudo nano /etc/redis/redis.conf
```

```ini
# /etc/redis/redis.conf — Production config

# Network
bind 0.0.0.0
port 6379
protected-mode yes
requirepass your_strong_password
maxclients 10000

# Memory
maxmemory 2gb
maxmemory-policy allkeys-lru    # Eviction policy

# Persistence
save 900 1        # Save if 1+ key changed in 900s
save 300 10       # Save if 10+ keys changed in 300s
save 60 10000     # Save if 10000+ keys changed in 60s

appendonly yes
appendfsync everysec
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb

# Logging
loglevel notice
logfile /var/log/redis/redis-server.log

# Slow log
slowlog-log-slower-than 10000    # Log commands > 10ms
slowlog-max-len 128

# Disable dangerous commands
# FLUSHALL, FLUSHDB, DEBUG, CONFIG, KEYS
rename-command FLUSHALL ""
rename-command FLUSHDB ""
rename-command DEBUG ""
rename-command CONFIG "CONFIG_9x2k1"
```

---

## Data Structures

### String

```bash
# ── BASIC OPERATIONS ──
SET name "John"                    # Set key
GET name                           # Get value → "John"
DEL name                           # Delete key
EXISTS name                        # Check if key exists → 0/1
EXPIRE name 60                     # Set TTL 60 seconds
TTL name                           # Check remaining TTL
PERSIST name                       # Remove TTL

# ── ATOMIC INCREMENT ──
SET counter 1
INCR counter                       # → 2
INCRBY counter 10                  # → 12
DECR counter                       # → 11
INCRBYFLOAT counter 1.5            # → 12.5

# ── BULK OPERATIONS ──
MSET key1 "val1" key2 "val2" key3 "val3"
MGET key1 key2 key3               # → ["val1", "val2", "val3"]

# ── CONDITIONAL SET ──
SET name "John" NX                 # Set only if NOT exists
SET name "Jane" XX                 # Set only if EXISTS
SET name "John" EX 60              # Set with TTL
SET name "John" GET                # Set and return old value

# ── USE CASES ──
# Caching
SET user:1001 '{"name":"John","email":"john@example.com"}' EX 3600

# Rate limiting
SET rate:user:1001:2024-06-15 1 EX 86400
INCR rate:user:1001:2024-06-15

# Distributed lock
SET lock:resource:123 "owner-abc" NX EX 30
# ... do work ...
DEL lock:resource:123

# Session store
SET session:abc123 '{"userId":1001,"role":"admin"}' EX 7200
```

### Hash

```bash
# ── BASIC OPERATIONS ──
HSET user:1001 name "John" email "john@example.com" age 30
HGET user:1001 name                # → "John"
HGETALL user:1001                  # → all fields
HKEYS user:1001                   # → ["name", "email", "age"]
HVALS user:1001                   # → ["John", "john@example.com", "30"]
HLEN user:1001                    # → 3
HEXISTS user:1001 email           # → 1
HDEL user:1001 age                # Delete field

# ── BULK OPERATIONS ──
HMSET user:1002 name "Jane" email "jane@example.com" age 25
HMGET user:1002 name email        # → ["Jane", "jane@example.com"]

# ── INCREMENT ──
HINCRBY user:1001 age 1           # Increment field
HINCRBYFLOAT product:100 price 9.99

# ── USE CASES ──
# Object storage (alternative to JSON string)
HSET product:100 name "Laptop" price 999.99 stock 50 category "electronics"
HGET product:100 price            # → "999.99"
HINCRBY product:100 stock -1      # Decrement stock (atomic!)

# Shopping cart
HSET cart:user:1001 product:100 2 product:200 1
HGETALL cart:user:1001
HINCRBY cart:user:1001 product:100 1  # Add 1 more
```

### List

```bash
# ── BASIC OPERATIONS ──
LPUSH mylist "a" "b" "c"         # Push to left → ["c", "b", "a"]
RPUSH mylist "d" "e"             # Push to right → ["c", "b", "a", "d", "e"]
LPOP mylist                       # Pop from left → "c"
RPOP mylist                       # Pop from right → "e"
LRANGE mylist 0 -1                # Get all → ["b", "a", "d"]
LLEN mylist                       # Length → 3
LINDEX mylist 1                   # Get by index → "a"
LSET mylist 0 "x"                 # Set by index

# ── BLOCKING OPERATIONS ──
BLPOP mylist 30                   # Blocking pop (wait 30s max)
BRPOP mylist 30                   # Blocking pop from right
# Cocok untuk job queue pattern

# ── USE CASES ──
# Activity feed / timeline
LPUSH feed:user:1001 "posted a photo"
LPUSH feed:user:1001 "liked a comment"
LPUSH feed:user:1001 "joined a group"
LRANGE feed:user:1001 0 9         # Latest 10 activities
LTRIM feed:user:1001 0 99         # Keep only latest 100

# Job queue
LPUSH queue:emails '{"to":"user@example.com","subject":"Welcome"}'
BRPOP queue:emails 5              # Worker blocks until job available

# Recent items
LPUSH recent:searches "redis tutorial"
LPUSH recent:searches "kubernetes networking"
LTRIM recent:searches 0 19        # Keep 20 most recent
LRANGE recent:searches 0 -1       # Get all recent
```

### Set

```bash
# ── BASIC OPERATIONS ──
SADD tags:post:100 "redis" "database" "caching"
SADD tags:post:100 "redis"        # Duplicate ignored
SMEMBERS tags:post:100            # → {"redis", "database", "caching"}
SISMEMBER tags:post:100 "redis"   # → 1 (true)
SCARD tags:post:100               # → 3 (cardinality)
SREM tags:post:100 "caching"      # Remove member
SPOP tags:post:100                # Remove random member

# ── SET OPERATIONS ──
SADD set:a 1 2 3 4 5
SADD set:b 3 4 5 6 7

SUNION set:a set:b                # Union → {1,2,3,4,5,6,7}
SINTER set:a set:b                # Intersection → {3,4,5}
SDIFF set:a set:b                 # Difference → {1,2}
SINTERSTORE result set:a set:b    # Store intersection

# ── USE CASES ──
# Tags
SADD user:1001:tags "premium" "verified" "early-adopter"
SADD user:1002:tags "premium" "verified"
SINTER user:1001:tags user:1002:tags  # Common tags → {"premium", "verified"}

# Unique visitors
SADD page:home:visitors:2024-06-15 "user:1001"
SADD page:home:visitors:2024-06-15 "user:1002"
SCARD page:home:visitors:2024-06-15  # Unique count

# Random selection (SPOP is atomic)
SADD lottery:participants "user1" "user2" "user3" "user4"
SPOP lottery:participants        # Random winner

# Friend suggestions
SADD user:1001:friends 1002 1003 1004
SADD user:1002:friends 1001 1003 1005
# Friends of friends (excluding existing friends)
SDIFF user:1002:friends user:1001:friends
```

### Sorted Set

```bash
# ── BASIC OPERATIONS ──
ZADD leaderboard 100 "player1" 200 "player2" 150 "player3"
ZADD leaderboard 250 "player2"        # Update score
ZRANGE leaderboard 0 -1               # Ascending by score
ZREVRANGE leaderboard 0 -1            # Descending (highest first)
ZREVRANGE leaderboard 0 9 WITHSCORES  # Top 10 with scores
ZSCORE leaderboard "player2"          # → "250"
ZRANK leaderboard "player2"           # Rank (0-based, ascending)
ZREVRANK leaderboard "player2"        # Rank (0-based, descending)
ZINCRBY leaderboard 50 "player1"      # Increment score → 150
ZCARD leaderboard                     # Count
ZCOUNT leaderboard 100 200            # Count in score range
ZRANGEBYSCORE leaderboard 100 200     # Get members in range
ZREM leaderboard "player1"            # Remove member
ZREMRANGEBYRANK leaderboard 0 2       # Remove bottom 3
ZREMRANGEBYSCORE leaderboard 0 100    # Remove score < 100

# ── USE CASES ──
# Leaderboard
ZADD game:leaderboard 1500 "alice" 2000 "bob" 1800 "charlie"
ZINCRBY game:leaderboard 100 "alice"     # Alice scores 100 more
ZREVRANGE game:leaderboard 0 9 WITHSCORES # Top 10
ZREVRANK game:leaderboard "alice"        # Alice's rank

# Time-series data (score = timestamp)
ZADD events:user:1001 1718400000 "login" 1718403600 "purchase" 1718407200 "logout"
ZRANGEBYSCORE events:user:1001 1718400000 1718407200

# Priority queue (score = priority)
ZADD tasks:priority 1 "critical-bug" 5 "feature-request" 10 "docs-update"
ZRANGE tasks:priority 0 0              # Get highest priority task
ZPOPMIN tasks:priority                # Pop highest priority (atomic!)
ZPOPMAX tasks:priority                # Pop lowest priority

# Rate limiting (sliding window)
ZADD ratelimit:user:1001 1718400000.123 "req-uuid-1"
ZADD ratelimit:user:1001 1718400001.456 "req-uuid-2"
# Count requests in last 60 seconds
ZCOUNT ratelimit:user:1001 (1718400001.456-60) 1718400001.456
# Clean old entries
ZREMRANGEBYSCORE ratelimit:user:1001 -inf (1718400001.456-60)
```

### Stream

```bash
# ── BASIC OPERATIONS ──
# Add event
XADD events * type "order" userId 1001 amount 99.99
# → "1718400000000-0" (auto-generated ID: timestamp-seq)

XADD events * type "payment" orderId "1718400000000-0" status "success"

# Read events
XRANGE events - +                    # All events
XRANGE events - + COUNT 10           # First 10
XREVRANGE events + - COUNT 10        # Last 10 (reverse)

# Read from specific ID
XRANGE events 1718400000000-0 + COUNT 10

# Stream length
XLEN events

# Trim stream (keep only latest 1000)
XTRIM events MAXLEN 1000
XTRIM events MAXLEN ~ 1000           # Approximate (faster)

# ── CONSUMER GROUPS ──
# Create consumer group
XGROUP CREATE events mygroup 0        # From beginning
XGROUP CREATE events mygroup $        # From new messages only

# Consumer reads messages
XREADGROUP GROUP mygroup consumer1 COUNT 10 STREAMS events >
# → Gets unread messages

# Acknowledge processing
XACK events mygroup 1718400000000-0

# Check pending messages
XPENDING events mygroup - + 10        # List pending messages

# Claim stale messages (idle > 60s)
XCLAIM events mygroup consumer2 60000 1718400000000-0

# ── USE CASES ──
# Event sourcing
XADD order:events * event "order.created" orderId 123 userId 1001
XADD order:events * event "order.paid" orderId 123 paymentId 456
XADD order:events * event "order.shipped" orderId 123 tracking "ABC123"

# Message queue with consumer groups
XADD notifications * type "email" to "user@example.com" subject "Welcome"
# Multiple consumers process in parallel
XREADGROUP GROUP email-workers worker1 COUNT 5 STREAMS notifications >
XACK notifications email-workers <message-id>

# Activity log
XADD user:1001:activity * action "login" ip "10.0.0.1"
XADD user:1001:activity * action "page.view" path "/dashboard"
XRANGE user:1001:activity - + COUNT 50  # Recent 50 activities
```

### Bitmap

```bash
# ── BASIC OPERATIONS ──
SETBIT user:1001:logins 0 1          # Day 0: logged in
SETBIT user:1001:logins 1 1          # Day 1: logged in
SETBIT user:1001:logins 3 1          # Day 3: logged in
GETBIT user:1001:logins 0            # → 1
BITCOUNT user:1001:logins            # → 3 (total login days)
BITPOS user:1001:logins 1            # → 0 (first login day)

# ── BITWISE OPERATIONS ──
SETBIT users:day1 0 1                # User 0 active day 1
SETBIT users:day1 1 1                # User 1 active day 1
SETBIT users:day2 1 1                # User 1 active day 2
SETBIT users:day2 2 1                # User 2 active day 2

BITOP AND result users:day1 users:day2  # Users active both days
BITCOUNT result                         # → 1 (only user 1)

BITOP OR result users:day1 users:day2   # Users active any day
BITCOUNT result                         # → 3

# ── USE CASES ──
# Daily active users (DAU)
SETBIT dau:2024-06-15 1001 1         # User 1001 active
SETBIT dau:2024-06-15 1002 1         # User 1002 active
BITCOUNT dau:2024-06-15              # → 2 DAU

# Feature flags per user
SETBIT feature:new-ui 1001 1          # User 1001 has feature
GETBIT feature:new-ui 1001            # → 1 (enabled)

# Check-in tracking
SETBIT checkin:user:1001 180 1        # Day 180 checked in
BITCOUNT checkin:user:1001           # Total check-in days
# Memory efficient: 365 days = 46 bytes per user!
```

### HyperLogLog

```bash
# ── BASIC OPERATIONS ──
PFADD visitors:2024-06-15 "user:1001" "user:1002" "user:1003"
PFADD visitors:2024-06-15 "user:1001"    # Duplicate ignored
PFCOUNT visitors:2024-06-15              # → 3 (approximate)

# Merge multiple days
PFMERGE visitors:week visitors:2024-06-15 visitors:2024-06-16 visitors:2024-06-17
PFCOUNT visitors:week                    # Approximate unique for the week

# ── USE CASES ──
# Unique page views (memory efficient!)
PFADD page:home:views "user:1001" "user:1002" "user:1001"
PFCOUNT page:home:views                  # → 2

# Error: only ~0.81% error rate
# Memory: 12KB per HyperLogLog (regardless of items counted!)
# vs Set: ~64 bytes per item

# Daily unique visitors
PFADD dau:2024-06-15 "10.0.0.1" "10.0.0.2" "10.0.0.3"
PFCOUNT dau:2024-06-15

# Monthly unique (merge daily)
PFMERGE mau:2024-06 dau:2024-06-01 dau:2024-06-02 dau:2024-06-03
PFCOUNT mau:2024-06
```

---

## Commands Penting

```bash
# ── KEY MANAGEMENT ──
KEYS pattern                        # Find keys (JANGAN di production!)
SCAN 0 MATCH user:* COUNT 100       # Safe iteration
TYPE key                            # Get key type
RENAME key newkey                   # Rename key
RANDOMKEY                           # Get random key
DBSIZE                              # Total keys in DB
OBJECT ENCODING key                 # Internal encoding

# ── SERVER INFO ──
INFO                                # All server info
INFO server                         # Server section
INFO clients                        # Connected clients
INFO memory                         # Memory usage
INFO stats                          # Statistics
INFO replication                    # Replication status
INFO cpu                            # CPU usage
INFO commandstats                   # Command statistics

# ── SLOW LOG ──
SLOWLOG GET 10                      # Get 10 slowest commands
SLOWLOG LEN                         # Slow log length
SLOWLOG RESET                       # Reset slow log

# ── CLIENT ──
CLIENT LIST                         # List connected clients
CLIENT KILL ip:port                 # Kill client connection
CLIENT SETNAME my-connection        # Set connection name

# ── TRANSACTION ──
MULTI                               # Start transaction
SET key1 "val1"
SET key2 "val2"
INCR counter
EXEC                                # Execute all commands atomically

# ── PIPELINE (batch commands) ──
# Di redis-cli:
cat commands.txt | redis-cli --pipe
# Di application: pipeline 100 commands in 1 round-trip

# ── PUB/SUB ──
SUBSCRIBE channel1 channel2         # Subscribe to channels
PUBLISH channel1 "Hello!"           # Publish message
PSUBSCRIBE news.*                   # Pattern subscribe
PUBSUB CHANNELS                     # List active channels
PUBSUB NUMSUB channel1              # Subscriber count

# ── LUA SCRIPTING ──
EVAL "return redis.call('GET', KEYS[1])" 1 mykey
EVAL "return redis.call('SET', KEYS[1], ARGV[1])" 1 mykey "value"
SCRIPT LOAD "return redis.call('GET', KEYS[1])"  # Load script
EVALSHA <sha1> 1 mykey              # Execute by SHA

# ── ACL (Redis 6+) ──
ACL LIST                            # List users
ACL SETUSER alice on >password ~cached:* +get +set
ACL SETUSER alice on >password ~user:* +@all -@dangerous
ACL WHOAMI                          # Current user
ACL LOG                             # ACL change log
```

---

## Persistence

```
┌──────────────────────────────────────────────────────────────────┐
│                    REDIS PERSISTENCE                              │
│                                                                   │
│  RDB (Redis Database File)                                       │
│  → Point-in-time snapshot                                       │
│  → Compact binary file                                          │
│  → Good for backup & disaster recovery                           │
│  → May lose data between snapshots                              │
│  → Config: save 900 1, save 300 10, save 60 10000              │
│                                                                   │
│  AOF (Append Only File)                                          │
│  → Log every write operation                                    │
│  → More durable (lose at most 1 second of data)                 │
│  → Larger file size                                             │
│  → Slower recovery than RDB                                     │
│  → Config: appendonly yes, appendfsync everysec                 │
│                                                                   │
│  BOTH (Recommended for production)                               │
│  → RDB for fast recovery + AOF for durability                   │
│  → Redis replays AOF on startup (AOF is more complete)          │
│                                                                   │
│  NO PERSISTENCE                                                   │
│  → Pure cache use case                                          │
│  → Data can be rebuilt from source                              │
└──────────────────────────────────────────────────────────────────┘
```

```ini
# RDB config
save 900 1
save 300 10
save 60 10000
stop-writes-on-bgsave-error yes
rdbcompression yes
rdbchecksum yes
dbfilename dump.rdb
dir /var/lib/redis

# AOF config
appendonly yes
appendfilename "appendonly.aof"
appendfsync everysec           # everysec (recommended), always, no
no-appendfsync-on-rewrite yes
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb
aof-load-truncated yes
aof-use-rdb-preamble yes       # Redis 7+: hybrid format
```

```bash
# Manual BGSAVE (async)
BGSAVE

# Manual BGREWRITEAOF (async AOF rewrite)
BGREWRITEAOF

# Check last save time
LASTSAVE

# Check persistence status
INFO persistence
# → rdb_last_bgsave_status:ok
# → aof_last_bgrewrite_status:ok
# → aof_current_size:...
```

---

## Replication

```
┌──────────────────────────────────────────────────────────────────┐
│                    REDIS REPLICATION                               │
│                                                                   │
│  ┌──────────┐         replication         ┌──────────┐           │
│  │  MASTER   │ ══════════════════════════▶ │ REPLICA  │           │
│  │ (write)   │    async replication        │  (read)  │           │
│  └──────────┘                              └──────────┘           │
│       │                                         │                 │
│       │         ┌──────────┐                    │                 │
│       └────────▶│ REPLICA  │ ◀──────────────────┘                 │
│                 │  (read)  │                                       │
│                 └──────────┘                                       │
│                                                                   │
│  → Master handles writes                                          │
│  → Replicas replicate asynchronously                              │
│  → Replicas handle reads (read scaling)                          │
│  → Replication is non-blocking                                   │
│  → Automatic reconnection on network partition                    │
│  → Partial resync (PSYNC) on reconnect                           │
└──────────────────────────────────────────────────────────────────┘
```

```bash
# ── SETUP REPLICATION ──
# Di replica config:
# replicaof 10.0.0.1 6379
# masterauth <password>

# Atau via CLI:
REPLICAOF 10.0.0.1 6379
REPLICAOF NO ONE              # Promote to master

# Check replication status
INFO replication
# role:master / role:replica
# connected_slaves:2
# slave0:ip=10.0.0.2,port=6379,state=online,offset=12345,lag=0
# master_repl_offset:12345

# Check replication lag
redis-cli info replication | grep lag

# ── READ FROM REPLICA ──
redis-cli -h replica-host -p 6379 READONLY GET mykey
# Atau di config:
# replica-read-only yes (default)
```

---

## Redis Cluster

```
┌──────────────────────────────────────────────────────────────────┐
│                    REDIS CLUSTER                                   │
│                                                                   │
│  16384 hash slots distributed across master nodes                │
│  Each master has 1+ replicas                                     │
│  Automatic sharding & failover                                   │
│  No central proxy — clients connect directly to nodes            │
│                                                                   │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐                    │
│  │ Master A  │    │ Master B  │    │ Master C  │                   │
│  │ slots     │    │ slots     │    │ slots     │                   │
│  │ 0-5460    │    │ 5461-10922│    │ 10923-16383│                  │
│  └─────┬─────┘    └─────┬─────┘    └─────┬─────┘                 │
│        │                │                │                        │
│  ┌─────▼─────┐    ┌─────▼─────┐    ┌─────▼─────┐                 │
│  │ Replica A  │    │ Replica B  │    │ Replica C  │                │
│  └───────────┘    └───────────┘    └───────────┘                 │
│                                                                   │
│  Hash tag: {user:1001}.name dan {user:1001}.email               │
│  → Same hash slot → bisa dioperasikan bersamaan                  │
└──────────────────────────────────────────────────────────────────┘
```

```bash
# ── CREATE CLUSTER (6 nodes: 3 master + 3 replica) ──
redis-cli --cluster create \
    10.0.0.1:6379 10.0.0.2:6379 10.0.0.3:6379 \
    10.0.0.4:6379 10.0.0.5:6379 10.0.0.6:6379 \
    --cluster-replicas 1

# ── CLUSTER INFO ──
redis-cli -c cluster info
redis-cli -c cluster nodes
redis-cli -c cluster slots

# ── ADD NODE ──
redis-cli --cluster add-node 10.0.0.7:6379 10.0.0.1:6379
# Rebalance slots
redis-cli --cluster rebalance 10.0.0.1:6379

# ── REMOVE NODE ──
# Pindahkan slots dulu
redis-cli --cluster reshard 10.0.0.1:6379
# Lalu remove
redis-cli --cluster del-node 10.0.0.1:6379 <node-id>

# ── FAILOVER ──
# Manual failover di replica
CLUSTER FAILOVER

# ── HASH TAGS ──
# Pastikan keys ada di slot yang sama
SET {user:1001}.name "John"
SET {user:1001}.email "john@example.com"
# Keduanya di hash slot yang sama → bisa MGET/MSET
MGET {user:1001}.name {user:1001}.email
```

---

## Sentinel

```
┌──────────────────────────────────────────────────────────────────┐
│                    REDIS SENTINEL                                 │
│                                                                   │
│  Sentinel = High Availability untuk non-cluster setup            │
│  Monitor master + replicas                                       │
│  Automatic failover kalau master down                            │
│  Notify admin via script/callback                                │
│                                                                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                       │
│  │Sentinel 1 │  │Sentinel 2 │  │Sentinel 3 │  (odd number)      │
│  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘                   │
│        └───────────────┼───────────────┘                         │
│                        │ monitor                                 │
│  ┌──────────┐    ┌─────▼─────┐    ┌──────────┐                  │
│  │  MASTER   │───▶│  REPLICA  │    │  REPLICA  │                 │
│  │ (active)  │    │ (standby) │    │ (standby) │                 │
│  └──────────┘    └───────────┘    └──────────┘                  │
│       │                                                          │
│       │ failover                                                 │
│       ▼                                                          │
│  ┌──────────┐    ┌──────────┐                                   │
│  │  MASTER   │◀───│  REPLICA  │  (promoted)                     │
│  │ (new)     │    │ (old master, now replica)                  │
│  └──────────┘    └──────────┘                                   │
└──────────────────────────────────────────────────────────────────┘
```

```bash
# ── SENTINEL CONFIG ──
# sentinel.conf
port 26379
sentinel monitor mymaster 10.0.0.1 6379 2    # quorum = 2
sentinel auth-pass mymaster <password>
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 60000
sentinel parallel-syncs mymaster 1

# Start sentinel
redis-sentinel /etc/redis/sentinel.conf

# Check sentinel status
redis-cli -p 26379 sentinel master mymaster
redis-cli -p 26379 sentinel replicas mymaster
redis-cli -p 26379 sentinel sentinels mymaster

# Get current master address
redis-cli -p 26379 sentinel get-master-addr-by-name mymaster
```

---

## Security

```bash
# ── AUTHENTICATION ──
# redis.conf
requirepass your_strong_password

# Client auth
AUTH your_strong_password
redis-cli -a your_strong_password

# ── ACL (Redis 6+) ──
ACL LIST                                    # List all users
ACL SETUSER alice on >alice_pass ~cached:* +get +set +del
ACL SETUSER bob on >bob_pass ~user:* +@all -@dangerous -flushall -flushdb
ACL SETUSER charlie on >charlie_pass +monitor +info
ACL WHOAMI                                   # Current user
ACL LOG                                      # ACL change log
ACL DELUSER charlie                          # Delete user

# ── NETWORK SECURITY ──
# redis.conf
bind 10.0.0.0/8 127.0.0.1                   # Bind to specific IPs
protected-mode yes                           # Protect from external access
rename-command FLUSHALL ""                   # Disable dangerous commands
rename-command FLUSHDB ""
rename-command DEBUG ""
rename-command CONFIG "CONFIG_9x2k1"         # Rename to hard-to-guess

# ── TLS (Redis 6+) ──
# redis.conf
tls-port 6380
tls-cert-file /etc/redis/certs/redis.crt
tls-key-file /etc/redis/certs/redis.key
tls-ca-cert-file /etc/redis/certs/ca.crt
tls-auth-clients yes
tls-protocols "TLSv1.2 TLSv1.3"

# Connect with TLS
redis-cli --tls --cert ./redis.crt --key ./redis.key --cacert ./ca.crt

# ── DISABLED COMMANDS ──
# Dangerous commands to disable in production:
# FLUSHALL, FLUSHDB → Data loss
# DEBUG             → Memory crash (DEBUG SEGFAULT)
# CONFIG           → Change config runtime
# KEYS             → Blocking, use SCAN instead
# SHUTDOWN         → Kill server
```

---

## Monitoring

```bash
# ── KEY METRICS ──
INFO memory
# used_memory:1073741824
# used_memory_human:1.00G
# used_memory_peak:2147483648
# mem_fragmentation_ratio:1.5

INFO stats
# total_connections_received:100000
# total_commands_processed:5000000
# instantaneous_ops_per_sec:1500
# rejected_connections:0
# expired_keys:10000
# evicted_keys:5000
# keyspace_hits:4500000
# keyspace_misses:500000

INFO clients
# connected_clients:150
# client_recent_max_input_buffer:2048
# client_recent_max_output_buffer:4096
# blocked_clients:0

# ── MEMORY ANALYSIS ──
# Memory per key
DEBUG OBJECT mykey
# → serializedlength:...

# Memory usage pattern
MEMORY USAGE mykey                  # Memory for specific key
MEMORY STATS                        # Detailed memory breakdown
MEMORY DOCTOR                       # Memory health advice
MEMORY PURGE                        # Request OS to free memory

# ── LATENCY MONITORING ──
LATENCY LATEST                      # Latest latency spikes
LATENCY HISTORY command             # History for specific command
LATENCY RESET                       # Reset latency data
LATENCY DOCTOR                      # Latency diagnosis

# ── SLOW LOG ──
SLOWLOG GET 10                      # 10 slowest commands
# 1) 1) (integer) 12345    # Unique ID
#    2) (integer) 1718400000 # Timestamp
#    3) (integer) 15000     # Duration in microseconds (15ms)
#    4) 1) "KEYS"           # Command
#       2) "user:*"         # Arguments

# ── COMMAND STATS ──
INFO commandstats
# cmdstat_get:calls=1000000,usec=500000,usec_per_call=0.50
# cmdstat_set:calls=500000,usec=300000,usec_per_call=0.60

# ── PROMETHEUS METRICS (redis_exporter) ──
# redis_connected_clients
# redis_commands_processed_total
# redis_memory_used_bytes
# redis_keyspace_hits_total
# redis_keyspace_misses_total
# redis_evicted_keys_total
# redis_expired_keys_total
# redis_net_input_bytes_total
# redis_net_output_bytes_total
# redis_latency_percentiles_usec{percentile="p99"}
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────────┐
│                    REDIS BEST PRACTICES                           │
│                                                                   │
│  KEY NAMING                                                       │
│  ✅ Use consistent naming: object:type:id                        │
│     user:1001:profile, order:500:items, cache:home:html          │
│  ✅ Keep keys short but descriptive                              │
│  ❌ Jangan pakai KEYS * di production (pakai SCAN)              │
│                                                                   │
│  MEMORY                                                           │
│  ✅ Set maxmemory + eviction policy                              │
│  ✅ Use appropriate data structure (Hash vs JSON string)         │
│  ✅ Set TTL untuk temporary data                                 │
│  ✅ Monitor memory fragmentation ratio                           │
│  ✅ Use ziplist/ziplist encoding untuk small collections         │
│                                                                   │
│  PERFORMANCE                                                      │
│  ✅ Pipeline commands (batch 100-1000 per batch)                 │
│  ✅ Use connection pooling                                       │
│  ✅ Avoid O(N) commands on large collections (KEYS, SMEMBERS)    │
│  ✅ Use SCAN instead of KEYS                                     │
│  ✅ Use Lua scripts for complex atomic operations                │
│  ✅ Disable THP (Transparent Huge Pages) di Linux                │
│                                                                   │
│  PERSISTENCE                                                      │
│  ✅ Use both RDB + AOF untuk production                          │
│  ✅ appendfsync everysec (best balance)                          │
│  ✅ Regular backup dump.rdb ke offsite                           │
│  ✅ Test restore procedure secara berkala                        │
│                                                                   │
│  HIGH AVAILABILITY                                                │
│  ✅ Redis Cluster untuk auto-sharding + HA                       │
│  ✅ Sentinel untuk non-cluster HA                                │
│  ✅ Replica di different AZ/region                               │
│  ✅ Monitor replication lag                                      │
│                                                                   │
│  SECURITY                                                         │
│  ✅ Always set requirepass                                       │
│  ✅ Use ACL untuk multi-user environments                        │
│  ✅ Disable dangerous commands (FLUSHALL, DEBUG, CONFIG)         │
│  ✅ Bind to specific IPs, not 0.0.0.0                           │
│  ✅ Use TLS untuk production                                     │
│  ❌ Jangan expose Redis ke internet                              │
│                                                                   │
│  MONITORING                                                       │
│  ✅ Monitor: memory, connections, ops/sec, hit rate, latency     │
│  ✅ Alert: memory > 80%, replication lag > 10s, evictions > 0   │
│  ✅ Track slow queries                                           │
│  ✅ Monitor key eviction rate                                    │
│                                                                   │
│  CLIENT SDK                                                       │
│  ✅ Use connection pooling                                       │
│  ✅ Handle reconnection gracefully                               │
│  ✅ Set read/write timeouts                                      │
│  ✅ Use retry with exponential backoff                           │
│  ✅ Use Redis Cluster client untuk cluster mode                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **Redis Docs:** https://redis.io/docs
- **Redis Commands:** https://redis.io/commands
- **Redis University:** https://university.redis.com (free courses)
- **Redis Best Practices:** https://redis.io/docs/manual/admin
- **Redis.io ebooks:** https://redis.io/ebooks

---

*Dibuat: 2026-06-16*
