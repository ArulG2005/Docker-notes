# Docker Security Best Practices

## Why Docker Security Matters

Containers share the host kernel. A misconfigured container can expose the host system, leak data, or become an entry point for attackers. Security isn't optional — it's part of running Docker in production.

---

## 1. Don't Run as Root

By default, containers run as **root**. This is dangerous.

```dockerfile
# BAD: Running as root (default)
FROM node:18-alpine
WORKDIR /app
COPY . .
CMD ["node", "server.js"]

# GOOD: Create and use a non-root user
FROM node:18-alpine
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
WORKDIR /app
COPY --chown=appuser:appgroup . .
USER appuser
CMD ["node", "server.js"]
```

```bash
# Verify who's running inside the container
docker exec my-container whoami
# Should NOT say "root"
```

---

## 2. Use Minimal Base Images

Fewer packages = fewer vulnerabilities.

```dockerfile
# BAD: Full OS with many packages (attack surface)
FROM ubuntu:22.04

# BETTER: Slim variant
FROM python:3.11-slim

# BEST: Alpine (very small, ~5MB)
FROM python:3.11-alpine

# ULTRA-MINIMAL: Distroless (no shell, no package manager)
FROM gcr.io/distroless/nodejs18-debian12
```

| Base Image | Size | Packages | Attack Surface |
|-----------|------|----------|----------------|
| ubuntu:22.04 | ~78MB | Many | High |
| python:3.11-slim | ~150MB | Moderate | Medium |
| python:3.11-alpine | ~50MB | Minimal | Low |
| distroless | ~30MB | App runtime only | Very Low |

---

## 3. Scan Images for Vulnerabilities

```bash
# Docker Scout (built into Docker Desktop)
docker scout cves my-app:latest
docker scout quickview my-app:latest

# Trivy (popular open-source scanner)
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image my-app:latest

# Grype (another scanner)
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  anchore/grype my-app:latest
```

Scan your images regularly, especially before deploying to production.

---

## 4. Keep Images Updated

Outdated base images have known vulnerabilities.

```dockerfile
# Pin specific versions (reproducible builds)
FROM node:18.19-alpine3.19

# Regularly rebuild with the latest patches
```

```bash
# Check when an image was last updated
docker inspect -f '{{.Created}}' my-app:latest
```

---

## 5. Use Read-Only Root Filesystem

Prevent containers from writing to the filesystem:

```bash
docker run --read-only \
  --tmpfs /tmp \
  --tmpfs /var/run \
  my-app
```

```yaml
# docker-compose.yml
services:
  web:
    image: my-app
    read_only: true
    tmpfs:
      - /tmp
      - /var/run
```

The app can only write to explicitly mounted volumes or tmpfs. This prevents attackers from writing malicious files.

---

## 6. Drop Unnecessary Linux Capabilities

By default, Docker gives containers several Linux capabilities. Drop all and add only what's needed.

```bash
# Drop all capabilities, add only what's needed
docker run --cap-drop=ALL --cap-add=NET_BIND_SERVICE my-app
```

```yaml
# docker-compose.yml
services:
  web:
    image: my-app
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE    # Only if the app binds to port < 1024
```

### Common Capabilities

| Capability | Meaning | Usually Needed? |
|-----------|---------|-----------------|
| NET_BIND_SERVICE | Bind to ports below 1024 | Sometimes |
| CHOWN | Change file ownership | Rarely |
| SYS_ADMIN | Full admin access | Never in production |
| NET_RAW | Raw network access | Rarely |

---

## 7. Use Docker Secrets (Not Environment Variables)

Environment variables are visible in `docker inspect` and process listings.

```bash
# BAD: Password visible in inspect/logs
docker run -e DB_PASSWORD=supersecret my-app

# GOOD: Use Docker secrets
echo "supersecret" | docker secret create db_pass -
docker service create --secret db_pass my-app
# Secret available at /run/secrets/db_pass inside the container
```

For Compose (non-Swarm):

```yaml
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_pass
    secrets:
      - db_pass

secrets:
  db_pass:
    file: ./secrets/db_password.txt
```

---

## 8. Limit Resources

Prevent one container from taking down the entire host.

```yaml
services:
  web:
    image: my-app
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
        reservations:
          memory: 256M
    pids_limit: 100    # Prevent fork bombs
```

---

## 9. Use Docker Content Trust

Docker Content Trust ensures you pull **signed images** only.

```bash
# Enable content trust
export DOCKER_CONTENT_TRUST=1

# Now docker pull/push will verify image signatures
docker pull nginx   # Only pulls if properly signed
```

---

## 10. Secure the Docker Daemon

### Don't Expose the Docker Socket

```bash
# DANGEROUS: Exposing Docker socket to a container gives it full control of the host
docker run -v /var/run/docker.sock:/var/run/docker.sock my-app
```

If you must share the socket (e.g., for monitoring), use read-only access or a socket proxy.

### Don't Expose Docker API Over Network Without TLS

```bash
# BAD: Unencrypted Docker API on the network
dockerd -H tcp://0.0.0.0:2375

# GOOD: Use TLS
dockerd --tlsverify \
  --tlscacert=ca.pem \
  --tlscert=server-cert.pem \
  --tlskey=server-key.pem \
  -H tcp://0.0.0.0:2376
```

---

## 11. Use .dockerignore

Prevent sensitive files from being included in the image:

```
.env
.git
.ssh
*.pem
*.key
credentials.json
secrets/
```

---

## 12. Don't Store Secrets in Layers

```dockerfile
# BAD: Secret is permanently stored in a layer
COPY credentials.json /app/
RUN setup-app --config /app/credentials.json
RUN rm /app/credentials.json   # Still visible in previous layer!

# GOOD: Use BuildKit secrets
RUN --mount=type=secret,id=creds \
    setup-app --config /run/secrets/creds
```

```bash
docker build --secret id=creds,src=./credentials.json -t my-app .
```

---

## 13. Network Security

```yaml
services:
  frontend:
    networks:
      - frontend-net    # Only frontend network

  api:
    networks:
      - frontend-net    # Can talk to frontend
      - backend-net     # Can talk to database

  db:
    networks:
      - backend-net     # Only backend network
    # Frontend CANNOT reach the database directly

networks:
  frontend-net:
  backend-net:
```

---

## 14. Security Scanning in CI/CD

Add image scanning to your build pipeline:

```yaml
# GitHub Actions example
jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build image
        run: docker build -t my-app .
      - name: Scan for vulnerabilities
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: my-app
          severity: HIGH,CRITICAL
          exit-code: 1    # Fail the build if vulnerabilities found
```

---

## Security Checklist

```
[ ] Use non-root user in containers
[ ] Use minimal base images (alpine/distroless)
[ ] Scan images for vulnerabilities regularly
[ ] Pin image versions in Dockerfiles
[ ] Use .dockerignore to exclude sensitive files
[ ] Use read-only filesystem where possible
[ ] Drop all capabilities, add only needed ones
[ ] Use secrets instead of environment variables for sensitive data
[ ] Set resource limits (memory, CPU, PIDs)
[ ] Isolate networks (frontend/backend separation)
[ ] Don't expose Docker socket to containers
[ ] Enable Docker Content Trust for image signing
[ ] Don't store secrets in image layers
[ ] Regularly update and rebuild images
[ ] Scan in CI/CD pipelines
```

---

## Summary

| Practice | Impact | Difficulty |
|----------|--------|------------|
| Non-root user | High | Easy |
| Minimal base image | High | Easy |
| Image scanning | High | Easy |
| Read-only filesystem | Medium | Medium |
| Drop capabilities | Medium | Easy |
| Docker secrets | High | Medium |
| Resource limits | Medium | Easy |
| Network isolation | Medium | Easy |
| Content trust | Medium | Medium |

---

**Next:** [Docker in CI/CD Pipelines →](19-docker-ci-cd.md)
