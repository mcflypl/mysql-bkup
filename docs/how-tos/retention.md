---
title: Retention policies
layout: default
parent: How Tos
nav_order: 14
---

# Retention Policies

Retention runs after every successful backup and deletes old backups of the same name from the storage. It only touches backups recorded in the backup index, and it never deletes the newest backup.

There are two ways to configure it:

| Setting | Keeps |
|---|---|
| `BACKUP_RETENTION_DAYS` / `BACKUP_RETENTION_COUNT` | everything younger than N days and/or the newest N backups |
| `BACKUP_RETENTION_POLICY` | age tiers, thinning backups out as they get older |

The two cannot be combined: setting the policy together with `DAYS` or `COUNT` is a configuration error.

---

## Tiered policy

```
BACKUP_RETENTION_POLICY=30d:all,1y:daily,5y:monthly,forever:yearly
```

The policy is a comma-separated list of `AGE:GRAIN` tiers, read from left to right. Each tier covers backups younger than its age that are not covered by an earlier tier, and keeps the newest backup of every period of its grain:

- backups up to 30 days old are all kept;
- from 30 days to 1 year, the last backup of each day;
- from 1 to 5 years, the last backup of each month;
- older than 5 years, the last backup of each year.

| Part | Values |
|---|---|
| `AGE` | a number followed by `h` (hours), `d` (days), `w` (weeks), `m` (calendar months) or `y` (years); `forever` for a last tier without limit |
| `GRAIN` | `all`, `hourly`, `daily`, `weekly` (ISO weeks, Monday to Sunday), `monthly`, `yearly` |

Rules:

- Without a trailing `forever` tier, backups older than the last age are deleted.
- Ages must grow from left to right, and a tier may not keep more than the tier before it (`30d:daily,1y:all` is rejected).
- Days, weeks, months and years are calendar periods in the container's time zone. Set `TZ` (for example `TZ=Europe/Warsaw`) so that "the last backup of the day" is the last one before your local midnight.
- An invalid policy, including one of an extra storage, stops the container at start with exit code 2 instead of failing on the first run.
- Ages are limited to 1000 years; use `forever` beyond that.

### Examples

Half-hourly dumps kept for a month, then one per day for a year, then one per month forever:

```
BACKUP_CRON_EXPRESSION=*/30 * * * *
BACKUP_RETENTION_POLICY=30d:all,1y:daily,forever:monthly
```

Hourly dumps on a small server, two weeks of history in total:

```
BACKUP_CRON_EXPRESSION=@hourly
BACKUP_RETENTION_POLICY=2d:all,14d:daily
```

Nightly dumps with grandfather-father-son rotation (7 daily, 4 weekly, 12 monthly, yearly forever):

```
BACKUP_CRON_EXPRESSION=@midnight
BACKUP_RETENTION_POLICY=7d:all,1m:weekly,1y:monthly,forever:yearly
```

One backup a day kept forever, with no age limit at all:

```
BACKUP_RETENTION_POLICY=forever:daily
```

---

## Different policies per database and per storage

In a [configuration file](mutli-backup.md), each database takes its own `retentionPolicy`, and each extra storage its own `backup_retention_policy`. A database without one uses the policy from the environment; an extra storage without one uses the policy of the database being copied.

```yaml
cronExpression: "*/30 * * * *"
env:
  BACKUP_RETENTION_POLICY: "30d:all,1y:daily,forever:monthly"
databases:
  - name: shop
  - name: analytics
    retentionPolicy: "7d:all,90d:daily"
storages:
  # A local copy for quick restores: only the last three days.
  - storage: local
    storage_path: /backup
    backup_retention_policy: "3d:all"
```

The same can be set with environment variables per job: `BACKUP_RETENTION_POLICY_ANALYTICS=7d:all,90d:daily`.

---

## Check before deleting

`prune --dry-run` applies the policy to the index without deleting anything, and prints every backup with the tier that keeps or drops it:

```shell
docker run --rm --env-file .env jkaninda/mysql-bkup prune --storage s3 -d shop --dry-run
```

```
Keep         2026-12-06 12:00  shop_20261206_120000.sql.gz  (30d:all)
Keep         2026-11-05 23:30  shop_20261105_233000.sql.gz  (1y:daily 2026-11-05)
Would delete 2026-11-05 23:00  shop_20261105_230000.sql.gz  (1y:daily 2026-11-05, a newer one kept)
Keep         2025-11-30 23:30  shop_20251130_233000.sql.gz  (forever:monthly 2025-11)
```

Run it whenever you introduce or change a policy. A first policy on a storage that has grown for months can delete thousands of objects at once; run `prune` by hand once (without `--dry-run`) instead of leaving it to the next scheduled backup, so the deletion does not delay the dump.

Backups made before the index existed are not in it and are left alone. To bring them under the policy, set `BACKUP_RETENTION_ADOPT_LEGACY=true` for one run; files matching the naming pattern are added to the index first.

---

## Storage classes and lifecycle rules

On S3, a lifecycle rule that moves backups to a colder storage class works together with retention. Deleting an object before the minimum storage duration of its class is still billed for the whole duration (90 days for Glacier Instant Retrieval, 180 for Glacier Deep Archive), so end the `all` tier before the transition: with `30d:all`, transition after 31 days. The backups that reach Glacier are then the ones the policy keeps for good.
