# Implementation Plan: Cloudflare Origin Firewall Role (`cloudflare_firewall`)

**Branch**: `015-cloudflare-firewall-role` | **Date**: 2026-12-29 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/015-cloudflare-firewall-role/spec.md`

## Summary

Create a new `hifra01.utils.cloudflare_firewall` Ansible role under `roles/cloudflare_firewall/` that configures each supported Linux distribution's native firewall service—**UFW** on Ubuntu (`22.04`, `24.04`, `26.04`), **`nftables`** on Debian (`12`, `13`), and **`firewalld`** on RedHat-family (`Rocky Linux 8, 9, 10`, `AlmaLinux`, `RHEL`)—to enforce a default-deny inbound policy while permitting TCP ports `80` and `443` exclusively from Cloudflare's official IPv4 and IPv6 ranges (inspired by `Paul-Reed/cloudflare-ufw`).

The role stages SSH allow rules (default port `22` or custom port, with optional source CIDR restrictions) prior to firewall activation/reload, optionally allows inbound traffic from private IP ranges (defaulting to RFC 1918 CIDRs and all ports/protocols, with optional `cloudflare_firewall_private_ports` scoping), deploys an idempotent `/usr/local/sbin/cloudflare-firewall-update` script with a recurring `systemd` timer (`OnCalendar: "weekly"` by default) that safely aborts on unreachable/empty/malformed feeds, and uses backend-native ownership isolation (UFW rule comments, a dedicated `nftables` `cloudflare_firewall_input` chain + sets, and `firewalld` dedicated ipsets + custom SSH service) so manually added firewall rules are never modified or deleted.

## Technical Context

**Language/Version**: YAML / Ansible (`ansible-core >= 2.21.0`, tested with Python 3.9–3.14) and POSIX/Bash shell for the host updater script

**Primary Dependencies**:
- `ansible.builtin` (`assert`, `include_vars`, `include_tasks`, `package`, `template`, `file`, `lineinfile`, `command`, `systemd_service`, `set_fact`, `meta`)
- Target host packages isolated in `vars/<distribution|os_family>.yml`:
  - `vars/Ubuntu.yml`: `ufw`, `curl`
  - `vars/Debian.yml`: `nftables`, `curl`
  - `vars/RedHat.yml`: `firewalld`, `curl`
- Official Cloudflare IP endpoints: `https://www.cloudflare.com/ips-v4` and `https://www.cloudflare.com/ips-v6`

**Storage**:
- Shared: `/etc/cloudflare-firewall/config.env`, `/usr/local/sbin/cloudflare-firewall-update`, `/etc/systemd/system/cloudflare-firewall-update.service`, `/etc/systemd/system/cloudflare-firewall-update.timer`
- Debian (`nftables`): `/etc/nftables.conf` (append-only `include "/etc/nftables.d/*.nft"`), `/etc/nftables.d/cloudflare-firewall.nft`, `/etc/nftables.d/cloudflare-firewall-ips.nft`
- RedHat (`firewalld`): `/etc/firewalld/services/cloudflare-firewall-ssh.xml` and permanent `firewalld` ipsets/zone config under `/etc/firewalld/`

**Testing**: `yamllint .`, `ansible-lint`, and `molecule test` (`molecule-plugins[docker]`) across all 8 CI matrix distributions (`ubuntu2204`, `ubuntu2404`, `ubuntu2604`, `debian12`, `debian13`, `rockylinux10`, `rockylinux9`, `rockylinux8`)

**Target Platform**: Ubuntu (`22.04`, `24.04`, `26.04`), Debian (`12`, `13`), and RedHat-family (`Rocky Linux 8, 9, 10`, `AlmaLinux`, `RHEL`) running `systemd`

**Project Type**: Ansible Collection role (`hifra01.utils.cloudflare_firewall`)

**Performance Goals**: Single-host convergence within `<= 30s` (excluding package downloads); strict `changed=0` on second consecutive run across all 8 distributions

**Constraints**:
- Must pass `yamllint .` (2-space indent, max 160 chars, quoted octal modes, `true`/`false` booleans) and `ansible-lint` with zero errors
- Must use `ansible_facts[...]` for `ansible-core >= 2.21.0` compatibility
- Must avoid `ansible.posix.firewalld` on RedHat-family due to Rocky Linux 8 Python 3.9 vs `python3-firewall` (Python 3.6) binding incompatibility; use `firewall-cmd` directly
- Must never reset/flush the host firewall or alter pre-existing/manually added firewall rules

**Scale/Scope**: Single Ansible role (`roles/cloudflare_firewall/`), Molecule scenario (`roles/cloudflare_firewall/molecule/default/`), CI workflow registration in `.github/workflows/ci.yml` (4 required locations), and documentation updates in `AGENTS.md` and `README.md`

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Pre-Research | Post-Design | Verification Notes |
|---|---|---|---|
| **I. Spec-Driven Role Development** | PASS | PASS | Following `speckit-specify` → `speckit-clarify` → `speckit-plan` → `speckit-tasks` → `speckit-analyze` → `speckit-implement` in `specs/015-cloudflare-firewall-role/`. |
| **II. Official CLI Scaffolding & Role Isolation** | PASS | PASS | Role and Molecule scenario will be initialized via `ansible-galaxy role init --init-path roles cloudflare_firewall` and `molecule init scenario default`; `.ansible/` and `.specify/scripts\|templates/` stay untouched. |
| **III. Multi-OS Portability & Variable Discipline** | PASS | PASS | Supports `Debian` (Ubuntu + Debian) and `RedHat` families; `tasks/main.yml` starts with `ansible.builtin.assert`; all role vars prefixed `cloudflare_firewall_`; OS packages/services isolated in `vars/Ubuntu.yml`, `vars/Debian.yml`, `vars/RedHat.yml`; task loops declare `loop_control.loop_var`. |
| **IV. Idempotency & Strict Ansible/YAML Hygiene** | PASS | PASS | FQCNs everywhere, imperative task `name:`, quoted modes (`'0644'`, `'0755'`), `true`/`false` booleans, `changed_when` on all `command` tasks, `nft -c` validation before `nftables` load, handlers grouped via `listen:`. |
| **V. Linter & Multi-Distro Molecule Verification** | PASS | PASS | Molecule scenario verifies all 3 backends (`ufw`, `nftables`, `firewalld`), manual-rule preservation, custom SSH port, private IP allowlisting, simulated IP updates, empty-feed abort safety, and idempotency across all 8 CI distros plus `yamllint .` & `ansible-lint`. |
| **CI Matrix & Documentation Constraints** | PASS | PASS | Plan includes registering `cloudflare_firewall` in all 4 places in `.github/workflows/ci.yml`, writing `roles/cloudflare_firewall/README.md` and `meta/main.yml`, and updating the Roles tables in `AGENTS.md` and `README.md`. |

## Project Structure

### Documentation (this feature)

```text
specs/015-cloudflare-firewall-role/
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
    └── ci.yml                                   # Register cloudflare_firewall in all 4 matrix/filter locations
AGENTS.md                                        # Add cloudflare_firewall to the Roles table
README.md                                        # Add cloudflare_firewall to the Included Roles table
roles/
└── cloudflare_firewall/
    ├── README.md                                # Role documentation, variable reference, and playbook examples
    ├── defaults/
    │   └── main.yml                             # User-tunable cloudflare_firewall_* defaults
    ├── handlers/
    │   └── main.yml                             # Reload handlers ("reload firewalld", "reload systemd")
    ├── meta/
    │   └── main.yml                             # Galaxy metadata (platforms: Ubuntu, Debian, EL 8/9/10)
    ├── tasks/
    │   ├── main.yml                             # Platform guard, vars dispatch, install, backend config, updater/timer
    │   ├── validate.yml                         # Pre-flight validation of ports, CIDRs, URLs, and booleans
    │   ├── install.yml                          # OS-native firewall & curl package installation
    │   ├── backend-ufw.yml                      # Ubuntu UFW default policy, SSH staging, private IP & stale pruning
    │   ├── backend-nftables.yml                 # Debian nftables drop-in, chain/set reconciliation, service enable
    │   ├── backend-firewalld.yml                # RedHat firewalld ipsets, custom SSH service, rich rules, default ssh cleanup
    │   └── updater.yml                          # Deploy config.env, updater script, initial CF sync, systemd timer
    ├── templates/
    │   ├── config.env.j2                        # /etc/cloudflare-firewall/config.env
    │   ├── cloudflare-firewall-update.sh.j2     # /usr/local/sbin/cloudflare-firewall-update
    │   ├── cloudflare-firewall-update.service.j2# systemd oneshot service unit
    │   ├── cloudflare-firewall-update.timer.j2  # systemd recurring timer unit
    │   ├── nftables-cloudflare.nft.j2           # /etc/nftables.d/cloudflare-firewall.nft (Debian)
    │   └── firewalld-ssh-service.xml.j2         # /etc/firewalld/services/cloudflare-firewall-ssh.xml (RedHat)
    ├── tests/
    │   ├── inventory
    │   └── test.yml
    ├── vars/
    │   ├── Ubuntu.yml                           # backend: ufw, packages, service
    │   ├── Debian.yml                           # backend: nftables, packages, service
    │   └── RedHat.yml                           # backend: firewalld, packages, service
    └── molecule/
        └── default/
            ├── molecule.yml                     # Privileged systemd Docker container baseline
            ├── prepare.yml                      # RHEL 8 python39 bootstrap + pre-existing manual firewall rules
            ├── converge.yml                     # Apply hifra01.utils.cloudflare_firewall with SSH/private/CF config
            └── verify.yml                       # Assert active firewall, CF/SSH/private rules, manual rules, updater tests
```

**Structure Decision**: Follows the standard `hifra01.utils` modular role layout under `roles/cloudflare_firewall/`, initialized via `ansible-galaxy role init --init-path roles cloudflare_firewall` and `molecule init scenario default`. Splitting backend logic into `backend-ufw.yml`, `backend-nftables.yml`, and `backend-firewalld.yml` while sharing `validate.yml`, `install.yml`, and `updater.yml` keeps every backend self-contained, testable, and easy to maintain.

## Task Execution Flow Design

1. **Pre-Flight Platform Guard & Validation (`tasks/main.yml` → `tasks/validate.yml`)**:
   - Assert `ansible_facts['os_family'] in ['Debian', 'RedHat']`.
   - Validate all `cloudflare_firewall_*` variables (booleans, port bounds `1..65535`, CIDR formats via `ansible.utils.ipaddr` or regex/pure-Ansible assertions without extra collection deps, non-empty URLs and `OnCalendar` schedule).
   - Load distribution-specific vars via `first_found` (`Ubuntu.yml`, `Debian.yml`, `RedHat.yml`).
2. **Package Installation (`tasks/install.yml`)**:
   - Refresh APT cache on `Debian`-family if needed; install `cloudflare_firewall_packages`.
3. **Backend-Specific Firewall Configuration (`tasks/backend-{{ cloudflare_firewall_backend }}.yml`)**:
   - **UFW (`backend-ufw.yml`)**:
     - Ensure `/etc/default/ufw` `IPV6` matches `cloudflare_firewall_ipv6_enabled` if needed.
     - Set default incoming `deny` and outgoing `allow` (idempotently, without resetting).
     - Stage desired `cloudflare_firewall:ssh` rules first, then enable `ufw` service, then prune any stale `cloudflare_firewall:ssh` rules.
     - Reconcile `cloudflare_firewall:private` rules (add desired, prune stale).
   - **`nftables` (`backend-nftables.yml`)**:
     - Ensure `/etc/nftables.d` exists and `/etc/nftables.conf` includes `/etc/nftables.d/*.nft`.
     - Ensure `/etc/nftables.d/cloudflare-firewall-ips.nft` exists (stub empty sets on initial run prior to first sync) and render `/etc/nftables.d/cloudflare-firewall.nft` (with SSH & private rules staged before activating `policy drop`).
     - Validate config with `nft -c -f` and apply live atomic updates to `cloudflare_firewall_input` chain, sets, `chain input` `policy drop`, and single `cloudflare_firewall:jump` rule without flushing `chain input`.
     - Enable and start `nftables.service`.
   - **`firewalld` (`backend-firewalld.yml`)**:
     - Enable and start `firewalld.service`; detect active default zone.
     - Ensure role-owned ipsets (`cloudflare_firewall_cf_v4`, `cloudflare_firewall_cf_v6`, and SSH/private ipsets as needed) exist permanently.
     - Stage SSH access first (`cloudflare-firewall-ssh` custom service or SSH ipset rich rules), reload if changed, then remove OS-default `ssh` service only when `cloudflare_firewall_ssh_enabled: true` and (`cloudflare_firewall_ssh_port != 22` or `cloudflare_firewall_ssh_allowed_cidrs | length > 0`).
     - Reconcile private IP ipsets and rich rules, and Cloudflare web port rich rules referencing `cloudflare_firewall_cf_v4` / `cloudflare_firewall_cf_v6`.
     - Prune any stale role-owned rich rules/ipsets; reload `firewalld` only on change.
4. **Updater Deployment, Initial Cloudflare IP Sync & `systemd` Timer (`tasks/updater.yml`)**:
   - Create `/etc/cloudflare-firewall/`, deploy `/etc/cloudflare-firewall/config.env` and `/usr/local/sbin/cloudflare-firewall-update`.
   - Execute `/usr/local/sbin/cloudflare-firewall-update` with `changed_when: "'CHANGED' in _cloudflare_firewall_sync.stdout"`.
   - Deploy `cloudflare-firewall-update.service` and `cloudflare-firewall-update.timer`; enable/start timer when `cloudflare_firewall_auto_update_enabled: true`, disable/stop when `false`.

## Complexity Tracking

No constitution violations; no complexity exceptions required.
