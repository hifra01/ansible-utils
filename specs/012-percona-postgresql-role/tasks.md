---

description: "Task list for Percona Distribution for PostgreSQL Role (percona_postgresql) implementation"
---

# Tasks: Percona Distribution for PostgreSQL Role (`percona_postgresql`)

**Input**: Design documents from `/specs/012-percona-postgresql-role/`

**Prerequisites**: [plan.md](plan.md) (required), [spec.md](spec.md) (required for user stories), [research.md](research.md), [data-model.md](data-model.md), [contracts/role-interface.md](contracts/role-interface.md), [quickstart.md](quickstart.md)

**Tests**: Linting (`yamllint .`, `ansible-lint`) and multi-distro Molecule verification (`./test-matrix.sh -r percona_postgresql` across all 8 CI images using the 2-container `pg-primary` + `pg-replica` scenario) are mandatory per Constitution Principle V.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., `US1`, `US2`, `US3`)
- Include exact file paths in descriptions

## Path Conventions

- **Ansible role**: `roles/percona_postgresql/` (`defaults/`, `vars/`, `tasks/`, `handlers/`, `templates/`, `meta/`, `tests/`, `molecule/default/`, `README.md`)
- **CI workflow**: `.github/workflows/ci.yml`
- **Repository documentation**: `AGENTS.md`, `README.md`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Scaffold the `percona_postgresql` role and default Molecule scenario using official CLI tools per Constitution Principle II

- [ ] T001 Scaffold the `percona_postgresql` role skeleton using `ansible-galaxy role init --init-path roles percona_postgresql` to create `roles/percona_postgresql/`
- [ ] T002 Remove the unused generated `roles/percona_postgresql/files/` directory and initialize the default Molecule scenario using `molecule init scenario default` inside `roles/percona_postgresql/molecule/default/`
- [ ] T003 Remove any generated `roles/percona_postgresql/molecule/default/create.yml` or `roles/percona_postgresql/molecule/default/destroy.yml` and configure the 2-container (`pg-primary${MOLECULE_INSTANCE_SUFFIX}` in group `pg_primary` and `pg-replica${MOLECULE_INSTANCE_SUFFIX}` in group `pg_replica`, privileged systemd Docker driver, `shm_size: "512m"`, `/sys/fs/cgroup:/sys/fs/cgroup:rw`, `cgroupns_mode: host`, `become_method: su`, `${MOLECULE_DISTRO}` image) setup in `roles/percona_postgresql/molecule/default/molecule.yml` using `roles/percona_mysql/molecule/default/molecule.yml` as baseline
- [ ] T004 [P] Create `roles/percona_postgresql/molecule/default/prepare.yml` with the RHEL/Rocky 8 `python39` `raw` bootstrap across `hosts: all` (without forcing `ansible_python_interpreter` via `set_fact` so `dnf` respawns cleanly on `/usr/libexec/platform-python`)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core Galaxy metadata, OS-family variables, user-tunable defaults, repository setup, input validation, package installation, and validation/reload handlers that MUST be complete before any user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T005 [P] Populate Galaxy metadata (`author`, `description`, `license: MIT`, `min_ansible_version: "2.21.0"`, `platforms` for Debian, Ubuntu, and EL 8/9/10, and PostgreSQL/Percona `galaxy_tags`) in `roles/percona_postgresql/meta/main.yml`
- [ ] T006 [P] Define Debian-family variables (`_percona_postgresql_major`, `percona_postgresql_prerequisite_packages`, `percona_postgresql_packages`, `percona_postgresql_pg_stat_monitor_package: "percona-pg-stat-monitor{{ _percona_postgresql_major }}"`, `percona_postgresql_user: "postgres"`, `percona_postgresql_group: "postgres"`, `percona_postgresql_postgres_home: "/var/lib/postgresql"`, `percona_postgresql_service_name: "postgresql@{{ _percona_postgresql_major }}-main"`, `percona_postgresql_umbrella_service_name: "postgresql"`, `percona_postgresql_bin_dir`, `percona_postgresql_data_dir`, `percona_postgresql_config_dir`, `percona_postgresql_main_config_file`, `percona_postgresql_dropin_dir`, `percona_postgresql_dropin_config_file`, `percona_postgresql_hba_file`, `percona_postgresql_socket_dir`) in `roles/percona_postgresql/vars/Debian.yml`
- [ ] T007 [P] Define RedHat-family variables (`_percona_postgresql_major`, `percona_postgresql_prerequisite_packages`, `percona_postgresql_packages`, `percona_postgresql_pg_stat_monitor_package: "percona-pg_stat_monitor{{ _percona_postgresql_major }}"`, `percona_postgresql_user: "postgres"`, `percona_postgresql_group: "postgres"`, `percona_postgresql_postgres_home: "/var/lib/pgsql"`, `percona_postgresql_service_name: "postgresql-{{ _percona_postgresql_major }}"`, `percona_postgresql_umbrella_service_name: ""`, `percona_postgresql_bin_dir`, `percona_postgresql_data_dir`, `percona_postgresql_config_dir`, `percona_postgresql_main_config_file`, `percona_postgresql_dropin_dir`, `percona_postgresql_dropin_config_file`, `percona_postgresql_hba_file`, `percona_postgresql_socket_dir`) in `roles/percona_postgresql/vars/RedHat.yml`
- [ ] T008 [P] Define all user-tunable `percona_postgresql_*` default variables with explanatory comments in `roles/percona_postgresql/defaults/main.yml` adhering to `data-model.md` constraints: `percona_postgresql_version: "18"` (`One of "18", "17", "16", "ppg-18", "ppg-17", "ppg-16" (mapped to ppg-18, ppg-17, ppg-16)`), `percona_postgresql_role: "primary"` (`Must be "primary" or "replica"`), `percona_postgresql_listen_addresses: "*"` (`Non-empty comma-separated listen addresses or "*"`), `percona_postgresql_port: 5432` (`Integer between 1 and 65535`), `percona_postgresql_postgres_password: ""` (`Optional superuser password; local OS peer socket access always preserved`), `percona_postgresql_password_encryption: "scram-sha-256"` (`Must be "scram-sha-256" or "md5"`), `percona_postgresql_hba_auth_method: "scram-sha-256"` (`Valid PostgreSQL auth method (e.g., "scram-sha-256", "md5", "trust", "reject")`), `percona_postgresql_client_cidrs: []` (`CIDRs granted host all all <cidr> <hba_auth_method>`), `percona_postgresql_hba_entries: []` (`Custom rules with type, database, user, optional address, auth_method, optional auth_options`), `percona_postgresql_auto_tune_enabled: true` (`Boolean (true / false)`), `percona_postgresql_tune_workload: "web"` (`Must be "web", "oltp", "dw", "mixed", or "desktop"`), `percona_postgresql_tune_storage_type: "ssd"` (`Must be "ssd", "hdd", or "san"`), `percona_postgresql_tune_total_memory_mb: null` (`If non-null, positive integer (>= 64 MiB); otherwise min(host_ram_mb, cgroup_mem_mb)`), `percona_postgresql_tune_cpu_cores: null` (`If non-null, positive integer (>= 1); otherwise max(1, min(host_vcpus, ceil(cgroup_cpu)))`), `percona_postgresql_max_connections: null` (`If non-null, positive integer (>= 1); overrides workload default (100 if auto-tune off)`), `percona_postgresql_shared_buffers: null` (`If non-null, PostgreSQL size string matching ^\d+\s*(kB|MB|GB|TB)$ (case-insensitive) overriding auto-tune`), `percona_postgresql_effective_cache_size: null` (`If non-null, PostgreSQL size string matching ^\d+\s*(kB|MB|GB|TB)$ (case-insensitive) overriding auto-tune`), `percona_postgresql_work_mem: null` (`If non-null, PostgreSQL size string matching ^\d+\s*(kB|MB|GB|TB)$ (case-insensitive) overriding auto-tune`), `percona_postgresql_maintenance_work_mem: null` (`If non-null, PostgreSQL size string matching ^\d+\s*(kB|MB|GB|TB)$ (case-insensitive) overriding auto-tune`), `percona_postgresql_extra_config: {}` (`Highest-precedence key-value dictionary merged into 99-percona-managed.conf (null omits key)`), `percona_postgresql_pg_stat_monitor_enabled: true` (`Boolean; installs, preloads, and enables pg_stat_monitor in postgres DB`), `percona_postgresql_shared_preload_libraries: []` (`Additional preload libraries merged cleanly with pg_stat_monitor when enabled`), `percona_postgresql_wal_level: "replica"` (`"minimal", "replica", or "logical"; MUST NOT be "minimal" when max_wal_senders > 0`), `percona_postgresql_max_wal_senders: 10` (`Non-negative integer (>= 0)`), `percona_postgresql_max_replication_slots: 10` (`Non-negative integer (>= 0)`), `percona_postgresql_wal_keep_size: "512MB"` (`PostgreSQL size string matching ^\d+\s*(kB|MB|GB|TB)$ (case-insensitive)`), `percona_postgresql_hot_standby: true` (`Boolean`), `percona_postgresql_synchronous_commit: "on"` (`"off", "local", "remote_write", "on", or "remote_apply"`), `percona_postgresql_synchronous_standby_names: ""` (`Empty or valid PostgreSQL standby specification`), `percona_postgresql_replication_user: "replicator"` (`Non-empty when percona_postgresql_role == "replica"`), `percona_postgresql_replication_password: ""` (`Non-empty when percona_postgresql_role == "replica"`), `percona_postgresql_replication_client_cidrs: []` (`List of IPv4/IPv6 CIDR masks allowed for replication connections on primary`), `percona_postgresql_replication_slots: []` (`List of physical replication slot names created idempotently on primary`), `percona_postgresql_primary_host: ""` (`Non-empty IP/hostname required when percona_postgresql_role == "replica"`), `percona_postgresql_primary_port: 5432` (`Integer between 1 and 65535`), `percona_postgresql_primary_slot_name: ""` (`Optional physical slot name passed to pg_basebackup and primary_slot_name`), `percona_postgresql_replica_force_reinit: false` (`Boolean; if true, allows replacing a pre-existing non-standby cluster on a replica`), `percona_postgresql_promote_standby: false` (`Boolean; if true, promotes an existing standby (standby.signal) when role == "primary"`), `percona_postgresql_databases: []`, `percona_postgresql_users: []`, `percona_postgresql_package_state: "present"` (`"present" or "latest"`), `percona_postgresql_extra_packages: []`, `percona_postgresql_apt_release_deb_url`, and `percona_postgresql_yum_release_rpm_url`
- [ ] T009 [P] Implement official Percona APT repository setup (`percona_postgresql_prerequisite_packages`, guarded `/usr/bin/percona-release` DEB download/install/cleanup, and guarded `percona-release enable-only {{ percona_postgresql_repo_product }} release` plus APT cache update) in `roles/percona_postgresql/tasks/setup-Debian.yml`
- [ ] T010 [P] Implement official Percona YUM/DNF repository setup (`percona_postgresql_prerequisite_packages`, guarded `/usr/bin/percona-release` RPM install, guarded `dnf -y module disable postgresql` when `ansible_facts['distribution_major_version'] | int < 10`, and guarded `percona-release enable-only {{ percona_postgresql_repo_product }} release`) in `roles/percona_postgresql/tasks/setup-RedHat.yml`
- [ ] T011 [P] Implement pre-flight input validation in `roles/percona_postgresql/tasks/validate.yml` asserting all `data-model.md` constraints: `percona_postgresql_version` (`One of "18", "17", "16", "ppg-18", "ppg-17", "ppg-16"`), `percona_postgresql_role` (`Must be "primary" or "replica"`), `percona_postgresql_listen_addresses` (`Non-empty comma-separated listen addresses or "*"`), `percona_postgresql_port` (`Integer between 1 and 65535`), `percona_postgresql_password_encryption` (`Must be "scram-sha-256" or "md5"`), `percona_postgresql_hba_auth_method` (`Valid PostgreSQL auth method (e.g., "scram-sha-256", "md5", "trust", "reject")`), `percona_postgresql_tune_workload` (`Must be "web", "oltp", "dw", "mixed", or "desktop"`), `percona_postgresql_tune_storage_type` (`Must be "ssd", "hdd", or "san"`), `percona_postgresql_tune_total_memory_mb` (`If non-null, positive integer (>= 64 MiB)`), `percona_postgresql_tune_cpu_cores` (`If non-null, positive integer (>= 1)`), `percona_postgresql_max_connections` (`If non-null, positive integer (>= 1)`), non-null PostgreSQL size strings (`percona_postgresql_shared_buffers`, `percona_postgresql_effective_cache_size`, `percona_postgresql_work_mem`, `percona_postgresql_maintenance_work_mem`, `percona_postgresql_wal_keep_size` matching `^\d+\s*(kB|MB|GB|TB)$` case-insensitive), `percona_postgresql_wal_level` (`"minimal", "replica", or "logical"; MUST NOT be "minimal" when max_wal_senders > 0`), `percona_postgresql_max_wal_senders` (`Non-negative integer (>= 0)`), `percona_postgresql_max_replication_slots` (`Non-negative integer (>= 0)`), `percona_postgresql_synchronous_commit` (`"off", "local", "remote_write", "on", or "remote_apply"`), `percona_postgresql_primary_host`/`percona_postgresql_replication_user`/`percona_postgresql_replication_password` (`Non-empty when percona_postgresql_role == "replica"`), `percona_postgresql_primary_port` (`Integer between 1 and 65535`), `percona_postgresql_package_state` (`"present" or "latest"`), and item schemas for `percona_postgresql_hba_entries`, `percona_postgresql_databases`, and `percona_postgresql_users`
- [ ] T012 Implement package installation (`percona_postgresql_packages`, conditional `percona_postgresql_pg_stat_monitor_package` when `percona_postgresql_pg_stat_monitor_enabled` is `true`, and `percona_postgresql_extra_packages`) while recording pre-install `{{ percona_postgresql_data_dir }}/PG_VERSION` state (`_percona_postgresql_preinstall_pgversion_stat`) and package change status (`_percona_postgresql_pkg_install`) in `roles/percona_postgresql/tasks/install.yml`
- [ ] T013 [P] Implement offline syntax validation (`postgres -C shared_buffers`), service reload, `pg_file_settings` / `pg_hba_file_rules` error assertions, and `pg_settings.pending_restart`-gated conditional restart handlers (`"validate and apply postgresql config"` and `"reload postgresql"`) in `roles/percona_postgresql/handlers/main.yml`

**Checkpoint**: Foundation ready - user story implementation can now begin

---

## Phase 3: User Story 1 - Install and Manage Percona Distribution for PostgreSQL as a Primary Server (Priority: P1) 🎯 MVP

**Goal**: Install Percona Distribution for PostgreSQL 18 (`ppg-18`) on Debian and RedHat family hosts, initialize clusters safely with standby split-brain protection, deploy `conf.d/99-percona-managed.conf` and `pg_hba.conf` (with `pg_stat_monitor` preloaded and loopback-only default TCP access), and declaratively manage users, databases, extensions, and privileges on primary nodes.

**Independent Test**: Provision a clean supported Linux host with `percona_postgresql_role: "primary"` plus sample `percona_postgresql_databases` and `percona_postgresql_users`; verify the PostgreSQL cluster service is enabled and active in writable primary mode, `pg_stat_monitor` is preloaded and enabled in `postgres`, SCRAM authentication and HBA rules are enforced, declared databases/extensions/users exist with configured privileges, and a second consecutive run produces `changed=0`.

### Implementation for User Story 1

- [ ] T014 [P] [US1] Create `roles/percona_postgresql/templates/99-percona-managed.conf.j2` rendering connectivity & security (`listen_addresses`, `port`, `password_encryption`), deduplicated `shared_preload_libraries` (including `pg_stat_monitor` when `percona_postgresql_pg_stat_monitor_enabled` is `true` merged with `percona_postgresql_shared_preload_libraries`, plus `/dev/shm`-safe `pg_stat_monitor.pgsm_max` cap when `/dev/shm < 320` MiB), baseline connection/override directives, WAL/standby directives (`wal_level`, `max_wal_senders`, `max_replication_slots`, `wal_keep_size`, `hot_standby`, `synchronous_commit`, optional `synchronous_standby_names`), and `percona_postgresql_extra_config` (`null` omits key)
- [ ] T015 [P] [US1] Create `roles/percona_postgresql/templates/pg_hba.conf.j2` rendering ordered client and replication rules (`local all postgres peer`, `local all all {{ percona_postgresql_hba_auth_method }}`, `127.0.0.1/32` and `::1/128`, `percona_postgresql_client_cidrs`, primary `percona_postgresql_replication_client_cidrs`, and custom `percona_postgresql_hba_entries`)
- [ ] T016 [US1] Implement primary cluster initialization and standby split-brain guard in `roles/percona_postgresql/tasks/cluster.yml`: when `percona_postgresql_role == 'primary'`, fail fast if `standby.signal` exists and `percona_postgresql_promote_standby` is `false`, promote via `runuser -u postgres -- {{ percona_postgresql_bin_dir }}/pg_ctl -D {{ percona_postgresql_data_dir }} promote -W` and wait for `NOT pg_is_in_recovery()` when `percona_postgresql_promote_standby` is `true`, and initialize uninitialized clusters via `runuser -u postgres -- {{ percona_postgresql_bin_dir }}/initdb -D {{ percona_postgresql_data_dir }} --encoding=UTF8 --locale=C.UTF-8` when `PG_VERSION` is absent
- [ ] T017 [US1] Implement configuration deployment and service lifecycle in `roles/percona_postgresql/tasks/configure.yml` (ensure `{{ percona_postgresql_dropin_dir }}` mode `'0750'`, ensure `include_dir = 'conf.d'` in `{{ percona_postgresql_main_config_file }}`, render `99-percona-managed.conf` mode `'0640'` notifying `"validate and apply postgresql config"`, render `pg_hba.conf` mode `'0640'` notifying `"reload postgresql"`, enable `percona_postgresql_umbrella_service_name` when non-empty, ensure `percona_postgresql_service_name` is enabled and started, and flush handlers)
- [ ] T018 [P] [US1] Implement zero-driver superuser and user role management in `roles/percona_postgresql/tasks/users.yml` adhering to `data-model.md` item schema (`name` `Non-empty PostgreSQL role/username`, `password` `Plaintext password verified/hashed via SCRAM-SHA-256 against pg_authid`, `role_attr_flags` default `"LOGIN"`, `privs` default `[]`, `state` `"present" or "absent"`), verifying `pg_authid.rolpassword` via Python 3 stdlib PBKDF2-HMAC-SHA256 so repeat runs report `changed=0` (`no_log: true`, `loop_control.loop_var: percona_postgresql_user_item`)
- [ ] T019 [P] [US1] Implement zero-driver database, extension, and privilege management in `roles/percona_postgresql/tasks/databases.yml` enabling `pg_stat_monitor` in the `postgres` database when `percona_postgresql_pg_stat_monitor_enabled` is `true`, managing `percona_postgresql_databases` items (`name` `Non-empty PostgreSQL identifier`, `owner` default `"postgres"`, `encoding` default `"UTF8"`, `lc_collate` default `"C.UTF-8"`, `lc_ctype` default `"C.UTF-8"`, `template` default `"template0"`, `extensions` default `[]`, `state` `"present" or "absent"`) via `loop_control.loop_var: percona_postgresql_db`, and applying `percona_postgresql_users[*].privs` database and PostgreSQL 15+ `public` schema grants
- [ ] T020 [US1] Implement role entrypoint orchestration in `roles/percona_postgresql/tasks/main.yml` starting with the `ansible.builtin.assert` platform guard (`ansible_facts['os_family'] in ['Debian', 'RedHat']`), loading `vars/{{ ansible_facts['os_family'] }}.yml`, and dispatching `validate.yml`, `setup-{{ ansible_facts['os_family'] }}.yml`, `install.yml`, `cluster.yml`, `configure.yml`, plus `users.yml` and `databases.yml` when `percona_postgresql_role == 'primary'`

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently

---

## Phase 4: User Story 2 - Auto-Tune Database Performance Based on Server Specifications (Priority: P2)

**Goal**: Automatically inspect effective host RAM and CPU cores (capped at active cgroup v1/v2 limits when present) and compute deterministic PGTune performance settings across `web`, `oltp`, `dw`, `mixed`, and `desktop` workloads and `ssd`, `hdd`, and `san` storage profiles while respecting explicit per-parameter overrides and opt-out.

**Independent Test**: Converge with `percona_postgresql_auto_tune_enabled: true`, `percona_postgresql_tune_workload: "oltp"`, `percona_postgresql_tune_storage_type: "ssd"`, `percona_postgresql_tune_total_memory_mb: 1024`, `percona_postgresql_tune_cpu_cores: 2`, and `percona_postgresql_max_connections: 100`; verify `pg_settings` reflects `shared_buffers = 256MB`, `effective_cache_size = 768MB`, `maintenance_work_mem = 64MB`, `max_connections = 100`, `random_page_cost = 1.1`, `effective_io_concurrency = 200`, `max_worker_processes = 8`, and `max_parallel_workers = 2`.

### Implementation for User Story 2

- [ ] T021 [US2] Implement cgroup v1/v2-aware resource detection (`/proc/1/cgroup` slice + root `/sys/fs/cgroup/{memory.max,cpu.max}` and v1 `memory.limit_in_bytes` / `cpu.cfs_quota_us` fallback -> `_percona_postgresql_effective_ram_mb` and `_percona_postgresql_effective_cpus`), normalize explicit `percona_postgresql_shared_buffers` (`kB`/`MB`/`GB`/`TB`) to MiB/KiB (clamping `effective_ram_mb - shared_buffers_mb >= 0` before applying the `4MB` `work_mem` floor), and implement deterministic PGTune profile calculations across `web`, `oltp`, `dw`, `mixed`, `desktop` workloads and `ssd`, `hdd`, `san` storage profiles (`max_connections`, `shared_buffers`, `effective_cache_size`, `maintenance_work_mem`, `work_mem`, `wal_buffers`, `checkpoint_completion_target`, `min_wal_size`, `max_wal_size`, `random_page_cost`, `effective_io_concurrency`, `max_worker_processes`, `max_parallel_workers*`, `huge_pages`) in `roles/percona_postgresql/tasks/configure.yml`
- [ ] T022 [US2] Extend `roles/percona_postgresql/templates/99-percona-managed.conf.j2` to emit computed auto-tuned directives when `percona_postgresql_auto_tune_enabled` is `true`, enforce explicit override precedence (`percona_postgresql_max_connections`, `percona_postgresql_shared_buffers`, `percona_postgresql_effective_cache_size`, `percona_postgresql_work_mem`, `percona_postgresql_maintenance_work_mem`, `percona_postgresql_extra_config`), and omit auto-calculated parameters when `percona_postgresql_auto_tune_enabled` is `false`

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently

---

## Phase 5: User Story 3 - Configure Primary-to-Replica Streaming Replication (Priority: P3)

**Goal**: Provision replication roles and physical replication slots on `primary` nodes and safely bootstrap `replica` nodes via `.pgpass` + `pg_basebackup` into read-only hot-standby streaming mode without overwriting pre-existing non-standby data.

**Independent Test**: Converge the 2-container `pg-primary` + `pg-replica` Molecule topology; verify `pg-primary` runs in writable mode with `replicator` and active physical slot `replica_slot_1`, `pg-replica` runs in read-only hot-standby recovery (`pg_is_in_recovery() = t`), rejects direct write queries, replicates newly committed primary rows within 5 seconds, and passes `molecule idempotence` (`changed=0`).

### Implementation for User Story 3

- [ ] T023 [P] [US3] Create `roles/percona_postgresql/templates/pgpass.j2` rendering escaped `<primary_host>:<primary_port>:replication:<replication_user>:<replication_password>` credentials for `{{ percona_postgresql_postgres_home }}/.pgpass`
- [ ] T024 [P] [US3] Implement primary replication role (`LOGIN REPLICATION` with SCRAM-SHA-256 verifier check when `percona_postgresql_replication_password` is non-empty) and idempotent physical replication slot creation (`pg_create_physical_replication_slot` for `percona_postgresql_replication_slots` via `loop_control.loop_var: percona_postgresql_slot`) in `roles/percona_postgresql/tasks/replication.yml`, and include `replication.yml` from `roles/percona_postgresql/tasks/main.yml` when `percona_postgresql_role == 'primary'`
- [ ] T025 [US3] Extend `roles/percona_postgresql/tasks/cluster.yml`, `roles/percona_postgresql/tasks/configure.yml`, and `roles/percona_postgresql/templates/99-percona-managed.conf.j2` for `percona_postgresql_role == 'replica'`: deploy `.pgpass` (`mode: '0600'`, `owner: postgres`, `group: postgres`), protect pre-existing non-standby data directories unless freshly auto-created by initial package installation in the current run (`_percona_postgresql_pkg_install is changed` when `_percona_postgresql_preinstall_pgversion_stat.stat.exists == false`) or `percona_postgresql_replica_force_reinit` is `true`, stop local service and run `pg_basebackup -Fp -Xs -P --no-password` (with optional `-S {{ percona_postgresql_primary_slot_name }}`) + create `standby.signal` (`mode: '0600'`) when `standby.signal` is absent, ensure `postgresql.conf` exists on RedHat if backing up from a Debian primary, and render `primary_conninfo` (with `passfile=...`) and `primary_slot_name` in `99-percona-managed.conf`
- [ ] T026 [US3] Implement end-to-end 2-node (`pg-primary` + `pg-replica`) test plays and assertions in `roles/percona_postgresql/molecule/default/converge.yml` and `roles/percona_postgresql/molecule/default/verify.yml` covering all 3 user stories (service health, `'0640'`/`'0600'` file modes, `pg_stat_monitor` active, deterministic auto-tune + override verification, SCRAM auth + loopback/CIDR HBA enforcement, active physical slot `replica_slot_1`, replica read-only enforcement, live primary-to-replica row replication within 5s, and `block`/`rescue` negative safety checks verifying invalid workload rejection in `validate.yml` and `standby.signal` split-brain protection when `percona_postgresql_role: "primary"` and `percona_postgresql_promote_standby: false`)

**Checkpoint**: All user stories should now be independently functional

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Documentation, CI workflow registration, repository linting, and full 8-distro Molecule verification

- [ ] T027 [P] Update `roles/percona_postgresql/tests/test.yml` to reference `hifra01.utils.percona_postgresql` and write complete role documentation (description, supported platforms, requirements, auto-tuning formulas & cgroup behavior, full `percona_postgresql_*` variables table with defaults, standalone/replication/promotion playbook examples, license) in `roles/percona_postgresql/README.md`
- [ ] T028 [P] Add `percona_postgresql` to the Roles tables in `AGENTS.md` and `README.md`
- [ ] T029 [P] Register `percona_postgresql` in all four required locations (`detect-changes.outputs`, `paths-filter` `filters`, `molecule.strategy.matrix.role`, and the `case` statement in "Check if this role should be tested") in `.github/workflows/ci.yml`
- [ ] T030 Run `yamllint .` and `ansible-lint` from the repository root and resolve any warnings or errors until both exit `0`
- [ ] T031 Execute multi-distro Molecule verification (`./test-matrix.sh -r percona_postgresql`) across all 8 supported CI distro images (`ubuntu2204`, `ubuntu2404`, `ubuntu2604`, `debian12`, `debian13`, `rockylinux10`, `rockylinux9`, `rockylinux8`) per `quickstart.md` and confirm every distribution passes including `idempotence` and `verify`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — start immediately (`T001` -> `T002` -> `T003`, with `T004` parallel after `T002`).
- **Foundational (Phase 2)**: Depends on Setup (`T001`–`T002`) — BLOCKS all user stories (`T005`–`T011`, `T013` parallel; `T012` depends on `T006`–`T010`).
- **User Story 1 (Phase 3, P1 🎯 MVP)**: Depends on Phase 2 completion (`T014`, `T015`, `T018`, `T019` parallel -> `T016` -> `T017` -> `T020`).
- **User Story 2 (Phase 4, P2)**: Depends on Phase 3 (`T014`, `T017`) (`T021` -> `T022`).
- **User Story 3 (Phase 5, P3)**: Depends on Phase 3 (`T014`, `T016`, `T017`, `T020`) and Phase 4 (`T021`–`T022`) (`T023`, `T024` parallel -> `T025` -> `T026`).
- **Polish & Cross-Cutting (Phase 6)**: Depends on Phases 3–5 completion (`T027`, `T028`, `T029` parallel -> `T030` lint -> `T031` 8-distro Molecule test matrix).

### User Story Dependencies

- **User Story 1 (P1)**: Starts immediately after Foundational (Phase 2) — standalone primary cluster, `pg_stat_monitor`, HBA, users, and databases.
- **User Story 2 (P2)**: Extends `tasks/configure.yml` and `templates/99-percona-managed.conf.j2` from US1 with cgroup-aware hardware detection and PGTune calculations.
- **User Story 3 (P3)**: Extends `cluster.yml`, `configure.yml`, `99-percona-managed.conf.j2`, and `main.yml` with primary replication slots/user and replica `pg_basebackup` streaming recovery.

### Parallel Opportunities

- **Foundational (Phase 2)**: `T005` (`meta/main.yml`), `T006` (`vars/Debian.yml`), `T007` (`vars/RedHat.yml`), `T008` (`defaults/main.yml`), `T009` (`tasks/setup-Debian.yml`), `T010` (`tasks/setup-RedHat.yml`), `T011` (`tasks/validate.yml`), and `T013` (`handlers/main.yml`) all touch distinct files and can run in parallel.
- **User Story 1 (Phase 3)**: `T014` (`templates/99-percona-managed.conf.j2`), `T015` (`templates/pg_hba.conf.j2`), `T018` (`tasks/users.yml`), and `T019` (`tasks/databases.yml`) touch separate files and can run in parallel.
- **User Story 3 (Phase 5)**: `T023` (`templates/pgpass.j2`) and `T024` (`tasks/replication.yml`) touch separate files and can run in parallel.
- **Polish (Phase 6)**: `T027` (`roles/percona_postgresql/README.md` + `tests/test.yml`), `T028` (`AGENTS.md` + `README.md`), and `T029` (`.github/workflows/ci.yml`) touch separate files and can run in parallel before `T030` and `T031`.

---

## Parallel Example: Foundational & Story Tasks

```bash
# Launch parallel Foundational tasks (Phase 2):
Task: "T005 [P] Populate Galaxy metadata in roles/percona_postgresql/meta/main.yml"
Task: "T006 [P] Define Debian-family variables in roles/percona_postgresql/vars/Debian.yml"
Task: "T007 [P] Define RedHat-family variables in roles/percona_postgresql/vars/RedHat.yml"
Task: "T008 [P] Define all user-tunable percona_postgresql_* default variables in roles/percona_postgresql/defaults/main.yml"
Task: "T009 [P] Implement official Percona APT repository setup in roles/percona_postgresql/tasks/setup-Debian.yml"
Task: "T010 [P] Implement official Percona YUM/DNF repository setup in roles/percona_postgresql/tasks/setup-RedHat.yml"
Task: "T011 [P] Implement pre-flight input validation in roles/percona_postgresql/tasks/validate.yml"
Task: "T013 [P] Implement validation/reload/restart handlers in roles/percona_postgresql/handlers/main.yml"

# Launch parallel User Story 1 templates & catalog task files (Phase 3):
Task: "T014 [P] [US1] Create roles/percona_postgresql/templates/99-percona-managed.conf.j2"
Task: "T015 [P] [US1] Create roles/percona_postgresql/templates/pg_hba.conf.j2"
Task: "T018 [P] [US1] Implement roles/percona_postgresql/tasks/users.yml"
Task: "T019 [P] [US1] Implement roles/percona_postgresql/tasks/databases.yml"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup (`T001`–`T004`)
2. Complete Phase 2: Foundational (`T005`–`T013`)
3. Complete Phase 3: User Story 1 (`T014`–`T020`)
4. **STOP and VALIDATE**: Confirm standalone `primary` provisioning, `pg_stat_monitor`, SCRAM authentication, `pg_hba.conf` isolation, and declarative users/databases work idempotently.

### Incremental Delivery

1. Setup + Foundational -> Scaffolded role skeleton, OS vars, defaults, Percona `ppg-18` repos, pre-flight assertions, and smart reload/restart handlers ready.
2. Add User Story 1 (MVP) -> Working primary cluster with `pg_stat_monitor`, HBA enforcement, and idempotent user/database management.
3. Add User Story 2 -> Cgroup-aware hardware detection and deterministic PGTune workload/storage auto-tuning with override precedence.
4. Add User Story 3 -> Primary replication roles/slots, safe replica `pg_basebackup` + `.pgpass` + `standby.signal` streaming, and 2-container Molecule verification.
5. Complete Polish -> Role/repo docs, CI matrix registration, `yamllint .`, `ansible-lint`, and full 8-distro `./test-matrix.sh -r percona_postgresql`.

---

## Notes

- `[P]` tasks touch distinct files and have no unmet dependencies.
- `[US1]`/`[US2]`/`[US3]` map directly to User Stories 1–3 in [spec.md](spec.md).
- Never `git commit` or `git push` automatically; leave verified changes in the working tree for user review per `.specify/memory/constitution.md`.
