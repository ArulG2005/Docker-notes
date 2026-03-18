# Resource Management & Limits

## Why Limit Resources?

By default, a container can use **all available** CPU and memory on the host. This is dangerous because:

- One container can consume all memory and crash other containers (or the host).
- A memory leak in one service can bring down your entire system.
- Without limits, resource usage is unpredictable.

Setting limits ensures **fair sharing** and **stability**.

---

## Memory Limits

### Setting Memory Limits

```bash
# Limit to 512 MB of RAM
docker run -d --memory=512m nginx

# Limit to 1 GB
docker run -d --memory=1g nginx

# Memory + swap limit
docker run -d --memory=512m --memory-swap=1g nginx
# (container gets 512MB RAM + 512MB swap = 1GB total)

# Disable swap
docker run -d --memory=512m --memory-swap=512m nginx
```

### In docker-compose.yml

```yaml
services:
  web:
    image: nginx
    deploy:
      resources:
        limits:
          memory: 512M
        reservations:
          memory: 256M
```

- **limits** — Maximum the container can use.
- **reservations** — Minimum guaranteed to the container.

### What Happens When Limit Is Exceeded?

When a container tries to use more memory than its limit:
1. The kernel's OOM (Out of Memory) killer terminates the container.
2. The container exits with code **137**.
3. If a restart policy is set, Docker restarts it.

```bash
# Check if a container was OOM killed
docker inspect -f '{{.State.OOMKilled}}' my-container
```

---

## CPU Limits

### Setting CPU Limits

```bash
# Limit to 1.5 CPU cores
docker run -d --cpus=1.5 nginx

# Limit to 50% of one CPU core
docker run -d --cpus=0.5 nginx

# Set CPU shares (relative weight, default is 1024)
docker run -d --cpu-shares=512 nginx
# This container gets HALF the CPU time compared to a default container

# Pin to specific CPU cores
docker run -d --cpuset-cpus="0,1" nginx
# Only runs on CPU cores 0 and 1
```

### In docker-compose.yml

```yaml
services:
  web:
    image: nginx
    deploy:
      resources:
        limits:
          cpus: "1.5"
          memory: 512M
        reservations:
          cpus: "0.5"
          memory: 256M
```

### CPU Shares vs CPU Limit

| Setting | Format | Meaning |
|---------|--------|---------|
| `--cpus` | 0.5, 1, 2.5 | Absolute limit (max cores) |
| `--cpu-shares` | 512, 1024, 2048 | Relative weight (only matters under contention) |

**CPU shares** only kick in when there's competition for CPU. If the system is idle, even a container with low shares can use all available CPU.

**CPU limit (--cpus)** is a hard cap. The container can never exceed it, even if the system is idle.

---

## Monitoring Resource Usage

### Real-Time Stats

```bash
# All containers
docker stats

# Specific containers
docker stats web db cache

# One-time snapshot
docker stats --no-stream

# Custom format
docker stats --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.MemPerc}}"
```

Output:
```
NAME    CPU %     MEM USAGE / LIMIT     MEM %
web     0.50%     32MiB / 512MiB        6.25%
db      2.50%     256MiB / 1GiB         25.00%
cache   0.10%     8MiB / 256MiB         3.13%
```

### Check Configured Limits

```bash
# See memory limit
docker inspect -f '{{.HostConfig.Memory}}' my-container
# Output in bytes (536870912 = 512MB)

# See CPU limit
docker inspect -f '{{.HostConfig.NanoCpus}}' my-container
# Output in nano-CPUs (1500000000 = 1.5 CPUs)
```

---

## Updating Limits on Running Containers

```bash
# Update memory limit
docker update --memory=1g --memory-swap=2g web

# Update CPU limit
docker update --cpus=2 web

# Update restart policy at the same time
docker update --memory=512m --cpus=1 --restart=unless-stopped web
```

---

## Disk/IO Limits

### Block IO Weight

```bash
# Set IO priority (100-1000, default 500)
docker run -d --blkio-weight=300 my-app
```

### Read/Write Rate Limits

```bash
# Limit read rate to 1MB/s
docker run -d --device-read-bps=/dev/sda:1mb my-app

# Limit write rate to 5MB/s
docker run -d --device-write-bps=/dev/sda:5mb my-app
```

---

## Checking Disk Usage

```bash
# Overall Docker disk usage
docker system df

# Output:
# TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
# Images          15        5         5.2GB     3.1GB (59%)
# Containers      8         3         150MB     100MB (66%)
# Local Volumes   10        4         2.5GB     1.2GB (48%)
# Build Cache     50        0         1.8GB     1.8GB

# Detailed breakdown
docker system df -v

# Clean up unused resources
docker system prune          # Remove unused containers, networks, images
docker system prune -a       # Also remove unused images
docker system prune -a --volumes  # Also remove unused volumes
```

---

## Resource Limits in Production

### Example: Node.js Web Application

```yaml
services:
  web:
    image: my-node-app
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
        reservations:
          cpus: "0.25"
          memory: 128M
    restart: unless-stopped
```

### Example: PostgreSQL Database

```yaml
services:
  db:
    image: postgres:15
    deploy:
      resources:
        limits:
          cpus: "2.0"
          memory: 2G
        reservations:
          cpus: "1.0"
          memory: 1G
    volumes:
      - pgdata:/var/lib/postgresql/data
```

### Example: Redis Cache

```yaml
services:
  cache:
    image: redis:7-alpine
    deploy:
      resources:
        limits:
          cpus: "0.5"
          memory: 256M
    command: redis-server --maxmemory 200mb --maxmemory-policy allkeys-lru
```

---

## PID Limits

Limit the number of processes a container can create (prevents fork bombs):

```bash
docker run -d --pids-limit=100 my-app
```

---

## Practical Exercise

```bash
# 1. Run a container with memory limit
docker run -d --name limited --memory=128m --cpus=0.5 nginx:alpine

# 2. Check its stats
docker stats limited --no-stream

# 3. Check its configured limits
docker inspect -f 'Memory: {{.HostConfig.Memory}}, CPU: {{.HostConfig.NanoCpus}}' limited

# 4. Update the limits live
docker update --memory=256m --cpus=1 limited

# 5. Verify the update
docker inspect -f 'Memory: {{.HostConfig.Memory}}, CPU: {{.HostConfig.NanoCpus}}' limited

# 6. Check overall Docker disk usage
docker system df

# 7. Clean up
docker rm -f limited
```

---

## Summary

| Resource | Flag | Example |
|----------|------|---------|
| Memory limit | `--memory` | `--memory=512m` |
| Memory + swap | `--memory-swap` | `--memory-swap=1g` |
| CPU cores | `--cpus` | `--cpus=1.5` |
| CPU shares | `--cpu-shares` | `--cpu-shares=512` |
| Pin to CPU | `--cpuset-cpus` | `--cpuset-cpus="0,1"` |
| Process limit | `--pids-limit` | `--pids-limit=100` |

| Command | Purpose |
|---------|---------|
| `docker stats` | Real-time resource monitoring |
| `docker system df` | Disk usage overview |
| `docker update` | Update limits on running container |
| `docker system prune` | Clean up unused resources |

---

**Next:** [Docker Swarm →](../03-Advanced/17-docker-swarm.md)
