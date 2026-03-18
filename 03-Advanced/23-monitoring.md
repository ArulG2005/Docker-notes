# Monitoring & Observability

## Why Monitor Docker Containers?

Without monitoring, you're flying blind:
- You won't know when a container is about to run out of memory.
- You can't identify performance bottlenecks.
- You won't be alerted when services go down.
- You can't plan capacity.

Monitoring means collecting **metrics**, **logs**, and **traces** from your containers.

---

## The Three Pillars of Observability
k
| Pillar | What It Tells You | Tools |
|--------|-------------------|-------|
| **Metrics** | CPU, memory, network, disk usage | Prometheus, cAdvisor, Grafana |
| **Logs** | What happened inside your app | ELK Stack, Loki, Fluentd |
| **Traces** | Request flow across services | Jaeger, Zipkin |

---

## 1. Built-in Docker Monitoring

### docker stats

```bash
# Real-time resource usage for ALL containers
docker stats

# Specific containers
docker stats web db cache

# One-time snapshot
docker stats --no-stream

# Custom format
docker stats --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.NetIO}}"
```

Output:
```
NAME    CPU %    MEM USAGE / LIMIT    NET I/O
web     0.5%     64MiB / 512MiB       1.5kB / 500B
db      2.1%     256MiB / 2GiB        10kB / 5kB
cache   0.1%     32MiB / 256MiB       2kB / 1kB
```

### docker events

```bash
# Stream all Docker events
docker events

# Filter events
docker events --filter type=container
docker events --filter event=die
docker events --filter container=web
```

### Health Checks

```bash
# Check health status
docker inspect --format='{{.State.Health.Status}}' web

# Get health check results
docker inspect --format='{{json .State.Health}}' web | python3 -m json.tool
```

---

## 2. Prometheus + Grafana Stack

This is the most popular monitoring stack for Docker.

### Architecture

```
┌────────┐     ┌────────────┐     ┌─────────┐
│ Docker │────▶│ cAdvisor   │────▶│Prometheus│────▶ Grafana
│Containers│    │(metrics    │     │(storage  │     (dashboards)
│          │    │ collector) │     │ & alerts)│
└────────┘     └────────────┘     └─────────┘
```

### Complete Docker Compose Setup

```yaml
# docker-compose.monitoring.yml
services:
  # Collects container metrics
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    ports:
      - "8081:8080"
    restart: unless-stopped

  # Stores metrics and handles alerts
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    ports:
      - "9090:9090"
    restart: unless-stopped

  # Visualizes metrics in dashboards
  grafana:
    image: grafana/grafana:latest
    volumes:
      - grafana-data:/var/lib/grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin123
    restart: unless-stopped

  # Exports host metrics
  node-exporter:
    image: prom/node-exporter:latest
    ports:
      - "9100:9100"
    restart: unless-stopped

volumes:
  prometheus-data:
  grafana-data:
```

### prometheus.yml

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "cadvisor"
    static_configs:
      - targets: ["cadvisor:8080"]

  - job_name: "node-exporter"
    static_configs:
      - targets: ["node-exporter:9100"]
```

### Setting Up Grafana

1. Open `http://localhost:3000`
2. Login: admin / admin123
3. Add Prometheus as a data source: `http://prometheus:9090`
4. Import a dashboard: Search for "Docker" in Grafana dashboard library (ID: 893)

---

## 3. Centralized Logging with Loki

Loki is a lightweight log aggregation system by Grafana Labs.

```yaml
services:
  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"
    volumes:
      - loki-data:/loki
    restart: unless-stopped

  promtail:
    image: grafana/promtail:latest
    volumes:
      - /var/log:/var/log:ro
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - ./promtail-config.yml:/etc/promtail/config.yml
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
    restart: unless-stopped

volumes:
  loki-data:
  grafana-data:
```

### Using Docker Logging Driver for Loki

```bash
# Install Loki Docker logging plugin
docker plugin install grafana/loki-docker-driver:latest --alias loki --grant-all-permissions

# Run containers with Loki logging
docker run -d \
  --log-driver=loki \
  --log-opt loki-url="http://localhost:3100/loki/api/v1/push" \
  --log-opt loki-batch-size=100 \
  my-app
```

---

## 4. Application Metrics

### Expose Custom Metrics

Add a `/metrics` endpoint to your application for Prometheus to scrape.

**Node.js example (using prom-client):**
```javascript
const client = require('prom-client');

// Collect default metrics (CPU, memory, etc.)
client.collectDefaultMetrics();

// Custom metric
const httpRequests = new client.Counter({
  name: 'http_requests_total',
  help: 'Total HTTP requests',
  labelNames: ['method', 'path', 'status'],
});

app.use((req, res, next) => {
  res.on('finish', () => {
    httpRequests.inc({ method: req.method, path: req.path, status: res.statusCode });
  });
  next();
});

// Metrics endpoint
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', client.register.contentType);
  res.end(await client.register.metrics());
});
```

---

## 5. Alerting

### Prometheus Alerting Rules

```yaml
# alert-rules.yml
groups:
  - name: container-alerts
    rules:
      - alert: ContainerHighCPU
        expr: rate(container_cpu_usage_seconds_total[5m]) > 0.8
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Container {{ $labels.name }} high CPU usage"

      - alert: ContainerHighMemory
        expr: container_memory_usage_bytes / container_spec_memory_limit_bytes > 0.85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Container {{ $labels.name }} using >85% memory"

      - alert: ContainerDown
        expr: absent(container_last_seen{name="web"})
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Container web is down"
```

### Alertmanager

```yaml
# Add to your monitoring stack
services:
  alertmanager:
    image: prom/alertmanager:latest
    volumes:
      - ./alertmanager.yml:/etc/alertmanager/alertmanager.yml
    ports:
      - "9093:9093"
```

**alertmanager.yml:**
```yaml
route:
  receiver: 'slack'

receivers:
  - name: 'slack'
    slack_configs:
      - api_url: 'https://hooks.slack.com/services/your/webhook/url'
        channel: '#alerts'
        text: '{{ .CommonAnnotations.summary }}'
```

---

## 6. Key Metrics to Monitor

| Metric | Why It Matters | Alert When |
|--------|---------------|------------|
| CPU usage | Performance | > 80% for 5 min |
| Memory usage | Stability (OOM risk) | > 85% of limit |
| Container restarts | Reliability | > 3 in 10 min |
| Network I/O | Throughput | Unusual spikes |
| Disk I/O | Storage performance | High latency |
| Response time | User experience | > 500ms p95 |
| Error rate | Application health | > 1% of requests |
| Container count | Scaling awareness | Unexpected changes |

---

## 7. Quick Health Dashboard Script

For simple setups without Prometheus/Grafana:

```bash
#!/bin/bash
# health-check.sh - Simple container health dashboard

echo "=== Container Health Dashboard ==="
echo ""

echo "--- Running Containers ---"
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
echo ""

echo "--- Resource Usage ---"
docker stats --no-stream --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.MemPerc}}"
echo ""

echo "--- Disk Usage ---"
docker system df
echo ""

echo "--- Recent Events (last 5 min) ---"
docker events --since 5m --until 0s 2>/dev/null || echo "No recent events"
```

---

## Summary

| Tool | Purpose | Complexity |
|------|---------|------------|
| `docker stats` | Quick resource view | Simple |
| cAdvisor | Container metrics collector | Easy |
| Prometheus | Metrics storage & alerting | Medium |
| Grafana | Visualization dashboards | Medium |
| Loki | Log aggregation | Medium |
| Alertmanager | Alert routing | Medium |
| Jaeger | Distributed tracing | Advanced |

### Recommended Starting Point

1. Start with `docker stats` and health checks.
2. Add cAdvisor + Prometheus + Grafana for metrics.
3. Add Loki for centralized logging.
4. Add alerting rules as you learn what to watch for.

---

**Next:** [Real-World Project Examples →](24-real-world-projects.md)
