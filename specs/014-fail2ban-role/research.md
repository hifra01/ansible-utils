# Research: Fail2ban Intrusion Prevention Role (`fail2ban`)

**Feature**: `014-fail2ban-role`
**Date**: 2026-12-28

## 1. Configuration Drop-In Precedence Across Distributions

- **Decision**: Render all role-managed Fail2ban settings into a single high-priority drop-in file `/etc/fail2ban/jail.d/99-fail2ban.local` (mode `'0644'`, owner `root:root`), leaving vendor `/etc/fail2ban/jail.conf` and distribution drop-in files untouched.
- **Rationale**: Fail2ban loads configuration in the order `jail.conf` → `jail.d/*.conf` → `jail.local` → `jail.d/*.local` (alphabetically within `jail.d/`). Modern Debian/Ubuntu packages ship `/etc/fail2ban/jail.d/defaults-debian.conf` (enabling `sshd` and setting `backend = systemd`), and RedHat/Rocky EPEL packages ship `/etc/fail2ban/jail.d/00-firewalld.conf` and `00-systemd.conf`. Placing operator settings in `/etc/fail2ban/jail.d/99-fail2ban.local` guarantees operator choices (including disabling `sshd` or overriding `banaction`/`backend`) always win without conflicting with OS package upgrades.
- **Alternatives considered**:
  - Managing `/etc/fail2ban/jail.local` only: Rejected because distribution `jail.d/*.conf` files can override `jail.local` depending on Fail2ban version and section merging order.
  - Managing separate files per jail under `jail.d/`: Rejected for v1 because removing a custom jail from `fail2ban_jails` would require tracking and pruning orphan files; a single managed `99-fail2ban.local` template cleanly reflects additions, updates, and removals idempotently.

## 2. Log Backend & Minimal/Containerized Host Compatibility

- **Decision**: Default `fail2ban_backend` to `"systemd"` and install OS-specific systemd journal Python bindings (`python3-systemd` on Debian-family; `fail2ban-systemd` via `fail2ban` metapackage on RedHat-family).
- **Rationale**: Debian 12/13, Ubuntu 24.04/26.04, and minimal Rocky Linux 8/9/10 hosts often omit `rsyslog`, meaning `/var/log/auth.log` or `/var/log/secure` does not exist. With `backend = systemd`, Fail2ban reads `sshd` events directly from the systemd journal, allowing the `sshd` jail to start and operate reliably on both bare-metal/VM hosts and systemd Molecule containers. Operators can still override `fail2ban_backend` (e.g., `"auto"`, `"pyinotify"`, `"polling"`) when needed.
- **Alternatives considered**:
  - Defaulting to `backend = auto`: Rejected because on minimal Debian 12/13 or Ubuntu 24.04+ systems without `python3-systemd` or `/var/log/auth.log`, `auto` falls back to file polling and fails to start the `sshd` jail (`Have not found any log file for sshd jail`).

## 3. Package Management & EPEL on RedHat-Family Systems

- **Decision**: Isolate OS-specific package lists in `vars/Debian.yml` (`fail2ban`, `python3-systemd`) and `vars/RedHat.yml` (`fail2ban`, `fail2ban-systemd`), and install `epel-release` before Fail2ban packages in `tasks/setup-RedHat.yml` (matching existing `nginx` and `php` roles). Update APT cache (`cache_valid_time: 3600`) in `tasks/setup-Debian.yml`.
- **Rationale**: Fail2ban is not in Rocky Linux BaseOS/AppStream repositories and is distributed via EPEL across Rocky 8, 9, and 10. Using `ansible.builtin.package` (or `dnf`/`apt` per OS task file) with retry logic on EPEL installation follows established patterns in `hifra01.utils` and handles Rocky 8's Python 3.9 interpreter compatibility cleanly.
- **Alternatives considered**:
  - Installing Fail2ban from source or PyPI: Rejected because OS packages provide systemd unit files, logrotate rules, SELinux policies on RHEL, and security updates.

## 4. Firewall Ban Action Handling

- **Decision**: Omit `banaction` from `[DEFAULT]` when `fail2ban_banaction` is empty (`""`, default), preserving each distribution's native default (`firewallcmd-rich-rules` via `00-firewalld.conf` on Rocky; `iptables-multiport` or `nftables-multiport` on Debian/Ubuntu). Render `banaction = {{ fail2ban_banaction }}` only when explicitly set.
- **Rationale**: Forcing a single firewall backend across heterogeneous Debian/Ubuntu and RHEL/Rocky fleets risks breaking hosts running `ufw`, `firewalld`, `nftables`, or `iptables`. Keeping the native default while supporting an explicit override aligns with user clarification Q3 and avoids unwanted firewall package side effects.
- **Alternatives considered**:
  - Standardizing on `nftables-multiport` or `iptables-multiport`: Rejected because it conflicts with `firewalld` on Rocky Linux and `ufw` on Ubuntu.

## 5. Configuration Validation Before Service Reload

- **Decision**: Group handler tasks under `listen: "validate and reload fail2ban"`: first run `fail2ban-client -t` (`changed_when: false`), then reload the `fail2ban` systemd service (`when: fail2ban_service_state == 'started'`).
- **Rationale**: Satisfies Constitution Principle IV ("Service configuration handlers MUST validate configuration before reloading or restarting, grouped via `listen:`") and matches `roles/nginx/handlers/main.yml`. `fail2ban-client -t` parses and validates the complete configuration hierarchy without disrupting the running daemon.
- **Alternatives considered**:
  - Direct `service: state: reloaded` without validation: Rejected as a Constitution Principle IV violation.

## 6. Duration & Input Pre-Flight Validation

- **Decision**: Validate operator inputs in `tasks/validate.yml` before package installation or file edits:
  - `fail2ban_maxretry` (and `fail2ban_sshd_maxretry` when set, plus any `maxretry` in `fail2ban_jails`) must be an integer `>= 1`.
  - `fail2ban_bantime` and `fail2ban_findtime` (and per-jail overrides when set) must be non-empty strings or integers matching valid Fail2ban duration syntax (e.g., `-1` for permanent `bantime`, positive integer seconds, or time unit expressions such as `10m`, `1h`, `1d`, `1w`, `30s`).
  - `fail2ban_sshd_port` must be a non-empty string or positive port integer (`1..65535`) when `fail2ban_sshd_enabled` is `true`.
  - `fail2ban_ignoreip` must be a list of non-empty strings.
  - `fail2ban_service_state` must be in `['started', 'stopped']`.
  - `fail2ban_jails` must be a mapping (dictionary).
- **Rationale**: Catches misconfigurations immediately before any system state changes (FR-002, SC-005).
- **Alternatives considered**:
  - Relying solely on `fail2ban-client -t`: Rejected because it would only catch errors *after* writing configuration files to disk, violating fail-fast pre-flight validation.
