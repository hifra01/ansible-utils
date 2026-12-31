# Data Model: Cloudflare Origin Firewall Role (`cloudflare_firewall`)

**Feature**: `015-cloudflare-firewall-role` | **Date**: 2026-12-29

## Entities

### 1. Cloudflare IP Feed

Authoritative IPv4 and IPv6 CIDR ranges fetched from Cloudflare (or a configured mirror URL).

| Field | Type | Default | Validation Rules |
|---|---|---|---|
| `cloudflare_firewall_ipv4_url` | string | `"https://www.cloudflare.com/ips-v4"` | Non-empty URL (`http://`, `https://`, or `file://`) |
| `cloudflare_firewall_ipv6_url` | string | `"https://www.cloudflare.com/ips-v6"` | Non-empty URL when `cloudflare_firewall_ipv6_enabled` is `true` |
| `cloudflare_firewall_ipv6_enabled` | boolean | `true` | Must be boolean |
| `cloudflare_firewall_ports` | list[int] | `[80, 443]` | Non-empty list; each item integer `1..65535` |

**State Transitions**:
- `Fetched` → `Validated` (non-empty, every line valid IPv4/IPv6 CIDR) → `Applied` (diffed against active role-owned Cloudflare rules/sets).
- `Fetched` → `Invalid / Unreachable` → `Aborted` (existing active rules preserved, non-zero exit).

### 2. Managed SSH Access Rule

Controls inbound SSH access staged before firewall activation or reload.

| Field | Type | Default | Validation Rules |
|---|---|---|---|
| `cloudflare_firewall_ssh_enabled` | boolean | `true` | Must be boolean |
| `cloudflare_firewall_ssh_port` | int | `22` | Integer `1..65535` |
| `cloudflare_firewall_ssh_allowed_cidrs` | list[string] | `[]` | List of valid IPv4 or IPv6 CIDR strings; empty means allow from any source |

**Backend Ownership Representation**:
- **UFW**: Rule comment `cloudflare_firewall:ssh`.
- **`nftables`**: Rules inside `chain cloudflare_firewall_input` (and sets `cloudflare_firewall_ssh_v4` / `cloudflare_firewall_ssh_v6` when CIDRs are set).
- **`firewalld`**: Custom service `cloudflare-firewall-ssh` (when CIDRs empty) or rich rules referencing ipsets `cloudflare_firewall_ssh_v4` / `cloudflare_firewall_ssh_v6` (when CIDRs non-empty).

**State Transitions**:
- `Disabled` (`ssh_enabled: false`): Any previously role-managed SSH rules/services/ipsets are removed; manual SSH rules remain untouched.
- `Enabled (default port 22, unrestricted)`: Managed SSH rule for `22/tcp` added; on `firewalld`, OS-default `ssh` service is left untouched.
- `Enabled (custom port != 22 OR restricted CIDRs)`: New managed SSH rule staged first, stale managed SSH rules removed, and on `firewalld` OS-default `ssh` service is removed from the active zone.

### 3. Managed Private IP Access Rule

Optional allowlisting for inbound traffic from private/internal networks.

| Field | Type | Default | Validation Rules |
|---|---|---|---|
| `cloudflare_firewall_allow_private_ips` | boolean | `false` | Must be boolean |
| `cloudflare_firewall_private_cidrs` | list[string] | `["10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16"]` | Non-empty list of valid IPv4/IPv6 CIDRs when `allow_private_ips` is `true` |
| `cloudflare_firewall_private_ports` | list[int \| string] | `[]` | Empty = all ports/protocols; each entry is int `1..65535` (TCP) or `<port>/<tcp\|udp>` |

**Backend Ownership Representation**:
- **UFW**: Rule comment `cloudflare_firewall:private`.
- **`nftables`**: Sets `cloudflare_firewall_private_v4` / `cloudflare_firewall_private_v6` and rules inside `chain cloudflare_firewall_input`.
- **`firewalld`**: Ipsets `cloudflare_firewall_private_v4` / `cloudflare_firewall_private_v6` and rich rules referencing them.

### 4. Synchronization Schedule (`systemd` Timer)

Recurring host synchronization of Cloudflare IP ranges.

| Field | Type | Default | Validation Rules |
|---|---|---|---|
| `cloudflare_firewall_auto_update_enabled` | boolean | `true` | Must be boolean |
| `cloudflare_firewall_auto_update_schedule` | string | `"weekly"` | Non-empty string valid for `systemd` `OnCalendar=` |
| `cloudflare_firewall_auto_update_randomized_delay` | string | `"1h"` | Non-empty `systemd` time span string |

### 5. Manual (Unmanaged) Firewall Rule

Any firewall rule on the host not bearing the role's ownership marker (`cloudflare_firewall:*` UFW comment, `cloudflare_firewall_input` / `cloudflare_firewall_*` nftables objects, or `cloudflare_firewall_*` firewalld ipsets / `cloudflare-firewall-ssh` service). Strictly immutable from the perspective of this role.
