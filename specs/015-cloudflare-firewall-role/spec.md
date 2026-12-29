# Feature Specification: Cloudflare Origin Firewall Role (`cloudflare_firewall`)

**Feature Branch**: `015-cloudflare-firewall-role`

**Created**: 2026-12-29

**Status**: Draft

**Input**: User description: "create role to configure firewall to only allow port 80 and 443 only from cloudflare ip based on https://github.com/Paul-Reed/cloudflare-ufw . make them compatible with different firewall service native to each os. also add ability to allow ssh port default or custom, and ability to allow traffic from private ip. role should not affect firewall rules added manually. name branch based on constitution"

## Clarifications

### Session 2026-12-29

- Q: Which OS-native firewall services should the role manage on Debian-family (Ubuntu/Debian) and RedHat-family (Rocky/Alma/RHEL) hosts? (FR-002) → A: Use UFW on Ubuntu, `nftables` on Debian, and `firewalld` on RedHat-family (Rocky/Alma/RHEL).
- Q: When a custom SSH port or SSH source CIDR restriction is configured on a `firewalld` host where the OS default zone already allows port 22 from anywhere, how should the role handle that default `ssh` service? (FR-008, FR-010) → A: Remove the OS-default `ssh` service only after adding the new managed SSH rule when using a custom port (`!= 22`) or non-empty SSH CIDR restriction (`cloudflare_firewall_ssh_allowed_cidrs`), leaving all other rules untouched.
- Q: When private IP access is enabled (`cloudflare_firewall_allow_private_ips: true`), what inbound traffic should be permitted from the configured private CIDRs? (FR-009) → A: Allow all inbound traffic (any port/protocol) by default, with an optional `cloudflare_firewall_private_ports` variable (default `[]`, meaning all ports/protocols) to restrict private CIDR access to specific ports/protocols when needed.
- Q: How should ongoing Cloudflare IP range updates be handled after the role runs? (FR-006) → A: Enable automatic recurring Cloudflare IP updates by default using a `systemd` timer (weekly default via `OnCalendar`, toggleable via `cloudflare_firewall_auto_update_enabled`) so no extra `cron`/`cronie` package dependency is required.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Restrict Web Traffic (Ports 80 and 443) Exclusively to Cloudflare IPs Using the OS-Native Firewall (Priority: P1)

Infrastructure operators running origin web servers behind Cloudflare need an automated way to configure each host's native firewall service so that inbound HTTP (port 80) and HTTPS (port 443) traffic is accepted only from official Cloudflare IPv4 and IPv6 address ranges, while all other unallowlisted inbound traffic is denied by default. The role must work seamlessly across supported Debian-family and RedHat-family Linux distributions using each operating system's native firewall service, and must keep Cloudflare IP rules synchronized over time as Cloudflare updates its published IP ranges.

**Why this priority**: Preventing direct-to-origin HTTP/HTTPS bypass attacks across heterogeneous Linux fleets is the core security purpose of the role and delivers immediate standalone value.

**Independent Test**: Can be fully tested by applying the role with default settings on supported Debian-family and RedHat-family hosts, verifying that the OS-native firewall service is installed, enabled, and active with a default-deny inbound policy, that TCP ports 80 and 443 are permitted exclusively for Cloudflare's published IPv4 and IPv6 CIDR ranges, that a scheduled IP synchronization job is installed, and that a second consecutive run produces zero changes.

**Acceptance Scenarios**:

1. **Given** a clean supported Debian-family or RedHat-family Linux host, **When** the operator applies the `cloudflare_firewall` role with default settings, **Then** the OS-native firewall service is installed, enabled at boot, and active with inbound traffic denied by default, and TCP ports `80` and `443` are allowed exclusively from Cloudflare's current published IPv4 and IPv6 CIDR ranges.
2. **Given** a host where Cloudflare's published IP ranges change over time (new CIDRs added or old CIDRs retired), **When** the role re-runs or the scheduled IP synchronization job executes, **Then** newly added Cloudflare CIDRs are allowed on ports `80` and `443` and retired Cloudflare CIDRs previously managed by the role are removed automatically.
3. **Given** an already configured host with unchanged Cloudflare IP ranges and role variables, **When** the operator re-runs the role, **Then** no firewall rules are duplicated, no unnecessary firewall reloads occur, and the run completes with zero changes.

---

### User Story 2 - Preserve Administrative SSH Access on Default or Custom Ports (Priority: P1)

Infrastructure operators must never lose remote administrative access when enabling a default-deny firewall. They need the role to ensure SSH access is explicitly allowed before the firewall is enforced, supporting both the standard SSH port (`22`) by default and custom SSH port configurations (including optional source network restrictions) when hosts run SSH on non-standard ports.

**Why this priority**: Without guaranteed SSH allowlisting prior to enabling or enforcing default-deny firewall policies, applying the role to remote production servers would cause immediate administrative lockouts.

**Independent Test**: Can be independently tested by applying the role first with default SSH settings (port `22`) and then with a custom SSH port (such as `2222`), verifying that the configured SSH port is allowed before firewall activation, that switching the managed SSH port cleanly updates the managed rule without leaving stale managed SSH rules behind, and that SSH rule management can be opted out when desired.

**Acceptance Scenarios**:

1. **Given** a host with default role settings, **When** the role converges, **Then** inbound TCP traffic on port `22` is explicitly allowed in the OS-native firewall before the firewall is enabled or reloaded.
2. **Given** a host configured with a custom SSH port (for example, `2222`) and optional allowed source CIDRs, **When** the role converges, **Then** inbound TCP traffic is allowed for the configured custom SSH port (restricted to the specified source CIDRs if provided) and any previously role-managed SSH rule for an older port is removed.
3. **Given** a host where SSH rule management is explicitly disabled (`cloudflare_firewall_ssh_enabled: false`), **When** the role converges, **Then** the role removes any previously role-managed SSH rule without affecting any manually added SSH rules.

---

### User Story 3 - Allow Inbound Traffic from Private IP Ranges (Priority: P2)

Operators deploying servers inside private networks, VPCs, or internal LANs need the option to permit inbound traffic from private IP address ranges (such as RFC 1918 subnets or custom internal CIDRs) so that internal services, load balancers, monitoring agents, and peer nodes can communicate freely with the host while public internet access remains locked down to Cloudflare and SSH.

**Why this priority**: Production origin servers frequently communicate with internal monitoring, database, VPN, or bastion hosts over private networks; supporting configurable private-network allowlisting avoids requiring manual post-configuration on every server.

**Independent Test**: Can be independently tested by enabling private IP access with default RFC 1918 ranges and with a custom list of private CIDRs, verifying that traffic from those ranges is permitted in the OS-native firewall, that disabling the option removes only the role-managed private IP rules, and that repeated runs are idempotent.

**Acceptance Scenarios**:

1. **Given** a host with default settings (`cloudflare_firewall_allow_private_ips: false`), **When** the role converges, **Then** no broad private IP allow rules are added by the role.
2. **Given** a host with `cloudflare_firewall_allow_private_ips: true` and default private CIDR settings, **When** the role converges, **Then** inbound traffic from the standard RFC 1918 private IPv4 ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) is allowed in the OS-native firewall.
3. **Given** a host with `cloudflare_firewall_allow_private_ips: true` and a custom list of private/internal CIDRs (IPv4 and/or IPv6) and optional `cloudflare_firewall_private_ports` (for example, `[80, 443, 9100]`), **When** the role converges, **Then** inbound traffic is allowed only from the configured custom CIDRs (scoped to `cloudflare_firewall_private_ports` if non-empty, or all ports/protocols when empty), and removing a CIDR, port, or disabling the feature cleanly removes only the corresponding role-managed rules.

---

### User Story 4 - Preserve Pre-Existing and Manually Added Firewall Rules (Priority: P1)

System administrators often maintain host-specific firewall rules manually or via other automation (for example, custom application ports, monitoring exporters, WireGuard/VPN ports, or specific IP allow/deny entries). Applying, updating, or re-running the `cloudflare_firewall` role—or running its scheduled Cloudflare IP updater—must never flush, reset, overwrite, or delete any firewall rules that were not created and managed by this role.

**Why this priority**: Destructive firewall resets or unmanaged rule deletion would break co-located services and violate safe coexistence with manual administration and other roles.

**Independent Test**: Can be independently tested by pre-creating manual firewall rules (both port-based and IP-based allow/deny rules) before running the role, converging the role across multiple configuration changes (Cloudflare IP updates, SSH port change, toggling private IP rules), and verifying after every run that all manual rules remain intact and unaltered.

**Acceptance Scenarios**:

1. **Given** a host that already has manually added firewall rules (such as an allow rule for a custom port like `9100/tcp` or a custom IP rule), **When** the `cloudflare_firewall` role runs for the first time, **Then** all manually added rules remain present and unchanged alongside the newly added Cloudflare, SSH, and private IP rules.
2. **Given** a host with both role-managed rules and manually added rules, **When** Cloudflare IP ranges are refreshed (including removal of stale Cloudflare CIDRs), the managed SSH port is changed, or private IP access is toggled off, **Then** only rules explicitly owned/tagged by `cloudflare_firewall` are modified or removed, and every manually added rule remains completely untouched.
3. **Given** a host with a manually added rule for port `80` or `443` or SSH that does not carry the role's ownership marker, **When** the role runs or updates rules, **Then** the role does not delete or overwrite the manually added rule.

---

### Edge Cases

- **Unsupported operating system family**: When executed on an OS family outside `Debian` and `RedHat`, the role fails immediately during pre-flight validation with a clear message before installing packages or altering firewall state.
- **Unreachable, empty, or malformed Cloudflare IP endpoints**: If Cloudflare's IPv4 or IPv6 list endpoint cannot be reached, times out, returns an HTTP error, or contains empty/invalid CIDR lines during either a role run or a scheduled update, the update aborts safely without deleting existing active Cloudflare firewall rules.
- **IPv6 disabled or unavailable on the host**: When `cloudflare_firewall_ipv6_enabled` is `false` (or when IPv6 is disabled in the firewall configuration), IPv6 Cloudflare rules are skipped cleanly without causing errors, while IPv4 rules continue to be enforced.
- **Firewall service not yet installed or initially inactive**: On minimal OS images where the OS-native firewall package is not pre-installed or the service is stopped, the role installs the OS-native firewall package, ensures SSH allow rules are staged before activating enforcement, and enables and starts the service safely.
- **Pre-existing default-allow web rules on OS default zones**: If the host's default firewall policy is permissive or has unmanaged rules, the role enforces its default-deny inbound policy without running a destructive full firewall reset, preserving manually added rules.
- **Firewall rule ownership tracking across OS-native backends**: Managed rules must be unambiguously distinguishable from manually added rules on every supported OS-native firewall service so that stale-rule pruning during Cloudflare IP updates or variable changes never touches unmanaged rules.
- **Containerized or restricted-kernel environments**: In environments where firewall services operate or are verified without full host networking, configuration validation and persistence behave predictably and idempotently.
- **Invalid role variable inputs**: Invalid port numbers (outside `1`–`65535`), invalid CIDR syntax in private IP or SSH source lists, invalid boolean toggles, or empty/invalid update schedule values fail pre-flight validation with actionable error messages before altering host state.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The role MUST validate at the start of execution that the target host belongs to a supported OS family (`Debian` or `RedHat`) and validate all input variables (ports within `1`–`65535`, valid CIDR/IP formats, valid boolean flags, non-empty Cloudflare IP source URLs, and valid update schedule settings) before modifying packages or firewall rules.
- **FR-002**: The role MUST manage each supported distribution using its native firewall service—UFW on Ubuntu, `nftables` on Debian, and `firewalld` on `RedHat`-family systems (Rocky/Alma/RHEL)—isolating distribution/OS-specific package names, service names, and firewall paths in variable files rather than hardcoding them in tasks.
- **FR-003**: The role MUST install the OS-native firewall package if absent, ensure the firewall service is enabled at boot and active, and ensure the default inbound policy denies unsolicited incoming traffic while permitting outgoing traffic—without ever resetting or flushing existing firewall rules.
- **FR-004**: The role MUST fetch Cloudflare's official published IPv4 (`https://www.cloudflare.com/ips-v4`) and IPv6 (`https://www.cloudflare.com/ips-v6`, when IPv6 support is enabled) CIDR lists (with configurable URLs for custom mirrors or testing) and validate that the fetched lists are non-empty and contain valid CIDR entries before applying any changes.
- **FR-005**: The role MUST configure the OS-native firewall to allow inbound TCP traffic on the configured Cloudflare web ports (default `[80, 443]`) exclusively from the active Cloudflare IPv4 and (when enabled) IPv6 CIDR ranges.
- **FR-006**: The role MUST support scheduled automatic synchronization of Cloudflare IP firewall rules (enabled by default, toggleable via `cloudflare_firewall_auto_update_enabled`, using a `systemd` service and timer with a configurable `OnCalendar` schedule defaulting to `"weekly"`) that invokes a managed updater script to fetch, validate, add new Cloudflare CIDRs, and remove retired Cloudflare CIDRs without affecting non-managed rules. When `cloudflare_firewall_auto_update_enabled` is `false`, the timer MUST be disabled and stopped.
- **FR-007**: When an upstream Cloudflare IP fetch fails or returns empty or malformed data (during either role execution or scheduled synchronization), the role and updater script MUST abort without removing or corrupting existing active Cloudflare firewall rules.
- **FR-008**: The role MUST support allowing inbound SSH access (enabled by default via `cloudflare_firewall_ssh_enabled: true`) on a configurable default or custom TCP port (`cloudflare_firewall_ssh_port: 22`), with optional source CIDR restrictions (`cloudflare_firewall_ssh_allowed_cidrs`, defaulting to unrestricted), and MUST stage SSH allow rules before enabling or reloading the firewall to prevent administrative lockouts. On `firewalld` hosts, when `cloudflare_firewall_ssh_enabled` is `true` and either a custom port (`!= 22`) or non-empty `cloudflare_firewall_ssh_allowed_cidrs` is configured, the role MUST remove the OS-default `ssh` service from the active zone only after staging the new managed SSH rule, while leaving all other pre-existing and manually added rules untouched.
- **FR-009**: The role MUST support allowing inbound traffic from private IP ranges (disabled by default via `cloudflare_firewall_allow_private_ips: false`), defaulting to standard RFC 1918 IPv4 ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) when enabled, and allowing operators to customize the CIDR list (`cloudflare_firewall_private_cidrs`, supporting IPv4 and IPv6 CIDRs). When enabled, all inbound traffic (any port/protocol) from `cloudflare_firewall_private_cidrs` MUST be allowed by default, and when `cloudflare_firewall_private_ports` (default `[]`) is non-empty, private IP allow rules MUST be restricted to those configured ports/protocols.
- **FR-010**: The role MUST isolate and identify all rules it creates (Cloudflare web rules, managed SSH rules, and managed private IP rules) using an explicit ownership marker/scope on each OS-native firewall backend so that:
  - Pre-existing and manually added firewall rules are never modified, overwritten, or deleted;
  - Stale rules previously managed by this role (such as retired Cloudflare CIDRs, changed SSH ports, or removed private CIDRs) are cleanly pruned;
  - Re-running the role with unchanged inputs produces zero changes (full idempotency).
- **FR-011**: The role MUST expose clear, documented, `cloudflare_firewall_`-prefixed variables in `defaults/main.yml`, including at minimum:
  - `cloudflare_firewall_ports` (default `[80, 443]`)
  - `cloudflare_firewall_ipv4_url` (default `"https://www.cloudflare.com/ips-v4"`)
  - `cloudflare_firewall_ipv6_url` (default `"https://www.cloudflare.com/ips-v6"`)
  - `cloudflare_firewall_ipv6_enabled` (default `true`)
  - `cloudflare_firewall_auto_update_enabled` (default `true`)
  - `cloudflare_firewall_auto_update_schedule` (configurable `systemd` `OnCalendar` schedule, default `"weekly"`)
  - `cloudflare_firewall_auto_update_randomized_delay` (configurable `systemd` `RandomizedDelaySec` jitter, default `"1h"`)
  - `cloudflare_firewall_ssh_enabled` (default `true`)
  - `cloudflare_firewall_ssh_port` (default `22`)
  - `cloudflare_firewall_ssh_allowed_cidrs` (default `[]`, meaning allow from any source)
  - `cloudflare_firewall_allow_private_ips` (default `false`)
  - `cloudflare_firewall_private_cidrs` (default `["10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16"]`)
  - `cloudflare_firewall_private_ports` (default `[]`, meaning allow all ports/protocols from private CIDRs)

### Key Entities *(include if feature involves data)*

- **Cloudflare IP Feed**: The authoritative set of Cloudflare IPv4 and IPv6 CIDR ranges published by Cloudflare, validated before application and synchronized periodically.
- **Managed Firewall Rule**: A firewall allow rule created and owned by the `cloudflare_firewall` role (categorized as Cloudflare web access, SSH administrative access, or private-network access) tagged/scoped with a role-specific ownership identifier so it can be reconciled or pruned safely.
- **Manual (Unmanaged) Firewall Rule**: Any firewall rule present on the host without the `cloudflare_firewall` ownership identifier; strictly read-only/untouched by the role and its scheduled updater.
- **Synchronization Schedule**: The recurring host job responsible for periodically refreshing Cloudflare IP ranges and reconciling only Cloudflare-managed firewall rules.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: On 100% of supported Debian-family and RedHat-family target distributions (Ubuntu 22.04, 24.04, 26.04; Debian 12, 13; Rocky Linux 8, 9, 10), applying the role results in an active, boot-enabled OS-native firewall allowing ports 80 and 443 exclusively from all published Cloudflare IP ranges.
- **SC-002**: 100% of pre-existing manually added firewall rules (across port allow, IP allow, and custom deny rules) remain completely intact and unchanged after initial role execution, configuration updates, SSH port changes, private-IP toggles, and Cloudflare IP list refreshes.
- **SC-003**: Operators can safely configure default or custom SSH ports and enable or disable private IP network access in a single playbook run without losing SSH connectivity or leaving orphaned role-managed rules behind.
- **SC-004**: Running the role a second consecutive time with unchanged inputs and unchanged Cloudflare IP lists produces 0 configuration or firewall rule changes across all supported distributions.
- **SC-005**: When a simulated Cloudflare IP list update adds a new CIDR and removes a previously managed CIDR, running the updater reconciles 100% of the additions and removals cleanly while preserving 100% of manual rules; when the upstream fetch returns empty or invalid data, 0 active Cloudflare rules are deleted.

## Assumptions

- Target hosts run a supported `Debian`-family (Ubuntu/Debian) or `RedHat`-family (Rocky/Alma/RHEL) Linux distribution with `systemd` and outbound HTTPS access to Cloudflare's IP list endpoints (unless custom internal mirror URLs are configured).
- The native firewall service is UFW on Ubuntu, `nftables` on Debian, and `firewalld` on `RedHat`-family systems (Rocky/Alma/RHEL).
- Following the `Paul-Reed/cloudflare-ufw` workflow, Cloudflare IP ranges are fetched dynamically from Cloudflare's official IPv4 and IPv6 endpoints and kept up to date via a recurring `systemd` timer (defaulting to `"weekly"`, configurable or disableable).
- SSH access on port `22` is enabled by default to prevent accidental lockout during initial firewall activation; operators using a custom SSH port override `cloudflare_firewall_ssh_port`, and operators managing SSH rules externally can set `cloudflare_firewall_ssh_enabled: false`.
- Private IP allowlisting defaults to disabled (`false`) so hosts in shared cloud VPCs or multi-tenant private networks do not inadvertently expose all ports unless the operator explicitly opts in; when enabled, it permits inbound traffic from RFC 1918 IPv4 ranges by default and can be customized to any list of IPv4/IPv6 CIDRs.
- Only TCP ports `80` and `443` are opened for Cloudflare by default (matching `Paul-Reed/cloudflare-ufw` and standard HTTP/HTTPS origin traffic), though the port list is configurable via `cloudflare_firewall_ports`.
- Managing application-layer real-IP restoration or web server filtering (such as Nginx `set_real_ip_from`) is out of scope for this role and remains handled by the existing `nginx` role.
