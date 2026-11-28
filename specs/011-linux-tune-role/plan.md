# Implementation Plan: Linux Server Kernel and Resource Limits Tuning Role (`linux_tune`)

**Branch**: `011-linux-tune-role` | **Date**: 2026-11-28 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/011-linux-tune-role/spec.md`

## Summary

Create a new `hifra01.utils.linux_tune` Ansible role under `roles/linux_tune/` that declaratively tunes Linux kernel parameters (`fs.file-max`, `vm.*`, TCP/IP security and keepalives, socket buffers/backlogs/TIME_WAIT, and `nf_conntrack` settings) via `/etc/sysctl.d/99-zz-linux-tune.conf`, persists `nf_conntrack` module loading via `/etc/modules-load.d/linux-tune.conf`, and manages PAM user/root `nproc` and `nofile` resource limits via `/etc/security/limits.d/99-linux-tune.conf` across Debian-family (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`) and RedHat-family (`Rocky Linux 8`, `Rocky Linux 9`, `Rocky Linux 10`) systems.

The role isolates all changes in dedicated drop-in files (never altering vendor `/etc/sysctl.conf` or `/etc/security/limits.conf`), ensures `99-zz-` precedence over `99-sysctl.conf` across reboots, reloads system sysctl configurations (`sysctl --system`) on drop-in changes or removal, syncs drifted runtime `/proc/sys` keys cleanly with container-safe `linux_tune_sysctl_strict: false` tolerance, and runs comprehensive pre-flight validation before modifying host files or live kernel settings.

## Technical Context

**Language/Version**: YAML / Ansible (`ansible-core >= 2.21.0`, tested with Python 3.9-3.14)

**Primary Dependencies**:
- `ansible.builtin` (`assert`, `include_vars`, `include_tasks`, `apt`, `package`, `template`, `copy`, `file`, `stat`, `command`, `set_fact`, `meta`)
- `community.general >= 9.0.0` (`community.general.modprobe`) already declared in `galaxy.yml`
- Target host packages isolated in `vars/<os_family>.yml`: `procps` / `procps-ng`, `kmod`, and `libpam-modules` / `pam`

**Storage**:
- Managed kernel parameter drop-in (`linux_tune_sysctl_file`, default `/etc/sysctl.d/99-zz-linux-tune.conf`)
- Managed boot-time kernel module drop-in (`linux_tune_modules_load_file`, default `/etc/modules-load.d/linux-tune.conf`)
- Managed PAM resource limits drop-in (`linux_tune_limits_file`, default `/etc/security/limits.d/99-linux-tune.conf`)

**Testing**: `yamllint .`, `ansible-lint`, and `molecule test` (`molecule-plugins[docker]`) across all 8 CI matrix distributions (`ubuntu2204`, `ubuntu2404`, `ubuntu2604`, `debian12`, `debian13`, `rockylinux10`, `rockylinux9`, `rockylinux8`) in privileged systemd Docker containers

**Target Platform**: Debian family (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`) and RedHat family (`Rocky Linux 10`, `Rocky Linux 9`, `Rocky Linux 8`, `AlmaLinux`, `RHEL`)

**Project Type**: Ansible Collection role (`hifra01.utils.linux_tune`)

**Performance Goals**: Single-host convergence in `< 15s` (excluding initial package cache update); strict `changed=0` on repeated runs across all toggle combinations

**Constraints**:
- Must pass `yamllint .` (2-space indent, max 160 chars, quoted octal modes, `true`/`false` booleans) and `ansible-lint` with zero errors
- Must use `ansible_facts['os_family']` for `ansible-core >= 2.21` compatibility
- Must work cleanly on Rocky Linux 8 (Python 3.9 `raw` bootstrap in Molecule `prepare.yml`, letting `dnf` respawn on platform-python)
- Must handle containerized Docker `/proc/sys` namespaces and `/lib/modules`-less kernels gracefully when `linux_tune_sysctl_strict: false` while enforcing strict failures when `linux_tune_sysctl_strict: true`

**Scale/Scope**: New Ansible role (`roles/linux_tune/`), Molecule default scenario (`molecule.yml`, `prepare.yml`, `converge.yml`, `verify.yml`), CI workflow registration in `.github/workflows/ci.yml` (4 required locations), and documentation updates in `AGENTS.md` and `README.md`

## Constitution Check

*GATE: Evaluated before Phase 0 research and re-verified after Phase 1 design.*

| Principle | Pre-Design | Post-Design | Verification Notes |
|---|---|---|---|
| **I. Spec-Driven Role Development** | PASS | PASS | Followed `speckit-specify` -> `speckit-clarify` (4 clarifications recorded) -> `speckit-plan` in `specs/011-linux-tune-role/` before any scaffolding or role code. |
| **II. Official CLI Scaffolding & Role Isolation** | PASS | PASS | Role and Molecule scenario will be scaffolded via `ansible-galaxy role init --init-path roles linux_tune` and `molecule init scenario default` before customization. No edits under `.specify/scripts/`, `.specify/templates/`, or `.ansible/`. |
| **III. Multi-OS Portability & Variable Discipline** | PASS | PASS | Supports `Debian` and `RedHat` families; starts `tasks/main.yml` with an `ansible.builtin.assert` platform guard; all public variables prefixed with `linux_tune_`; OS-specific packages isolated in `vars/Debian.yml` and `vars/RedHat.yml`; internal facts/registers prefixed with `_linux_tune_`; all included loops define `loop_control.loop_var`. |
| **IV. Idempotency & Strict Ansible/YAML Hygiene** | PASS | PASS | Uses FQCNs exclusively, descriptive imperative task names, quoted octal modes (`'0644'`), `true`/`false` booleans, explicit `changed_when`/`failed_when` on `sysctl` inspection/apply `command` tasks, whitespace normalization for `/proc/sys` vector comparison, and `listen: "reload system sysctl"` handler. |
| **V. Linter & Multi-Distro Molecule Verification** | PASS | PASS | Full Molecule scenario (`molecule.yml`, `prepare.yml` with RHEL 8 `python39` bootstrap + baseline `/etc/sysctl.conf` seeding, `converge.yml` using `hifra01.utils.linux_tune`, `verify.yml` testing drop-ins, `99-zz-` precedence, PAM `ulimit`, live drift self-healing, safety assertions, `null` omission, and disable rollback) across all 8 CI distros + `yamllint .` and `ansible-lint`. |
| **CI Matrix & Documentation Constraints** | PASS | PASS | Plan includes registering `linux_tune` in all 4 locations of `.github/workflows/ci.yml`, writing `roles/linux_tune/README.md`, updating `roles/linux_tune/meta/main.yml`, and adding `linux_tune` to the roles tables in `AGENTS.md` and `README.md`. |

## Project Structure

### Documentation (this feature)

```text
specs/011-linux-tune-role/
├── plan.md                  # This file (/speckit-plan output)
├── research.md              # Phase 0 technical research & module decisions
├── data-model.md            # Phase 1 entity schemas, defaults & transition matrix
├── quickstart.md            # Phase 1 validation & runnable test guide
├── contracts/
│   └── role-interface.md    # Phase 1 public defaults, OS vars, templates & failure contracts
├── checklists/
│   └── requirements.md      # Spec quality checklist (/speckit-specify output)
└── tasks.md                 # Phase 2 task breakdown (/speckit-tasks output - not created here)
```

### Source Code (repository root)

```text
.github/
└── workflows/
    └── ci.yml                             # Register linux_tune in all 4 matrix/filter locations
AGENTS.md                                  # Add linux_tune to the Roles table
README.md                                  # Add linux_tune to Included Roles table
roles/
└── linux_tune/
    ├── README.md                          # Role documentation, variables table, tuning notes, examples
    ├── defaults/
    │   └── main.yml                       # User-tunable linux_tune_* default variables
    ├── handlers/
    │   └── main.yml                       # "reload system sysctl" listener
    ├── meta/
    │   └── main.yml                       # Galaxy metadata (platforms: Debian, Ubuntu, EL 8/9/10; tags)
    ├── tasks/
    │   ├── main.yml                       # Platform guard, OS vars load, validate, packages, sysctl/limits dispatch, flush_handlers
    │   ├── validate.yml                   # Build effective sysctl/limits maps, validate ranges, vectors & cross-key constraints
    │   ├── packages.yml                   # Install OS-specific sysctl/kmod/PAM packages when subsystems are enabled
    │   ├── sysctl.yml                     # Manage modules-load, modprobe nf_conntrack, sysctl drop-in & runtime drift sync
    │   └── limits.yml                     # Manage /etc/security/limits.d/99-linux-tune.conf drop-in or removal
    ├── templates/
    │   ├── sysctl.conf.j2                 # Categorized sysctl drop-in template (omits null/empty keys)
    │   └── limits.conf.j2                 # PAM limits drop-in template (*, root, custom domains & extra entries)
    ├── tests/
    │   ├── inventory
    │   └── test.yml
    ├── vars/
    │   ├── Debian.yml                     # Debian/Ubuntu package lists (procps, kmod, libpam-modules)
    │   └── RedHat.yml                     # RedHat/Rocky package lists (procps-ng, kmod, pam)
    └── molecule/
        └── default/
            ├── molecule.yml               # Docker privileged systemd baseline for 8-distro matrix
            ├── prepare.yml                # RHEL 8 python39 bootstrap + seed /etc/sysctl.conf & /etc/security/limits.conf
            ├── converge.yml               # Converge hifra01.utils.linux_tune with baseline + extra entries
            └── verify.yml                 # Assert drop-ins, 99-zz- precedence, PAM ulimit, drift sync, safety & rollback
```

**Structure Decision**: Follows the standard `hifra01.utils` modular role layout (`validate.yml`, `packages.yml`, `sysctl.yml`, `limits.yml`) initialized via `ansible-galaxy role init --init-path roles linux_tune` and `molecule init scenario default`. Separating pre-flight validation, package management, sysctl/conntrack management, and PAM limits management keeps each concern independent, idempotent, and cleanly testable across both enabled and disabled states.

## Task Execution Flow Design

1. **`tasks/main.yml`**:
   - Assert `ansible_facts['os_family'] in ['Debian', 'RedHat']` at line 1.
   - Include `vars/{{ ansible_facts['os_family'] }}.yml`.
   - Include `tasks/validate.yml` (always runs before any host modifications).
   - Include `tasks/packages.yml` when `(linux_tune_sysctl_enabled | bool) or (linux_tune_limits_enabled | bool)`.
   - Include `tasks/sysctl.yml`.
   - Include `tasks/limits.yml`.
   - Run `ansible.builtin.meta: flush_handlers` when `linux_tune_sysctl_apply | bool` so `"reload system sysctl"` executes immediately before the role completes.
2. **`tasks/validate.yml`**:
   - Validate control flags and file paths (`linux_tune_sysctl_file`, `linux_tune_modules_load_file`, `linux_tune_limits_file` absolute `.conf` paths not targeting `/etc/sysctl.conf` or `/etc/security/limits.conf`).
   - Build `_linux_tune_effective_sysctl` from enabled category dictionaries (`memory`, `network_security`, `network_performance`, `conntrack`), overlay `linux_tune_sysctl_extra`, and strip entries whose value is `none` or `""`.
   - Build `_linux_tune_effective_limits` from `linux_tune_limits_domains` + `linux_tune_limits_extra`.
   - Assert valid numeric ranges (`swappiness`, `dirty_ratio`, `dirty_background_ratio < dirty_ratio`, `tcp_synack_retries`, `tcp_rfc1337`, `tcp_tw_reuse`), valid port range (`ip_local_port_range`), valid 3-integer vectors (`tcp_rmem`, `tcp_wmem`, and non-empty `tcp_mem`/`udp_mem`), `rmem_default <= rmem_max`, `wmem_default <= wmem_max`, valid PAM entries (`type`, `item`, `soft <= hard`), and numeric `nofile <= fs.file-max`.
3. **`tasks/packages.yml`**:
   - Compute `_linux_tune_required_packages` from `linux_tune_sysctl_packages` (when `linux_tune_sysctl_enabled`) and `linux_tune_limits_packages` (when `linux_tune_limits_enabled`).
   - Update `apt` cache (`cache_valid_time: 3600`, `retries: 3`, `delay: 5`) on `Debian` family when packages are required.
   - Install `_linux_tune_required_packages` via `ansible.builtin.package` (`retries: 3`, `delay: 5`).
4. **`tasks/sysctl.yml`**:
   - When `linux_tune_sysctl_enabled | bool`:
     - If `linux_tune_conntrack_enabled | bool`: write `linux_tune_modules_load_file` (`nf_conntrack`, mode `'0644'`), stat `/sys/module/nf_conntrack`, and load `nf_conntrack` via `community.general.modprobe` if absent (respecting `linux_tune_sysctl_strict`). Else ensure `linux_tune_modules_load_file` is absent.
     - Render `templates/sysctl.conf.j2` to `linux_tune_sysctl_file` (mode `'0644'`, `owner: root`, `group: root`), notifying `"reload system sysctl"` when `linux_tune_sysctl_apply | bool`.
     - When `linux_tune_sysctl_apply | bool`: read live `/proc/sys` values (`changed_when: false`), normalize whitespace, detect drifted writable keys (or missing/unwritable keys when `linux_tune_sysctl_strict: true`), and run `sysctl -w` only for drifted writable keys.
   - When `not (linux_tune_sysctl_enabled | bool)`:
     - Ensure `linux_tune_sysctl_file` is absent (notifying `"reload system sysctl"` if removed and `linux_tune_sysctl_apply | bool`) and ensure `linux_tune_modules_load_file` is absent.
5. **`tasks/limits.yml`**:
   - When `linux_tune_limits_enabled | bool`: render `templates/limits.conf.j2` to `linux_tune_limits_file` (mode `'0644'`, `owner: root`, `group: root`).
   - When `not (linux_tune_limits_enabled | bool)`: ensure `linux_tune_limits_file` is absent.
6. **`handlers/main.yml`**:
   - Handler `listen: "reload system sysctl"` runs `sysctl --system` (if `linux_tune_sysctl_strict`) or `sysctl -e --system` (tolerating container namespace restrictions when non-strict) whenever `linux_tune_sysctl_apply | bool`.

## Complexity Tracking

No Constitution violations exist.
