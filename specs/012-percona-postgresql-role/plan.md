# Implementation Plan: Percona Distribution for PostgreSQL Role (`percona_postgresql`)

**Branch**: `012-percona-postgresql-role` | **Date**: 2026-12-03 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/012-percona-postgresql-role/spec.md`

## Summary

Create a new `hifra01.utils.percona_postgresql` Ansible role under `roles/percona_postgresql/` that installs and manages Percona Distribution for PostgreSQL (defaulting to major version `18` / `ppg-18`, with `"17"` / `ppg-17` and `"16"` / `ppg-16` supported) from official Percona repositories across Debian-family (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`) and RedHat-family (`Rocky Linux 10`, `Rocky Linux 9`, `Rocky Linux 8`, `AlmaLinux`, `RHEL`) systems.

The role supports deterministic, cgroup-aware hardware-specification auto-tuning (`web`, `oltp`, `dw`, `mixed`, `desktop` workloads and `ssd`, `hdd`, `san` storage profiles) with explicit parameter overrides, installs and preloads Percona's `pg_stat_monitor` extension by default (`percona_postgresql_pg_stat_monitor_enabled: true`), enforces loopback-only default TCP client access (`pg_hba.conf`) with SCRAM-SHA-256 authentication and CIDR/custom rule allowlisting, declaratively manages databases/extensions/roles via native `psql` CLI checks without host Python driver dependencies, configures physical streaming replication between `primary` and `replica` nodes (including safe `pg_basebackup` bootstrapping, `.pgpass`, physical slots, and split-brain promotion protection), and verifies end-to-end behavior in a two-container (`pg-primary` + `pg-replica`) Molecule scenario across all 8 CI distributions.

## Technical Context

**Language/Version**: YAML / Ansible (`ansible-core >= 2.21.0`, tested with Python 3.9–3.14)

**Primary Dependencies**:
- `ansible.builtin` (`assert`, `include_vars`, `include_tasks`, `apt`, `dnf`, `package`, `get_url`, `template`, `lineinfile`, `file`, `stat`, `slurp`, `service`, `command`, `set_fact`, `meta`, `fail`)
- Official Percona release repositories (`repo.percona.com` via `percona-release`) and native PostgreSQL utilities (`psql`, `pg_basebackup`, `initdb`, `pg_ctl`, `postgres`)
- Target host packages isolated in `vars/<os_family>.yml`: `percona-postgresql-<ver>`, `percona-postgresql-client-<ver>`, `percona-pg-stat-monitor<ver>` (Debian) vs `percona-postgresql<ver>-server`, `percona-postgresql<ver>`, `percona-postgresql<ver>-contrib`, `percona-pg_stat_monitor<ver>` (RedHat)

**Storage**:
- Debian family: `/etc/postgresql/<ver>/main/conf.d/99-percona-managed.conf`, `/etc/postgresql/<ver>/main/pg_hba.conf`, `/var/lib/postgresql/<ver>/main`, `/var/lib/postgresql/.pgpass`
- RedHat family: `/var/lib/pgsql/<ver>/data/conf.d/99-percona-managed.conf`, `/var/lib/pgsql/<ver>/data/pg_hba.conf`, `/var/lib/pgsql/<ver>/data`, `/var/lib/pgsql/.pgpass`

**Testing**: `yamllint .`, `ansible-lint`, and `molecule test` (`molecule-plugins[docker]`) with a 2-container topology (`pg-primary` + `pg-replica`, `shm_size: "512m"`) across all 8 CI matrix distributions (`ubuntu2204`, `ubuntu2404`, `ubuntu2604`, `debian12`, `debian13`, `rockylinux10`, `rockylinux9`, `rockylinux8`)

**Target Platform**: Debian family (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`) and RedHat family (`Rocky Linux 10`, `Rocky Linux 9`, `Rocky Linux 8`, `AlmaLinux`, `RHEL`) running `systemd`

**Project Type**: Ansible Collection role (`hifra01.utils.percona_postgresql`)

**Performance Goals**: Two-node convergence (`pg-primary` + `pg-replica`) within `<= 120s` (excluding initial package download); strict `changed=0` on second consecutive run across both nodes

**Constraints**:
- Must pass `yamllint .` (2-space indent, max 160 chars, quoted octal modes, `true`/`false` booleans) and `ansible-lint` with zero errors
- Must use `ansible_facts[...]` for `ansible-core >= 2.21.0` compatibility
- Must not require `community.postgresql` or target-host `psycopg2` packages; must work cleanly on Rocky Linux 8 with the `python39` bootstrap
- Must respect active cgroup v1/v2 memory and CPU quotas when manual resource budgets are unset, and protect `/dev/shm` sizing for `pg_stat_monitor` in constrained containers

**Scale/Scope**: Single Ansible role (`roles/percona_postgresql/`), Molecule 2-container scenario (`roles/percona_postgresql/molecule/default/`), CI workflow registration in `.github/workflows/ci.yml` (4 required locations), and documentation updates in `AGENTS.md` and `README.md`

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Pre-Research | Post-Design | Verification Notes |
|---|---|---|---|
| **I. Spec-Driven Role Development** | PASS | PASS | Following `speckit-specify` → `speckit-clarify` → `speckit-plan` → `speckit-tasks` → `speckit-analyze` → `speckit-implement` in `specs/012-percona-postgresql-role/`. |
| **II. Official CLI Scaffolding & Role Isolation** | PASS | PASS | Role and scenario will be initialized via `ansible-galaxy role init --init-path roles percona_postgresql` and `molecule init scenario default`; generated `.ansible/` and `.specify/scripts\|templates/` stay untouched. |
| **III. Multi-OS Portability & Variable Discipline** | PASS | PASS | Supports `Debian` and `RedHat` families; begins `tasks/main.yml` with `ansible.builtin.assert`; all variables prefixed `percona_postgresql_`; OS values isolated in `vars/Debian.yml` & `vars/RedHat.yml`; task loops declare `loop_control.loop_var`. |
| **IV. Idempotency & Strict Ansible/YAML Hygiene** | PASS | PASS | FQCNs everywhere, imperative task `name:`, quoted modes (`'0600'`, `'0640'`, `'0750'`), `true`/`false` booleans, `changed_when` on all `command` tasks, offline config validation + smart reload/restart handlers grouped via `listen:`. |
| **V. Linter & Multi-Distro Molecule Verification** | PASS | PASS | 2-container (`pg-primary` + `pg-replica`) Molecule scenario verifies service health, `pg_stat_monitor`, deterministic auto-tuning, SCRAM auth, HBA enforcement, live streaming replication, and idempotency across all 8 CI distros plus `yamllint .` & `ansible-lint`. |
| **CI Matrix & Documentation Constraints** | PASS | PASS | Plan covers registering `percona_postgresql` in all 4 places in `.github/workflows/ci.yml`, documenting `roles/percona_postgresql/README.md` & `meta/main.yml`, and updating the Roles tables in `AGENTS.md` and `README.md`. (`test-matrix.sh` auto-discovers roles under `roles/*/molecule/default/molecule.yml`.) |

## Project Structure

### Documentation (this feature)

```text
specs/012-percona-postgresql-role/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/           # Phase 1 output (/speckit-plan command)
│   └── role-interface.md
├── checklists/
│   └── requirements.md  # Spec quality checklist (/speckit-specify command)
└── tasks.md             # Phase 2 output (/speckit-tasks command)
```

### Source Code (repository root)

```text
.github/
└── workflows/
    └── ci.yml                                 # Register percona_postgresql in all 4 matrix/filter locations
AGENTS.md                                      # Add percona_postgresql to the Roles table
README.md                                      # Add percona_postgresql to the Included Roles table
roles/
└── percona_postgresql/
    ├── README.md                              # Role documentation, auto-tune formulas, and replication examples
    ├── defaults/
    │   └── main.yml                           # User-tunable percona_postgresql_* defaults
    ├── handlers/
    │   └── main.yml                           # "validate and apply postgresql config" & "reload postgresql"
    ├── meta/
    │   └── main.yml                           # Galaxy metadata (platforms: Debian, Ubuntu, EL 8/9/10)
    ├── tasks/
    │   ├── main.yml                           # Platform guard, OS dispatch, and phase orchestration
    │   ├── validate.yml                       # Pre-flight input, path, and replication compatibility assertions
    │   ├── setup-Debian.yml                   # Official percona-release DEB install & ppg-<ver> enable
    │   ├── setup-RedHat.yml                   # Official percona-release RPM install, dnf module disable, & ppg-<ver> enable
    │   ├── install.yml                        # Package installation (server, client, contrib, pg_stat_monitor, extra)
    │   ├── cluster.yml                        # Primary initdb / promotion guard & replica pg_basebackup bootstrap
    │   ├── configure.yml                      # Hardware/cgroup auto-tune calculation, 99-percona-managed.conf, pg_hba.conf
    │   ├── users.yml                          # Postgres superuser & declarative role/SCRAM password management (primary)
    │   ├── databases.yml                      # Databases, extensions (incl. pg_stat_monitor), and privileges (primary)
    │   └── replication.yml                    # Primary replication user & physical slot management
    ├── templates/
    │   ├── 99-percona-managed.conf.j2         # Managed drop-in GUC configuration template
    │   ├── pg_hba.conf.j2                     # Managed client & replication access rules template
    │   └── pgpass.j2                          # Replica .pgpass credentials template
    ├── tests/
    │   ├── inventory
    │   └── test.yml
    ├── vars/
    │   ├── Debian.yml                         # Debian/Ubuntu package names, systemd units, paths
    │   └── RedHat.yml                         # RedHat/Rocky package names, systemd unit, paths
    └── molecule/
        └── default/
            ├── molecule.yml                   # 2-container (pg-primary + pg-replica) Docker systemd config (shm_size: 512m)
            ├── prepare.yml                    # RHEL 8 python39 bootstrap on both containers
            ├── converge.yml                   # Converge primary & replica using hifra01.utils.percona_postgresql
            └── verify.yml                     # Assert services, pg_stat_monitor, auto-tune, auth/HBA, & live replication
```

**Structure Decision**: Follows the standard `hifra01.utils` modular role layout under `roles/percona_postgresql/` initialized via `ansible-galaxy role init --init-path roles percona_postgresql` and `molecule init scenario default`. Ordering `cluster.yml` before `configure.yml` accommodates RedHat's co-located `PGDATA` layout while sharing identical drop-in configuration, auto-tuning, and replication logic across both OS families.

## Task Execution Flow Design

1. **`tasks/main.yml`**:
   - Assert `ansible_facts['os_family'] in ['Debian', 'RedHat']` at the top.
   - Include `vars/{{ ansible_facts['os_family'] }}.yml`.
   - Include `tasks/validate.yml` before modifying packages or disk state.
   - Include `tasks/setup-{{ ansible_facts['os_family'] }}.yml`.
   - Include `tasks/install.yml` (records pre/post-install `PG_VERSION` state to distinguish newly auto-created Debian clusters from pre-existing clusters).
   - Include `tasks/cluster.yml` (initializes `primary`, guards/promotes `standby.signal`, or safely bootstraps `replica` via `.pgpass` + `pg_basebackup`).
   - Include `tasks/configure.yml` (detects effective cgroup-aware hardware specs, computes PGTune values, renders `conf.d/99-percona-managed.conf` and `pg_hba.conf`, ensures service enabled/started, and flushes validation/reload/smart-restart handlers).
   - When `percona_postgresql_role == "primary"`: include `tasks/users.yml`, `tasks/databases.yml`, and `tasks/replication.yml`.
2. **`handlers/main.yml`**:
   - `"validate and apply postgresql config"`: validates `postgresql.conf` offline via `postgres -C shared_buffers`, reloads service, asserts zero `pg_file_settings` / `pg_hba_file_rules` errors, and restarts only if `pg_settings.pending_restart > 0`.
   - `"reload postgresql"`: reloads service and asserts zero `pg_hba_file_rules` errors without restarting.

## Complexity Tracking

No Constitution violations exist.
