---
description: "Task list for Linux Server Kernel and Resource Limits Tuning Role (linux_tune)"
---

# Tasks: Linux Server Kernel and Resource Limits Tuning Role (`linux_tune`)

**Input**: Design documents from `/specs/011-linux-tune-role/`

**Prerequisites**: [plan.md](plan.md) (required), [spec.md](spec.md) (required for user stories), [research.md](research.md), [data-model.md](data-model.md), [contracts/role-interface.md](contracts/role-interface.md), [quickstart.md](quickstart.md)

**Tests**: Linting (`yamllint .`, `ansible-lint`) and multi-distro Molecule verification (`molecule test` across all 8 CI images) are mandatory per Constitution Principle V.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., `US1`, `US2`, `US3`)
- Include exact file paths in descriptions

## Path Conventions

- **New Ansible role**: `roles/linux_tune/` (`defaults/`, `vars/`, `tasks/`, `templates/`, `handlers/`, `meta/`, `tests/`, `molecule/default/`, `README.md`)
- **CI workflow**: `.github/workflows/ci.yml`
- **Repository documentation**: `AGENTS.md`, `README.md`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Scaffold the `linux_tune` role and default Molecule scenario using official CLI tools per Constitution Principle II

- [X] T001 Scaffold the `linux_tune` role skeleton using `ansible-galaxy role init --init-path roles linux_tune` to create `roles/linux_tune/`
- [X] T002 Remove unused generated `roles/linux_tune/files/` directory and initialize the default Molecule scenario using `molecule init scenario default` inside `roles/linux_tune/molecule/default/`
- [X] T003 Remove any generated `roles/linux_tune/molecule/default/create.yml` or `roles/linux_tune/molecule/default/destroy.yml` and configure the privileged Docker systemd driver (`privileged: true`, `/sys/fs/cgroup:/sys/fs/cgroup:rw`, `cgroupns_mode: host`, `become_method: su`, `${MOLECULE_DISTRO}` image) in `roles/linux_tune/molecule/default/molecule.yml` using `roles/datetime/molecule/default/molecule.yml` as baseline
- [X] T004 Create `roles/linux_tune/molecule/default/prepare.yml` with the RHEL/Rocky 8 `python39` `raw` bootstrap at the top (without forcing `ansible_python_interpreter` via `set_fact` so `dnf` respawns cleanly on `platform-python`), followed by idempotently seeding `net.ipv4.tcp_fin_timeout = 45` in `/etc/sysctl.conf` and a marker comment in `/etc/security/limits.conf` for precedence and preservation checks

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core metadata, OS-family variables, public defaults, system sysctl reload handler, and conditional package installation that MUST be complete before any user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [X] T005 [P] Populate Galaxy metadata (`author`, `description`, `license: MIT`, `min_ansible_version: "2.21.0"`, `platforms` for Debian, Ubuntu, and EL 8/9/10, and tuning/sysctl/limits `galaxy_tags`) in `roles/linux_tune/meta/main.yml`
- [X] T006 [P] Define Debian-family prerequisite package variables (`linux_tune_sysctl_packages: ['procps', 'kmod']`, `linux_tune_limits_packages: ['libpam-modules']`) in `roles/linux_tune/vars/Debian.yml`
- [X] T007 [P] Define RedHat-family prerequisite package variables (`linux_tune_sysctl_packages: ['procps-ng', 'kmod']`, `linux_tune_limits_packages: ['pam']`) in `roles/linux_tune/vars/RedHat.yml`
- [X] T008 [P] Define all user-tunable `linux_tune_*` default variables with explanatory comments in `roles/linux_tune/defaults/main.yml` matching `data-model.md` and `contracts/role-interface.md`: `linux_tune_sysctl_enabled: true`, `linux_tune_sysctl_file: "/etc/sysctl.d/99-zz-linux-tune.conf"`, `linux_tune_sysctl_apply: true`, `linux_tune_sysctl_strict: false`, `linux_tune_memory_enabled: true`, `linux_tune_network_security_enabled: true`, `linux_tune_network_performance_enabled: true`, `linux_tune_conntrack_enabled: true`, `linux_tune_modules_load_file: "/etc/modules-load.d/linux-tune.conf"`, `linux_tune_limits_enabled: true`, `linux_tune_limits_file: "/etc/security/limits.d/99-linux-tune.conf"`, memory tunables (`linux_tune_fs_file_max: 2097152`, `linux_tune_vm_swappiness: 10`, `linux_tune_vm_dirty_ratio: 40`, `linux_tune_vm_dirty_background_ratio: 2`), network security tunables (`linux_tune_tcp_synack_retries: 2`, `linux_tune_ip_local_port_range: "2000 65535"`, `linux_tune_tcp_rfc1337: 1`, `linux_tune_tcp_fin_timeout: 15`, `linux_tune_tcp_keepalive_time: 300`, `linux_tune_tcp_keepalive_probes: 5`, `linux_tune_tcp_keepalive_intvl: 15`), network performance tunables (`linux_tune_rmem_default: 262144`, `linux_tune_rmem_max: 16777216`, `linux_tune_wmem_default: 262144`, `linux_tune_wmem_max: 16777216`, `linux_tune_somaxconn: 4096`, `linux_tune_netdev_max_backlog: 65536`, `linux_tune_optmem_max: 25165824`, `linux_tune_tcp_mem: ""`, `linux_tune_udp_mem: ""`, `linux_tune_tcp_rmem: "8192 87380 16777216"`, `linux_tune_udp_rmem_min: 16384`, `linux_tune_tcp_wmem: "8192 65536 16777216"`, `linux_tune_udp_wmem_min: 16384`, `linux_tune_tcp_max_tw_buckets: 1440000`, `linux_tune_tcp_tw_reuse: 1`), conntrack tunables (`linux_tune_nf_conntrack_max: 65536`, `linux_tune_nf_conntrack_tcp_timeout_time_wait: 30`), `linux_tune_sysctl_extra: {}`, and PAM limit tunables (`linux_tune_limits_domains: ["*", "root"]`, `linux_tune_limits_nproc_soft: 65536`, `linux_tune_limits_nproc_hard: 65536`, `linux_tune_limits_nofile_soft: 65536`, `linux_tune_limits_nofile_hard: 65536`, `linux_tune_limits_extra: []`)
- [X] T009 [P] Implement the system sysctl reload handler (`listen: "reload system sysctl"`) in `roles/linux_tune/handlers/main.yml` running `sysctl --system` when `linux_tune_sysctl_strict | bool` or `sysctl -e --system` (tolerating container read-only/absent `/proc/sys` keys while failing on invalid syntax) when not (`linux_tune_sysctl_strict | bool`), gated by `linux_tune_sysctl_apply | bool`
- [X] T010 Implement conditional package installation in `roles/linux_tune/tasks/packages.yml` computing `_linux_tune_required_packages` from `linux_tune_sysctl_packages` (when `linux_tune_sysctl_enabled | bool`) and `linux_tune_limits_packages` (when `linux_tune_limits_enabled | bool`), updating apt cache on Debian family (`cache_valid_time: 3600`, `retries: 3`, `delay: 5`), and installing `_linux_tune_required_packages` via `ansible.builtin.package` (`retries: 3`, `delay: 5`) when `_linux_tune_required_packages | length > 0`

**Checkpoint**: Foundation ready; user story implementation can now begin

---

## Phase 3: User Story 1 - Tune Kernel Memory, Network Stack, and Connection Tracking Parameters (Priority: P1) 🎯 MVP

**Goal**: Apply and persist baseline kernel tuning across memory/file-descriptor management, TCP/IP security and keepalive behavior, socket buffers/backlogs/TIME_WAIT handling, and Netfilter connection tracking via `/etc/sysctl.d/99-zz-linux-tune.conf` and `/etc/modules-load.d/linux-tune.conf`, with immediate runtime drift synchronization, strict idempotency, and clean sysctl removal/reload when disabled.

**Independent Test**: Apply `hifra01.utils.linux_tune` with default settings to a clean supported Linux host, verify `/etc/sysctl.d/99-zz-linux-tune.conf` and `/etc/modules-load.d/linux-tune.conf` exist with expected entries, verify writable runtime kernel parameters match configured values, verify a second run produces zero changes, and verify setting `linux_tune_sysctl_enabled: false` removes the managed files cleanly and reloads remaining system sysctl configs while leaving `/etc/sysctl.conf` untouched.

### Implementation for User Story 1

- [X] T011 [P] [US1] Create the categorized sysctl drop-in template in `roles/linux_tune/templates/sysctl.conf.j2` rendering active keys from `_linux_tune_effective_sysctl` grouped by memory, network security, network performance, Netfilter conntrack, and custom overrides while omitting keys set to `none` or empty string `""`
- [X] T012 [P] [US1] Implement baseline sysctl flag/path validation (booleans for toggles; `linux_tune_sysctl_file` non-empty absolute path ending in `.conf` and `!= "/etc/sysctl.conf"`; `linux_tune_modules_load_file` non-empty absolute path ending in `.conf`) and build `_linux_tune_effective_sysctl` from enabled built-in categories in `roles/linux_tune/tasks/validate.yml`
- [X] T013 [US1] Implement kernel module persistence, sysctl drop-in rendering, live `/proc/sys` drift sync, and disable cleanup in `roles/linux_tune/tasks/sysctl.yml`: manage `linux_tune_modules_load_file` (`mode: '0644'`, `root:root`) and load `nf_conntrack` via `community.general.modprobe` when `/sys/module/nf_conntrack` is absent (respecting `linux_tune_sysctl_strict`) when `linux_tune_sysctl_enabled` and `linux_tune_conntrack_enabled` are `true` (removing `linux_tune_modules_load_file` otherwise); render `templates/sysctl.conf.j2` to `linux_tune_sysctl_file` (`mode: '0644'`, `root:root`, notifying `"reload system sysctl"` when `linux_tune_sysctl_apply | bool`); inspect live `/proc/sys` values (translating keys via `tr './' '/.'` per `sysctl(8)` conventions, `changed_when: false`, normalizing whitespace via `split`/`join`) and apply drifted writable keys via `sysctl -w` (failing on missing/unwritable `/proc/sys` keys when `linux_tune_sysctl_strict | bool`, skipping cleanly when `false`) when `linux_tune_sysctl_apply | bool`; and remove `linux_tune_sysctl_file` (notifying `"reload system sysctl"` when removed and `linux_tune_sysctl_apply | bool`) when not (`linux_tune_sysctl_enabled | bool`)
- [X] T014 [US1] Implement the role entrypoint in `roles/linux_tune/tasks/main.yml` starting with `ansible.builtin.assert` checking `ansible_facts['os_family'] in ['Debian', 'RedHat']`, loading `vars/{{ ansible_facts['os_family'] }}.yml`, including `validate.yml`, conditionally including `packages.yml` when `(linux_tune_sysctl_enabled | bool) or (linux_tune_limits_enabled | bool)`, including `sysctl.yml`, and running `ansible.builtin.meta: flush_handlers` when `linux_tune_sysctl_apply | bool`

**Checkpoint**: User Story 1 (MVP) is complete and independently testable

---

## Phase 4: User Story 2 - Configure User and Root PAM Resource Limits (Priority: P2)

**Goal**: Configure persistent soft and hard `nproc` and `nofile` limits for `*`, `root`, and custom domains via `/etc/security/limits.d/99-linux-tune.conf` without altering `/etc/security/limits.conf`, with clean removal when `linux_tune_limits_enabled: false`.

**Independent Test**: Apply `hifra01.utils.linux_tune` on a clean Linux host, verify `/etc/security/limits.d/99-linux-tune.conf` contains all 8 baseline rules (`*` and `root` soft/hard `nproc` and `nofile` set to `65536`) plus any `linux_tune_limits_extra` entries, verify `/etc/security/limits.conf` is untouched, confirm new PAM login sessions inherit the configured limits, and verify `linux_tune_limits_enabled: false` removes `/etc/security/limits.d/99-linux-tune.conf` cleanly.

### Implementation for User Story 2

- [X] T015 [P] [US2] Create the PAM resource limits drop-in template in `roles/linux_tune/templates/limits.conf.j2` rendering `_linux_tune_effective_limits` entries (`domain`, `type`, `item`, `value`) with an Ansible-managed header
- [X] T016 [US2] Extend `roles/linux_tune/tasks/validate.yml` to validate `linux_tune_limits_enabled` boolean and `linux_tune_limits_file` (non-empty absolute path ending in `.conf` and `!= "/etc/security/limits.conf"`) and build `_linux_tune_effective_limits` from `linux_tune_limits_domains` (`nproc` and `nofile` soft/hard rules) plus `linux_tune_limits_extra`
- [X] T017 [US2] Implement PAM limits drop-in management in `roles/linux_tune/tasks/limits.yml` rendering `templates/limits.conf.j2` to `linux_tune_limits_file` (`mode: '0644'`, `owner: root`, `group: root`) without modifying `/etc/security/limits.conf` when `linux_tune_limits_enabled | bool`, and ensuring `linux_tune_limits_file` is `state: absent` when not (`linux_tune_limits_enabled | bool`)
- [X] T018 [US2] Wire `ansible.builtin.include_tasks: limits.yml` into `roles/linux_tune/tasks/main.yml` prior to handler flushing

**Checkpoint**: User Stories 1 AND 2 both work independently and cleanly

---

## Phase 5: User Story 3 - Customize, Override, and Validate Workload-Specific Tuning Profiles (Priority: P3)

**Goal**: Enable workload-specific overrides, selective parameter omission via `null`, optional `tcp_mem`/`udp_mem` vectors, and comprehensive pre-flight validation rejecting out-of-range, inverted, or conflicting kernel and PAM limit inputs before touching files or live kernel settings.

**Independent Test**: Supply custom overrides and `linux_tune_sysctl_extra` (including `null` omission and `linux_tune_conntrack_enabled: false`) plus explicit `tcp_mem`/`udp_mem` vectors and verify rendered config contents; separately pass invalid inputs (`rmem_default > rmem_max`, `dirty_background_ratio >= dirty_ratio`, inverted `ip_local_port_range`, `soft > hard` PAM limits, and `nofile > fs.file-max`) and verify pre-flight validation fails before any file or kernel state changes.

### Implementation for User Story 3

- [X] T019 [US3] Extend `roles/linux_tune/tasks/validate.yml` to validate `linux_tune_sysctl_extra` (mapping with keys matching `^[a-z0-9_]+(\.[A-Za-z0-9_-]+(/[A-Za-z0-9_-]+)?)+$`), merge `linux_tune_sysctl_extra` over built-in sysctl categories while omitting keys whose merged value is `none` or `""`, and enforce all sysctl constraints from `data-model.md` on `_linux_tune_effective_sysctl` when `linux_tune_sysctl_enabled | bool`: `fs.file-max >= 1`, `vm.swappiness` integer in `0..200`, `vm.dirty_ratio` and `vm.dirty_background_ratio` integers in `0..100` with `vm.dirty_background_ratio < vm.dirty_ratio` (when both set), `net.ipv4.tcp_synack_retries` in `0..255`, `net.ipv4.ip_local_port_range` two integers `"min max"` with `1024 <= min < max <= 65535`, `net.ipv4.tcp_rfc1337` in `[0, 1]`, positive integers (`>= 1`) for `tcp_fin_timeout`, `tcp_keepalive_time`, `tcp_keepalive_probes`, `tcp_keepalive_intvl`, `somaxconn`, `netdev_max_backlog`, `optmem_max`, `udp_rmem_min`, `udp_wmem_min`, `tcp_max_tw_buckets`, `nf_conntrack_max`, and `nf_conntrack_tcp_timeout_time_wait`, `net.ipv4.tcp_tw_reuse` in `[0, 1, 2]`, `net.core.rmem_default <= net.core.rmem_max` (when both set), `net.core.wmem_default <= net.core.wmem_max` (when both set), and three integers `"min default max"` satisfying `0 < min <= default <= max` for `tcp_rmem`, `tcp_wmem`, and (when non-empty) `tcp_mem` and `udp_mem`
- [X] T020 [US3] Extend `roles/linux_tune/tasks/validate.yml` to enforce all PAM resource limit constraints from `data-model.md` on `_linux_tune_effective_limits` when `linux_tune_limits_enabled | bool`: non-empty `linux_tune_limits_domains` list of non-empty strings (when `linux_tune_limits_extra` is empty), built-in `nproc`/`nofile` soft and hard values positive integers (`>= 1`) or `"unlimited"` with numeric `soft <= hard`, each `linux_tune_limits_extra` item a mapping with non-empty `domain`, `type` in `['soft', 'hard', '-']`, `item` in `['core', 'data', 'fsize', 'memlock', 'nofile', 'rss', 'stack', 'cpu', 'nproc', 'as', 'maxlogins', 'maxsyslogins', 'priority', 'locks', 'sigpending', 'msgqueue', 'nice', 'rtprio']`, and `value` integer `>= 0` or `"unlimited"`, matching `(domain, item)` pairs satisfying numeric `soft <= hard`, and every numeric `nofile` limit `<= _linux_tune_effective_sysctl['fs.file-max'] | int` when `linux_tune_sysctl_enabled | bool` and `'fs.file-max' in _linux_tune_effective_sysctl`

**Checkpoint**: All three user stories (US1, US2, US3) are complete and independently testable

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: End-to-end Molecule verification across all 8 CI distributions, role and collection documentation, CI matrix registration, and final lint/test validation

- [X] T021 Write `roles/linux_tune/molecule/default/converge.yml` converging `hifra01.utils.linux_tune` with baseline defaults plus sample `linux_tune_sysctl_extra` and `linux_tune_limits_extra` entries
- [X] T022 Write `roles/linux_tune/molecule/default/verify.yml` asserting across all 8 target distros: drop-in files `/etc/sysctl.d/99-zz-linux-tune.conf`, `/etc/modules-load.d/linux-tune.conf`, and `/etc/security/limits.d/99-linux-tune.conf` exist (`mode: '0644'`, `root:root`) with expected contents and default-omitted `tcp_mem`/`udp_mem`; `/etc/sysctl.conf` and `/etc/security/limits.conf` remain untouched; `99-zz-` precedence keeps `net.ipv4.tcp_fin_timeout` at `15` over `/etc/sysctl.conf`'s `45` after `sysctl -e --system` and writable `/proc/sys` runtime keys match configured values; PAM login session (`su - root`) inherits `65536` limits where container caps permit; live `/proc/sys` drift (`sysctl -w net.ipv4.tcp_fin_timeout=33`) self-heals back to `15` on rerun; `block`/`rescue` pre-flight checks reject `rmem_default > rmem_max`, `dirty_background_ratio >= dirty_ratio`, inverted `ip_local_port_range`, `soft > hard` PAM limits, and `nofile > fs.file-max` without modifying files; and `null` key omission plus `linux_tune_sysctl_enabled: false` / `linux_tune_limits_enabled: false` teardown removes drop-ins and immediately restores `/etc/sysctl.conf`'s `45` via the `"reload system sysctl"` handler (`sysctl -e --system` under default non-strict mode) before re-converging cleanly
- [X] T023 [P] Update `roles/linux_tune/tests/test.yml` to reference `hifra01.utils.linux_tune` and write comprehensive role documentation (description, supported platforms, requirements, full `linux_tune_*` variables table with defaults, container `linux_tune_sysctl_strict` behavior, PAM vs systemd service limits note, example playbooks, license) in `roles/linux_tune/README.md`
- [X] T024 [P] Add `linux_tune` to the Roles tables in `AGENTS.md` and `README.md`
- [X] T025 [P] Register `linux_tune` in all 4 required locations in `.github/workflows/ci.yml` (`detect-changes.outputs`, `paths-filter` `filters`, `molecule.strategy.matrix.role`, and the `case` statement in "Check if this role should be tested")
- [X] T026 Run `yamllint .` and `ansible-lint` from the repository root and resolve any warnings or errors until both exit `0`
- [X] T027 Run multi-distro Molecule verification (`./test-matrix.sh -r linux_tune`) across all 8 supported CI images (`ubuntu2204`, `ubuntu2404`, `ubuntu2604`, `debian12`, `debian13`, `rockylinux10`, `rockylinux9`, `rockylinux8`) per `quickstart.md` and confirm every distribution passes including `idempotence` and `verify`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies; start immediately (`T001` -> `T002` -> `T003` -> `T004`).
- **Foundational (Phase 2)**: Depends on Setup (`T001`-`T002`); BLOCKS all user stories (`T005`-`T009` parallel; `T010` depends on `T006`-`T008`).
- **User Story 1 (Phase 3, P1 MVP)**: Depends on Phase 2 completion (`T011` and `T012` parallel -> `T013` -> `T014`).
- **User Story 2 (Phase 4, P2)**: Depends on Phase 3 entrypoint/validation foundation (`T015` parallel with `T016` after `T012` completes -> `T017` -> `T018`).
- **User Story 3 (Phase 5, P3)**: Depends on Phase 3 and Phase 4 validation/model wiring (`T019` -> `T020`, both editing `roles/linux_tune/tasks/validate.yml`).
- **Polish & Cross-Cutting (Phase 6)**: Depends on Phases 3-5 completion (`T021` -> `T022`; `T023`, `T024`, `T025` parallel; then `T026` lint -> `T027` 8-distro Molecule test matrix).

### Parallel Opportunities

- **Foundational**: `T005` (`meta/main.yml`), `T006` (`vars/Debian.yml`), `T007` (`vars/RedHat.yml`), `T008` (`defaults/main.yml`), and `T009` (`handlers/main.yml`) can all be written in parallel.
- **User Story 1**: `T011` (`templates/sysctl.conf.j2`) and `T012` (`tasks/validate.yml` baseline) can run in parallel.
- **User Story 2**: `T015` (`templates/limits.conf.j2`) touches an independent template file and can be written in parallel while `T016` extends `tasks/validate.yml` sequentially after `T012`.
- **Polish**: `T023` (`README.md` + `tests/test.yml`), `T024` (`AGENTS.md` + `README.md`), and `T025` (`.github/workflows/ci.yml`) edit separate files and can run in parallel.

---

## Parallel Example: Foundational Phase (Phase 2)

```bash
# Run in parallel after T001-T002 scaffolding completes:
Task: "Populate Galaxy metadata in roles/linux_tune/meta/main.yml"
Task: "Define Debian-family prerequisite package variables in roles/linux_tune/vars/Debian.yml"
Task: "Define RedHat-family prerequisite package variables in roles/linux_tune/vars/RedHat.yml"
Task: "Define all user-tunable linux_tune_* default variables in roles/linux_tune/defaults/main.yml"
Task: "Implement the system sysctl reload handler in roles/linux_tune/handlers/main.yml"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup (`T001`-`T004`)
2. Complete Phase 2: Foundational (`T005`-`T010`)
3. Complete Phase 3: User Story 1 (`T011`-`T014`)
4. **STOP and VALIDATE**: Confirm `/etc/sysctl.d/99-zz-linux-tune.conf`, `/etc/modules-load.d/linux-tune.conf`, live `/proc/sys` drift sync, and disable rollback work idempotently.

### Incremental Delivery

1. Setup + Foundational -> Scaffolded, lint-clean role skeleton with OS vars, defaults, and reload handler.
2. Add User Story 1 (MVP) -> End-to-end kernel tuning drop-in, `nf_conntrack` persistence, and live drift sync.
3. Add User Story 2 -> PAM `nproc`/`nofile` limits drop-in (`/etc/security/limits.d/99-linux-tune.conf`) without touching `/etc/security/limits.conf`.
4. Add User Story 3 -> `linux_tune_sysctl_extra` merging, `null` omission, and strict pre-flight range/vector/cross-key validation.
5. Complete Polish & Verification -> Full Molecule scenario, role/repo docs, CI matrix registration, `yamllint .`, `ansible-lint`, and 8-distro `./test-matrix.sh -r linux_tune`.

---

## Notes

- `[P]` tasks touch distinct files and have no unmet dependencies.
- `[US1]`/`[US2]`/`[US3]` map directly to User Stories 1-3 in [spec.md](spec.md).
- Never `git commit` or `git push` automatically; leave verified changes in the working tree for user review per `.specify/memory/constitution.md`.
