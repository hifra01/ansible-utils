# Role Interface Contract: `hifra01.utils.cloudflare_firewall`

**Feature**: `015-cloudflare-firewall-role` | **Date**: 2026-12-29

## Public Role Variables (`defaults/main.yml`)

| Variable | Type | Default | Description |
|---|---|---|---|
| `cloudflare_firewall_ports` | `list[int]` | `[80, 443]` | TCP ports allowed exclusively from Cloudflare IP ranges |
| `cloudflare_firewall_ipv4_url` | `string` | `"https://www.cloudflare.com/ips-v4"` | URL to fetch Cloudflare IPv4 CIDR ranges |
| `cloudflare_firewall_ipv6_url` | `string` | `"https://www.cloudflare.com/ips-v6"` | URL to fetch Cloudflare IPv6 CIDR ranges |
| `cloudflare_firewall_ipv6_enabled` | `bool` | `true` | Enable Cloudflare IPv6 allow rules |
| `cloudflare_firewall_auto_update_enabled` | `bool` | `true` | Enable recurring `systemd` timer to sync Cloudflare IPs |
| `cloudflare_firewall_auto_update_schedule` | `string` | `"weekly"` | `systemd` `OnCalendar` expression for scheduled IP sync |
| `cloudflare_firewall_auto_update_randomized_delay` | `string` | `"1h"` | `systemd` `RandomizedDelaySec` jitter for scheduled IP sync |
| `cloudflare_firewall_ssh_enabled` | `bool` | `true` | Manage SSH inbound allow rule(s) |
| `cloudflare_firewall_ssh_port` | `int` | `22` | TCP port for managed SSH allow rule |
| `cloudflare_firewall_ssh_allowed_cidrs` | `list[string]` | `[]` | Restrict managed SSH access to these IPv4/IPv6 CIDRs (`[]` = any source) |
| `cloudflare_firewall_allow_private_ips` | `bool` | `false` | Allow inbound traffic from `cloudflare_firewall_private_cidrs` |
| `cloudflare_firewall_private_cidrs` | `list[string]` | `["10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16"]` | Private/internal IPv4 and/or IPv6 CIDRs to allow when enabled |
| `cloudflare_firewall_private_ports` | `list[int\|string]` | `[]` | Optional port/protocol filter for private CIDRs (`[]` = all ports/protocols; e.g. `[80, 443, "9100/tcp", "53/udp"]`) |

## OS-Specific Internal Variables (`vars/`)

| File | `cloudflare_firewall_backend` | `cloudflare_firewall_packages` | `cloudflare_firewall_service_name` |
|---|---|---|---|
| `vars/Ubuntu.yml` | `"ufw"` | `["ufw", "curl"]` | `"ufw"` |
| `vars/Debian.yml` | `"nftables"` | `["nftables", "curl"]` | `"nftables"` |
| `vars/RedHat.yml` | `"firewalld"` | `["firewalld", "curl"]` | `"firewalld"` |

## Managed Host Files & Units

- `/etc/cloudflare-firewall/config.env` — Backend, URLs, IPv6 toggle, and Cloudflare ports consumed by the updater script (`mode: '0644'`).
- `/usr/local/sbin/cloudflare-firewall-update` — Idempotent Cloudflare IP fetcher, validator, and backend-specific rule reconciler (`mode: '0755'`).
- `/etc/systemd/system/cloudflare-firewall-update.service` — Oneshot service invoking `/usr/local/sbin/cloudflare-firewall-update`.
- `/etc/systemd/system/cloudflare-firewall-update.timer` — Recurring timer scheduled via `cloudflare_firewall_auto_update_schedule`.
- Backend-specific managed files:
  - Debian (`nftables`): `/etc/nftables.d/cloudflare-firewall.nft`, `/etc/nftables.d/cloudflare-firewall-ips.nft`, and `include "/etc/nftables.d/*.nft"` line in `/etc/nftables.conf`.
  - RedHat (`firewalld`): `/etc/firewalld/services/cloudflare-firewall-ssh.xml`.

## Updater Script CLI Contract (`/usr/local/sbin/cloudflare-firewall-update`)

- Reads `/etc/cloudflare-firewall/config.env` (overrideable via `CLOUDFLARE_FIREWALL_CONFIG` env var for safe testing).
- Exit code `0`:
  - Prints `CHANGED` to stdout if firewall rules/sets were updated.
  - Prints `UNCHANGED` to stdout if active rules already matched the fetched Cloudflare IP lists.
- Exit code non-zero:
  - Prints diagnostic message to stderr and leaves all existing firewall rules completely unmodified.
