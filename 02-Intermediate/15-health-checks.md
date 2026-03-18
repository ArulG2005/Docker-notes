# Health Checks & Restart Policies

## Why Health Checks?

A container can be "running" but the application inside might be **broken** — a web server that returns 500 errors, a database that can't accept connections, or an API stuck in a loop.

Docker health checks let you define **how to verify that your app is actually working**, not just that the process hasn't crashed.

---

## Defining Health Checks

### In Dockerfile

```dockerfile
FROM nginx:alpine

HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD wget --quiet --tries=1 --spider http://localhost/ || exit 1
```

### With docker run

```bash
docker run -d \
  --name web \
  --health-cmd="wget --quiet --tries=1 --spider http://localhost/ || exit 1" \
  --health-interval=30s \
  --health-timeout=3s \
  --health-retries=3 \
  --health-start-period=10s \
  nginx
```

### In docker-compose.yml

```yaml
services:
  web:
    image: nginx
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost/"]
      interval: 30s
      timeout: 3s
      retries: 3
      start_period: 10s
```

---

## Health Check Parameters

| Parameter | Default | Meaning |
|-----------|---------|---------|
| `--interval` | 30s | How often to run the check |
| `--timeout` | 30s | How long to wait for a response |
| `--start-period` | 0s | Grace period for container startup |
| `--retries` | 3 | How many failures before "unhealthy" |

### How It Works

```
Container starts
     │
     ├── Start period (grace period, failures don't count)
     │
     ├── Check every <interval>
     │     ├── Success → healthy
     │     └── Failure → increment failure count
     │           └── After <retries> failures → unhealthy
     │
     └── Each check must respond within <timeout>
```

---

## Health Check Status

```bash
# View health status in docker ps
docker ps

# Output shows health status:
# CONTAINER ID   IMAGE   STATUS                   NAMES
# abc123         nginx   Up 5 min (healthy)       web
# def456         myapp   Up 2 min (unhealthy)     api

# Detailed health check results
docker inspect --format='{{json .State.Health}}' web
```

The output shows the last 5 health check results:
```json
{
  "Status": "healthy",
  "FailingStreak": 0,
  "Log": [
    {
      "Start": "2024-01-15T10:00:00.000Z",
      "End": "2024-01-15T10:00:00.500Z",
      "ExitCode": 0,
      "Output": ""
    }
  ]
}
```

### Health States

| State | Meaning |
|-------|---------|
| `starting` | Container started, within start_period |
| `healthy` | Health check is passing |
| `unhealthy` | Health check has failed retries times |

---

## Health Check Examples for Common Apps

### Node.js / Express

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget --quiet --tries=1 --spider http://localhost:3000/health || exit 1
```

In your app, add a health endpoint:
```javascript
app.get('/health', (req, res) => {
  res.status(200).send('OK');
});
```

### Python / Flask

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')" || exit 1
```

### PostgreSQL

```dockerfile
HEALTHCHECK --interval=10s --timeout=3s --retries=5 \
  CMD pg_isready -U postgres || exit 1
```

### Redis

```dockerfile
HEALTHCHECK --interval=10s --timeout=3s --retries=5 \
  CMD redis-cli ping | grep PONG || exit 1
```

### MySQL

```dockerfile
HEALTHCHECK --interval=10s --timeout=3s --retries=5 \
  CMD mysqladmin ping -h localhost -u root --password=$MYSQL_ROOT_PASSWORD || exit 1
```

---

## Health Checks with depends_on in Compose

The real power comes when you combine health checks with `depends_on`:

```yaml
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: secret
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 5

  web:
    build: .
    depends_on:
      db:
        condition: service_healthy    # Wait until db is HEALTHY, not just started
    environment:
      DATABASE_URL: postgres://postgres:secret@db:5432/postgres
```

Without `condition: service_healthy`, Compose only waits for the container to **start** — not for the service inside to be **ready**. This often causes connection errors.

---

## Restart Policies

Restart policies tell Docker what to do when a container stops.

### Setting Restart Policies

```bash
# docker run
docker run -d --restart=unless-stopped nginx

# docker-compose.yml
services:
  web:
    image: nginx
    restart: unless-stopped
```

### Available Policies

| Policy | Behavior |
|--------|----------|
| `no` | Never restart (default) |
| `always` | Always restart, no matter the exit code |
| `on-failure` | Restart only if exit code is non-zero (error) |
| `on-failure:5` | Restart on failure, max 5 times |
| `unless-stopped` | Restart unless manually stopped with `docker stop` |

### Choosing the Right Policy

| Scenario | Recommended Policy |
|----------|-------------------|
| One-off task / script | `no` |
| Production web server | `unless-stopped` or `always` |
| Worker that should retry | `on-failure:5` |
| Development | `no` |
| Database | `unless-stopped` |

### How Restart Works with Health Checks

```yaml
services:
  web:
    image: my-app
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/health"]
      interval: 30s
      retries: 3
```

> **Note:** Docker does NOT automatically restart unhealthy containers. The restart policy only triggers when the container **process exits**. For auto-restart on unhealthy state, you need an orchestrator like Docker Swarm or Kubernetes.

---

## Changing Restart Policy on Running Containers

```bash
# Update the restart policy without stopping the container
docker update --restart=unless-stopped web

# Update multiple containers
docker update --restart=always web api worker
```

---

## Practical Exercise

```yaml
# docker-compose.yml
services:
  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: testdb
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 10s
    restart: unless-stopped

  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost/"]
      interval: 10s
      timeout: 3s
      retries: 3
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
```

```bash
# Start the stack
docker compose up -d

# Watch health status
docker compose ps

# Check health in detail
docker inspect --format='{{json .State.Health.Status}}' $(docker compose ps -q web)

# Stop and clean up
docker compose down
```

---

## Summary

### Health Check Quick Reference

| Parameter | Purpose | Recommended |
|-----------|---------|-------------|
| `interval` | Check frequency | 10-30s |
| `timeout` | Max wait time | 3-5s |
| `start_period` | Startup grace period | 10-60s |
| `retries` | Failures before unhealthy | 3-5 |

### Restart Policy Quick Reference

| Policy | Restarts On Error | Restarts On Reboot | Stops On `docker stop` |
|--------|------------------|--------------------|----------------------|
| `no` | No | No | Yes |
| `always` | Yes | Yes | Yes |
| `on-failure` | Yes | No | Yes |
| `unless-stopped` | Yes | Yes | Yes |

---

**Next:** [Resource Management & Limits →](16-resource-management.md)
