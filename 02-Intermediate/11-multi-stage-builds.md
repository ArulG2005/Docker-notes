# Multi-Stage Builds

## The Problem

When building applications, you often need tools that are only required during the **build process** but not at **runtime**:

- **Compilers** (Go, Java, C++) — needed to compile code, not to run it
- **Build tools** (npm, webpack, maven) — needed to bundle code, not to serve it
- **Development dependencies** — test frameworks, linters, etc.

If you include all these in your final image, it becomes **huge and insecure** (more tools = more attack surface).

---

## What is a Multi-Stage Build?

A multi-stage build uses **multiple `FROM` statements** in a single Dockerfile. Each `FROM` starts a new "stage." You can copy files from one stage to another, leaving behind everything you don't need.

```
Stage 1 (Builder):        Stage 2 (Final):
┌──────────────────┐     ┌──────────────────┐
│ Build tools      │     │ Minimal runtime  │
│ Source code      │     │ Compiled app     │ ← copied from Stage 1
│ Dependencies     │     │                  │
│ Compiled output  │────▶│                  │
│                  │     │                  │
│ Size: ~1 GB      │     │ Size: ~50 MB     │
└──────────────────┘     └──────────────────┘
     (discarded)              (final image)
```

---

## Basic Multi-Stage Build

### Without Multi-Stage (Big Image)

```dockerfile
FROM node:18
WORKDIR /app
COPY . .
RUN npm install
RUN npm run build
# Final image has: node, npm, devDependencies, source code, built files
# Size: ~1 GB
CMD ["node", "dist/server.js"]
```

### With Multi-Stage (Small Image)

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
COPY package.json package-lock.json ./
RUN npm ci --only=production
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/server.js"]
```

`COPY --from=builder` copies files from the `builder` stage. The final image only contains the alpine base, production dependencies, and the compiled output.

---

## Real-World Examples

### Go Application

Go compiles to a single binary — the final image can be incredibly small.

```dockerfile
# Stage 1: Compile
FROM golang:1.21-alpine AS builder

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /app/server .

# Stage 2: Run (using scratch — empty image!)
FROM scratch
COPY --from=builder /app/server /server
EXPOSE 8080
ENTRYPOINT ["/server"]
```

Result: Your final image is just the binary — often under **10 MB**.

### Java/Spring Boot Application

```dockerfile
# Stage 1: Build with Maven
FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn package -DskipTests

# Stage 2: Run with JRE only
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

### Python Application

```dockerfile
# Stage 1: Build wheels
FROM python:3.11-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip wheel --no-cache-dir --wheel-dir /wheels -r requirements.txt

# Stage 2: Install wheels in clean image
FROM python:3.11-slim
WORKDIR /app
COPY --from=builder /wheels /wheels
RUN pip install --no-cache-dir /wheels/* && rm -rf /wheels
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

### React Frontend + Nginx

```dockerfile
# Stage 1: Build React app
FROM node:18-alpine AS builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Serve with Nginx
FROM nginx:alpine
COPY --from=builder /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Final image: Just Nginx + your static files. ~30MB.

---

## Named Stages

Name your stages with `AS` for clarity:

```dockerfile
FROM node:18 AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

FROM node:18 AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM node:18-alpine AS runner
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=deps /app/node_modules ./node_modules
CMD ["node", "dist/server.js"]
```

---

## Building a Specific Stage

You can build just one stage — useful for testing/development:

```dockerfile
FROM node:18 AS builder
WORKDIR /app
COPY . .
RUN npm ci
RUN npm run build
RUN npm test              # Run tests in the builder stage

FROM node:18-alpine AS production
WORKDIR /app
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/server.js"]
```

```bash
# Build and stop at the builder stage (includes tests)
docker build --target builder -t my-app-test .

# Build the final production image
docker build --target production -t my-app .

# Build without specifying target — builds the LAST stage
docker build -t my-app .
```

---

## Copying from External Images

You can copy files from any image — not just stages in the same Dockerfile:

```dockerfile
FROM alpine

# Copy nginx binary from the official nginx image
COPY --from=nginx:alpine /usr/sbin/nginx /usr/sbin/nginx

# Copy a config tool from another image
COPY --from=hashicorp/consul:latest /bin/consul /usr/local/bin/consul
```

---

## Development vs Production Stages

A common pattern is having separate stages for development and production:

```dockerfile
# Base stage with shared setup
FROM node:18-alpine AS base
WORKDIR /app
COPY package.json package-lock.json ./

# Development stage
FROM base AS development
RUN npm install                    # Include devDependencies
COPY . .
CMD ["npm", "run", "dev"]

# Production build stage
FROM base AS builder
RUN npm ci
COPY . .
RUN npm run build

# Production run stage
FROM node:18-alpine AS production
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
CMD ["node", "dist/server.js"]
```

```bash
# For development
docker build --target development -t my-app:dev .
docker run -v $(pwd)/src:/app/src my-app:dev

# For production
docker build --target production -t my-app:prod .
docker run my-app:prod
```

---

## Size Comparison

Here's a real comparison for a Node.js app:

| Build Method | Image Size |
|-------------|-----------|
| Single stage (node:18) | ~1.1 GB |
| Single stage (node:18-alpine) | ~400 MB |
| Multi-stage (alpine final) | ~150 MB |

For a Go app:

| Build Method | Image Size |
|-------------|-----------|
| Single stage (golang:1.21) | ~800 MB |
| Multi-stage (alpine final) | ~15 MB |
| Multi-stage (scratch final) | ~7 MB |

---

## Practical Exercise

Create a multi-stage build for a simple Go app.

**main.go:**
```go
package main

import (
    "fmt"
    "net/http"
)

func main() {
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintf(w, "Hello from multi-stage Docker!")
    })
    fmt.Println("Server starting on :8080")
    http.ListenAndServe(":8080", nil)
}
```

**go.mod:**
```
module hello-docker
go 1.21
```

**Dockerfile:**
```dockerfile
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY go.mod .
COPY main.go .
RUN go build -o server .

FROM scratch
COPY --from=builder /app/server /server
EXPOSE 8080
ENTRYPOINT ["/server"]
```

```bash
# Build
docker build -t hello-multi .

# Check size
docker images hello-multi
# Should be around 7MB!

# Run
docker run -d -p 8080:8080 hello-multi
curl http://localhost:8080
```

---

## Summary

| Concept | Explanation |
|---------|-------------|
| Multi-stage build | Multiple `FROM` statements in one Dockerfile |
| `AS <name>` | Name a stage for referencing |
| `COPY --from=<stage>` | Copy files from another stage |
| `--target <stage>` | Build only up to a specific stage |
| `FROM scratch` | Empty base image (for compiled binaries) |

**Key benefits:**
- Dramatically smaller images
- Build tools not in final image (more secure)
- Single Dockerfile for build and run
- Different stages for dev/test/prod

---

**Next:** [Docker Registry & Docker Hub →](12-docker-registry.md)
