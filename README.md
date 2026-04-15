<!-- GitAds-Verify: TE38XATJM1EIY382XO8CHC4JNFD56RJE -->

# Linux One-Liners Every Developer Should Know (2026)

## GitAds Sponsored
[![Sponsored by GitAds](https://gitads.dev/v1/ad-serve?source=atryx/linux-one-liners@github)](https://gitads.dev/v1/ad-track?source=atryx/linux-one-liners@github)

> **Copy-paste Linux commands that solve real problems.** File operations, text processing, networking, disk management, processes, and grep/awk/sed tricks — one line, no fluff. Bookmark this.

[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Table of Contents

- [File Operations](#-file-operations)
- [Text Processing](#-text-processing)
- [grep Tricks](#-grep-tricks)
- [awk Essentials](#-awk-essentials)
- [sed Essentials](#-sed-essentials)
- [Networking](#-networking)
- [Disk & Storage](#-disk--storage)
- [Processes & System](#-processes--system)
- [Permissions & Users](#-permissions--users)
- [Archives & Compression](#-archives--compression)
- [Date & Time](#-date--time)
- [Misc Power Moves](#-misc-power-moves)

---

## 📁 File Operations

```bash
# Find files by name (recursive)
find . -name "*.log"

# Find files modified in the last 24 hours
find . -mtime -1

# Find files larger than 100MB
find . -size +100M

# Find and delete files older than 30 days
find /tmp -mtime +30 -delete

# Find empty directories
find . -type d -empty

# Count files in directory (recursive)
find . -type f | wc -l

# Copy directory structure without files
find . -type d -exec mkdir -p /dest/{} \;

# Find duplicate files by checksum
find . -type f -exec md5sum {} + | sort | uniq -d -w 32

# Rename all .txt to .md
for f in *.txt; do mv "$f" "${f%.txt}.md"; done

# Create a directory and cd into it
mkdir -p mydir && cd mydir

# List files sorted by size (largest first)
ls -lhS

# List only directories
ls -d */

# Show directory tree (2 levels deep)
tree -L 2

# Sync directories (like rsync)
rsync -avz --progress source/ dest/
```

---

## 📝 Text Processing

```bash
# Sort file and remove duplicates
sort file.txt | uniq

# Count occurrences of each line
sort file.txt | uniq -c | sort -rn

# Show only unique lines (no duplicates)
sort file.txt | uniq -u

# Get lines 10-20 of a file
sed -n '10,20p' file.txt

# Print first column of CSV
cut -d',' -f1 data.csv

# Print columns 1 and 3
cut -d',' -f1,3 data.csv

# Replace tabs with commas
tr '\t' ',' < file.tsv > file.csv

# Remove blank lines
grep -v '^$' file.txt

# Count words in a file
wc -w file.txt

# Count lines in a file
wc -l file.txt

# Show differences between two files
diff -u file1.txt file2.txt

# Show common lines between two files
comm -12 <(sort file1.txt) <(sort file2.txt)

# Reverse lines of a file
tac file.txt

# Shuffle lines randomly
shuf file.txt

# Print last 10 lines (and follow for new content)
tail -f logfile.log

# Print first 50 lines
head -n 50 file.txt

# Combine multiple files
cat file1.txt file2.txt > combined.txt

# Number all lines
nl file.txt
```

---

## 🔍 grep Tricks

```bash
# Search recursively in directory
grep -r "TODO" .

# Search recursively, show line numbers
grep -rn "TODO" .

# Case-insensitive search
grep -ri "error" /var/log/

# Show 3 lines before and after match
grep -B 3 -A 3 "error" logfile.log

# Count matches
grep -c "error" logfile.log

# List files containing a pattern
grep -rl "password" .

# List files NOT containing a pattern
grep -rL "test" src/

# Search for whole word only
grep -w "main" *.py

# Invert match (lines NOT matching)
grep -v "debug" logfile.log

# Multiple patterns (OR)
grep -E "error|warning|fatal" logfile.log

# Search compressed files
zgrep "error" logfile.log.gz

# Colorize output (always)
grep --color=always "pattern" file

# Count unique IP addresses in access log
grep -oP '\d+\.\d+\.\d+\.\d+' access.log | sort -u | wc -l
```

---

## 🧮 awk Essentials

```bash
# Print second column (space-separated)
awk '{print $2}' file.txt

# Print last column
awk '{print $NF}' file.txt

# Sum numbers in first column
awk '{sum += $1} END {print sum}' numbers.txt

# Average of first column
awk '{sum += $1; n++} END {print sum/n}' numbers.txt

# Print lines where column 3 > 100
awk '$3 > 100' data.txt

# Custom delimiter (CSV)
awk -F',' '{print $1, $3}' data.csv

# Print lines matching pattern
awk '/error/' logfile.log

# Print line count
awk 'END {print NR}' file.txt

# Remove duplicate lines (preserving order)
awk '!seen[$0]++' file.txt

# Print lines between two patterns
awk '/START/,/END/' file.txt

# Format output as table
awk '{printf "%-20s %10s\n", $1, $2}' data.txt

# Group by and count
awk '{count[$1]++} END {for (k in count) print k, count[k]}' access.log
```

---

## ✂️ sed Essentials

```bash
# Replace first occurrence per line
sed 's/old/new/' file.txt

# Replace ALL occurrences
sed 's/old/new/g' file.txt

# Replace in-place (edit file directly)
sed -i 's/old/new/g' file.txt

# Delete lines matching pattern
sed '/pattern/d' file.txt

# Delete blank lines
sed '/^$/d' file.txt

# Delete first 5 lines
sed '1,5d' file.txt

# Insert line before match
sed '/pattern/i\New line above' file.txt

# Insert line after match
sed '/pattern/a\New line below' file.txt

# Replace only on line 5
sed '5s/old/new/' file.txt

# Print only matching lines (like grep)
sed -n '/pattern/p' file.txt

# Multiple replacements
sed -e 's/foo/bar/g' -e 's/baz/qux/g' file.txt

# Remove trailing whitespace
sed 's/[[:space:]]*$//' file.txt

# Add prefix to every line
sed 's/^/PREFIX: /' file.txt
```

---

## 🌐 Networking

```bash
# Check if port is open
nc -zv hostname 443

# Show all listening ports
ss -tlnp

# Show all connections
ss -tunapl

# Download a file
curl -O https://example.com/file.zip

# Download with wget (resume support)
wget -c https://example.com/file.zip

# GET request with headers
curl -v https://api.example.com/data

# POST JSON
curl -X POST -H "Content-Type: application/json" -d '{"key":"value"}' https://api.example.com/data

# Check HTTP status code only
curl -o /dev/null -s -w "%{http_code}" https://example.com

# Show your public IP
curl ifconfig.me

# DNS lookup
dig example.com +short

# Reverse DNS
dig -x 8.8.8.8 +short

# Trace route
traceroute example.com

# Show network interfaces
ip addr show

# Test bandwidth between two hosts
iperf3 -c hostname

# Monitor network traffic on a port
tcpdump -i any port 8080
```

---

## 💾 Disk & Storage

```bash
# Disk usage (human-readable)
df -h

# Directory size
du -sh /path/to/dir

# Top 10 largest directories
du -h --max-depth=1 / | sort -rh | head -10

# Top 10 largest files
find / -type f -exec du -h {} + 2>/dev/null | sort -rh | head -10

# Find what's eating disk space
ncdu /

# Show inode usage
df -i

# Check disk I/O
iostat -x 1

# Mount a filesystem
mount /dev/sdb1 /mnt/data

# Show mounted filesystems
mount | column -t

# Create a swap file (1GB)
dd if=/dev/zero of=/swapfile bs=1M count=1024 && mkswap /swapfile && swapon /swapfile
```

---

## ⚙️ Processes & System

```bash
# Show all processes
ps aux

# Find a process by name
ps aux | grep nginx

# Kill process by name
pkill nginx

# Kill all processes matching name
killall node

# Top processes by CPU
ps aux --sort=-%cpu | head -20

# Top processes by memory
ps aux --sort=-%mem | head -20

# Interactive process viewer
htop

# Show process tree
pstree -p

# Run command in background
nohup ./script.sh &

# Show system uptime and load
uptime

# Show memory usage
free -h

# Show CPU info
lscpu

# Show kernel version
uname -r

# Watch a command every 2 seconds
watch -n 2 "docker ps"

# Run command with timeout
timeout 30 ./slow-command.sh

# Show open files by process
lsof -p $(pgrep nginx)

# Show files opened on a port
lsof -i :8080
```

---

## 🔐 Permissions & Users

```bash
# Change file permissions
chmod 755 script.sh

# Make executable
chmod +x script.sh

# Change owner
chown user:group file.txt

# Recursive ownership change
chown -R www-data:www-data /var/www/

# Show current user
whoami

# Switch user
su - username

# Run as root
sudo command

# Add user to a group
sudo usermod -aG docker $USER

# Show groups for current user
groups

# Find files with SUID bit set (security audit)
find / -perm -4000 -type f 2>/dev/null

# Find world-writable files (security audit)
find / -perm -o+w -type f 2>/dev/null
```

---

## 📦 Archives & Compression

```bash
# Create tar.gz
tar -czf archive.tar.gz directory/

# Extract tar.gz
tar -xzf archive.tar.gz

# Create tar.bz2 (better compression)
tar -cjf archive.tar.bz2 directory/

# Extract tar.bz2
tar -xjf archive.tar.bz2

# List contents without extracting
tar -tzf archive.tar.gz

# Extract single file
tar -xzf archive.tar.gz path/to/file

# Create zip
zip -r archive.zip directory/

# Extract zip
unzip archive.zip

# Compress a single file
gzip file.txt           # → file.txt.gz
zstd file.txt           # → file.txt.zst (faster)

# Decompress
gunzip file.txt.gz
zstd -d file.txt.zst
```

---

## 🕐 Date & Time

```bash
# Current date/time
date

# Custom format
date +"%Y-%m-%d %H:%M:%S"

# Unix timestamp
date +%s

# Convert timestamp to date
date -d @1713139200

# Yesterday's date
date -d "yesterday" +%Y-%m-%d

# Days until a date
echo $(( ($(date -d "2026-12-31" +%s) - $(date +%s)) / 86400 )) days

# Time a command
time ./script.sh

# Measure command duration precisely
/usr/bin/time -v ./command
```

---

## 🚀 Misc Power Moves

```bash
# Run last command as sudo
sudo !!

# Quick file server (current directory)
python3 -m http.server 8080

# Generate random password
openssl rand -base64 32

# Generate UUID
cat /proc/sys/kernel/random/uuid

# Watch log file with highlighting
tail -f /var/log/syslog | grep --color=always "error"

# Parallel execution (run command on each line)
cat servers.txt | xargs -P 4 -I{} ssh {} "uptime"

# Replace string in multiple files
find . -name "*.py" -exec sed -i 's/old/new/g' {} +

# Compare two directories
diff <(ls dir1/) <(ls dir2/)

# Create a quick backup
cp file.conf{,.bak}

# Show your most-used commands
history | awk '{print $2}' | sort | uniq -c | sort -rn | head -20

# Base64 encode/decode
echo -n "hello" | base64
echo "aGVsbG8=" | base64 -d

# JSON pretty print
cat data.json | python3 -m json.tool

# CSV to JSON
python3 -c "import csv,json,sys; print(json.dumps(list(csv.DictReader(open(sys.argv[1])))))" data.csv

# Run command on file change (requires inotify-tools)
inotifywait -m -e modify ./src | while read; do make test; done
```

---

## Related Cheat Sheets

- [Git Cheat Sheet](https://github.com/atryx/git-cheatsheet)
- [Docker Cheat Sheet](https://github.com/atryx/docker-cheatsheet)
- [SQL JOINs Cheat Sheet](https://github.com/atryx/sql-joins-cheatsheet)
- [Regex Cheat Sheet](https://github.com/atryx/regex-cheatsheet)
- [Prompt Engineering Cheat Sheet](https://github.com/atryx/prompt-engineering-cheatsheet)
- [Awesome Dev Errors](https://github.com/atryx/awesome-dev-errors)

---

## Contributing

Know a one-liner that should be here? See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)

---

> **Last updated:** April 2026 | Bash / Zsh compatible
