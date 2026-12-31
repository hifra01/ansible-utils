# Tasks: Fail2ban Intrusion Prevention Role (`fail2ban`)

**Input**: Design documents from `/specs/014-fail2ban-role/`

**Prerequisites**: `plan.md`, `spec.md`, `research.md`, `data-model.md`, `contracts/role-interface.md`, `quickstart.md`

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story while adhering to the `hifra01.utils` Constitution.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (`US1`, `US2`, `US3`)
- Include exact file paths in descriptions

---

## Phase 1: Setup (Official CLI Scaffolding)

**Purpose**: Scaffold the role and Molecule scenario using official CLI tools per Constitution Principle II

- [X] T001 Scaffold `fail2ban` role skeleton from repo root using `ansible-galaxy role init --init-path roles fail2ban` creating `roles/fail2ban/`
- [X] T002 Remove unused empty `roles/fail2ban/files/` directory and populate Galaxy metadata (`description`, `platforms`, `galaxy_tags`) in `roles/fail2ban/meta/main.yml`
- [X] T003 Initialize Molecule default scenario from `roles/fail2ban/` using `molecule init scenario default`, creating `roles/fail2ban/molecule/default/`, and delete unused generated `create.yml` and `destroy.yml`

---

## Phase 2: Foundational (OS Portability, Platform Guard & Service Handler)

**Purpose**: Blocking OS-family definitions, platform guard, package setup, and validated reload handler required by all user stories

**⚠️ CRITICAL**: No user story configuration or verification work can begin until this phase is complete

- [X] T004 [P] Create Debian-family OS variables (`fail2ban_service_name: "fail2ban"`, `fail2ban_packages: ["fail2ban", "python3-systemd"]`) with SPDX header in `roles/fail2ban/vars/Debian.yml`
- [X] T005 [P] Create RedHat-family OS variables (`fail2ban_service_name: "fail2ban"`, `fail2ban_packages: ["fail2ban", "fail2ban-systemd"]`) with SPDX header in `roles/fail2ban/vars/RedHat.yml`
- [X] T006 [P] Implement Debian-family APT cache update (`cache_valid_time: 3600`) and package installation tasks in `roles/fail2ban/tasks/setup-Debian.yml`
- [X] T007 [P] Implement RedHat-family EPEL repository installation (`epel-release` with retries) and package installation tasks in `roles/fail2ban/tasks/setup-RedHat.yml`
- [X] T008 [P] Implement validate-before-reload handler (`fail2ban-client -t` with `changed_when: false`, then `ansible.builtin.service` reload when `fail2ban_service_state == 'started'`, grouped via `listen: "validate and reload fail2ban"`) in `roles/fail2ban/handlers/main.yml`
- [X] T009 Implement `roles/fail2ban/tasks/main.yml` with `ansible.builtin.assert` platform guard (`ansible_os_family in ['Debian', 'RedHat']`), pre-flight validation include (`validate.yml`), OS variable load (`include_vars: "{{ ansible_os_family }}.yml"`), OS setup include (`setup-{{ ansible_os_family }}.yml`), configuration include (`configure.yml`), and service include (`service.yml`)

**Checkpoint**: Role skeleton, OS package installation, platform guard, and validated reload handler are ready

---

## Phase 3: User Story 1 - Install Fail2ban with Default SSH Brute-Force Protection (Priority: P1) 🎯 MVP

**Goal**: Install Fail2ban, write `/etc/fail2ban/jail.d/99-fail2ban.local` with upstream `[DEFAULT]` and `[sshd]` settings (`bantime: "10m"`, `findtime: "10m"`, `maxretry: 5`, `backend: "systemd"`, `sshd` enabled on `ssh`), and ensure the `fail2ban` systemd service is running and enabled idempotently without modifying `/etc/fail2ban/jail.conf`

**Independent Test**: Apply `hifra01.utils.fail2ban` with default variables on a clean supported Linux host, confirm `fail2ban` is active/enabled, `/etc/fail2ban/jail.d/99-fail2ban.local` is present (`0644`, `root:root`), vendor `/etc/fail2ban/jail.conf` is untouched, `fail2ban-client status sshd` is active, and a second run produces 0 changes

- [X] T010 [P] [US1] Define core defaults (`fail2ban_config_file: "/etc/fail2ban/jail.d/99-fail2ban.local"`, `fail2ban_bantime: "10m"`, `fail2ban_findtime: "10m"`, `fail2ban_maxretry: 5`, `fail2ban_ignoreip: ["127.0.0.1/8", "::1"]`, `fail2ban_backend: "systemd"`, `fail2ban_banaction: ""`, `fail2ban_sshd_enabled: true`, `fail2ban_sshd_port: "ssh"`, `fail2ban_service_enabled: true`, `fail2ban_service_state: "started"`) with comments in `roles/fail2ban/defaults/main.yml`
- [X] T011 [P] [US1] Create Jinja2 template rendering `[DEFAULT]` (omitting `banaction` when empty) and `[sshd]` sections in `roles/fail2ban/templates/99-fail2ban.local.j2`
- [X] T012 [P] [US1] Implement service enablement and state management (`fail2ban_service_enabled`, `fail2ban_service_state`) in `roles/fail2ban/tasks/service.yml`
- [X] T013 [US1] Implement configuration deployment (`ansible.builtin.template` to `{{ fail2ban_config_file }}`, owner `root`, group `root`, mode `'0644'`, notifying `"validate and reload fail2ban"`) in `roles/fail2ban/tasks/configure.yml`

**Checkpoint**: User Story 1 (MVP) delivers working out-of-the-box Fail2ban SSH protection

---

## Phase 4: User Story 2 - Customize Ban Duration, Maximum Retry Attempts, and SSH Port (Priority: P2)

**Goal**: Support operator overrides for global and `sshd`-specific ban time, find time, max retry, and SSH port(s), and enforce strict pre-flight validation so invalid inputs fail fast before any files or service state change

**Independent Test**: Apply `hifra01.utils.fail2ban` with custom `fail2ban_bantime`, `fail2ban_findtime`, `fail2ban_maxretry`, `fail2ban_sshd_port`, and per-jail SSH overrides, verify `fail2ban-client get sshd ...` reflects all custom values, and verify invalid inputs (e.g., `fail2ban_maxretry: 0` or empty `fail2ban_bantime`) fail during pre-flight validation before modifying the host

- [X] T014 [US2] Add optional per-jail SSH override variables (`fail2ban_sshd_bantime: ""`, `fail2ban_sshd_findtime: ""`, `fail2ban_sshd_maxretry: null`) to `roles/fail2ban/defaults/main.yml`
- [X] T015 [US2] Extend `[sshd]` section in `roles/fail2ban/templates/99-fail2ban.local.j2` to render optional `bantime`, `findtime`, and `maxretry` overrides only when non-empty/non-null
- [X] T016 [US2] Implement pre-flight input validation assertions in `roles/fail2ban/tasks/validate.yml` enforcing verbatim data-model constraints: `fail2ban_maxretry` integer `>= 1` (boolean rejected); `fail2ban_bantime` matching `^(-1|([1-9][0-9]*[smhdwy]?\s*)+)$`; `fail2ban_findtime` matching `^([1-9][0-9]*[smhdwy]?\s*)+$` (cannot be `-1`); `fail2ban_sshd_port` non-empty string or integer `1..65535` when `fail2ban_sshd_enabled` is `true`; optional `fail2ban_sshd_bantime`/`fail2ban_sshd_findtime`/`fail2ban_sshd_maxretry` matching the same rules when set; `fail2ban_backend` non-empty string; and `fail2ban_service_state in ['started', 'stopped']`

**Checkpoint**: User Stories 1 and 2 work together with full policy customization and fail-fast validation

---

## Phase 5: User Story 3 - Configure Trusted Networks and Additional Jails (Priority: P3)

**Goal**: Support custom `fail2ban_ignoreip` CIDR/IP exemptions, toggling `fail2ban_sshd_enabled: false`, and defining optional custom jails via `fail2ban_jails` with validation

**Independent Test**: Apply `hifra01.utils.fail2ban` with custom `fail2ban_ignoreip` entries and a custom jail in `fail2ban_jails`, verify rendered config and `fail2ban-client -t` succeed, and verify `fail2ban_sshd_enabled: false` disables `[sshd]`

- [X] T017 [US3] Add `fail2ban_jails: {}` default and documentation comment in `roles/fail2ban/defaults/main.yml`
- [X] T018 [US3] Extend `roles/fail2ban/templates/99-fail2ban.local.j2` to render custom `[<jail_name>]` sections from `fail2ban_jails` (sorted deterministically for idempotency)
- [X] T019 [US3] Extend `roles/fail2ban/tasks/validate.yml` to validate `fail2ban_ignoreip` (list of non-empty strings) and `fail2ban_jails` (mapping of non-empty jail names not in `['DEFAULT', 'sshd']` to option mappings, validating any custom jail `maxretry >= 1`, `bantime`, and `findtime` using `loop_control.loop_var`)

**Checkpoint**: All three user stories are implemented and ready for Molecule verification, documentation, and CI registration

---

## Phase 6: Polish, Testing & Cross-Cutting Concerns

**Purpose**: Molecule scenario, documentation, CI matrix registration, linting, and full 8-distro verification

- [X] T020 [P] Configure Docker systemd Molecule scenario baseline (matching `roles/datetime/molecule/default/molecule.yml`) in `roles/fail2ban/molecule/default/molecule.yml`
- [X] T021 [P] Implement Molecule `prepare.yml` with the required RHEL/Rocky 8 Python 3.9 bootstrap tasks in `roles/fail2ban/molecule/default/prepare.yml`
- [X] T022 [P] Implement Molecule `converge.yml` invoking `hifra01.utils.fail2ban` with custom `fail2ban_bantime`, `fail2ban_findtime`, `fail2ban_maxretry`, `fail2ban_sshd_port`, `fail2ban_ignoreip`, and a disabled custom jail in `fail2ban_jails` in `roles/fail2ban/molecule/default/converge.yml`
- [X] T023 [P] Implement Molecule `verify.yml` asserting package installation, `fail2ban` systemd service active/enabled, `/etc/fail2ban/jail.d/99-fail2ban.local` permissions & content, untouched `/etc/fail2ban/jail.conf` (exists and does not contain Ansible-managed header), `fail2ban-client -t` exit 0, `fail2ban-client status sshd`, `fail2ban-client get sshd` values (`bantime`, `findtime`, `maxretry`, `ignoreip`), and pre-flight validation rejection on invalid `fail2ban_maxretry: 0` in `roles/fail2ban/molecule/default/verify.yml`
- [X] T024 [P] Write complete role documentation (description, supported platforms, requirements, role variables table with defaults, example playbooks, license) in `roles/fail2ban/README.md`
- [X] T025 [P] Add `fail2ban` row in alphabetical order to the Roles table in `AGENTS.md`
- [X] T026 [P] Register `fail2ban` in all four required locations (`detect-changes.outputs`, `paths-filter` `filters`, `molecule.strategy.matrix.role`, and the role-check `case` statement) in `.github/workflows/ci.yml`
- [X] T027 Run `yamllint .` and `ansible-lint` from repository root and resolve any lint errors across `roles/fail2ban/` and modified repo files
- [X] T028 Run full 8-distro Molecule verification via `./test-matrix.sh -r fail2ban` (`ubuntu2204`, `ubuntu2404`, `ubuntu2604`, `debian12`, `debian13`, `rockylinux10`, `rockylinux9`, `rockylinux8`) and confirm 100% pass rate

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup)**: No dependencies — run first (`T001` → `T002` → `T003`).
- **Phase 2 (Foundational)**: Depends on Phase 1 completion — `T004`–`T008` run in parallel, then `T009`.
- **Phase 3 (US1 - P1 MVP)**: Depends on Phase 2 — `T010`, `T011`, `T012` run in parallel, then `T013`.
- **Phase 4 (US2 - P2)**: Depends on Phase 3 (`T010`, `T011`) — `T014`, `T015`, `T016`.
- **Phase 5 (US3 - P3)**: Depends on Phase 4 (`T014`, `T015`, `T016`) — `T017`, `T018`, `T019`.
- **Phase 6 (Polish & Verification)**: Depends on Phase 5 — `T020`–`T026` run in parallel, then `T027` (linters), then `T028` (8-distro Molecule matrix).

### Parallel Opportunities

- **Phase 2**: `T004`, `T005`, `T006`, `T007`, `T008` all target distinct files and can be created in one parallel batch.
- **Phase 3**: `T010`, `T011`, `T012` target distinct files (`defaults/main.yml`, `templates/99-fail2ban.local.j2`, `tasks/service.yml`).
- **Phase 6**: `T020`–`T026` all target distinct files (Molecule scenario files, `README.md`, `AGENTS.md`, `.github/workflows/ci.yml`) and can be executed in parallel before `T027` and `T028`.

---

## Implementation Strategy

### MVP First (User Story 1)

1. Complete Phase 1 (CLI scaffolding) and Phase 2 (OS vars, setup tasks, handler, `tasks/main.yml`).
2. Complete Phase 3 (US1: defaults, template, `configure.yml`, `service.yml`) to achieve working out-of-the-box SSH protection.
3. Layer Phase 4 (US2: per-jail overrides + pre-flight validation) and Phase 5 (US3: `ignoreip` + `fail2ban_jails`).
4. Complete Phase 6 (Molecule scenario, docs, CI registration, `yamllint`/`ansible-lint`, and full 8-distro `./test-matrix.sh -r fail2ban`).
