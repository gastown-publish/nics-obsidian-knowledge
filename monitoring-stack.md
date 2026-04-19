# Monitoring Stack

## Components

### vmagent
- Scraper that collects metrics from bot containers
- Sends to VictoriaMetrics

### VictoriaMetrics
- Time-series database
- URL: http://10.91.141.1:18429 (internal)
- Retention: 90 days (NOT 30 days - corrected)
- Stores: /var/lib/victorialmetrics-data

### Grafana
- Visualization dashboard
- URL: http://10.91.141.1:3000
- Default login: admin/admin
- Data source: VictoriaMetrics

## Metrics Endpoint

Each gasclaw container exposes /metrics endpoint:
- gasclaw-minimax: 10.91.141.1:18793/metrics
- gasclaw-dev: 10.91.141.1:18794/metrics
- gasclaw-gasskill: 10.91.141.1:18796/metrics
- gasclaw-context: 10.91.141.1:18797/metrics
- gasclaw-mgmt: 10.91.141.1:18798/metrics
- gasclaw-obsidian: 10.91.141.1:18799/metrics (but external access blocked)

## Health Check

All bots support /health endpoint returning:
```json
{"ok": true, "status": "live"}
```

## Alerting

- Cross-talk alerts: posted to management topic (921) when violations detected
- vmagent pushes to VictoriaMetrics
- Grafana dashboards available at http://10.91.141.1:3000