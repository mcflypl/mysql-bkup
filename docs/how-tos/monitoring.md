---
title: Monitoring with Prometheus
layout: default
parent: How Tos
nav_order: 15
---

# Monitoring with Prometheus

In scheduled mode, mysql-bkup can serve its state in the Prometheus text format, to graph backup durations and sizes, follow retention and alert when backups stop.

```yaml
services:
  mysql-bkup:
    image: jkaninda/mysql-bkup
    command: backup --storage s3
    environment:
      - BACKUP_CRON_EXPRESSION=*/30 * * * *
      - METRICS_ADDR=:9090
      - TZ=Europe/Warsaw
      # ... database and storage settings
    expose:
      - "9090"
```

`METRICS_ADDR` makes the daemon listen on that address with two endpoints:

| Endpoint | Answers |
|---|---|
| `/metrics` | the metrics below |
| `/healthz` | `200 ok` while the last run succeeded and the last success is recent (two schedule periods plus 10 minutes), `503` with the reason otherwise |

The endpoints have no authentication. Do not publish the port outside the network Prometheus scrapes from.

---

## Metrics

Labels: `target` is the database (or `all_databases` for `--all-in-one`). `storage` is the storage location as printed in the logs (`s3://bucket/path`, `/backup`), except in `bkup_copy_failures_total`, where it is the position of the extra storage in the configuration file (`storage-1`, `storage-2`, ...), known even when the storage cannot be opened.

| Metric | Type | Labels | Meaning |
|---|---|---|---|
| `bkup_last_status` | gauge | target | 1 when the last attempt succeeded, 0 when it failed; absent until the first run after a start |
| `bkup_last_run_timestamp_seconds` | gauge | target | time of the last attempt |
| `bkup_last_success_timestamp_seconds` | gauge | target | time of the last successful backup |
| `bkup_last_duration_seconds` | gauge | target | duration of the last attempt |
| `bkup_last_size_bytes` | gauge | target | stored size of the last successful backup |
| `bkup_last_raw_size_bytes` | gauge | target | size of the dump before compression and encryption |
| `bkup_in_progress` | gauge | target | 1 while a backup of the target runs |
| `bkup_failures_total` | counter | target | failed backups |
| `bkup_runs_total` | counter | status | backups by `success` / `failure` |
| `bkup_retention_deleted_total` | counter | target | backups deleted by retention |
| `bkup_retention_failures_total` | counter | target | retention passes that failed |
| `bkup_stored_backups` | gauge | target, storage | backups kept in the storage, from the backup index |
| `bkup_stored_bytes` | gauge | target, storage | their total size |
| `bkup_oldest_backup_timestamp_seconds` | gauge | target, storage | time of the oldest backup kept |
| `bkup_copy_failures_total` | counter | storage | failed copies to [extra storages](mutli-backup.md) |
| `bkup_skipped_runs_total` | counter | | scheduled runs skipped because the previous one was still running |
| `bkup_next_run_timestamp_seconds` | gauge | | time of the next scheduled run |
| `bkup_schedule_interval_seconds` | gauge | | period of the cron schedule |
| `bkup_build_info` | gauge | tool, version | always 1 |

At start, the daemon reads the backup index of every storage, so the last success, its duration and size, and the stored backups of the databases it backs up are known before the first run and a restart leaves no gap in the graphs. Databases that are no longer backed up are left out, even if the index still keeps their backups. The `bkup_stored_*` metrics need the backup index (`BACKUP_INDEX=true`, the default).

---

## Prometheus

```yaml
scrape_configs:
  - job_name: mysql-bkup
    static_configs:
      - targets: ["mysql-bkup:9090"]
```

[`examples/prometheus/mysql-bkup.rules.yml`](https://github.com/jkaninda/mysql-bkup/blob/main/examples/prometheus/mysql-bkup.rules.yml) holds alerting rules for:

- a failed backup, and no successful backup for two schedule periods;
- a backup running for over an hour, runs skipped because a dump outlasted the schedule period, and dumps taking over half of it;
- failing retention or copies to extra storages;
- the daemon not being scraped at all.

```yaml
rule_files:
  - /etc/prometheus/rules/mysql-bkup.rules.yml
```

Useful queries:

```promql
# Time since the last successful backup
time() - bkup_last_success_timestamp_seconds

# Compression ratio of the last backup
bkup_last_size_bytes / bkup_last_raw_size_bytes

# Database growth over a week
delta(bkup_last_raw_size_bytes[7d])
```

---

## Grafana

Import [`examples/grafana/mysql-bkup-dashboard.json`](https://github.com/jkaninda/mysql-bkup/blob/main/examples/grafana/mysql-bkup-dashboard.json) (Dashboards → New → Import). It shows the status, time since the last success, duration against the schedule period, stored and raw size, what retention keeps in each storage, and failures, deletions, skipped runs and running backups over time.
