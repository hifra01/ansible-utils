# Research: Cloudflare Origin Firewall Role (`cloudflare_firewall`)

**Feature**: `015-cloudflare-firewall-role` | **Date**: 2026-12-29

## Decision 1: OS-Native Firewall Backend Dispatch

- **Decision**: Dispatch firewall management by distribution using `ansible.builtin.include_vars` with `first_found` (`{{ ansible_facts['distribution'] }}.yml` → `{{ ansible_facts['os_family'] }}.yml`):
  - `vars/Ubuntu.yml` → `cloudflare_firewall_backend: "ufw"` (Ubuntu 22.04, 24.04, 26.04)
  - `vars/Debian.yml` → `cloudflare_firewall_backend: "nftables"` (Debian 12, 13)
  - `vars/RedHat.yml` → `cloudflare_firewall_backend: "firewalld"` (Rocky Linux 8, 9, 10; AlmaLinux; RHEL)
- **Rationale**: Matches user clarification Q1 and respects each distribution's native firewall toolchain while keeping OS-specific package names, service names, and configuration paths isolated in `vars/` per Constitution Principle III.
- **Alternatives considered**:
  - Using UFW on both Ubuntu and Debian: rejected because Debian 12/13 ships `nftables` natively and the user explicitly selected `nftables` for Debian.
  - Using `firewalld` everywhere: rejected because Ubuntu's native firewall is UFW and Debian's is `nftables`.

## Decision 2: Non-Destructive Rule Ownership & Reconciliation per Backend

- **Decision**: Use each backend's native isolation/tagging primitive so the role and its scheduled updater only ever add, update, or prune rules they own, and NEVER flush/reset the firewall or touch manual rules:
  1. **UFW (Ubuntu)**: Tag every role-managed rule with a category-specific comment:
     - `cloudflare_firewall:cf` for Cloudflare web port rules (`ufw allow proto tcp from <cidr> to any port <ports_csv> comment 'cloudflare_firewall:cf'`)
     - `cloudflare_firewall:ssh` for managed SSH rules
     - `cloudflare_firewall:private` for managed private IP rules
     Reconcile by inspecting `ufw status numbered` / `ufw show added`, adding missing desired rules first, and deleting stale rules carrying the matching `cloudflare_firewall:<category>` comment in reverse rule-number order.
  2. **`nftables` (Debian)**: Preserve `/etc/nftables.conf` and all user rules in `table inet filter` `chain input` by:
     - Including `/etc/nftables.d/*.nft` at the end of `/etc/nftables.conf` via `ansible.builtin.lineinfile` (never overwriting `/etc/nftables.conf`).
     - Managing `/etc/nftables.d/cloudflare-firewall.nft` (base rules, jump, policy drop, SSH & private sets/rules) and `/etc/nftables.d/cloudflare-firewall-ips.nft` (Cloudflare IPv4/IPv6 sets).
     - Putting all role-managed allow rules (loopback, `ct state established,related`, ICMP/ICMPv6, SSH, private CIDRs, Cloudflare CIDRs) in a dedicated non-base chain `cloudflare_firewall_input` inside `table inet filter`, invoked from `chain input` via a single tagged jump rule (`jump cloudflare_firewall_input comment "cloudflare_firewall:jump"`), and setting `chain input` default policy to `drop` without flushing `chain input`.
     - Packets matching role rules are accepted in `cloudflare_firewall_input`; non-matching packets return to `chain input` where any pre-existing manual rules (e.g., port `9100/tcp`) still evaluate normally before falling through to `policy drop`.
     - Live updates atomically flush and repopulate only `chain cloudflare_firewall_input` and `cloudflare_firewall_*` sets (after `nft -c -f` syntax validation), never touching `chain input` manual rules.
  3. **`firewalld` (RedHat-family)**: Use `firewall-cmd` directly (avoiding `ansible.posix.firewalld` Python binding incompatibilities on Rocky Linux 8's Python 3.9 interpreter):
     - Dedicated role-owned ipsets: `cloudflare_firewall_cf_v4`, `cloudflare_firewall_cf_v6`, `cloudflare_firewall_private_v4`, `cloudflare_firewall_private_v6`, `cloudflare_firewall_ssh_v4`, `cloudflare_firewall_ssh_v6`.
     - Permanent rich rules in the default zone referencing those role-owned ipsets (unambiguously identifiable by ipset name).
     - Custom firewalld service `/etc/firewalld/services/cloudflare-firewall-ssh.xml` for unrestricted SSH port access so port changes or disabling SSH cleanly update/remove only `cloudflare-firewall-ssh` without touching manual port rules.
     - Per clarification Q2, remove the OS-default `ssh` service from the default zone only after staging the new managed SSH rule when `cloudflare_firewall_ssh_enabled: true` and (`cloudflare_firewall_ssh_port != 22` or `cloudflare_firewall_ssh_allowed_cidrs` is non-empty).
- **Rationale**: Guarantees 100% preservation of pre-existing and manually added firewall rules across all three backends while enforcing default-deny inbound posture and full idempotency.
- **Alternatives considered**:
  - Separate `table inet cloudflare_firewall` base chain with `policy drop` on Debian `nftables`: rejected because netfilter evaluates all base chains on `hook input`, so a second `policy drop` base chain would drop packets accepted by manual rules in `table inet filter`.
  - Using `ansible.posix.firewalld` on Rocky Linux 8: rejected because Rocky Linux 8 ships `python3-firewall` for Python 3.6, whereas `ansible-core >= 2.21.0` runs on Python 3.9 in the CI matrix.
  - Using `ufw --force reset`: rejected because it violates the non-destructive manual-rule preservation requirement.

## Decision 3: Cloudflare IP Updater Script & `systemd` Timer

- **Decision**: Deploy a single managed shell script `/usr/local/sbin/cloudflare-firewall-update` (mode `'0755'`) reading `/etc/cloudflare-firewall/config.env` (mode `'0644'`), paired with `cloudflare-firewall-update.service` (`Type=oneshot`) and `cloudflare-firewall-update.timer` (`OnCalendar={{ cloudflare_firewall_auto_update_schedule }}`, default `"weekly"`, `Persistent=true`).
- **Rationale**:
  - Matches clarification Q4 (`systemd` timer enabled by default, zero `cron`/`cronie` package dependency).
  - Running the same updater script both during Ansible convergence and from the `systemd` timer eliminates drift between initial provisioning and ongoing automated updates.
  - Strict pre-apply validation (non-empty fetch, strict IPv4/IPv6 CIDR validation) guarantees that an unreachable, empty, or malformed Cloudflare endpoint aborts with a non-zero exit code without deleting any active rules.
  - Deterministic `CHANGED` / `UNCHANGED` output lets Ansible's `command` task report exact `changed_when` status for strict idempotency.
- **Alternatives considered**:
  - Managing individual Cloudflare CIDRs purely in Ansible loops without a host updater script: rejected because it would not keep Cloudflare IPs synchronized automatically between Ansible runs and would be slow on UFW.
  - Using `cron`/`cronie`: rejected per clarification Q4.

## Decision 4: Lockout-Safe SSH Staging & Private IP Port Scoping

- **Decision**:
  - Always stage desired SSH allow rules **before** enabling/reloading the firewall and **before** pruning any stale managed SSH rule (or removing `firewalld`'s OS-default `ssh` service).
  - Support `cloudflare_firewall_private_ports` (default `[]` = all ports/protocols) accepting integer ports (defaulting to `tcp`, e.g., `9100`) or `<port>/<proto>` strings (e.g., `"53/udp"`, `"9100/tcp"`), validated in `tasks/validate.yml`.
- **Rationale**: Prevents SSH lockouts during initial enablement or port transitions and satisfies clarification Q3 cleanly across UFW, `nftables`, and `firewalld`.
- **Alternatives considered**:
  - Enabling default-deny before adding SSH rules: rejected due to lockout risk on live SSH connections.
