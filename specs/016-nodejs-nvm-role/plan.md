# Implementation Plan: Node.js via NVM Role (`nodejs`)

**Branch**: `016-nodejs-nvm-role` | **Date**: 2026-12-31 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/016-nodejs-nvm-role/spec.md`

## Summary

Create a new `hifra01.utils.nodejs` Ansible role under `roles/nodejs/` that installs Node Version Manager (NVM, default `v0.42.0`) into a shared system directory (`/usr/local/nvm`), installs one or more Node.js versions (defaulting to pinned Node.js 24 LTS, `"24"`), and makes `node`, `npm`, `npx`, `nvm`, global npm package binaries, and optional Corepack shims available to all users across Debian-family (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`) and RedHat-family (`Rocky Linux 10`, `Rocky Linux 9`, `Rocky Linux 8`, `AlmaLinux`, `RHEL`) systems.

Command availability for all users is achieved via a dual exposure layer: (1) a system-wide profile script (`/etc/profile.d/nvm.sh`) plus guarded interactive non-login shell rc blocks (`/etc/bash.bashrc` or `/etc/bashrc`, and `/etc/zsh/zshrc` or `/etc/zshrc` when present) sourcing `nvm.sh` normally so every user can run `nvm` and switch sessions with `nvm use <version>`, and (2) managed symlinks in `/usr/local/bin` pointing through a stable `/usr/local/nvm/current/bin/` pointer so `node`, `npm`, `npx`, Corepack shims, and global package binaries work in non-interactive SSH commands, `sudo`, `cron`, and `systemd`. The role enforces read-only permissions for unprivileged users by default (with an optional group-writable setgid mode), preserves strict idempotency (`changed=0` on reruns with opt-in `nodejs_upgrade_versions: false`), protects unmanaged binaries in `/usr/local/bin`, and is verified via Molecule across all 8 CI matrix distributions.

## Technical Context

**Language/Version**: YAML / Ansible (`ansible-core >= 2.21.0`, tested with Python 3.9–3.14)

**Primary Dependencies**:
- `ansible.builtin` (`assert`, `include_vars`, `include_tasks`, `package`, `git`, `file`, `stat`, `template`, `blockinfile`, `find`, `shell`, `command`, `set_fact`, `fail`)
- Upstream NVM Git repository (`https://github.com/nvm-sh/nvm.git`, default tag `v0.42.0`) and Node.js prebuilt Linux binaries (`nodejs.org` or `nodejs_nvm_node_mirror`)
- OS-family prerequisite packages isolated in `vars/<os_family>.yml`:
  - `Debian`: `ca-certificates`, `curl`, `git`, `gzip`, `tar`, `xz-utils`
  - `RedHat`: `ca-certificates`, `git`, `gzip`, `tar`, `xz` (+ conditional `curl` only when `/usr/bin/curl` is absent to avoid `curl-minimal` conflict on Rocky 9/10)

**Storage**:
- Shared NVM root: `/usr/local/nvm` (`nodejs_nvm_dir`), with `versions/node/<vX.Y.Z>/`, `alias/default`, and `current -> versions/node/<resolved_default>`
- System-wide symlinks: `/usr/local/bin/*` (`nodejs_symlink_dir`) pointing to `/usr/local/nvm/current/bin/*`
- System-wide shell profile: `/etc/profile.d/nvm.sh` (`nodejs_profile_script_path`)
- Global interactive shell hooks: `/etc/bash.bashrc` + `/etc/zsh/zshrc` (Debian) or `/etc/bashrc` + `/etc/zshrc` (RedHat)

**Testing**: `yamllint .`, `ansible-lint`, and `molecule test` (`molecule-plugins[docker]`) across all 8 CI matrix distributions (`ubuntu2204`, `ubuntu2404`, `ubuntu2604`, `debian12`, `debian13`, `rockylinux10`, `rockylinux9`, `rockylinux8`)

**Target Platform**: Debian family (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`) and RedHat family (`Rocky Linux 10`, `Rocky Linux 9`, `Rocky Linux 8`, `AlmaLinux`, `RHEL`) running 64-bit Linux with `glibc >= 2.28`

**Project Type**: Ansible Collection role (`hifra01.utils.nodejs`)

**Performance Goals**: Single-host convergence (two Node.js versions + global package + Corepack) within `<= 90s` (excluding initial image pull); strict `changed=0` and zero upstream Node.js downloads on second consecutive run when `nodejs_upgrade_versions: false`

**Constraints**:
- Must pass `yamllint .` (2-space indent, max 160 chars, quoted octal modes, `true`/`false` booleans) and `ansible-lint` with zero errors
- Must use `ansible_facts[...]` for `ansible-core >= 2.21.0` compatibility
- Must work cleanly on Rocky Linux 8 (`python39` bootstrap) and Rocky Linux 9/10 (`curl-minimal`)
- Must not modify `/root/.bashrc` or individual user dotfiles, and must never overwrite or prune unmanaged binaries outside `nodejs_nvm_dir` unless `nodejs_force_symlinks: true`

**Scale/Scope**: Single Ansible role (`roles/nodejs/`), Molecule scenario (`roles/nodejs/molecule/default/`), CI workflow registration in `.github/workflows/ci.yml` (4 required locations), and documentation updates in `AGENTS.md` and `README.md`

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Pre-Research | Post-Design | Verification Notes |
|---|---|---|---|
| **I. Spec-Driven Role Development** | PASS | PASS | Following `speckit-specify` → `speckit-clarify` → `speckit-plan` → `speckit-tasks` → `speckit-analyze` → `speckit-implement` in `specs/016-nodejs-nvm-role/`. |
| **II. Official CLI Scaffolding & Role Isolation** | PASS | PASS | Role and Molecule scenario will be initialized via `ansible-galaxy role init --init-path roles nodejs` and `molecule init scenario default`; `.ansible/` and `.specify/scripts\|templates/` remain untouched. |
| **III. Multi-OS Portability & Variable Discipline** | PASS | PASS | Supports `Debian` and `RedHat` families; begins `tasks/main.yml` with `ansible.builtin.assert`; all variables prefixed `nodejs_`; OS-specific packages and rc paths isolated in `vars/Debian.yml` & `vars/RedHat.yml`; task loops define `loop_control.loop_var`. |
| **IV. Idempotency & Strict Ansible/YAML Hygiene** | PASS | PASS | FQCNs everywhere, imperative sentence-case `name:`, quoted octal modes (`'0644'`, `'0755'`, `'2775'`), `true`/`false` booleans, `changed_when` on all `command`/`shell` tasks, local-first version resolution and JSON global-package diffing for strict `changed=0`. |
| **V. Linter & Multi-Distro Molecule Verification** | PASS | PASS | Molecule scenario verifies `root` and unprivileged `nodeuser` across non-interactive, login, and interactive non-login shells, per-user `nvm use` switching, read-only permissions, global packages, Corepack, and idempotency across all 8 CI distros plus `yamllint .` & `ansible-lint`. |
| **CI Matrix & Documentation Constraints** | PASS | PASS | Plan registers `nodejs` in all 4 places in `.github/workflows/ci.yml`, populates `roles/nodejs/README.md` & `meta/main.yml`, and updates the Roles tables in `AGENTS.md` and `README.md`. |

## Project Structure

### Documentation (this feature)

```text
specs/016-nodejs-nvm-role/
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
    └── ci.yml                                 # Register nodejs in all 4 matrix/filter locations
AGENTS.md                                      # Add nodejs to the Roles table
README.md                                      # Add nodejs to the Included Roles table
roles/
└── nodejs/
    ├── README.md                              # Role documentation, variables, multi-user usage, examples
    ├── defaults/
    │   └── main.yml                           # User-tunable nodejs_* defaults with comments
    ├── meta/
    │   └── main.yml                           # Galaxy metadata (platforms: Debian, Ubuntu, EL 8/9/10)
    ├── tasks/
    │   ├── main.yml                           # Platform guard, OS vars dispatch, and phase orchestration
    │   ├── validate.yml                       # Pre-flight input, path, package schema, and conflict assertions
    │   ├── prerequisites.yml                  # OS prerequisite packages (incl. Rocky 9/10 curl-minimal guard)
    │   ├── nvm.yml                            # Shared NVM directory setup, git install/upgrade, base ownership
    │   ├── versions.yml                       # Install desired Node.js versions, default alias, current symlink, uninstall absent
    │   ├── packages.yml                       # Global npm registry, nodejs_global_packages, and Corepack setup
    │   ├── permissions.yml                    # Idempotent ownership & read-only / group-writable setgid normalization
    │   ├── symlinks.yml                       # Managed /usr/local/bin symlinks, conflict protection, stale link pruning
    │   └── profile.yml                        # /etc/profile.d/nvm.sh template & guarded global bash/zsh rc blocks
    ├── templates/
    │   └── nvm.sh.j2                          # System-wide NVM profile initialization script
    ├── tests/
    │   ├── inventory
    │   └── test.yml
    ├── vars/
    │   ├── Debian.yml                         # Debian/Ubuntu prerequisite packages and global bash/zsh rc paths
    │   └── RedHat.yml                         # RedHat/Rocky prerequisite packages and global bash/zsh rc paths
    └── molecule/
        └── default/
            ├── molecule.yml                   # Docker systemd container config (${MOLECULE_DISTRO})
            ├── prepare.yml                    # RHEL 8 python39 bootstrap + unprivileged test user creation
            ├── converge.yml                   # Converge hifra01.utils.nodejs with multi-version, global pkg, Corepack
            └── verify.yml                     # Assert all-user non-interactive/login/interactive shells, nvm use, perms, symlinks
```

**Structure Decision**: Follows the standard `hifra01.utils` modular role layout under `roles/nodejs/` initialized via `ansible-galaxy role init --init-path roles nodejs` and `molecule init scenario default`. Because NVM does not run a background daemon, no `handlers/main.yml` is required (unused `handlers/` and `files/` directories from scaffolding will be cleaned up if empty). Ordering `packages.yml` before `permissions.yml` and `symlinks.yml` guarantees that every binary installed by Node.js, global npm packages, or Corepack receives normalized shared permissions and is atomically linked into `nodejs_symlink_dir` in a single pass.

## Task Execution Flow Design

1. **`tasks/main.yml`**:
   - Assert `ansible_facts['os_family'] in ['Debian', 'RedHat']`.
   - Include `vars/{{ ansible_facts['os_family'] }}.yml`.
   - Include `tasks/validate.yml` before altering packages or files.
   - Include `tasks/prerequisites.yml`.
   - Include `tasks/nvm.yml`.
   - Include `tasks/versions.yml`.
   - Include `tasks/packages.yml`.
   - Include `tasks/permissions.yml`.
   - Include `tasks/symlinks.yml` when `nodejs_manage_symlinks | bool`.
   - Include `tasks/profile.yml` when `(nodejs_configure_profile | bool) or (nodejs_configure_interactive_shells | bool)`.

2. **Key Idempotency & Safety Mechanics**:
   - `tasks/nvm.yml`: `ansible.builtin.git` at `nodejs_nvm_dir` pinned to `nodejs_nvm_version` (`changed=0` when already at tag; preserves `versions/` and `alias/` on upgrades).
   - `tasks/versions.yml`: Local-first `nvm version` check when `nodejs_upgrade_versions: false`; remote-vs-local check when `true`; explicit resolved-version check against `_nodejs_resolved_default` before `nvm uninstall`; `{{ nodejs_nvm_dir }}/current` symlink updated via `ansible.builtin.file`.
   - `tasks/packages.yml`: Single `npm list -g --depth=0 --json` inspection before installing/updating/uninstalling global packages; Corepack checks `current/bin/corepack` and installs via npm if unbundled (Node 25+), then runs `corepack enable --install-directory "{{ nodejs_nvm_dir }}/current/bin"` only if shims are missing.
   - `tasks/permissions.yml`: Uses `find` filters targeting only entries missing the desired owner/group/mode so repeated runs report `changed=0` without slow recursive writes.
   - `tasks/symlinks.yml`: Inspects all executables in `{{ nodejs_nvm_dir }}/current/bin/`, checks for unmanaged collisions in `{{ nodejs_symlink_dir }}` (failing fast when `nodejs_force_symlinks: false`), creates/updates symlinks to `{{ nodejs_nvm_dir }}/current/bin/<name>`, and prunes stale symlinks pointing into `{{ nodejs_nvm_dir }}/` whose target no longer exists.

## Complexity Tracking

No Constitution violations exist.
