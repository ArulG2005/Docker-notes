# Docker Images

## What is a Docker Image?

A Docker image is a **read-only template** that contains everything needed to run an application:
- Operating system files (usually a minimal Linux)
- Your application code
- Libraries and dependencies
- Configuration files
- Instructions on how to start the app

Think of it like a **snapshot** or a **recipe**. You never run an image directly — you create **containers** from it.

---

## Where Do Images Come From?

Images can come from two places:

1. **Docker Hub** (or other registries) — Download images that others have created.
2. **Build your own** — Write a Dockerfile and build a custom image.

---

## Pulling Images from Docker Hub

Docker Hub is the default public registry. It has thousands of ready-to-use images.

### Pull an Image

```bash
# Download the latest nginx image
docker pull nginx

# Download a specific version (tag)
docker pull nginx:1.25

# Download a lightweight version
docker pull nginx:alpine

# Pull a Python image
docker pull python:3.11

# Pull an Ubuntu image
docker pull ubuntu:22.04
```

### What Happens During Pull?

```
$ docker pull nginx
Using default tag: latest
latest: Pulling from library/nginx
a2abf6c4d29d: Pull complete    ← Layer 1
a9edb18cadd1: Pull complete    ← Layer 2
589b7251471a: Pull complete    ← Layer 3
...
Digest: sha256:abc123...
Status: Downloaded newer image for nginx:latest
```

Images are made of **layers**. Each layer represents a change (add files, install software, etc.). Docker downloads layers individually, and if a layer already exists locally, it skips it. This makes downloads fast.

---

## Listing Images on Your Machine

```bash
# List all downloaded images
docker images

# Same command (alternative)
docker image ls
```

Output:
```
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
nginx        latest    605c77e624dd   2 weeks ago    141MB
python       3.11      a2fb4f8e8c9a   3 days ago     1.01GB
ubuntu       22.04     58db3edaf2be   1 week ago     77.8MB
```

**Column explanations:**
- `REPOSITORY` — Name of the image
- `TAG` — Version label (default is `latest`)
- `IMAGE ID` — Unique identifier (short hash)
- `SIZE` — How much disk space the image uses

---

## Understanding Image Tags

Tags are **version labels** for images. They help you pick exactly what you need.

```bash
# "latest" tag (default, not always the newest!)
docker pull nginx:latest

# Specific version
docker pull nginx:1.25.3

# Alpine-based (very small, ~5MB base)
docker pull nginx:alpine

# Slim version (smaller than default, bigger than alpine)
docker pull python:3.11-slim

# Based on a specific OS
docker pull python:3.11-bookworm
```

### Common Tag Patterns

| Tag | Meaning |
|-----|---------|
| `latest` | Default tag, usually the most recent stable release |
| `1.25` or `3.11` | Specific version number |
| `alpine` | Built on Alpine Linux (very small image) |
| `slim` | Stripped-down version (smaller size) |
| `bookworm`, `bullseye` | Based on a specific Debian release |

> **Best Practice:** Never use `latest` in production. Always pin a specific version like `nginx:1.25.3`. The `latest` tag can change without warning.

---

## Inspecting an Image

```bash
# See detailed information about an image
docker image inspect nginx

# See the layers/history of an image
docker history nginx
```

The `inspect` command shows:
- Image ID and creation date
- Environment variables
- Default command that runs
- Exposed ports
- Layer information

The `history` command shows what each layer does:
```bash
$ docker history nginx
IMAGE          CREATED      CREATED BY                                      SIZE
605c77e624dd   2 weeks ago  CMD ["nginx" "-g" "daemon off;"]                0B
<missing>      2 weeks ago  EXPOSE map[80/tcp:{}]                           0B
<missing>      2 weeks ago  COPY file:xxx in /etc/nginx/nginx.conf          1.21kB
...
```

---

## Removing Images

```bash
# Remove a specific image
docker rmi nginx

# Remove by image ID
docker rmi 605c77e624dd

# Remove multiple images
docker rmi nginx python:3.11 ubuntu:22.04

# Remove all unused images (images not used by any container)
docker image prune

# Remove ALL images (be careful!)
docker image prune -a
```

> **Note:** You cannot remove an image that is being used by a running or stopped container. You must remove the container first.

---

## Image Layers — Why They Matter

Docker images are built in **layers**. Each instruction in a Dockerfile creates a new layer.

```
┌─────────────────────────┐
│  Layer 4: COPY app code │  ← Your code
├─────────────────────────┤
│  Layer 3: RUN npm install│  ← Dependencies
├─────────────────────────┤
│  Layer 2: WORKDIR /app  │  ← Working directory
├─────────────────────────┤
│  Layer 1: node:18-alpine│  ← Base image
└─────────────────────────┘
```

### Why Layers Are Important

1. **Caching** — If a layer hasn't changed, Docker reuses it from cache. This makes builds fast.
2. **Sharing** — Multiple images can share base layers, saving disk space.
3. **Efficiency** — Only changed layers need to be re-downloaded or rebuilt.

---

## Searching for Images

```bash
# Search Docker Hub from the command line
docker search nginx

# Search with filters
docker search --filter=stars=100 nginx
```

Output:
```
NAME               DESCRIPTION                    STARS   OFFICIAL
nginx              Official build of Nginx        18000   [OK]
jwilder/nginx...   Automated Nginx reverse proxy  2100
...
```

> **Tip:** Always prefer **official images** (marked with `[OK]`). They are maintained by Docker and the software vendors.

---

## Saving and Loading Images

You can save images as files and share them without Docker Hub.

```bash
# Save an image to a tar file
docker save nginx -o nginx-image.tar

# Load an image from a tar file
docker load -i nginx-image.tar
```

This is useful when:
- You don't have internet access on the target machine
- You want to share images through USB or file transfer
- Security policies prevent pulling from Docker Hub

---

## Practical Exercise

Try these commands in order:

```bash
# 1. Pull a few images
docker pull nginx:alpine
docker pull python:3.11-slim
docker pull redis:7

# 2. List your images
docker images

# 3. Check the size difference
# nginx:alpine  → ~40MB
# python:3.11-slim → ~150MB

# 4. Inspect an image
docker image inspect nginx:alpine

# 5. View image history
docker history python:3.11-slim

# 6. Clean up
docker rmi redis:7
docker images
```

---

## Summary

| Command | What It Does |
|---------|-------------|
| `docker pull <image>` | Download an image |
| `docker images` | List all local images |
| `docker image inspect <image>` | Show image details |
| `docker history <image>` | Show image layers |
| `docker rmi <image>` | Delete an image |
| `docker image prune` | Remove unused images |
| `docker search <term>` | Search Docker Hub |
| `docker save / docker load` | Export/import images as files |

---

**Next:** [Docker Containers →](04-docker-containers.md)
