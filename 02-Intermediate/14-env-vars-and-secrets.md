# Environment Variables & Secrets

## Why Environment Variables?

Environment variables let you **configure your application without changing code**. The same Docker image can behave differently based on the environment variables you pass to it.

Common uses:
- Database connection strings
- API keys
- Feature flags
- Application mode (development/production)
- Port numbers

---

## Setting Environment Variables

### Method 1: docker run -e

```bash
# Set a single variable
docker run -d -e DATABASE_URL=postgres://user:pass@db:5432/myapp my-app

# Set multiple variables
docker run -d \
  -e NODE_ENV=production \
  -e PORT=3000 \
  -e DB_HOST=db \
  -e DB_PORT=5432 \
  my-app

# Pass a host environment variable into the container
export API_KEY=abc123
docker run -d -e API_KEY my-app
# (When you omit the value, Docker uses the host's value)
```

### Method 2: --env-file

Create a file with your variables:

**app.env:**
```env
NODE_ENV=production
PORT=3000
DB_HOST=db
DB_PORT=5432
DB_USER=myuser
DB_PASSWORD=secret123
```

```bash
docker run -d --env-file app.env my-app
```

> **Important:** Never commit `.env` files with real secrets to git. Add them to `.gitignore`.

### Method 3: In Dockerfile (ENV)

```dockerfile
FROM node:18-alpine
ENV NODE_ENV=production
ENV PORT=3000
```

These become **default values** that can be overridden at runtime:

```bash
# Overrides the Dockerfile's ENV
docker run -e PORT=8080 my-app
```

### Method 4: In docker-compose.yml

```yaml
services:
  web:
    image: my-app
    environment:
      NODE_ENV: production
      PORT: 3000
      DB_HOST: db
```

Or using an env file:

```yaml
services:
  web:
    image: my-app
    env_file:
      - .env
      - .env.local
```

---

## Reading Environment Variables Inside Containers

```bash
# From outside: check a container's env vars
docker exec my-container env
docker exec my-container printenv

# Get a specific variable
docker exec my-container printenv DATABASE_URL

# In your application code:
# Node.js: process.env.DATABASE_URL
# Python:  os.environ['DATABASE_URL']
# Go:      os.Getenv("DATABASE_URL")
# Java:    System.getenv("DATABASE_URL")
```

---

## Variable Substitution in Compose

Docker Compose can use variables from your shell or `.env` file:

**.env** (automatically loaded by Compose):
```env
POSTGRES_VERSION=15
APP_PORT=8080
```

**docker-compose.yml:**
```yaml
services:
  db:
    image: postgres:${POSTGRES_VERSION}
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD:-defaultpass}

  web:
    image: my-app
    ports:
      - "${APP_PORT}:3000"
```

### Default Values

```yaml
# Use "defaultpass" if DB_PASSWORD is not set
${DB_PASSWORD:-defaultpass}

# Show an error if DB_PASSWORD is not set
${DB_PASSWORD:?Error: DB_PASSWORD must be set}
```

---

## Handling Secrets

### The Problem with Environment Variables

Environment variables are **visible** in several places:

```bash
# Anyone with Docker access can see them
docker inspect my-container   # Shows all env vars
docker exec my-container env   # Lists all env vars
```

This is a problem for sensitive data like passwords and API keys.

### Docker Secrets (Swarm Mode)

Docker Swarm has built-in secret management:

```bash
# Create a secret
echo "supersecretpassword" | docker secret create db_password -

# Use it in a service
docker service create \
  --name web \
  --secret db_password \
  my-app
```

The secret is available inside the container as a file at `/run/secrets/db_password`:

```python
# Python: Read the secret
with open('/run/secrets/db_password', 'r') as f:
    db_password = f.read().strip()
```

### Docker Compose Secrets

```yaml
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password

  web:
    build: .
    secrets:
      - api_key

secrets:
  db_password:
    file: ./secrets/db_password.txt
  api_key:
    file: ./secrets/api_key.txt
```

> Many official images (PostgreSQL, MySQL, etc.) support `_FILE` suffix — they read the secret from a file instead of an env var.

### Best Practices for Secrets

1. **Never hardcode secrets** in Dockerfiles or source code.
2. **Never commit** `.env` files with real secrets to git.
3. **Use `_FILE` suffix** where supported (Postgres, MySQL, etc.).
4. **Use Docker secrets** in Swarm mode.
5. **Use external secret managers** in production (HashiCorp Vault, AWS Secrets Manager, etc.).
6. **Use multi-stage builds** so build-time secrets don't leak into the final image.

### Don't Leak Secrets in Build

```dockerfile
# BAD: Secret is stored in an image layer
ARG API_KEY
RUN curl -H "Authorization: $API_KEY" https://api.example.com/data > data.json

# GOOD: Use Docker BuildKit secrets
RUN --mount=type=secret,id=api_key \
    curl -H "Authorization: $(cat /run/secrets/api_key)" https://api.example.com/data > data.json
```

```bash
# Build with the secret
docker build --secret id=api_key,src=./api_key.txt -t my-app .
```

The secret is mounted during build but **never stored in any layer**.

---

## ARG vs ENV Reminder

| Feature | ARG | ENV |
|---------|-----|-----|
| Available during build | Yes | Yes |
| Available at runtime | No | Yes |
| Stored in image layers | Yes (visible!) | Yes (visible!) |
| Override at build | `--build-arg` | No |
| Override at run | No | `-e` flag |

```dockerfile
# ARG: only during build
ARG BUILD_VERSION=1.0
RUN echo "Building version $BUILD_VERSION"

# ENV: available at runtime too
ENV APP_VERSION=1.0
```

---

## Real-World Configuration Pattern

### Development (.env.development)
```env
NODE_ENV=development
DB_HOST=localhost
DB_PORT=5432
DB_NAME=myapp_dev
LOG_LEVEL=debug
```

### Production (.env.production)
```env
NODE_ENV=production
DB_HOST=production-db.internal
DB_PORT=5432
DB_NAME=myapp
LOG_LEVEL=warn
```

### docker-compose.yml
```yaml
services:
  web:
    build: .
    env_file:
      - .env.${ENVIRONMENT:-development}
    ports:
      - "${PORT:-3000}:3000"
```

```bash
# Development
docker compose up

# Production
ENVIRONMENT=production PORT=80 docker compose up -d
```

---

## Practical Exercise

```bash
# 1. Run a container with env vars
docker run -d \
  --name testenv \
  -e MY_VAR=hello \
  -e MY_SECRET=topsecret \
  alpine sleep 3600

# 2. Check the variables
docker exec testenv printenv MY_VAR
docker exec testenv printenv MY_SECRET

# 3. See them in inspect (this is why env vars aren't great for secrets)
docker inspect testenv | grep -A 5 "Env"

# 4. Clean up
docker rm -f testenv
```

---

## Summary

| Method | Syntax | Best For |
|--------|--------|----------|
| CLI flag | `-e KEY=VALUE` | Quick testing |
| Env file | `--env-file .env` | Multiple variables |
| Dockerfile | `ENV KEY=VALUE` | Default values |
| Compose | `environment:` section | Multi-container apps |
| Docker Secrets | `secrets:` section | Sensitive data |
| BuildKit Secrets | `--mount=type=secret` | Build-time secrets |

---

**Next:** [Health Checks & Restart Policies →](15-health-checks.md)
