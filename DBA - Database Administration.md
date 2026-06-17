# DBA — Database Administration (Part 1)

> Dokumentasi DBA: PostgreSQL administration, backup/restore, performance tuning.

## Daftar Isi
- [PostgreSQL DBA](#postgresql-dba)
- [Backup & Restore](#backup--restore)
- [Performance Tuning](#performance-tuning)
- [High Availability](#high-availability)

---

## PostgreSQL DBA

### Instalasi & Config

```bash
# Install PostgreSQL 16 (Ubuntu)
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt update && sudo apt install postgresql-16 postgresql-contrib-16
```

```ini
# postgresql.conf — Production (8GB RAM, SSD, 4 vCPU)
listen_addresses = '*'
max_connections = 200
shared_buffers = 2GB
effective_cache_size = 6GB
work_mem = 32MB
maintenance_work_mem = 512MB
wal_level = replica
max_wal_size = 4GB
min_wal_size = 1GB
checkpoint_completion_target = 0.9
random_page_cost = 1.1
effective_io_concurrency = 200
max_worker_processes = 4
max_parallel_workers_per_gather = 2
log_min_duration_statement = 1000
log_checkpoints = on
log_lock_waits = on
autovacuum = on
autovacuum_max_workers = 3
autovacuum_vacuum_scale_factor = 0.05
archive_mode = on
archive_command = 'cp %p /var/lib/postgresql/archive/%f'
```

```bash
# pg_hba.conf
# host  myapp  app_user  10.0.0.0/8  scram-sha-256
# host  myapp  readonly  10.0.0.0/8  scram-sha-256
# host  replication  replicator  10.0.0.0/8  scram-sha-256

sudo systemctl restart postgresql
```

### User Management

```sql
CREATE ROLE app_user WITH LOGIN PASSWORD 'secure_password';
CREATE ROLE readonly WITH LOGIN PASSWORD 'readonly_password';
CREATE ROLE replicator WITH LOGIN PASSWORD 'repl_pass' REPLICATION;

GRANT CONNECT ON DATABASE myapp TO app_user;
GRANT USAGE ON SCHEMA public TO app_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO app_user;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO app_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_user;

GRANT CONNECT ON DATABASE myapp TO readonly;
GRANT USAGE ON SCHEMA public TO readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly;

ALTER ROLE app_user SET statement_timeout = '30s';
ALTER ROLE app_user CONNECTION LIMIT 50;
\dp    -- View table permissions
\du    -- View role permissions
DROP ROLE IF EXISTS old_user;
```

### Monitoring

```sql
-- Database & table size
SELECT pg_size_pretty(pg_database_size('myapp'));
SELECT relname, pg_size_pretty(pg_total_relation_size(relid)) AS size,
       n_live_tup AS rows, n_dead_tup AS dead_rows
FROM pg_stat_user_tables ORDER BY pg_total_relation_size(relid) DESC;

-- Active connections
SELECT pid, usename, client_addr, state, query_start, LEFT(query, 100)
FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;

-- Kill connection
SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE pid = 12345;

-- Locks
SELECT blocked_locks.pid AS blocked, blocking_locks.pid AS blocking,
       blocked_activity.query AS blocked_query
FROM pg_locks blocked_locks
JOIN pg_stat_activity blocked_activity ON blocked_activity.pid = blocked_locks.pid
JOIN pg_locks blocking_locks ON blocking_locks.pid != blocked_locks.pid
    AND NOT blocked_locks.granted
JOIN pg_stat_activity blocking_activity ON blocking_activity.pid = blocking_locks.pid;

-- Slow queries
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
SELECT calls, round(mean_exec_time::numeric, 2) AS avg_ms,
       round(total_exec_time::numeric, 2) AS total_ms, rows,
       LEFT(query, 150) AS query
FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 20;

-- Unused indexes
SELECT indexrelname, pg_size_pretty(pg_relation_size(indexrelid)) AS size, idx_scan
FROM pg_stat_user_indexes WHERE idx_scan = 0 AND indexrelname NOT LIKE '%_pkey'
ORDER BY pg_relation_size(indexrelid) DESC;

-- Replication lag
SELECT client_addr, pg_size_pretty(pg_wal_lsn_diff(sent_lsn, replay_lsn)) AS lag
FROM pg_stat_replication;

-- Cache hit ratio
SELECT round(blks_hit * 100.0 / NULLIF(blks_hit + blks_read, 0), 2) AS hit_pct
FROM pg_stat_database WHERE datname = 'myapp';
```

---

## Backup & Restore

### Logical Backup (pg_dump)

```bash
# Compressed custom format (recommended)
pg_dump -Fc myapp > myapp.dump

# All databases
pg_dumpall > all_databases.sql

# Restore
pg_restore -d myapp myapp.dump
pg_restore -d myapp --clean --if-exists myapp.dump

# SQL format
pg_dump myapp > myapp.sql
psql -d myapp < myapp.sql

# Remote
pg_dump -h 10.0.0.1 -U postgres -Fc myapp | ssh replica "pg_restore -d myapp"
```

### Physical Backup (pg_basebackup)

```bash
# Full backup
pg_basebackup -U replicator -D /backup/base -Ft -z -P -X stream

# Restore
sudo systemctl stop postgresql
sudo rm -rf /var/lib/postgresql/16/main/*
sudo tar -xzf /backup/base/base.tar.gz -C /var/lib/postgresql/16/main/
sudo chown -R postgres:postgres /var/lib/postgresql/16/main/
sudo systemctl start postgresql
```

### Point-in-Time Recovery

```bash
# 1. Restore base backup
tar -xzf base.tar.gz -C /var/lib/postgresql/16/main/

# 2. Create recovery config
cat >> /var/lib/postgresql/16/main/postgresql.conf << 'EOF'
restore_command = 'cp /var/lib/postgresql/archive/%f %p'
recovery_target_time = '2024-06-15 14:30:00'
touch /var/lib/postgresql/16/main/recovery.signal

# 3. Start & monitor
sudo systemctl start postgresql
```

### Automated Backup Script

```bash
#!/bin/bash
# /opt/scripts/pg_backup.sh
BACKUP_DIR="/backup/postgres"
DATE=$(date +%Y%m%d_%H%M%S)
RETENTION=30
DB="myapp"

mkdir -p $BACKUP_DIR/$DATE

# Logical
pg_dump -Fc $DB > $BACKUP_DIR/$DATE/${DB}.dump 2>>$BACKUP_DIR/backup.log

# Physical
pg_basebackup -D $BACKUP_DIR/$DATE/base -Ft -z -P -X stream 2>>$BACKUP_DIR/backup.log

# Cleanup
find $BACKUP_DIR -maxdepth 1 -type d -mtime +$RETENTION -exec rm -rf {} +

echo "[$DATE] Backup OK" >> $BACKUP_DIR/backup.log
```

```bash
# Crontab — Daily at 2 AM
0 2 * * * /opt/scripts/pg_backup.sh
```

---

## Performance Tuning

### Query Optimization

```sql
# Analyze query plan
EXPLAIN ANALYZE SELECT * FROM posts WHERE user_id = 5;
EXPLAIN (ANALYZE, BUFFERS)
SELECT p.title, u.username FROM posts p
JOIN users u ON p.user_id = u.id
WHERE p.status = 'published' ORDER BY p.created_at DESC LIMIT 20;

# Add appropriate indexes
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_posts_user_status ON posts(user_id, status);
CREATE INDEX idx_posts_published ON posts(created_at) WHERE status = 'published';
CREATE INDEX idx_posts_cover ON posts(user_id) INCLUDE (title, created_at);

# Update statistics
ANALYZE posts;
VACUUM ANALYZE postgres;

# Find slow queries
SELECT query, calls, mean_exec_time, total_exec_time
FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 10;
```

### Connection Pooling (PgBouncer)

```ini
# /etc/pgbouncer/pgbouncer.ini
[databases]
myapp = host=localhost port=5432 dbname=myapp

[pgbouncer]
listen_port = 6432
pool_mode = transaction
max_client_conn = 1000
default_pool_size = 25
min_pool_size = 5
server_idle_timeout = 600
```

```bash
sudo apt install pgbouncer
sudo systemctl start pgbouncer
# Connect via: psql -h localhost -p 6432 myapp
```

---

## High Availability

### Streaming Replication

```bash
# PRIMARY: Create replication user
sudo -u postgres psql -c "CREATE ROLE replicator WITH LOGIN PASSWORD 'repl' REPLICATION;"

# PRIMARY: pg_hba.conf
# host replication replicator 10.0.0.0/24 scram-sha-256

# REPLICA: Clone from primary
sudo systemctl stop postgresql
sudo rm -rf /var/lib/postgresql/16/main/*
pg_basebackup -h 10.0.0.1 -U replicator -D /var/lib/postgresql/16/main -Fp -Xs -P -R
sudo chown -R postgres:postgres /var/lib/postgresql/16/main/
sudo systemctl start postgresql

# VERIFY
# Primary:
sudo -u postgres psql -c "SELECT * FROM pg_stat_replication;"
# Replica:
sudo -u postgres psql -c "SELECT pg_is_in_recovery();"
```

### Failover

```bash
# Manual failover (replica → primary)
sudo -u postgres pg_ctl promote -D /var/lib/postgresql/16/main/

# Atau dengan trigger file
# recovery.conf: standby_mode = on, trigger_file = '/tmp/promote'
touch /tmp/promote

# Verify new primary
sudo -u postgres psql -c "SELECT pg_is_in_recovery();"  # Should return false
```

---

*Dibuat: 2026-06-16*
