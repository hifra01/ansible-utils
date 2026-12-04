# Percona Distribution for PostgreSQL Role (`hifra01.utils.percona_postgresql`)

Ansible role to install and manage **Percona Distribution for PostgreSQL** (defaulting to PostgreSQL `18` / `ppg-18`, with `17` and `16` supported) in `primary` or `replica` mode with cgroup-aware PGTune auto-tuning, bundled `pg_stat_monitor` telemetry, SCRAM-SHA-256 `pg_hba.conf` access control, zero-driver user/database management, and physical streaming replication.

## Supported Platforms

* **Debian Family**: Ubuntu 22.04 (Jammy), Ubuntu 24.04 (Noble), Ubuntu 26.04 (Resolute), Debian 12 (Bookworm), Debian 13 (Trixie)
* **RedHat Family**: Rocky Linux 8, 9, 10, AlmaLinux 8, 9, 10, RHEL 8, 9, 10

## Requirements

* `ansible-core >= 2.21.0`
* `systemd` init system on target hosts with superuser privileges (`become: true`)
* Fact gathering enabled (`gather_facts: true`)
* Outbound HTTPS/HTTP access to `repo.percona.com`
* No target-host Python PostgreSQL drivers (`psycopg2`) or external Ansible collections required (uses native `psql`, `pg_basebackup`, `pg_ctl`, and Python 3 stdlib)

## Auto-Tuning Behavior & Cgroup Awareness

When `percona_postgresql_auto_tune_enabled: true` (default), the role inspects host memory and logical vCPU count and automatically caps them against active **cgroup v1/v2** limits (from `/proc/1/cgroup` and `/sys/fs/cgroup/`) unless `percona_postgresql_tune_total_memory_mb` or `percona_postgresql_tune_cpu_cores` is explicitly provided.

| Workload (`percona_postgresql_tune_workload`) | Default `max_connections` | `shared_buffers` | `effective_cache_size` | `maintenance_work_mem` | `work_mem` Divisor | `min_wal_size` / `max_wal_size` |
|---|---|---|---|---|---|---|
| `web` (default) | `200` | `25%` RAM (floor `128MB` if RAM >= 512M, else `16MB`) | `75%` RAM | `RAM / 16` (`16MB`–`2GB`) | `3` (floor `4MB`) | `1GB` / `4GB` |
| `oltp` | `300` | `25%` RAM | `75%` RAM | `RAM / 16` (`16MB`–`2GB`) | `3` (floor `4MB`) | `2GB` / `8GB` |
| `dw` | `40` | `25%` RAM | `75%` RAM | `RAM / 8` (`16MB`–`2GB`) | `6` (floor `4MB`) | `4GB` / `16GB` |
| `mixed` | `100` | `25%` RAM | `75%` RAM | `RAM / 16` (`16MB`–`2GB`) | `6` (floor `4MB`) | `1GB` / `4GB` |
| `desktop` | `20` | `6.25%` RAM (floor `16MB`) | `25%` RAM | `RAM / 16` (`16MB`–`2GB`) | `18` (floor `4MB`) | `100MB` / `2GB` |

Storage profile (`percona_postgresql_tune_storage_type`):
* `ssd` (default): `random_page_cost = 1.1`, `effective_io_concurrency = 200`
* `san`: `random_page_cost = 1.1`, `effective_io_concurrency = 300`
* `hdd`: `random_page_cost = 4.0`, `effective_io_concurrency = 2`

Additional computed settings:
* `wal_buffers = shared_buffers / 32` (capped at `16MB`, `-1` if `< 32kB`)
* `max_worker_processes = max(8, effective_cpus)`
* `max_parallel_workers = effective_cpus` (when `effective_cpus >= 2`)
* `huge_pages = 'try'` when effective RAM >= `32768` MiB, `'off'` otherwise
* Explicit tuning overrides (`percona_postgresql_max_connections`, `percona_postgresql_shared_buffers`, `percona_postgresql_effective_cache_size`, `percona_postgresql_work_mem`, `percona_postgresql_maintenance_work_mem`) and `percona_postgresql_extra_config` always take precedence.

## Role Variables

| Variable | Default | Description |
|---|---|---|
| `percona_postgresql_version` | `"18"` | Percona Distribution for PostgreSQL version (`"18"`, `"17"`, `"16"`, `"ppg-18"`, `"ppg-17"`, `"ppg-16"`) |
| `percona_postgresql_role` | `"primary"` | Node role: `"primary"` or `"replica"` |
| `percona_postgresql_listen_addresses` | `"*"` | Listen addresses in `99-percona-managed.conf` |
| `percona_postgresql_port` | `5432` | PostgreSQL TCP port (`1`–`65535`) |
| `percona_postgresql_postgres_password` | `""` | Optional `postgres` superuser password (local OS `peer` socket access always preserved) |
| `percona_postgresql_password_encryption` | `"scram-sha-256"` | Password encryption algorithm (`"scram-sha-256"` or `"md5"`) |
| `percona_postgresql_hba_auth_method` | `"scram-sha-256"` | Default authentication method in `pg_hba.conf` |
| `percona_postgresql_client_cidrs` | `[]` | Additional client CIDRs allowed via `host all all <cidr> <hba_auth_method>` (loopback always allowed) |
| `percona_postgresql_hba_entries` | `[]` | Custom HBA entries (`type`, `database`, `user`, `address`, `auth_method`, `auth_options`) |
| `percona_postgresql_auto_tune_enabled` | `true` | Enable/disable cgroup-aware PGTune calculation |
| `percona_postgresql_tune_workload` | `"web"` | Workload profile (`"web"`, `"oltp"`, `"dw"`, `"mixed"`, `"desktop"`) |
| `percona_postgresql_tune_storage_type` | `"ssd"` | Storage profile (`"ssd"`, `"hdd"`, `"san"`) |
| `percona_postgresql_tune_total_memory_mb` | `null` | Override total RAM budget in MiB (`>= 64`) |
| `percona_postgresql_tune_cpu_cores` | `null` | Override CPU core budget (`>= 1`) |
| `percona_postgresql_max_connections` | `null` | Override `max_connections` (`100` when auto-tune is disabled) |
| `percona_postgresql_shared_buffers` | `null` | Override `shared_buffers` (e.g., `"2GB"`) |
| `percona_postgresql_effective_cache_size` | `null` | Override `effective_cache_size` |
| `percona_postgresql_work_mem` | `null` | Override `work_mem` |
| `percona_postgresql_maintenance_work_mem` | `null` | Override `maintenance_work_mem` |
| `percona_postgresql_extra_config` | `{}` | Highest-precedence key-value directives merged into `99-percona-managed.conf` (`null` omits key) |
| `percona_postgresql_pg_stat_monitor_enabled` | `true` | Install, preload, and enable `pg_stat_monitor` in `postgres` DB |
| `percona_postgresql_shared_preload_libraries` | `[]` | Additional libraries merged with `pg_stat_monitor` in `shared_preload_libraries` |
| `percona_postgresql_wal_level` | `"replica"` | WAL level (`"minimal"`, `"replica"`, `"logical"`) |
| `percona_postgresql_max_wal_senders` | `10` | Maximum concurrent WAL sender processes |
| `percona_postgresql_max_replication_slots` | `10` | Maximum replication slots |
| `percona_postgresql_wal_keep_size` | `"512MB"` | Minimum WAL size retained for standbys |
| `percona_postgresql_hot_standby` | `true` | Allow read-only queries on standby replicas |
| `percona_postgresql_synchronous_commit` | `"on"` | Synchronous commit level (`"off"`, `"local"`, `"remote_write"`, `"on"`, `"remote_apply"`) |
| `percona_postgresql_synchronous_standby_names` | `""` | Synchronous standby specification on primary |
| `percona_postgresql_replication_user` | `"replicator"` | Replication role username |
| `percona_postgresql_replication_password` | `""` | Replication role password (required when `role == "replica"`) |
| `percona_postgresql_replication_client_cidrs` | `[]` | Replica CIDRs authorized for `replication` connections in `pg_hba.conf` |
| `percona_postgresql_replication_slots` | `[]` | Physical replication slots created idempotently on primary |
| `percona_postgresql_primary_host` | `""` | Primary host/IP (required when `role == "replica"`) |
| `percona_postgresql_primary_port` | `5432` | Primary port |
| `percona_postgresql_primary_slot_name` | `""` | Optional physical slot name used by `pg_basebackup` and `primary_slot_name` |
| `percona_postgresql_replica_force_reinit` | `false` | Allow overwriting a pre-existing non-standby cluster when converting to replica |
| `percona_postgresql_promote_standby` | `false` | Opt-in to promote an existing standby (`standby.signal`) when `role == "primary"` |
| `percona_postgresql_databases` | `[]` | Databases and extensions managed on primary (`name`, `owner`, `encoding`, `lc_collate`, `lc_ctype`, `template`, `extensions`, `state`) |
| `percona_postgresql_users` | `[]` | Roles managed on primary (`name`, `password`, `role_attr_flags`, `privs`, `state`) |
| `percona_postgresql_package_state` | `"present"` | Package state (`"present"` or `"latest"`) |
| `percona_postgresql_extra_packages` | `[]` | Extra OS packages to install alongside Percona PostgreSQL |
| `percona_postgresql_apt_release_deb_url` | `"https://repo.percona.com/apt/percona-release_latest.generic_all.deb"` | Percona APT release package URL |
| `percona_postgresql_yum_release_rpm_url` | `"https://repo.percona.com/yum/percona-release-latest.noarch.rpm"` | Percona YUM release package URL |

## Safety Guards

* **Split-brain guard**: Applying `percona_postgresql_role: "primary"` to a host containing `standby.signal` fails fast unless `percona_postgresql_promote_standby: true` is explicitly set.
* **Replica overwrite guard**: Applying `percona_postgresql_role: "replica"` fails fast if a pre-existing non-standby cluster exists (unless freshly created by initial Debian package install in the same run or `percona_postgresql_replica_force_reinit: true`).
* **Smart reload vs. restart**: Configuration changes validate syntax offline with `postgres -C shared_buffers`, reload the cluster, verify zero `pg_file_settings` / `pg_hba_file_rules` errors, and restart only when `pg_settings.pending_restart > 0`.

## Example Playbooks

### Standalone Auto-Tuned Primary

```yaml
---
- name: Deploy Auto-Tuned Percona PostgreSQL Primary
  hosts: pg_primary
  become: true
  roles:
    - role: hifra01.utils.percona_postgresql
      vars:
        percona_postgresql_version: "18"
        percona_postgresql_role: "primary"
        percona_postgresql_tune_workload: "oltp"
        percona_postgresql_tune_storage_type: "ssd"
        percona_postgresql_client_cidrs:
          - "10.0.10.0/24"
        percona_postgresql_databases:
          - name: "app_production"
            owner: "app_user"
            extensions:
              - "pg_trgm"
        percona_postgresql_users:
          - name: "app_user"
            password: "StrongAppPassword!123"
            privs:
              - db: "app_production"
                privs: "ALL"
                schema_privs: "ALL"
```

### Primary and Streaming Replica

```yaml
---
- name: Configure Primary for Streaming Replication
  hosts: pg_primary
  become: true
  roles:
    - role: hifra01.utils.percona_postgresql
      vars:
        percona_postgresql_role: "primary"
        percona_postgresql_replication_user: "replicator"
        percona_postgresql_replication_password: "StrongReplPassword!123"
        percona_postgresql_replication_client_cidrs:
          - "10.0.20.12/32"
        percona_postgresql_replication_slots:
          - "standby_1"

- name: Configure Streaming Replica
  hosts: pg_replica
  become: true
  roles:
    - role: hifra01.utils.percona_postgresql
      vars:
        percona_postgresql_role: "replica"
        percona_postgresql_primary_host: "10.0.20.11"
        percona_postgresql_primary_port: 5432
        percona_postgresql_primary_slot_name: "standby_1"
        percona_postgresql_replication_user: "replicator"
        percona_postgresql_replication_password: "StrongReplPassword!123"
```

### Controlled Standby Promotion

```yaml
---
- name: Promote Standby Node to Primary
  hosts: pg_replica
  become: true
  roles:
    - role: hifra01.utils.percona_postgresql
      vars:
        percona_postgresql_role: "primary"
        percona_postgresql_promote_standby: true
```

## License

MIT
