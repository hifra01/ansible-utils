# Data Model: Linux Server Kernel and Resource Limits Tuning Role (`linux_tune`)

**Feature**: `011-linux-tune-role`  
**Date**: 2026-11-28  
**Spec**: [spec.md](spec.md)

## 1. Entities & Schema

### Entity 1: Control & Drop-In Path Variables

Top-level toggles and target paths controlling which tuning subsystems run and where drop-in files are written.

| Variable | Type | Default | Constraints / Validation Rules |
|---|---|---|---|
| `linux_tune_sysctl_enabled` | `boolean` | `true` | Controls management of `linux_tune_sysctl_file` (and `linux_tune_modules_load_file` when conntrack is enabled). When `false`, managed sysctl and modules-load files are ensured absent. |
| `linux_tune_sysctl_file` | `string` | `"/etc/sysctl.d/99-zz-linux-tune.conf"` | Non-empty absolute path ending in `.conf`; MUST NOT equal `"/etc/sysctl.conf"`. |
| `linux_tune_sysctl_apply` | `boolean` | `true` | Controls whether runtime `/proc/sys` drift sync and `sysctl --system` reloads are executed. |
| `linux_tune_sysctl_strict` | `boolean` | `false` | When `false`, absent/read-only `/proc/sys` keys and container module-load limitations are skipped cleanly; when `true`, any missing/unwritable key or failed reload/modprobe fails execution. |
| `linux_tune_memory_enabled` | `boolean` | `true` | Enables memory and file-descriptor sysctl parameters (`fs.file-max`, `vm.*`). |
| `linux_tune_network_security_enabled` | `boolean` | `true` | Enables TCP/IP security and keepalive sysctl parameters. |
| `linux_tune_network_performance_enabled` | `boolean` | `true` | Enables socket buffer, backlog, and TIME_WAIT sysctl parameters. |
| `linux_tune_conntrack_enabled` | `boolean` | `true` | Enables `nf_conntrack` module persistence/loading and `net.netfilter.nf_conntrack_*` sysctl parameters. |
| `linux_tune_modules_load_file` | `string` | `"/etc/modules-load.d/linux-tune.conf"` | Non-empty absolute path ending in `.conf`. |
| `linux_tune_limits_enabled` | `boolean` | `true` | Controls management of `linux_tune_limits_file`. When `false`, managed limits file is ensured absent. |
| `linux_tune_limits_file` | `string` | `"/etc/security/limits.d/99-linux-tune.conf"` | Non-empty absolute path ending in `.conf`; MUST NOT equal `"/etc/security/limits.conf"`. |

---

### Entity 2: Sysctl Tunable Parameters & Effective Map (`_linux_tune_effective_sysctl`)

Built-in kernel parameters grouped by category, plus `linux_tune_sysctl_extra` overrides. Any parameter set to `null` (`none`) or empty string `""` is omitted from the rendered drop-in file and runtime sync.

| Role Variable | Target `sysctl` Key | Category Toggle | Default | Validation Constraints |
|---|---|---|---|---|
| `linux_tune_fs_file_max` | `fs.file-max` | `linux_tune_memory_enabled` | `2097152` | Positive integer (`>= 1`) |
| `linux_tune_vm_swappiness` | `vm.swappiness` | `linux_tune_memory_enabled` | `10` | Integer in `0..200` |
| `linux_tune_vm_dirty_ratio` | `vm.dirty_ratio` | `linux_tune_memory_enabled` | `40` | Integer in `0..100`; MUST be `> vm.dirty_background_ratio` when both are set |
| `linux_tune_vm_dirty_background_ratio` | `vm.dirty_background_ratio` | `linux_tune_memory_enabled` | `2` | Integer in `0..100`; MUST be `< vm.dirty_ratio` when both are set |
| `linux_tune_tcp_synack_retries` | `net.ipv4.tcp_synack_retries` | `linux_tune_network_security_enabled` | `2` | Integer in `0..255` |
| `linux_tune_ip_local_port_range` | `net.ipv4.ip_local_port_range` | `linux_tune_network_security_enabled` | `"2000 65535"` | Two integers `"min max"` with `1024 <= min < max <= 65535` |
| `linux_tune_tcp_rfc1337` | `net.ipv4.tcp_rfc1337` | `linux_tune_network_security_enabled` | `1` | Must be `0` or `1` |
| `linux_tune_tcp_fin_timeout` | `net.ipv4.tcp_fin_timeout` | `linux_tune_network_security_enabled` | `15` | Positive integer (`>= 1`) |
| `linux_tune_tcp_keepalive_time` | `net.ipv4.tcp_keepalive_time` | `linux_tune_network_security_enabled` | `300` | Positive integer (`>= 1`) |
| `linux_tune_tcp_keepalive_probes` | `net.ipv4.tcp_keepalive_probes` | `linux_tune_network_security_enabled` | `5` | Positive integer (`>= 1`) |
| `linux_tune_tcp_keepalive_intvl` | `net.ipv4.tcp_keepalive_intvl` | `linux_tune_network_security_enabled` | `15` | Positive integer (`>= 1`) |
| `linux_tune_rmem_default` | `net.core.rmem_default` | `linux_tune_network_performance_enabled` | `262144` | Positive integer; MUST be `<= net.core.rmem_max` when both are set |
| `linux_tune_rmem_max` | `net.core.rmem_max` | `linux_tune_network_performance_enabled` | `16777216` | Positive integer; MUST be `>= net.core.rmem_default` when both are set |
| `linux_tune_wmem_default` | `net.core.wmem_default` | `linux_tune_network_performance_enabled` | `262144` | Positive integer; MUST be `<= net.core.wmem_max` when both are set |
| `linux_tune_wmem_max` | `net.core.wmem_max` | `linux_tune_network_performance_enabled` | `16777216` | Positive integer; MUST be `>= net.core.wmem_default` when both are set |
| `linux_tune_somaxconn` | `net.core.somaxconn` | `linux_tune_network_performance_enabled` | `4096` | Positive integer (`>= 1`) |
| `linux_tune_netdev_max_backlog` | `net.core.netdev_max_backlog` | `linux_tune_network_performance_enabled` | `65536` | Positive integer (`>= 1`) |
| `linux_tune_optmem_max` | `net.core.optmem_max` | `linux_tune_network_performance_enabled` | `25165824` | Positive integer (`>= 1`) |
| `linux_tune_tcp_mem` | `net.ipv4.tcp_mem` | `linux_tune_network_performance_enabled` | `""` | Omitted when empty; when non-empty, three integers `"low pressure high"` with `0 < low <= pressure <= high` |
| `linux_tune_udp_mem` | `net.ipv4.udp_mem` | `linux_tune_network_performance_enabled` | `""` | Omitted when empty; when non-empty, three integers `"low pressure high"` with `0 < low <= pressure <= high` |
| `linux_tune_tcp_rmem` | `net.ipv4.tcp_rmem` | `linux_tune_network_performance_enabled` | `"8192 87380 16777216"` | Three integers `"min default max"` with `0 < min <= default <= max` |
| `linux_tune_udp_rmem_min` | `net.ipv4.udp_rmem_min` | `linux_tune_network_performance_enabled` | `16384` | Positive integer (`>= 1`) |
| `linux_tune_tcp_wmem` | `net.ipv4.tcp_wmem` | `linux_tune_network_performance_enabled` | `"8192 65536 16777216"` | Three integers `"min default max"` with `0 < min <= default <= max` |
| `linux_tune_udp_wmem_min` | `net.ipv4.udp_wmem_min` | `linux_tune_network_performance_enabled` | `16384` | Positive integer (`>= 1`) |
| `linux_tune_tcp_max_tw_buckets` | `net.ipv4.tcp_max_tw_buckets` | `linux_tune_network_performance_enabled` | `1440000` | Positive integer (`>= 1`) |
| `linux_tune_tcp_tw_reuse` | `net.ipv4.tcp_tw_reuse` | `linux_tune_network_performance_enabled` | `1` | Integer in `0..2` |
| `linux_tune_nf_conntrack_max` | `net.netfilter.nf_conntrack_max` | `linux_tune_conntrack_enabled` | `65536` | Positive integer (`>= 1`) |
| `linux_tune_nf_conntrack_tcp_timeout_time_wait` | `net.netfilter.nf_conntrack_tcp_timeout_time_wait` | `linux_tune_conntrack_enabled` | `30` | Positive integer (`>= 1`) |
| `linux_tune_sysctl_extra` | Custom mapping | Always merged when `linux_tune_sysctl_enabled` | `{}` | Mapping of valid dot-separated sysctl key names (`^[a-z0-9_]+(\.[A-Za-z0-9_-]+(/[A-Za-z0-9_-]+)?)+$`) to scalar values or `null` (to omit a built-in key) |

---

### Entity 3: PAM Resource Limit Entry (`_linux_tune_effective_limits`)

Built-in rules are generated from `linux_tune_limits_domains` (default `["*", "root"]`) crossed with `nproc` (`soft`/`hard`) and `nofile` (`soft`/`hard`), followed by entries in `linux_tune_limits_extra`.

| Variable / Field | Type | Default | Constraints / Validation Rules |
|---|---|---|---|
| `linux_tune_limits_domains` | `list[string]` | `["*", "root"]` | Non-empty list of non-empty PAM domain strings when `linux_tune_limits_enabled` is `true` and `linux_tune_limits_extra` is empty |
| `linux_tune_limits_nproc_soft` | `int` or `"unlimited"` | `65536` | Positive integer (`>= 1`) or `"unlimited"`; MUST be `<= linux_tune_limits_nproc_hard` when both are integers |
| `linux_tune_limits_nproc_hard` | `int` or `"unlimited"` | `65536` | Positive integer (`>= 1`) or `"unlimited"` |
| `linux_tune_limits_nofile_soft` | `int` or `"unlimited"` | `65536` | Positive integer (`>= 1`) or `"unlimited"`; MUST be `<= linux_tune_limits_nofile_hard` when both are integers, and `<= fs.file-max` when numeric and `fs.file-max` is enabled |
| `linux_tune_limits_nofile_hard` | `int` or `"unlimited"` | `65536` | Positive integer (`>= 1`) or `"unlimited"`; MUST be `<= fs.file-max` when numeric and `fs.file-max` is enabled |
| `linux_tune_limits_extra` | `list[dict]` | `[]` | Each item requires `domain` (non-empty string), `type` (`soft`, `hard`, or `-`), `item` (valid PAM limit item such as `nofile`, `nproc`, `memlock`, `core`, `stack`, `as`, `data`, `fsize`, `locks`, `msgqueue`, `nice`, `rtprio`, `sigpending`), and `value` (`int >= 0` or `"unlimited"`). Matching `(domain, item)` pairs MUST satisfy `soft <= hard`. |

---

## 2. State & Lifecycle Transition Matrix

| `linux_tune_sysctl_enabled` | `linux_tune_conntrack_enabled` | `linux_tune_sysctl_apply` | `linux_tune_limits_enabled` | Sysctl Drop-In File | Modules-Load File & `nf_conntrack` | Runtime `/proc/sys` Behavior | PAM Limits Drop-In File |
|---|---|---|---|---|---|---|---|
| `true` | `true` | `true` | `true` | Rendered (`99-zz-linux-tune.conf`) | Rendered (`nf_conntrack`); loaded if `/sys/module/nf_conntrack` missing | Drift synced immediately; `sysctl --system` run on file change | Rendered (`99-linux-tune.conf`) |
| `true` | `false` | `true` | `true` | Rendered without `nf_conntrack_*` keys | Modules-load file ensured absent | Drift synced for enabled categories; `sysctl --system` run on change | Rendered (`99-linux-tune.conf`) |
| `true` | `true` | `false` | `true` | Rendered (`99-zz-linux-tune.conf`) | Modules-load file rendered; no runtime `modprobe` required | Disk-only update; runtime `/proc/sys` untouched until reboot | Rendered (`99-linux-tune.conf`) |
| `false` | any | `true` | `true` | Ensured absent | Modules-load file ensured absent | If sysctl file existed and was removed, `sysctl --system` reloads OS defaults | Rendered (`99-linux-tune.conf`) |
| `false` | any | any | `false` | Ensured absent | Modules-load file ensured absent | Reloaded if removed and `sysctl_apply: true`; otherwise no-op | Ensured absent |
