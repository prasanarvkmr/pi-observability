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

## Stage 2 - Container logs (Loki + Alloy)

Alloy reads every Docker container's stdout via the Docker socket and ships it to Loki (14-day retention, localhost:3100).
JSON log lines (resume_builder's) get a `level` label; everything else is parsed at query time.

Add a Loki data source in your Grafana (`http://localhost:3100`), then in Explore try:

```logql
{container="resume_builder"} | json                                  # all app events
{container="resume_builder"} | json | outcome != "ok"                # failed model attempts
{container="resume_builder"} | json | outcome="rate_limited"         # 429s
{container="resume_builder"} | json | event="llm_attempt_ok" | line_format "{{.step}} {{.model}} {{.latency_ms}}ms"
sum by (model) (count_over_time({container="resume_builder"} | json | outcome="model_not_found" [24h]))
```

Replace `resume_builder` with the real container name (`docker ps`). Alloy mounts the Docker socket read-only; treat it as privileged.

### Dashboard

`grafana/dashboards/resume-builder-llm.json` shows successful/failed/429/fallback counts, attempts by model and outcome, latency and tokens per model, and the latest failures.
The bundled Grafana loads it automatically. For your own Grafana: **Dashboards > New > Import > Upload JSON file**, then pick your Loki data source in the dropdown at the top.
If the container is not named `resume_builder`, change the **container** box at the top of the dashboard.

## Roadmap

1. Pi metrics (this)
2. Arize Phoenix for LLM traces from resume_builder
3. Langfuse comparison
4. OTel Collector + Tempo + Loki for full traces and logs
