---

description: "Task list for Node.js via NVM Role (nodejs) implementation"
---

# Tasks: Node.js via NVM Role (`nodejs`)

**Input**: Design documents from `/specs/016-nodejs-nvm-role/`

**Prerequisites**: [plan.md](plan.md) (required), [spec.md](spec.md) (required for user stories), [research.md](research.md), [data-model.md](data-model.md), [contracts/role-interface.md](contracts/role-interface.md), [quickstart.md](quickstart.md)

**Tests**: Linting (`yamllint .`, `ansible-lint`) and multi-distro Molecule verification (`./test-matrix.sh -r nodejs` across all 8 CI images) are mandatory per Constitution Principle V.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., `US1`, `US2`, `US3`, `US4`)
- Include exact file paths in descriptions

## Path Conventions

- **Ansible role**: `roles/nodejs/` (`defaults/`, `vars/`, `tasks/`, `templates/`, `meta/`, `tests/`, `molecule/default/`, `README.md`)
- **CI workflow**: `.github/workflows/ci.yml`
- **Repository documentation**: `AGENTS.md`, `README.md`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Scaffold the `nodejs` role and default Molecule scenario using official CLI tools per Constitution Principle II

- [X] T001 Scaffold the `nodejs` role skeleton using `ansible-galaxy role init --init-path roles nodejs` to create `roles/nodejs/`
- [X] T002 Remove unused generated `roles/nodejs/files/` and `roles/nodejs/handlers/` directories and initialize the default Molecule scenario using `molecule init scenario default` inside `roles/nodejs/molecule/default/`
- [X] T003 Remove any generated `roles/nodejs/molecule/default/create.yml` or `roles/nodejs/molecule/default/destroy.yml` and configure the Docker systemd container driver (`${MOLECULE_INSTANCE_NAME:-instance}`, `${MOLECULE_DISTRO:-geerlingguy/docker-ubuntu2404-ansible}`, `/sys/fs/cgroup:/sys/fs/cgroup:rw`, `cgroupns_mode: host`, `privileged: true`, `become_method: su`) in `roles/nodejs/molecule/default/molecule.yml` using `roles/datetime/molecule/default/molecule.yml` as baseline
- [X] T004 [P] Create `roles/nodejs/molecule/default/prepare.yml` with the RHEL/Rocky 8 `python39` `raw` bootstrap at the top (matching `roles/percona_postgresql/molecule/default/prepare.yml`, without forcing `ansible_python_interpreter` via `set_fact` so `dnf` respawns cleanly on `/usr/libexec/platform-python`) followed by creating an unprivileged test user (`nodeuser`, with `/bin/bash` login shell and home directory) for multi-user verification

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core Galaxy metadata, OS-family variables, user-tunable defaults, pre-flight validation, OS prerequisites, and shared NVM installation that MUST be complete before any user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [X] T005 [P] Populate Galaxy metadata (`author`, `description`, `license: MIT`, `min_ansible_version: "2.21.0"`, `platforms` for Debian, Ubuntu, and EL 8/9/10, and Node.js/NVM `galaxy_tags`) in `roles/nodejs/meta/main.yml`
- [X] T006 [P] Define Debian-family variables (`nodejs_prerequisite_packages: [ca-certificates, curl, git, gzip, tar, xz-utils]`, `nodejs_global_bashrc_path: "/etc/bash.bashrc"`, `nodejs_global_zshrc_path: "/etc/zsh/zshrc"`) in `roles/nodejs/vars/Debian.yml`
- [X] T007 [P] Define RedHat-family variables (`nodejs_prerequisite_packages: [ca-certificates, git, gzip, tar, xz]`, `nodejs_global_bashrc_path: "/etc/bashrc"`, `nodejs_global_zshrc_path: "/etc/zshrc"`) in `roles/nodejs/vars/RedHat.yml`
- [X] T008 [P] Define all user-tunable `nodejs_*` default variables with explanatory comments in `roles/nodejs/defaults/main.yml` adhering to `data-model.md` constraints: `nodejs_nvm_version: "v0.42.0"` (non-empty Git tag/ref), `nodejs_nvm_dir: "/usr/local/nvm"` (absolute path starting with `/`), `nodejs_nvm_repo_url: "https://github.com/nvm-sh/nvm.git"` (non-empty URL), `nodejs_nvm_owner: "root"`, `nodejs_nvm_group: "root"`, `nodejs_nvm_group_writable: false`, `nodejs_nvm_node_mirror: ""`, `nodejs_versions: ["24"]`, `nodejs_default_version: "24"`, `nodejs_upgrade_versions: false`, `nodejs_absent_versions: []`, `nodejs_global_packages: []`, `nodejs_enable_corepack: false`, `nodejs_npm_registry: ""`, `nodejs_manage_symlinks: true`, `nodejs_symlink_dir: "/usr/local/bin"` (absolute path starting with `/`), `nodejs_force_symlinks: false`, `nodejs_configure_profile: true`, `nodejs_configure_interactive_shells: true`, `nodejs_profile_script_path: "/etc/profile.d/nvm.sh"` (absolute path starting with `/`)
- [X] T009 [P] Implement pre-flight input validation in `roles/nodejs/tasks/validate.yml` asserting all `data-model.md` constraints: non-empty `nodejs_nvm_version`, `nodejs_nvm_repo_url`, and `nodejs_default_version`; absolute paths starting with `/` for `nodejs_nvm_dir`, `nodejs_symlink_dir`, and `nodejs_profile_script_path`; `nodejs_versions` and `nodejs_absent_versions` are lists of non-empty strings with zero overlap between `nodejs_absent_versions` and `nodejs_versions` or `nodejs_default_version`; `nodejs_global_packages` entries are either non-empty strings or mappings with non-empty `name`, optional `version`, and `state` in `["present", "absent"]`; boolean checks for `nodejs_upgrade_versions`, `nodejs_manage_symlinks`, `nodejs_force_symlinks`, `nodejs_configure_profile`, `nodejs_configure_interactive_shells`, `nodejs_enable_corepack`, and `nodejs_nvm_group_writable`
- [X] T010 [P] Implement OS prerequisite installation in `roles/nodejs/tasks/prerequisites.yml` installing `nodejs_prerequisite_packages` via `ansible.builtin.package`, plus checking `/usr/bin/curl` via `ansible.builtin.stat` and installing `curl` only when `/usr/bin/curl` is absent (avoiding `curl-minimal` conflicts on Rocky Linux 9/10)
- [X] T011 Implement shared NVM installation and in-place upgrade in `roles/nodejs/tasks/nvm.yml`: ensure `nodejs_nvm_dir` exists with `owner: "{{ nodejs_nvm_owner }}"`, `group: "{{ nodejs_nvm_group }}"`, and mode `'2775'` (if `nodejs_nvm_group_writable`) or `'0755'` (if `false`), and checkout `nodejs_nvm_repo_url` at `nodejs_nvm_version` (`depth: 1`, `force: false`) via `ansible.builtin.git` without modifying `/root/.bashrc` or user dotfiles

**Checkpoint**: Foundation ready - user story implementation can now begin

---

## Phase 3: User Story 1 - Install NVM and Node.js with System-Wide Command Availability for All Users (Priority: P1) 🎯 MVP

**Goal**: Install the default Node.js runtime (`nodejs_default_version`, default `"24"`) into `nodejs_nvm_dir`, maintain `/usr/local/nvm/current`, expose `node`, `npm`, and `npx` via `/usr/local/bin` symlinks for all users in non-interactive shells (`sudo`, `cron`, `systemd`), and deploy `/etc/profile.d/nvm.sh` plus guarded global interactive bash/zsh rc blocks so every user can run `nvm` in interactive shells with strict idempotency.

**Independent Test**: Apply `hifra01.utils.nodejs` with default settings to a clean supported Linux host; verify both `root` and `nodeuser` run `node -v`, `npm -v`, and `npx -v` with minimal `PATH=/usr/local/bin:/usr/bin:/bin`, verify `nodeuser` runs `nvm --version`, `nvm current`, and `nvm ls` in login and interactive non-login shells, and confirm a second consecutive run produces `changed=0`.

### Implementation for User Story 1

- [X] T012 [P] [US1] Create `roles/nodejs/templates/nvm.sh.j2` exporting `NVM_DIR="{{ nodejs_nvm_dir }}"` (and `NVM_NODEJS_ORG_MIRROR` when `nodejs_nvm_node_mirror` is non-empty), sourcing `"$NVM_DIR/nvm.sh"` normally (without `--no-use`, so `nvm current` immediately reflects the active default runtime), and sourcing `"$NVM_DIR/bash_completion"` when running in `bash`
- [X] T013 [US1] Implement default Node.js version installation, NVM `default` alias management, and `{{ nodejs_nvm_dir }}/current` symlink management in `roles/nodejs/tasks/versions.yml` (local-first `nvm version` check under controlled `umask` so already-installed versions produce `changed: false`, updating `nvm alias default` only when it differs, and symlinking `{{ nodejs_nvm_dir }}/current` to `{{ nodejs_nvm_dir }}/versions/node/{{ _nodejs_resolved_default }}`)
- [X] T014 [P] [US1] Implement baseline shared read-only permission normalization (`root:root`, `0755` dirs, world-readable files) using an idempotent `find`-based check so repeated runs report `changed: false` in `roles/nodejs/tasks/permissions.yml`
- [X] T015 [P] [US1] Implement system-wide symlink management in `roles/nodejs/tasks/symlinks.yml`: discover all executables in `{{ nodejs_nvm_dir }}/current/bin/`, assert no unmanaged file or foreign symlink (target not starting with `{{ nodejs_nvm_dir }}/`) collides in `{{ nodejs_symlink_dir }}` unless `nodejs_force_symlinks` is `true`, create/update symlinks `{{ nodejs_symlink_dir }}/<name> -> {{ nodejs_nvm_dir }}/current/bin/<name>` (`loop_control.loop_var: nodejs_bin`), and prune stale symlinks in `{{ nodejs_symlink_dir }}` whose target starts with `{{ nodejs_nvm_dir }}/` but whose basename is no longer in `{{ nodejs_nvm_dir }}/current/bin/`
- [X] T016 [P] [US1] Implement system-wide shell initialization in `roles/nodejs/tasks/profile.yml`: render `templates/nvm.sh.j2` to `{{ nodejs_profile_script_path }}` (`mode: '0644'`) when `nodejs_configure_profile` is `true`, and when `nodejs_configure_interactive_shells` is `true`, add an idempotent guarded `ansible.builtin.blockinfile` block (`if ! command -v nvm >/dev/null 2>&1 && [ -r "{{ nodejs_profile_script_path }}" ]; then . "{{ nodejs_profile_script_path }}"; fi`) to `nodejs_global_bashrc_path` (when present) and `nodejs_global_zshrc_path` (when present)
- [X] T017 [US1] Implement role entrypoint orchestration in `roles/nodejs/tasks/main.yml` starting with the `ansible.builtin.assert` platform guard (`ansible_facts['os_family'] in ['Debian', 'RedHat']`), loading `vars/{{ ansible_facts['os_family'] }}.yml`, and dispatching `validate.yml`, `prerequisites.yml`, `nvm.yml`, `versions.yml`, `permissions.yml`, conditional `symlinks.yml` (`when: nodejs_manage_symlinks | bool`), and conditional `profile.yml` (`when: (nodejs_configure_profile | bool) or (nodejs_configure_interactive_shells | bool)`)

**Checkpoint**: User Story 1 (MVP) is fully functional and testable independently

---

## Phase 4: User Story 2 - Manage Multiple Node.js Versions and System Default Switching (Priority: P2)

**Goal**: Support installing multiple concurrent Node.js versions (`nodejs_versions` unioned with `[nodejs_default_version]`), opt-in upstream minor/patch upgrades (`nodejs_upgrade_versions: true`), seamless default-version switching, and safe removal of retired non-default versions (`nodejs_absent_versions`).

**Independent Test**: Provision a host with `nodejs_versions: ["22", "24"]` and `nodejs_default_version: "24"`; verify `nodeuser` can run `nvm use 22` in their own session to get `v22.x` while system default remains `v24.x`, switch `nodejs_default_version` to `"22"` and verify `/usr/local/bin/node -v` updates to `v22.x` for all users, and uninstall `"24"` via `nodejs_absent_versions`.

### Implementation for User Story 2

- [X] T018 [US2] Extend `roles/nodejs/tasks/versions.yml` to compute the deduplicated union `_nodejs_desired_versions` (`(nodejs_versions + [nodejs_default_version]) | unique`), loop over `nodejs_ver` (`loop_control.loop_var: nodejs_ver`) with local-first skip when `nodejs_upgrade_versions` is `false` and `nvm version-remote` vs `nvm version` comparison when `nodejs_upgrade_versions` is `true`, and iterate `nodejs_absent_versions` (`loop_control.loop_var: nodejs_absent_ver`) to resolve each version locally, fail fast if a resolved absent version equals `_nodejs_resolved_default`, and run `nvm uninstall` only when installed

**Checkpoint**: User Stories 1 AND 2 both work independently

---

## Phase 5: User Story 3 - Manage Global Packages and Optional Corepack Support for All Users (Priority: P3)

**Goal**: Declaratively install, version-pin, and remove global npm packages (`nodejs_global_packages`), configure an optional custom npm registry (`nodejs_npm_registry`), and optionally enable Corepack (`nodejs_enable_corepack: true`, including npm fallback on Node.js 25+) in the default Node.js environment with all resulting binaries automatically exposed in `nodejs_symlink_dir` for all users.

**Independent Test**: Configure `nodejs_global_packages` (with a present package and an absent package) and `nodejs_enable_corepack: true`; verify both `root` and `nodeuser` can invoke the installed CLI binary and Corepack shims (`yarn`, `pnpm`) in non-interactive shells, verify removing a package cleans up its managed symlink in `/usr/local/bin`, and verify a second consecutive run produces `changed=0`.

### Implementation for User Story 3

- [X] T019 [US3] Implement `roles/nodejs/tasks/packages.yml`: configure global npm registry via `{{ nodejs_nvm_dir }}/current/bin/npm config set registry` only when `nodejs_npm_registry` is non-empty and differs from current value; normalize `nodejs_global_packages` entries (bare string → `{name, version: "", state: "present"}`), inspect installed packages once via `npm list -g --depth=0 --json`, and idempotently install/update/uninstall changed entries (`loop_control.loop_var: nodejs_pkg`); when `nodejs_enable_corepack` is `true`, install `corepack` via `npm install -g corepack` if `{{ nodejs_nvm_dir }}/current/bin/corepack` is absent (Node.js 25+) and run `corepack enable --install-directory "{{ nodejs_nvm_dir }}/current/bin"` if shims (`yarn`/`pnpm`) are missing
- [X] T020 [US3] Wire `tasks/packages.yml` into `roles/nodejs/tasks/main.yml` immediately after `versions.yml` and before `permissions.yml` and `symlinks.yml` so global package and Corepack executables inherit normalized permissions and are automatically symlinked into `nodejs_symlink_dir`

**Checkpoint**: User Stories 1, 2, AND 3 all work independently

---

## Phase 6: User Story 4 - Configure Shared Directory Permissions and Custom Download Mirror Settings (Priority: P4)

**Goal**: Support opt-in group-writable shared NVM directories (`nodejs_nvm_group`, `nodejs_nvm_group_writable: true` with `2775` setgid directory inheritance and `g+w` files) and custom Node.js binary mirror downloads (`nodejs_nvm_node_mirror`).

**Independent Test**: Verify `nodeuser` cannot write to `/usr/local/nvm` under default read-only settings (`nodejs_nvm_group_writable: false`), verify group-writable setgid bits when `nodejs_nvm_group_writable: true`, and verify `NVM_NODEJS_ORG_MIRROR` is passed to NVM commands and exported in `/etc/profile.d/nvm.sh` when `nodejs_nvm_node_mirror` is set.

### Implementation for User Story 4

- [X] T021 [US4] Extend `roles/nodejs/tasks/permissions.yml`, `roles/nodejs/tasks/versions.yml`, and `roles/nodejs/tasks/packages.yml` to apply `umask 0002` and `2775` (setgid) directory / `g+w` file normalization when `nodejs_nvm_group_writable` is `true` (keeping `umask 0022` and `0755` / `go-w` read-only enforcement when `false`), and pass `NVM_NODEJS_ORG_MIRROR: "{{ nodejs_nvm_node_mirror }}"` in the environment of NVM shell tasks in `roles/nodejs/tasks/versions.yml` when `nodejs_nvm_node_mirror` is non-empty

**Checkpoint**: All 4 user stories are independently functional

---

## Phase 7: Molecule Verification, Documentation & CI Polish

**Purpose**: End-to-end Molecule scenario verification, role and collection documentation, CI workflow registration, linting, and full 8-distro matrix testing

- [X] T022 Implement Molecule converge play (`roles/nodejs/molecule/default/converge.yml`) applying `hifra01.utils.nodejs` with `nodejs_versions: ["22", "24"]`, `nodejs_default_version: "24"`, `nodejs_global_packages: [{name: "semver", state: "present"}]`, and `nodejs_enable_corepack: true`, and implement comprehensive verification assertions in `roles/nodejs/molecule/default/verify.yml` covering all 4 user stories: `root` and `nodeuser` non-interactive `node`/`npm`/`npx`/`semver`/`yarn`/`pnpm` execution with minimal `PATH` (and under `sudo` when installed), `nodeuser` login shell and interactive non-login `bash -ic` `nvm --version`/`nvm current`/`nvm ls`, per-user `nvm use 22` session isolation while system default remains `v24`, read-only `/usr/local/nvm` denial for `nodeuser`, `/etc/profile.d/nvm.sh` mode `'0644'`, `/usr/local/nvm/current` symlink target, unmanaged `/usr/local/bin` binary preservation, and `block`/`rescue` negative checks verifying `validate.yml` rejects conflicting `nodejs_absent_versions` and `symlinks.yml` refuses to overwrite a pre-existing unmanaged file when `nodejs_force_symlinks: false`
- [X] T023 [P] Update `roles/nodejs/tests/test.yml` to reference `hifra01.utils.nodejs` and write complete role documentation (description, supported platforms, requirements, all `nodejs_*` role variables with defaults, multi-user usage notes, example playbooks, license) in `roles/nodejs/README.md`
- [X] T024 [P] Add `nodejs` to the Roles table in `AGENTS.md` and the Included Roles table in `README.md`
- [X] T025 [P] Register `nodejs` in all four required locations (`detect-changes.outputs`, `paths-filter` `filters`, `molecule.strategy.matrix.role`, and the `case` statement in "Check if this role should be tested") in `.github/workflows/ci.yml`
- [X] T026 Run `yamllint .` and `ansible-lint` from the repository root and fix any warnings or errors until both exit `0`
- [X] T027 Run `./test-matrix.sh -r nodejs` from the repository root across all 8 supported CI distributions (`ubuntu2204`, `ubuntu2404`, `ubuntu2604`, `debian12`, `debian13`, `rockylinux10`, `rockylinux9`, `rockylinux8`) and verify all 8 pass converge, idempotence (`changed=0`), and verify

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — starts immediately (`T001` → `T002` → `T003`, with `T004` parallel after `T002`).
- **Foundational (Phase 2)**: Depends on Setup completion (`T005`–`T010` run in parallel; `T011` after `T008`). BLOCKS all user stories.
- **User Story 1 (Phase 3 - MVP)**: Depends on Phase 2 completion (`T012`, `T014`, `T015`, `T016` run in parallel alongside `T013`; `T017` integrates them in `tasks/main.yml`).
- **User Story 2 (Phase 4)**: Depends on `T013` (extends `tasks/versions.yml`).
- **User Story 3 (Phase 5)**: Depends on `T013` and `T017` (`T019` creates `tasks/packages.yml`, `T020` wires it into `tasks/main.yml`).
- **User Story 4 (Phase 6)**: Depends on `T013`, `T014`, `T019` (`T021` extends `permissions.yml`, `versions.yml`, `packages.yml`).
- **Polish & Verification (Phase 7)**: Depends on Phases 3–6 completion (`T023`–`T025` run in parallel with `T022`; `T026` lint runs before `T027` 8-distro Molecule verification).

### Parallel Opportunities

```bash
# Phase 2 (Foundational) parallel batch:
T005 roles/nodejs/meta/main.yml
T006 roles/nodejs/vars/Debian.yml
T007 roles/nodejs/vars/RedHat.yml
T008 roles/nodejs/defaults/main.yml
T009 roles/nodejs/tasks/validate.yml
T010 roles/nodejs/tasks/prerequisites.yml

# Phase 3 (US1 - MVP) parallel batch:
T012 roles/nodejs/templates/nvm.sh.j2
T013 roles/nodejs/tasks/versions.yml
T014 roles/nodejs/tasks/permissions.yml
T015 roles/nodejs/tasks/symlinks.yml
T016 roles/nodejs/tasks/profile.yml

# Phase 7 (Docs & CI) parallel batch:
T022 roles/nodejs/molecule/default/converge.yml + verify.yml
T023 roles/nodejs/tests/test.yml + roles/nodejs/README.md
T024 AGENTS.md + README.md
T025 .github/workflows/ci.yml
```

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup (`T001`–`T004`)
2. Complete Phase 2: Foundational (`T005`–`T011`)
3. Complete Phase 3: User Story 1 (`T012`–`T017`)
4. **STOP and VALIDATE**: Confirm default single-version Node.js 24 LTS works for `root` and `nodeuser` across non-interactive, login, and interactive shells with `changed=0` on rerun.

### Incremental Delivery

1. Setup + Foundational → Scaffolded role with validation, OS vars, prerequisites, and shared NVM install
2. Add User Story 1 (P1) → System-wide default Node.js & NVM availability for all users (MVP)
3. Add User Story 2 (P2) → Multi-version install, opt-in upgrades, default switching, and absent version removal
4. Add User Story 3 (P3) → Declarative global npm packages, custom registry, and Corepack support
5. Add User Story 4 (P4) → Group-writable setgid mode and custom Node.js binary mirror support
6. Complete Phase 7 → Molecule tests, documentation, CI registration, `yamllint .`, `ansible-lint`, and 8-distro `./test-matrix.sh -r nodejs`
