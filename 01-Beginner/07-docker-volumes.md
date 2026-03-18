# Docker Volumes (Data Persistence)

## The Problem

Containers are **ephemeral** — when you delete a container, all the data inside it is lost.

```bash
# Run a container and create a file
docker run -it --name temp ubuntu bash
echo "important data" > /my-file.txt
exit

# Remove the container
docker rm temp

# The file is gone forever!
```

This is a problem for:
- Databases (MySQL, PostgreSQL, MongoDB)
- Uploaded files
- Log files
- Any data you want to keep

**Docker Volumes** solve this problem by storing data **outside** the container.

---

## Three Ways to Persist Data

| Method | Best For | Data Location |
|--------|----------|---------------|
| Volumes | Production, databases | Docker manages location |
| Bind Mounts | Development, sharing files | You choose the location |
| tmpfs Mounts | Temporary sensitive data | RAM only (Linux) |

---

## 1. Docker Volumes (Recommended)

Volumes are the **preferred way** to persist data. Docker manages the storage location — you just give the volume a name.

### Create and Use a Volume

```bash
# Create a volume
docker volume create my-data

# Run a container with the volume
docker run -d \
  --name db \
  -v my-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=secret \
  mysql:8

# The data in /var/lib/mysql is saved to the "my-data" volume
```

### Automatic Volume Creation

```bash
# Docker creates the volume automatically if it doesn't exist
docker run -d \
  --name db \
  -v my-data:/var/lib/mysql \
  mysql:8
```

### Volume Commands

```bash
# List all volumes
docker volume ls

# Inspect a volume (see where data is stored)
docker volume inspect my-data

# Remove a volume
docker volume rm my-data

# Remove all unused volumes
docker volume prune
```

### Volume Inspect Output

```json
[
    {
        "Driver": "local",
        "Labels": {},
        "Mountpoint": "/var/lib/docker/volumes/my-data/_data",
        "Name": "my-data",
        "Options": {},
        "Scope": "local"
    }
]
```

### Why Volumes Are Preferred

1. **Docker manages them** — no need to worry about file paths.
2. **Work on all platforms** — Linux, macOS, and Windows.
3. **Can be shared** between multiple containers.
4. **Easy to backup** and migrate.
5. **Better performance** than bind mounts (especially on macOS/Windows).

---

## 2. Bind Mounts

Bind mounts link a **specific directory on your machine** to a directory inside the container.

### Basic Bind Mount

```bash
# Mount a local directory into the container
docker run -d \
  --name web \
  -p 8080:80 \
  -v /home/user/website:/usr/share/nginx/html \
  nginx
```

Now, any files you put in `/home/user/website` are instantly visible inside the container at `/usr/share/nginx/html`.

### Using Current Directory

```bash
# Mount current directory (Linux/Mac)
docker run -d \
  -v $(pwd):/app \
  node:18

# Mount current directory (Windows PowerShell)
docker run -d \
  -v ${PWD}:/app \
  node:18
```

### Development Workflow with Bind Mounts

This is the **most common use case** — live code reloading during development:

```bash
# Your code changes are immediately reflected in the container
docker run -d \
  --name dev \
  -p 3000:3000 \
  -v $(pwd)/src:/app/src \
  my-node-app
```

Edit a file on your machine → The container sees the change instantly → No rebuild needed.

### Read-Only Bind Mount

```bash
# Container can read but NOT write to this mount
docker run -d \
  -v $(pwd)/config:/app/config:ro \
  my-app
```

The `:ro` flag makes the mount **read-only** inside the container. Useful for config files you don't want the app to modify.

---

## 3. tmpfs Mounts (Temporary Storage)

tmpfs mounts store data in **memory (RAM)** only. The data disappears when the container stops.

```bash
docker run -d \
  --name secure-app \
  --tmpfs /app/temp \
  my-app
```

Use tmpfs for:
- Temporary files that shouldn't be written to disk
- Sensitive data that must not persist
- High-performance temporary storage

---

## Volume Syntax: -v vs --mount

There are two ways to specify volumes. They do the same thing.

### Short Form (-v)

```bash
docker run -d -v my-data:/app/data my-app
```

### Long Form (--mount) — More Readable

```bash
docker run -d \
  --mount type=volume,source=my-data,target=/app/data \
  my-app

docker run -d \
  --mount type=bind,source=$(pwd)/html,target=/usr/share/nginx/html \
  nginx
```

| Parameter | Meaning |
|-----------|---------|
| `type` | `volume`, `bind`, or `tmpfs` |
| `source` | Volume name or host path |
| `target` | Path inside the container |
| `readonly` | Make it read-only |

---

## Sharing Volumes Between Containers

Multiple containers can share the same volume:

```bash
# Create a shared volume
docker volume create shared-data

# Container 1: writes data
docker run -d \
  --name writer \
  -v shared-data:/data \
  ubuntu bash -c "while true; do date >> /data/log.txt; sleep 5; done"

# Container 2: reads data
docker run --rm \
  -v shared-data:/data \
  ubuntu cat /data/log.txt
```

---

## Backing Up and Restoring Volumes

### Backup a Volume

```bash
docker run --rm \
  -v my-data:/source \
  -v $(pwd):/backup \
  ubuntu tar czf /backup/my-data-backup.tar.gz -C /source .
```

This command:
1. Mounts the volume to `/source`.
2. Mounts your current directory to `/backup`.
3. Creates a compressed archive of the volume data.

### Restore a Volume

```bash
docker run --rm \
  -v my-data:/target \
  -v $(pwd):/backup \
  ubuntu tar xzf /backup/my-data-backup.tar.gz -C /target
```

---

## Volumes in Dockerfile

You can declare volumes in a Dockerfile:

```dockerfile
FROM mysql:8

# Declare a volume mount point
VOLUME /var/lib/mysql
```

This tells Docker that `/var/lib/mysql` should be stored in a volume. If you don't specify a named volume when running, Docker creates an **anonymous volume** automatically.

---

## Practical Exercise

```bash
# 1. Create a volume for a database
docker volume create pgdata

# 2. Run PostgreSQL with the volume
docker run -d \
  --name mydb \
  -e POSTGRES_PASSWORD=mysecret \
  -v pgdata:/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:15

# 3. Check the volume
docker volume inspect pgdata

# 4. Stop and remove the container
docker stop mydb && docker rm mydb

# 5. Run a NEW container with the SAME volume — data is still there!
docker run -d \
  --name mydb2 \
  -e POSTGRES_PASSWORD=mysecret \
  -v pgdata:/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:15

# 6. Clean up
docker stop mydb2 && docker rm mydb2
docker volume rm pgdata
```

---

## Common Mistakes

### Mistake 1: Forgetting to Use Volumes for Databases
```bash
# BAD: Data is lost when container is removed
docker run -d mysql:8

# GOOD: Data persists in a volume
docker run -d -v mysql-data:/var/lib/mysql mysql:8
```

### Mistake 2: Wrong Path Direction
```bash
# Format: -v <host>:<container>
# The HOST path comes FIRST

# CORRECT
docker run -v /my/local/files:/app/files nginx

# WRONG (this mounts container's /my/local/files to host's /app/files)
docker run -v /app/files:/my/local/files nginx
```

### Mistake 3: Using Bind Mounts in Production
Bind mounts depend on the host's directory structure. In production, use named volumes instead.

---

## Summary

| Feature | Volume | Bind Mount | tmpfs |
|---------|--------|-----------|-------|
| Managed by | Docker | You | System |
| Location | Docker area | Anywhere on host | RAM |
| Platform | All | All | Linux only |
| Best for | Production data | Development | Temporary data |
| Survives restart | Yes | Yes | No |
| Shareable | Yes | Yes | No |

| Command | What It Does |
|---------|-------------|
| `docker volume create <name>` | Create a volume |
| `docker volume ls` | List volumes |
| `docker volume inspect <name>` | Show volume details |
| `docker volume rm <name>` | Delete a volume |
| `docker volume prune` | Delete unused volumes |

---

**Next:** [Docker Networking Basics →](08-docker-networking.md)
