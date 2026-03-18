# Docker Networking Basics

## Why Does Networking Matter?

In real applications, containers need to talk to each other:
- A web app needs to connect to a database
- An API gateway needs to route to backend services
- A frontend container needs to call an API container

Docker networking makes this possible while keeping containers isolated and secure.

---

## Docker Network Types

Docker comes with three built-in network types:

| Network Type | Purpose | When to Use |
|-------------|---------|-------------|
| **bridge** | Default isolated network | Most use cases, connecting containers |
| **host** | Shares the host's network | When you need maximum performance |
| **none** | No networking | Complete network isolation |

---

## The Default Bridge Network

When you install Docker, it creates a default network called `bridge`. All containers join this network unless you specify otherwise.

```bash
# List all networks
docker network ls

# Output:
# NETWORK ID     NAME      DRIVER    SCOPE
# abc123def456   bridge    bridge    local
# def456ghi789   host      host      local
# ghi789jkl012   none      null      local
```

### Problem with the Default Bridge

Containers on the default bridge can talk to each other using **IP addresses**, but NOT using **container names**.

```bash
# Run two containers on default bridge
docker run -d --name container1 nginx
docker run -d --name container2 nginx

# Get IP of container1
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container1
# Output: 172.17.0.2

# From container2, you can ping by IP but NOT by name
docker exec container2 ping 172.17.0.2    # Works
docker exec container2 ping container1     # Fails!
```

This is a problem because IP addresses can change when containers restart.

---

## Custom Bridge Networks (Recommended)

Custom bridge networks solve this problem by providing **automatic DNS resolution** — containers can reach each other by name.

### Create a Custom Network

```bash
# Create a custom network
docker network create my-network

# See it in the list
docker network ls
```

### Run Containers on the Custom Network

```bash
# Run containers on your custom network
docker run -d --name web --network my-network nginx
docker run -d --name api --network my-network nginx

# Now they can reach each other BY NAME!
docker exec web ping api          # Works!
docker exec api ping web          # Works!
```

### Connect a Running Container to a Network

```bash
# Connect an existing container to a network
docker network connect my-network existing-container

# Disconnect from a network
docker network disconnect my-network existing-container
```

---

## Real-World Example: Web App + Database

This is the most common networking scenario:

```bash
# 1. Create a network
docker network create webapp-net

# 2. Run a MySQL database
docker run -d \
  --name db \
  --network webapp-net \
  -e MYSQL_ROOT_PASSWORD=secret \
  -e MYSQL_DATABASE=myapp \
  -v db-data:/var/lib/mysql \
  mysql:8

# 3. Run a web app that connects to the database
docker run -d \
  --name web \
  --network webapp-net \
  -p 8080:80 \
  -e DB_HOST=db \
  -e DB_PORT=3306 \
  my-web-app
```

In the web app's configuration, you just use `db` as the hostname — Docker resolves it to the database container's IP address automatically.

```
┌──────────────────── webapp-net ────────────────────┐
│                                                     │
│   ┌───────────┐         ┌───────────┐              │
│   │    web    │────────▶│    db     │              │
│   │ port 80   │  "db"   │ port 3306 │              │
│   └───────────┘         └───────────┘              │
│        │                                            │
└────────┼────────────────────────────────────────────┘
         │
    -p 8080:80
         │
    ┌────▼─────┐
    │ Host:8080│
    └──────────┘
```

---

## Port Mapping Explained

Containers have their own network — their ports are not accessible from outside by default.

```bash
# Map port: -p <host-port>:<container-port>
docker run -d -p 8080:80 nginx
```

### Common Port Mapping Patterns

```bash
# Single port
docker run -d -p 8080:80 nginx

# Multiple ports
docker run -d -p 8080:80 -p 8443:443 nginx

# Bind to a specific interface
docker run -d -p 127.0.0.1:8080:80 nginx    # Only accessible from localhost

# Random host port
docker run -d -p 80 nginx

# Check which port was assigned
docker port <container-name>
```

---

## Host Network Mode

In host mode, the container shares the host's network directly. No port mapping needed.

```bash
docker run -d --network host nginx
```

Now nginx is directly accessible on `http://localhost:80` without `-p` mapping.

**When to use host networking:**
- When you need maximum network performance (no overhead)
- When the app needs to bind to many ports

**Limitations:**
- Only works on Linux (on Mac/Windows, it runs inside the Docker VM)
- Less isolation — port conflicts possible
- Only one container can use a given port

---

## None Network Mode

Completely disables networking for a container.

```bash
docker run -d --network none my-app
```

The container has no network access at all — no internet, no communication with other containers.

**When to use:**
- Security-sensitive workloads
- Batch processing that doesn't need network

---

## Inspecting Networks

```bash
# See detailed info about a network
docker network inspect my-network
```

This shows:
- Network configuration (subnet, gateway)
- All containers connected to the network
- IP addresses assigned to each container

```json
{
    "Name": "my-network",
    "Driver": "bridge",
    "IPAM": {
        "Config": [
            {
                "Subnet": "172.20.0.0/16",
                "Gateway": "172.20.0.1"
            }
        ]
    },
    "Containers": {
        "abc123...": {
            "Name": "web",
            "IPv4Address": "172.20.0.2/16"
        },
        "def456...": {
            "Name": "db",
            "IPv4Address": "172.20.0.3/16"
        }
    }
}
```

---

## Network Isolation

Containers on different networks **cannot communicate** with each other. This is a useful security feature.

```bash
# Create two separate networks
docker network create frontend-net
docker network create backend-net

# Web server on frontend network
docker run -d --name web --network frontend-net -p 8080:80 nginx

# Database on backend network
docker run -d --name db --network backend-net mysql:8

# API on BOTH networks (it bridges frontend and backend)
docker run -d --name api --network frontend-net my-api
docker network connect backend-net api

# Result:
# web ←→ api ←→ db
# web ✗ db (can't communicate directly)
```

```
┌── frontend-net ──┐    ┌── backend-net ──┐
│                   │    │                  │
│  ┌─────┐ ┌─────┐ │    │ ┌─────┐         │
│  │ web │ │ api │──┼────┼─│ api │ ┌─────┐ │
│  └─────┘ └─────┘ │    │ └─────┘ │ db  │ │
│                   │    │         └─────┘ │
└───────────────────┘    └─────────────────┘
```

---

## Cleaning Up Networks

```bash
# Remove a specific network (must have no containers connected)
docker network rm my-network

# Remove all unused networks
docker network prune
```

---

## Practical Exercise

```bash
# 1. Create a custom network
docker network create test-net

# 2. Run a container named "server"
docker run -d --name server --network test-net nginx:alpine

# 3. Run another container and test DNS resolution
docker run --rm --network test-net alpine ping -c 3 server

# 4. Inspect the network
docker network inspect test-net

# 5. Clean up
docker rm -f server
docker network rm test-net
```

---

## Summary

| Network Type | DNS Support | Isolation | Performance | Use Case |
|-------------|-------------|-----------|-------------|----------|
| Default bridge | No (IP only) | Yes | Good | Quick tests |
| Custom bridge | Yes (by name) | Yes | Good | Most apps |
| Host | N/A | No | Best | Performance-critical |
| None | N/A | Full | N/A | Security-critical |

| Command | What It Does |
|---------|-------------|
| `docker network ls` | List networks |
| `docker network create <name>` | Create a network |
| `docker network inspect <name>` | Show network details |
| `docker network connect <net> <container>` | Connect container to network |
| `docker network disconnect <net> <container>` | Disconnect from network |
| `docker network rm <name>` | Remove a network |
| `docker network prune` | Remove unused networks |

---

**Next:** [Docker Compose →](../02-Intermediate/09-docker-compose.md)
