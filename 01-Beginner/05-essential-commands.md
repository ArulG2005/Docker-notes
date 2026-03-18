# Essential Docker Commands

A practical reference of the most important Docker commands you'll use daily.

---

## Image Commands

```bash
# Pull an image from Docker Hub
docker pull nginx:alpine

# List all local images
docker images

# Remove an image
docker rmi nginx:alpine

# Remove all unused images
docker image prune -a

# Build an image from a Dockerfile
docker build -t my-app:1.0 .

# Tag an existing image with a new name
docker tag my-app:1.0 myrepo/my-app:latest

# Push an image to a registry
docker push myrepo/my-app:latest

# Save an image to a tar file
docker save my-app:1.0 -o my-app.tar

# Load an image from a tar file
docker load -i my-app.tar

# Show image build history
docker history my-app:1.0
```

---

## Container Commands

### Creating and Running

```bash
# Run a container (foreground)
docker run nginx

# Run in background (detached)
docker run -d nginx

# Run with a name
docker run -d --name webserver nginx

# Run with port mapping
docker run -d -p 8080:80 nginx

# Run with environment variable
docker run -d -e MYSQL_ROOT_PASSWORD=secret mysql

# Run with a volume
docker run -d -v /host/path:/container/path nginx

# Run and auto-remove when stopped
docker run --rm nginx

# Run interactively with a shell
docker run -it ubuntu bash

# Run with memory limit
docker run -d --memory=512m nginx

# Run with CPU limit
docker run -d --cpus=1.5 nginx

# Run with restart policy
docker run -d --restart=unless-stopped nginx
```

### Managing

```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Stop a container
docker stop webserver

# Stop a container after 5 seconds (instead of default 10)
docker stop -t 5 webserver

# Start a stopped container
docker start webserver

# Restart a container
docker restart webserver

# Kill a container immediately
docker kill webserver

# Pause/unpause a container
docker pause webserver
docker unpause webserver

# Remove a stopped container
docker rm webserver

# Force remove a running container
docker rm -f webserver

# Remove all stopped containers
docker container prune
```

### Inspecting

```bash
# View logs
docker logs webserver

# Follow logs (real-time)
docker logs -f webserver

# View last 100 lines
docker logs --tail 100 webserver

# Full container details (JSON)
docker inspect webserver

# Get container IP address
docker inspect -f '{{.NetworkSettings.IPAddress}}' webserver

# See running processes
docker top webserver

# Monitor resource usage
docker stats

# Monitor specific container
docker stats webserver
```

### Interacting

```bash
# Execute a command in a running container
docker exec webserver ls /etc/nginx

# Open an interactive shell
docker exec -it webserver bash

# Open shell (alpine/minimal images)
docker exec -it webserver sh

# Copy file into container
docker cp myfile.txt webserver:/app/

# Copy file from container
docker cp webserver:/app/log.txt ./log.txt
```

---

## Volume Commands

```bash
# Create a named volume
docker volume create my-data

# List volumes
docker volume ls

# Inspect a volume
docker volume inspect my-data

# Remove a volume
docker volume rm my-data

# Remove all unused volumes
docker volume prune

# Run container with a named volume
docker run -d -v my-data:/var/lib/mysql mysql

# Run container with a bind mount
docker run -d -v $(pwd)/html:/usr/share/nginx/html nginx
```

---

## Network Commands

```bash
# List networks
docker network ls

# Create a network
docker network create my-network

# Inspect a network
docker network inspect my-network

# Run container on a specific network
docker run -d --network my-network --name app nginx

# Connect a running container to a network
docker network connect my-network webserver

# Disconnect from a network
docker network disconnect my-network webserver

# Remove a network
docker network rm my-network

# Remove all unused networks
docker network prune
```

---

## System Commands

```bash
# Show Docker system info
docker info

# Show Docker version
docker version

# Show disk usage by Docker
docker system df

# Show detailed disk usage
docker system df -v

# Remove ALL unused data (images, containers, volumes, networks)
docker system prune

# Nuclear option — remove everything including volumes
docker system prune -a --volumes
```

---

## Docker Compose Commands

```bash
# Start all services (foreground)
docker compose up

# Start in background
docker compose up -d

# Stop all services
docker compose down

# Stop and remove volumes too
docker compose down -v

# Rebuild images and start
docker compose up -d --build

# View logs
docker compose logs

# Follow logs
docker compose logs -f

# View logs for a specific service
docker compose logs -f web

# List running services
docker compose ps

# Execute command in a service
docker compose exec web bash

# Scale a service
docker compose up -d --scale web=3

# Pull latest images
docker compose pull

# Restart a specific service
docker compose restart web
```

---

## Useful Shortcuts and Patterns

### Stop and Remove All Containers
```bash
docker stop $(docker ps -q) && docker rm $(docker ps -aq)
```

### Remove All Images
```bash
docker rmi $(docker images -q)
```

### Get Container IP Address
```bash
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' webserver
```

### Follow Logs with Timestamps
```bash
docker logs -f -t webserver
```

### Run a Throwaway Container for Testing
```bash
# Start a quick Ubuntu shell, auto-removed when you exit
docker run --rm -it ubuntu bash

# Quick curl test (using a small image with curl)
docker run --rm curlimages/curl http://example.com
```

### Check What Port a Container Uses
```bash
docker port webserver
```

---

## Command Structure

All Docker commands follow this pattern:

```
docker <object> <command> [options] [arguments]
```

Examples:
```bash
docker container ls          # List containers
docker image ls              # List images
docker volume ls             # List volumes
docker network ls            # List networks
```

The older short forms still work:
```bash
docker ps          # Same as: docker container ls
docker images      # Same as: docker image ls
docker rmi nginx   # Same as: docker image rm nginx
```

---

## Getting Help

```bash
# General help
docker --help

# Help for a specific command
docker run --help
docker build --help
docker compose --help
```

---

**Next:** [Writing Your First Dockerfile →](06-dockerfile-basics.md)
