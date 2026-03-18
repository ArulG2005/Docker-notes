# Logs, Debugging & Troubleshooting

## Why This Matters

Things **will** break. Containers will crash, apps will fail, networking won't work. Knowing how to debug Docker issues is one of the most important practical skills you can have.

---

## Viewing Container Logs

### Basic Log Commands

```bash
# View all logs
docker logs <container-name>

# Follow logs in real-time
docker logs -f <container-name>

# Show last N lines
docker logs --tail 100 <container-name>

# Show logs with timestamps
docker logs -t <container-name>

# Show logs from the last 30 minutes
docker logs --since 30m <container-name>

# Show logs until a specific time
docker logs --until 2024-01-15T10:00:00 <container-name>

# Combine: last 50 lines with timestamps, follow
docker logs --tail 50 -t -f <container-name>
```

### Docker Compose Logs

```bash
# All services
docker compose logs

# Follow all services
docker compose logs -f

# Specific service
docker compose logs -f web

# Multiple services
docker compose logs -f web api

# Last 100 lines per service
docker compose logs --tail 100
```

---

## Inspecting Containers

### Docker Inspect

`docker inspect` gives you the full details of a container in JSON format.

```bash
# Full inspection
docker inspect <container-name>

# Get only the IP address
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container-name>

# Get the container state
docker inspect -f '{{.State.Status}}' <container-name>

# Get the restart count
docker inspect -f '{{.RestartCount}}' <container-name>

# Get environment variables
docker inspect -f '{{.Config.Env}}' <container-name>

# Get mounted volumes
docker inspect -f '{{.Mounts}}' <container-name>

# Get the command being run
docker inspect -f '{{.Config.Cmd}}' <container-name>

# Get the exit code (for stopped containers)
docker inspect -f '{{.State.ExitCode}}' <container-name>
```

### Check Resource Usage

```bash
# Real-time CPU, memory, network stats
docker stats

# Stats for specific containers
docker stats web db cache

# One-time snapshot (no streaming)
docker stats --no-stream
```

Output:
```
CONTAINER   CPU %   MEM USAGE / LIMIT   MEM %   NET I/O       BLOCK I/O
web         0.50%   45MiB / 512MiB      8.79%   1.2kB / 0B    0B / 0B
db          2.10%   256MiB / 1GiB       25.0%   5.6kB / 2kB   15MB / 8MB
```

---

## Getting Inside a Container

```bash
# Open a shell in a running container
docker exec -it <container-name> bash

# If bash isn't available (alpine images)
docker exec -it <container-name> sh

# Run a specific command
docker exec <container-name> cat /var/log/app.log

# Check what processes are running inside
docker exec <container-name> ps aux
# OR
docker top <container-name>
```

---

## Debugging a Container That Won't Start

### Check Why It Exited

```bash
# List all containers (including stopped ones)
docker ps -a

# Look at the STATUS column
# "Exited (1)" means the container crashed with error code 1
# "Exited (0)" means it finished normally
# "Exited (137)" means it was killed (out of memory or docker kill)

# Check the logs — they usually contain the error
docker logs <container-name>

# Check the exit code
docker inspect -f '{{.State.ExitCode}}' <container-name>
```

### Common Exit Codes

| Exit Code | Meaning |
|-----------|---------|
| 0 | Clean exit (success) |
| 1 | Application error |
| 126 | Permission problem (can't execute) |
| 127 | Command not found |
| 137 | Killed by OOM killer or `docker kill` |
| 139 | Segmentation fault |
| 143 | Terminated by SIGTERM (`docker stop`) |

### Override the Entrypoint to Debug

If a container keeps crashing immediately, override the command to keep it running:

```bash
# Start with a shell instead of the default command
docker run -it --entrypoint sh my-broken-image

# Now you're inside — check files, test commands, find the bug
ls /app
cat /app/config.json
node server.js   # Run manually to see the error
```

### Run in Foreground to See Errors

```bash
# Don't use -d — see output directly
docker run my-broken-image
```

---

## Debugging Networking Issues

### Check Container Networks

```bash
# See which networks a container is on
docker inspect -f '{{json .NetworkSettings.Networks}}' <container-name>

# See all containers on a network
docker network inspect my-network

# Test connectivity between containers
docker exec container1 ping container2
docker exec container1 wget -qO- http://container2:8080

# Check DNS resolution inside a container
docker exec container1 nslookup container2
```

### Check Ports

```bash
# See port mappings
docker port <container-name>

# Check if a port is reachable from host
curl http://localhost:8080

# Check what's listening inside the container
docker exec <container-name> netstat -tlnp
# OR (if netstat is not available)
docker exec <container-name> ss -tlnp
```

### Common Networking Problems

| Problem | Likely Cause | Solution |
|---------|-------------|----------|
| "Connection refused" | Port not mapped or app not listening | Check `-p` flag and app's bind address |
| Container can't reach internet | DNS issue | Check DNS config or restart Docker |
| Containers can't find each other | Not on the same network | Use a custom bridge network |
| "Address already in use" | Host port already taken | Use a different host port |

---

## Debugging Build Issues

### Build with Verbose Output

```bash
# Build with full output (no caching)
docker build --no-cache --progress=plain -t my-app .
```

### Check Build Context Size

```bash
# The build context message tells you how much data is being sent
# "Sending build context to Docker daemon  500MB" ← Too big!

# Fix: Add a .dockerignore file
echo "node_modules" >> .dockerignore
echo ".git" >> .dockerignore
```

### Debug a Specific Build Step

```bash
# Build up to a certain stage
docker build --target builder -t debug-build .

# Then explore that stage
docker run -it debug-build sh
```

---

## Debugging Volume Issues

```bash
# List all volumes
docker volume ls

# Inspect a volume (see where data is stored)
docker volume inspect my-data

# Check what's inside a volume
docker run --rm -v my-data:/data alpine ls -la /data

# Check mount info for a running container
docker inspect -f '{{json .Mounts}}' <container-name>
```

### Common Volume Problems

| Problem | Likely Cause | Solution |
|---------|-------------|----------|
| Data not persisting | No volume configured | Add `-v` or volume in compose |
| Permission denied | Wrong file ownership | `chown` or adjust user in Dockerfile |
| Empty volume | Volume mounts override container files | Check mount path |
| Files not updating | Caching or wrong path | Verify bind mount path is correct |

---

## Docker System Diagnostics

```bash
# System-wide information
docker info

# Disk usage summary
docker system df

# Detailed disk usage
docker system df -v

# Check Docker daemon logs
# Linux:
journalctl -u docker.service

# macOS/Windows:
# Check Docker Desktop logs in the GUI
```

---

## Container Diff — What Changed?

```bash
# See what files were added, changed, or deleted in a container
docker diff <container-name>

# Output:
# A /app/new-file.txt        (A = Added)
# C /var/log                  (C = Changed)
# D /tmp/old-file.txt         (D = Deleted)
```

---

## Docker Events

Watch what Docker is doing in real-time:

```bash
# Stream all Docker events
docker events

# Filter specific events
docker events --filter type=container
docker events --filter event=die
docker events --filter container=web
```

---

## Troubleshooting Checklist

When something goes wrong, follow this order:

1. **Check if the container is running:** `docker ps -a`
2. **Read the logs:** `docker logs <container>`
3. **Check the exit code:** `docker inspect -f '{{.State.ExitCode}}' <container>`
4. **Get inside:** `docker exec -it <container> sh`
5. **Check resource usage:** `docker stats`
6. **Inspect network:** `docker network inspect <network>`
7. **Check port mapping:** `docker port <container>`
8. **Review Docker events:** `docker events`

---

## Summary

| Command | Purpose |
|---------|---------|
| `docker logs -f <container>` | Follow container logs |
| `docker inspect <container>` | Full container details |
| `docker stats` | Live resource monitoring |
| `docker exec -it <container> sh` | Shell into container |
| `docker top <container>` | View container processes |
| `docker diff <container>` | View filesystem changes |
| `docker events` | Stream Docker events |
| `docker system df` | Check disk usage |
| `docker port <container>` | View port mappings |

---

**Next:** [Environment Variables & Secrets →](14-env-vars-and-secrets.md)
