# Monitoring Stack: Grafana, Prometheus & PostgreSQL

This repository provides a simple **Docker Compose setup** for running a monitoring stack with:

- **Grafana** (visualization)
- **PostgreSQL** (Grafana backend database)
- **Prometheus** (metric collection)

---

## Project Structure
```
.
├── docker-compose.yml
└── prometheus.yml
```

---

## Getting Started
### 1. Install Requirements
Make sure you have the following installed:
- Docker
- Docker Compose

### 2. Start the Stack
Run:
```bash
docker compose up -d
```

### 3. Access Interfaces
| Service     | URL                     |
|-------------|--------------------------|
| Grafana     | http://localhost:3000    |
| Prometheus  | http://localhost:9090    |
| PostgreSQL  | localhost:5432           |

---

## Service Overview
### **Grafana**
Configured to use PostgreSQL as its primary storage backend.
- Port exposed: `3000`
- Environment variables define DB connection:
  - `GF_DATABASE_TYPE=postgres`
  - `GF_DATABASE_HOST=postgres:5432`
  - `GF_DATABASE_NAME=grafana`
  - `GF_DATABASE_USER=grafana`
  - `GF_DATABASE_PASSWORD=grafana`

### **PostgreSQL**
Used by Grafana to store dashboards, users, and settings.
- Port: `5432`
- Data is persisted in the `pgdata` volume.

### **Prometheus**
Prometheus collects metrics and stores them locally.
- Port: `9090`
- Configured via `prometheus.yml`
- Includes scrape configuration for Grafana at:
```
metrics_path: /metrics
static_configs:
  - targets:
      - grafana:3000
```

---

## Volumes
Docker volumes used:
- `pgdata` → PostgreSQL persistent storage
- `prometheus-storage` → Prometheus time-series database

---

## Stopping the Stack
To stop the containers:
```bash
docker compose down
```
To remove volumes as well:
```bash
docker compose down -v
```

---

## Notes
- Default Grafana login after startup: **admin/admin**
- Make sure to update all passwords before using in production.
- Modify `prometheus.yml` to add more scrape targets as needed.

