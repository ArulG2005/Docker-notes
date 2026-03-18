# Docker CLI Cheatsheet

## Container Lifecycle

```bash
docker run <image>                    # Create and start a container
docker run -d <image>                 # Run in background (detached)
docker run -it <image> bash           # Interactive with shell
docker run --name <name> <image>      # Named container
docker run --rm <image>               # Auto-remove on stop
docker run -p 8080:80 <image>         # Map port (host:container)
docker run -v /host:/container <image> # Mount volume
docker run -e KEY=VALUE <image>       # Set environment variable
docker run --env-file .env <image>    # Load env file
docker run --network <net> <image>    # Attach to network
docker run --memory=512m <image>      # Memory limit
docker run --cpus=1.5 <image>         # CPU limit
docker run --restart=unless-stopped   # Restart policy

docker start <container>              # Start a stopped container
docker stop <container>               # Gracefully stop (SIGTERM)
docker restart <container>            # Restart
docker kill <container>               # Force stop (SIGKILL)
docker pause <container>              # Freeze
docker unpause <container>            # Unfreeze
docker rm <container>                 # Remove stopped container
docker rm -f <container>              # Force remove running container
```

## Container Info

```bash
docker ps                             # List running containers
docker ps -a                          # List ALL containers
docker ps -q                          # Only container IDs
docker logs <container>               # View logs
docker logs -f <container>            # Follow logs
docker logs --tail 100 <container>    # Last 100 lines
docker inspect <container>            # Full details (JSON)
docker stats                          # Live resource usage
docker top <container>                # Processes inside container
docker port <container>               # Port mappings
docker diff <container>               # Filesystem changes
```

## Container Interaction

```bash
docker exec <container> <cmd>         # Run command inside container
docker exec -it <container> bash      # Open shell
docker exec -it <container> sh        # Open shell (alpine)
docker cp file.txt <container>:/path  # Copy file IN
docker cp <container>:/path file.txt  # Copy file OUT
docker attach <container>             # Attach to running container
```

## Images

```bash
docker images                         # List images
docker pull <image>:<tag>             # Download image
docker push <image>:<tag>             # Upload image
docker build -t <name>:<tag> .        # Build from Dockerfile
docker build --no-cache -t <name> .   # Build without cache
docker tag <img> <new-name>:<tag>     # Tag an image
docker rmi <image>                    # Remove image
docker image prune                    # Remove unused images
docker image prune -a                 # Remove ALL unused images
docker history <image>                # Show build layers
docker save <image> -o file.tar       # Export to file
docker load -i file.tar               # Import from file
docker search <term>                  # Search Docker Hub
```

## Volumes

```bash
docker volume create <name>           # Create volume
docker volume ls                      # List volumes
docker volume inspect <name>          # Volume details
docker volume rm <name>               # Remove volume
docker volume prune                   # Remove unused volumes
```

## Networks

```bash
docker network create <name>          # Create network
docker network ls                     # List networks
docker network inspect <name>         # Network details
docker network connect <net> <cont>   # Connect container
docker network disconnect <net> <cont> # Disconnect container
docker network rm <name>              # Remove network
docker network prune                  # Remove unused networks
```

## System

```bash
docker version                        # Docker version
docker info                           # System-wide info
docker system df                      # Disk usage
docker system prune                   # Remove unused data
docker system prune -a --volumes      # Remove EVERYTHING unused
docker events                         # Real-time events
docker login                          # Login to registry
docker logout                         # Logout
```

## Cleanup Commands

```bash
# Stop all running containers
docker stop $(docker ps -q)

# Remove all stopped containers
docker container prune

# Remove all images
docker rmi $(docker images -q)

# Remove everything
docker system prune -a --volumes

# Remove containers older than 24h
docker container prune --filter "until=24h"
```

## Useful Patterns

```bash
# Get container IP
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container>

# Quick test container
docker run --rm -it alpine sh

# Quick curl test
docker run --rm curlimages/curl http://example.com

# Run one-off command
docker run --rm <image> <command>

# Check if Docker is running
docker info > /dev/null 2>&1 && echo "Running" || echo "Not running"
```
