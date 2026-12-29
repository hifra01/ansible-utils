---

description: "Actionable, dependency-ordered task list for the hifra01.utils.cloudflare_firewall role"
---

# Tasks: Cloudflare Origin Firewall Role (`cloudflare_firewall`)

**Input**: Design documents from `/specs/015-cloudflare-firewall-role/`
**Prerequisites**: `plan.md`, `spec.md`, `research.md`, `data-model.md`, `contracts/role-interface.md`, `quickstart.md`

**Organization**: Tasks are grouped by phase and user story in priority order (`P1` → `P2`) so each capability is cleanly isolated, traceable, and independently verifiable across Ubuntu (`ufw`), Debian (`nftables`), and RedHat-family (`firewalld`).

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: User story label (`[US1]`, `[US2]`, `[US3]`, `[US4]`) for user story phases only
- Every task includes exact repository-relative file paths

---

## Phase 1: Setup (Official CLI Scaffolding)

**Purpose**: Initialize the role and Molecule scenario skeletons using official CLI tools per Constitution Principle II.

- [X] T001 Run `ansible-galaxy role init --init-path roles cloudflare_firewall` from repo root and remove unused `roles/cloudflare_firewall/files/` directory
- [X] T002 Run `molecule init scenario default` inside `roles/cloudflare_firewall/` and remove unused generated `roles/cloudflare_firewall/molecule/default/create.yml` and `roles/cloudflare_firewall/molecule/default/destroy.yml`
- [X] T003 [P] Populate Galaxy metadata (description, author, MIT license, Ubuntu/Debian/EL 8-10 platforms, tags) in `roles/cloudflare_firewall/meta/main.yml`

---

## Phase 2: Foundational (Variables, Validation, Installation & Orchestration)

**Purpose**: Core role defaults, OS-specific backend variables, pre-flight validation, package installation, handlers, and main task orchestration that block all user stories.

**⚠️ CRITICAL**: No user story backend implementation can begin until this phase is complete.

- [X] T004 Define all documented `cloudflare_firewall_*` variables with defaults and comments per `contracts/role-interface.md` in `roles/cloudflare_firewall/defaults/main.yml` (`cloudflare_firewall_ports: [80, 443]`, `cloudflare_firewall_ipv4_url`, `cloudflare_firewall_ipv6_url`, `cloudflare_firewall_ipv6_enabled: true`, `cloudflare_firewall_auto_update_enabled: true`, `cloudflare_firewall_auto_update_schedule: "weekly"`, `cloudflare_firewall_auto_update_randomized_delay: "1h"`, `cloudflare_firewall_ssh_enabled: true`, `cloudflare_firewall_ssh_port: 22`, `cloudflare_firewall_ssh_allowed_cidrs: []`, `cloudflare_firewall_allow_private_ips: false`, `cloudflare_firewall_private_cidrs: ["10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16"]`, `cloudflare_firewall_private_ports: []`)
- [X] T005 [P] Create Ubuntu backend variables (`cloudflare_firewall_backend: "ufw"`, `cloudflare_firewall_packages: ["ufw", "curl"]`, `cloudflare_firewall_service_name: "ufw"`) in `roles/cloudflare_firewall/vars/Ubuntu.yml`
- [X] T006 [P] Create Debian backend variables (`cloudflare_firewall_backend: "nftables"`, `cloudflare_firewall_packages: ["nftables", "curl"]`, `cloudflare_firewall_service_name: "nftables"`) in `roles/cloudflare_firewall/vars/Debian.yml`
- [X] T007 [P] Create RedHat-family backend variables (`cloudflare_firewall_backend: "firewalld"`, `cloudflare_firewall_packages: ["firewalld", "curl"]`, `cloudflare_firewall_service_name: "firewalld"`) in `roles/cloudflare_firewall/vars/RedHat.yml`
- [X] T008 [P] Implement handlers (`reload systemd` via `ansible.builtin.systemd_service` `daemon_reload: true`, `reload firewalld` via `firewall-cmd --reload`) grouped via `listen:` in `roles/cloudflare_firewall/handlers/main.yml`
- [X] T009 Implement pre-flight input validation assertions (booleans, `cloudflare_firewall_ports` non-empty ints `1..65535`, `cloudflare_firewall_ssh_port` int `1..65535`, valid IPv4/IPv6 CIDR syntax for `cloudflare_firewall_ssh_allowed_cidrs` and `cloudflare_firewall_private_cidrs`, valid port or `<port>/<tcp|udp>` entries for `cloudflare_firewall_private_ports`, non-empty URLs and `OnCalendar` schedule) in `roles/cloudflare_firewall/tasks/validate.yml`
- [X] T010 Implement OS-native firewall and `curl` package installation (updating apt cache on Debian-family when needed) in `roles/cloudflare_firewall/tasks/install.yml`
- [X] T011 Implement top-level platform guard (`ansible_facts['os_family'] in ['Debian', 'RedHat']`), `first_found` distribution/OS variable loading (`Ubuntu.yml`, `Debian.yml`, `RedHat.yml`), and ordered phase includes (`validate.yml`, `install.yml`, `backend-{{ cloudflare_firewall_backend }}.yml`, `updater.yml`) in `roles/cloudflare_firewall/tasks/main.yml`

**Checkpoint**: Foundation ready — user story implementation can proceed across backends.

---

## Phase 3: User Story 1 - Restrict Web Traffic (Ports 80 and 443) Exclusively to Cloudflare IPs Using the OS-Native Firewall (Priority: P1) 🎯 MVP

**Goal**: Install and enable each OS's native firewall (`ufw` on Ubuntu, `nftables` on Debian, `firewalld` on RedHat-family) with a default-deny inbound policy, allow TCP ports `80` and `443` (configurable via `cloudflare_firewall_ports`) exclusively from validated Cloudflare IPv4/IPv6 ranges, and keep them synchronized via a recurring `systemd` timer with fail-safe abort on empty/malformed feeds.

**Independent Test**: Apply the role with defaults on Ubuntu, Debian, and Rocky Linux; confirm the native firewall service and `cloudflare-firewall-update.timer` are active and enabled, inbound policy is deny/drop, ports `80`/`443` allow all published Cloudflare IPv4/IPv6 CIDRs, simulated feed updates add/prune CIDRs cleanly, empty/malformed feeds abort non-zero without deleting active rules, and a second run reports `changed=0`.

- [X] T012 [P] [US1] Create `/etc/cloudflare-firewall/config.env` template (`BACKEND`, `IPV4_URL`, `IPV6_URL`, `IPV6_ENABLED`, `PORTS`) in `roles/cloudflare_firewall/templates/config.env.j2`
- [X] T013 [P] [US1] Create `systemd` oneshot service unit template (`ExecStart=/usr/local/sbin/cloudflare-firewall-update`) in `roles/cloudflare_firewall/templates/cloudflare-firewall-update.service.j2`
- [X] T014 [P] [US1] Create `systemd` timer unit template (`OnCalendar={{ cloudflare_firewall_auto_update_schedule }}`, `RandomizedDelaySec={{ cloudflare_firewall_auto_update_randomized_delay }}`, `Persistent=true`) in `roles/cloudflare_firewall/templates/cloudflare-firewall-update.timer.j2`
- [X] T015 [US1] Implement idempotent multi-backend updater script (fetching IPv4/IPv6 via `curl`, validating non-empty strict IPv4/IPv6 CIDR lines, aborting non-zero without rule deletion on failure, reconciling `ufw` `cloudflare_firewall:cf` comments / `nftables` `cloudflare_firewall_cf_v4` & `_v6` sets + `/etc/nftables.d/cloudflare-firewall-ips.nft` / `firewalld` `cloudflare_firewall_cf_v4` & `_v6` ipsets, emitting `CHANGED`/`UNCHANGED`) in `roles/cloudflare_firewall/templates/cloudflare-firewall-update.sh.j2`
- [X] T016 [US1] Implement updater staging, initial Cloudflare IP sync (`changed_when: "'CHANGED' in ..."`), and `systemd` service/timer enable/disable tasks in `roles/cloudflare_firewall/tasks/updater.yml`
- [X] T017 [P] [US1] Implement Ubuntu `ufw` base configuration (IPv6 setting in `/etc/default/ufw`, default deny incoming / allow outgoing without reset, service enable/start) in `roles/cloudflare_firewall/tasks/backend-ufw.yml`
- [X] T018 [P] [US1] Create Debian `nftables` drop-in template (`/etc/nftables.d/cloudflare-firewall.nft`) defining `table inet filter`, `cloudflare_firewall_input` chain (loopback, `ct state established,related`, invalid drop, ICMP/ICMPv6, Cloudflare IPv4/IPv6 port rules), `policy drop`, and `cloudflare_firewall:jump` in `roles/cloudflare_firewall/templates/nftables-cloudflare.nft.j2`
- [X] T019 [US1] Implement Debian `nftables` base tasks (`/etc/nftables.d` directory, append-only `include "/etc/nftables.d/*.nft"` in `/etc/nftables.conf`, initial empty stub `/etc/nftables.d/cloudflare-firewall-ips.nft`, `nft -c -f` syntax validation, atomic live update of `cloudflare_firewall_input` & sets, `nftables.service` enable/start) in `roles/cloudflare_firewall/tasks/backend-nftables.yml`
- [X] T020 [US1] Implement RedHat `firewalld` base tasks (`firewalld.service` enable/start, active default zone detection, permanent `cloudflare_firewall_cf_v4` & `cloudflare_firewall_cf_v6` ipset creation, permanent rich rules allowing `cloudflare_firewall_ports` from those ipsets) in `roles/cloudflare_firewall/tasks/backend-firewalld.yml`

**Checkpoint**: User Story 1 (MVP) delivers Cloudflare-only port 80/443 enforcement and scheduled auto-updates across UFW, `nftables`, and `firewalld`.

---

## Phase 4: User Story 2 - Preserve Administrative SSH Access on Default or Custom Ports (Priority: P1)

**Goal**: Guarantee lockout-safe SSH allowlisting on default port `22` or a custom port (`cloudflare_firewall_ssh_port`) with optional source CIDR restrictions (`cloudflare_firewall_ssh_allowed_cidrs`), staged before firewall activation/reload, with clean removal of OS-default `firewalld` `ssh` service when custom port or CIDR restrictions are used.

**Independent Test**: Converge with default port `22`, switch to custom port `2222` (and/or restricted CIDRs), and toggle `cloudflare_firewall_ssh_enabled: false`; verify SSH rules are staged before enablement, stale managed SSH rules are pruned, `firewalld`'s OS-default `ssh` service is removed only when custom port or CIDRs are configured, and manual SSH rules remain untouched.

- [X] T021 [P] [US2] Create custom `firewalld` service XML template (`/etc/firewalld/services/cloudflare-firewall-ssh.xml` for `cloudflare_firewall_ssh_port/tcp`) in `roles/cloudflare_firewall/templates/firewalld-ssh-service.xml.j2`
- [X] T022 [US2] Add lockout-safe SSH rule staging (before `ufw --force enable`), optional CIDR scoping, and stale `cloudflare_firewall:ssh` pruning (including opt-out when `cloudflare_firewall_ssh_enabled: false`) in `roles/cloudflare_firewall/tasks/backend-ufw.yml`
- [X] T023 [US2] Add managed SSH rules and optional `cloudflare_firewall_ssh_v4` / `cloudflare_firewall_ssh_v6` sets inside `chain cloudflare_firewall_input` (staged before activating `policy drop`) in `roles/cloudflare_firewall/templates/nftables-cloudflare.nft.j2` and `roles/cloudflare_firewall/tasks/backend-nftables.yml`
- [X] T024 [US2] Add lockout-safe `firewalld` SSH management (`cloudflare-firewall-ssh` custom service when unrestricted, `cloudflare_firewall_ssh_v4`/`_v6` ipsets + rich rules when restricted, stale SSH rule/service cleanup, and removal of OS-default `ssh` service only after staging new SSH rules when `cloudflare_firewall_ssh_port != 22` or `cloudflare_firewall_ssh_allowed_cidrs | length > 0`) in `roles/cloudflare_firewall/tasks/backend-firewalld.yml`

**Checkpoint**: User Stories 1 and 2 together provide safe, lockout-proof Cloudflare origin firewalling on all 3 backends.

---

## Phase 5: User Story 4 - Preserve Pre-Existing and Manually Added Firewall Rules (Priority: P1)

**Goal**: Guarantee across all 3 backends and the standalone updater script that no pre-existing or manually added firewall rules (including manual port 80/443/SSH/custom rules) are ever reset, flushed, overwritten, or deleted during initial runs, config changes, or Cloudflare IP refreshes.

**Independent Test**: Pre-create manual rules (`9100/tcp` and source `198.51.100.10`) before running the role; converge, change SSH port, toggle private IPs, and simulate Cloudflare IP additions/removals; assert 100% of manual rules remain intact after every operation.

- [X] T025 [US4] Audit and harden UFW rule reconciliation in `roles/cloudflare_firewall/tasks/backend-ufw.yml` and `roles/cloudflare_firewall/templates/cloudflare-firewall-update.sh.j2` to ensure deletions filter strictly on `# cloudflare_firewall:<category>` comments in reverse rule-number order and never invoke `ufw reset`
- [X] T026 [US4] Audit and harden Debian `nftables` live reconciliation in `roles/cloudflare_firewall/tasks/backend-nftables.yml` and `roles/cloudflare_firewall/templates/cloudflare-firewall-update.sh.j2` to ensure live updates never execute `flush ruleset` or `flush chain inet filter input`, preserving all manual rules in `chain input` and `/etc/nftables.conf`
- [X] T027 [US4] Audit and harden RedHat `firewalld` reconciliation in `roles/cloudflare_firewall/tasks/backend-firewalld.yml` and `roles/cloudflare_firewall/templates/cloudflare-firewall-update.sh.j2` to ensure only `cloudflare_firewall_*` ipsets, rich rules referencing them, and `cloudflare-firewall-ssh` service are ever modified or pruned

**Checkpoint**: Non-destructive coexistence with manually managed firewall rules is enforced across all backends and the recurring updater.

---

## Phase 6: User Story 3 - Allow Inbound Traffic from Private IP Ranges (Priority: P2)

**Goal**: Support optional allowlisting of inbound traffic from private/internal IPv4 and IPv6 CIDRs (`cloudflare_firewall_allow_private_ips`, `cloudflare_firewall_private_cidrs`), allowing all ports/protocols by default and supporting port/protocol scoping via `cloudflare_firewall_private_ports`, with clean removal when disabled or modified.

**Independent Test**: Converge with `cloudflare_firewall_allow_private_ips: true` (default RFC 1918 CIDRs and custom CIDRs + `cloudflare_firewall_private_ports`), verify private IP rules exist on UFW/`nftables`/`firewalld`, then disable or remove a CIDR/port and verify stale role-managed private rules are pruned cleanly without touching manual rules.

- [X] T028 [US3] Add `cloudflare_firewall:private` rule reconciliation (all ports/protocols when `cloudflare_firewall_private_ports` is empty, port/protocol-scoped when non-empty, stale rule pruning when CIDRs/ports change or `cloudflare_firewall_allow_private_ips: false`) in `roles/cloudflare_firewall/tasks/backend-ufw.yml`
- [X] T029 [US3] Add `cloudflare_firewall_private_v4` / `cloudflare_firewall_private_v6` sets and optional port/protocol-scoped rules inside `chain cloudflare_firewall_input` (omitted/cleaned when `cloudflare_firewall_allow_private_ips: false`) in `roles/cloudflare_firewall/templates/nftables-cloudflare.nft.j2` and `roles/cloudflare_firewall/tasks/backend-nftables.yml`
- [X] T030 [US3] Add `cloudflare_firewall_private_v4` / `cloudflare_firewall_private_v6` ipsets and permanent rich rules (all traffic or `cloudflare_firewall_private_ports`-scoped, with stale rich-rule/ipset cleanup when modified or disabled) in `roles/cloudflare_firewall/tasks/backend-firewalld.yml`

**Checkpoint**: All 4 user stories (US1, US2, US4, US3) are fully implemented across UFW, `nftables`, and `firewalld`.

---

## Phase 7: Polish, Molecule Verification, Documentation & CI Registration

**Purpose**: Complete Molecule multi-distro verification, role & repo documentation, CI matrix registration, and full linter + 8-distro test validation.

- [X] T031 [P] Configure Molecule scenario baseline (Docker driver, privileged systemd container, `${MOLECULE_DISTRO}` image, `become_method: su`) in `roles/cloudflare_firewall/molecule/default/molecule.yml`
- [X] T032 [P] Implement Molecule `prepare.yml` with RHEL 8 Python 3.9 bootstrap plus pre-existing manual firewall rules (`9100/tcp` and source `198.51.100.10`) on Ubuntu (`ufw`), Debian (`nftables`), and RedHat (`firewalld`) in `roles/cloudflare_firewall/molecule/default/prepare.yml`
- [X] T033 [P] Implement Molecule `converge.yml` invoking `hifra01.utils.cloudflare_firewall` with custom SSH port (`2222`), enabled private IP allowlisting (`cloudflare_firewall_allow_private_ips: true`), and enabled `systemd` auto-update timer in `roles/cloudflare_firewall/molecule/default/converge.yml`
- [X] T034 Implement Molecule `verify.yml` asserting active/enabled firewall service and `cloudflare-firewall-update.timer`, default-deny inbound policy, Cloudflare IPv4/IPv6 rules on ports 80/443, custom SSH port `2222` (and removed OS-default `ssh` service on `firewalld`), private IP rules (including optional `cloudflare_firewall_private_ports` verification), preserved pre-existing manual rules (`9100/tcp` and `198.51.100.10`), simulated Cloudflare IP feed addition/pruning, and empty/malformed feed fail-safe abort in `roles/cloudflare_firewall/molecule/default/verify.yml`
- [X] T035 [P] Write complete role documentation (description, supported OS/backends, requirements, variable table with defaults, example playbooks, license) in `roles/cloudflare_firewall/README.md`
- [X] T036 [P] Register `cloudflare_firewall` in all 4 required locations (`detect-changes.outputs`, `paths-filter` `filters`, `molecule.strategy.matrix.role`, and the `case` statement) in `.github/workflows/ci.yml`
- [X] T037 [P] Add `cloudflare_firewall` to the Roles tables in `AGENTS.md` and `README.md`
- [X] T038 Run `yamllint .` and `ansible-lint` from repository root and resolve any lint warnings or errors
- [X] T039 Run `./test-matrix.sh -r cloudflare_firewall` across all 8 CI distributions (`ubuntu2204`, `ubuntu2404`, `ubuntu2604`, `debian12`, `debian13`, `rockylinux10`, `rockylinux9`, `rockylinux8`) and verify 100% pass including idempotency

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup)**: No dependencies — starts immediately.
- **Phase 2 (Foundational)**: Depends on Phase 1 completion — blocks all user story phases.
- **Phase 3 (US1 — Cloudflare Web Traffic & Updater)**: Depends on Phase 2.
- **Phase 4 (US2 — SSH Access)**: Depends on Phase 3 backend files (`backend-ufw.yml`, `backend-nftables.yml`, `backend-firewalld.yml`).
- **Phase 5 (US4 — Manual Rule Preservation Hardening)**: Depends on Phases 3–4 (and verified after Phase 6).
- **Phase 6 (US3 — Private IP Access)**: Depends on Phase 3 backend files (can run in parallel with Phase 4 if coordinated, or sequentially after Phase 4/5).
- **Phase 7 (Polish, Molecule, CI & Verification)**: Depends on Phases 3–6 completion.

### Parallel Opportunities

- **Phase 2**: `T005` (`Ubuntu.yml`), `T006` (`Debian.yml`), `T007` (`RedHat.yml`), and `T008` (`handlers/main.yml`) can run in parallel.
- **Phase 3**: `T012`, `T013`, `T014` (templates) and `T017`, `T018` (UFW/nftables initial files) can run in parallel.
- **Phase 7**: `T031`, `T032`, `T033`, `T035`, `T036`, `T037` touch independent files and can run in parallel before `T038` (lint) and `T039` (Molecule 8-distro matrix).

### Implementation Strategy

- **MVP Scope**: Phases 1–3 (`T001`–`T020`) deliver core Cloudflare-only port 80/443 enforcement and scheduled `systemd` IP updates across Ubuntu (`ufw`), Debian (`nftables`), and RedHat (`firewalld`).
- **Production-Safe Release**: Completing Phases 4–7 (`T021`–`T039`) adds lockout-safe SSH staging, guaranteed manual-rule preservation, private IP allowlisting, CI registration, and 8-distro Molecule verification.
