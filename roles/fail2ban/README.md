# fail2ban

Install and configure Fail2ban with default SSH (`sshd`) brute-force protection.

## Supported Platforms

- **Debian family**: Ubuntu 22.04, Ubuntu 24.04, Ubuntu 26.04, Debian 12, Debian 13
- **RedHat family**: Rocky Linux 8, Rocky Linux 9, Rocky Linux 10 (AlmaLinux/RHEL compatible; installs `epel-release`)

## Requirements

- `ansible-core >= 2.21.0`
- Root/sudo privileges (`become: true`)
- Target host using `systemd`

## Role Variables

All variables are prefixed with `fail2ban_` and defined in `defaults/main.yml`.

| Variable | Default | Description |
|---|---|---|
| `fail2ban_config_file` | `"/etc/fail2ban/jail.d/99-fail2ban.local"` | High-priority managed drop-in configuration path |
| `fail2ban_bantime` | `"10m"` | Global ban duration (`-1` for permanent, integer seconds, or Fail2ban time string such as `1h`, `1d`) |
| `fail2ban_findtime` | `"10m"` | Global observation window for counting failed attempts |
| `fail2ban_maxretry` | `5` | Global maximum failed attempts allowed before banning (`>= 1`) |
| `fail2ban_ignoreip` | `["127.0.0.1/8", "::1"]` | IP addresses, CIDR ranges, or hostnames exempt from banning |
| `fail2ban_backend` | `"systemd"` | Log monitoring backend (`systemd`, `auto`, `pyinotify`, `polling`) |
| `fail2ban_banaction` | `""` | Optional firewall ban action override; leave empty to preserve OS distribution default |
| `fail2ban_sshd_enabled` | `true` | Enable or disable the default `sshd` jail |
| `fail2ban_sshd_port` | `"ssh"` | SSH port(s) monitored by the `sshd` jail (e.g., `"ssh"`, `"2222"`, `"ssh,2222"`) |
| `fail2ban_sshd_bantime` | `""` | Optional `sshd`-specific ban duration override |
| `fail2ban_sshd_findtime` | `""` | Optional `sshd`-specific find time override |
| `fail2ban_sshd_maxretry` | `null` | Optional `sshd`-specific max retry override |
| `fail2ban_jails` | `{}` | Optional dictionary of custom jails (`{ jail_name: { option: value } }`) |
| `fail2ban_service_enabled` | `true` | Enable Fail2ban service at boot |
| `fail2ban_service_state` | `"started"` | Desired Fail2ban service state (`started` or `stopped`) |

## Example Playbook

### Default SSH protection

```yaml
- name: Install Fail2ban with default SSH protection
  hosts: servers
  become: true
  roles:
    - role: hifra01.utils.fail2ban
```

### Custom ban time, retry limit, SSH port, and trusted networks

```yaml
- name: Install Fail2ban with custom policy
  hosts: servers
  become: true
  roles:
    - role: hifra01.utils.fail2ban
      vars:
        fail2ban_bantime: "1h"
        fail2ban_findtime: "15m"
        fail2ban_maxretry: 3
        fail2ban_sshd_port: "2222"
        fail2ban_ignoreip:
          - "127.0.0.1/8"
          - "::1"
          - "10.0.0.0/8"
        fail2ban_jails:
          nginx-http-auth:
            enabled: true
            port: "http,https"
            maxretry: 5
```

## Notes

- Settings are written to `/etc/fail2ban/jail.d/99-fail2ban.local` so they take precedence over `/etc/fail2ban/jail.conf` and distro `jail.d/*.conf` files without modifying vendor files.
- Configuration is validated via `fail2ban-client -t` before reloading the service.
- Pre-flight assertions validate input variables before installing packages or modifying files.

## License

MIT
