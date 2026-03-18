# Advanced Dockerfile Techniques

## Beyond the Basics

You already know the basic Dockerfile instructions. Now let's learn techniques that make your images **smaller, faster, more secure, and production-ready**.

---

## Layer Caching — Build Faster

Docker caches each layer. If a layer hasn't changed, Docker reuses it from cache. The trick is to **order your instructions from least-changing to most-changing**.

### Bad Example (Slow Builds)

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY . .                  # Copy EVERYTHING (including source code)
RUN npm install           # Reinstalls ALL dependencies on every code change
CMD ["node", "server.js"]
```

Every time you change a single line of code, `COPY . .` invalidates the cache, and `npm install` runs again from scratch.

### Good Example (Fast Builds)

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package.json package-lock.json ./   # Copy dependency files first
RUN npm ci                               # Install dependencies (cached if package.json unchanged)
COPY . .                                 # Copy source code last
CMD ["node", "server.js"]
```

Now, changing source code only re-runs `COPY . .` — the `npm ci` layer is reused from cache.

**Rule:** Put things that change **less often** at the **top** of your Dockerfile.

---

## Reducing Image Size

### Technique 1: Use Small Base Images

```dockerfile
# Full image: ~900MB
FROM node:18

# Slim image: ~200MB
FROM node:18-slim

# Alpine image: ~130MB
FROM node:18-alpine
```

### Technique 2: Combine RUN Commands

Each `RUN` creates a layer. Even if you delete a file in a later `RUN`, the file still exists in a previous layer.

```dockerfile
# BAD: 3 layers, deleted files still in layer 1
RUN apt-get update
RUN apt-get install -y curl wget
RUN rm -rf /var/lib/apt/lists/*

# GOOD: 1 layer, everything in one step
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl wget && \
    rm -rf /var/lib/apt/lists/*
```

### Technique 3: Use --no-install-recommends

```dockerfile
# Installs unnecessary recommended packages
RUN apt-get install -y python3

# Only installs what's strictly needed
RUN apt-get install -y --no-install-recommends python3
```

### Technique 4: Clean Up in the Same Layer

```dockerfile
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        build-essential \
        gcc && \
    make && \
    apt-get purge -y build-essential gcc && \
    apt-get autoremove -y && \
    rm -rf /var/lib/apt/lists/*
```

### Technique 5: Use .dockerignore

```
node_modules
.git
.env
*.md
test/
coverage/
.vscode/
```

---

## ENTRYPOINT + CMD Pattern

Use `ENTRYPOINT` for the command and `CMD` for default arguments.

```dockerfile
ENTRYPOINT ["python"]
CMD ["app.py"]
```

```bash
docker run my-app              # Runs: python app.py
docker run my-app test.py      # Runs: python test.py
docker run my-app -c "print(1)"  # Runs: python -c "print(1)"
```

### Shell Script as Entrypoint

Often used for initialization logic before starting the main app:

```dockerfile
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
CMD ["start"]
```

**entrypoint.sh:**
```bash
#!/bin/sh
set -e

# Run database migrations
python manage.py migrate

# Execute the CMD
exec "$@"
```

The `exec "$@"` line replaces the shell process with whatever CMD is, so signals (like SIGTERM for graceful shutdown) reach your app properly.

---

## Non-Root User

Running as root inside a container is a security risk. Always create and use a non-root user.

### For Debian/Ubuntu-Based Images

```dockerfile
FROM node:18-slim

# Create a non-root user
RUN groupadd -r appuser && useradd -r -g appuser appuser

WORKDIR /app
COPY --chown=appuser:appuser . .
RUN npm ci

# Switch to non-root user
USER appuser

CMD ["node", "server.js"]
```

### For Alpine-Based Images

```dockerfile
FROM node:18-alpine

# Create a non-root user
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

WORKDIR /app
COPY --chown=appuser:appgroup . .
RUN npm ci

USER appuser

CMD ["node", "server.js"]
```

---

## HEALTHCHECK Instruction

Tell Docker how to check if your container is healthy:

```dockerfile
FROM nginx:alpine

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget --quiet --tries=1 --spider http://localhost:80/ || exit 1
```

| Parameter | Meaning |
|-----------|---------|
| `--interval` | How often to check (default: 30s) |
| `--timeout` | How long to wait for a response (default: 30s) |
| `--start-period` | Grace period for startup (default: 0s) |
| `--retries` | How many failures before "unhealthy" (default: 3) |

```bash
# Check health status
docker ps   # Shows "healthy" or "unhealthy" in STATUS column
docker inspect --format='{{.State.Health.Status}}' my-container
```

---

## ARG for Dynamic Builds

Use `ARG` to make your Dockerfile flexible:

```dockerfile
# Accept version as a build argument
ARG NODE_VERSION=18
FROM node:${NODE_VERSION}-alpine

# Accept app version
ARG APP_VERSION=1.0.0
ENV APP_VERSION=${APP_VERSION}

LABEL version=${APP_VERSION}

WORKDIR /app
COPY . .
RUN npm ci
CMD ["node", "server.js"]
```

```bash
# Build with defaults
docker build -t my-app .

# Build with custom args
docker build --build-arg NODE_VERSION=20 --build-arg APP_VERSION=2.0.0 -t my-app .
```

---

## ONBUILD — Instructions for Child Images

`ONBUILD` registers instructions that run when someone uses your image as a base:

```dockerfile
# base-node/Dockerfile
FROM node:18-alpine
WORKDIR /app
ONBUILD COPY package.json .
ONBUILD RUN npm ci
ONBUILD COPY . .
CMD ["node", "server.js"]
```

Now, any Dockerfile that uses `FROM base-node` automatically gets the COPY and RUN steps:

```dockerfile
# child/Dockerfile — very simple!
FROM base-node
EXPOSE 3000
```

---

## SHELL Instruction

Change the default shell used by `RUN` commands:

```dockerfile
# Default shell on Linux is ["/bin/sh", "-c"]
# Switch to bash for more features
SHELL ["/bin/bash", "-c"]

RUN echo "Now using bash" && \
    [[ -f /etc/os-release ]] && cat /etc/os-release
```

---

## Conditional Logic in Dockerfiles

Dockerfiles don't support if/else, but you can use shell logic in `RUN`:

```dockerfile
ARG ENVIRONMENT=production

RUN if [ "$ENVIRONMENT" = "development" ]; then \
        npm install; \
    else \
        npm ci --only=production; \
    fi
```

---

## Working with Signals (Graceful Shutdown)

Make sure your app receives signals properly for graceful shutdown:

```dockerfile
# BAD: Shell form wraps in /bin/sh — your app doesn't get signals
CMD npm start

# GOOD: Exec form — your app receives signals directly
CMD ["npm", "start"]

# ALSO GOOD: Use tini for proper signal handling
RUN apk add --no-cache tini
ENTRYPOINT ["/sbin/tini", "--"]
CMD ["node", "server.js"]
```

---

## Complete Production Dockerfile Example

```dockerfile
# ---- Build Stage ----
FROM node:18-alpine AS builder

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build

# ---- Production Stage ----
FROM node:18-alpine

# Security: run as non-root
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# Install tini for proper signal handling
RUN apk add --no-cache tini

WORKDIR /app

# Copy only production dependencies
COPY package.json package-lock.json ./
RUN npm ci --only=production && npm cache clean --force

# Copy built files from builder stage
COPY --from=builder /app/dist ./dist

# Set ownership
RUN chown -R appuser:appgroup /app

USER appuser

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget --quiet --tries=1 --spider http://localhost:3000/health || exit 1

ENTRYPOINT ["/sbin/tini", "--"]
CMD ["node", "dist/server.js"]
```

---

## Dockerfile Linting

Use **hadolint** to find issues in your Dockerfile:

```bash
# Run hadolint using Docker
docker run --rm -i hadolint/hadolint < Dockerfile
```

Common recommendations:
- Pin specific versions in `apt-get install`
- Always use `COPY` instead of `ADD`
- Don't use `latest` tag
- Clean up apt cache in the same RUN layer

---

## Summary of Best Practices

| Practice | Why |
|----------|-----|
| Order layers by change frequency | Better cache utilization |
| Use small base images (alpine/slim) | Smaller image size |
| Combine RUN commands | Fewer layers, smaller size |
| Use .dockerignore | Faster builds, smaller images |
| Run as non-root user | Security |
| Use exec form for CMD | Proper signal handling |
| Add HEALTHCHECK | Container health monitoring |
| Use specific image tags | Reproducible builds |
| Clean up in same layer | Don't leave artifacts |

---

**Next:** [Multi-Stage Builds →](11-multi-stage-builds.md)
