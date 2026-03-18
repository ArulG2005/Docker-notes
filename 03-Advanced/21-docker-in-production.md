# Docker in Production

## Production is Different

Running Docker in development is easy. Running it in production requires careful attention to reliability, security, performance, and maintainability. This guide covers what you need.

---

## 1. Image Best Practices for Production

### Pin Exact Versions

```dockerfile
# BAD: These can change without warning
FROM node:latest
FROM nginx:alpine

# GOOD: Pin specific versions
FROM node:18.19.0-alpine3.19
FROM nginx:1.25.3-alpine3.18
```

### Use Multi-Stage Builds

```dockerfile
FROM node:18-alpine AS builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:18.19.0-alpine3.19
RUN addgroup -S app && adduser -S app -G app
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY package.json package-lock.json ./
RUN npm ci --only=production && npm cache clean --force
USER app
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget --quiet --tries=1 --spider http://localhost:3000/health || exit 1
CMD ["node", "dist/server.js"]
```

### Scan Before Deploying

```bash
# Never deploy unscanned images
docker scout cves my-app:1.0
```

---

## 2. Logging Strategy

### Log to stdout/stderr

Applications inside containers should write logs to **stdout and stderr**, not to files. Docker captures these automatically.

```javascript
// Node.js: console.log goes to stdout
console.log('Server started on port 3000');
console.error('Database connection failed');
```

```python
# Python: use logging module
import logging
logging.basicConfig(stream=sys.stdout, level=logging.INFO)
```

### Configure Log Drivers

```bash
# Default logging driver (json-file)
docker run -d \
  --log-driver=json-file \
  --log-opt max-size=10m \
  --log-opt max-file=5 \
  my-app
```

**Always set log rotation** to prevent disks from filling up:

```json
// /etc/docker/daemon.json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "5"
  }
}
```

### Centralized Logging

Send logs to a centralized system:

```yaml
services:
  web:
    image: my-app
    logging:
      driver: "fluentd"
      options:
        fluentd-address: "localhost:24224"
        tag: "app.web"
```

Popular stacks:
- **ELK** (Elasticsearch + Logstash + Kibana)
- **EFK** (Elasticsearch + Fluentd + Kibana)
- **Loki + Grafana**

---

## 3. Restart Policies and Self-Healing

```yaml
services:
  web:
    image: my-app
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "--spider", "-q", "http://localhost:3000/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    deploy:
      resources:
        limits:
          memory: 512M
          cpus: "1.0"
```

---

## 4. Reverse Proxy (Nginx)

In production, you almost always put a reverse proxy in front of your app.

```yaml
# docker-compose.yml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./certs:/etc/nginx/certs:ro
    depends_on:
      - web
    restart: unless-stopped

  web:
    image: my-app
    # No ports exposed to host — only nginx can reach it
    restart: unless-stopped
```

**nginx.conf:**
```nginx
upstream app {
    server web:3000;
}

server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## 5. SSL/TLS with Let's Encrypt

Use Traefik or Nginx + Certbot for automatic HTTPS:

### Traefik (Automatic SSL)

```yaml
services:
  traefik:
    image: traefik:v2.11
    command:
      - "--providers.docker=true"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"
      - "--certificatesresolvers.myresolver.acme.email=you@example.com"
      - "--certificatesresolvers.myresolver.acme.storage=/letsencrypt/acme.json"
      - "--certificatesresolvers.myresolver.acme.httpchallenge.entrypoint=web"
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - letsencrypt:/letsencrypt

  web:
    image: my-app
    labels:
      - "traefik.http.routers.web.rule=Host(`example.com`)"
      - "traefik.http.routers.web.tls.certresolver=myresolver"

volumes:
  letsencrypt:
```

---

## 6. Database in Production

### Always Use Volumes

```yaml
services:
  db:
    image: postgres:15-alpine
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_pass
    secrets:
      - db_pass
    deploy:
      resources:
        limits:
          memory: 2G
    restart: unless-stopped

volumes:
  pgdata:

secrets:
  db_pass:
    file: ./secrets/db_password.txt
```

### Backup Strategy

```bash
# Automated backup script
#!/bin/bash
BACKUP_DIR=/backups
DATE=$(date +%Y%m%d_%H%M%S)

docker exec db pg_dump -U postgres myapp | gzip > $BACKUP_DIR/db_$DATE.sql.gz

# Keep only last 7 days
find $BACKUP_DIR -name "db_*.sql.gz" -mtime +7 -delete
```

Add this to a cron job:
```bash
0 2 * * * /path/to/backup.sh    # Run daily at 2 AM
```

---

## 7. Zero-Downtime Deployments

### Using Docker Compose

```bash
# Pull new image
docker compose pull web

# Recreate only the web service
docker compose up -d --no-deps web
```

### Using Docker Swarm

```bash
docker service update \
  --image my-app:new-version \
  --update-parallelism 1 \
  --update-delay 10s \
  --update-failure-action rollback \
  web
```

---

## 8. Monitoring

### Basic Monitoring with cAdvisor + Prometheus + Grafana

```yaml
services:
  cadvisor:
    image: gcr.io/cadvisor/cadvisor
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    ports:
      - "8081:8080"

  prometheus:
    image: prom/prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana

volumes:
  grafana-data:
```

---

## 9. Production docker-compose.yml Template

```yaml
services:
  web:
    image: myuser/my-app:1.2.3         # Pinned version
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
    env_file:
      - .env.production
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "--spider", "-q", "http://localhost:3000/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "5"
    networks:
      - frontend

  db:
    image: postgres:15.4-alpine
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_pass
    secrets:
      - db_pass
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      retries: 5
    deploy:
      resources:
        limits:
          memory: 2G
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "5"
    networks:
      - backend

networks:
  frontend:
  backend:

volumes:
  pgdata:

secrets:
  db_pass:
    file: ./secrets/db_password.txt
```

---

## Production Checklist

```
[ ] Images pinned to exact versions
[ ] Multi-stage builds for small, clean images
[ ] Non-root user in containers
[ ] Health checks on all services
[ ] Restart policy set (unless-stopped)
[ ] Resource limits configured
[ ] Log rotation configured
[ ] Volumes for persistent data
[ ] Database backups automated
[ ] Secrets management (not plain env vars)
[ ] Reverse proxy with SSL/TLS
[ ] Network isolation (frontend/backend)
[ ] Image vulnerability scanning
[ ] Monitoring and alerting
[ ] Zero-downtime deployment strategy
```

---

**Next:** [Docker with Kubernetes (Overview) →](22-docker-and-kubernetes.md)
