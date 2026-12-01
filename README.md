# pi-observability

Monitoring for a Raspberry Pi (and the apps on it, e.g. resume_builder).

## Stage 1 - Pi metrics (this stack)

| Component | Role |
|---|---|
| Node Exporter | Host CPU, memory, disk, network, temperature |
| cAdvisor | Per-container CPU/memory |
| Prometheus | Scrapes and stores metrics; evaluates `prometheus/alerts.yml` |
| Grafana | Dashboards (Node Exporter Full is pre-provisioned) |

### Run

```bash
cp .env.example .env
docker compose up -d          # Prometheus, Node Exporter, cAdvisor only
```

Grafana is **optional** (profile `grafana`). If you already run Grafana on the Pi, add a Prometheus
data source (`http://localhost:9090`) and import dashboard ID `1860` (Node Exporter Full).
To use the bundled Grafana instead (set `GRAFANA_ADMIN_PASSWORD` in `.env`, and stop or re-port any
Grafana already using port 3000):

```bash
docker compose --profile grafana up -d
```

- Grafana (bundled): http://localhost:3000 (dashboard: Pi > Node Exporter Full)
- Prometheus: http://localhost:9090 (localhost only)
- From your PC: `ssh -L 3000:localhost:3000 <pi-user>@<pi-ip>`, or set `GRAFANA_BIND=0.0.0.0` for LAN access.

Alert rules (temperature, memory, disk, CPU, target down) are visible in Prometheus > Alerts. Notifications (email/Telegram) are not configured yet.

## Roadmap

1. Pi metrics (this)
2. Arize Phoenix for LLM traces from resume_builder
3. Langfuse comparison
4. OTel Collector + Tempo + Loki for full traces and logs
