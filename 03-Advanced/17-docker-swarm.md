# Docker Swarm

## What is Docker Swarm?

Docker Swarm is Docker's built-in **container orchestration** tool. It lets you manage a cluster of Docker hosts as a single system, handling:

- Running containers across multiple machines
- Automatic load balancing
- Rolling updates with zero downtime
- Self-healing (restarts failed containers)
- Service scaling

---

## Key Concepts

| Concept | Meaning |
|---------|---------|
| **Swarm** | A cluster of Docker machines working together |
| **Node** | A single Docker machine in the Swarm |
| **Manager node** | Controls the Swarm, schedules tasks |
| **Worker node** | Runs the actual containers |
| **Service** | A definition of what to run (image, replicas, ports) |
| **Task** | A single container instance of a service |
| **Stack** | A group of services deployed together (like Compose) |

```
┌──────────────── Docker Swarm ────────────────┐
│                                               │
│  ┌─────────────┐  ┌─────────────────────────┐│
│  │  Manager    │  │     Worker Nodes         ││
│  │  Node       │  │                          ││
│  │             │  │  ┌─────┐ ┌─────┐ ┌─────┐││
│  │  Schedules  │──│  │Task1│ │Task2│ │Task3│││
│  │  tasks      │  │  └─────┘ └─────┘ └─────┘││
│  │             │  │                          ││
│  └─────────────┘  └─────────────────────────┘│
└───────────────────────────────────────────────┘
```

---

## Setting Up a Swarm

### Initialize the Swarm (on the Manager Node)

```bash
# Initialize a Swarm on this machine
docker swarm init

# Output:
# Swarm initialized: current node is now a manager.
# To add a worker to this swarm, run the following command:
#   docker swarm join --token SWMTKN-1-xxx 192.168.1.100:2377
```

### Add Worker Nodes

On each worker machine, run the join command from the init output:

```bash
docker swarm join --token SWMTKN-1-xxx 192.168.1.100:2377
```

### Get the Join Token Again

```bash
# Worker token
docker swarm join-token worker

# Manager token
docker swarm join-token manager
```

### View Nodes

```bash
docker node ls

# Output:
# ID           HOSTNAME    STATUS   AVAILABILITY   MANAGER STATUS
# abc123 *     manager1    Ready    Active         Leader
# def456       worker1     Ready    Active
# ghi789       worker2     Ready    Active
```

---

## Creating Services

Services are the primary way to run containers in Swarm.

### Create a Simple Service

```bash
# Create a service with 3 replicas
docker service create \
  --name web \
  --replicas 3 \
  --publish 8080:80 \
  nginx:alpine
```

Docker distributes the 3 replicas across available nodes automatically.

### List Services

```bash
docker service ls

# Output:
# ID          NAME   MODE        REPLICAS   IMAGE
# abc123      web    replicated  3/3        nginx:alpine
```

### View Service Details

```bash
# See where tasks are running
docker service ps web

# Output:
# ID        NAME    IMAGE          NODE       STATE
# abc123    web.1   nginx:alpine   manager1   Running
# def456    web.2   nginx:alpine   worker1    Running
# ghi789    web.3   nginx:alpine   worker2    Running

# Full service details
docker service inspect web
```

### View Service Logs

```bash
docker service logs web
docker service logs -f web
```

---

## Scaling Services

```bash
# Scale to 5 replicas
docker service scale web=5

# Scale multiple services
docker service scale web=5 api=3

# Scale to zero (stop without removing)
docker service scale web=0
```

---

## Updating Services (Rolling Updates)

```bash
# Update the image
docker service update --image nginx:1.25 web

# Update with rolling update config
docker service update \
  --image nginx:1.25 \
  --update-parallelism 2 \
  --update-delay 10s \
  web
```

| Parameter | Meaning |
|-----------|---------|
| `--update-parallelism` | How many tasks to update at once |
| `--update-delay` | Wait time between batches |
| `--update-failure-action` | What to do on failure (pause/continue/rollback) |

### Rollback

```bash
# Rollback to the previous version
docker service rollback web
```

---

## Deploying Stacks (Compose for Swarm)

Stacks use the same `docker-compose.yml` format but deploy to the Swarm.

### Stack File

```yaml
# stack.yml
version: "3.8"

services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure
    networks:
      - webnet

  visualizer:
    image: dockersamples/visualizer
    ports:
      - "9000:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    deploy:
      placement:
        constraints:
          - node.role == manager

networks:
  webnet:
```

### Deploy and Manage Stacks

```bash
# Deploy a stack
docker stack deploy -c stack.yml myapp

# List stacks
docker stack ls

# List services in a stack
docker stack services myapp

# List tasks in a stack
docker stack ps myapp

# Remove a stack
docker stack rm myapp
```

---

## Swarm Networking

Swarm creates an **overlay network** that spans all nodes, so containers on different machines can communicate by name.

```bash
# Create an overlay network
docker network create --driver overlay my-overlay

# Services on the same overlay network can find each other by name
docker service create --name api --network my-overlay my-api
docker service create --name db --network my-overlay postgres:15
# api can connect to "db" across different nodes
```

### Ingress Network

Swarm has a built-in **ingress network** for routing. When you publish a port (`-p 8080:80`), any node in the swarm can receive traffic on that port, and Swarm routes it to a container running the service — even if it's on a different node.

```
Client → any-node:8080 → Swarm routing mesh → container (could be on any node)
```

---

## Placement Constraints

Control where services run:

```yaml
deploy:
  placement:
    constraints:
      - node.role == manager           # Only on manager nodes
      - node.role == worker            # Only on worker nodes
      - node.hostname == worker1       # Only on specific node
      - node.labels.region == us-east  # Custom label
```

### Add Labels to Nodes

```bash
docker node update --label-add region=us-east worker1
docker node update --label-add ssd=true worker2
```

---

## Docker Secrets in Swarm

```bash
# Create a secret
echo "my_db_password" | docker secret create db_pass -

# Use the secret in a service
docker service create \
  --name db \
  --secret db_pass \
  -e POSTGRES_PASSWORD_FILE=/run/secrets/db_pass \
  postgres:15

# List secrets
docker secret ls

# Remove a secret
docker secret rm db_pass
```

---

## Drain a Node (Maintenance)

```bash
# Stop scheduling new tasks on a node
docker node update --availability drain worker1

# Tasks are moved to other available nodes

# Bring it back
docker node update --availability active worker1
```

---

## Leaving the Swarm

```bash
# Worker leaves
docker swarm leave

# Manager leaves (must be forced if it's the last manager)
docker swarm leave --force
```

---

## Swarm vs Kubernetes

| Feature | Docker Swarm | Kubernetes |
|---------|-------------|------------|
| Complexity | Simple, easy to learn | Complex, steep learning curve |
| Setup | Built into Docker, one command | Separate installation |
| Scaling | Good for small/medium | Best for large scale |
| Community | Smaller | Very large |
| Features | Essential orchestration | Full-featured platform |
| Best for | Small teams, simpler deployments | Enterprise, complex architectures |

---

## Practical Exercise (Single Machine)

You can run Swarm on a single machine for learning:

```bash
# 1. Initialize Swarm
docker swarm init

# 2. Create a service
docker service create --name demo --replicas 3 -p 8080:80 nginx:alpine

# 3. Check it
docker service ls
docker service ps demo

# 4. Scale up
docker service scale demo=5

# 5. Update image
docker service update --image nginx:latest demo

# 6. Rollback
docker service rollback demo

# 7. Clean up
docker service rm demo
docker swarm leave --force
```

---

## Summary

| Command | What It Does |
|---------|-------------|
| `docker swarm init` | Initialize a Swarm |
| `docker swarm join` | Join an existing Swarm |
| `docker node ls` | List nodes |
| `docker service create` | Create a service |
| `docker service ls` | List services |
| `docker service ps <svc>` | List tasks of a service |
| `docker service scale <svc>=N` | Scale a service |
| `docker service update` | Update a service |
| `docker service rollback` | Rollback to previous version |
| `docker stack deploy` | Deploy a stack |
| `docker stack rm` | Remove a stack |

---

**Next:** [Docker Security Best Practices →](18-docker-security.md)
