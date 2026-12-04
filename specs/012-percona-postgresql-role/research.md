# Phase 0 Research: Percona Distribution for PostgreSQL Role (`percona_postgresql`)

**Feature**: `012-percona-postgresql-role`  
**Date**: 2026-12-03

## 1. Percona Repository & Package Matrix Across All 8 Target Distributions

- **Decision**:
  - **Repository Bootstrap (`percona-release`)**:
    - **Debian Family (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`)**: Install prerequisite packages (`ca-certificates`, `curl`, `gnupg`, `lsb-release`), check `/usr/bin/percona-release`, download `https://repo.percona.com/apt/percona-release_latest.generic_all.deb` to `/tmp/percona-release_latest.generic_all.deb` if missing, install via `ansible.builtin.apt`, and remove the temporary `.deb` file.
    - **RedHat Family (`Rocky Linux 8`, `Rocky Linux 9`, `Rocky Linux 10`, `AlmaLinux`, `RHEL`)**: Install prerequisite packages (`ca-certificates`, `gnupg2`), check `/usr/bin/percona-release`, and install `https://repo.percona.com/yum/percona-release-latest.noarch.rpm` via `ansible.builtin.dnf` with `disable_gpg_check: true` (matching `roles/percona_mysql/tasks/setup-RedHat.yml`).
  - **Version Mapping & `percona-release enable-only`**:
    - Map `percona_postgresql_version` (`"18"`, `"17"`, `"16"`) to Percona repository product code `ppg-<major>` (`ppg-18`, `ppg-17`, `ppg-16`). Verified on `repo.percona.com`: `ppg-18`, `ppg-17`, and `ppg-16` all publish `jammy`, `noble`, `resolute`, `bookworm`, `trixie` APT suites and EL `8`, `9`, `10` YUM repositories.
    - On RedHat-family hosts where `ansible_facts['distribution_major_version'] | int < 10` (EL 8 and EL 9), disable the built-in DNF `postgresql` AppStream module (`dnf -y module disable postgresql`, guarded by `/etc/dnf/modules.d/postgresql.module`) so Percona RPMs are not shadowed by distro streams; skip on EL 10 where DNF modularity was removed.
    - Enable the repository idempotently by checking `/etc/apt/sources.list.d/percona-{{ percona_postgresql_repo_product }}-release.list` (Debian) or `/etc/yum.repos.d/percona-{{ percona_postgresql_repo_product }}-release.repo` (RedHat), running `percona-release enable-only {{ percona_postgresql_repo_product }} release` when absent, and updating the APT cache on Debian.
  - **Verified OS-Specific Package Names**:
    - **Debian Family**: `percona-postgresql-{{ _percona_postgresql_major }}` (pulls server + standard contrib modules), `percona-postgresql-client-{{ _percona_postgresql_major }}`, and when `percona_postgresql_pg_stat_monitor_enabled` is `true`, `percona-pg-stat-monitor{{ _percona_postgresql_major }}` (hyphenated, no separator before major number, e.g., `percona-pg-stat-monitor18`).
    - **RedHat Family**: `percona-postgresql{{ _percona_postgresql_major }}-server`, `percona-postgresql{{ _percona_postgresql_major }}`, `percona-postgresql{{ _percona_postgresql_major }}-contrib`, and when `percona_postgresql_pg_stat_monitor_enabled` is `true`, `percona-pg_stat_monitor{{ _percona_postgresql_major }}` (underscored, e.g., `percona-pg_stat_monitor18`).
  - **Rocky Linux 8 Compatibility**:
    - Keep the standard `raw` Python 3.9 bootstrap in Molecule `prepare.yml` without forcing `ansible_python_interpreter` globally inside role tasks so `ansible.builtin.dnf` continues to respawn cleanly on `/usr/libexec/platform-python`.
- **Rationale**:
  - Checking `repo.percona.com` revealed a subtle naming difference between DEB (`percona-pg-stat-monitor18`) and RPM (`percona-pg_stat_monitor18`), as well as `ppg-18`/`ppg-17`/`ppg-16` coverage across all 8 CI distros including Ubuntu 26.04 (`resolute`), Debian 13 (`trixie`), and EL 10.
  - Guarding `percona-release enable-only <product> release` with repo-file `stat` keeps repeated runs completely idempotent (`changed=0`).
- **Alternatives Considered**:
  - *Hardcoding `.list`/`.repo` URLs without `percona-release`*: Rejected because `percona-release` maintains Percona GPG keyrings and distro codename resolution automatically.
  - *Running `percona-release setup -y ppg-18`*: Rejected because `setup` runs `apt-get update` / `dnf module disable` unconditionally on every invocation, hurting idempotency.

## 2. OS Cluster Layout, Drop-In Configuration (`99-percona-managed.conf`), and Reload-vs-Restart Handler Architecture

- **Decision**:
  - **Task Ordering (`cluster.yml` before `configure.yml`)**:
    - On Debian/Ubuntu, package installation automatically runs `pg_createcluster` to initialize `/var/lib/postgresql/<ver>/main` and `/etc/postgresql/<ver>/main`, and starts `postgresql@<ver>-main`.
    - On RedHat/Rocky, package installation leaves `/var/lib/pgsql/<ver>/data` empty (no `PG_VERSION` and no `postgresql.conf`). Because RedHat stores `postgresql.conf`, `conf.d/`, and `pg_hba.conf` inside `PGDATA`, `cluster.yml` MUST initialize (for `primary`) or base-backup (for `replica`) `PGDATA` **before** `configure.yml` deploys `conf.d/99-percona-managed.conf` and `pg_hba.conf`.
    - On `primary` nodes, initialize uninitialized clusters via `<bin_dir>/initdb -D <data_dir> --encoding=UTF8 --locale=C.UTF-8` (or `postgresql-<ver>-setup initdb` on RedHat / `pg_createcluster` on Debian if missing), guarded by `stat` on `{{ percona_postgresql_data_dir }}/PG_VERSION`.
  - **Service Unit Targeting**:
    - On Debian/Ubuntu, manage the actual cluster daemon unit `postgresql@{{ _percona_postgresql_major }}-main` (`postgresql` is a `oneshot` umbrella target that does not reflect cluster reload/restart health cleanly), while ensuring the umbrella `postgresql` service is also enabled at boot.
    - On RedHat/Rocky, manage `postgresql-{{ _percona_postgresql_major }}`.
  - **Drop-In Configuration & Reload-vs-Restart Validation Handler**:
    - Ensure `include_dir = 'conf.d'` exists in `{{ percona_postgresql_config_dir }}/postgresql.conf` via `ansible.builtin.lineinfile` and create `{{ percona_postgresql_config_dir }}/conf.d` (`owner: postgres`, `group: postgres`, `mode: '0750'`).
    - Render `conf.d/99-percona-managed.conf` (`owner: postgres`, `group: postgres`, `mode: '0640'`) and `pg_hba.conf` (`owner: postgres`, `group: postgres`, `mode: '0640'`).
    - **Handler `"validate and apply postgresql config"`**:
      1. Validate `postgresql.conf` + `conf.d/` syntax offline using `runuser -u postgres -- {{ percona_postgresql_bin_dir }}/postgres -D {{ percona_postgresql_data_dir }} -c config_file={{ percona_postgresql_config_dir }}/postgresql.conf -C shared_buffers`.
      2. Reload the service (`state: reloaded`) so reload-safe GUCs and `pg_hba.conf` take effect immediately without dropping active connections.
      3. Check `SELECT count(*) FROM pg_catalog.pg_file_settings WHERE error IS NOT NULL;` and `SELECT count(*) FROM pg_catalog.pg_hba_file_rules WHERE error IS NOT NULL;` to catch runtime parse errors immediately.
      4. Query `SELECT count(*) FROM pg_catalog.pg_settings WHERE pending_restart;` (`changed_when: false`) and restart the service (`state: restarted`) **only** when `pending_restart > 0` (such as after changes to `listen_addresses`, `port`, `shared_buffers`, `max_connections`, `wal_level`, `max_worker_processes`, `max_wal_senders`, `max_replication_slots`, `huge_pages`, `wal_buffers`, or `shared_preload_libraries`).
    - **Handler `"reload postgresql"`** (used when only `pg_hba.conf` changes): reloads the service and asserts `pg_hba_file_rules` has zero errors without restarting the server.
  - **Docker `/dev/shm` Awareness for `pg_stat_monitor`**:
    - `pg_stat_monitor` allocates shared memory up to `pg_stat_monitor.pgsm_max` (default `256` MB in `/dev/shm`). Unconfigured Docker containers default `/dev/shm` to `64` MB, causing startup `FATAL: could not resize shared memory segment ...: No space left on device`.
    - In Molecule (`molecule.yml`), configure `shm_size: "512m"` on containers. Additionally, inside auto-tuning/configuration when `percona_postgresql_pg_stat_monitor_enabled` is `true` and `pg_stat_monitor.pgsm_max` is not explicitly specified in `percona_postgresql_extra_config`, inspect `/dev/shm` size (`ansible_facts['mounts']` or `df -Pm /dev/shm`) and cap `pg_stat_monitor.pgsm_max` to `max(16, (shm_total_mb // 2))` whenever `/dev/shm < 320` MiB so even small-shm containers start cleanly.
- **Rationale**:
  - Separating `conf.d/99-percona-managed.conf` preserves OS-specific `data_directory`, `unix_socket_directories`, and `hba_file` defaults in base `postgresql.conf` and keeps `postgresql.auto.conf` untouched.
  - Using `pg_settings.pending_restart` guarantees zero unnecessary restarts on reload-only changes while ensuring postmaster-context parameters always take effect cleanly.
- **Alternatives Considered**:
  - *Always restarting PostgreSQL on any `99-percona-managed.conf` change*: Rejected because changing reload-only parameters (`work_mem`, `effective_cache_size`, `random_page_cost`, `synchronous_commit`) would drop active database connections unnecessarily.
  - *Templating the entire `postgresql.conf`*: Rejected because Debian and RedHat ship incompatible base path/socket/logging settings in `postgresql.conf`.

## 3. Cgroup v1/v2-Aware Hardware Detection & Deterministic PGTune Calculation Engine

- **Decision**:
  - **Effective Hardware Detection**:
    - Detect host physical memory in MiB from `ansible_facts['memtotal_mb']` and host logical CPUs from `ansible_facts['processor_vcpus'] | default(ansible_facts['processor_count'])`.
    - When `percona_postgresql_tune_total_memory_mb` is `null` or `percona_postgresql_tune_cpu_cores` is `null`, inspect active container/slice cgroup limits (resolving the init/current cgroup relative path from `/proc/1/cgroup` under `/sys/fs/cgroup`, plus root `/sys/fs/cgroup/{memory.max,cpu.max}` for cgroup v2 and `/sys/fs/cgroup/memory/memory.limit_in_bytes` + `/sys/fs/cgroup/cpu/cpu.cfs_quota_us` / `cpu.cfs_period_us` for cgroup v1).
    - Compute `effective_ram_mb = min(host_ram_mb, cgroup_mem_limit_mb)` (ignoring sentinel unlimited values such as `"max"` or `>= 2^60`) and `effective_cpus = max(1, min(host_vcpus, ceil(cgroup_cpu_quota / cgroup_cpu_period)))`.
    - Explicit overrides (`percona_postgresql_tune_total_memory_mb`, `percona_postgresql_tune_cpu_cores`) bypass hardware/cgroup detection directly.
  - **Deterministic PGTune Calculation Rules (`percona_postgresql_auto_tune_enabled: true`)**:
    - Compute all memory units in integer `MB` or `kB` strings (e.g., `"256MB"`, `"4MB"`, `"768MB"`), avoiding floats or decimals that PostgreSQL rejects on integer-typed GUC parsing:
      - `max_connections`: explicit `percona_postgresql_max_connections` if set, else workload default (`web`: `200`, `oltp`: `300`, `dw`: `40`, `mixed`: `100`, `desktop`: `20`).
      - `shared_buffers`: explicit `percona_postgresql_shared_buffers` if set, else `max(floor_mb, (effective_ram_mb * 0.25) | int)` for `web`/`oltp`/`dw`/`mixed` or `max(floor_mb, (effective_ram_mb // 16))` for `desktop`, where `floor_mb = 128 if effective_ram_mb >= 512 else 16`.
      - `effective_cache_size`: explicit `percona_postgresql_effective_cache_size` if set, else `max(16, (effective_ram_mb * 0.75) | int)` for `web`/`oltp`/`dw`/`mixed` or `max(16, (effective_ram_mb * 0.25) | int)` for `desktop`.
      - `maintenance_work_mem`: explicit `percona_postgresql_maintenance_work_mem` if set, else `min(2048, max(16, effective_ram_mb // (8 if workload == 'dw' else 16)))`.
      - `max_worker_processes`: `[8, effective_cpus] | max`.
      - `work_mem`: explicit `percona_postgresql_work_mem` if set, else `max(4, ((effective_ram_mb - shared_buffers_mb) * 1024 // ((max_connections + max_worker_processes) * factor)))` converted cleanly (`>= 4MB` in whole `MB` or `kB`; factor = `3` for `web`/`oltp`, `6` for `mixed`/`dw`, `18` for `desktop`).
      - `wal_buffers`: `shared_buffers_kb // 32`; if `< 32` kB use `"-1"`, else cap at `16384` kB (`"16MB"` when cleanly divisible or `"<N>kB"`).
      - `checkpoint_completion_target`: `0.9`; `min_wal_size` / `max_wal_size`: `1GB`/`4GB` (`web`, `mixed`), `2GB`/`8GB` (`oltp`), `4GB`/`16GB` (`dw`), `100MB`/`2GB` (`desktop`).
      - `random_page_cost`: `1.1` (`ssd`, `san`) or `4.0` (`hdd`); `effective_io_concurrency`: `200` (`ssd`), `300` (`san`), or `2` (`hdd`).
      - Parallelism (emitted when `effective_cpus >= 2`): `max_parallel_workers = effective_cpus`; `max_parallel_workers_per_gather = min(effective_cpus // 2, 4)` (`effective_cpus // 2` for `dw`, `min(effective_cpus // 2, 2)` for `desktop`); `max_parallel_maintenance_workers = min(effective_cpus // 2, 4)`.
      - `huge_pages`: `"try"` if `effective_ram_mb >= 32768`, else `"off"`.
  - **Precedence**:
    - Explicit tuning variables (`percona_postgresql_max_connections`, `percona_postgresql_shared_buffers`, etc.) override auto-tuned values; `percona_postgresql_extra_config` overlays everything else at the bottom of `99-percona-managed.conf` (omitting keys whose value is `none`).
- **Rationale**:
  - Reading `/proc/1/cgroup` ensures cgroup limits work even inside Molecule Docker containers configured with `cgroupns_mode: host`, matching real Kubernetes/systemd-slice/Docker production environments.
- **Alternatives Considered**:
  - *Installing external `pgtune` packages or Python scripts on target hosts*: Rejected to preserve zero external target-host script/package dependencies and keep tuning completely declarative inside Ansible Jinja/facts.

## 4. Zero-Driver Native CLI Administration & Idempotent SCRAM-SHA-256 Password Verification

- **Decision**:
  - Execute all local SQL and cluster commands using `runuser -u {{ percona_postgresql_user }} -- {{ percona_postgresql_bin_dir }}/psql -XAtq` (rather than `become_user: postgres` + `community.postgresql`), avoiding `psycopg2` dependencies on target hosts and avoiding Ansible temp-file `setfacl` permission issues on minimal containers with `become_method: su`.
  - Pass SQL statements safely via stdin or parameterized `-v` variables / `format()` / dollar-quoting where applicable, never relying on fragile shell interpolation of unescaped user passwords.
  - **Idempotent SCRAM-SHA-256 Password Verification & Hashing**:
    - Before running `ALTER ROLE ... WITH PASSWORD ...`, query `SELECT rolpassword FROM pg_authid WHERE rolname = ...;` (`no_log: true`).
    - When `password_encryption == 'scram-sha-256'` (default) and the stored value starts with `SCRAM-SHA-256$`, verify locally using a small inline Python 3 standard-library check (`hashlib.pbkdf2_hmac('sha256', ...)`, `hmac`, `base64`, `unicodedata`) whether the stored verifier already matches the desired plaintext password.
    - If it matches, skip `ALTER ROLE` (`changed: false`); if it differs (or is unset/MD5), compute a fresh `SCRAM-SHA-256$4096:<salt>$<StoredKey>:<ServerKey>` verifier in Python (or via `ALTER ROLE` if non-SCRAM encryption is configured) so `ALTER ROLE` updates only when required and plaintext passwords never appear in PostgreSQL server logs.
  - **Execution Order**:
    - Run `users.yml` before `databases.yml` so databases referencing a newly created `owner` succeed on the first pass; apply database and PostgreSQL 15+ `public` schema privilege grants after target databases exist.
    - When `percona_postgresql_pg_stat_monitor_enabled` is `true`, ensure `CREATE EXTENSION IF NOT EXISTS pg_stat_monitor;` is applied idempotently in the `postgres` database on `primary` nodes (checking `pg_extension` first so repeat runs report `changed=0`).
- **Rationale**:
  - Matches the `percona_mysql` and `percona_mongodb` roles in this collection (zero Python driver / external collection dependencies), while solving the classic Ansible CLI pitfall where `ALTER ROLE` on every run marks `changed=true` or exposes secrets in logs.
- **Alternatives Considered**:
  - *Requiring `community.postgresql` and `python3-psycopg2`*: Rejected because `community.postgresql` is not in `galaxy.yml` and Rocky Linux 8 Python 3.9 lacks matching `dnf` `python39-psycopg2` RPMs.

## 5. Streaming Replication Bootstrap, `.pgpass` Isolation, and Split-Brain Promotion Guard

- **Decision**:
  - **Replica Credentials in `.pgpass`**:
    - On `replica` nodes, template `{{ percona_postgresql_postgres_home }}/.pgpass` (`owner: postgres`, `group: postgres`, `mode: '0600'`) containing `{{ percona_postgresql_primary_host }}:{{ percona_postgresql_primary_port }}:replication:{{ percona_postgresql_replication_user }}:{{ percona_postgresql_replication_password }}`.
  - **Base Backup Bootstrap Without `-R`**:
    - Determine cluster state before package installation (`_percona_postgresql_preinstall_data_stat`) and after package installation (`_percona_postgresql_postinstall_data_stat`) to distinguish:
      1. Already a standby (`standby.signal` exists) -> skip `pg_basebackup` completely (`changed=0`).
      2. Uninitialized (`PG_VERSION` absent) OR freshly auto-created by initial package installation in the current run (`Debian` package `changed` when `PG_VERSION` was absent before install) OR `percona_postgresql_replica_force_reinit: true` -> stop local PostgreSQL service, clear `PGDATA` contents safely, run `runuser -u postgres -- env PGPASSFILE={{ percona_postgresql_postgres_home }}/.pgpass {{ percona_postgresql_bin_dir }}/pg_basebackup -h {{ percona_postgresql_primary_host }} -p {{ percona_postgresql_primary_port }} -U {{ percona_postgresql_replication_user }} -D {{ percona_postgresql_data_dir }} -Fp -Xs -P --no-password` (plus `-S {{ percona_postgresql_primary_slot_name }}` when slot name is set), and create `{{ percona_postgresql_data_dir }}/standby.signal` (`mode: '0600'`, `owner: postgres`, `group: postgres`).
      3. Pre-existing non-standby cluster existed before the role ran and `percona_postgresql_replica_force_reinit: false` -> `ansible.builtin.fail` immediately to protect existing primary/standalone data.
    - Omit `-R` from `pg_basebackup` and instead manage `primary_conninfo` (`'host=... port=... user=... passfile=...'`) and `primary_slot_name` inside `conf.d/99-percona-managed.conf` so `postgresql.auto.conf` does not shadow future `primary_host`/`primary_slot_name` updates or embed plaintext passwords inside `PGDATA`.
    - Cross-OS note: if a RedHat replica runs `pg_basebackup` against a Debian primary (where `postgresql.conf` lived in `/etc/postgresql/` rather than `PGDATA`), ensure `{{ percona_postgresql_config_dir }}/postgresql.conf` exists with baseline `include_dir = 'conf.d'` and `hba_file`/`ident_file` before starting the RedHat replica.
  - **Split-Brain Guard on `primary`**:
    - On `primary` nodes, check `{{ percona_postgresql_data_dir }}/standby.signal`. If present and `percona_postgresql_promote_standby` is `false` (default), fail fast with an explicit split-brain protection message. If `percona_postgresql_promote_standby` is `true`, ensure PostgreSQL is running, execute `runuser -u postgres -- {{ percona_postgresql_bin_dir }}/pg_ctl -D {{ percona_postgresql_data_dir }} promote -W`, wait until `SELECT NOT pg_is_in_recovery()` is true, and clear standby configuration on re-template.
- **Rationale**:
  - Handles Debian's automatic `pg_createcluster` behavior cleanly without requiring `percona_postgresql_replica_force_reinit: true` on fresh Debian/Ubuntu replicas while strictly protecting real pre-existing clusters from accidental wipe.
- **Alternatives Considered**:
  - *Using `pg_basebackup -R`*: Rejected because `-R` writes `primary_conninfo` with plaintext password into `postgresql.auto.conf`, which overrides `99-percona-managed.conf` on subsequent runs.

## 6. Two-Container Multi-Distro Molecule Topology (`pg-primary` + `pg-replica`)

- **Decision**:
  - Configure `roles/percona_postgresql/molecule/default/molecule.yml` with two privileged systemd containers (matching `roles/percona_mysql/molecule/default/molecule.yml`) plus `shm_size: "512m"` (to give `pg_stat_monitor` ample `/dev/shm` space):
    - `pg-primary${MOLECULE_INSTANCE_SUFFIX}` (`groups: [pg_primary]`)
    - `pg-replica${MOLECULE_INSTANCE_SUFFIX}` (`groups: [pg_replica]`)
  - In `converge.yml`:
    - Play 0 gathers facts across `all` hosts so `pg_primary` knows `pg_replica`'s container IP address.
    - Play 1 converges `pg_primary` with `percona_postgresql_role: "primary"`, `percona_postgresql_tune_total_memory_mb: 1024`, `percona_postgresql_tune_cpu_cores: 2`, `percona_postgresql_tune_workload: "oltp"`, `percona_postgresql_tune_storage_type: "ssd"`, `percona_postgresql_max_connections: 100`, `percona_postgresql_replication_client_cidrs: ["{{ replica_ip }}/32"]`, `percona_postgresql_replication_slots: ["replica_slot_1"]`, `percona_postgresql_client_cidrs: ["127.0.0.1/32"]`, a custom `hba_entry`, sample database `app_db` with `pg_trgm` extension, and sample user `app_user` with privileges.
    - Play 2 converges `pg_replica` with `percona_postgresql_role: "replica"`, `percona_postgresql_primary_host: "{{ primary_ip }}"`, `percona_postgresql_primary_slot_name: "replica_slot_1"`, `percona_postgresql_tune_total_memory_mb: 1024`, `percona_postgresql_tune_cpu_cores: 2`, `percona_postgresql_tune_workload: "oltp"`, and `percona_postgresql_max_connections: 100`.
  - In `verify.yml`:
    - Assert systemd service active/enabled and permissions on `99-percona-managed.conf` (`'0640'`), `pg_hba.conf` (`'0640'`), and `.pgpass` (`'0600'` on replica).
    - Assert `pg_stat_monitor` is preloaded and active on `pg_primary` (`pg_extension` + `SELECT count(*) >= 0 FROM pg_stat_monitor;`).
    - Assert deterministic auto-tuned settings (`shared_buffers = 256MB`, `effective_cache_size = 768MB`, `maintenance_work_mem = 64MB`, `max_connections = 100`, `random_page_cost = 1.1`, `effective_io_concurrency = 200`, `max_worker_processes = 8`, `max_parallel_workers = 2`).
    - Assert SCRAM authentication works for `app_user` on `app_db`, unallowlisted/wrong-password attempts fail, `pg_primary` reports `pg_is_in_recovery() = false` with active streaming slot `replica_slot_1`, and `pg_replica` reports `pg_is_in_recovery() = true`, rejects `CREATE TABLE` writes, and replicates a probe row inserted on `pg_primary` within 5 seconds.
- **Rationale**:
  - Covers every user story (install + `pg_stat_monitor` + DB/user/HBA, deterministic auto-tuning, and live primary-to-replica streaming replication + idempotency) across all 8 CI distributions (`ubuntu2204`, `ubuntu2404`, `ubuntu2604`, `debian12`, `debian13`, `rockylinux10`, `rockylinux9`, `rockylinux8`).
- **Alternatives Considered**:
  - *Single-container testing only*: Rejected because it cannot verify real network base backup, `.pgpass`, `pg_hba` replication rules, physical slot streaming, and read-only standby replay.
