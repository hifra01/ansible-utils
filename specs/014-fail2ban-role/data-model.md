# Data Model: Fail2ban Intrusion Prevention Role (`fail2ban`)

**Feature**: `014-fail2ban-role`
**Date**: 2026-12-28

## Entities & Configuration Schema

### 1. Global Fail2ban Policy (`[DEFAULT]` in `/etc/fail2ban/jail.d/99-fail2ban.local`)

| Field | Role Variable | Type | Default | Validation Rules |
|---|---|---|---|---|
| `bantime` | `fail2ban_bantime` | string \| int | `"10m"` | Non-empty; `-1` (permanent), integer `>= 1`, or valid positive Fail2ban duration string matching `^(-1\|([1-9][0-9]*[smhdwy]?\s*)+)$` |
| `findtime` | `fail2ban_findtime` | string \| int | `"10m"` | Non-empty; integer `>= 1` or valid positive Fail2ban duration string matching `^([1-9][0-9]*[smhdwy]?\s*)+$` (cannot be `-1`) |
| `maxretry` | `fail2ban_maxretry` | int | `5` | Integer `>= 1` (boolean rejected) |
| `ignoreip` | `fail2ban_ignoreip` | list[string] | `["127.0.0.1/8", "::1"]` | List of non-empty strings; rendered space-separated |
| `backend` | `fail2ban_backend` | string | `"systemd"` | Non-empty string (e.g., `systemd`, `auto`, `pyinotify`, `polling`) |
| `banaction` | `fail2ban_banaction` | string | `""` | Optional; omitted from rendered file when empty |

### 2. SSH Jail (`[sshd]` in `/etc/fail2ban/jail.d/99-fail2ban.local`)

| Field | Role Variable | Type | Default | Validation Rules |
|---|---|---|---|---|
| `enabled` | `fail2ban_sshd_enabled` | bool | `true` | Boolean |
| `port` | `fail2ban_sshd_port` | string \| int | `"ssh"` | Required non-empty string or integer `1..65535` when `fail2ban_sshd_enabled` is `true` |
| `bantime` | `fail2ban_sshd_bantime` | string \| int \| null | `""` | Optional; omitted when empty (inherits `[DEFAULT]`); same duration rules as `fail2ban_bantime` when set |
| `findtime` | `fail2ban_sshd_findtime` | string \| int \| null | `""` | Optional; omitted when empty (inherits `[DEFAULT]`); same duration rules as `fail2ban_findtime` when set |
| `maxretry` | `fail2ban_sshd_maxretry` | int \| null | `null` | Optional; omitted when `null`/empty (inherits `[DEFAULT]`); integer `>= 1` when set |

### 3. Custom Jails (`[<jail_name>]` in `/etc/fail2ban/jail.d/99-fail2ban.local`)

- **Role Variable**: `fail2ban_jails` (type: `dict`, default: `{}`)
- **Structure**: Mapping of jail name (`string`, non-empty, not `DEFAULT` or `sshd`) to a dictionary of Fail2ban key-value options (e.g., `enabled`, `port`, `filter`, `logpath`, `bantime`, `findtime`, `maxretry`, `backend`, `action`).
- **Validation Rules**:
  - `fail2ban_jails` must be a mapping.
  - Each jail value must be a mapping.
  - If `maxretry` is present in a custom jail, it must be an integer `>= 1`.
  - If `bantime` is present in a custom jail, it must match valid Fail2ban bantime syntax.
  - If `findtime` is present in a custom jail, it must match valid Fail2ban findtime syntax.

### 4. Service & OS Metadata

| Field | Variable | Location | Value |
|---|---|---|---|
| Service name | `fail2ban_service_name` | `vars/Debian.yml`, `vars/RedHat.yml` | `"fail2ban"` |
| Packages (Debian) | `fail2ban_packages` | `vars/Debian.yml` | `["fail2ban", "python3-systemd"]` |
| Packages (RedHat) | `fail2ban_packages` | `vars/RedHat.yml` | `["fail2ban", "fail2ban-systemd"]` |
| Config drop-in path | `fail2ban_config_file` | `defaults/main.yml` | `"/etc/fail2ban/jail.d/99-fail2ban.local"` |
| Service enabled | `fail2ban_service_enabled` | `defaults/main.yml` | `true` |
| Service state | `fail2ban_service_state` | `defaults/main.yml` | `"started"` (allowed: `started`, `stopped`) |

## State Transitions

1. **Pre-flight Validation**: Verify OS family ∈ `{Debian, RedHat}` and validate all input variables → abort with clear error if any check fails (no host modifications).
2. **Package & Repo Setup**: Load `vars/{{ ansible_os_family }}.yml` → ensure OS repos (EPEL on RedHat; APT cache on Debian) and install `fail2ban_packages`.
3. **Configuration Management**: Render `/etc/fail2ban/jail.d/99-fail2ban.local` from Jinja2 template (`0644`, `root:root`) → on change, notify `"validate and reload fail2ban"`.
4. **Service Management**: Ensure `fail2ban` service matches `fail2ban_service_enabled` and `fail2ban_service_state`.
5. **Validated Reload (Handler)**: On config change, execute `fail2ban-client -t`; if valid and `fail2ban_service_state == 'started'`, reload `fail2ban`.
