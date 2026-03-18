# Docker Registry & Docker Hub

## What is a Docker Registry?

A Docker registry is a **storage system for Docker images**. It's like GitHub but for Docker images instead of code.

- **Docker Hub** — The default public registry (free).
- **Private registries** — You can run your own or use cloud ones (AWS ECR, Google GCR, Azure ACR, GitHub Container Registry).

---

## Docker Hub

Docker Hub is the world's largest public registry. It hosts official images like `nginx`, `node`, `postgres`, etc.

### Sign Up

Go to [https://hub.docker.com](https://hub.docker.com) and create a free account.

### Login from Terminal

```bash
docker login

# Enter your username and password
# Output: Login Succeeded
```

```bash
# Login to a different registry
docker login ghcr.io          # GitHub Container Registry
docker login registry.example.com  # Private registry
```

### Logout

```bash
docker logout
```

---

## Pushing Images to Docker Hub

### Step 1: Build Your Image

```bash
docker build -t my-app:1.0 .
```

### Step 2: Tag It for Docker Hub

Docker Hub images must follow the format: `<username>/<image-name>:<tag>`

```bash
# Tag the image
docker tag my-app:1.0 yourusername/my-app:1.0

# Also tag as latest
docker tag my-app:1.0 yourusername/my-app:latest
```

### Step 3: Push

```bash
docker push yourusername/my-app:1.0
docker push yourusername/my-app:latest
```

### Step 4: Verify

```bash
# Anyone can now pull your image
docker pull yourusername/my-app:1.0
```

### Complete Workflow

```bash
# Build
docker build -t yourusername/my-app:1.0 .

# Login
docker login

# Push
docker push yourusername/my-app:1.0

# Now it's available on Docker Hub!
```

---

## Pulling Images

```bash
# Pull from Docker Hub (default)
docker pull nginx:1.25

# Pull from GitHub Container Registry
docker pull ghcr.io/owner/image:tag

# Pull from AWS ECR
docker pull 123456789.dkr.ecr.us-east-1.amazonaws.com/my-app:latest

# Pull from a private registry
docker pull registry.example.com/my-app:1.0
```

---

## Image Naming Convention

```
registry.example.com/organization/image-name:tag
└──────────────────┘ └────────────┘ └─────────┘ └─┘
     Registry          Namespace      Image     Tag
```

| Full Name | Meaning |
|----------|---------|
| `nginx` | Docker Hub official image (shorthand for `docker.io/library/nginx:latest`) |
| `myuser/my-app:1.0` | Docker Hub user image |
| `ghcr.io/myorg/app:v2` | GitHub Container Registry |
| `123456.dkr.ecr.us-east-1.amazonaws.com/app:latest` | AWS ECR |

---

## Tagging Strategy

### Semantic Versioning

```bash
docker tag my-app:latest myuser/my-app:1.0.0
docker tag my-app:latest myuser/my-app:1.0
docker tag my-app:latest myuser/my-app:1
docker tag my-app:latest myuser/my-app:latest

# Push all tags
docker push myuser/my-app:1.0.0
docker push myuser/my-app:1.0
docker push myuser/my-app:1
docker push myuser/my-app:latest
```

### Using Git Commit Hash

```bash
GIT_SHA=$(git rev-parse --short HEAD)
docker build -t myuser/my-app:${GIT_SHA} .
docker push myuser/my-app:${GIT_SHA}
```

### Best Practices for Tags

- Always use **specific version tags** in production (`my-app:1.2.3`)
- Use `latest` only for the most recent stable version
- Never rely on `latest` in production — it changes without warning
- Include the git commit hash for exact traceability

---

## Running a Private Registry

You can run your own Docker registry for internal use:

```bash
# Start a local registry
docker run -d \
  --name registry \
  -p 5000:5000 \
  -v registry-data:/var/lib/registry \
  registry:2

# Tag an image for the local registry
docker tag my-app:1.0 localhost:5000/my-app:1.0

# Push to local registry
docker push localhost:5000/my-app:1.0

# Pull from local registry
docker pull localhost:5000/my-app:1.0
```

### Registry with UI

```yaml
# docker-compose.yml
services:
  registry:
    image: registry:2
    ports:
      - "5000:5000"
    volumes:
      - registry-data:/var/lib/registry

  registry-ui:
    image: joxit/docker-registry-ui
    ports:
      - "8080:80"
    environment:
      - REGISTRY_TITLE=My Private Registry
      - REGISTRY_URL=http://registry:5000

volumes:
  registry-data:
```

---

## Cloud-Based Registries

### GitHub Container Registry (GHCR)

```bash
# Login
echo $GITHUB_TOKEN | docker login ghcr.io -u USERNAME --password-stdin

# Tag
docker tag my-app:1.0 ghcr.io/yourusername/my-app:1.0

# Push
docker push ghcr.io/yourusername/my-app:1.0
```

### AWS Elastic Container Registry (ECR)

```bash
# Login (using AWS CLI)
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin 123456789.dkr.ecr.us-east-1.amazonaws.com

# Create repository
aws ecr create-repository --repository-name my-app

# Tag and push
docker tag my-app:1.0 123456789.dkr.ecr.us-east-1.amazonaws.com/my-app:1.0
docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/my-app:1.0
```

### Google Container Registry (GCR) / Artifact Registry

```bash
# Login
gcloud auth configure-docker

# Tag and push
docker tag my-app:1.0 gcr.io/my-project/my-app:1.0
docker push gcr.io/my-project/my-app:1.0
```

---

## Managing Docker Hub Repositories

```bash
# Search Docker Hub
docker search nginx

# List tags for an image (using CLI or API)
# Docker Hub doesn't have a built-in CLI for this
# Use the API:
curl -s "https://hub.docker.com/v2/repositories/library/nginx/tags?page_size=10" | \
  python3 -m json.tool
```

### Automated Builds

Docker Hub can automatically build images when you push code to GitHub:
1. Connect your GitHub account to Docker Hub.
2. Create an "Automated Build" linked to your repository.
3. Every git push triggers a new image build.

---

## Security Scanning

Docker Hub and other registries can **scan images for known vulnerabilities**.

```bash
# Scan using Docker Scout (built into Docker Desktop)
docker scout cves my-app:1.0

# Quick overview
docker scout quickview my-app:1.0
```

---

## Practical Exercise

```bash
# 1. Create a simple Dockerfile
echo 'FROM nginx:alpine' > Dockerfile
echo 'COPY index.html /usr/share/nginx/html/' >> Dockerfile
echo '<h1>My Docker Hub Image</h1>' > index.html

# 2. Build the image
docker build -t myapp .

# 3. Tag it for Docker Hub (replace with your username)
docker tag myapp yourusername/myapp:1.0

# 4. Login and push
docker login
docker push yourusername/myapp:1.0

# 5. Remove local copy and pull it back
docker rmi yourusername/myapp:1.0
docker pull yourusername/myapp:1.0
docker run -d -p 8080:80 yourusername/myapp:1.0

# 6. Visit http://localhost:8080
```

---

## Summary

| Command | What It Does |
|---------|-------------|
| `docker login` | Authenticate with a registry |
| `docker logout` | Log out |
| `docker tag <img> <new>` | Tag image for a registry |
| `docker push <img>` | Upload image to registry |
| `docker pull <img>` | Download image from registry |
| `docker search <term>` | Search Docker Hub |

| Registry | URL | Free Tier |
|----------|-----|-----------|
| Docker Hub | hub.docker.com | 1 private repo, unlimited public |
| GitHub (GHCR) | ghcr.io | Free for public, included in GitHub plans |
| AWS ECR | aws.amazon.com/ecr | 500MB free (12 months) |
| Google Artifact Registry | cloud.google.com | Included in GCP free tier |

---

**Next:** [Logs, Debugging & Troubleshooting →](13-logs-and-debugging.md)
