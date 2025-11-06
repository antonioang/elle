# WL Light

Lightweight logging stack based on Grafana Loki, Promtail, and Grafana. A lightweight alternative to Elasticsearch/Kibana/Filebeat for collecting and visualizing logs from Docker containers.

## Features

- **Lightweight**: ~200MB RAM vs ~1GB+ for Elasticsearch
- **Fast**: Quick startup and efficient queries with LogQL
- **Efficient**: Indexes only metadata, not full content
- **Complete**: Includes API for programmatic log access

## Quick Start

```bash
# Configure environment variables
cp .env.example .env
# Edit .env with your domains and credentials

# Start the stack
docker-compose up -d
```

### Required environment variables
- `GRAFANA_DOMAIN` - Grafana domain
- `GRAFANA_ADMIN_PASSWORD` - Admin password
- `WL_API_DOMAIN` - Log API domain
- `API_TOKEN` - API authentication token

### Access
- **Grafana**: `https://${GRAFANA_DOMAIN}`
- **Loki API**: `http://localhost:3100`
- **WL API**: `https://${WL_API_DOMAIN}`

## LogQL Queries

```logql
# Container logs
{container="wl-api-light"}

# Filter by errors
{container="wl-api-light"} |= "error"

# Parse JSON and filter by level
{container="wl-api-light"} | json | level="error"
```

## Configuration

- **Retention**: 30 days (configurable in `loki/loki-config.yml`)
- **Log collection**: Automatic from all Docker containers
- **Parsing**: Automatic JSON parsing when available
- **Labels**: Docker Compose metadata included automatically
