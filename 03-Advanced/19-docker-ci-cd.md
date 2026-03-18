# Docker in CI/CD Pipelines

## What is CI/CD?

- **CI (Continuous Integration):** Automatically build and test code every time a developer pushes changes.
- **CD (Continuous Delivery/Deployment):** Automatically deploy tested code to staging or production.

Docker makes CI/CD easier because:
- Builds are **reproducible** (same Dockerfile = same result everywhere).
- Tests run in **clean, isolated** environments.
- Deployment is shipping an image, not installing software.

---

## The Docker CI/CD Workflow

```
Developer pushes code
       │
       ▼
┌─────────────────┐
│  1. Build Image  │  docker build -t my-app:$GIT_SHA .
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  2. Run Tests    │  docker run my-app:$GIT_SHA npm test
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  3. Scan Image   │  docker scout cves my-app:$GIT_SHA
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  4. Push Image   │  docker push registry/my-app:$GIT_SHA
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  5. Deploy       │  Pull & run the new image on servers
└─────────────────┘
```

---

## GitHub Actions

### Basic Docker Build & Push

```yaml
# .github/workflows/docker.yml
name: Build and Push Docker Image

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: ${{ github.event_name == 'push' }}
          tags: |
            myuser/my-app:latest
            myuser/my-app:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

### Build, Test, and Deploy

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build test image
        run: docker build --target test -t my-app-test .

      - name: Run tests
        run: docker run --rm my-app-test

  build-and-push:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: myuser/my-app:${{ github.sha }}

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to server
        run: |
          ssh deploy@server "docker pull myuser/my-app:${{ github.sha }} && \
            docker stop my-app || true && \
            docker rm my-app || true && \
            docker run -d --name my-app -p 80:3000 myuser/my-app:${{ github.sha }}"
```

---

## GitLab CI/CD

```yaml
# .gitlab-ci.yml
stages:
  - build
  - test
  - deploy

variables:
  IMAGE_TAG: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA

build:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker build -t $IMAGE_TAG .
    - docker push $IMAGE_TAG

test:
  stage: test
  image: docker:24
  services:
    - docker:24-dind
  script:
    - docker pull $IMAGE_TAG
    - docker run --rm $IMAGE_TAG npm test

deploy:
  stage: deploy
  only:
    - main
  script:
    - ssh deploy@server "docker pull $IMAGE_TAG && docker service update --image $IMAGE_TAG web"
```

---

## Dockerfile for CI/CD (Multi-Stage with Tests)

```dockerfile
# Stage 1: Dependencies
FROM node:18-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

# Stage 2: Test
FROM deps AS test
COPY . .
RUN npm run lint
RUN npm test

# Stage 3: Build
FROM deps AS builder
COPY . .
RUN npm run build

# Stage 4: Production
FROM node:18-alpine AS production
RUN addgroup -S app && adduser -S app -G app
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=deps /app/node_modules ./node_modules
USER app
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

```bash
# In CI: build and run tests in one step
docker build --target test -t my-app-test .

# If tests pass, build the production image
docker build --target production -t my-app:$GIT_SHA .
```

---

## Docker Build Caching in CI

CI environments usually have no cache. Here are ways to speed up builds:

### Registry Cache

```bash
# Pull previous image for cache
docker pull myapp:latest || true

# Build using previous image as cache
docker build --cache-from myapp:latest -t myapp:$GIT_SHA .

# Push new image
docker push myapp:$GIT_SHA
docker tag myapp:$GIT_SHA myapp:latest
docker push myapp:latest
```

### BuildKit Inline Cache

```bash
DOCKER_BUILDKIT=1 docker build \
  --build-arg BUILDKIT_INLINE_CACHE=1 \
  --cache-from myapp:latest \
  -t myapp:$GIT_SHA .
```

### GitHub Actions Cache

```yaml
- name: Build and push
  uses: docker/build-push-action@v5
  with:
    context: .
    push: true
    tags: myuser/my-app:latest
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

---

## Running Tests with Docker Compose in CI

```yaml
# docker-compose.test.yml
services:
  test:
    build:
      context: .
      target: test
    depends_on:
      db:
        condition: service_healthy
    environment:
      DATABASE_URL: postgres://test:test@db:5432/testdb

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: test
      POSTGRES_PASSWORD: test
      POSTGRES_DB: testdb
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U test"]
      interval: 5s
      retries: 5
```

```bash
# In your CI pipeline:
docker compose -f docker-compose.test.yml up --build --exit-code-from test
# Exits with the test service's exit code (0 = pass, non-zero = fail)
```

---

## Tagging Strategy for CI/CD

```bash
# Tag with git commit SHA (unique, traceable)
docker tag my-app my-app:abc1234

# Tag with branch name
docker tag my-app my-app:main

# Tag with semantic version (for releases)
docker tag my-app my-app:1.2.3

# Tag with latest for the most recent main build
docker tag my-app my-app:latest

# Recommended: push multiple tags
docker push myuser/my-app:abc1234
docker push myuser/my-app:latest
```

---

## Deployment Strategies

### 1. Rolling Update (Docker Swarm)

```bash
docker service update --image myapp:new-version --update-parallelism 1 --update-delay 10s web
```

### 2. Blue-Green Deployment

```bash
# Blue is current (running on port 80)
# Deploy Green
docker run -d --name green -p 8080:3000 myapp:new-version

# Test Green
curl http://localhost:8080/health

# Switch traffic (update load balancer / nginx)
# Remove Blue
docker rm -f blue
```

### 3. Canary Deployment

```bash
# Run 4 instances of old version
docker service scale web=4

# Update one instance to new version
docker service update --image myapp:new-version --update-parallelism 1 web

# Monitor metrics
# If OK, update the rest
docker service update --image myapp:new-version web
```

---

## Summary

| CI/CD Stage | Docker Command |
|-------------|---------------|
| Build | `docker build -t app:$SHA .` |
| Test | `docker run --rm app:$SHA npm test` |
| Scan | `docker scout cves app:$SHA` |
| Push | `docker push registry/app:$SHA` |
| Deploy | `docker service update --image app:$SHA` |

| Deployment Strategy | Best For |
|--------------------|---------|
| Rolling update | Standard, zero-downtime updates |
| Blue-Green | Instant rollback capability |
| Canary | Testing new version with real traffic |

---

**Next:** [Performance Optimization →](20-performance-optimization.md)
