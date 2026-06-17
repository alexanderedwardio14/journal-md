# DBA — Database Administration (Part 2)

> MySQL DBA, Database Security, dan Best Practices.

## Daftar Isi
- [MySQL DBA](#mysql-dba)
- [Database Security](#database-security)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## MySQL DBA

### Perbedaan PostgreSQL vs MySQL

| Aspek | PostgreSQL | MySQL |
|---|---|---|
| **SQL Compliance** | Very high | Moderate |
| **JSON** | JSONB (excellent) | JSON (okay) |
| **GIS** | PostGIS (best) | Limited |
| **Replication** | Streaming + Logical | Group Replication / Binlog |
| **License** | PostgreSQL (MIT-like) | GPL (Oracle) |
| **Best for** | Complex queries, integrity | Web apps, high-read |

### MySQL Administration

```sql
-- ── USER & PRIVILEGES ──
CREATE USER 'app_user'@'10.0.0.%' IDENTIFIED BY 'password';
GRANT SELECT, INSERT, UPDATE, DELETE ON myapp.* TO 'app_user'@'10.0.0.%';
CREATE USER 'readonly'@'%' IDENTIFIED BY 'password';
GRANT SELECT ON myapp.* TO 'readonly'@'%';
FLUSH PRIVILEGES;

SHOW GRANTS FOR 'app_user'@'10.0.0.%';

-- ── MONITORING ──
SHOW PROCESSLIST;
SHOW ENGINE INNODB STATUS\G

-- Connections
SHOW GLOBAL STATUS LIKE 'Threads_%';
SHOW GLOBAL STATUS LIKE 'Connections';
SHOW GLOBAL STATUS LIKE 'Slow_queries';
SHOW GLOBAL STATUS LIKE 'Innodb_%';

-- Table size
SELECT table_name, table_rows,
  ROUND(data_length / 1024 / 1024, 2) AS data_mb,
  ROUND(index_length / 1024 / 1024, 2) AS index_mb
FROM information_schema.tables
WHERE table_schema = 'myapp' ORDER BY data_length DESC;

-- InnoDB buffer pool hit ratio
SELECT round(
  (1 - (Innodb_buffer_pool_reads / Innodb_buffer_pool_read_requests)) * 100, 2
) AS buffer_hit_pct
FROM information_schema.global_status
WHERE variable_name IN ('Innodb_buffer_pool_reads', 'Innodb_buffer_pool_read_requests');

-- Slow query log
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 2;
SET GLOBAL slow_query_log_file = '/var/log/mysql/slow.log';

-- Replication status
SHOW SLAVE STATUS\G
SHOW MASTER STATUS;

-- ── BACKUP (mysqldump) ──
-- Full backup
mysqldump -u root -p --single-transaction --routines --triggers --all-databases > full_backup.sql

-- Single database
mysqldump -u root -p --single-transaction myapp > myapp_backup.sql

-- Restore
mysql -u root -p myapp < myapp_backup.sql

-- ── RESTORE FROM BINLOG ──
mysqlbinlog --start-datetime="2024-06-15 14:00:00" \
  --stop-datetime="2024-06-15 14:30:00" \
  mysql-bin.000001 | mysql -u root -p

-- ── CONFIGURATION (InnoDB) ──
# /etc/mysql/mysql.conf.d/mysqld.cnf
[mysqld]
innodb_buffer_pool_size = 4G        # 50-75% RAM
innodb_log_file_size = 512M
innodb_flush_log_at_trx_commit = 1  # ACID safe
innodb_flush_method = O_DIRECT
max_connections = 300
query_cache_type = 0                # Disable untuk MySQL 8+
slow_query_log = 1
long_query_time = 2
log_bin = mysql-bin
binlog_format = RAND
server_id = 1
```

---

## Database Security

### PostgreSQL Security Checklist

```sql
-- ── 1. AUTHENTICATION ──
# pg_hba.conf — Gunakan scram-sha-256 (bukan trust/password/md5)
# host all all 0.0.0.0/0 scram-sha-256

-- Cek method authentication
SELECT usename, usesysid FROM pg_user;

-- ── 2. LEAST PRIVILEGE ──
-- Jangan pakai superuser untuk aplikasi
-- Buat role per service
CREATE ROLE app_service WITH LOGIN PASSWORD 'xxx' NOSUPERUSER NOCREATEDB NOCREATEROLE;
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO app_service;

-- Revoke public access
REVOKE ALL ON DATABASE myapp FROM PUBLIC;
REVOKE ALL ON SCHEMA public FROM PUBLIC;

-- ── 3. ROW LEVEL SECURITY (RLS) ──
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;
CREATE POLICY posts_owner ON posts
    USING (user_id = current_setting('app.current_user_id', true)::bigint)
    WITH CHECK (user_id = current_setting('app.current_user_id', true)::bigint);

-- ── 4. ENCRYPTION ──
-- SSL connections
ALTER SYSTEM SET ssl = on;
ALTER SYSTEM SET ssl_cert_file = '/etc/ssl/certs/server.crt';
ALTER SYSTEM SET ssl_key_file = '/etc/ssl/private/server.key';

-- Encrypt sensitive columns (pgcrypto)
CREATE EXTENSION IF NOT EXISTS pgcrypto;
INSERT INTO users (email) VALUES (pgp_sym_encrypt('user@example.com', 'aes_key'));

-- ── 5. AUDIT LOG ──
-- Enable pgaudit
CREATE EXTENSION pgaudit;
ALTER SYSTEM SET pgaudit.log = 'write, ddl';
ALTER SYSTEM SET pgaudit.log_catalog = off;

-- ── 6. CONNECTION LIMITS ──
ALTER ROLE app_user CONNECTION LIMIT 50;
ALTER ROLE app_user SET statement_timeout = '30s';
ALTER ROLE app_user SET lock_timeout = '10s';
ALTER ROLE app_user SET idle_in_transaction_session_timeout = '60s';

-- ── 7. DISABLE DANGEROUS FEATURES ──
-- Disable COPY TO/FROM PROGRAM
-- Restrict pg_read_server_files, pg_write_server_files role
-- Jangan expose port 5432 ke internet

-- ── 8. REGULAR VULNERABILITY SCAN ──
-- Update PostgreSQL secara berkala
-- Scan dengan pg_audit, check untuk CVE
-- Monitor pg_stat_activity untuk suspicious queries
```

### MySQL Security Checklist

```sql
-- ── 1. SECURE INSTALLATION ──
-- mysql_secure_installation
-- Remove anonymous users
DELETE FROM mysql.user WHERE User='';

-- Remove remote root
DELETE FROM mysql.user WHERE User='root' AND Host NOT IN ('localhost', '127.0.0.1');

-- Remove test database
DROP DATABASE IF EXISTS test;

-- ── 2. STRONG AUTHENTICATION ──
-- MySQL 8: caching_sha2_password (default)
ALTER USER 'app_user'@'%' IDENTIFIED WITH caching_sha2_password BY 'password';

-- Require SSL
ALTER USER 'app_user'@'%' REQUIRE SSL;
-- Atau di my.cnf: require_secure_transport = ON

-- ── 3. LEAST PRIVILEGE ──
GRANT SELECT, INSERT, UPDATE ON myapp.* TO 'app_user'@'%';
-- Jangan: GRANT ALL PRIVILEGES ON *.*

-- ── 4. AUDIT ──
-- Enterprise Audit Plugin atau MariaDB Audit Plugin
INSTALL PLUGIN audit_log SONAME 'audit_log.so';

-- ── 5. ENCRYPTION ──
-- SSL
ALTER USER 'app_user'@'%' REQUIRE SSL;

-- Tablespace encryption
CREATE TABLESPACE encrypted_ts ADD DATAFILE 'encrypted_ts.ibd' ENCRYPTION='Y';

-- ── 6. CONNECTION LIMITS ──
ALTER USER 'app_user'@'%' WITH MAX_USER_CONNECTIONS 50;
SET GLOBAL max_connections = 300;
```

### Security Monitoring Queries

```sql
-- PostgreSQL: Deteksi suspicious activity
-- Login failures
SELECT client_addr, usename, COUNT(*)
FROM pg_stat_activity
WHERE state = 'idle in transaction (aborted)'
GROUP BY 1, 2 ORDER BY 3 DESC;

-- Long running queries (potential attack)
SELECT pid, usename, NOW() - query_start AS duration, LEFT(query, 100)
FROM pg_stat_activity
WHERE state = 'active'
  AND NOW() - query_start > interval '5 minutes'
ORDER BY duration DESC;

-- Check superuser activity
SELECT pid, usename, query_start, LEFT(query, 100)
FROM pg_stat_activity
WHERE usename = 'postgres' AND state = 'active';

-- Check privileged grants
SELECT grantee, privilege_type, table_name
FROM information_schema.role_table_grants
WHERE grantee IN ('app_user', 'readonly')
ORDER BY 1, 3;

-- MySQL: Deteksi brute force
-- Cek error log untuk failed login pattern
-- monitor Aborted_connects
SHOW GLOBAL STATUS LIKE 'Aborted_%';

-- User dengan akses berlebih
SELECT user, host, Super_priv, Grant_priv, Drop_priv
FROM mysql.user WHERE Super_priv = 'Y' OR Grant_priv = 'Y';
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────────┐
│                    DBA BEST PRACTICES                             │
│                                                                   │
│  BACKUP & RECOVERY                                               │
│  ✅ Automated daily backups (logical + physical)                 │
│  ✅ Test restore secara berkala (minimal 1x/bulan)              │
│  ✅ Retention policy: 30 hari local + 90 hari remote            │
│  ✅ Offsite backup (S3/GCS)                                     │
│  ✅ Document & test PITR procedure                               │
│                                                                   │
│  PERFORMANCE                                                      │
│  ✅ Monitor slow queries (> 1 detik)                             │
│  ✅ Regular VACUUM/ANALYZE (PG) / OPTIMIZE TABLE (MySQL)        │
│  ✅ Index review quarterly                                       │
│  ✅ Connection pooling (PgBouncer / ProxySQL)                   │
│  ✅ Query plan review untuk critical queries                     │
│                                                                   │
│  HIGH AVAILABILITY                                                │
│  ✅ Streaming replication dengan monitoring lag                  │
│  ✅ Automated failover (Patroni / Orchestrator)                  │
│  ✅ Regular failover drill (1x/quarter)                         │
│  ✅ Multi-AZ / Multi-region deployment                           │
│                                                                   │
│  SECURITY                                                         │
│  ✅ Least privilege untuk setiap application user                │
│  ✅ SSL/TLS untuk semua koneksi                                  │
│  ✅ Encrypt data at rest (TDE)                                   │
│  ✅ Regular vulnerability scanning                               │
│  ✅ Audit log enabled                                            │
│  ✅ Jangan expose database port ke internet                      │
│  ✅ Rotate credentials secara berkala                            │
│                                                                   │
│  MONITORING & ALERTING                                            │
│  ✅ Connection count alert (> 80% max)                           │
│  ✅ Replication lag alert (> 10 detik)                           │
│  ✅ Disk space alert (> 80%)                                     │
│  ✅ Dead tuples alert (PG)                                       │
│  ✅ Slow query alert                                             │
│  ✅ Failed backup alert                                          │
│                                                                   │
│  CAPACITY PLANNING                                                │
│  ✅ Monitor growth rate (DB size, connections, IOPS)             │
│  ✅ Alert 30 days before disk full                               │
│  ✅ Document retention policies                                  │
│  ✅ Archive old data (partitioning)                              │
│                                                                   │
│  CHANGE MANAGEMENT                                                │
│  ✅ Schema changes via migration tools (Prisma, Flyway)         │
│  ✅ Test migrations di staging dulu                              │
│  ✅ Never run DDL langsung di production                         │
│  ✅ Document semua schema changes                                │
│                                                                   │
│  RUNBOOKS                                                         │
│  ✅ Backup/restore procedure                                     │
│  ✅ Failover procedure                                           │
│  ✅ Performance troubleshooting guide                            │
│  ✅ Incident response contacts                                   │
└──────────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **PostgreSQL Docs:** https://www.postgresql.org/docs/
- **MySQL Docs:** https://dev.mysql.com/doc/
- **PgBouncer:** https://www.pgbouncer.org/
- **Patroni:** https://patroni.readthedocs.io
- **MySQL Orchestrator:** https://github.com/openark/orchestrator
- **PostgreSQL Performance:** https://www.postgresql.org/docs/current/performance-tips.html
- **Use The Index, Luke:** https://use-the-index-luke.com (SQL indexing guide)

---

*Dibuat: 2026-06-16*
