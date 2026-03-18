# Docker Compose Cheatsheet

## Commands

```bash
docker compose up                     # Start all services (foreground)
docker compose up -d                  # Start in background
docker compose up -d --build          # Rebuild and start
docker compose up -d --force-recreate # Force recreate containers
docker compose down                   # Stop and remove containers
docker compose down -v                # Stop, remove containers AND volumes
docker compose down --rmi all         # Stop, remove containers AND images

docker compose ps                     # List running services
docker compose logs                   # View all logs
docker compose logs -f                # Follow logs
docker compose logs -f web            # Follow logs for one service
docker compose logs --tail 50         # Last 50 lines

docker compose exec web bash          # Shell into a service
docker compose exec db psql -U user   # Run command in service
docker compose run --rm web npm test  # Run one-off command

docker compose stop                   # Stop without removing
docker compose start                  # Start stopped services
docker compose restart                # Restart all
docker compose restart web            # Restart one service

docker compose pull                   # Pull latest images
docker compose build                  # Build images
docker compose build --no-cache       # Build without cache

docker compose top                    # Show running processes
docker compose config                 # Validate and view config

docker compose up -d --scale web=3    # Run 3 instances of web
```

## docker-compose.yml Structure

```yaml
services:
  service-name:
    # Image or Build
    image: nginx:alpine               # Use pre-built image
    build: .                          # Build from Dockerfile
    build:                            # Build with options
      context: ./app
      dockerfile: Dockerfile.prod
      target: production
      args:
        - VERSION=1.0

    # Container name
    container_name: my-web            # Custom name (optional)

    # Ports
    ports:
      - "8080:80"                     # host:container
      - "127.0.0.1:8080:80"          # Bind to localhost only

    # Environment
    environment:
      NODE_ENV: production
      DB_HOST: db
    env_file:
      - .env
      - .env.local

    # Volumes
    volumes:
      - ./src:/app/src                # Bind mount
      - app-data:/app/data            # Named volume
      - ./config.yml:/app/config.yml:ro  # Read-only

    # Networks
    networks:
      - frontend
      - backend

    # Dependencies
    depends_on:
      - db
    depends_on:                       # With health check
      db:
        condition: service_healthy

    # Restart
    restart: unless-stopped           # no | always | on-failure | unless-stopped

    # Health Check
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/health"]
      interval: 30s
      timeout: 3s
      retries: 3
      start_period: 10s

    # Resources
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
        reservations:
          memory: 256M
      replicas: 3

    # Command override
    command: npm run dev
    entrypoint: /entrypoint.sh

    # Working directory
    working_dir: /app

    # User
    user: "1000:1000"

    # Logging
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "5"

    # DNS
    dns:
      - 8.8.8.8

    # Extra hosts
    extra_hosts:
      - "host.docker.internal:host-gateway"

    # Secrets
    secrets:
      - db_password

    # Read-only filesystem
    read_only: true
    tmpfs:
      - /tmp

    # Capabilities
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE

# Volumes
volumes:
  app-data:                           # Named volume (Docker managed)
  db-data:
    driver: local

# Networks
networks:
  frontend:
  backend:
    driver: bridge

# Secrets
secrets:
  db_password:
    file: ./secrets/db_pass.txt
```

## Variable Substitution

```yaml
# .env file (auto-loaded)
POSTGRES_VERSION=15
APP_PORT=3000

# Usage in docker-compose.yml
services:
  db:
    image: postgres:${POSTGRES_VERSION}
    ports:
      - "${APP_PORT:-3000}:3000"      # Default if not set
      - "${REQUIRED_PORT:?Must be set}:80"  # Error if not set
```

## Common Stacks

### Web + DB

```yaml
services:
  web:
    build: .
    ports: ["8080:3000"]
    depends_on:
      db: { condition: service_healthy }
  db:
    image: postgres:15-alpine
    environment: { POSTGRES_PASSWORD: secret }
    volumes: [pgdata:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready"]
      interval: 5s
      retries: 5
volumes:
  pgdata:
```

### Web + DB + Cache

```yaml
services:
  web:
    build: .
    ports: ["8080:3000"]
    depends_on: [db, cache]
  db:
    image: postgres:15-alpine
    environment: { POSTGRES_PASSWORD: secret }
    volumes: [pgdata:/var/lib/postgresql/data]
  cache:
    image: redis:7-alpine
volumes:
  pgdata:
```

## Multiple Compose Files

```bash
# Development
docker compose up -d

# Production (override with prod file)
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d

# Testing
docker compose -f docker-compose.yml -f docker-compose.test.yml up --exit-code-from test
```

## Tips

- Use `docker compose config` to validate your file before running
- Use `--build` flag when you change Dockerfile
- Use `-d` for background, omit for foreground (useful for debugging)
- Use `docker compose logs -f <service>` to debug a specific service
- Use `docker compose exec` for running containers, `docker compose run` for new containers
- Use `depends_on` with `condition: service_healthy` for reliable startup order
