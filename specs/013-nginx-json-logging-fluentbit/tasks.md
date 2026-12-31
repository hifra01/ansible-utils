# Tasks: Nginx JSON Access Logging, Logrotate Retention, and Fluent Bit JSON Log Parsing (`nginx`, `fluentbit`)

**Input**: Design documents from `/specs/013-nginx-json-logging-fluentbit/`
**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md), [data-model.md](data-model.md), [contracts/role-interfaces.md](contracts/role-interfaces.md), [quickstart.md](quickstart.md)

**Tests**: Molecule verification updates are included per user story because Constitution Principle V requires multi-distro Molecule verification asserting real system state across all 8 CI matrix distributions.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (`US1`, `US2`, `US3`)
- Exact file paths are included in every task description.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Verify baseline collection health before modifying `nginx` and `fluentbit` roles.

- [X] T001 Verify baseline linting passes (`yamllint .` and `ansible-lint`) from repository root before making edits

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: OS-specific variable isolation required before Nginx logrotate implementation.

**⚠️ CRITICAL**: Complete OS-specific variable isolation before implementing User Story 2.

- [X] T002 [P] Add Debian-family logrotate variables (`nginx_logrotate_package: "logrotate"`, `nginx_logrotate_create_owner: "www-data"`, `nginx_logrotate_create_group: "adm"`) in `roles/nginx/vars/Debian.yml`
- [X] T003 [P] Add RedHat-family logrotate variables (`nginx_logrotate_package: "logrotate"`, `nginx_logrotate_create_owner: "nginx"`, `nginx_logrotate_create_group: "root"`) in `roles/nginx/vars/RedHat.yml`

**Checkpoint**: OS-specific variables ready — user story implementation can proceed.

---

## Phase 3: User Story 1 - Switch Nginx Access Logs to Grafana-Compatible JSON Format (Priority: P1) 🎯 MVP

**Goal**: Enable operators to switch global Nginx access logs to the 36-field Grafana `json_analytics` format (`escape=json`) and customize global log paths/error level while preserving backward-compatible `main` defaults.

**Independent Test**: Run `./test-matrix.sh -r nginx -o ubuntu2404` and confirm `/etc/nginx/nginx.conf` defines both `main` and `json_analytics`, passes `nginx -t`, serves normal and special-character HTTP requests, and writes strictly valid 36-field JSON lines to `/var/log/nginx/json_access.log`.

### Implementation for User Story 1

- [X] T004 [P] [US1] Add global Nginx logging defaults (`nginx_access_log_format: "main"`, `nginx_access_log_path: "/var/log/nginx/access.log"`, `nginx_error_log_path: "/var/log/nginx/error.log"`, `nginx_error_log_level: "warn"`) in `roles/nginx/defaults/main.yml`
- [X] T005 [P] [US1] Add the 36-field `log_format json_analytics escape=json` definition alongside `log_format main` and parameterize `access_log {{ nginx_access_log_path }} {{ nginx_access_log_format }};` and `error_log {{ nginx_error_log_path }} {{ nginx_error_log_level }};` in `roles/nginx/templates/nginx.conf.j2`
- [X] T006 [US1] Add pre-flight assertions (`nginx_access_log_format in ['main', 'json_analytics']`, `nginx_access_log_path is string` and `length > 0`, `nginx_error_log_path is string` and `length > 0`, `nginx_error_log_level in ['debug', 'info', 'notice', 'warn', 'error', 'crit', 'alert', 'emerg']`) in `roles/nginx/tasks/main.yml`
- [X] T007 [US1] Configure `nginx_access_log_format: "json_analytics"` and `nginx_access_log_path: "/var/log/nginx/json_access.log"` in `roles/nginx/molecule/default/converge.yml`
- [X] T008 [US1] Add Molecule verification tasks asserting both `main` and `json_analytics` definitions exist in `/etc/nginx/nginx.conf`, sending normal and special-character (`"`, `\`, query args, custom `Referer` and `User-Agent`) HTTP requests, and validating emitted log lines parse via `from_json` with all 36 Grafana `json_analytics` keys in `roles/nginx/molecule/default/verify.yml`

**Checkpoint**: User Story 1 is complete and independently testable via `nginx` Molecule scenario.

---

## Phase 4: User Story 2 - Configure Nginx Logrotate Retention Policy (Priority: P2)

**Goal**: Manage `/etc/logrotate.d/nginx` across Debian-family and RedHat-family hosts with configurable retention count, frequency, compression, mode, log paths, and safe `USR1` reopening.

**Independent Test**: Run `./test-matrix.sh -r nginx -o ubuntu2404` and confirm `/etc/logrotate.d/nginx` contains `rotate 7`, configured frequency/compression, OS-appropriate `create` ownership, safe `postrotate` hook, and passes `logrotate -d /etc/logrotate.d/nginx` with exit code `0`.

### Implementation for User Story 2

- [X] T009 [P] [US2] Add `nginx_logrotate_*` defaults (`nginx_logrotate_enabled: true`, `nginx_logrotate_rotate: 14`, `nginx_logrotate_frequency: "daily"`, `nginx_logrotate_compress: true`, `nginx_logrotate_delaycompress: true`, `nginx_logrotate_dateext: false`, `nginx_logrotate_create_mode: "0640"`, `nginx_logrotate_log_paths: ["/var/log/nginx/*.log"]`) in `roles/nginx/defaults/main.yml`
- [X] T010 [P] [US2] Create `/etc/logrotate.d/nginx` Jinja2 template with `nginx_logrotate_log_paths`, frequency, `missingok`, `rotate`, `compress`/`delaycompress` (or explicit `nocompress` when `nginx_logrotate_compress` is `false`), conditional `dateext`, `notifempty`, `create {{ nginx_logrotate_create_mode }} {{ nginx_logrotate_create_owner }} {{ nginx_logrotate_create_group }}`, `sharedscripts`, and safe `USR1` `/run/nginx.pid` `postrotate` hook in `roles/nginx/templates/nginx.logrotate.j2`
- [X] T011 [US2] Add pre-flight assertion `nginx_logrotate_enabled is boolean` (always) plus guarded assertions (`when: nginx_logrotate_enabled | bool`) for logrotate parameters (`nginx_logrotate_rotate is integer and nginx_logrotate_rotate is not boolean and nginx_logrotate_rotate >= 1`, `nginx_logrotate_frequency in ['daily', 'weekly', 'monthly']`, `nginx_logrotate_compress is boolean`, `nginx_logrotate_delaycompress is boolean`, `nginx_logrotate_dateext is boolean`, `nginx_logrotate_create_mode is string` matching `^0?[0-7]{3,4}$`, `nginx_logrotate_log_paths is sequence` with `length > 0` and all non-empty strings) and conditional tasks to install `nginx_logrotate_package` and template `/etc/logrotate.d/nginx` (`mode: '0644'`) when `nginx_logrotate_enabled | bool` in `roles/nginx/tasks/main.yml`
- [X] T012 [US2] Configure `nginx_logrotate_enabled: true` and `nginx_logrotate_rotate: 7` in `roles/nginx/molecule/default/converge.yml`
- [X] T013 [US2] Add Molecule verification tasks asserting `/etc/logrotate.d/nginx` contains `rotate 7`, frequency, compression, OS-appropriate `create` ownership, safe `postrotate` hook, and passes `logrotate -d /etc/logrotate.d/nginx` in `roles/nginx/molecule/default/verify.yml`

**Checkpoint**: User Stories 1 and 2 are both complete and verified in `roles/nginx`.

---

## Phase 5: User Story 3 - Parse and Forward Nginx JSON Access Logs in Fluent Bit (Priority: P3)

**Goal**: Enable Fluent Bit to parse Nginx `json_analytics` access logs into structured top-level fields with accurate timestamps, metadata enrichment, non-empty `message` normalization, and malformed-line safety across all shared outputs (Loki, Graylog GELF, stdout, custom outputs) while keeping `"combined"` as the backward-compatible default.

**Independent Test**: Run `./test-matrix.sh -r fluentbit -o ubuntu2404` and confirm Fluent Bit passes `--dry-run`, parses 36-field `json_analytics` entries from `/var/log/nginx/json_access.log` into top-level fields with `message` set from `request` and no redundant `log` key, preserves malformed lines in `message`, and delivers payloads to Loki and Graylog GELF receivers.

### Implementation for User Story 3

- [X] T014 [P] [US3] Add `fluentbit_nginx_access_log_format: "combined"` default in `roles/fluentbit/defaults/main.yml`
- [X] T015 [P] [US3] Register `[PARSER]` `nginx_access_json` (`Format json`, `Time_Key time_iso8601`, `Time_Format %Y-%m-%dT%H:%M:%S%z`, `Time_Keep On`) in `roles/fluentbit/templates/parsers.conf.j2`
- [X] T016 [US3] Add pre-flight assertion `fluentbit_nginx_access_log_format in ['combined', 'json']` in `roles/fluentbit/tasks/main.yml`
- [X] T017 [US3] Branch the Nginx access `[FILTER]` pipeline on `fluentbit_nginx_access_log_format` (`json` mode using `nginx_access_json` with `Reserve_Data On`, `Preserve_Key Off`, and ordered `modify` rules `Add log_source nginx_access`, `Add level INFO`, `Copy request message`, `Rename log message`, `Add message nginx_access_json`; `combined` mode unchanged; shared outputs unchanged) in `roles/fluentbit/templates/fluent-bit.conf.j2`
- [X] T018 [US3] Configure `fluentbit_nginx_access_log_format: "json"` in `roles/fluentbit/molecule/default/converge.yml`
- [X] T019 [US3] Update `roles/fluentbit/molecule/default/verify.yml` to assert both `nginx_access` and `nginx_access_json` parsers exist in `/etc/fluent-bit/parsers.conf`, inject a valid 36-field `json_analytics` entry and a malformed non-JSON line into `/var/log/nginx/json_access.log`, and assert top-level JSON fields, `log_source: nginx_access`, `level: INFO`, `hostname`, `message` populated from `request` (no redundant `log` key), malformed-line preservation in `message`, and Loki/Graylog delivery

**Checkpoint**: All three user stories are implemented and independently verified.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Documentation updates, full collection linting, and 8-distro CI matrix verification.

- [X] T020 [P] Document `nginx_access_log_*`, `nginx_error_log_*`, and `nginx_logrotate_*` variables with defaults and JSON logging usage example in `roles/nginx/README.md`
- [X] T021 [P] Document `fluentbit_nginx_access_log_format` variable with default and Nginx JSON access log usage example in `roles/fluentbit/README.md`
- [X] T022 Run `yamllint .` and `ansible-lint` from repository root and fix any lint errors or warnings
- [X] T023 Run full 8-distro Molecule matrix verification (`./test-matrix.sh -r nginx,fluentbit`) across Ubuntu 22.04/24.04/26.04, Debian 12/13, and Rocky Linux 8/9/10 and confirm all 16 jobs pass with idempotency

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup)**: No dependencies — run immediately.
- **Phase 2 (Foundational)**: Depends on Phase 1 — `T002` and `T003` run in parallel; blocks Phase 4 (US2).
- **Phase 3 (US1 — Nginx JSON logging)**: Depends on Phase 1 — independent of US2 and US3.
- **Phase 4 (US2 — Nginx logrotate)**: Depends on Phase 2 (`T002`, `T003`); edits same `roles/nginx/` files as US1 (`defaults/main.yml`, `tasks/main.yml`, `molecule/default/converge.yml`, `verify.yml`), so execute sequentially after US1 to avoid file conflicts.
- **Phase 5 (US3 — Fluent Bit JSON parsing)**: Depends on Phase 1 — touches only `roles/fluentbit/`, so it can run in parallel with Phases 2–4 if desired.
- **Phase 6 (Polish & Verification)**: Depends on Phases 3, 4, and 5 completion.

### Parallel Opportunities

- **Phase 2**: `T002` (`roles/nginx/vars/Debian.yml`) and `T003` (`roles/nginx/vars/RedHat.yml`) in parallel.
- **Phase 3 (US1)**: `T004` (`defaults/main.yml`) and `T005` (`templates/nginx.conf.j2`) in parallel.
- **Phase 4 (US2)**: `T009` (`defaults/main.yml`) and `T010` (`templates/nginx.logrotate.j2`) in parallel.
- **Phase 5 (US3)**: `T014` (`defaults/main.yml`) and `T015` (`templates/parsers.conf.j2`) in parallel; Phase 5 overall is independent of `roles/nginx/`.
- **Phase 6 (Polish)**: `T020` (`roles/nginx/README.md`) and `T021` (`roles/fluentbit/README.md`) in parallel.

### Parallel Example: User Story 3

```bash
# Run independent Fluent Bit file edits in parallel:
Task: "T014 [P] [US3] Add fluentbit_nginx_access_log_format default in roles/fluentbit/defaults/main.yml"
Task: "T015 [P] [US3] Register nginx_access_json parser in roles/fluentbit/templates/parsers.conf.j2"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1 (`T001`).
2. Complete Phase 3 (`T004`–`T008`) — Nginx JSON `json_analytics` logging.
3. Validate independently with `./test-matrix.sh -r nginx -o ubuntu2404`.

### Incremental Delivery

1. Setup + Foundational (`T001`–`T003`).
2. Add User Story 1 (`T004`–`T008`) → Nginx JSON logging verified.
3. Add User Story 2 (`T009`–`T013`) → Nginx logrotate retention verified.
4. Add User Story 3 (`T014`–`T019`) → Fluent Bit JSON parsing & forwarding verified.
5. Complete Polish (`T020`–`T023`) → Docs updated, `yamllint .` + `ansible-lint` clean, full 16-job `./test-matrix.sh -r nginx,fluentbit` matrix green.

---

## Phase 7: Convergence

- [X] T024 Update Supported Platforms list in `roles/nginx/README.md` to include Ubuntu 26.04, Debian 13, and Rocky Linux 10 per FR-014 (partial)
- [X] T025 Update Supported Platforms list in `roles/fluentbit/README.md` to include Ubuntu 26.04, Debian 13, and Rocky Linux 10 per FR-014 (partial)
