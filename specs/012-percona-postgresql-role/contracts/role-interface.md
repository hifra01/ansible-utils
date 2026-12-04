# Role Interface Contract: `hifra01.utils.percona_postgresql`

**Feature**: `012-percona-postgresql-role`  
**Date**: 2026-12-03

## 1. Public Role Variables (`roles/percona_postgresql/defaults/main.yml`)

```yaml
# SPDX-License-Identifier: MIT-0
---
# defaults file for percona_postgresql

# Percona Distribution for PostgreSQL major version ("18", "17", "16")
percona_postgresql_version: "18"
percona_postgresql_version_map:
  "18": "ppg-18"
  "ppg-18": "ppg-18"
  "17": "ppg-17"
  "ppg-17": "ppg-17"
  "16": "ppg-16"
  "ppg-16": "ppg-16"
percona_postgresql_repo_product: "{{ percona_postgresql_version_map[percona_postgresql_version | string] | default('ppg-' ~ (percona_postgresql_version | string)) }}"

# Operational node role: "primary" or "replica"
percona_postgresql_role: "primary"

# Network settings
percona_postgresql_listen_addresses: "*"
percona_postgresql_port: 5432

# Authentication & host-based access control
percona_postgresql_postgres_password: ""
percona_postgresql_password_encryption: "scram-sha-256"
percona_postgresql_hba_auth_method: "scram-sha-256"
percona_postgresql_client_cidrs: []
percona_postgresql_hba_entries: []

# Hardware-specification auto-tuning (PGTune-aligned)
percona_postgresql_auto_tune_enabled: true
percona_postgresql_tune_workload: "web"       # web | oltp | dw | mixed | desktop
percona_postgresql_tune_storage_type: "ssd"   # ssd | hdd | san
percona_postgresql_tune_total_memory_mb: null
percona_postgresql_tune_cpu_cores: null

# Explicit tuning overrides (take precedence over auto-tuned values; null uses auto-tuned value)
percona_postgresql_max_connections: null
percona_postgresql_shared_buffers: null
percona_postgresql_effective_cache_size: null
percona_postgresql_work_mem: null
percona_postgresql_maintenance_work_mem: null

# Additional postgresql.conf directives (highest precedence; null value omits key)
percona_postgresql_extra_config: {}

# Bundled telemetry & preload libraries
percona_postgresql_pg_stat_monitor_enabled: true
percona_postgresql_shared_preload_libraries: []

# Streaming replication settings (primary & replica)
percona_postgresql_wal_level: "replica"
percona_postgresql_max_wal_senders: 10
percona_postgresql_max_replication_slots: 10
percona_postgresql_wal_keep_size: "512MB"
percona_postgresql_hot_standby: true
percona_postgresql_synchronous_commit: "on"
percona_postgresql_synchronous_standby_names: ""

# Replication credentials, client authorization, and slots
percona_postgresql_replication_user: "replicator"
percona_postgresql_replication_password: ""
percona_postgresql_replication_client_cidrs: []
percona_postgresql_replication_slots: []

# Replica connection & lifecycle settings (used when percona_postgresql_role == "replica")
percona_postgresql_primary_host: ""
percona_postgresql_primary_port: 5432
percona_postgresql_primary_slot_name: ""
percona_postgresql_replica_force_reinit: false

# Explicit standby-to-primary promotion opt-in (when role == "primary" and standby.signal exists)
percona_postgresql_promote_standby: false

# Application databases, extensions, and user roles (managed on primary nodes)
percona_postgresql_databases: []
percona_postgresql_users: []

# Package & repository settings
percona_postgresql_package_state: "present"
percona_postgresql_extra_packages: []
percona_postgresql_apt_release_deb_url: "https://repo.percona.com/apt/percona-release_latest.generic_all.deb"
percona_postgresql_yum_release_rpm_url: "https://repo.percona.com/yum/percona-release-latest.noarch.rpm"
```

## 2. OS-Specific Variables (`roles/percona_postgresql/vars/<ansible_os_family>.yml`)

### `roles/percona_postgresql/vars/Debian.yml`
```yaml
# SPDX-License-Identifier: MIT-0
---
# vars file for percona_postgresql (Debian family)

_percona_postgresql_major: "{{ (percona_postgresql_version | string) | regex_replace('^ppg-', '') }}"

percona_postgresql_prerequisite_packages:
  - ca-certificates
  - curl
  - gnupg
  - lsb-release

percona_postgresql_packages:
  - "percona-postgresql-{{ _percona_postgresql_major }}"
  - "percona-postgresql-client-{{ _percona_postgresql_major }}"

percona_postgresql_pg_stat_monitor_package: "percona-pg-stat-monitor{{ _percona_postgresql_major }}"

percona_postgresql_user: "postgres"
percona_postgresql_group: "postgres"
percona_postgresql_postgres_home: "/var/lib/postgresql"

percona_postgresql_service_name: "postgresql@{{ _percona_postgresql_major }}-main"
percona_postgresql_umbrella_service_name: "postgresql"

percona_postgresql_bin_dir: "/usr/lib/postgresql/{{ _percona_postgresql_major }}/bin"
percona_postgresql_data_dir: "/var/lib/postgresql/{{ _percona_postgresql_major }}/main"
percona_postgresql_config_dir: "/etc/postgresql/{{ _percona_postgresql_major }}/main"
percona_postgresql_main_config_file: "/etc/postgresql/{{ _percona_postgresql_major }}/main/postgresql.conf"
percona_postgresql_dropin_dir: "/etc/postgresql/{{ _percona_postgresql_major }}/main/conf.d"
percona_postgresql_dropin_config_file: "/etc/postgresql/{{ _percona_postgresql_major }}/main/conf.d/99-percona-managed.conf"
percona_postgresql_hba_file: "/etc/postgresql/{{ _percona_postgresql_major }}/main/pg_hba.conf"
percona_postgresql_socket_dir: "/var/run/postgresql"
```

### `roles/percona_postgresql/vars/RedHat.yml`
```yaml
# SPDX-License-Identifier: MIT-0
---
# vars file for percona_postgresql (RedHat family)

_percona_postgresql_major: "{{ (percona_postgresql_version | string) | regex_replace('^ppg-', '') }}"

percona_postgresql_prerequisite_packages:
  - ca-certificates
  - gnupg2

percona_postgresql_packages:
  - "percona-postgresql{{ _percona_postgresql_major }}-server"
  - "percona-postgresql{{ _percona_postgresql_major }}"
  - "percona-postgresql{{ _percona_postgresql_major }}-contrib"

percona_postgresql_pg_stat_monitor_package: "percona-pg_stat_monitor{{ _percona_postgresql_major }}"

percona_postgresql_user: "postgres"
percona_postgresql_group: "postgres"
percona_postgresql_postgres_home: "/var/lib/pgsql"

percona_postgresql_service_name: "postgresql-{{ _percona_postgresql_major }}"
percona_postgresql_umbrella_service_name: ""

percona_postgresql_bin_dir: "/usr/pgsql-{{ _percona_postgresql_major }}/bin"
percona_postgresql_data_dir: "/var/lib/pgsql/{{ _percona_postgresql_major }}/data"
percona_postgresql_config_dir: "/var/lib/pgsql/{{ _percona_postgresql_major }}/data"
percona_postgresql_main_config_file: "/var/lib/pgsql/{{ _percona_postgresql_major }}/data/postgresql.conf"
percona_postgresql_dropin_dir: "/var/lib/pgsql/{{ _percona_postgresql_major }}/data/conf.d"
percona_postgresql_dropin_config_file: "/var/lib/pgsql/{{ _percona_postgresql_major }}/data/conf.d/99-percona-managed.conf"
percona_postgresql_hba_file: "/var/lib/pgsql/{{ _percona_postgresql_major }}/data/pg_hba.conf"
percona_postgresql_socket_dir: "/var/run/postgresql"
```

## 3. Generated File Contracts

### Drop-In Configuration (`conf.d/99-percona-managed.conf`)
- **Path**: `{{ percona_postgresql_dropin_config_file }}`
- **Owner/Group**: `postgres:postgres`
- **Mode**: `'0640'`
- **Structure**:
  ```ini
  # Managed by Ansible (hifra01.utils.percona_postgresql)
  # Effective hardware tuning input: <N> MB RAM, <C> vCPU(s), workload=<workload>, storage=<storage>

  # Connectivity & Security
  listen_addresses = '*'
  port = 5432
  password_encryption = 'scram-sha-256'
  shared_preload_libraries = 'pg_stat_monitor'

  # Auto-Tuned / Explicit Performance Settings
  max_connections = 200
  shared_buffers = '256MB'
  effective_cache_size = '768MB'
  maintenance_work_mem = '64MB'
  work_mem = '4MB'
  wal_buffers = '8MB'
  checkpoint_completion_target = 0.9
  min_wal_size = '1GB'
  max_wal_size = '4GB'
  random_page_cost = 1.1
  effective_io_concurrency = 200
  max_worker_processes = 8
  max_parallel_workers = 2
  max_parallel_workers_per_gather = 1
  max_parallel_maintenance_workers = 1
  huge_pages = 'off'

  # Streaming Replication
  wal_level = 'replica'
  max_wal_senders = 10
  max_replication_slots = 10
  wal_keep_size = '512MB'
  hot_standby = on
  synchronous_commit = 'on'
  # When percona_postgresql_role == "replica":
  # primary_conninfo = 'host=... port=5432 user=replicator passfile=/var/lib/postgresql/.pgpass application_name=...'
  # primary_slot_name = '...'
  ```

### Client Access Control (`pg_hba.conf`)
- **Path**: `{{ percona_postgresql_hba_file }}`
- **Owner/Group**: `postgres:postgres`
- **Mode**: `'0640'`

### Standby Replication Credentials (`.pgpass`, replica only)
- **Path**: `{{ percona_postgresql_postgres_home }}/.pgpass`
- **Owner/Group**: `postgres:postgres`
- **Mode**: `'0600'`
- **Format**: `<primary_host>:<primary_port>:replication:<replication_user>:<escaped_password>`

## 4. Handler Contracts (`roles/percona_postgresql/handlers/main.yml`)

- **Listener `"validate and apply postgresql config"`**:
  1. Validate config offline via `runuser -u postgres -- {{ percona_postgresql_bin_dir }}/postgres -D {{ percona_postgresql_data_dir }} -c config_file={{ percona_postgresql_main_config_file }} -C shared_buffers` (`changed_when: false`).
  2. Reload `{{ percona_postgresql_service_name }}` (`state: reloaded`).
  3. Query `pg_file_settings` and `pg_hba_file_rules` for `error IS NOT NULL` (`failed_when: ...`, `changed_when: false`).
  4. Query `SELECT count(*) FROM pg_catalog.pg_settings WHERE pending_restart;` (`changed_when: false`) and restart `{{ percona_postgresql_service_name }}` (`state: restarted`) **only** when count `> 0`.
- **Listener `"reload postgresql"`**:
  1. Reload `{{ percona_postgresql_service_name }}` (`state: reloaded`).
  2. Assert `pg_hba_file_rules` reports zero errors (`changed_when: false`).
