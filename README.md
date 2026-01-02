# Claude Code Monitoring Stack

A comprehensive monitoring solution for Claude Code telemetry using OpenTelemetry, Prometheus, Loki, and Grafana.

## Architecture

```
Claude Code → OTLP (4317/4318) → OpenTelemetry Collector
                                        ↓
                    ┌───────────────────┴───────────────────┐
                    ↓                                       ↓
              Prometheus (9090)                      Loki (3100)
                    └───────────────────┬───────────────────┘
                                        ↓
                                 Grafana (3000)
```

## What Each Service Does

**Prometheus** - Metrics Storage & Querying
- Stores time-series metrics: token counts, costs, sessions, tool usage, active time
- Powers dashboard stat panels and graphs
- Data persists in `./volumes/prometheus/`

**Loki** - Log Storage & Searching
- Stores structured logs: user prompts, API requests, tool decisions, errors
- Powers "User Prompts" panel and log viewer
- Data persists in `./volumes/loki/`

**Grafana** - Visualization Dashboard
- Web interface that queries Prometheus and Loki
- Displays all dashboard panels, metrics, and logs in one unified interface
- Stores dashboard configs and user settings in `./volumes/grafana/`
- Access at http://localhost:3000

**OpenTelemetry Collector** - Data Router
- Receives telemetry from Claude Code (OTLP protocol on ports 4317/4318)
- Routes metrics to Prometheus, logs to Loki
- Acts as a buffer and processor between Claude Code and storage backends

## Quick Start

### Prerequisites

- Docker Engine 20.10+
- Docker Compose 2.0+
- Claude Code CLI installed

### 1. Clone and Setup

```bash
cd /Users/seongbin/workspace/monitor_cc
cp .env.example .env
# Edit .env with your configuration
```

### 2. Create Required Directories

```bash
mkdir -p volumes/{prometheus,loki,tempo,grafana}
```

### 3. Start the Stack

```bash
docker-compose up -d
```

### 4. Verify Services

```bash
# Check all services are running
docker-compose ps

# View logs
docker-compose logs -f

# Check individual service health
curl http://localhost:13133/  # OTel Collector health
curl http://localhost:9090/-/healthy  # Prometheus
curl http://localhost:3100/ready  # Loki
curl http://localhost:3200/ready  # Tempo
curl http://localhost:3000/api/health  # Grafana
```

### 5. Configure Claude Code

```bash
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export OTEL_METRICS_EXPORTER=otlp
export OTEL_LOGS_EXPORTER=otlp
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
export OTEL_METRIC_EXPORT_INTERVAL=15000
export OTEL_LOGS_EXPORT_INTERVAL=5000
```

Or add to your shell profile (~/.bashrc, ~/.zshrc):

```bash
# Claude Code Telemetry
source /Users/seongbin/workspace/monitor_cc/.env
```

### 6. Access Grafana

1. Open http://localhost:3000
2. Login with admin/admin (or credentials from .env)
3. Navigate to Dashboards → Claude Code Monitoring

## Service Endpoints

| Service | URL | Purpose |
|---------|-----|---------|
| Grafana | http://localhost:3000 | Visualization dashboard |
| Prometheus | http://localhost:9090 | Metrics queries and exploration |
| Loki | http://localhost:3100 | Log queries (via Grafana) |
| OTLP gRPC | http://localhost:4317 | Claude Code telemetry endpoint |
| OTLP HTTP | http://localhost:4318 | Alternative telemetry endpoint |

## Available Metrics

Claude Code exports the following metrics via OTLP:

**Implemented on Dashboard:**
- `claude_code.session.count` - CLI sessions started
- `claude_code.token.usage` - Token consumption (input/output/cache)
- `claude_code.cost.usage` - USD cost by model
- `claude_code.lines_of_code.count` - Code modifications (added/removed)
- `claude_code.code_edit_tool.decision` - Tool usage statistics
- `claude_code.active_time.total` - Session duration

**Available but not yet implemented on dashboard:**
- `claude_code.commit.count` - Git commits created
- `claude_code.pull_request.count` - PRs created

## Available Events/Logs

- `claude_code.user_prompt` - User inputs with metadata
- `claude_code.tool_result` - Tool execution results
- `claude_code.api_request` - Claude API calls
- `claude_code.api_error` - API failures
- `claude_code.tool_decision` - Tool permission decisions

## Dashboard Panels

The pre-built Grafana dashboard includes 10 panels:

1. **Sessions (Last Hour)** - Count of CLI sessions
2. **Total Tokens (Last Hour)** - Token consumption sum
3. **Cost (Last Hour)** - USD cost in last hour
4. **Token Usage Rate by Type** - Input/output/cache breakdown over time
5. **Cost Rate by Model** - Spending by model over time
6. **Tool Usage (5min windows)** - Edit/Write/NotebookEdit decision counts
7. **Lines of Code Modified Rate** - Added/removed lines over time
8. **Token Distribution by Model (1h)** - Pie chart of token usage by model
9. **Top Sessions by Token Usage (1h)** - Table of highest consuming sessions
10. **Active Time Rate** - Session activity rate over time

## Configuration

### Adjusting Retention

Edit `docker-compose.yml`:

```yaml
# Prometheus retention
prometheus:
  command:
    - '--storage.tsdb.retention.time=60d'  # Change from 30d

# Loki retention
# Edit config/loki-config.yaml:
limits_config:
  retention_period: 60d

# Tempo retention
# Edit config/tempo-config.yaml:
compactor:
  compaction:
    block_retention: 168h  # 7 days
```

### Custom Resource Attributes

For multi-team organizations:

```bash
export OTEL_RESOURCE_ATTRIBUTES="team=platform,department=engineering,cost_center=eng-001"
```

### Separate Endpoints

For advanced setups with separate collectors:

```bash
export OTEL_EXPORTER_OTLP_METRICS_ENDPOINT=http://metrics-collector:4318
export OTEL_EXPORTER_OTLP_LOGS_ENDPOINT=http://logs-collector:4317
```

## Troubleshooting

### No data in Grafana

1. Verify Claude Code telemetry is enabled:
   ```bash
   env | grep CLAUDE_CODE
   env | grep OTEL
   ```

2. Check OTel Collector is receiving data:
   ```bash
   docker-compose logs otel-collector | grep -i "received"
   ```

3. Verify Prometheus is scraping:
   - Visit http://localhost:9090/targets
   - All targets should be "UP"

4. Check Loki ingestion:
   ```bash
   curl http://localhost:3100/loki/api/v1/label
   ```

### High resource usage

Adjust batch processing in `config/otel-collector-config.yaml`:

```yaml
processors:
  batch:
    timeout: 30s  # Increase from 10s
    send_batch_size: 2048  # Increase batch size
```

### Logs not appearing

1. Verify Loki datasource in Grafana
2. Check log labels match:
   ```bash
   curl http://localhost:3100/loki/api/v1/labels
   ```
3. Try query: `{service_name="claude-code"}`

## Maintenance

### Backup Data

```bash
# Backup all volumes
docker-compose down
tar -czf monitor-backup-$(date +%Y%m%d).tar.gz volumes/

# Restore
tar -xzf monitor-backup-YYYYMMDD.tar.gz
docker-compose up -d
```

### Update Services

```bash
docker-compose pull
docker-compose up -d
```

### Clean Old Data

```bash
# Stop services
docker-compose down

# Remove volumes (WARNING: deletes all data)
docker volume rm monitor_cc_prometheus-data monitor_cc_loki-data monitor_cc_tempo-data

# Restart
docker-compose up -d
```

## Advanced Topics

### Adding Alerting

Create `config/prometheus-alerts.yml`:

```yaml
groups:
  - name: claude_code_alerts
    interval: 30s
    rules:
      - alert: HighTokenUsage
        expr: rate(claude_code_token_usage_total[5m]) > 10000
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High token usage detected"
```

Update `config/prometheus.yml`:
```yaml
rule_files:
  - /etc/prometheus/alerts/*.yml
```

### Scaling

For high-volume deployments:

1. Use Prometheus remote write to scalable storage (Mimir, Thanos)
2. Deploy Loki in microservices mode
3. Use Tempo's distributed deployment
4. Add load balancer in front of OTel Collector

## Resources

- [Claude Code Monitoring Docs](https://code.claude.com/docs/en/monitoring-usage)
- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Loki](https://grafana.com/docs/loki/latest/)
- [Grafana Tempo](https://grafana.com/docs/tempo/latest/)

## License

MIT
