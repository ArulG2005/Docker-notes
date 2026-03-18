# Docker Containers

## What is a Container?

A container is a **running instance of an image**. If an image is a recipe, a container is the dish you cooked from that recipe.

Key facts about containers:
- Containers are **isolated** — they don't interfere with each other or with your host system.
- Containers are **ephemeral** by default — when you delete a container, everything inside it is lost (unless you use volumes).
- You can run **multiple containers** from the same image.
- Containers start in **seconds**, not minutes.

---

## Creating and Running Containers

### Basic Run Command

```bash
# Run a container from an image
docker run nginx
```

This will:
1. Look for the `nginx` image locally.
2. If not found, pull it from Docker Hub.
3. Create a new container from the image.
4. Start the container.

> The terminal will be **attached** to the container. Press `Ctrl + C` to stop it.

### Run in Detached Mode (Background)

```bash
# Run in the background
docker run -d nginx
```

The `-d` flag stands for **detached**. The container runs in the background, and you get your terminal back. Docker prints the container ID.

### Give Your Container a Name

```bash
# Without a name, Docker assigns a random one
docker run -d nginx

# With a name (much easier to manage)
docker run -d --name my-web-server nginx
```

### Map Ports

Containers are isolated — their ports are not accessible from your machine by default. You need to **map** ports.

```bash
# Map host port 8080 to container port 80
docker run -d -p 8080:80 nginx
```

Now open `http://localhost:8080` in your browser — you'll see the Nginx welcome page!

```
Format: -p <host-port>:<container-port>

Your Machine               Container
┌────────────┐            ┌────────────┐
│ Port 8080  │───────────▶│  Port 80   │
└────────────┘            └────────────┘
```

```bash
# Map multiple ports
docker run -d -p 8080:80 -p 8443:443 nginx

# Map to a random host port
docker run -d -p 80 nginx
```

---

## Listing Containers

```bash
# List running containers
docker ps

# List ALL containers (including stopped ones)
docker ps -a

# Show only container IDs
docker ps -q

# Show latest created container
docker ps -l
```

Output explained:
```
CONTAINER ID   IMAGE   COMMAND                  STATUS          PORTS                  NAMES
a1b2c3d4e5f6   nginx   "/docker-entrypoint.…"   Up 5 minutes   0.0.0.0:8080->80/tcp   my-web-server
```

- `CONTAINER ID` — Unique short ID
- `IMAGE` — Image the container was created from
- `COMMAND` — The command running inside the container
- `STATUS` — Current state (Up, Exited, Created)
- `PORTS` — Port mappings
- `NAMES` — Container name

---

## Stopping and Starting Containers

```bash
# Stop a running container (graceful shutdown)
docker stop my-web-server

# Start a stopped container
docker start my-web-server

# Restart a container
docker restart my-web-server

# Force stop (kills immediately, use as last resort)
docker kill my-web-server
```

> `docker stop` sends a `SIGTERM` signal and waits 10 seconds. If the container doesn't stop, it sends `SIGKILL`.
> `docker kill` sends `SIGKILL` immediately — no graceful shutdown.

---

## Going Inside a Container

### Execute a Command

```bash
# Run a single command inside a running container
docker exec my-web-server ls /usr/share/nginx/html
```

### Open an Interactive Shell

```bash
# Open a bash shell inside the container
docker exec -it my-web-server bash

# If bash is not available (alpine images), use sh
docker exec -it my-web-server sh
```

- `-i` = Interactive (keep STDIN open)
- `-t` = Allocate a terminal (TTY)

Once inside, you can explore:
```bash
# You are now INSIDE the container
ls /
cat /etc/nginx/nginx.conf
whoami
exit   # To leave the container
```

### Run a Container with Interactive Shell

```bash
# Start an Ubuntu container and go straight into bash
docker run -it ubuntu bash

# You're now inside Ubuntu! Try some commands:
apt update
cat /etc/os-release
exit
```

---

## Viewing Container Logs

```bash
# View all logs
docker logs my-web-server

# Follow logs in real-time (like tail -f)
docker logs -f my-web-server

# Show last 50 lines
docker logs --tail 50 my-web-server

# Show logs with timestamps
docker logs -t my-web-server

# Show logs since a specific time
docker logs --since 2024-01-01T00:00:00 my-web-server

# Show logs from the last 10 minutes
docker logs --since 10m my-web-server
```

---

## Removing Containers

```bash
# Remove a stopped container
docker rm my-web-server

# Force remove a running container (stops + removes)
docker rm -f my-web-server

# Remove all stopped containers
docker container prune

# Remove all stopped containers (alternative)
docker rm $(docker ps -aq -f status=exited)
```

### Auto-Remove When Container Stops

```bash
# Container deletes itself when it stops
docker run --rm -d -p 8080:80 nginx
```

The `--rm` flag is great for temporary containers like running tests or one-off scripts.

---

## Copying Files

```bash
# Copy a file FROM your machine INTO the container
docker cp index.html my-web-server:/usr/share/nginx/html/

# Copy a file FROM the container TO your machine
docker cp my-web-server:/etc/nginx/nginx.conf ./nginx.conf

# Copy an entire directory
docker cp ./my-site/. my-web-server:/usr/share/nginx/html/
```

---

## Container States

A container goes through these states:

```
Created → Running → Paused → Running → Stopped → Removed
                                 ↑          │
                                 └──────────┘
                                  (restart)
```

```bash
# Pause a container (freezes all processes)
docker pause my-web-server

# Unpause
docker unpause my-web-server
```

---

## Viewing Container Details

```bash
# Full details in JSON
docker inspect my-web-server

# Get a specific field
docker inspect --format='{{.NetworkSettings.IPAddress}}' my-web-server

# See resource usage (CPU, memory, network)
docker stats

# See resource usage for a specific container
docker stats my-web-server

# See running processes inside a container
docker top my-web-server
```

---

## Practical Exercise

```bash
# 1. Run an Nginx container
docker run -d --name web -p 8080:80 nginx:alpine

# 2. Open http://localhost:8080 in your browser

# 3. Check running containers
docker ps

# 4. View logs
docker logs web

# 5. Go inside the container
docker exec -it web sh

# 6. Inside the container, create a custom page
echo "<h1>Hello from Docker!</h1>" > /usr/share/nginx/html/index.html
exit

# 7. Refresh http://localhost:8080 — you'll see your custom page!

# 8. Copy a file out of the container
docker cp web:/etc/nginx/nginx.conf ./nginx.conf

# 9. Stop and remove
docker stop web
docker rm web
```

---

## Summary

| Command | What It Does |
|---------|-------------|
| `docker run <image>` | Create and start a container |
| `docker run -d` | Run in background |
| `docker run -p 8080:80` | Map ports |
| `docker run --name myapp` | Name your container |
| `docker run --rm` | Auto-remove on stop |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker stop <container>` | Stop a container |
| `docker start <container>` | Start a stopped container |
| `docker rm <container>` | Remove a container |
| `docker exec -it <container> bash` | Open a shell inside |
| `docker logs <container>` | View container logs |
| `docker cp` | Copy files in/out |
| `docker stats` | Monitor resource usage |
| `docker inspect` | View detailed information |

---

**Next:** [Essential Docker Commands →](05-essential-commands.md)
