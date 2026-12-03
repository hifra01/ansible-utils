# Data Model: Percona Distribution for PostgreSQL Role (`percona_postgresql`)

**Feature**: `012-percona-postgresql-role`  
**Date**: 2026-12-03

## Entities

### 1. Percona PostgreSQL Instance (`percona_postgresql_*` Core, Network, Auth & Telemetry Variables)

Represents the per-host Percona Distribution for PostgreSQL cluster configuration rendered into `conf.d/99-percona-managed.conf` and `pg_hba.conf`.

| Field / Variable | Type | Default | Required | Validation Rules |
|---|---|---|---|---|
| `percona_postgresql_version` | `string` | `"18"` | Yes | One of `"18"`, `"17"`, `"16"`, `"ppg-18"`, `"ppg-17"`, `"ppg-16"` (mapped to `ppg-18`, `ppg-17`, `ppg-16`) |
| `percona_postgresql_role` | `string` | `"primary"` | Yes | Must be `"primary"` or `"replica"` |
| `percona_postgresql_listen_addresses` | `string` | `"*"` | Yes | Non-empty comma-separated listen addresses or `"*"` |
| `percona_postgresql_port` | `integer` | `5432` | Yes | Integer between `1` and `65535` |
| `percona_postgresql_postgres_password` | `string` | `""` | No | Optional superuser password; local OS `peer` socket access always preserved |
| `percona_postgresql_password_encryption` | `string` | `"scram-sha-256"` | Yes | Must be `"scram-sha-256"` or `"md5"` |
| `percona_postgresql_pg_stat_monitor_enabled` | `boolean` | `true` | Yes | Boolean; installs, preloads, and enables `pg_stat_monitor` in `postgres` DB |
| `percona_postgresql_shared_preload_libraries` | `list[string]` | `[]` | No | Additional preload libraries merged cleanly with `pg_stat_monitor` when enabled |
| `percona_postgresql_extra_packages` | `list[string]` | `[]` | No | Optional extra OS packages installed alongside Percona server/client/contrib |
| `percona_postgresql_package_state` | `string` | `"present"` | Yes | `"present"` or `"latest"` |
| `percona_postgresql_apt_release_deb_url` | `string` | `"https://repo.percona.com/apt/percona-release_latest.generic_all.deb"` | Yes | Valid HTTPS URL |
| `percona_postgresql_yum_release_rpm_url` | `string` | `"https://repo.percona.com/yum/percona-release-latest.noarch.rpm"` | Yes | Valid HTTPS URL |

---

### 2. Hardware Auto-Tuning Profile (`percona_postgresql_auto_tune_*` & Parameter Overrides)

Represents the deterministic specification-based auto-tuning inputs and computed GUC profile.

| Field / Variable | Type | Default | Required | Validation Rules |
|---|---|---|---|---|
| `percona_postgresql_auto_tune_enabled` | `boolean` | `true` | Yes | Boolean (`true` / `false`) |
| `percona_postgresql_tune_workload` | `string` | `"web"` | Yes | Must be `"web"`, `"oltp"`, `"dw"`, `"mixed"`, or `"desktop"` |
| `percona_postgresql_tune_storage_type` | `string` | `"ssd"` | Yes | Must be `"ssd"`, `"hdd"`, or `"san"` |
| `percona_postgresql_tune_total_memory_mb` | `integer \| null` | `null` | No | If non-null, positive integer (`>= 64` MiB); otherwise `min(host_ram_mb, cgroup_mem_mb)` |
| `percona_postgresql_tune_cpu_cores` | `integer \| null` | `null` | No | If non-null, positive integer (`>= 1`); otherwise `max(1, min(host_vcpus, ceil(cgroup_cpu)))` |
| `percona_postgresql_max_connections` | `integer \| null` | `null` | No | If non-null, positive integer (`>= 1`); overrides workload default (`100` if auto-tune off) |
| `percona_postgresql_shared_buffers` | `string \| null` | `null` | No | If non-null, PostgreSQL size string matching `^\d+\s*(kB\|MB\|GB\|TB)$` (case-insensitive) overriding auto-tune |
| `percona_postgresql_effective_cache_size` | `string \| null` | `null` | No | If non-null, PostgreSQL size string matching `^\d+\s*(kB\|MB\|GB\|TB)$` (case-insensitive) overriding auto-tune |
| `percona_postgresql_work_mem` | `string \| null` | `null` | No | If non-null, PostgreSQL size string matching `^\d+\s*(kB\|MB\|GB\|TB)$` (case-insensitive) overriding auto-tune |
| `percona_postgresql_maintenance_work_mem` | `string \| null` | `null` | No | If non-null, PostgreSQL size string matching `^\d+\s*(kB\|MB\|GB\|TB)$` (case-insensitive) overriding auto-tune |
| `percona_postgresql_extra_config` | `dict` | `{}` | No | Highest-precedence key-value dictionary merged into `99-percona-managed.conf` (`null` omits key) |

#### Workload Profile Calculation Matrix (when `percona_postgresql_auto_tune_enabled: true`)

| Parameter | `web` | `oltp` | `dw` | `mixed` | `desktop` |
|---|---|---|---|---|---|
| `max_connections` (default) | `200` | `300` | `40` | `100` | `20` |
| `shared_buffers` | `25%` RAM (floor `128MB` if RAM>=512M, else `16MB`) | `25%` RAM | `25%` RAM | `25%` RAM | `6.25%` (`1/16`) RAM (floor `16MB`) |
| `effective_cache_size` | `75%` RAM | `75%` RAM | `75%` RAM | `75%` RAM | `25%` RAM |
| `maintenance_work_mem` | `RAM / 16` (`16MB`–`2GB`) | `RAM / 16` (`16MB`–`2GB`) | `RAM / 8` (`16MB`–`2GB`) | `RAM / 16` (`16MB`–`2GB`) | `RAM / 16` (`16MB`–`2GB`) |
| `work_mem` divisor factor | `3` (floor `4MB`) | `3` (floor `4MB`) | `6` (floor `4MB`) | `6` (floor `4MB`) | `18` (floor `4MB`) |
| `min_wal_size` / `max_wal_size` | `1GB` / `4GB` | `2GB` / `8GB` | `4GB` / `16GB` | `1GB` / `4GB` | `100MB` / `2GB` |
| `max_parallel_workers_per_gather` (`cpus >= 2`) | `min(cpus // 2, 4)` | `min(cpus // 2, 4)` | `cpus // 2` | `min(cpus // 2, 4)` | `min(cpus // 2, 2)` |

Common auto-tuned rules across workloads:
- `work_mem` & `wal_buffers` base memory: when `percona_postgresql_shared_buffers` is explicitly overridden, normalize its `kB`/`MB`/`GB`/`TB` value into MiB/KiB (clamping `effective_ram_mb - shared_buffers_mb >= 0` prior to the `4MB` `work_mem` floor)
- `wal_buffers`: `shared_buffers / 32` capped at `16MB` (or `-1` if `< 32kB`)
- `checkpoint_completion_target`: `0.9`
- `random_page_cost`: `1.1` (`ssd`, `san`), `4.0` (`hdd`)
- `effective_io_concurrency`: `200` (`ssd`), `300` (`san`), `2` (`hdd`)
- `max_worker_processes`: `max(8, effective_cpus)`
- `max_parallel_workers`: `effective_cpus` (when `effective_cpus >= 2`)
- `max_parallel_maintenance_workers`: `min(effective_cpus // 2, 4)` (when `effective_cpus >= 2`)
- `huge_pages`: `"try"` when `effective_ram_mb >= 32768`, else `"off"`

---

### 3. Streaming Replication Link (`percona_postgresql_wal_*`, `replication_*`, `primary_*`, `promote_*`)

Represents primary WAL/slot settings and replica base-backup/streaming configuration.

| Field / Variable | Type | Default | Required | Validation Rules |
|---|---|---|---|---|
| `percona_postgresql_wal_level` | `string` | `"replica"` | Yes | `"minimal"`, `"replica"`, or `"logical"`; MUST NOT be `"minimal"` when `max_wal_senders > 0` |
| `percona_postgresql_max_wal_senders` | `integer` | `10` | Yes | Non-negative integer (`>= 0`) |
| `percona_postgresql_max_replication_slots` | `integer` | `10` | Yes | Non-negative integer (`>= 0`) |
| `percona_postgresql_wal_keep_size` | `string` | `"512MB"` | Yes | PostgreSQL size string matching `^\d+\s*(kB\|MB\|GB\|TB)$` (case-insensitive) |
| `percona_postgresql_hot_standby` | `boolean` | `true` | Yes | Boolean |
| `percona_postgresql_synchronous_commit` | `string` | `"on"` | Yes | `"off"`, `"local"`, `"remote_write"`, `"on"`, or `"remote_apply"` |
| `percona_postgresql_synchronous_standby_names` | `string` | `""` | No | Empty or valid PostgreSQL standby specification |
| `percona_postgresql_replication_user` | `string` | `"replicator"` | Conditional | Non-empty when `percona_postgresql_role == "replica"` |
| `percona_postgresql_replication_password` | `string` | `""` | Conditional | Non-empty when `percona_postgresql_role == "replica"` |
| `percona_postgresql_replication_client_cidrs` | `list[string]` | `[]` | No | List of IPv4/IPv6 CIDR masks allowed for `replication` connections on `primary` |
| `percona_postgresql_replication_slots` | `list[string]` | `[]` | No | List of physical replication slot names created idempotently on `primary` |
| `percona_postgresql_primary_host` | `string` | `""` | Conditional | Non-empty IP/hostname required when `percona_postgresql_role == "replica"` |
| `percona_postgresql_primary_port` | `integer` | `5432` | Yes | Integer between `1` and `65535` |
| `percona_postgresql_primary_slot_name` | `string` | `""` | No | Optional physical slot name passed to `pg_basebackup` and `primary_slot_name` |
| `percona_postgresql_replica_force_reinit` | `boolean` | `false` | Yes | Boolean; if `true`, allows replacing a pre-existing non-standby cluster on a `replica` |
| `percona_postgresql_promote_standby` | `boolean` | `false` | Yes | Boolean; if `true`, promotes an existing standby (`standby.signal`) when `role == "primary"` |

---

### 4. Client Authentication Policy (`pg_hba.conf` & `percona_postgresql_hba_entries`)

| Field / Variable | Type | Default | Required | Validation Rules |
|---|---|---|---|---|
| `percona_postgresql_hba_auth_method` | `string` | `"scram-sha-256"` | Yes | Valid PostgreSQL auth method (e.g., `"scram-sha-256"`, `"md5"`, `"trust"`, `"reject"`) |
| `percona_postgresql_client_cidrs` | `list[string]` | `[]` | No | CIDRs granted `host all all <cidr> <hba_auth_method>` |
| `percona_postgresql_hba_entries` | `list[dict]` | `[]` | No | Custom rules with `type`, `database`, `user`, optional `address`, `auth_method`, optional `auth_options` |

Default HBA ordering:
1. `local all postgres peer` (guarantees idempotent local CLI administration)
2. `local all all <percona_postgresql_hba_auth_method>`
3. `host all all 127.0.0.1/32 <percona_postgresql_hba_auth_method>`
4. `host all all ::1/128 <percona_postgresql_hba_auth_method>`
5. Entries from `percona_postgresql_client_cidrs` (`host all all <cidr> <percona_postgresql_hba_auth_method>`)
6. Local & CIDR replication entries from `percona_postgresql_replication_client_cidrs` (`host replication <replication_user> <cidr> <hba_auth_method>`)
7. Custom `percona_postgresql_hba_entries`

---

### 5. Managed Databases & User Roles (`percona_postgresql_databases` & `percona_postgresql_users`)

#### `percona_postgresql_databases` Item Schema

| Field | Type | Default | Required | Validation Rules |
|---|---|---|---|---|
| `name` | `string` | — | **Yes** | Non-empty PostgreSQL identifier |
| `owner` | `string` | `"postgres"` | No | Existing PostgreSQL role name |
| `encoding` | `string` | `"UTF8"` | No | Valid PostgreSQL character encoding |
| `lc_collate` | `string` | `"C.UTF-8"` | No | Locale collation string (applied at creation time) |
| `lc_ctype` | `string` | `"C.UTF-8"` | No | Locale ctype string (applied at creation time) |
| `template` | `string` | `"template0"` | No | Template database (`"template0"` or `"template1"`) |
| `extensions` | `list[string]` | `[]` | No | Extensions to `CREATE EXTENSION IF NOT EXISTS` inside this database |
| `state` | `string` | `"present"` | No | `"present"` or `"absent"` |

#### `percona_postgresql_users` Item Schema

| Field | Type | Default | Required | Validation Rules |
|---|---|---|---|---|
| `name` | `string` | — | **Yes** | Non-empty PostgreSQL role/username |
| `password` | `string` | `""` | No | Plaintext password verified/hashed via `SCRAM-SHA-256` against `pg_authid` |
| `role_attr_flags` | `string` | `"LOGIN"` | No | Role attribute flags (`LOGIN`, `NOSUPERUSER`, `CREATEDB`, `NOCREATEROLE`, `INHERIT`, `REPLICATION`, etc.) |
| `privs` | `list[dict]` | `[]` | No | Database/schema grants: `{ db: "<db>", privs: "ALL", schema_privs: "ALL" }` |
| `state` | `string` | `"present"` | No | `"present"` or `"absent"` |

---

## Relationships & State Transitions

1. **Primary Provisioning**: `percona-release` setup -> package install -> `initdb` (if `PG_VERSION` absent) -> standby guard check (`standby.signal` fails unless `promote_standby: true`, which runs `pg_ctl promote -W`) -> render `99-percona-managed.conf` & `pg_hba.conf` -> smart validate/reload/restart -> enforce `postgres` password -> manage `users` -> manage `databases` & `pg_stat_monitor` extension -> manage replication user & physical slots.
2. **Replica Provisioning**: `percona-release` setup -> package install -> if `standby.signal` absent: verify safe to initialize (uninitialized OR freshly initialized by package install in current run OR `replica_force_reinit: true`), stop service, clear `PGDATA`, render `.pgpass`, run `pg_basebackup -Fp -Xs -P` (without `-R`), create `standby.signal` -> render `99-percona-managed.conf` (including `primary_conninfo` + `primary_slot_name`) & `pg_hba.conf` -> start/reload/restart service into hot-standby streaming mode.
3. **Steady-State Re-Run (`changed=0`)**: Pre-flight passes -> repository & packages present -> `PG_VERSION` / `standby.signal` in expected state -> templates unchanged -> `pg_authid` SCRAM verifiers match -> roles, databases, extensions, and slots match -> `changed=0`.
