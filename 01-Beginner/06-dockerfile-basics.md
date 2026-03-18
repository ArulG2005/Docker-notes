# Writing Your First Dockerfile

## What is a Dockerfile?

A Dockerfile is a **text file with instructions** that tells Docker how to build an image. Think of it as a recipe — each line is a step.

The file is always named `Dockerfile` (no extension, capital D).

---

## Basic Dockerfile Structure

```dockerfile
# Every Dockerfile starts with a base image
FROM node:18-alpine

# Set the working directory inside the container
WORKDIR /app

# Copy files from your machine into the container
COPY package.json .

# Run a command (install dependencies)
RUN npm install

# Copy the rest of your code
COPY . .

# Tell Docker which port the app uses
EXPOSE 3000

# The command to run when the container starts
CMD ["node", "server.js"]
```

---

## Dockerfile Instructions Explained

### FROM — The Base Image

Every Dockerfile **must** start with `FROM`. It sets the base image to build on top of.

```dockerfile
# Use an official Node.js image
FROM node:18-alpine

# Use an official Python image
FROM python:3.11-slim

# Use a minimal Linux image
FROM alpine:3.18

# Use Ubuntu
FROM ubuntu:22.04

# Start from scratch (empty image — advanced usage)
FROM scratch
```

> **Tip:** Use `alpine` or `slim` variants for smaller images.

### WORKDIR — Set the Working Directory

```dockerfile
# All following commands will run inside /app
WORKDIR /app
```

This is like running `cd /app`. If the directory doesn't exist, Docker creates it. All subsequent `COPY`, `RUN`, and `CMD` instructions happen inside this directory.

### COPY — Copy Files Into the Image

```dockerfile
# Copy a single file
COPY package.json .

# Copy a single file to a specific location
COPY config.json /app/config/

# Copy everything from current directory
COPY . .

# Copy multiple specific files
COPY package.json package-lock.json ./
```

The `.` at the end means "current WORKDIR in the container."

### ADD — Copy Files (with Extra Features)

```dockerfile
# ADD can also extract tar files automatically
ADD archive.tar.gz /app/

# ADD can download from URLs (not recommended)
ADD https://example.com/file.txt /app/
```

> **Best Practice:** Use `COPY` instead of `ADD` unless you specifically need tar extraction. `COPY` is simpler and more transparent.

### RUN — Execute Commands During Build

```dockerfile
# Install dependencies
RUN npm install

# Install system packages
RUN apt-get update && apt-get install -y curl

# Create a directory
RUN mkdir -p /app/logs

# Chain multiple commands (reduces layers)
RUN apt-get update && \
    apt-get install -y curl wget && \
    rm -rf /var/lib/apt/lists/*
```

Each `RUN` creates a new layer in the image. Combine related commands with `&&` to reduce layers.

### CMD — Default Command When Container Starts

```dockerfile
# Exec form (preferred)
CMD ["node", "server.js"]

# Shell form
CMD node server.js

# For Python
CMD ["python", "app.py"]

# For a web server
CMD ["nginx", "-g", "daemon off;"]
```

Key points about CMD:
- There can be only **one** CMD in a Dockerfile (the last one wins).
- CMD can be **overridden** when running the container:
  ```bash
  docker run my-app echo "hello"  # Overrides CMD
  ```

### ENTRYPOINT — Fixed Command

```dockerfile
ENTRYPOINT ["python", "app.py"]
```

ENTRYPOINT is similar to CMD but **cannot be easily overridden**. Arguments passed to `docker run` are **appended** to ENTRYPOINT.

```dockerfile
ENTRYPOINT ["python"]
CMD ["app.py"]
```

```bash
docker run my-app              # Runs: python app.py
docker run my-app test.py      # Runs: python test.py
```

### EXPOSE — Document the Port

```dockerfile
# Tell Docker (and humans) that this app uses port 3000
EXPOSE 3000

# Multiple ports
EXPOSE 3000 8080
```

> **Important:** EXPOSE does NOT actually publish the port. It's just documentation. You still need `-p` when running the container.

### ENV — Set Environment Variables

```dockerfile
# Set a single variable
ENV NODE_ENV=production

# Set multiple variables
ENV APP_PORT=3000
ENV DB_HOST=localhost
```

These variables are available inside the container at runtime.

### ARG — Build-Time Variables

```dockerfile
# Define a build argument
ARG NODE_VERSION=18

# Use it
FROM node:${NODE_VERSION}-alpine

ARG APP_VERSION=1.0
RUN echo "Building version ${APP_VERSION}"
```

```bash
# Override at build time
docker build --build-arg NODE_VERSION=20 -t my-app .
```

**Difference between ARG and ENV:**
- `ARG` — Only available during **build time** (not in the running container)
- `ENV` — Available during **build and runtime**

### USER — Set the User

```dockerfile
# Create a non-root user and switch to it
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
```

> **Best Practice:** Don't run containers as root. Create and use a non-root user.

### LABEL — Add Metadata

```dockerfile
LABEL maintainer="you@example.com"
LABEL version="1.0"
LABEL description="My awesome app"
```

---

## Building an Image from a Dockerfile

```bash
# Build an image (run this in the same directory as Dockerfile)
docker build -t my-app .

# Build with a specific tag/version
docker build -t my-app:1.0 .

# Build from a different directory
docker build -t my-app -f /path/to/Dockerfile .

# Build with no cache (fresh build)
docker build --no-cache -t my-app .
```

The `.` at the end is the **build context** — it tells Docker which directory to use for `COPY` commands.

---

## .dockerignore File

Just like `.gitignore`, this file tells Docker which files to **exclude** from the build context.

Create a file named `.dockerignore` in the same directory:

```
node_modules
npm-debug.log
.git
.gitignore
.env
Dockerfile
docker-compose.yml
README.md
.DS_Store
*.md
```

This makes builds **faster** and keeps your images **smaller**.

---

## Complete Real-World Examples

### Example 1: Node.js Application

```dockerfile
FROM node:18-alpine

WORKDIR /app

# Copy dependency files first (for better caching)
COPY package.json package-lock.json ./

# Install dependencies
RUN npm ci --only=production

# Copy source code
COPY . .

EXPOSE 3000

# Create non-root user
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

CMD ["node", "server.js"]
```

### Example 2: Python Flask Application

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

### Example 3: Static Website with Nginx

```dockerfile
FROM nginx:alpine

COPY ./html /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

---

## Build and Run Walkthrough

Let's create a simple app and containerize it.

**1. Create a project folder:**
```bash
mkdir my-docker-app && cd my-docker-app
```

**2. Create a simple app** (`server.js`):
```javascript
const http = require('http');

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('Hello from Docker!\n');
});

server.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

**3. Create a Dockerfile:**
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY server.js .
EXPOSE 3000
CMD ["node", "server.js"]
```

**4. Build the image:**
```bash
docker build -t hello-docker .
```

**5. Run it:**
```bash
docker run -d -p 3000:3000 --name hello hello-docker
```

**6. Test it:**
```bash
curl http://localhost:3000
# Output: Hello from Docker!
```

**7. Clean up:**
```bash
docker rm -f hello
docker rmi hello-docker
```

---

## Dockerfile Best Practices Checklist

1. Use **specific image tags** (`node:18-alpine`, not `node:latest`).
2. Use **`.dockerignore`** to exclude unnecessary files.
3. **Copy dependency files first**, then install, then copy source code (for layer caching).
4. **Combine RUN commands** with `&&` to reduce layers.
5. Use **`COPY` instead of `ADD`** unless you need tar extraction.
6. **Don't run as root** — create and use a non-root user.
7. Use **slim/alpine** base images when possible.
8. **Clean up** after installing packages (`rm -rf /var/lib/apt/lists/*`).

---

## Summary

| Instruction | Purpose |
|-------------|---------|
| `FROM` | Set the base image |
| `WORKDIR` | Set working directory |
| `COPY` | Copy files into image |
| `RUN` | Execute build commands |
| `CMD` | Default runtime command |
| `ENTRYPOINT` | Fixed runtime command |
| `EXPOSE` | Document the port |
| `ENV` | Set environment variables |
| `ARG` | Build-time variables |
| `USER` | Set the user |
| `LABEL` | Add metadata |

---

**Next:** [Docker Volumes →](07-docker-volumes.md)
