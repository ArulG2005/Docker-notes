# Performance Optimization

## Why Optimize?

A poorly optimized Docker setup leads to:
- Slow image builds (wasting developer time)
- Large images (slow to push/pull/deploy)
- High memory/CPU usage at runtime
- Slow application startup

This guide covers practical techniques to optimize every stage.

---

## 1. Optimize Image Size

### Choose the Right Base Image

```
node:18          → ~900 MB
node:18-slim     → ~200 MB
node:18-alpine   → ~130 MB
distroless       → ~30-50 MB
scratch          → ~0 MB (Go/Rust binaries only)
```

### Multi-Stage Builds

The single most effective technique for reducing image size. See [Multi-Stage Builds](11-multi-stage-builds.md) for details.

```dockerfile
FROM node:18 AS builder
WORKDIR /app
COPY . .
RUN npm ci && npm run build

FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
CMD ["node", "dist/server.js"]
```

### Remove Unnecessary Files

```dockerfile
RUN apt-get update && \
    apt-get install -y --no-install-recommends gcc && \
    pip install --no-cache-dir -r requirements.txt && \
    apt-get purge -y gcc && \
    apt-get autoremove -y && \
    rm -rf /var/lib/apt/lists/* /tmp/* /root/.cache
```

### Use .dockerignore

```
node_modules
.git
.env
test/
coverage/
docs/
*.md
.vscode/
.DS_Store
```

This reduces build context and prevents unnecessary files in the image.

---

## 2. Optimize Build Speed

### Layer Caching

Order instructions from **least-changing** to **most-changing**:

```dockerfile
# GOOD: Dependencies change rarely, code changes often
FROM node:18-alpine
WORKDIR /app
COPY package.json package-lock.json ./    # Rarely changes
RUN npm ci                                 # Cached most of the time
COPY . .                                   # Changes frequently
RUN npm run build
```

### Parallel Stage Execution with BuildKit

BuildKit can build independent stages in parallel:

```dockerfile
FROM node:18-alpine AS frontend-builder
WORKDIR /frontend
COPY frontend/package.json ./
RUN npm ci
COPY frontend/ .
RUN npm run build

FROM python:3.11-slim AS backend-builder
WORKDIR /backend
COPY backend/requirements.txt ./
RUN pip install -r requirements.txt
COPY backend/ .

FROM nginx:alpine
COPY --from=frontend-builder /frontend/dist /usr/share/nginx/html
COPY --from=backend-builder /backend /app
```

```bash
# Enable BuildKit
DOCKER_BUILDKIT=1 docker build -t my-app .
```

### Use Cache Mounts

Cache package manager downloads between builds:

```dockerfile
# Cache npm downloads
RUN --mount=type=cache,target=/root/.npm \
    npm ci

# Cache pip downloads
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt

# Cache apt downloads
RUN --mount=type=cache,target=/var/cache/apt \
    apt-get update && apt-get install -y curl
```

### Use BuildKit

BuildKit is Docker's modern builder with better caching, parallel builds, and more features:

```bash
# Enable globally
export DOCKER_BUILDKIT=1

# Or per-build
DOCKER_BUILDKIT=1 docker build .
```

---

## 3. Optimize Runtime Performance

### Use --init for Proper Process Management

```bash
docker run --init my-app
```

This adds a tiny init process (tini) that properly handles signals and reaps zombie processes.

### Tune Memory Settings

```bash
# Set JVM memory for Java apps
docker run -e JAVA_OPTS="-Xmx512m -Xms256m" my-java-app

# Node.js: set max old space size
docker run -e NODE_OPTIONS="--max-old-space-size=512" my-node-app
```

### Resource Limits

Always set limits to prevent one container from starving others:

```yaml
services:
  web:
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
        reservations:
          cpus: "0.25"
          memory: 128M
```

### Database Performance

```yaml
services:
  db:
    image: postgres:15
    deploy:
      resources:
        limits:
          memory: 2G
    volumes:
      - pgdata:/var/lib/postgresql/data
    # Tune PostgreSQL for the container
    command: >
      postgres
      -c shared_buffers=512MB
      -c effective_cache_size=1GB
      -c work_mem=16MB
      -c max_connections=100
```

---

## 4. Optimize Networking

### Use Host Networking When Possible (Linux)

```bash
# Bypasses Docker's network layer — best performance
docker run --network host my-app
```

### DNS Caching

Docker's built-in DNS can be slow. Add DNS caching:

```yaml
services:
  web:
    dns:
      - 8.8.8.8
      - 8.8.4.4
```

---

## 5. Optimize Volumes

### Use Named Volumes Over Bind Mounts

Named volumes perform better than bind mounts, especially on macOS and Windows:

```yaml
# Better performance
volumes:
  - app-data:/app/data

# Slower on Mac/Windows
volumes:
  - ./data:/app/data
```

### For Development on macOS/Windows

Bind mounts are slow on Mac/Windows. Use targeted sync:

```yaml
services:
  web:
    volumes:
      - ./src:/app/src          # Only sync source code
      # Don't sync node_modules — keep them in a volume
      - node_modules:/app/node_modules

volumes:
  node_modules:
```

---

## 6. Optimize Docker Compose Startup

### Parallel Service Startup

Compose starts independent services in parallel by default. Use `depends_on` only when truly needed.

### Health Check Based Dependencies

```yaml
services:
  db:
    image: postgres:15
    healthcheck:
      test: ["CMD-SHELL", "pg_isready"]
      interval: 5s
      retries: 5

  web:
    build: .
    depends_on:
      db:
        condition: service_healthy
```

---

## 7. Monitor and Profile

### Identify Bottlenecks

```bash
# Real-time stats
docker stats

# Detailed container inspection
docker inspect my-container

# Check what's using disk
docker system df -v
```

### Benchmark Image Size

```bash
# Compare image sizes
docker images --format "table {{.Repository}}:{{.Tag}}\t{{.Size}}" | sort -k2 -h

# See which layers are biggest
docker history my-app --format "table {{.Size}}\t{{.CreatedBy}}" --no-trunc
```

### Dive — Analyze Image Layers

```bash
# Dive shows layer-by-layer breakdown and wasted space
docker run --rm -it \
  -v /var/run/docker.sock:/var/run/docker.sock \
  wagoodman/dive my-app:latest
```

---

## 8. Cleanup and Maintenance

```bash
# Remove everything unused
docker system prune -a --volumes

# Scheduled cleanup (add to cron)
docker image prune -a --filter "until=168h"   # Remove images older than 7 days
docker container prune --filter "until=24h"    # Remove stopped containers older than 1 day
```

---

## Quick Wins Checklist

| Technique | Impact | Effort |
|-----------|--------|--------|
| Use alpine/slim base images | High | Low |
| Multi-stage builds | High | Medium |
| Layer caching (order Dockerfile correctly) | High | Low |
| .dockerignore | Medium | Low |
| BuildKit | Medium | Low |
| Resource limits | Medium | Low |
| Named volumes (not bind mounts) | Medium | Low |
| Clean up unused resources | Medium | Low |
| Cache mounts for package managers | Medium | Low |
| Combine RUN commands | Low-Medium | Low |

---

## Summary

| Area | Key Optimization |
|------|-----------------|
| Image size | Alpine base + multi-stage builds + .dockerignore |
| Build speed | Layer caching + BuildKit + cache mounts |
| Runtime | Resource limits + --init + tuned settings |
| Networking | Host network (Linux) + DNS config |
| Storage | Named volumes + targeted bind mounts |
| Maintenance | Regular pruning + image scanning |

---

**Next:** [Docker in Production →](21-docker-in-production.md)
