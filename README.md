# Monitor Logger

Collects Prometheus metrics from monitored hosts (Linux, macOS, Windows) and stores them in SQLite for historical analysis. Runs periodically on the Prometheus server to create metric snapshots.

## Features

- **Multi-OS Support**: Adapts metric queries for Linux/macOS and Windows targets
- **Automatic Target Discovery**: Discovers hosts from Prometheus service configuration
- **Smart Filtering**: Excludes virtual/internal network interfaces (Docker, Loopback, Teredo, etc.)
- **Health Tracking**: Records host up/down status alongside metrics
- **Efficient Storage**: SQLite with composite indexes on (host, time) and (instance, time)

## Metrics Collected

| Metric | Description |
|--------|-------------|
| CPU % | CPU utilization percentage |
| Memory % | Memory usage percentage |
| Disk % | Disk usage percentage |
| Network I/O | Bytes sent/received per interface |
| Load Average | System load (Linux/macOS only) |
| Host Health | Up/down status per target |

## Usage

```bash
python3 collect_metrics.py \
  --prometheus-url http://127.0.0.1:9090 \
  --db-path /home/$USER/monitor-logger/data/metrics.db
```

## Requirements

- Python 3 (standard library only — sqlite3, urllib, json)
- Access to a running Prometheus instance

## Database Schema

The main table `host_metrics` stores one row per host per collection cycle with a composite primary key on `(collected_at_utc, instance)`, plus indexes on `(host, time)` and `(instance, time)` for fast queries.
