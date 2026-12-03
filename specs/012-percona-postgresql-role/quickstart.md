# Quickstart & Validation Guide: `hifra01.utils.percona_postgresql`

**Feature**: `012-percona-postgresql-role`  
**Date**: 2026-12-03

## Prerequisites

- Python virtual environment with collection test dependencies installed:
  ```bash
  source .venv/bin/activate
  pip install -r requirements.txt
  ```
- Running Docker daemon (with container `/dev/shm` sizing via Molecule `shm_size: "512m"`).

---

## Scenario 1: Static Analysis & Linting

From the repository root, run `yamllint` and `ansible-lint`:

```bash
yamllint .
ansible-lint
```

**Expected Outcome**: Both linters exit `0` with zero errors.

---

## Scenario 2: Two-Node Molecule Iteration (`pg-primary` + `pg-replica`)

Run the Molecule scenario against the default Ubuntu 24.04 containers (or override `MOLECULE_DISTRO` for a specific target image):

```bash
cd roles/percona_postgresql
molecule converge
molecule idempotence
molecule verify
molecule destroy
```

**Expected Outcome**:
- `prepare` installs Python 3.9 on Rocky Linux 8 (when applicable) on both `pg-primary` and `pg-replica`.
- `converge`:
  - Installs Percona Distribution for PostgreSQL 18 (`ppg-18`) and `pg_stat_monitor` on both `pg-primary` and `pg-replica`.
  - Configures `pg-primary` with `percona_postgresql_role: "primary"`, deterministic `oltp`/`ssd` auto-tuning (`1024` MB RAM, `2` vCPUs, `max_connections: 100`), `pg_stat_monitor` active, `replicator` user + `replica_slot_1`, `app_db` + `pg_trgm`, and `app_user`.
  - Configures `pg-replica` with `percona_postgresql_role: "replica"`, runs `pg_basebackup` from `pg-primary`, deploys `.pgpass` and `standby.signal`, and starts hot-standby streaming replication using `replica_slot_1`.
- `idempotence` re-runs `converge` across both nodes with `changed=0`.
- `verify` confirms:
  1. Service is enabled and running on both hosts; `99-percona-managed.conf` (`'0640'`), `pg_hba.conf` (`'0640'`), and `.pgpass` (`'0600'` on replica) have expected ownership and modes.
  2. `pg_stat_monitor` is preloaded and active on `pg-primary`.
  3. Active `pg_settings` values match auto-tuned calculations and explicit overrides (`shared_buffers = 256MB`, `effective_cache_size = 768MB`, `maintenance_work_mem = 64MB`, `max_connections = 100`, `random_page_cost = 1.1`, `effective_io_concurrency = 200`, `max_worker_processes = 8`, `max_parallel_workers = 2`).
  4. `app_user` authenticates via SCRAM-SHA-256 on `app_db` while unauthorized hosts/passwords are rejected.
  5. `pg-primary` reports `pg_is_in_recovery() = f` with active replication slot `replica_slot_1`; `pg-replica` reports `pg_is_in_recovery() = t`, rejects direct `CREATE TABLE` writes, and replicates newly inserted primary rows within 5 seconds.

---

## Scenario 3: Full 8-Distro Matrix Verification

Run the mandatory 8-distro matrix verification from the repository root:

```bash
./test-matrix.sh -r percona_postgresql --lint
```

Supported distributions verified in parallel:
- `ubuntu2204`, `ubuntu2404`, `ubuntu2604`
- `debian12`, `debian13`
- `rockylinux10`, `rockylinux9`, `rockylinux8`

**Expected Outcome**: All 8 distributions report `PASS` with zero lint errors.

---

## Example Playbooks

See [contracts/role-interface.md](contracts/role-interface.md) and [data-model.md](data-model.md) for the complete variable schema.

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
              - "pg_stat_statements"
        percona_postgresql_users:
          - name: "app_user"
            password: "StrongAppPassword!123"
            privs:
              - db: "app_production"
                privs: "ALL"
                schema_privs: "ALL"
```

### Primary + Hot-Standby Streaming Replica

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

### Controlled Standby-to-Primary Promotion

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
