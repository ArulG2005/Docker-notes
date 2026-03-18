# Real-World Project Examples

## Overview

This file contains complete, ready-to-use Docker setups for common real-world scenarios. Each example includes all the files you need.

---

## Project 1: Full-Stack Web App (Node.js + React + PostgreSQL + Redis)

### Project Structure

```
fullstack-app/
├── docker-compose.yml
├── .env
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   └── src/
└── nginx/
    └── nginx.conf
```

### docker-compose.yml

```yaml
services:
  # Reverse proxy
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - frontend
      - backend
    restart: unless-stopped

  # React frontend
  frontend:
    build: ./frontend
    restart: unless-stopped

  # Node.js API
  backend:
    build: ./backend
    environment:
      - DATABASE_URL=postgres://appuser:secret@db:5432/appdb
      - REDIS_URL=redis://cache:6379
      - NODE_ENV=production
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_healthy
    restart: unless-stopped

  # PostgreSQL database
  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: appdb
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
      interval: 5s
      retries: 5
    restart: unless-stopped

  # Redis cache
  cache:
    image: redis:7-alpine
    command: redis-server --maxmemory 128mb --maxmemory-policy allkeys-lru
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      retries: 5
    restart: unless-stopped

volumes:
  pgdata:
```

### nginx/nginx.conf

```nginx
upstream frontend {
    server frontend:3000;
}

upstream backend {
    server backend:5000;
}

server {
    listen 80;

    # Frontend
    location / {
        proxy_pass http://frontend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # API
    location /api/ {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### backend/Dockerfile

```dockerfile
FROM node:18-alpine
RUN addgroup -S app && adduser -S app -G app
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --only=production
COPY . .
USER app
EXPOSE 5000
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget --spider -q http://localhost:5000/health || exit 1
CMD ["node", "server.js"]
```

### Usage

```bash
# Start everything
docker compose up -d

# View logs
docker compose logs -f

# Open http://localhost in browser

# Stop everything
docker compose down
```

---

## Project 2: WordPress with MySQL

```yaml
# docker-compose.yml
services:
  wordpress:
    image: wordpress:6-apache
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: wp_user
      WORDPRESS_DB_PASSWORD: wp_password
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wp-content:/var/www/html/wp-content
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: root_secret
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wp_user
      MYSQL_PASSWORD: wp_password
    volumes:
      - mysql-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-proot_secret"]
      interval: 10s
      retries: 5
    restart: unless-stopped

  phpmyadmin:
    image: phpmyadmin:latest
    ports:
      - "8081:80"
    environment:
      PMA_HOST: db
      PMA_USER: root
      PMA_PASSWORD: root_secret
    depends_on:
      - db

volumes:
  wp-content:
  mysql-data:
```

```bash
# Start
docker compose up -d

# Visit http://localhost:8080 for WordPress
# Visit http://localhost:8081 for phpMyAdmin
```

---

## Project 3: Python Flask API with MongoDB

### docker-compose.yml

```yaml
services:
  api:
    build: .
    ports:
      - "5000:5000"
    environment:
      - MONGO_URI=mongodb://root:secret@mongo:27017/mydb?authSource=admin
      - FLASK_ENV=production
    depends_on:
      mongo:
        condition: service_healthy
    restart: unless-stopped

  mongo:
    image: mongo:7
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: secret
    volumes:
      - mongo-data:/data/db
    healthcheck:
      test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
      interval: 10s
      retries: 5
    restart: unless-stopped

  mongo-express:
    image: mongo-express
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: root
      ME_CONFIG_MONGODB_ADMINPASSWORD: secret
      ME_CONFIG_MONGODB_URL: mongodb://root:secret@mongo:27017/
    depends_on:
      - mongo

volumes:
  mongo-data:
```

### Dockerfile

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
```

---

## Project 4: Microservices Architecture

```yaml
services:
  # API Gateway
  gateway:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./gateway/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - user-service
      - product-service
      - order-service
    restart: unless-stopped

  # User Service
  user-service:
    build: ./services/user
    environment:
      - DB_HOST=user-db
      - DB_NAME=users
    depends_on:
      user-db:
        condition: service_healthy
    networks:
      - frontend
      - user-net
    restart: unless-stopped

  user-db:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: users
      POSTGRES_PASSWORD: secret
    volumes:
      - user-db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready"]
      interval: 5s
      retries: 5
    networks:
      - user-net
    restart: unless-stopped

  # Product Service
  product-service:
    build: ./services/product
    environment:
      - MONGO_URI=mongodb://product-db:27017/products
    depends_on:
      - product-db
    networks:
      - frontend
      - product-net
    restart: unless-stopped

  product-db:
    image: mongo:7
    volumes:
      - product-db-data:/data/db
    networks:
      - product-net
    restart: unless-stopped

  # Order Service
  order-service:
    build: ./services/order
    environment:
      - DB_HOST=order-db
      - REDIS_URL=redis://cache:6379
    depends_on:
      - order-db
      - cache
    networks:
      - frontend
      - order-net
    restart: unless-stopped

  order-db:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: orders
      POSTGRES_PASSWORD: secret
    volumes:
      - order-db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready"]
      interval: 5s
      retries: 5
    networks:
      - order-net
    restart: unless-stopped

  # Shared cache
  cache:
    image: redis:7-alpine
    networks:
      - order-net
    restart: unless-stopped

  # Message queue
  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "15672:15672"   # Management UI
    volumes:
      - rabbitmq-data:/var/lib/rabbitmq
    networks:
      - frontend
      - user-net
      - product-net
      - order-net
    restart: unless-stopped

networks:
  frontend:
  user-net:
  product-net:
  order-net:

volumes:
  user-db-data:
  product-db-data:
  order-db-data:
  rabbitmq-data:
```

Note how each service has its **own network** — the user-db is only accessible from user-service, not from other services.

---

## Project 5: Development Environment

A complete development environment with hot-reloading:

```yaml
# docker-compose.dev.yml
services:
  app:
    build:
      context: .
      target: development
    ports:
      - "3000:3000"
      - "9229:9229"      # Node.js debugger port
    volumes:
      - ./src:/app/src    # Hot reload source code
      - ./tests:/app/tests
      - node_modules:/app/node_modules   # Keep node_modules in volume
    environment:
      - NODE_ENV=development
      - DEBUG=app:*
    command: npm run dev
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:15-alpine
    ports:
      - "5432:5432"       # Accessible from host for DB tools
    environment:
      POSTGRES_PASSWORD: dev
      POSTGRES_DB: dev_db
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql  # Seed data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready"]
      interval: 5s
      retries: 5

  adminer:
    image: adminer
    ports:
      - "8080:8080"

  mailhog:
    image: mailhog/mailhog
    ports:
      - "1025:1025"     # SMTP
      - "8025:8025"     # Web UI for viewing emails

volumes:
  pgdata:
  node_modules:
```

### Multi-Stage Dockerfile for dev and prod

```dockerfile
# Shared base
FROM node:18-alpine AS base
WORKDIR /app
COPY package.json package-lock.json ./

# Development
FROM base AS development
RUN npm install
COPY . .
EXPOSE 3000 9229
CMD ["npm", "run", "dev"]

# Build
FROM base AS builder
RUN npm ci
COPY . .
RUN npm run build

# Production
FROM node:18-alpine AS production
RUN addgroup -S app && adduser -S app -G app
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
USER app
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

```bash
# Development
docker compose -f docker-compose.dev.yml up

# Production
docker compose up -d
```

---

## Project 6: Static Site with Custom Domain (Nginx + SSL)

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./site:/usr/share/nginx/html:ro
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./certbot/conf:/etc/letsencrypt:ro
      - ./certbot/www:/var/www/certbot:ro
    restart: unless-stopped

  certbot:
    image: certbot/certbot
    volumes:
      - ./certbot/conf:/etc/letsencrypt
      - ./certbot/www:/var/www/certbot
    entrypoint: "/bin/sh -c 'trap exit TERM; while :; do certbot renew; sleep 12h; done'"
```

---

## Tips for All Projects

1. **Always use health checks** — prevents cascading failures when services aren't ready.
2. **Always use volumes for databases** — data survives container restarts.
3. **Use network isolation** — databases should not be accessible from the frontend.
4. **Use `.env` files** — keep credentials out of `docker-compose.yml`.
5. **Set restart policies** — keep services running in production.
6. **Pin image versions** — avoid surprises from `latest` tag changes.

```bash
# Start any project
docker compose up -d

# Check status
docker compose ps

# View logs
docker compose logs -f

# Stop and clean up
docker compose down

# Stop AND remove data
docker compose down -v
```

---

**Back to:** [README →](../README.md)
