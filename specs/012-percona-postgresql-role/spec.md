# Feature Specification: Percona Distribution for PostgreSQL Role (`percona_postgresql`)

**Feature Branch**: `012-percona-postgresql-role`

**Created**: 2026-12-03

**Status**: Draft

**Input**: User description: "create ansible role to install percona postgresql with ability to auto tune based on server specification and configure replication. name branch based on constitution"

## Clarifications

### Session 2026-12-03

- Q: Which Percona Distribution for PostgreSQL major version should the role install by default when `percona_postgresql_version` is not explicitly overridden? (FR-002) → A: Default to PostgreSQL `18` (`ppg-18`), while also supporting `"17"` (`ppg-17`) and `"16"` (`ppg-16`) via `percona_postgresql_version`.
- Q: Which network clients should be allowed to attempt password-authenticated TCP connections by default in host-based access rules (`pg_hba.conf`) when the server listens on all interfaces? (FR-007) → A: Allow loopback TCP (`127.0.0.1/32`, `::1/128`) by default, plus provide `percona_postgresql_client_cidrs` (default `[]`) for simple SCRAM-authenticated subnet access alongside full `percona_postgresql_hba_entries`.
- Q: How should auto-tuning detect available memory and CPU cores when running inside memory- or CPU-limited containers or cgroup slices without manual budget overrides? (FR-005) → A: Automatically use the lower of host physical capacity and active cgroup v1/v2 memory/CPU quota limits (`min(host_total, cgroup_limit)`) when `percona_postgresql_tune_total_memory_mb` / `percona_postgresql_tune_cpu_cores` are unset.
- Q: How should the role behave when `percona_postgresql_role: "primary"` is applied to a host that is currently running as a standby replica (`standby.signal` present)? (FR-003) → A: Fail fast by default if `standby.signal` exists when `percona_postgresql_role: "primary"`, unless `percona_postgresql_promote_standby: true` (default `false`) is set to promote the standby to a writable primary.
- Q: How should the role handle Percona-bundled extensions and preloaded server libraries such as `pg_stat_monitor` or `pg_stat_statements`? (FR-002) → A: Install and preload Percona's `pg_stat_monitor` extension by default out of the box, with a boolean toggle to disable it.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Install and Manage Percona Distribution for PostgreSQL as a Primary Server (Priority: P1)

Infrastructure operators need to provision Percona Distribution for PostgreSQL on supported `Debian`-family and `RedHat`-family Linux hosts, initialize the database cluster when uninitialized, configure network listening, encrypted password authentication (`scram-sha-256`), and client host-based access rules, optionally provision application databases, extensions, and user roles, and run an enabled, active writable primary database service.

**Why this priority**: Installing the database engine, initializing a secure cluster, managing client access, and running a writable primary instance is the foundational capability required for both standalone database deployments and the source side of any replication topology.

**Independent Test**: Can be fully tested by provisioning a clean supported Linux host with default primary settings plus sample database, extension, and user definitions; verifying that the service is enabled and active in writable primary mode, local administrative access works, client authentication rules are enforced, declared databases, extensions, and users exist with configured privileges, and a second consecutive run produces zero changes.

**Acceptance Scenarios**:

1. **Given** a clean supported Linux host (`Debian`-family or `RedHat`-family), **When** the operator applies the role with default settings (`percona_postgresql_role: "primary"`, `percona_postgresql_version: "18"`, and `percona_postgresql_pg_stat_monitor_enabled: true`), **Then** the official Percona repository is configured for Percona Distribution for PostgreSQL (`ppg-18`), the server, client, contrib, and `pg_stat_monitor` packages are installed, the database cluster is initialized if uninitialized, managed drop-in configuration (preloading `pg_stat_monitor`) and client access rules are deployed, `pg_stat_monitor` is enabled on the default `postgres` database, and the database service is enabled and running in writable primary mode.
2. **Given** a primary node with entries declared in `percona_postgresql_databases` (including optional extensions) and `percona_postgresql_users`, **When** the role converges, **Then** each database marked `present` exists with its configured owner, encoding, and extensions, each user role marked `present` exists with its configured credentials, attributes, and privileges, and any database, extension, or user marked `absent` is cleanly removed.
3. **Given** an already provisioned primary Percona PostgreSQL host, **When** the operator re-runs the role with identical variables, **Then** the existing data directory is not re-initialized, no configuration files or catalog grants are modified, no unnecessary service restarts or reloads occur, and the run completes with zero changes.

---

### User Story 2 - Auto-Tune Database Performance Based on Server Specifications (Priority: P2)

Platform and database engineers need hardware-aware auto-tuning so the role inspects the server's total memory and CPU core count, applies workload-profile (`web`, `oltp`, `dw`, `mixed`, `desktop`) and storage-profile (`ssd`, `hdd`, `san`) calculation rules to size memory caches, connection and worker pools, WAL/checkpoint behavior, and planner cost settings automatically, while allowing explicit resource budgets, per-parameter overrides, or full opt-out.

**Why this priority**: Out-of-the-box database defaults leave most server memory and I/O capacity unused; deterministic specification-based auto-tuning immediately adapts PostgreSQL to small development instances and large production hosts alike without error-prone manual math.

**Independent Test**: Can be independently tested by applying the role with `percona_postgresql_auto_tune_enabled: true` across varying workload and storage profiles as well as explicit hardware budget caps and per-parameter overrides, verifying active database parameters match expected profile calculations, floors, and caps, and confirming `percona_postgresql_auto_tune_enabled: false` omits auto-calculated tuning while honoring explicit settings.

**Acceptance Scenarios**:

1. **Given** a supported Linux host with `percona_postgresql_auto_tune_enabled: true` (the default) and default `web` workload and `ssd` storage profiles, **When** the role converges, **Then** memory, connection, WAL/checkpoint, storage-cost, and CPU parallelism settings are computed deterministically from effective server RAM and CPU cores (capped at active cgroup memory/CPU quota limits when present), applied in the managed configuration drop-in, and reflected in the running database server.
2. **Given** a host configured with a non-default workload profile (`oltp`, `dw`, `mixed`, or `desktop`) or storage profile (`hdd` or `san`), **When** the role converges, **Then** `max_connections`, `shared_buffers`, `effective_cache_size`, `work_mem`, `maintenance_work_mem`, `min_wal_size`, `max_wal_size`, `random_page_cost`, `effective_io_concurrency`, and parallel worker limits adjust automatically to match the selected profile rules.
3. **Given** resource-budget overrides (`percona_postgresql_tune_total_memory_mb`, `percona_postgresql_tune_cpu_cores`) for shared or containerized hosts, or explicit per-parameter overrides (such as `percona_postgresql_shared_buffers`, `percona_postgresql_max_connections`, or `percona_postgresql_extra_config`), **When** the role converges, **Then** auto-tuning calculates values using the capped resource budget and explicit parameters always take precedence over auto-calculated values.
4. **Given** `percona_postgresql_auto_tune_enabled: false`, **When** the role converges, **Then** auto-calculated tuning parameters are omitted from the managed configuration while baseline defaults and any explicitly supplied tuning or extra parameters remain applied.

---

### User Story 3 - Configure Primary-to-Replica Streaming Replication (Priority: P3)

Infrastructure operators deploying high-availability and read-scaling database topologies need to designate one host as `primary` (enforcing replication-capable WAL retention, sender, and slot limits, creating a dedicated replication account, optionally provisioning physical replication slots, and authorizing replica network CIDRs) and one or more hosts as `replica` (bootstrapping the standby data directory from the primary via base backup when not yet a standby, configuring standby connection and slot settings, and running in read-only hot-standby mode streaming changes continuously from the primary).

**Why this priority**: Built-in physical streaming replication with safe primary-to-replica bootstrapping enables read scaling and disaster-recovery standbys directly from the same role without external clustering agents.

**Independent Test**: Can be independently tested in a two-node primary and replica topology by converging the `primary` node first and then converging the `replica` node, verifying that the primary creates the replication account and optional slot, the replica bootstraps from the primary, enters read-only hot-standby recovery mode, replicates newly committed primary writes within seconds, rejects direct write queries, and completes subsequent runs with zero changes.

**Acceptance Scenarios**:

1. **Given** a host configured with `percona_postgresql_role: "primary"`, replication credentials (`percona_postgresql_replication_user`, `percona_postgresql_replication_password`), replica network CIDRs (`percona_postgresql_replication_client_cidrs`), and optional `percona_postgresql_replication_slots`, **When** the role converges, **Then** the primary enables replication WAL settings (`wal_level: "replica"` by default, `max_wal_senders`, `max_replication_slots`, `wal_keep_size`), creates the `REPLICATION` role, ensures configured physical slots exist, and permits streaming replication connections from the authorized CIDRs.
2. **Given** a clean or newly provisioned host configured with `percona_postgresql_role: "replica"`, primary endpoint details (`percona_postgresql_primary_host`, `percona_postgresql_primary_port`), and matching replication credentials, **When** the role converges, **Then** the replica bootstraps its data directory from the primary via streaming base backup, writes `standby.signal` and standby connection settings (`primary_conninfo` and optional `primary_slot_name`), starts in read-only hot-standby mode, and streams committed primary data continuously (supporting asynchronous replication by default and optional synchronous standby configuration on the primary).
3. **Given** an already active `replica` node with `standby.signal` present, **When** the operator re-runs the role with unchanged variables, **Then** no destructive re-initialization or repeated base backup occurs, streaming replication continues uninterrupted, and the run completes with zero changes.

---

### Edge Cases

- **Unsupported operating system family**: When executed on an OS family outside `Debian` and `RedHat`, the role fails immediately during pre-flight validation with a clear assertion message before modifying packages or files.
- **OS-specific initial cluster behavior on primary vs. replica nodes**: `Debian`-family packages automatically initialize and start a default cluster upon package installation, whereas `RedHat`-family packages leave the data directory uninitialized. On `primary` nodes, the role initializes the cluster only when uninitialized. On `replica` nodes, if the node is already a standby (`standby.signal` present), base backup is skipped; if the data directory is uninitialized, was freshly auto-created by initial package installation in the current run, or `percona_postgresql_replica_force_reinit` is `true`, the local service is stopped, the data directory is replaced via streaming base backup from the primary, and standby recovery starts; if a pre-existing non-standby cluster existed prior to package installation and `percona_postgresql_replica_force_reinit` is `false` (default), execution fails fast to prevent accidental data loss.
- **Standby-to-primary promotion and split-brain protection**: When `percona_postgresql_role` is `"primary"` (the default) on a host whose data directory contains `standby.signal`, the role fails fast with a split-brain safety error when `percona_postgresql_promote_standby` is `false` (default) so omitting replica variables never promotes a standby accidentally; when `percona_postgresql_promote_standby: true` is explicitly set, the role promotes the standby to a writable primary and clears standby connection settings.
- **Low-memory or high-memory hardware boundaries during auto-tuning**: When manual budget overrides are unset, effective memory and CPU cores automatically respect active cgroup v1/v2 memory and CPU quota limits (`min(host_total, cgroup_limit)`) so containerized deployments never over-allocate against physical host totals. On small servers or containers (for example, 512 MiB to 1 GiB RAM) or single-core hosts, auto-tuning enforces safe minimum floors (`shared_buffers` >= `16MB`, or >= `128MB` when total RAM >= `512` MiB; `work_mem` >= `4MB`; `maintenance_work_mem` >= `16MB`; `wal_buffers` = `-1` auto when below `32kB`; `max_worker_processes` >= `8`) so the database starts reliably. On large servers, `maintenance_work_mem` is capped at `2GB`, `wal_buffers` is capped at `16MB`, and `huge_pages` switches from `"off"` (< 32 GiB RAM) to `"try"` (>= 32 GiB RAM).
- **Asymmetric hardware between primary and replica nodes**: Physical hot standbys refuse to start if standby `max_connections`, `max_worker_processes`, `max_wal_senders`, `max_prepared_transactions`, or `max_locks_per_transaction` are lower than the primary's values. Operators can pin matching limits via explicit overrides or resource-budget variables on smaller replicas, and `max_worker_processes` floors at `8` so low-core standbys remain compatible with standard primaries.
- **Reload-only vs. restart-required configuration changes**: Updating client host-based authentication rules or reload-safe server settings reloads the active database service without dropping client connections, whereas updating startup-only parameters (`listen_addresses`, `port`, `shared_buffers`, `max_connections`, `wal_level`, `max_worker_processes`, `max_wal_senders`, `max_replication_slots`, `huge_pages`, `wal_buffers`, `shared_preload_libraries`) triggers a controlled service restart only when those settings actually change.
- **Missing or contradictory replication settings**: Configuring `percona_postgresql_role: "replica"` without `percona_postgresql_primary_host`, `percona_postgresql_replication_user`, or `percona_postgresql_replication_password`, or setting `percona_postgresql_wal_level: "minimal"` while `percona_postgresql_max_wal_senders > 0`, fails pre-flight validation with an actionable error message before altering host state.
- **Database and user provisioning on read-only replicas**: `percona_postgresql_databases` and `percona_postgresql_users` execute only on writable `primary` nodes because catalog changes replicate automatically from primary to standbys.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The role MUST validate at the start of execution that the target host belongs to a supported OS family (`Debian` or `RedHat`) and validate all input variables before modifying packages, data directories, or configurations, including:
  - Supported `percona_postgresql_version` (`"18"`, `"17"`, `"16"`, `"ppg-18"`, `"ppg-17"`, or `"ppg-16"`);
  - Valid `percona_postgresql_role` (`"primary"` or `"replica"`);
  - Valid `percona_postgresql_port` (`1` to `65535`);
  - Valid `percona_postgresql_tune_workload` (`"web"`, `"oltp"`, `"dw"`, `"mixed"`, or `"desktop"`);
  - Valid `percona_postgresql_tune_storage_type` (`"ssd"`, `"hdd"`, or `"san"`);
  - Positive integer values whenever `percona_postgresql_tune_total_memory_mb`, `percona_postgresql_tune_cpu_cores`, or `percona_postgresql_max_connections` are specified;
  - Non-empty `percona_postgresql_primary_host`, `percona_postgresql_replication_user`, and `percona_postgresql_replication_password` when `percona_postgresql_role` is `"replica"`;
  - Compatible `percona_postgresql_wal_level` (cannot be `"minimal"` when `percona_postgresql_max_wal_senders > 0`).
- **FR-002**: The role MUST configure the official Percona repository (via `percona-release` enabling `ppg-<version>`, disabling any conflicting distribution `postgresql` AppStream module on `RedHat`-family systems where applicable) and install Percona Distribution for PostgreSQL server, client, contrib, version-matched `pg_stat_monitor` (when `percona_postgresql_pg_stat_monitor_enabled` is `true`, default `true`), and any additional packages in `percona_postgresql_extra_packages` for the configured major version (default `"18"` / `ppg-18`), preloading `pg_stat_monitor` in `shared_preload_libraries` (merged cleanly with `percona_postgresql_shared_preload_libraries`) when enabled, while isolating OS-specific package names, service names, service user/group (`postgres:postgres`), binary directories, data directories, and configuration paths by OS family.
- **FR-003**: On `primary` nodes, the role MUST safely initialize the database cluster only when the data directory is uninitialized (leaving existing primary clusters untouched), fail fast if `standby.signal` is present unless `percona_postgresql_promote_standby` is `true` (in which case it promotes the standby to a writable primary and clears standby connection settings), ensure `postgresql.conf` includes a dedicated managed drop-in configuration directory (`conf.d/`), and render managed server parameters into a high-precedence drop-in file (`99-percona-managed.conf`) so vendor paths and runtime auto-configuration stay intact.
- **FR-004**: The role MUST ensure the Percona PostgreSQL service is enabled at boot and active, reloading the service when only client access rules or reload-safe parameters change and restarting the service only when postmaster-startup parameters change.
- **FR-005**: When `percona_postgresql_auto_tune_enabled` is `true` (the default), the role MUST derive effective server RAM (in MiB, from `min(host_total_memory_mb, active_cgroup_memory_limit_mb)` when cgroup limits apply, or `percona_postgresql_tune_total_memory_mb` if explicitly set) and effective CPU cores (from `min(host_vcpus, ceil(active_cgroup_cpu_quota))` when cgroup quotas apply, or `percona_postgresql_tune_cpu_cores` if explicitly set) and compute tuning parameters according to `percona_postgresql_tune_workload` and `percona_postgresql_tune_storage_type`:
  - `max_connections`: workload default (`200` for `web`, `300` for `oltp`, `40` for `dw`, `100` for `mixed`, `20` for `desktop`) unless overridden by `percona_postgresql_max_connections`.
  - `shared_buffers`: `25%` of effective RAM for `web`, `oltp`, `dw`, and `mixed`, or `6.25%` (`1/16`) for `desktop`, enforcing a minimum floor of `16MB` (`128MB` when effective RAM >= `512` MiB).
  - `effective_cache_size`: `75%` of effective RAM for `web`, `oltp`, `dw`, and `mixed`, or `25%` for `desktop`.
  - `maintenance_work_mem`: `effective_ram / 16` for `web`, `oltp`, `mixed`, and `desktop`, or `effective_ram / 8` for `dw`, clamped between `16MB` and `2GB` (`2048MB`).
  - `work_mem`: derived from `(effective_ram - shared_buffers) / ((max_connections + max_worker_processes) * factor)` with workload factor `3` (`web`, `oltp`), `6` (`mixed`, `dw`), or `18` (`desktop`), normalizing any explicit `percona_postgresql_shared_buffers` size string (`kB`, `MB`, `GB`, or `TB`) into MiB (clamping `effective_ram - shared_buffers >= 0`) and enforcing a minimum floor of `4MB`.
  - `wal_buffers`: `1/32` (`~3%`) of active `shared_buffers` (including explicit `percona_postgresql_shared_buffers` overrides normalized into KiB) capped at `16MB`, or `-1` (automatic) when the calculated value is below `32kB`.
  - `checkpoint_completion_target`: `0.9`; `min_wal_size` and `max_wal_size`: `1GB`/`4GB` (`web`, `mixed`), `2GB`/`8GB` (`oltp`), `4GB`/`16GB` (`dw`), and `100MB`/`2GB` (`desktop`).
  - Storage planner and I/O settings: `random_page_cost` = `1.1` (`ssd`, `san`) or `4.0` (`hdd`); `effective_io_concurrency` = `200` (`ssd`), `300` (`san`), or `2` (`hdd`).
  - CPU parallelism settings: `max_worker_processes` = `max(8, effective_cpus)`; when `effective_cpus >= 2`, `max_parallel_workers` = `effective_cpus`, `max_parallel_workers_per_gather` = `min(floor(effective_cpus / 2), 4)` for `web`/`oltp`/`mixed` (`floor(effective_cpus / 2)` for `dw`, `min(floor(effective_cpus / 2), 2)` for `desktop`), and `max_parallel_maintenance_workers` = `min(floor(effective_cpus / 2), 4)`.
  - `huge_pages`: `"try"` when effective RAM >= `32768` MiB (32 GiB), `"off"` otherwise.
- **FR-006**: Explicit tuning overrides (`percona_postgresql_max_connections`, `percona_postgresql_shared_buffers`, `percona_postgresql_effective_cache_size`, `percona_postgresql_work_mem`, `percona_postgresql_maintenance_work_mem`) and `percona_postgresql_extra_config` MUST take precedence over auto-tuned values; when `percona_postgresql_auto_tune_enabled` is `false`, auto-calculated tuning parameters MUST be omitted unless explicitly set (`max_connections` falls back to `percona_postgresql_max_connections` if set or `100` by default).
- **FR-007**: The role MUST enforce `password_encryption` (default `"scram-sha-256"`), optionally configure the `postgres` superuser password when `percona_postgresql_postgres_password` is non-empty while preserving local OS `peer` socket access for local administration, and manage `pg_hba.conf` rules combining loopback-only default TCP access (`127.0.0.1/32` and `::1/128` using `percona_postgresql_hba_auth_method`), optional `percona_postgresql_client_cidrs` subnet rules (`host all all <cidr> <auth_method>`), primary replication CIDR entries (`percona_postgresql_replication_client_cidrs`), and custom `percona_postgresql_hba_entries`, denying unallowlisted remote TCP client connections by default.
- **FR-008**: When `percona_postgresql_role` is `"primary"`, the role MUST configure streaming replication server settings (`wal_level`, `max_wal_senders`, `max_replication_slots`, `wal_keep_size`, `hot_standby`, `synchronous_commit`, and optional `synchronous_standby_names`), ensure `percona_postgresql_replication_user` exists with `LOGIN` and `REPLICATION` privileges whenever `percona_postgresql_replication_password` is non-empty, and idempotently ensure any physical replication slots listed in `percona_postgresql_replication_slots` exist.
- **FR-009**: When `percona_postgresql_role` is `"replica"`, the role MUST:
  - Protect any pre-existing non-standby data directory from accidental overwrite unless it was freshly auto-initialized by initial package installation in the current run or `percona_postgresql_replica_force_reinit` is `true`;
  - Bootstrap uninitialized or eligible replica hosts from `percona_postgresql_primary_host`:`percona_postgresql_primary_port` via streaming base backup using replication credentials (and `percona_postgresql_primary_slot_name` if configured), creating `standby.signal` and standby connection configuration;
  - Skip base backup on subsequent runs when `standby.signal` already exists while keeping `primary_conninfo`, `primary_slot_name`, and `hot_standby` settings synchronized and running the instance in read-only hot-standby mode.
- **FR-010**: On writable `primary` nodes, the role MUST idempotently ensure the `pg_stat_monitor` extension is enabled in the default `postgres` database when `percona_postgresql_pg_stat_monitor_enabled` is `true`, and idempotently manage databases and extensions declared in `percona_postgresql_databases` (`name`, optional `owner`, `encoding`, `lc_collate`, `lc_ctype`, `template`, `extensions` list, and `state`) and database roles/users declared in `percona_postgresql_users` (`name`, `password`, optional `role_attr_flags`, optional `privs` / database privilege grants, and `state`) without requiring external host language driver packages.
- **FR-011**: The role MUST expose user-tunable, `percona_postgresql_`-prefixed variables with clear defaults and comments, including at minimum:
  - `percona_postgresql_version` (default `"18"`)
  - `percona_postgresql_role` (`"primary"` or `"replica"`, default `"primary"`)
  - `percona_postgresql_listen_addresses` (default `"*"`)
  - `percona_postgresql_port` (default `5432`)
  - `percona_postgresql_postgres_password` (default `""`)
  - `percona_postgresql_password_encryption` (default `"scram-sha-256"`)
  - `percona_postgresql_hba_auth_method` (default `"scram-sha-256"`)
  - `percona_postgresql_client_cidrs` (default `[]`)
  - `percona_postgresql_hba_entries` (default `[]`)
  - `percona_postgresql_auto_tune_enabled` (boolean, default `true`)
  - `percona_postgresql_tune_workload` (`"web"`, `"oltp"`, `"dw"`, `"mixed"`, `"desktop"`, default `"web"`)
  - `percona_postgresql_tune_storage_type` (`"ssd"`, `"hdd"`, `"san"`, default `"ssd"`)
  - `percona_postgresql_tune_total_memory_mb` (optional integer override, default `null`)
  - `percona_postgresql_tune_cpu_cores` (optional integer override, default `null`)
  - `percona_postgresql_max_connections` (optional integer override, default `null`)
  - `percona_postgresql_shared_buffers` (optional string override, default `null`)
  - `percona_postgresql_effective_cache_size` (optional string override, default `null`)
  - `percona_postgresql_work_mem` (optional string override, default `null`)
  - `percona_postgresql_maintenance_work_mem` (optional string override, default `null`)
  - `percona_postgresql_extra_config` (dictionary of additional configuration directives, default `{}`)
  - `percona_postgresql_wal_level` (default `"replica"`)
  - `percona_postgresql_max_wal_senders` (default `10`)
  - `percona_postgresql_max_replication_slots` (default `10`)
  - `percona_postgresql_wal_keep_size` (default `"512MB"`)
  - `percona_postgresql_hot_standby` (boolean, default `true`)
  - `percona_postgresql_synchronous_commit` (default `"on"`)
  - `percona_postgresql_synchronous_standby_names` (default `""`)
  - `percona_postgresql_replication_user` (default `"replicator"`)
  - `percona_postgresql_replication_password` (default `""`)
  - `percona_postgresql_replication_client_cidrs` (default `[]`)
  - `percona_postgresql_replication_slots` (default `[]`)
  - `percona_postgresql_primary_host` (default `""`)
  - `percona_postgresql_primary_port` (default `5432`)
  - `percona_postgresql_primary_slot_name` (default `""`)
  - `percona_postgresql_replica_force_reinit` (boolean, default `false`)
  - `percona_postgresql_promote_standby` (boolean, default `false`)
  - `percona_postgresql_databases` (default `[]`)
  - `percona_postgresql_users` (default `[]`)
  - `percona_postgresql_pg_stat_monitor_enabled` (boolean, default `true`)
  - `percona_postgresql_shared_preload_libraries` (list of additional preloaded libraries merged with `pg_stat_monitor` when enabled, default `[]`)
  - `percona_postgresql_extra_packages` (list of additional OS packages, default `[]`)
  - `percona_postgresql_package_state` (default `"present"`)
- **FR-012**: All tasks MUST be strictly idempotent across repeated consecutive runs, conform to the collection's lint, documentation, and continuous-integration registration standards, and pass verification across all 8 supported Linux distributions (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`, `Rocky Linux 10`, `Rocky Linux 9`, `Rocky Linux 8`).

### Key Entities

- **Percona PostgreSQL Instance**: Represents a managed PostgreSQL database cluster on a target host, characterized by major version (default `18`), operational role (`primary` or `replica`), network endpoints (`listen_addresses`, `port`), data/configuration directories, and active service state.
- **Hardware Auto-Tuning Profile**: Represents the computed performance configuration derived from server memory and CPU specifications combined with `workload` (`web`, `oltp`, `dw`, `mixed`, `desktop`) and `storage_type` (`ssd`, `hdd`, `san`), subject to explicit parameter overrides.
- **Streaming Replication Link**: Represents the replication relationship connecting a `primary` node (replication role, authorized replica CIDRs, WAL retention, and optional physical slots) to one or more `replica` nodes (bootstrapped via base backup, marked with `standby.signal`, and streaming via `primary_conninfo`).
- **Client Authentication Policy (`pg_hba` record)**: Represents ordered access control rules governing Unix socket, TCP host, and replication connections with encrypted password authentication (`scram-sha-256` by default).
- **Managed Database & Role (`percona_postgresql_databases` / `percona_postgresql_users` items)**: Represents application databases, extensions, and authenticated database users/roles managed declaratively on `primary` nodes and replicated automatically to `replica` nodes.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Operators can provision Percona Distribution for PostgreSQL in both `primary` and `replica` modes across all 8 supported Linux distributions (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`, `Rocky Linux 10`, `Rocky Linux 9`, `Rocky Linux 8`) in a single automated execution, with the database service enabled, active, and accepting authenticated connections within 60 seconds.
- **SC-002**: When auto-tuning is enabled, 100% of active memory, worker parallelism, WAL/checkpoint, and storage-cost settings in the running database match the deterministic profile calculations, floors, and caps for the server's hardware specifications, and 100% of explicit parameter overrides take precedence over auto-calculated values.
- **SC-003**: In a primary-and-replica deployment, 100% of `primary` nodes accept read/write queries while 100% of `replica` nodes operate in read-only hot-standby recovery mode, establish live streaming replication from the primary, replicate newly committed primary writes within 5 seconds under normal load, and reject direct write queries.
- **SC-004**: 100% of databases, extensions (including bundled query-monitoring telemetry when enabled), and user accounts declared as present are accessible with their configured privileges on primary nodes (and readable on replicas), while unauthorized connection attempts are denied according to the configured client access policy.
- **SC-005**: Running the role a second consecutive time with identical variables (in standalone `primary`, replicated `primary`, or `replica` mode) produces 0 changed tasks, 0 configuration rewrites, and 0 unintended service restarts across all 8 supported Linux distributions.
- **SC-006**: 100% of invalid or unsafe inputs (such as unsupported OS families, invalid workload or storage profiles, missing primary endpoint details on a replica, or attempting to overwrite a pre-existing non-standby cluster without explicit opt-in) are rejected during pre-flight or safety checks before modifying active database data, and all repository lint and multi-distribution verification checks pass with zero errors.

## Assumptions

- Target hosts run `systemd` on 64-bit `Debian`-family (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`) or `RedHat`-family (`Rocky Linux 8`, `Rocky Linux 9`, `Rocky Linux 10`, AlmaLinux, RHEL) distributions with superuser privileges and outbound network access to `repo.percona.com`.
- The role name is `percona_postgresql` (residing under `roles/percona_postgresql/` with all variables prefixed `percona_postgresql_`), consistent with `percona_mysql` and `percona_mongodb` in this collection.
- Percona Distribution for PostgreSQL `18` (`ppg-18`) is used as the default major release because Percona publishes official packages across all 8 target CI distributions, while operators can override `percona_postgresql_version` to `"17"` (`ppg-17`) or `"16"` (`ppg-16`).
- Operational node roles use PostgreSQL-standard naming (`"primary"` and `"replica"`, defaulting to `"primary"`).
- Hardware auto-tuning is enabled by default (`percona_postgresql_auto_tune_enabled: true`) using `workload: "web"` and `storage_type: "ssd"` with industry-standard PGTune calculation formulas and conservative floors/caps so small test VMs, containers, and large production servers all start reliably without manual tuning.
- Managed configuration is isolated in a dedicated drop-in configuration file (`conf.d/99-percona-managed.conf`) so distribution-specific cluster paths and runtime standby connection settings stay cleanly separated.
- Database, user, replication slot, and standby operations use native PostgreSQL command-line utilities installed by the server and client packages without requiring external host language drivers.
- Physical streaming replication (asynchronous by default, with optional synchronous standby configuration and physical replication slots) is the replication scope for v1; external high-availability orchestrators (such as Patroni or repmgr), connection poolers (such as PgBouncer), logical replication publications/subscriptions, TLS certificate issuance, and backup archival daemons (such as pgBackRest) are out of scope for v1.
