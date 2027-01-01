# Tasks: Compact Nginx JSON Access Log Format (`nginx`)

**Input**: Design documents from `/specs/017-nginx-json-log-format/`

**Prerequisites**: `plan.md`, `spec.md`, `research.md`, `data-model.md`, `contracts/role-interface.md`, `quickstart.md`

**Tests**: Automated Molecule verification tasks are included as required by FR-006 and Constitution Principle V.

**Organization**: Tasks are grouped by user story to enable independent implementation and verification of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (`US1`, `US2`)
- Exact file paths are included in every task description

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm baseline role state before modifying the `nginx` role

- [ ] T001 Verify existing `roles/nginx/defaults/main.yml`, `roles/nginx/tasks/main.yml`, `roles/nginx/templates/nginx.conf.j2`, and `roles/nginx/molecule/default/verify.yml` match current `main` baseline on branch `017-nginx-json-log-format`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core template and validation prerequisites shared by both user stories

**⚠️ CRITICAL**: No user story verification can succeed until the role accepts and defines all three formats (`main`, `json`, `json_analytics`).

- [ ] T002 [P] Update pre-flight validation assertion in `roles/nginx/tasks/main.yml` so `nginx_access_log_format` accepts values in `['main', 'json', 'json_analytics']` (failing fast on any other value) while keeping default `"main"` unchanged in `roles/nginx/defaults/main.yml`

**Checkpoint**: Foundation ready — user story implementation and verification can proceed.

---

## Phase 3: User Story 1 - Select Compact `json` Format for Nginx Access Logs (Priority: P1) 🎯 MVP

**Goal**: Define the compact 14-field `log_format json escape=json` format in `nginx.conf` and verify valid JSON emission, special-character escaping, exact 14-field schema, and >= 45% byte-size reduction vs `json_analytics`.

**Independent Test**: Apply `hifra01.utils.nginx` with `nginx_access_log_format: "json"`, send HTTP requests including special characters (`"`, `\`), parse the emitted log entries, and assert all 14 required fields, valid JSON escaping, and >= 45% smaller payload size than `json_analytics`.

### Implementation for User Story 1

- [ ] T003 [US1] Add `log_format json escape=json` block (compact serialization without whitespace after `:` or `,`) containing exactly the 14 string-quoted fields (`time_iso8601`, `request_id`, `remote_addr`, `http_x_forwarded_for`, `http_host`, `request_method`, `request_uri`, `request`, `status`, `body_bytes_sent`, `request_time`, `upstream_response_time`, `http_referer`, `http_user_agent`) in `roles/nginx/templates/nginx.conf.j2` while leaving `log_format main` and `log_format json_analytics` untouched

### Verification for User Story 1

- [ ] T004 [US1] Extend `roles/nginx/molecule/default/verify.yml` to configure the standalone `hifra01.utils.nginx` re-include with `nginx_access_log_format: "json"` and `nginx_access_log_path: "/var/log/nginx/compact_json_access.log"`, send the identical HTTP request used for `json_analytics` verification (same URL `http://127.0.0.1/index.html?q=a%22b%5Cc&k=1`, `Referer`, and `User-Agent` headers containing `"` and `\`), parse `/var/log/nginx/compact_json_access.log`, and assert: (a) exact 14-key schema match, (b) non-empty `request_id` and `time_iso8601`, (c) properly escaped `http_user_agent`, and (d) serialized `json` line byte length is at least 45% smaller than the equivalent `json_analytics` line

**Checkpoint**: User Story 1 is fully implemented and verifiable via Molecule.

---

## Phase 4: User Story 2 - Preserve Coexistence with `main` and `json_analytics` Log Formats (Priority: P2)

**Goal**: Ensure `main`, `json`, and `json_analytics` all coexist in `nginx.conf` with zero regressions to default (`main`) or Grafana (`json_analytics`) behavior, and document all three formats clearly.

**Independent Test**: Verify `/etc/nginx/nginx.conf` defines all three formats (`log_format main`, `log_format json escape=json`, `log_format json_analytics escape=json`), `converge.yml` continues to pass idempotence and all 36-field `json_analytics` assertions, and `README.md` accurately documents all three options.

### Implementation & Verification for User Story 2

- [ ] T005 [US2] Update the `nginx.conf` log format assertion in `roles/nginx/molecule/default/verify.yml` to verify all three formats (`log_format main`, `log_format json escape=json`, and `log_format json_analytics escape=json`) are always defined in `/etc/nginx/nginx.conf` alongside existing 36-field `json_analytics` assertions
- [ ] T006 [P] [US2] Update Global Logging documentation and usage examples in `roles/nginx/README.md` to document `json` (14-field compact JSON format including `request_id`, compatible with `fluentbit`) alongside `main` (default) and `json_analytics` (36-field Grafana Cloud format)

**Checkpoint**: Both User Story 1 and User Story 2 are complete and documented.

---

## Phase 5: Polish & Cross-Cutting Concerns

**Purpose**: Repository-wide lint gates and full 8-distro Molecule verification (Constitution Principle V)

- [ ] T007 Run `yamllint .` and `ansible-lint` from the repository root and fix any reported warnings or errors
- [ ] T008 Run full multi-distro Molecule verification via `./test-matrix.sh -r nginx` across all 8 supported CI distributions (`ubuntu2204`, `ubuntu2404`, `ubuntu2604`, `debian12`, `debian13`, `rockylinux8`, `rockylinux9`, `rockylinux10`) and confirm all pass

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup)**: Starts immediately (`T001`).
- **Phase 2 (Foundational)**: Depends on `T001` (`T002`).
- **Phase 3 (User Story 1 - P1)**: `T003` can run right after `T001` (or alongside `T002` since they edit different files); `T004` depends on `T002` and `T003`.
- **Phase 4 (User Story 2 - P2)**: `T005` depends on `T003` (and touches `verify.yml`, so sequence with `T004`); `T006` is fully parallelizable (`[P]`, touches `README.md`).
- **Phase 5 (Polish & Verification)**: `T007` and `T008` depend on `T002`–`T006`.

### Parallel Opportunities

- `T002` (`roles/nginx/tasks/main.yml`), `T003` (`roles/nginx/templates/nginx.conf.j2`), and `T006` (`roles/nginx/README.md`) touch completely independent files and can be executed in parallel.
- `T004` and `T005` both modify `roles/nginx/molecule/default/verify.yml` and should be applied together or sequentially.

```bash
# Parallel implementation batch:
Task: "T002 Update pre-flight validation assertion in roles/nginx/tasks/main.yml"
Task: "T003 Add log_format json escape=json in roles/nginx/templates/nginx.conf.j2"
Task: "T006 Update Global Logging documentation in roles/nginx/README.md"
```

## Implementation Strategy

### MVP First (User Story 1)

1. Complete `T001` → `T002` → `T003` → `T004`
2. Validate compact `json` format emission and escaping on a single distro (`./test-matrix.sh -r nginx -o ubuntu2404`)

### Full Delivery

1. Complete `T005` and `T006` (coexistence assertions + `README.md`)
2. Run `T007` (`yamllint .` + `ansible-lint`) and `T008` (`./test-matrix.sh -r nginx` across all 8 distros)
