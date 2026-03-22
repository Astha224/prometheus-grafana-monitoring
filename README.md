# Prometheus & Grafana Monitoring Stack

A complete monitoring stack built with Prometheus, Grafana, and Alertmanager — running locally via Docker Compose.

## What this project covers

- Prometheus scraping system metrics via node_exporter
- PromQL queries for CPU, RAM and disk monitoring
- Alertmanager sending email alerts when thresholds are crossed
- Grafana dashboards with live graphs and color-coded thresholds
- Grafana template variables for multi-server monitoring
- Custom Python Flask app instrumented with Prometheus client library
- RED method dashboard (Rate, Errors, Duration) for app monitoring

## Stack

| Tool | Version | Purpose |
|---|---|---|
| Prometheus | Latest | Metrics collection and storage |
| Grafana | Latest | Dashboards and visualization |
| Alertmanager | Latest | Alert routing and notifications |
| node_exporter | Latest | System metrics (CPU, RAM, disk) |
| Python Flask | 3.x | Sample instrumented application |

## Project structure
```
prometheus-lab/
├── docker-compose.yml       # All services in one file
├── prometheus.yml           # Scrape configs and alert rules
├── alert.rules.yml          # Alerting rules
├── alertmanager.yml.example # Alertmanager config template
└── myapp/
    └── app.py               # Python app with custom metrics
```

## Quick start

1. Clone the repo
2. Copy alertmanager config and fill in your credentials
```bash
cp alertmanager.yml.example alertmanager.yml
```
3. Start everything
```bash
docker compose up -d
```
4. Open the UIs
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000 (admin/admin)
- Alertmanager: http://localhost:9093
- App metrics: http://localhost:5001/metrics

## Key PromQL queries
```promql
# CPU usage %
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# RAM usage %
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100

# App request rate
rate(http_requests_total[5m])

# App error rate
rate(http_requests_total{status="500"}[5m])

# App avg latency
rate(http_request_duration_seconds_sum[5m]) / rate(http_request_duration_seconds_count[5m])
```

## Alerting

Alerts are configured to fire when:
- RAM usage exceeds 10% for 1 minute
- Notifications sent via email through Alertmanager and Grafana

## What I learned

- Prometheus pull model vs push model
- Difference between counters and gauges
- PromQL — rate(), aggregations, label filtering
- Setting up end-to-end alerting pipeline
- Grafana dashboard design and template variables
- Instrumenting a Python app with custom metrics
- RED method for service monitoring
