# Role Interface Contract: `hifra01.utils.linux_tune`

**Feature**: `011-linux-tune-role`  
**Date**: 2026-11-28  
**Spec**: [spec.md](spec.md)

## 1. Public Role Variables (`roles/linux_tune/defaults/main.yml`)

```yaml
# SPDX-License-Identifier: MIT-0
---
# defaults file for linux_tune

# ==============================================================================
# Global Feature Toggles & Drop-In File Paths
# ==============================================================================

# Enable or disable kernel sysctl tuning management.
# When false, removes linux_tune_sysctl_file and linux_tune_modules_load_file.
linux_tune_sysctl_enabled: true

# Managed sysctl drop-in path (99-zz- sorts after 99-sysctl.conf -> /etc/sysctl.conf).
linux_tune_sysctl_file: "/etc/sysctl.d/99-zz-linux-tune.conf"

# Immediately apply sysctl values at runtime and reload system sysctl on changes/removal.
linux_tune_sysctl_apply: true

# Strict mode for runtime kernel application and module loading.
# Keep false for container/namespace environments where host-global /proc/sys keys are read-only or absent.
linux_tune_sysctl_strict: false

# Category toggles for built-in sysctl groups.
linux_tune_memory_enabled: true
linux_tune_network_security_enabled: true
linux_tune_network_performance_enabled: true
linux_tune_conntrack_enabled: true

# Managed modules-load.d drop-in path for nf_conntrack persistence across reboots.
linux_tune_modules_load_file: "/etc/modules-load.d/linux-tune.conf"

# Enable or disable PAM resource limits management.
# When false, removes linux_tune_limits_file.
linux_tune_limits_enabled: true

# Managed PAM limits drop-in path (leaves vendor /etc/security/limits.conf untouched).
linux_tune_limits_file: "/etc/security/limits.d/99-linux-tune.conf"

# ==============================================================================
# System Memory & File Descriptor Management (sysctl)
# ==============================================================================

# Global kernel limit on simultaneously open file descriptors (fs.file-max).
linux_tune_fs_file_max: 2097152

# Tendency to swap anonymous memory pages (0-200; 10 recommended for latency-sensitive servers).
linux_tune_vm_swappiness: 10

# Maximum % of available memory filled with dirty pages before synchronous throttling (vm.dirty_ratio).
linux_tune_vm_dirty_ratio: 40

# Percentage of dirty memory at which background pdflush/flush threads begin writing (vm.dirty_background_ratio).
linux_tune_vm_dirty_background_ratio: 2

# ==============================================================================
# General Network Security & TCP/IP Behavior (sysctl)
# ==============================================================================

# Number of SYN+ACK retransmissions for passive TCP connections (net.ipv4.tcp_synack_retries).
linux_tune_tcp_synack_retries: 2

# Ephemeral local port range for outbound TCP/UDP connections (net.ipv4.ip_local_port_range).
linux_tune_ip_local_port_range: "2000 65535"

# Protect against TIME-WAIT assassination per RFC 1337 (net.ipv4.tcp_rfc1337).
linux_tune_tcp_rfc1337: 1

# Seconds to hold sockets in FIN_WAIT_2 state (net.ipv4.tcp_fin_timeout).
linux_tune_tcp_fin_timeout: 15

# Idle seconds before sending TCP keepalive probes (net.ipv4.tcp_keepalive_time).
linux_tune_tcp_keepalive_time: 300

# Number of unacknowledged keepalive probes before dropping connection (net.ipv4.tcp_keepalive_probes).
linux_tune_tcp_keepalive_probes: 5

# Interval in seconds between consecutive keepalive probes (net.ipv4.tcp_keepalive_intvl).
linux_tune_tcp_keepalive_intvl: 15

# ==============================================================================
# Network Buffers, Backlogs & TIME_WAIT Performance (sysctl)
# ==============================================================================

# Default and maximum socket receive buffer sizes in bytes (default <= max).
linux_tune_rmem_default: 262144
linux_tune_rmem_max: 16777216

# Default and maximum socket send buffer sizes in bytes (default <= max).
linux_tune_wmem_default: 262144
linux_tune_wmem_max: 16777216

# Maximum listen() socket accept backlog (net.core.somaxconn).
linux_tune_somaxconn: 4096

# Maximum queued packets on interface receive ring (net.core.netdev_max_backlog).
linux_tune_netdev_max_backlog: 65536

# Maximum ancillary buffer size allowed per socket in bytes (net.core.optmem_max).
linux_tune_optmem_max: 25165824

# Total TCP/UDP memory page vectors [low, pressure, high].
# Empty by default so the kernel auto-calculates thresholds from system RAM.
linux_tune_tcp_mem: ""
linux_tune_udp_mem: ""

# TCP/UDP receive and send buffer auto-tuning bounds [min, default, max] in bytes.
linux_tune_tcp_rmem: "8192 87380 16777216"
linux_tune_udp_rmem_min: 16384
linux_tune_tcp_wmem: "8192 65536 16777216"
linux_tune_udp_wmem_min: 16384

# Maximum simultaneous TIME_WAIT sockets before forced cleanup (net.ipv4.tcp_max_tw_buckets).
linux_tune_tcp_max_tw_buckets: 1440000

# Allow reusing TIME_WAIT sockets for outbound connections (0=off, 1=on, 2=loopback-only).
linux_tune_tcp_tw_reuse: 1

# ==============================================================================
# Netfilter Connection Tracking (sysctl)
# ==============================================================================

# Maximum connection tracking table entries (net.netfilter.nf_conntrack_max).
linux_tune_nf_conntrack_max: 65536

# Conntrack TIME_WAIT state timeout in seconds (net.netfilter.nf_conntrack_tcp_timeout_time_wait).
linux_tune_nf_conntrack_tcp_timeout_time_wait: 30

# ==============================================================================
# Custom Sysctl Overrides & Additions
# ==============================================================================

# Extra sysctl key/value pairs merged over built-in parameters.
# Set any key value to null (~) to omit a built-in parameter completely.
linux_tune_sysctl_extra: {}

# ==============================================================================
# PAM Resource Limits (/etc/security/limits.d/)
# ==============================================================================

# Domains receiving baseline nproc and nofile soft/hard limits.
# Both '*' and 'root' are included because PAM wildcard '*' excludes uid 0.
linux_tune_limits_domains:
  - "*"
  - "root"

# Default process count (nproc) and open file descriptor (nofile) limits.
linux_tune_limits_nproc_soft: 65536
linux_tune_limits_nproc_hard: 65536
linux_tune_limits_nofile_soft: 65536
linux_tune_limits_nofile_hard: 65536

# Additional custom PAM limit entries: list of { domain, type, item, value } dicts.
linux_tune_limits_extra: []
```

---

## 2. OS-Specific Variables (`roles/linux_tune/vars/<os_family>.yml`)

### `roles/linux_tune/vars/Debian.yml`

```yaml
# SPDX-License-Identifier: MIT-0
---
# vars file for linux_tune (Debian family)

linux_tune_sysctl_packages:
  - procps
  - kmod

linux_tune_limits_packages:
  - libpam-modules
```

### `roles/linux_tune/vars/RedHat.yml`

```yaml
# SPDX-License-Identifier: MIT-0
---
# vars file for linux_tune (RedHat family)

linux_tune_sysctl_packages:
  - procps-ng
  - kmod

linux_tune_limits_packages:
  - pam
```

---

## 3. Rendered Drop-In File Contracts

### `/etc/sysctl.d/99-zz-linux-tune.conf` (Default Output)

```ini
# Managed by Ansible (hifra01.utils.linux_tune) - DO NOT EDIT MANUALLY

### IMPROVE SYSTEM MEMORY MANAGEMENT ###
fs.file-max = 2097152
vm.swappiness = 10
vm.dirty_ratio = 40
vm.dirty_background_ratio = 2

### GENERAL NETWORK SECURITY OPTIONS ###
net.ipv4.tcp_synack_retries = 2
net.ipv4.ip_local_port_range = 2000 65535
net.ipv4.tcp_rfc1337 = 1
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_keepalive_time = 300
net.ipv4.tcp_keepalive_probes = 5
net.ipv4.tcp_keepalive_intvl = 15

### TUNING NETWORK PERFORMANCE ###
net.core.rmem_default = 262144
net.core.rmem_max = 16777216
net.core.wmem_default = 262144
net.core.wmem_max = 16777216
net.core.somaxconn = 4096
net.core.netdev_max_backlog = 65536
net.core.optmem_max = 25165824
net.ipv4.tcp_rmem = 8192 87380 16777216
net.ipv4.udp_rmem_min = 16384
net.ipv4.tcp_wmem = 8192 65536 16777216
net.ipv4.udp_wmem_min = 16384
net.ipv4.tcp_max_tw_buckets = 1440000
net.ipv4.tcp_tw_reuse = 1

### NETFILTER CONNECTION TRACKING ###
net.netfilter.nf_conntrack_max = 65536
net.netfilter.nf_conntrack_tcp_timeout_time_wait = 30
```

### `/etc/modules-load.d/linux-tune.conf`

```ini
# Managed by Ansible (hifra01.utils.linux_tune) - DO NOT EDIT MANUALLY
nf_conntrack
```

### `/etc/security/limits.d/99-linux-tune.conf` (Default Output)

```text
# Managed by Ansible (hifra01.utils.linux_tune) - DO NOT EDIT MANUALLY

* soft nproc 65536
* hard nproc 65536
* soft nofile 65536
* hard nofile 65536
root soft nproc 65536
root hard nproc 65536
root soft nofile 65536
root hard nofile 65536
```

---

## 4. Handlers (`roles/linux_tune/handlers/main.yml`)

| Listener / Handler | Triggered When | Behavior |
|---|---|---|
| `reload system sysctl` | `linux_tune_sysctl_file` is created, modified, or removed while `linux_tune_sysctl_apply` is `true` | Runs `sysctl --system` (when `linux_tune_sysctl_strict: true`) or `sysctl -e --system` tolerating container read-only/absent `/proc/sys` keys (when `linux_tune_sysctl_strict: false`) so all active drop-ins and OS defaults are synchronized immediately. |

---

## 5. Pre-Flight Failure Contracts

The role MUST fail with an explicit `fail_msg` in `tasks/main.yml` or `tasks/validate.yml` before modifying any system files or runtime kernel settings in all of the following cases:

1. Host OS family not in `['Debian', 'RedHat']`.
2. Target drop-in paths invalid (`linux_tune_sysctl_file`, `linux_tune_modules_load_file`, or `linux_tune_limits_file` non-absolute, missing `.conf` suffix, or targeting `/etc/sysctl.conf` or `/etc/security/limits.conf`).
3. Out-of-range memory/VM tunables (`vm.swappiness` outside `0..200`, `vm.dirty_ratio` or `vm.dirty_background_ratio` outside `0..100`, `dirty_background_ratio >= dirty_ratio`, or `fs.file-max < 1`).
4. Inverted socket buffers (`net.core.rmem_default > net.core.rmem_max` or `net.core.wmem_default > net.core.wmem_max`).
5. Malformed or inverted port range (`net.ipv4.ip_local_port_range` not matching two integers `min max` with `1024 <= min < max <= 65535`).
6. Malformed or inverted 3-integer buffer vectors (`tcp_rmem`, `tcp_wmem`, or non-empty `tcp_mem` / `udp_mem` failing `0 < min <= default <= max`).
7. Invalid `linux_tune_sysctl_extra` (not a mapping, or contains invalid sysctl key syntax).
8. Invalid PAM limits configuration (`linux_tune_limits_domains` empty when `linux_tune_limits_extra` is empty, invalid `type` not in `['soft', 'hard', '-']`, invalid `item`, `soft > hard` for any `(domain, item)` pair, or numeric `nofile` limit exceeding active `fs.file-max`).
