# PostgreSQL — Database Relational

> Dokumentasi lengkap tentang PostgreSQL: konsep, administrasi, optimasi, dan praktik terbaik.

## Daftar Isi

- [Apa itu PostgreSQL?](#apa-itu-postgresql)
- [Sejarah](#sejarah)
- [Kenapa PostgreSQL?](#kenapa-postgresql)
- [Arsitektur PostgreSQL](#arsitektur-postgresql)
- [Tipe Data](#tipe-data)
- [DDL — Data Definition Language](#ddl--data-definition-language)
- [DML — Data Manipulation Language](#dml--data-manipulation-language)
- [Query & Joins](#query--joins)
- [Indexing](#indexing)
- [Views & Materialized Views](#views--materialized-views)
- [Stored Procedures & Functions](#stored-procedures--functions)
- [Triggers](#triggers)
- [Transactions & Concurrency](#transactions--concurrency)
- [Performa & Optimasi](#performa--optimasi)
- [Backup & Restore](#backup--restore)
- [Replikasi](#replikasi)
- [Security](#security)
- [Extensions](#extensions)
- [PostgreSQL vs Database Lain](#postgresql-vs-database-lain)
- [GUI Tools](#gui-tools)
- [Referensi](#referensi)

---

## Apa itu PostgreSQL?

**PostgreSQL (Postgres)** adalah **open-source Relational Database Management System (RDBMS)** yang fokus pada **standards compliance** dan **extensibilitas**. Postgres mendukung **SQL** dan **JSON**, jadi bisa dipakai sebagai relational database sekaligus document store.

### Fakta Cepat

| Aspek | Detail |
|---|------|
| **Lisensi** | PostgreSQL License (open source, mirip MIT) |
| **Dikembangkan oleh** | PostgreSQL Global Development Group |
| **Bahasa** | C |
| **Platform** | Linux, macOS, Windows, FreeBSD |
| **Versi stabil** | PostgreSQL 17 (2024) |
| **Max database size** | Unlimited |
| **Max table size** | 32 TB |
| **Max row size** | 1.6 TB |
| **Max column per table** | 1600 |

---

## Sejarah

```
┌─────────────────────────────────────────────────────┐
│ 1977 — Michael Stonebraker mulai PROJECT INGRES     │
│        di UC Berkeley                               │
│  1986 — Ingres ready, paper dipublikasikan          │
│  1989 — PostgreSQL project dimulai (Post-Ingres)    │
│  1994 — SQL interpreter ditambahkan ( Postgres95)   │
│  1996 — Diganti nama jadi PostgreSQL                │
│  2001 — PostgreSQL 7.1 — WAL, Vacuum improvements   │
│  2005 — PostgreSQL 8.0 — Windows support, PITR      │
│ 2010 — PostgreSQL 9.0 — Streaming replication       │
│ 2014 — PostgreSQL 9.4 — JSONB, Logical decoding     │
│ 2016 — PostgreSQL 9.6 — Parallel query              │
│ 2017 — PostgreSQL 10 — Native partitioning          │
│ 2020 — PostgreSQL 13 — Incremental sorting          │
│ 2021 — PostgreSQL 14 — Multirange types             │
│ 2022 — PostgreSQL 15 — MERGE command, compression   │
│ 2023 — PostgreSQL 16 — Logical replication dari     │
│        standby, parallel aggregate                  │
│ 2024 — PostgreSQL 17 — Performance improvements     │
└─────────────────────────────────────────────────────┘
```

---

## Kenapa PostgreSQL?

### Keunggulan

| Fitur | Keterangan |
|---|---|
| **ACID Compliant** | Atomicity, Consistency, Isolation, Durability — full |
| **Extensible** | Bisa bikin custom types, operators, functions, extensions |
| **JSON Support** | JSONB — query JSON dengan SQL, index JSON fields |
| **Full-text Search** | Built-in, gak perlu Elasticsearch untuk kebutuhan sederhana |
| **GIS** | PostGIS extension — spatial/temporal queries |
| **Replication** | Streaming replikasi, logical replication, synchronous |
| **Partitioning** | Native table partitioning |
| **MVCC** | Multi-Version Concurrency Control — read gak lock write |
| **Standards** | Sangat compliant dengan SQL standard |
| **Community** | Salah satu open-source community paling aktif |

---

## Arsitektur PostgreSQL

```
┌─────────────────────────────────────────────────────────────┐
│                    POSTGRESQL SERVER                         │
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │ Client 1 │  │ Client 2 │  │ Client 3 │  │ Client N │    │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘    │
│       │              │              │              │          │
│       └──────────────┼──────────────┼──────────────┘          │
│                      │              │                         │
│               ┌──────▼──────────────▼──────┐                  │
│               │     Postmaster Process     │                  │
│               │     (Process Manager)      │                  │
│               └──────┬──────────────┬──────┘                  │
│                      │              │                         │
│         ┌────────────┼──────────────┼────────────┐            │
│         │            │              │            │            │
│  ┌──────▼─────┐ ┌───▼──────┐ ┌────▼─────┐ ┌───▼──────┐     │
│  │ Backend    │ │ Backend  │ │ Backend  │ │ Backend  │     │
│  │ Process 1  │ │ Process 2│ │ Process 3│ │ Process N│     │
│  └──────┬─────┘ └───┬──────┘ └────┬─────┘ └───┬──────┘     │
│         │            │             │            │            │
│  ┌──────▼─────────────▼─────────────▼────────────▼────────┐  │
│  │                   SHARED MEMORY                        │  │
│  │  ┌──────────┐  ┌──────────┐  ┌───────────────────┐    │  │
│  │  │ Shared   │  │ WAL      │  │ Background        │    │  │
│  │  │ Buffers  │  │ Buffers  │  │ Processes         │    │  │
│  │  └──────────┘  └──────────┘  │ - Autovacuum      │    │  │
│  │                               │ - WAL Writer      │    │  │
│  │                               │ - Checkpointer    │    │  │
│  │                               │ - Stats Collector │    │  │
│  │                               │ - Logger          │    │  │
│  │                               │ - Archiver        │    │  │
│  │                               └───────────────────┘    │  │
│  └────────────────────────────────────────────────────────┘  │
│                           │                                  │
│  ┌────────────────────────▼─────────────────────────────┐   │
│  │                   STORAGE                             │   │
│  │  Data files / WAL files / Log files                   │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Background Processes

| Process | Fungsi |
|---|---|
| **Postmaster** | Process manager — spawn backend processes |
| **Backend Process** | Handle queries dari setiap client connection |
| **Autovacuum** | Bersihkan dead tuples, update statistics |
| **WAL Writer** | Write-ahead log — tulis ke disk |
| **Checkpointer** | Flush dirty pages dari memory ke disk |
| **Stats Collector** | Kumpulkan statistics untuk query planner |
| **Archiver** | Archive WAL files untuk PITR |

---

## Tipe Data

### Common Types

| Kategori | Tipe | Contoh |
|---|---|---|
| **Integer** | `SMALLINT`, `INTEGER`, `BIGINT` | `42`, `3000000000` |
| **Decimal** | `NUMERIC`, `DECIMAL`, `REAL`, `DOUBLE PRECISION` | `99.99`, `3.14` |
| **Text** | `CHAR(n)`, `VARCHAR(n)`, `TEXT` | `'Hello'`, `'Long text...'` |
| **Boolean** | `BOOLEAN` | `TRUE`, `FALSE`, `NULL` |
| **Date/Time** | `DATE`, `TIME`, `TIMESTAMP`, `TIMESTAMPTZ`, `INTERVAL` | `2024-01-15`, `14:30:00` |
| **JSON** | `JSON`, `JSONB` | `'{"key": "value"}'` |
| **Array** | `ARRAY` | `'{1,2,3}'`, `'{"a","b"}'` |
| **UUID** | `UUID` | `'a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11'` |
| **Range** | `INT4RANGE`, `INT8RANGE`, `DATERANGE`, `TSRANGE` | `[1,10)` |
| **Network** | `INET`, `CIDR`, `MACADDR` | `192.168.1.1`, `10.0.0.0/8` |
| **Geometric** | `POINT`, `LINE`, `CIRCLE`, `POLYGON` | `'(1,2)'` |
| **Binary** | `BYTEA` | `\xdeadbeef` |
| **Full-text** | `TSVECTOR`, `TSQUERY` | `'cat & dog'` |
| **XML** | `XML` | `'<root><item/></root>'` |
| **Enum** | Custom enum | `STATUS ENUM ('active','inactive')` |

### JSONB Example

```sql
-- Buat table dengan JSONB
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    data JSONB
);

-- Insert JSONB
INSERT INTO products (name, data) VALUES (
    'Laptop',
    '{"brand": "Apple", "specs": {"cpu": "M3", "ram": "16GB"}, "price": 25000000}'
);

-- Query JSONB
SELECT name, data->>'brand' AS brand
FROM products
WHERE data @> '{"brand": "Apple"}';

-- Query nested JSON
SELECT name
FROM products
WHERE (data->'specs'->>'ram')::int > 8;

-- Update JSONB field
UPDATE products
SET data = jsonb_set(data, '{price}', '30000000')
WHERE name = 'Laptop';

-- Index JSONB
CREATE INDEX idx_products_brand ON products ((data->>'brand'));
CREATE INDEX idx_products_data ON products USING GIN (data);
```

---

## DDL — Data Definition Language

### Create Database & Schema

```sql
-- Buat database
CREATE DATABASE myapp
    WITH OWNER = app_user
    ENCODING = 'UTF8'
    LC_COLLATE = 'en_US.UTF-8'
    LC_CTYPE = 'en_US.UTF-8'
    TEMPLATE = template0;

-- Pindah database
\c myapp

-- Buat schema
CREATE SCHEMA IF NOT EXISTS app;
CREATE SCHEMA IF NOT EXISTS audit;

-- Gunakan schema
SET search_path TO app, public;
```

### Create Table

```sql
CREATE TABLE users (
    id              BIGSERIAL PRIMARY KEY,
    email           VARCHAR(255) NOT NULL UNIQUE,
    username        VARCHAR(50) NOT NULL UNIQUE,
    password_hash   TEXT NOT NULL,
    full_name       VARCHAR(255),
    avatar_url      TEXT,
    status          VARCHAR(20) DEFAULT 'active' CHECK (status IN ('active','inactive','banned')),
    metadata        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE posts (
    id              BIGSERIAL PRIMARY KEY,
    user_id         BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title           VARCHAR(500) NOT NULL,
    slug            VARCHAR(500) NOT NULL UNIQUE,
    content         TEXT,
    status          VARCHAR(20) DEFAULT 'draft' CHECK (status IN ('draft','published','archived')),
    published_at    TIMESTAMPTZ,
    tags            TEXT[] DEFAULT '{}',
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE comments (
    id              BIGSERIAL PRIMARY KEY,
    post_id         BIGINT NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
    user_id         BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    parent_id       BIGINT REFERENCES comments(id) ON DELETE CASCADE,
    content         TEXT NOT NULL,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_posts_status ON posts(status);
CREATE INDEX idx_posts_published ON posts(published_at DESC) WHERE status = 'published';
CREATE INDEX idx_comments_post_id ON comments(post_id);
CREATE INDEX idx_posts_tags ON posts USING GIN (tags);
CREATE INDEX idx_posts_search ON posts USING GIN (to_tsvector('english', title || ' ' || COALESCE(content, '')));
```

### ALTER TABLE

```sql
-- Tambah kolom
ALTER TABLE users ADD COLUMN phone VARCHAR(20);

-- Modify kolom
ALTER TABLE users ALTER COLUMN phone TYPE VARCHAR(30);
ALTER TABLE users ALTER COLUMN status SET DEFAULT 'active';
ALTER TABLE users ALTER COLUMN email SET NOT NULL;

-- Drop kolom
ALTER TABLE users DROP COLUMN phone;

-- Rename
ALTER TABLE users RENAME COLUMN full_name TO display_name;

-- Tambah constraint
ALTER TABLE users ADD CONSTRAINT chk_email CHECK (email ~* '^[A-Za-z0-9._%-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$');

-- Tambah foreign key
ALTER TABLE posts ADD CONSTRAINT fk_user FOREIGN KEY (user_id) REFERENCES users(id);

-- Drop table
DROP TABLE IF EXISTS comments CASCADE;
```

---

## DML — Data Manipulation Language

### INSERT

```sql
-- Single row
INSERT INTO users (email, username, password_hash, full_name)
VALUES ('john@example.com', 'john', '$2b$10$...hash...', 'John Doe');

-- Multiple rows
INSERT INTO users (email, username, password_hash, full_name)
VALUES
    ('jane@example.com', 'jane', '$2b$10$...hash...', 'Jane Doe'),
    ('bob@example.com', 'bob', '$2b$10$...hash...', 'Bob Smith');

-- Insert + RETURNING
INSERT INTO posts (user_id, title, slug, status)
VALUES (1, 'My First Post', 'my-first-post', 'published')
RETURNING id, created_at;

-- Upsert (INSERT ON CONFLICT)
INSERT INTO users (email, username, password_hash, full_name)
VALUES ('john@example.com', 'john', '$2b$10$newhash...', 'John D.')
ON CONFLICT (email)
DO UPDATE SET
    password_hash = EXCLUDED.password_hash,
    full_name = EXCLUDED.full_name,
    updated_at = NOW();

-- Insert dari SELECT
INSERT INTO archive_posts (id, user_id, title, content)
SELECT id, user_id, title, content
FROM posts
WHERE status = 'archived'
AND created_at < NOW() - INTERVAL '1 year';
```

### UPDATE

```sql
-- Simple update
UPDATE users SET status = 'inactive' WHERE id = 1;

-- Update multiple columns
UPDATE posts SET
    title = 'Updated Title',
    status = 'published',
    published_at = NOW(),
    updated_at = NOW()
WHERE id = 1;

-- Update dengan RETURNING
UPDATE users SET status = 'banned' WHERE id = 5
RETURNING id, email, status;

-- Update dari tabel lain
UPDATE posts p
SET user_name = u.full_name
FROM users u
WHERE p.user_id = u.id;

-- Conditional update
UPDATE products
SET price = CASE
    WHEN category = 'electronics' THEN price * 0.9  -- 10% discount
    WHEN category = 'clothing' THEN price * 0.8     -- 20% discount
    ELSE price
END;
```

### DELETE

```sql
-- Simple delete
DELETE FROM comments WHERE id = 1;

-- Delete dengan kondisi
DELETE FROM posts WHERE status = 'draft' AND created_at < NOW() - INTERVAL '30 days';

-- Delete dengan subquery
DELETE FROM comments
WHERE post_id IN (SELECT id FROM posts WHERE status = 'archived');

-- TRUNCATE (hapus semua + reset identity, lebih cepat)
TRUNCATE TABLE audit_log RESTART IDENTITY CASCADE;

-- Soft delete (lebih aman)
UPDATE users SET status = 'inactive', deleted_at = NOW() WHERE id = 1;
```

---

## Query & Joins

### SELECT Dasar

```sql
-- Basic
SELECT id, email, full_name FROM users WHERE status = 'active';

-- ORDER BY
SELECT * FROM posts ORDER BY created_at DESC LIMIT 10;

-- DISTINCT
SELECT DISTINCT status FROM users;

-- LIKE / ILIKE (case-insensitive)
SELECT * FROM users WHERE email ILIKE '%@gmail.com';

-- IN / NOT IN
SELECT * FROM posts WHERE status IN ('published', 'draft');

-- BETWEEN
SELECT * FROM posts WHERE created_at BETWEEN '2024-01-01' AND '2024-12-31';

-- IS NULL / IS NOT NULL
SELECT * FROM users WHERE avatar_url IS NOT NULL;

-- Aggregate
SELECT
    status,
    COUNT(*) AS total,
    MIN(created_at) AS earliest,
    MAX(created_at) AS latest
FROM posts
GROUP BY status
HAVING COUNT(*) > 5;
```

### JOINS

```sql
-- INNER JOIN: hanya yang match di kedua tabel
SELECT u.email, p.title, p.created_at
FROM users u
INNER JOIN posts p ON u.id = p.user_id
WHERE p.status = 'published';

-- LEFT JOIN: semua dari tabel kiri + match dari kanan
SELECT u.email, COUNT(p.id) AS post_count
FROM users u
LEFT JOIN posts p ON u.id = p.user_id
GROUP BY u.email;

-- RIGHT JOIN: semua dari tabel kanan + match dari kiri
SELECT p.title, u.full_name
FROM posts p
RIGHT JOIN users u ON p.user_id = u.id;

-- FULL OUTER JOIN: semua dari kedua tabel
SELECT u.email, p.title
FROM users u
FULL OUTER JOIN posts p ON u.id = p.user_id;

-- CROSS JOIN: semua kombinasi (hati-hati!)
SELECT u.username, t.name
FROM users u
CROSS JOIN tags t;

-- SELF JOIN
SELECT c1.content, c2.content AS reply
FROM comments c1
INNER JOIN comments c2 ON c1.id = c2.parent_id;

-- Multiple JOINs
SELECT
    u.full_name,
    p.title,
    c.content AS comment,
    cu.full_name AS commenter
FROM posts p
INNER JOIN users u ON p.user_id = u.id
LEFT JOIN comments c ON p.id = c.post_id
LEFT JOIN users cu ON c.user_id = cu.id
WHERE p.status = 'published';
```

### Subqueries & CTEs

```sql
-- Subquery di WHERE
SELECT * FROM posts
WHERE user_id IN (SELECT id FROM users WHERE status = 'active');

-- Subquery di SELECT
SELECT
    u.full_name,
    (SELECT COUNT(*) FROM posts WHERE user_id = u.id) AS post_count
FROM users u;

-- CTE (Common Table Expression)
WITH active_users AS (
    SELECT id, full_name FROM users WHERE status = 'active'
),
user_post_counts AS (
    SELECT user_id, COUNT(*) AS cnt
    FROM posts
    WHERE status = 'published'
    GROUP BY user_id
)
SELECT au.full_name, COALESCE(upc.cnt, 0) AS published_posts
FROM active_users au
LEFT JOIN user_post_counts upc ON au.id = upc.user_id;

-- Recursive CTE (untuk hierarchical data)
WITH RECURSIVE comment_tree AS (
    -- Base case
    SELECT id, parent_id, content, 1 AS depth
    FROM comments WHERE parent_id IS NULL

    UNION ALL

    -- Recursive case
    SELECT c.id, c.parent_id, c.content, ct.depth + 1
    FROM comments c
    INNER JOIN comment_tree ct ON c.parent_id = ct.id
)
SELECT * FROM comment_tree ORDER BY depth, id;
```

### Window Functions

```sql
-- ROW_NUMBER
SELECT
    full_name,
    status,
    ROW_NUMBER() OVER (PARTITION BY status ORDER BY created_at DESC) AS rn
FROM users;

-- RANK / DENSE_RANK
SELECT
    title,
    user_id,
    LENGTH(content) AS content_length,
    RANK() OVER (ORDER BY LENGTH(content) DESC) AS rank,
    DENSE_RANK() OVER (ORDER BY LENGTH(content) DESC) AS dense_rank
FROM posts;

-- Running total
SELECT
    DATE(created_at) AS date,
    COUNT(*) AS daily_posts,
    SUM(COUNT(*)) OVER (ORDER BY DATE(created_at)) AS running_total
FROM posts
GROUP BY DATE(created_at);

-- LAG / LEAD
SELECT
    full_name,
    created_at,
    LAG(full_name) OVER (ORDER BY created_at) AS prev_user,
    LEAD(full_name) OVER (ORDER BY created_at) AS next_user
FROM users;
```

---

## Indexing

### Jenis Index

| Tipe | Best For | Contoh |
|---|---|---|
| **B-tree** | Default, equality & range queries | `WHERE id = 5`, `WHERE age > 18` |
| **Hash** | Equality only | `WHERE email = 'x'` |
| **GIN** | Full-text, JSONB, arrays | `WHERE data @> '{"key":"val"}'` |
| **GiST** | Geometric, range types | `WHERE point <-> '(0,0)' < 100` |
| **SP-GiST** | IP addresses, prefixes | `WHERE ip << '10.0.0.0/8'` |
| **BRIN** | Large sequential tables | Time-series data |

### Index Best Practices

```sql
-- B-tree (default)
CREATE INDEX idx_users_email ON users(email);

-- Partial index (hanya index subset)
CREATE INDEX idx_posts_published ON posts(created_at DESC)
    WHERE status = 'published';

-- Expression index
CREATE INDEX idx_users_lower_email ON users(LOWER(email));

-- Covering index (Index-Only Scans)
CREATE INDEX idx_posts_covering ON posts(user_id)
    INCLUDE (title, created_at, status);

-- Composite index (column order matters!)
CREATE INDEX idx_posts_user_status ON posts(user_id, status);
-- Efektif untuk: WHERE user_id = X AND status = Y
-- Juga untuk: WHERE user_id = X
-- TIDAK efektif untuk: WHERE status = Y

-- GIN untuk JSONB
CREATE INDEX idx_users_metadata ON users USING GIN (metadata);

-- GIN untuk full-text search
CREATE INDEX idx_posts_fts ON posts
    USING GIN (to_tsvector('english', title || ' ' || COALESCE(content, '')));
```

### Kapan Jangan Index

```
JANGAN index kalau:
  - Table kecil (< 1000 rows)
  - Column yang sering UPDATE
  - Column yang rarely di-query
  - Column dengan low cardinality (jenis kelamin: M/F)
  - Over-indexing: setiap index memperlambat INSERT/UPDATE
```

### Analisis Query

```sql
-- Lihat query plan
EXPLAIN ANALYZE
SELECT u.email, COUNT(p.id)
FROM users u
LEFT JOIN posts p ON u.id = p.user_id
WHERE u.status = 'active'
GROUP BY u.email;

-- Lihat semua index di table
\d table_name

-- Lihat index size
SELECT
    indexrelname AS index_name,
    pg_size_pretty(pg_relation_size(indexrelid)) AS index_size,
    idx_scan AS times_used
FROM pg_stat_user_indexes
WHERE relname = 'posts'
ORDER BY pg_relation_size(indexrelid) DESC;
```

---

## Views & Materialized Views

```sql
-- Regular View (jalanin query setiap kali dipanggil)
CREATE VIEW v_published_posts AS
SELECT p.id, p.title, p.slug, u.full_name AS author, p.published_at
FROM posts p
INNER JOIN users u ON p.user_id = u.id
WHERE p.status = 'published';

-- Materialized View (disimpan di disk, tapi perlu refresh)
CREATE MATERIALIZED VIEW mv_user_stats AS
SELECT
    u.id,
    u.full_name,
    u.email,
    COUNT(p.id) AS total_posts,
    COUNT(p.id) FILTER (WHERE p.status = 'published') AS published_posts,
    MAX(p.created_at) AS last_post_date
FROM users u
LEFT JOIN posts p ON u.id = p.user_id
GROUP BY u.id, u.full_name, u.email;

-- Refresh materialized view
REFRESH MATERIALIZED VIEW mv_user_stats;

-- Concurrent refresh (gak lock reads)
CREATE UNIQUE INDEX idx_mv_user_stats_id ON mv_user_stats(id);
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_user_stats;
```

---

## Stored Procedures & Functions

```sql
-- Function sederhana
CREATE OR REPLACE FUNCTION get_user_post_count(p_user_id BIGINT)
RETURNS BIGINT AS $$
BEGIN
    RETURN (SELECT COUNT(*) FROM posts WHERE user_id = p_user_id);
END;
$$ LANGUAGE plpgsql;

-- Function dengan table return
CREATE OR REPLACE FUNCTION search_posts(search_term TEXT)
RETURNS TABLE(id BIGINT, title TEXT, author TEXT) AS $$
BEGIN
    RETURN QUERY
    SELECT p.id, p.title, u.full_name
    FROM posts p
    INNER JOIN users u ON p.user_id = u.id
    WHERE
        p.title ILIKE '%' || search_term || '%'
        OR p.content ILIKE '%' || search_term || '%'
    ORDER BY p.created_at DESC;
END;
$$ LANGUAGE plpgsql;

-- Function dengan SQL (lebih simpel, sering lebih cepat)
CREATE OR REPLACE FUNCTION get_recent_posts(limit_count INT DEFAULT 10)
RETURNS SETOF AS $$
    SELECT id, title, slug, published_at
    FROM posts
    WHERE status = 'published'
    ORDER BY published_at DESC
    LIMIT limit_count;
$$ LANGUAGE sql STABLE;

-- PL/pgSQL function dengan transaksi
CREATE OR REPLACE FUNCTION create_post_with_tags(
    p_user_id BIGINT,
    p_title TEXT,
    p_content TEXT,
    p_tags TEXT[]
)
RETURNS BIGINT AS $$
DECLARE
    v_post_id BIGINT;
BEGIN
    INSERT INTO posts (user_id, title, content, status, published_at)
    VALUES (p_user_id, p_title, p_content, 'published', NOW())
    RETURNING id INTO v_post_id;

    -- Insert tags
    INSERT INTO post_tags (post_id, tag_id)
    SELECT v_post_id, t.id
    FROM unnest(p_tags) AS tag_name
    INNER JOIN tags t ON t.name = tag_name;

    RETURN v_post_id;
END;
$$ LANGUAGE plpgsql;
```

---

## Triggers

```sql
-- Trigger function
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Attach trigger ke table
CREATE TRIGGER trg_users_updated_at
    BEFORE UPDATE ON users
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at();

CREATE TRIGGER trg_posts_updated_at
    BEFORE UPDATE ON posts
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at();

-- Audit trigger
CREATE TABLE audit_log (
    id          BIGSERIAL PRIMARY KEY,
    table_name  TEXT NOT NULL,
    operation   TEXT NOT NULL,
    old_data    JSONB,
    new_data    JSONB,
    changed_by  BIGINT,
    changed_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE OR REPLACE FUNCTION audit_trigger()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO audit_log (table_name, operation, old_data, new_data, changed_by)
    VALUES (
        TG_TABLE_NAME,
        TG_OP,
        CASE WHEN TG_OP IN ('UPDATE','DELETE') THEN TO_JSONB(OLD) END,
        CASE WHEN TG_OP IN ('INSERT','UPDATE') THEN TO_JSONB(NEW) END,
        current_setting('app.current_user_id', true)::BIGINT
    );

    IF TG_OP = 'DELETE' THEN RETURN OLD; END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRg_posts_audit
    AFTER INSERT OR UPDATE OR DELETE ON posts
    FOR EACH ROW EXECUTE FUNCTION audit_trigger();
```

---

## Transactions & Concurrency

### ACID Properties

| Property | Keterangan |
|---|---|
| **Atomicity** | All or nothing — kalau satu gagal, semua rollback |
| **Consistency** | Database dari satu valid state ke valid state lain |
| **Isolation** | Concurrent transactions gak saling ganggu |
| **Durability** | Kalau committed, permanent — meski crash |

### Transaction Control

```sql
BEGIN;
    UPDATE accounts SET balance = balance - 100 WHERE id = 1;
    UPDATE accounts SET balance = balance + 100 WHERE id = 2;
    -- Kalau kedua berhasil:
COMMIT;

-- Atau kalau ada error:
BEGIN;
    UPDATE accounts SET balance = balance - 100 WHERE id = 1;
    -- Oops, error!
    ROLLBACK;
```

### Isolation Levels

| Level | Dirty Read | Non-Repeatable | Phantom |
|---|---|---|---|
| **Read Uncommitted** | Possible | Possible | Possible |
| **Read Committed** (default) | No | Possible | Possible |
| **Repeatable Read** | No | No | Possible* |
| **Serializable** | No | No | No |

> *PostgreSQL Repeatable Read sebenarnya juga mencegah phantom reads — lebih strict dari standard.

### MVCC (Multi-Version Concurrency Control)

```
MVCC = setiap transaction lihat "snapshot" database pada saat transaction dimulai

Transaction A (started at 10:00):
  SELECT * FROM counter;  -- sees value = 100

Transaction B (started at 10:01):
  UPDATE counter SET value = 200;
  COMMIT;

Transaction A (still running):
  SELECT * FROM counter;  -- still sees value = 100 (MVCC snapshot)
```

### Locking

```sql
-- Row-level lock (FOR UPDATE)
BEGIN;
    SELECT * FROM accounts WHERE id = 1 FOR UPDATE;
    -- Row locked sampai COMMIT/ROLLBACK
    UPDATE accounts SET balance = balance - 100 WHERE id = 1;
COMMIT;

-- NOWAIT (fail langsung kalau locked)
SELECT * FROM accounts WHERE id = 1 FOR UPDATE NOWAIT;

-- SKIP LOCKED (skip rows yang locked)
SELECT * FROM tasks WHERE status = 'pending'
FOR UPDATE SKIP LOCKED LIMIT 10;
-- Cocok untuk job queue pattern
```

---

## Performa & Optimasi

### EXPLAIN ANALYZE

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT u.email, COUNT(p.id)
FROM users u
LEFT JOIN posts p ON u.id = p.user_id
WHERE u.status = 'active'
GROUP BY u.email;

-- Output contoh:
-- HashAggregate (cost=45.12..46.12 rows=100 ...)
--   Group Key: u.email
--   Buffers: shared hit=23 read=5
--   -> Hash Join (cost=30.00..40.00 rows=500 ...)
--        Hash Cond: (p.user_id = u.id)
--        -> Seq Scan on posts p (cost=0.00..8.00 ...)
--        -> Hash (cost=15.00..15.00 rows=1000 ...)
--              -> Seq Scan on users u (cost=0.00..15.00 ...)
--                    Filter: (status = 'active')
-- Planning Time: 0.4 ms
-- Execution Time: 7.2 ms
```

### Query Optimization Tips

```sql
-- 1. SELECT yang dibutuhkan saja, bukan SELECT *
SELECT id, email FROM users WHERE id = 1;  -- ✅

-- 2. Pakai LIMIT untuk eksplorasi
SELECT * FROM posts ORDER BY created_at DESC LIMIT 100;

-- 3. Avoid SELECT DISTINCT kalau gak perlu
-- Pakai EXISTS sebagai alternatif:
SELECT u.* FROM users u
WHERE EXISTS (SELECT 1 FROM posts p WHERE p.user_id = u.id AND p.status = 'published');

-- 4. Batch INSERT
INSERT INTO logs (message) VALUES
    ('log1'), ('log2'), ('log3'), ... ;  -- ✅ vs 1000x single INSERT

-- 5. Pakai UNION ALL kalau gak perlu dedup
SELECT * FROM active_users
UNION ALL
SELECT * FROM archived_users;

-- 6. Pagination dengan keyset (lebih cepat dari OFFSET)
-- Lambat:
SELECT * FROM posts ORDER BY created_at DESC LIMIT 10 OFFSET 10000;
-- Cepat:
SELECT * FROM posts WHERE created_at < '2024-06-01T00:00:00'
ORDER BY created_at DESC LIMIT 10;

-- 7. VACUUM + ANALYZE rutin
VACUUM ANALYZE posts;
```

### Connection Pooling

```
Tanpa pooling:
  Client → connect → query → disconnect
  (connect/disconnect tiap request = SLOW)

Dengan pooling (PgBouncer):
  Client → PgBouncer → (reuse connection) → PostgreSQL
  (connections = FIXED, efficient)
```

```ini
# pgbouncer.ini
[databases]
myapp = host=localhost port=5432 dbname=myapp

[pgbouncer]
listen_port = 6432
pool_mode = transaction
max_client_conn = 1000
default_pool_size = 25
```

---

## Backup & Restore

### pg_dump (Logical Backup)

```sql
-- Backup single database
pg_dump -h localhost -U postgres myapp > myapp_backup.sql

-- Backup dengan compression
pg_dump -h localhost -U postgres -Fc myapp > myapp_dump.custom

-- Backup specific table
pg_dump -h localhost -U postgres -t users -t posts myapp > tables_backup.sql

-- Backup schema only
pg_dump -h localhost -U postgres -s myapp > schema.sql

-- Backup data only
pg_dump -h localhost -U postgres -a myapp > data.sql
```

### pg_restore

```sql
-- Restore dari custom format
pg_restore -h localhost -U postgres -d myapp myapp_dump.custom

-- Restore dengan opsi
pg_restore -h localhost -U postgres -d myapp --clean --if-exists myapp_dump.custom
```

### pg_basebackup (Physical Backup — untuk PITR)

```sql
# Full physical backup
pg_basebackup -h localhost -D /backup/base -Ft -z -P -X stream

# Ongoing WAL archiving untuk Point-in-Time Recovery
# Di postgresql.conf:
# archive_mode = on
# archive_command = 'cp %p /backup/wal/%f'
```

### Point-in-Time Recovery (PITR)

```ini
# recovery.signal (PostgreSQL 12+)
restore_command = 'cp /backup/wal/%f %p'
recovery_target_time = '2024-06-15 14:30:00'
```

---

## Replikasi

### Streaming Replication

```
┌──────────┐         WAL Stream          ┌──────────┐
│ Primary  │────────────────────────────▶│ Replica  │
│ (RW)     │         async/sync          │ (RO)     │
└──────────┘                             └──────────┘

Konfigurasi:
postgresql.conf (Primary):
  wal_level = replica
  max_wal_senders = 5

pg_hba.conf (Primary):
  host replication replicator 10.0.0.0/24 md5

Replica:
  pg_basebackup -h primary -D /var/lib/postgresql/data -R
```

### Logical Replication

```sql
-- Primary: Buat publication
CREATE PUBLICATION mypub FOR TABLE users, posts;

-- Replica: Buat subscription
CREATE SUBSCRIPTION mysub
    CONNECTION 'host=primary dbname=myapp user=replicator'
    PUBLICATION mypub;
```

### Replikasi Comparison

| Tipe | Scope | Granularity | Use Case |
|---|---|---|---|
| **Streaming** | Whole database | Physical | HA, read scaling |
| **Logical** | Selected tables | Logical | Selective replication, cross-version |
| **Synchronous** | Whole database | Physical | Zero data loss |

---

## Security

### Authentication (pg_hba.conf)

```conf
# TYPE  DATABASE  USER     ADDRESS       METHOD
local   all       postgres                peer
local   all       all                     scram-sha-256
host    all       all       127.0.0.1/32  scram-sha-256
host    all       all       ::1/128       scram-sha-256
host    myapp     app_user  10.0.0.0/24   scram-sha-256
```

### Role & Privilege

```sql
-- Buat role
CREATE ROLE app_user LOGIN PASSWORD 'secure_password';

-- Grant privileges
GRANT CONNECT ON DATABASE myapp TO app_user;
GRANT USAGE ON SCHEMA app TO app_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA app TO app_user;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA app TO app_user;

-- Default privileges untuk tabel baru
ALTER DEFAULT PRIVILEGES IN SCHEMA app
    GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_user;

-- Row Level Security (RLS)
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;

CREATE POLICY posts_owner_policy ON posts
    USING (user_id = current_setting('app.current_user_id', true)::BIGINT)
    WITH CHECK (user_id = current_setting('app.current_user_id', true)::BIGINT);

-- SSL
ALTER SYSTEM SET ssl = on;
```

### SQL Injection Prevention

```sql
-- ❌ JANGAN (SQL injection risk)
SELECT * FROM users WHERE email = '$user_input';

-- ✅ GUNAKAN parameterized queries (driver handles this)
-- Dalam aplikasi (contoh psycopg2/Python):
-- cursor.execute("SELECT * FROM users WHERE email = %s", (email,))
-- ✅ Gunakan ORM / prepared statements
```

---

## Extensions

```sql
-- Lihat available extensions
SELECT * FROM pg_available_extensions ORDER BY name;

-- Install extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pg_trgm";       -- trigram similarity
CREATE EXTENSION IF NOT EXISTS "postgis";       -- geospatial
CREATE EXTENSION IF NOT EXISTS "pgcrypto";      -- encryption
CREATE EXTENSION IF NOT EXISTS "pg_stat_statements"; -- query stats
CREATE EXTENSION IF NOT EXISTS "citext";       -- case-insensitive text
CREATE EXTENSION IF NOT EXISTS "btree_gin";    -- GIN index support
CREATE EXTENSION IF NOT EXISTS "pg_cron";      -- scheduled jobs
CREATE EXTENSION IF NOT EXISTS "timescaledb";  -- time-series

-- Lihat installed extensions
SELECT extname, extversion FROM pg_extension;
```

### pg_stat_statements — Query Performance

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- Top 10 slowest queries
SELECT
    calls,
    mean_exec_time,
    total_exec_time,
    rows,
    query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;

-- Reset stats
SELECT pg_stat_statements_reset();
```

---

## PostgreSQL vs Database Lain

| Aspek | PostgreSQL | MySQL | SQLite | MongoDB |
|---|---|---|---|---|
| **Type** | RDBMS | RDBMS | Embedded RDBMS | Document DB |
| **ACID** | Full | Full (InnoDB) | Full | Partial |
| **JSON** | JSONB (excellent) | JSON (okay) | None | Native |
| **Full-text** | Built-in | Built-in (basic) | FTS5 extension | Atlas Search |
| **Performance** | Excellent | Fast (reads) | Fastest (local) | Fast (writes) |
| **Extensibility** | High | Low | Low | Medium |
| **GIS** | PostGIS (best) | Limited | None | Limited |
| **Replication** | Native streaming + logical | Group Replication | None | Replica Sets |
| **Best For** | Complex queries, integrity | Web apps, reads | Local/testing | Flexible schema |

---

## GUI Tools

| Tool | Platform | Open Source | Keterangan |
|---|---|---|---|
| **pgAdmin** | Web | Yes | Official, full-featured |
| **DBeaver** | Desktop | Yes | Universal DB tool, multi-DB |
| **DataGrip** | Desktop | No | JetBrains, powerful IDE |
| **TablePlus** | Desktop | No | Modern, fast |
| **Postico** | macOS | No | Lightweight, Mac-only |
| **Beekeeper Studio** | Desktop | Yes | Modern, clean |
| **Supabase** | Web | Yes | PostgreSQL hosting + GUI |

---

## Referensi

- **Official Docs:** https://www.postgresql.org/docs/
- **PostgreSQL Tutorial:** https://www.postgresqltutorial.com
- **Postgres Guide:** https://postgresguide.com
- **Crunchy Data Blog:** https://www.crunchydata.com/blog
- **pgexercises:** https://pgexercises.com — Latihan SQL interaktif
- **The Art of PostgreSQL:** Dimitri Fontaine (buku)
- **PostgreSQL 14 High Performance:** Greg Smith (buku)

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
