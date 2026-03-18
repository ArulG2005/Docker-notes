# Docker Compose

## What is Docker Compose?

Docker Compose is a tool for defining and running **multi-container applications** with a single command.

Instead of running long `docker run` commands with many flags, you write a **YAML file** (`docker-compose.yml`) that describes all your services, networks, and volumes. Then you start everything with one command:

```bash
docker compose up
```

---

## The Problem Compose Solves

Imagine running a web app with a database and cache. Without Compose:

```bash
# Create a network
docker network create myapp-net

# Start the database
docker run -d \
  --name db \
  --network myapp-net \
  -e POSTGRES_PASSWORD=secret \
  -v db-data:/var/lib/postgresql/data \
  postgres:15

# Start Redis cache
docker run -d \
  --name cache \
  --network myapp-net \
  redis:7

# Start the web app
docker run -d \
  --name web \
  --network myapp-net \
  -p 8080:3000 \
  -e DATABASE_URL=postgres://postgres:secret@db:5432/myapp \
  -e REDIS_URL=redis://cache:6379 \
  my-web-app
```

That's 3 long commands to remember and run in the right order. With Compose, all of this becomes one file.

---

## docker-compose.yml Basics

```yaml
services:
  web:
    build: .
    ports:
      - "8080:3000"
    environment:
      - DATABASE_URL=postgres://postgres:secret@db:5432/myapp
      - REDIS_URL=redis://cache:6379
    depends_on:
      - db
      - cache

  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      - db-data:/var/lib/postgresql/data

  cache:
    image: redis:7

volumes:
  db-data:
```

```bash
# Start everything
docker compose up -d

# Stop everything
docker compose down
```

That's it! One file, one command.

---

## File Structure

The `docker-compose.yml` file has these main sections:

```yaml
services:      # Define your containers (required)
  ...

volumes:       # Define named volumes (optional)
  ...

networks:      # Define custom networks (optional)
  ...
```

---

## Services Section (In Detail)

Each service defines a container. Here are the most common options:

### Using a Pre-Built Image

```yaml
services:
  db:
    image: postgres:15
```

### Building from a Dockerfile

```yaml
services:
  web:
    build: .                    # Build from Dockerfile in current dir
    # OR
    build:
      context: ./app            # Build from Dockerfile in ./app
      dockerfile: Dockerfile    # Custom Dockerfile name
```

### Port Mapping

```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"              # host:container
      - "8443:443"
```

### Environment Variables

```yaml
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_USER: myuser
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: myapp
    # OR using a list format
    environment:
      - POSTGRES_USER=myuser
      - POSTGRES_PASSWORD=secret
```

### Using an .env File

```yaml
services:
  web:
    image: my-app
    env_file:
      - .env
```

### Volumes

```yaml
services:
  web:
    image: nginx
    volumes:
      - ./html:/usr/share/nginx/html    # Bind mount
      - app-data:/app/data               # Named volume
      - ./config.conf:/etc/app/config.conf:ro  # Read-only

volumes:
  app-data:    # Declare the named volume
```

### Dependencies

```yaml
services:
  web:
    build: .
    depends_on:
      - db
      - cache

  db:
    image: postgres:15

  cache:
    image: redis:7
```

`depends_on` controls **startup order**. Here, `db` and `cache` start before `web`.

> **Note:** `depends_on` only waits for the container to START, not for the service inside to be ready. For that, see Health Checks (topic 15).

### Restart Policies

```yaml
services:
  web:
    image: nginx
    restart: unless-stopped
```

| Policy | Behavior |
|--------|----------|
| `no` | Never restart (default) |
| `always` | Always restart |
| `on-failure` | Restart only on error |
| `unless-stopped` | Restart unless manually stopped |

### Networks

```yaml
services:
  web:
    image: nginx
    networks:
      - frontend

  api:
    image: my-api
    networks:
      - frontend
      - backend

  db:
    image: postgres:15
    networks:
      - backend

networks:
  frontend:
  backend:
```

---

## Essential Compose Commands

```bash
# Start all services in the background
docker compose up -d

# Start and rebuild images
docker compose up -d --build

# Stop all services
docker compose down

# Stop and remove volumes
docker compose down -v

# View running services
docker compose ps

# View logs
docker compose logs

# Follow logs for a specific service
docker compose logs -f web

# Run a command in a service
docker compose exec web bash

# Restart a specific service
docker compose restart web

# Stop without removing
docker compose stop

# Pull latest images
docker compose pull

# Scale a service (run 3 instances)
docker compose up -d --scale web=3
```

---

## Complete Real-World Example: Full-Stack App

### Project Structure

```
my-project/
├── docker-compose.yml
├── frontend/
│   ├── Dockerfile
│   └── src/
├── backend/
│   ├── Dockerfile
│   └── src/
└── .env
```

### docker-compose.yml

```yaml
services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - REACT_APP_API_URL=http://localhost:5000
    depends_on:
      - backend

  backend:
    build: ./backend
    ports:
      - "5000:5000"
    environment:
      - DATABASE_URL=postgres://user:pass@db:5432/myapp
      - REDIS_URL=redis://cache:6379
    depends_on:
      - db
      - cache
    volumes:
      - ./backend/src:/app/src    # Live reload in development

  db:
    image: postgres:15
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: myapp
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"               # Expose for local DB tools

  cache:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  adminer:
    image: adminer
    ports:
      - "8080:8080"               # Database admin UI
    depends_on:
      - db

volumes:
  pgdata:
```

```bash
# Start the entire stack
docker compose up -d

# Check status
docker compose ps

# View backend logs
docker compose logs -f backend

# Open a database shell
docker compose exec db psql -U user myapp

# Shut it all down
docker compose down
```

---

## Development vs Production Compose Files

### Development (docker-compose.yml)

```yaml
services:
  web:
    build: .
    ports:
      - "3000:3000"
    volumes:
      - ./src:/app/src          # Live code reload
    environment:
      - NODE_ENV=development
```

### Production Override (docker-compose.prod.yml)

```yaml
services:
  web:
    build:
      context: .
      dockerfile: Dockerfile.prod
    ports:
      - "80:3000"
    restart: always
    environment:
      - NODE_ENV=production
    # No volumes — code is baked into the image
```

```bash
# Use override file for production
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

---

## Using .env File

Create a `.env` file in the same directory as `docker-compose.yml`:

```env
POSTGRES_USER=myuser
POSTGRES_PASSWORD=supersecret
POSTGRES_DB=myapp
APP_PORT=3000
```

Reference these in your Compose file:

```yaml
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}

  web:
    build: .
    ports:
      - "${APP_PORT}:3000"
```

---

## Practical Exercise

Create these three files:

**index.html:**
```html
<h1>Hello from Docker Compose!</h1>
<p>Served by Nginx</p>
```

**docker-compose.yml:**
```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html:ro
```

Then run:
```bash
docker compose up -d
# Visit http://localhost:8080
# Edit index.html — refresh to see changes!
docker compose down
```

---

## Summary

| Command | What It Does |
|---------|-------------|
| `docker compose up -d` | Start all services |
| `docker compose down` | Stop and remove all services |
| `docker compose down -v` | Stop, remove services AND volumes |
| `docker compose ps` | List running services |
| `docker compose logs -f` | Follow logs |
| `docker compose exec <svc> bash` | Shell into a service |
| `docker compose build` | Rebuild images |
| `docker compose pull` | Pull latest images |
| `docker compose restart <svc>` | Restart a service |

---

**Next:** [Advanced Dockerfile Techniques →](10-advanced-dockerfile.md)
