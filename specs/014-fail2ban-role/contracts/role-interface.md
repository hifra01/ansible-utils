# Role Interface Contract: `hifra01.utils.fail2ban`

**Feature**: `014-fail2ban-role`
**Date**: 2026-12-28

## Invocation Contract

```yaml
- name: Configure Fail2ban intrusion prevention
  hosts: servers
  become: true
  roles:
    - role: hifra01.utils.fail2ban
      vars:
        fail2ban_bantime: "1h"
        fail2ban_findtime: "10m"
        fail2ban_maxretry: 3
        fail2ban_sshd_port: "2222"
        fail2ban_ignoreip:
          - "127.0.0.1/8"
          - "::1"
          - "10.0.0.0/8"
```

## Public Variables (`defaults/main.yml`)

| Variable | Type | Default | Description |
|---|---|---|---|
| `fail2ban_config_file` | `string` | `"/etc/fail2ban/jail.d/99-fail2ban.local"` | Managed drop-in configuration path |
| `fail2ban_bantime` | `string \| int` | `"10m"` | Global ban duration (`-1` for permanent, integer seconds, or Fail2ban time string) |
| `fail2ban_findtime` | `string \| int` | `"10m"` | Global time window for counting failed attempts |
| `fail2ban_maxretry` | `int` | `5` | Global maximum failed attempts before banning (`>= 1`) |
| `fail2ban_ignoreip` | `list[string]` | `["127.0.0.1/8", "::1"]` | IP addresses, CIDRs, or hostnames exempt from banning |
| `fail2ban_backend` | `string` | `"systemd"` | Log monitoring backend (`systemd`, `auto`, `pyinotify`, `polling`) |
| `fail2ban_banaction` | `string` | `""` | Optional firewall ban action override (omitted when empty to keep OS default) |
| `fail2ban_sshd_enabled` | `bool` | `true` | Enable or disable the default `sshd` jail |
| `fail2ban_sshd_port` | `string \| int` | `"ssh"` | SSH port(s) monitored by the `sshd` jail (e.g., `"ssh"`, `"2222"`, `"ssh,2222"`) |
| `fail2ban_sshd_bantime` | `string \| int` | `""` | Optional `sshd`-specific ban duration override |
| `fail2ban_sshd_findtime` | `string \| int` | `""` | Optional `sshd`-specific find time override |
| `fail2ban_sshd_maxretry` | `int \| null` | `null` | Optional `sshd`-specific max retry override |
| `fail2ban_jails` | `dict` | `{}` | Optional additional custom jails (`{ jail_name: { option: value } }`) |
| `fail2ban_service_enabled` | `bool` | `true` | Enable Fail2ban service at boot |
| `fail2ban_service_state` | `string` | `"started"` | Desired Fail2ban service state (`started` or `stopped`) |

## System State Guarantees

- **Managed file**: `/etc/fail2ban/jail.d/99-fail2ban.local` (`0644`, `root:root`, Ansible-managed header).
- **Untouched vendor files**: `/etc/fail2ban/jail.conf` and distro-shipped `/etc/fail2ban/jail.d/*.conf` are never modified.
- **Validation**: `fail2ban-client -t` MUST succeed before any service reload triggered by configuration changes.
- **Idempotency**: Consecutive runs with identical variables MUST report `changed=0`.
- **Platform Guard**: Fails immediately with an assertion error on OS families outside `['Debian', 'RedHat']`.
