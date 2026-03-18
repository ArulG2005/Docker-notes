# Dockerfile Cheatsheet

## Basic Structure

```dockerfile
FROM <base-image>:<tag>
WORKDIR /app
COPY . .
RUN <build-command>
EXPOSE <port>
CMD ["executable", "arg1"]
```

## All Instructions

```dockerfile
# ---- Base Image (required, must be first) ----
FROM node:18-alpine
FROM python:3.11-slim AS builder
FROM scratch                          # Empty image

# ---- Working Directory ----
WORKDIR /app                          # Set working dir (creates if not exists)

# ---- Copy Files ----
COPY package.json .                   # Copy single file
COPY . .                              # Copy everything
COPY --chown=user:group . .           # Copy with ownership
COPY --from=builder /app/dist ./dist  # Copy from another stage

# ---- Add Files (use COPY instead when possible) ----
ADD archive.tar.gz /app/              # Auto-extracts tar files
ADD https://example.com/file /app/    # Download from URL

# ---- Run Commands (during build) ----
RUN npm install
RUN apt-get update && \
    apt-get install -y curl && \
    rm -rf /var/lib/apt/lists/*       # Chain + cleanup

# ---- Default Command (runtime) ----
CMD ["node", "server.js"]             # Exec form (preferred)
CMD node server.js                    # Shell form

# ---- Entrypoint (fixed command) ----
ENTRYPOINT ["python"]
CMD ["app.py"]                        # Default args for entrypoint

# ---- Environment Variables ----
ENV NODE_ENV=production
ENV PORT=3000

# ---- Build Arguments ----
ARG VERSION=1.0
ARG NODE_VERSION=18

# ---- Expose Ports (documentation) ----
EXPOSE 3000
EXPOSE 3000 8080

# ---- User ----
RUN addgroup -S app && adduser -S app -G app
USER app

# ---- Health Check ----
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget --spider -q http://localhost:3000/health || exit 1

# ---- Labels (metadata) ----
LABEL maintainer="you@example.com"
LABEL version="1.0"

# ---- Volume ----
VOLUME /data

# ---- Shell ----
SHELL ["/bin/bash", "-c"]

# ---- Stop Signal ----
STOPSIGNAL SIGTERM

# ---- Onbuild (for base images) ----
ONBUILD COPY . .
ONBUILD RUN npm install
```

## Multi-Stage Build

```dockerfile
# Stage 1: Build
FROM node:18 AS builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production
FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/server.js"]
```

## Common Patterns

### Node.js

```dockerfile
FROM node:18-alpine
RUN addgroup -S app && adduser -S app -G app
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --only=production
COPY . .
USER app
EXPOSE 3000
CMD ["node", "server.js"]
```

### Python

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
```

### Go

```dockerfile
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o server .

FROM scratch
COPY --from=builder /app/server /server
EXPOSE 8080
ENTRYPOINT ["/server"]
```

### Static Site (Nginx)

```dockerfile
FROM node:18-alpine AS builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

## .dockerignore

```
node_modules
.git
.gitignore
.env
*.md
test/
coverage/
.vscode/
.DS_Store
docker-compose*.yml
Dockerfile
```

## Build Commands

```bash
docker build -t my-app .                       # Build
docker build -t my-app:1.0 .                   # With tag
docker build --no-cache -t my-app .            # No cache
docker build --target builder -t my-app .      # Specific stage
docker build --build-arg VERSION=2.0 -t my-app . # With build arg
docker build -f Dockerfile.prod -t my-app .    # Custom Dockerfile
```

## Best Practices

1. Pin specific base image versions
2. Copy dependency files first, then install, then copy code
3. Combine RUN commands with `&&`
4. Use `COPY` not `ADD`
5. Clean up in the same `RUN` layer
6. Use `.dockerignore`
7. Use non-root `USER`
8. Use exec form for `CMD` (for signal handling)
9. Use multi-stage builds for smaller images
10. Use `alpine` or `slim` base images
