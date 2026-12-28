# Implementation Plan: Fail2ban Intrusion Prevention Role (`fail2ban`)

**Branch**: `014-fail2ban-role` | **Date**: 2026-12-28 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/014-fail2ban-role/spec.md`

## Summary

Create a multi-OS Ansible role `hifra01.utils.fail2ban` that installs Fail2ban (including EPEL setup on RedHat-family hosts and systemd journal bindings), configures global ban/retry defaults and the `sshd` jail via a high-priority drop-in file (`/etc/fail2ban/jail.d/99-fail2ban.local`), validates configuration with `fail2ban-client -t` before reloading, enforces pre-flight input validation, and passes `yamllint`, `ansible-lint`, and Molecule verification across all 8 CI matrix distributions.

## Technical Context

**Language/Version**: Ansible (`ansible-core >= 2.21.0`), YAML, Jinja2 templates

**Primary Dependencies**: `ansible.builtin`, `ansible.posix >= 1.5.0`, `community.general >= 9.0.0`, OS packages (`fail2ban`, `python3-systemd` on Debian; `epel-release`, `fail2ban`, `fail2ban-systemd` on RedHat)

**Storage**: File-based configuration (`/etc/fail2ban/jail.d/99-fail2ban.local`)

**Testing**: `yamllint`, `ansible-lint`, Molecule (`molecule >= 26.8.0`, `molecule-plugins[docker] >= 26.7.15`) via `./test-matrix.sh -r fail2ban`

**Target Platform**: Linux servers with systemd — Debian family (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`) and RedHat family (`Rocky Linux 8`, `Rocky Linux 9`, `Rocky Linux 10`)

**Project Type**: Ansible Collection role (`hifra01.utils.fail2ban`)

**Performance Goals**: Single-pass idempotent converge with 0 changed tasks on repeat runs

**Constraints**: Must not modify vendor `/etc/fail2ban/jail.conf`; must validate configuration (`fail2ban-client -t`) before reloading; must support Rocky 8 Python 3.9 bootstrap in Molecule `prepare.yml`; must preserve native OS firewall `banaction` unless explicitly overridden

**Scale/Scope**: Single reusable role under `roles/fail2ban/` plus CI matrix registration in `.github/workflows/ci.yml` and role catalog entry in `AGENTS.md`

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle / Gate | Requirement | Plan Compliance | Status |
|---|---|---|---|
| I. Spec-Driven Role Development | Spec, Clarify, Plan, Tasks, Analyze before coding | `spec.md` created & clarified (`014-fail2ban-role`); plan & design artifacts complete | PASS |
| II. Official CLI Scaffolding & Role Isolation | Scaffold with `ansible-galaxy role init --init-path roles fail2ban` and `molecule init scenario default` | Implementation tasks will run official CLI scaffolding commands; no hand-crafted skeletons | PASS |
| III. Multi-OS Portability & Variable Discipline | Debian + RedHat support, platform `assert`, `fail2ban_` var prefix, OS vars in `vars/<os_family>.yml`, `loop_var` on included loops | `tasks/main.yml` platform guard, `vars/Debian.yml` & `vars/RedHat.yml`, all vars prefixed `fail2ban_` | PASS |
| IV. Idempotency & Strict Ansible/YAML Hygiene | FQCNs, named tasks, SPDX headers, quoted modes, `changed_when` on commands, validate-before-reload handlers via `listen:` | Handler validates via `fail2ban-client -t` before reload under `listen: "validate and reload fail2ban"` | PASS |
| V. Linter & Multi-Distro Molecule Verification | `yamllint .`, `ansible-lint`, Molecule across all 8 CI distros, RHEL 8 Python 3.9 bootstrap in `prepare.yml` | Baseline Docker systemd `molecule.yml`, RHEL 8 bootstrap in `prepare.yml`, assertions in `verify.yml`, full 8-distro run | PASS |
| Documentation & CI Registration | `README.md`, `meta/main.yml`, `AGENTS.md` roles table, `.github/workflows/ci.yml` (all 4 locations) | All documentation and CI registration steps explicitly planned | PASS |

**Post-Design Re-Check**: All Phase 1 artifacts (`research.md`, `data-model.md`, `contracts/role-interface.md`, `quickstart.md`) satisfy every Constitution gate with zero violations.

## Project Structure

### Documentation (this feature)

```text
specs/014-fail2ban-role/
├── spec.md                       # Feature specification (clarified)
├── plan.md                       # This file (/speckit-plan output)
├── research.md                   # Phase 0 research & technical decisions
├── data-model.md                 # Phase 1 entity & validation schema
├── quickstart.md                 # Phase 1 validation & test runbook
├── checklists/
│   └── requirements.md           # Spec quality checklist
├── contracts/
│   └── role-interface.md         # Public role variable & state contract
└── tasks.md                      # Phase 2 output (/speckit-tasks - not created yet)
```

### Source Code (repository root)

```text
roles/fail2ban/
├── README.md                     # Role documentation, variables table, examples
├── defaults/
│   └── main.yml                  # User-tunable fail2ban_* defaults
├── vars/
│   ├── Debian.yml                # Debian/Ubuntu packages & service name
│   └── RedHat.yml                # Rocky/RHEL packages & service name
├── tasks/
│   ├── main.yml                  # Platform guard, include_vars, dispatch to focused task files
│   ├── validate.yml              # Pre-flight input validation (bantime, findtime, maxretry, port, jails, service state)
│   ├── setup-Debian.yml          # APT cache update & package installation
│   ├── setup-RedHat.yml          # EPEL repo & package installation
│   ├── configure.yml             # Render /etc/fail2ban/jail.d/99-fail2ban.local
│   └── service.yml               # Manage fail2ban systemd service state & boot enablement
├── handlers/
│   └── main.yml                  # Validate (fail2ban-client -t) and reload fail2ban via listen:
├── templates/
│   └── 99-fail2ban.local.j2      # Jinja2 template for [DEFAULT], [sshd], and custom jails
├── meta/
│   └── main.yml                  # Galaxy metadata, platforms, tags
├── tests/                        # Generated by ansible-galaxy role init
└── molecule/
    └── default/
        ├── molecule.yml          # Docker systemd driver baseline
        ├── prepare.yml           # RHEL 8 Python 3.9 bootstrap
        ├── converge.yml          # Apply hifra01.utils.fail2ban with test vars
        └── verify.yml            # Assert package, service, drop-in file, fail2ban-client status/get, validation failure

.github/workflows/ci.yml          # Register fail2ban in all 4 locations
AGENTS.md                         # Add fail2ban to Roles table
```

**Structure Decision**: Follows the standard `hifra01.utils` collection role layout (`roles/fail2ban/`) with OS-family dispatch (`vars/Debian.yml`, `vars/RedHat.yml`, `tasks/setup-Debian.yml`, `tasks/setup-RedHat.yml`), modular task files (`validate.yml`, `configure.yml`, `service.yml`), a single drop-in template (`templates/99-fail2ban.local.j2`), and a Docker systemd Molecule scenario (`molecule/default/`).

## Complexity Tracking

No Constitution violations — no complexity justifications required.
