# Bash Scripting — Automation Guide (Part 2)

> Functions, String, Array, File Ops, Regex, Error Handling, Process Management, Network, Automation Scripts.

---

## Functions

```bash
# ── BASIC FUNCTION ──
greet() {
    echo "Hello, $1!"
    echo "You are $2 years old."
}

greet "John" 30

# ── FUNCTION WITH RETURN ──
# Return value (0-255)
is_even() {
    if [ $(($1 % 2)) -eq 0 ]; then
        return 0    # true
    else
        return 1    # false
    fi
}

if is_even 42; then
    echo "42 is even"
fi

# ── FUNCTION WITH OUTPUT (echo) ──
get_disk_usage() {
    df -h "$1" | awk 'NR==2 {print $5}'
}

USAGE=$(get_disk_usage /)
echo "Disk usage: $USAGE"

# ── FUNCTION WITH LOCAL VARIABLE ──
process_file() {
    local FILENAME="$1"         # local keyword = scope hanya di function
    local EXTENSION="${FILENAME##*.}"
    local BASENAME="${FILENAME%.*}"

    echo "File: $BASENAME"
    echo "Extension: $EXTENSION"
}

process_file "config.yaml"

# ── RECURSIVE FUNCTION ──
factorial() {
    if [ $1 -le 1 ]; then
        echo 1
    else
        local prev=$(factorial $(($1 - 1)))
        echo $(($1 * prev))
    fi
}

echo "5! = $(factorial 5)"      # 120

# ── UTILITY FUNCTIONS ──
log() {
    local LEVEL="$1"
    shift
    local MESSAGE="$*"
    local TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')
    echo "[$TIMESTAMP] [$LEVEL] $MESSAGE"
}

log INFO "Script started"
log WARN "Disk usage high: 85%"
log ERROR "Failed to connect to database"

# ── CHECK IF FUNCTION EXISTS ──
if declare -f greet > /dev/null; then
    echo "greet function exists"
fi
```

---

## String Manipulation

```bash
STR="Hello World, this is Bash!"

# ── LENGTH ──
echo ${#STR}                    # 27

# ── SUBSTRING ──
echo ${STR:0:5}                # "Hello" (offset 0, length 5)
echo ${STR:6:5}                # "World"
echo ${STR: -5}                # "Bash!" (last 5 chars, note the space before -)

# ── REPLACE ──
echo ${STR/Hello/Hi}           # "Hi World, this is Bash!" (first match)
echo ${STR//is/was}            # "Hello World, was was Bash!" (all matches)
echo {STR/#Hello/Hi}           # Replace at beginning
echo ${STR/%Bash!/Python!}     # Replace at end

# ── CASE CONVERSION ──
echo ${STR,,}                  # "hello world, this is bash!" (lowercase)
echo ${STR^^}                  # "HELLO WORLD, THIS IS BASH!" (uppercase)
echo ${STR,}                   # "hello World, this is Bash!" (first char lowercase)
echo {STR^}                    # "Hello World, this is Bash!" (first char uppercase)

# ── TRIM ──
TEXT="   hello   "
echo "${TEXT}" | xargs         # "hello" (trim whitespace)

# Remove prefix
FILE="backup-2024-06-15.tar.gz"
echo "${FILE#*-}"              # "2024-06-15.tar.gz" (remove shortest prefix matching *-)
echo "${FILE##*-}"             # "15.tar.gz" (remove longest prefix matching *-)

# Remove suffix
echo "${FILE%.tar.gz}"         # "backup-2024-06-15" (remove shortest suffix)
echo "${FILE%%.*}"             # "backup-2024-06-15" (remove longest suffix)

# ── SPLIT STRING ──
CSV="apple,banana,cherry"
IFS=',' read -ra FRUITS <<< "$CSV"
for fruit in "${FRUITS[@]}"; do
    echo "Fruit: $fruit"
done

# Split by delimiter
URL="https://example.com:8080/api/v1"
PROTOCOL="${URL%%://*}"
REST="${URL#*://}"
HOST="${REST%%:*}"
PORT="${REST#*:}"
PORT="${PORT%%/*}"
echo "Protocol: $PROTOCOL"     # https
echo "Host: $HOST"             # example.com
echo "Port: $PORT"             # 8080

# ── CHECK IF STRING CONTAINS ──
if [[ "$STR" == *"World"* ]]; then
    echo "Contains World"
fi

# ── CHECK IF STRING STARTS/ENDS WITH ──
[[ "$STR" == Hello* ]]         # Starts with "Hello"
[[ "$STR" == *Bash! ]]         # Ends with "Bash!"
```

---

## Array

```bash
# ── CREATE ARRAY ──
FRUITS=("apple" "banana" "cherry")
NUMBERS=(1 2 3 4 5)
MIXED=("hello" 42 true)

# ── ACCESS ELEMENTS ──
echo "${FRUITS[0]}"            # "apple"
echo "${FRUITS[1]}"            # "banana"
echo "${FRUITS[-1]}"           # "cherry" (last element)
echo "${FRUITS[@]}"            # All elements
echo "${FRUITS[*]}"            # All elements as single string
echo "${#FRUITS[@]}"           # Length: 3

# ── ADD ELEMENTS ──
FRUITS+=("date")               # Append
FRUITS+=("elderberry" "fig")   # Append multiple
FRUITS[10]="grape"             # Set at index (creates sparse array)

# ── REMOVE ELEMENTS ──
unset FRUITS[1]                # Remove element at index 1
FRUITS=("${FRUITS[@]}")        # Re-index array

# ── SLICE ──
echo "${FRUITS[@]:1:2}"        # Elements from index 1, length 2

# ── LOOP ──
for fruit in "${FRUITS[@]}"; do
    echo "Fruit: $fruit"
done

for i in "${!FRUITS[@]}"; do
    echo "Index $i: ${FRUITS[$i]}"
done

# ── ASSOCIATIVE ARRAY (bash 4+) ──
declare -A USER
USER[name]="John"
USER[email]="john@example.com"
USER[age]=30

echo "${USER[name]}"           # "John"
echo "${!USER[@]}"             # Keys: name email age
echo "${USER[@]}"              # Values: John john@example.com 30

for key in "${!USER[@]}"; do
    echo "$key = ${USER[$key]}"
done

# ── ARRAY FROM COMMAND OUTPUT ──
FILES=(/var/log/*.log)
echo "Found ${#FILES[@]} log files"

# ── SORT ARRAY ──
SORTED=($(printf '%s\n' "${FRUITS[@]}" | sort))
REVERSE_SORTED=($(printf '%s\n' "${FRUITS[@]}" | sort -r))
```

---

## File Operations

```bash
# ── READ FILE ──
# Line by line
while IFS= read -r line; do
    echo "$line"
done < input.txt

# Read into array
mapfile -t LINES < input.txt
for line in "${LINES[@]}"; do
    echo "$line"
done

# Read specific line
sed -n '5p' input.txt           # Line 5
head -1 input.txt               # First line
tail -1 input.txt               # Last line

# ── WRITE FILE ──
# Overwrite
echo "Hello" > output.txt

# Append
echo "World" >> output.txt

# Heredoc
cat > config.yml << 'EOF'
server:
  host: localhost
  port: 3000
database:
  name: myapp
  user: admin
EOF

# Write multiple lines
cat > script.sh << 'SCRIPT'
#!/bin/bash
echo "This is a generated script"
date
SCRIPT

# ── FILE CHECKS ──
FILE="/etc/passwd"
[ -f "$FILE" ] && echo "File exists"
[ -d "/etc/nginx" ] && echo "Directory exists"
[ -r "$FILE" ] && echo "Readable"
[ -w "$FILE" ] && echo "Writable"
[ -x "$FILE" ] && echo "Executable"
[ -s "$FILE" ] && echo "Not empty"
[ -L "$FILE" ] && echo "Is symlink"

# ── FILE INFO ──
stat /etc/passwd                # Detailed file info
file /etc/passwd                # File type
wc -l /etc/passwd               # Line count
du -h /var/log                  # Disk usage
ls -la /etc/nginx               # List with details

# ── TEMPORARY FILES ──
TEMP_FILE=$(mktemp)             # Create temp file
echo "data" > "$TEMP_FILE"
rm "$TEMP_FILE"

TEMP_DIR=$(mktemp -d)           # Create temp directory
echo "data" > "$TEMP_DIR/file.txt"
rm -rf "$TEMP_DIR"

# ── COPY / MOVE ──
cp -r /source/dir /dest/dir     # Copy directory recursively
cp -p file.txt dest/            # Preserve permissions
mv old_name new_name            # Rename/move

# ── FIND FILES ──
find /var/log -name "*.log" -mtime -7          # Modified in last 7 days
find /tmp -type f -size +100M                  # Files > 100MB
find /home -user john -perm 644                # Files owned by john
find . -name "*.bak" -delete                   # Delete .bak files
find . -type f -exec chmod 644 {} \;           # Batch chmod

# ── COMPARE FILES ──
diff file1.txt file2.txt        # Compare two files
diff -u file1.txt file2.txt     # Unified format
diff -r dir1/ dir2/             # Compare directories
cmp file1 file2                 # Binary compare
md5sum file1 file2              # Compare checksums
```

---

## Regular Expressions

```bash
# ── GREP WITH REGEX ──
# Basic patterns
grep "^error" /var/log/syslog           # Lines starting with "error"
grep "error$" /var/log/syslog           # Lines ending with "error"
grep "error.*warning" /var/log/syslog   # "error" followed by "warning"
grep "error\|warning" /var/log/syslog   # "error" OR "warning"
grep -E "[0-9]{3}-[0-9]{4}" file.txt   # Phone number pattern
grep -E "([a-z]+)@([a-z]+)\.com" file   # Email pattern

# Extract with grep -o
echo "IP: 192.168.1.100" | grep -oE "[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}"
# → 192.168.1.100

# ── SED (Stream Editor) ──
# Replace
sed 's/old/new/' file.txt              # Replace first occurrence per line
sed 's/old/new/g' file.txt             # Replace all occurrences
sed 's/old/new/3' file.txt             # Replace 3rd occurrence
sed -i 's/old/new/g' file.txt          # Edit in-place
sed -i.bak 's/old/new/g' file.txt      # Edit in-place with backup

# Delete lines
sed '/pattern/d' file.txt              # Delete lines matching pattern
sed '5d' file.txt                      # Delete line 5
sed '5,10d' file.txt                   # Delete lines 5-10

# Extract lines
sed -n '5,10p' file.txt                # Print lines 5-10
sed -n '/start/,/end/p' file.txt       # Print between patterns

# Multiple operations
sed -e 's/foo/bar/g' -e 's/baz/qux/g' file.txt

# ── AWK ──
# Print columns
awk '{print $1}' file.txt              # First column
awk '{print $1, $3}' file.txt         # First and third column
awk -F: '{print $1}' /etc/passwd       # Custom delimiter (:)

# Filter
awk '$3 > 100 {print $1}' file.txt     # Print col1 where col3 > 100
awk '/error/ {print $0}' file.txt      # Print lines containing "error"

# Calculate
awk '{sum+=$1} END {print sum}' file.txt    # Sum of column 1
awk '{sum+=$1} END {print sum/NR}' file.txt # Average of column 1

# Format output
awk '{printf "%-20s %10s\n", $1, $2}' file.txt

# ── BASH REGEX (double bracket) ──
EMAIL="user@example.com"
if [[ $EMAIL =~ ^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$ ]]; then
    echo "Valid email"
fi

# Capture groups
if [[ "2024-06-15" =~ ^([0-9]{4})-([0-9]{2})-([0-9]{2})$ ]]; then
    YEAR="${BASH_REMATCH[1]}"
    MONTH="${BASH_REMATCH[2]}"
    DAY="${BASH_REMATCH[3]}"
    echo "Year: $YEAR, Month: $MONTH, Day: $DAY"
fi
```

---

## Error Handling

```bash
# ── EXIT ON ERROR ──
set -e                              # Exit kalau command gagal
set -euo pipefail                   # Best practice combination:
# -e = exit on error
# -u = treat unset variables as error
# -o pipefail = exit kalau ada command di pipeline yang gagal

# ── TRAP (cleanup on exit) ──
cleanup() {
    echo "Cleaning up..."
    rm -f "$TEMP_FILE"
    docker stop my-container 2>/dev/null
    echo "Cleanup done."
}

trap cleanup EXIT                   # Run cleanup on any exit
trap cleanup ERR                    # Run cleanup on error
trap 'echo "Interrupted"; exit 1' INT TERM  # Handle Ctrl+C

# ── ERROR HANDLING FUNCTION ──
die() {
    echo "ERROR: $*" >&2
    exit 1
}

# Usage
[ -f "config.yml" ] || die "config.yml not found"
command1 || die "command1 failed"
command2 || die "command2 failed: $?"

# ── CHECK COMMAND SUCCESS ──
if ! command1; then
    echo "command1 failed with exit code $?"
    exit 1
fi

# ── RETRY PATTERN ──
retry() {
    local MAX_ATTEMPTS=$1
    local DELAY=$2
    shift 2
    local ATTEMPT=1

    while [ $ATTEMPT -le $MAX_ATTEMPTS ]; do
        echo "Attempt $ATTEMPT/$MAX_ATTEMPTS: $*"
        if "$@"; then
            return 0
        fi
        echo "Failed. Retrying in ${DELAY}s..."
        sleep $DELAY
        ((ATTEMPT++))
    done

    echo "All $MAX_ATTEMPTS attempts failed"
    return 1
}

# Usage
retry 3 5 curl -f http://api.example.com/health
retry 5 10 docker push myimage:latest

# ── TIMEOUT ──
timeout 30 curl http://slow-api.example.com    # Kill after 30s
timeout -s KILL 10 long-running-command        # Send KILL after 10s

# ── LOGGING ──
LOG_FILE="/var/log/my-script.log"

log() {
    local LEVEL="$1"
    shift
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [$LEVEL] $*" | tee -a "$LOG_FILE"
}

log INFO "Script started"
log WARN "Something unexpected"
log ERROR "Something failed"
```

---

## Process Management

```bash
# ── RUN IN BACKGROUND ──
long-running-command &              # Run in background
BG_PID=$!                           # Get PID of background process

# Wait for background process
wait $BG_PID
echo "Background process finished with exit code $?"

# ── NOHUP (survive logout) ──
nohup long-running-command > /dev/null 2>&1 &

# ── JOBS ──
jobs                                # List background jobs
fg %1                               # Bring job 1 to foreground
bg %1                               # Send job 1 to background
kill %1                             # Kill job 1

# ── PROCESS CONTROL ──
ps aux | grep nginx                 # Find process
pgrep -f "nginx"                    # Get PID by name
pkill -f "nginx"                    # Kill by name
kill -9 <PID>                       # Force kill

# ── NICE (priority) ──
nice -n 10 low-priority-command     # Lower priority (higher nice = lower priority)
renice -n -5 -p <PID>               # Change priority of running process

# ── PARALLEL EXECUTION ──
# Sequential (slow)
for host in host1 host2 host3; do
    ssh "$host" "uptime"
done

# Parallel (fast)
for host in host1 host2 host3; do
    ssh "$host" "uptime" &
done
wait                                # Wait for all background jobs

# Parallel with xargs
echo "host1 host2 host3" | xargs -P 3 -I {} ssh {} "uptime"

# ── PROCESS SUBSTITUTION ──
diff <(ls dir1) <(ls dir2)          # Compare directory listings
comm <(sort file1) <(sort file2)    # Compare sorted files
```

---

## Network Operations

```bash
# ── HTTP REQUESTS ──
# GET
curl -s https://api.example.com/users
curl -s -H "Authorization: Bearer $TOKEN" https://api.example.com/users

# POST
curl -s -X POST https://api.example.com/users \
    -H "Content-Type: application/json" \
    -d '{"name":"John","email":"john@example.com"}'

# PUT
curl -s -X PUT https://api.example.com/users/1 \
    -H "Content-Type: application/json" \
    -d '{"name":"Jane"}'

# DELETE
curl -s -X DELETE https://api.example.com/users/1

# Download file
curl -O https://example.com/file.tar.gz
curl -o custom-name.tar.gz https://example.com/file.tar.gz

# Check HTTP status
STATUS=$(curl -s -o /dev/null -w "%{http_code}" https://api.example.com/health)
if [ "$STATUS" -eq 200 ]; then
    echo "API is healthy"
fi

# ── CHECK PORT ──
nc -zv hostname 80                  # Check if port 80 is open
nc -zv -w 5 hostname 443            # With 5s timeout
ss -tlnp | grep :80                 # Check listening ports

# ── DNS ──
nslookup example.com
dig example.com
dig +short example.com              # Short output
host example.com

# ── NETWORK INFO ──
ip addr show                        # IP addresses
ip route show                       # Routing table
ss -tlnp                            # Listening connections
ss -tnp                             # Active connections
netstat -tlnp                       # Legacy alternative

# ── DOWNLOAD WITH RETRY ──
download_file() {
    local URL="$1"
    local OUTPUT="$2"
    local MAX_RETRIES=3

    for i in $(seq 1 $MAX_RETRIES); do
        echo "Download attempt $i/$MAX_RETRIES..."
        if curl -fSL --retry 3 --retry-delay 5 -o "$OUTPUT" "$URL"; then
            echo "Download successful"
            return 0
        fi
        sleep 5
    done

    echo "Download failed after $MAX_RETRIES attempts"
    return 1
}

download_file "https://example.com/file.tar.gz" "/tmp/file.tar.gz"
```

---

## Automation Scripts

### System Health Check

```bash
#!/bin/bash
# system-health.sh — Check system health

set -euo pipefail

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

log() { echo -e "${GREEN}[OK]${NC} $*"; }
warn() { echo -e "${YELLOW}[WARN]${NC} $*"; }
error() { echo -e "${RED}[ERROR]${NC} $*"; }

echo "=== System Health Check ==="
echo "Date: $(date)"
echo "Hostname: $(hostname)"
echo ""

# CPU
CPU_USAGE=$(top -bn1 | grep "Cpu(s)" | awk '{print $2}' | cut -d'%' -f1)
if (( $(echo "$CPU_USAGE > 80" | bc -l) )); then
    error "CPU usage: ${CPU_USAGE}%"
else
    log "CPU usage: ${CPU_USAGE}%"
fi

# Memory
MEM_TOTAL=$(free -m | awk 'NR==2 {print $2}')
MEM_USED=$(free -m | awk 'NR==2 {print $3}')
MEM_PCT=$((MEM_USED * 100 / MEM_TOTAL))
if [ $MEM_PCT -gt 85 ]; then
    error "Memory: ${MEM_USED}MB / ${MEM_TOTAL}MB (${MEM_PCT}%)"
else
    log "Memory: ${MEM_USED}MB / ${MEM_TOTAL}MB (${MEM_PCT}%)"
fi

# Disk
while IFS= read -r line; do
    USAGE=$(echo "$line" | awk '{print $5}' | tr -d '%')
    MOUNT=$(echo "$line" | awk '{print $6}')
    if [ "$USAGE" -gt 85 ]; then
        error "Disk $MOUNT: ${USAGE}%"
    else
        log "Disk $MOUNT: ${USAGE}%"
    fi
done < <(df -h --output=source,pcent,target -x tmpfs -x devtmpfs | tail -n +2)

# Load Average
LOAD=$(uptime | awk -F'load average:' '{print $2}' | awk -F',' '{print $1}' | xargs)
CORES=$(nproc)
LOAD_PCT=$(echo "$LOAD $CORES" | awk '{printf "%.0f", ($1/$2)*100}')
if [ "$LOAD_PCT" -gt 80 ]; then
    error "Load: $LOAD (${LOAD_PCT}% of $CORES cores)"
else
    log "Load: $LOAD (${LOAD_PCT}% of $CORES cores)"
fi

# Failed services
FAILED=$(systemctl --failed --no-legend | wc -l)
if [ "$FAILED" -gt 0 ]; then
    error "Failed services: $FAILED"
    systemctl --failed --no-legend
else
    log "All services running"
fi

# Zombie processes
ZOMBIES=$(ps aux | awk '$8 ~ /Z/ {print}' | wc -l)
if [ "$ZOMBIES" -gt 0 ]; then
    error "Zombie processes: $ZOMBIES"
else
    log "No zombie processes"
fi

echo ""
echo "=== Health Check Complete ==="
```

### Backup Script

```bash
#!/bin/bash
# backup.sh — Automated backup with rotation

set -euo pipefail

# Config
BACKUP_DIR="/backup"
DATE=$(date +%Y%m%d_%H%M%S)
RETENTION_DAYS=30
LOG_FILE="/var/log/backup.log"

# Sources
BACKUP_SOURCES=(
    "/etc"
    "/home"
    "/var/www"
    "/opt/apps"
)

# Database credentials
DB_HOST="localhost"
DB_USER="backup"
DB_PASS_FILE="/root/.db_password"

# Logging
log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "$LOG_FILE"
}

# Create backup directory
mkdir -p "$BACKUP_DIR/$DATE"

log "=== Backup started ==="

# Backup files
for SOURCE in "${BACKUP_SOURCES[@]}"; do
    if [ -d "$SOURCE" ]; then
        DEST="$BACKUP_DIR/$DATE$(dirname "$SOURCE")"
        mkdir -p "$DEST"
        tar czf "$DEST/$(basename "$SOURCE").tar.gz" "$SOURCE" 2>/dev/null && \
            log "Backed up: $SOURCE" || \
            log "WARN: Failed to backup $SOURCE"
    fi
done

# Backup databases
if [ -f "$DB_PASS_FILE" ]; then
    DB_PASS=$(cat "$DB_PASS_FILE")
    DATABASES=$(mysql -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASS" -e "SHOW DATABASES;" -s --skip-column-names 2>/dev/null | grep -v -E "^(information_schema|performance_schema|sys)$")

    for DB in $DATABASES; do
        mysqldump -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASS" \
            --single-transaction --routines --triggers "$DB" | \
            gzip > "$BACKUP_DIR/$DATE/db_${DB}.sql.gz" && \
            log "Backed up DB: $DB" || \
            log "WARN: Failed to backup DB: $DB"
    done
fi

# Create manifest
cat > "$BACKUP_DIR/$DATE/MANIFEST.txt" << EOF
Backup Date: $(date)
Hostname: $(hostname)
Sources: ${BACKUP_SOURCES[*]}
Databases: ${DATABASES:-none}
Size: $(du -sh "$BACKUP_DIR/$DATE" | awk '{print $1}')
EOF

# Compress final backup
cd "$BACKUP_DIR"
tar czf "${DATE}.tar.gz" "$DATE"
rm -rf "$DATE"

# Upload to S3 (optional)
if command -v aws &> /dev/null; then
    aws s3 cp "${DATE}.tar.gz" "s3://my-backup-bucket/$(hostname)/" && \
        log "Uploaded to S3" || \
        log "WARN: S3 upload failed"
fi

# Cleanup old backups
find "$BACKUP_DIR" -name "*.tar.gz" -mtime +$RETENTION_DAYS -delete
log "Cleaned up backups older than $RETENTION_DAYS days"

# Report
BACKUP_SIZE=$(du -sh "${DATE}.tar.gz" | awk '{print $1}')
log "Backup complete: ${DATE}.tar.gz ($BACKUP_SIZE)"
log "=== Backup finished ==="
```

### Docker Cleanup

```bash
#!/bin/bash
# docker-cleanup.sh — Clean up Docker resources

set -euo pipefail

log() { echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"; }

log "Starting Docker cleanup..."

# Remove stopped containers
STOPPED=$(docker ps -aq -f status=exited -f status=created 2>/dev/null | wc -l)
if [ "$STOPPED" -gt 0 ]; then
    docker container prune -f
    log "Removed $STOPPED stopped containers"
fi

# Remove dangling images
DANGLING=$(docker images -f "dangling=true" -q 2>/dev/null | wc -l)
if [ "$DANGLING" -gt 0 ]; then
    docker image prune -f
    log "Removed $DANGLING dangling images"
fi

# Remove unused images (not referenced by any container)
UNUSED=$(docker images -q 2>/dev/null | wc -l)
docker image prune -af --filter "until=168h" 2>/dev/null   # Older than 7 days
log "Cleaned up unused images"

# Remove unused volumes
docker volume prune -f 2>/dev/null
log "Cleaned up unused volumes"

# Remove unused networks
docker network prune -f 2>/dev/null
log "Cleaned up unused networks"

# System prune (comprehensive)
# docker system prune -af --volumes

# Show disk usage
log "Docker disk usage:"
docker system df

log "Docker cleanup complete"
```

### Log Rotation & Analysis

```bash
#!/bin/bash
# log-analyzer.sh — Analyze application logs

set -euo pipefail

LOG_FILE="${1:?Usage: $0 <log-file>}"
TOP_N=10

if [ ! -f "$LOG_FILE" ]; then
    echo "Error: $LOG_FILE not found"
    exit 1
fi

echo "=== Log Analysis: $LOG_FILE ==="
echo ""

# File info
echo "File size: $(du -h "$LOG_FILE" | awk '{print $1}')"
echo "Total lines: $(wc -l < "$LOG_FILE")"
echo "Date range:"
echo "  First: $(head -1 "$LOG_FILE" | awk '{print $1, $2, $3}')"
echo "  Last:  $(tail -1 "$LOG_FILE" | awk '{print $1, $2, $3}')"
echo ""

# Error count
echo "=== Error Summary ==="
echo "Total errors: $(grep -ci 'error\|ERROR\|Error' "$LOG_FILE")"
echo "Total warnings: $(grep -ci 'warn\|WARN\|Warning' "$LOG_FILE")"
echo ""

# Top error messages
echo "=== Top $TOP_N Error Messages ==="
grep -i 'error' "$LOG_FILE" | \
    sed 's/.*error[: ]*//i' | \
    sort | uniq -c | sort -rn | head -$TOP_N
echo ""

# HTTP status codes (for access logs)
echo "=== HTTP Status Codes ==="
awk '{print $9}' "$LOG_FILE" | \
    grep -E '^[0-9]{3}$' | \
    sort | uniq -c | sort -rn
echo ""

# Top IPs
echo "=== Top $TOP_N IPs ==="
awk '{print $1}' "$LOG_FILE" | \
    sort | uniq -c | sort -rn | head -$TOP_N
echo ""

# Top URLs
echo "=== Top $TOP_N URLs ==="
awk '{print $7}' "$LOG_FILE" | \
    sort | uniq -c | sort -rn | head -$TOP_N
echo ""

# Response time analysis (kolom terakhir biasanya response time)
echo "=== Response Time (ms) ==="
awk '{print $NF}' "$LOG_FILE" | grep -E '^[0-9.]+$' | \
    awk '{
        sum+=$1; count++;
        if($1>max) max=$1;
        if(min=="" || $1<min) min=$1
    } END {
        if(count>0) {
            printf "Min: %.2f ms\n", min;
            printf "Max: %.2f ms\n", max;
            printf "Avg: %.2f ms\n", sum/count;
            printf "Count: %d\n", count
        }
    }'
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────────┐
│                  BASH SCRIPTING BEST PRACTICES                    │
│                                                                   │
│  SAFETY                                                           │
│  ✅ Selalu pakai shebang (#!/bin/bash)                           │
│  ✅ set -euo pipefail di awal script                             │
│  ✅ Quote semua variable: "$VAR" bukan $VAR                      │
│  ✅ Gunakan [[ ]] untuk test, bukan [ ]                         │
│  ✅ Cek apakah command ada: command -v docker                    │
│                                                                   │
│  STRUCTURE                                                        │
│  ✅ Mulai dengan comment header (deskripsi, usage, author)       │
│  ✅ Pisahkan config di awal script (variables)                   │
│  ✅ Gunakan functions untuk reusable logic                       │
│  ✅ Set exit code yang meaningful (0=success, 1+=error)          │
│                                                                   │
│  ERROR HANDLING                                                   │
│  ✅ Cek exit code dari command penting                           │
│  ✅ Gunakan trap untuk cleanup                                   │
│  ✅ Log error ke stderr: echo "error" >&2                       │
│  ✅ Berikan pesan error yang helpful                             │
│                                                                   │
│  READABILITY                                                      │
│  ✅ Gunakan nama variable yang deskriptif                        │
│  ✅ Comment untuk logic yang kompleks                            │
│  ✅ Indentasi konsisten (4 spaces atau tab)                      │
│  ✅ Pisahkan section dengan blank lines                          │
│  ✅ Gunakan UPPER_CASE untuk constants                           │
│                                                                   │
│  PORTABILITY                                                      │
│  ✅ Gunakan #!/bin/bash (bukan #!/bin/sh)                       │
│  ✅ Hindari bash-specific features kalau butuh portability       │
│  ✅ Cek OS: uname, lsb_release                                   │
│  ✅ Gunakan command -v untuk cek apakah tool tersedia            │
│                                                                   │
│  TESTING                                                          │
│  ✅ Test script dengan bash -n (syntax check)                    │
│  ✅ Test dengan shellcheck (linter)                              │
│  ✅ Test di environment yang berbeda                             │
│                                                                   │
│  SECURITY                                                         │
│  ✅ Jangan hardcode passwords — gunakan environment variables   │
│  ✅ Set restrictive permissions: chmod 700                       │
│  ✅ Sanitize input dari user                                     │
│  ✅ Gunakan mktemp untuk temporary files                         │
│  ✅ Hindari eval dan command substitution dari untrusted input   │
└──────────────────────────────────────────────────────────────────┘
```

```bash
# ── SHELLCHECK (linter) ──
# Install
sudo apt install shellcheck          # Ubuntu
sudo dnf install ShellCheck          # RHEL/Fedora

# Run
shellcheck myscript.sh

# Ignore specific warnings
# shellcheck disable=SC2034
UNUSED_VAR="value"

# ── SYNTAX CHECK ──
bash -n myscript.sh                  # Check syntax tanpa execute

# ── DEBUG ──
bash -x myscript.sh                  # Print setiap command
```

---

## Referensi

- **Bash Reference Manual:** https://www.gnu.org/software/bash/manual
- **ShellCheck:** https://www.shellcheck.net
- **Bash Hackers Wiki:** https://wiki.bash-hackers.org
- **Google Shell Style Guide:** https://google.github.io/styleguide/shellguide.html
- **Advanced Bash-Scripting Guide:** https://tldp.org/LDP/abs/html
- **Bash Pitfalls:** https://mywiki.wooledge.org/BashPitfalls

---

*Dibuat: 2026-06-16*
