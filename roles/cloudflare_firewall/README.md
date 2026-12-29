# cloudflare_firewall

Configure the OS-native Linux firewall to allow HTTP/HTTPS traffic (ports `80` and `443` by default) exclusively from official Cloudflare IPv4 and IPv6 ranges (inspired by [Paul-Reed/cloudflare-ufw](https://github.com/Paul-Reed/cloudflare-ufw)), while preserving manually added firewall rules.

## Supported Platforms

| Distribution | Native Firewall Backend |
| --- | --- |
| Ubuntu 22.04, 24.04, 26.04 | `ufw` |
| Debian 12, 13 | `nftables` |
| Rocky Linux 8, 9, 10 (RHEL family) | `firewalld` |

## Features

- **Cloudflare-only web ports**: Fetches and validates `https://www.cloudflare.com/ips-v4` and `https://www.cloudflare.com/ips-v6` and restricts configured TCP ports (`[80, 443]` by default) to Cloudflare IP ranges.
- **Automatic updates via `systemd` timer**: Deploys `/usr/local/sbin/cloudflare-firewall-update` and a recurring `systemd` timer (weekly by default, toggleable) with no `cron`/`cronie` dependency. Empty, unreachable, or malformed feeds abort safely without removing active rules.
- **Lockout-safe SSH access**: Stages default (`22`) or custom SSH port rules (with optional source CIDR restrictions) before enabling/reloading the firewall. On `firewalld`, removes the OS-default `ssh` service only after staging the managed rule when a custom port or CIDR restriction is configured.
- **Optional private IP access**: Opt-in allowlisting for private/internal IPv4/IPv6 CIDRs (all ports/protocols by default, or scoped via `cloudflare_firewall_private_ports`).
- **Non-destructive rule ownership**: Never resets or flushes the host firewall. Uses backend-native isolation:
  - **UFW**: Ownership comments (`cloudflare_firewall:cf`, `cloudflare_firewall:ssh`, `cloudflare_firewall:private`).
  - **`nftables`**: Dedicated `cloudflare_firewall_input` chain + sets in `table inet filter` with a single `cloudflare_firewall:jump` rule and append-only `/etc/nftables.d/*.nft` inclusion.
  - **`firewalld`**: Dedicated `cloudflare_firewall_*` ipsets and custom `cloudflare-firewall-ssh` service via `firewall-cmd`.

## Requirements

- `ansible-core >= 2.21.0`
- Outbound HTTPS access to Cloudflare IP endpoints (or custom mirror URLs)

## Role Variables

| Variable | Default | Description |
| --- | --- | --- |
| `cloudflare_firewall_ports` | `[80, 443]` | TCP ports allowed exclusively from Cloudflare IPs |
| `cloudflare_firewall_ipv4_url` | `"https://www.cloudflare.com/ips-v4"` | Cloudflare IPv4 CIDR feed URL |
| `cloudflare_firewall_ipv6_url` | `"https://www.cloudflare.com/ips-v6"` | Cloudflare IPv6 CIDR feed URL |
| `cloudflare_firewall_ipv6_enabled` | `true` | Enable Cloudflare IPv6 rules |
| `cloudflare_firewall_auto_update_enabled` | `true` | Enable recurring `systemd` timer for IP sync |
| `cloudflare_firewall_auto_update_schedule` | `"weekly"` | `systemd` `OnCalendar` expression |
| `cloudflare_firewall_auto_update_randomized_delay` | `"1h"` | `systemd` `RandomizedDelaySec` jitter |
| `cloudflare_firewall_ssh_enabled` | `true` | Manage SSH inbound allow rule |
| `cloudflare_firewall_ssh_port` | `22` | TCP port for managed SSH access |
| `cloudflare_firewall_ssh_allowed_cidrs` | `[]` | Restrict SSH to specific CIDRs (`[]` = any source) |
| `cloudflare_firewall_allow_private_ips` | `false` | Allow inbound traffic from private CIDRs |
| `cloudflare_firewall_private_cidrs` | `["10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16"]` | Private/internal IPv4/IPv6 CIDRs |
| `cloudflare_firewall_private_ports` | `[]` | Optional port/protocol filter for private CIDRs (`[]` = all) |

## Example Playbook

```yaml
---
- name: Restrict web traffic to Cloudflare IPs
  hosts: web_servers
  become: true
  roles:
    - role: hifra01.utils.cloudflare_firewall
      vars:
        cloudflare_firewall_ssh_port: 2222
        cloudflare_firewall_ssh_allowed_cidrs:
          - "203.0.113.0/24"
        cloudflare_firewall_allow_private_ips: true
        cloudflare_firewall_private_ports:
          - 9100
          - "53/udp"
```

## License

MIT — see [`galaxy.yml`](../../galaxy.yml).
