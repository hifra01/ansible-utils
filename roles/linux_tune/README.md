# Linux Tune Role (`hifra01.utils.linux_tune`)

Ansible role to tune Linux kernel parameters (`sysctl`), Netfilter connection tracking (`nf_conntrack`), and PAM user/root process and open-file resource limits (`nproc`, `nofile`) for high-traffic web/API, proxy/NAT, and database servers.

## Supported Platforms

* **Debian Family**: Debian 12 (Bookworm), Debian 13 (Trixie), Ubuntu 22.04 (Jammy), Ubuntu 24.04 (Noble), Ubuntu 26.04 (Resolute)
* **RedHat Family**: Rocky Linux 8, 9 & 10, AlmaLinux 8, 9 & 10, RHEL 8, 9 & 10

## Requirements

* `ansible-core >= 2.21.0`
* Collection dependencies (declared in `galaxy.yml`):
  * `community.general >= 9.0.0`
* Fact gathering (`gather_facts: true`) must be enabled.
* Root / `become: true` privileges on target hosts.

## Role Variables

### Global Toggles & Drop-In Paths (`defaults/main.yml`)

| Variable | Default | Description |
|---|---|---|
| `linux_tune_sysctl_enabled` | `true` | Enable sysctl drop-in management (`false` removes managed sysctl and modules-load files and reloads remaining system sysctl configs) |
| `linux_tune_sysctl_file` | `"/etc/sysctl.d/99-zz-linux-tune.conf"` | Managed sysctl drop-in file (`99-zz-` sorts after `99-sysctl.conf` so it overrides `/etc/sysctl.conf` across reboots) |
| `linux_tune_sysctl_apply` | `true` | Apply runtime `/proc/sys` drift immediately and run `sysctl --system` when `linux_tune_sysctl_file` changes or is removed |
| `linux_tune_sysctl_strict` | `false` | When `false`, container-restricted or read-only `/proc/sys` keys and missing `/lib/modules` are skipped cleanly; when `true`, any unavailable key fails |
| `linux_tune_memory_enabled` | `true` | Enable memory and file descriptor sysctl parameters |
| `linux_tune_network_security_enabled` | `true` | Enable TCP/IP security and keepalive sysctl parameters |
| `linux_tune_network_performance_enabled` | `true` | Enable socket buffer, backlog, and TIME_WAIT sysctl parameters |
| `linux_tune_conntrack_enabled` | `true` | Enable `nf_conntrack` module persistence/loading and `net.netfilter.nf_conntrack_*` parameters |
| `linux_tune_modules_load_file` | `"/etc/modules-load.d/linux-tune.conf"` | Managed `/etc/modules-load.d/` file for persistent `nf_conntrack` loading |
| `linux_tune_limits_enabled` | `true` | Enable PAM resource limits drop-in management (`false` removes `linux_tune_limits_file`) |
| `linux_tune_limits_file` | `"/etc/security/limits.d/99-linux-tune.conf"` | Managed PAM limits drop-in file (leaves `/etc/security/limits.conf` untouched) |

### Memory & File Descriptor Parameters

| Variable | Sysctl Key | Default | Description |
|---|---|---|---|
| `linux_tune_fs_file_max` | `fs.file-max` | `2097152` | Global kernel maximum open file descriptors |
| `linux_tune_vm_swappiness` | `vm.swappiness` | `10` | Kernel swap aggressiveness (`0..200`) |
| `linux_tune_vm_dirty_ratio` | `vm.dirty_ratio` | `40` | Maximum dirty RAM percentage before synchronous write throttling (`0..100`) |
| `linux_tune_vm_dirty_background_ratio` | `vm.dirty_background_ratio` | `2` | Dirty RAM percentage triggering background flush (`< vm.dirty_ratio`) |

### Network Security & TCP/IP Parameters

| Variable | Sysctl Key | Default | Description |
|---|---|---|---|
| `linux_tune_tcp_synack_retries` | `net.ipv4.tcp_synack_retries` | `2` | Passive TCP SYN+ACK retransmission attempts (`0..255`) |
| `linux_tune_ip_local_port_range` | `net.ipv4.ip_local_port_range` | `"2000 65535"` | Outbound ephemeral port range (`1024 <= min < max <= 65535`) |
| `linux_tune_tcp_rfc1337` | `net.ipv4.tcp_rfc1337` | `1` | RFC 1337 TIME_WAIT assassination protection (`0` or `1`) |
| `linux_tune_tcp_fin_timeout` | `net.ipv4.tcp_fin_timeout` | `15` | FIN_WAIT_2 socket timeout in seconds |
| `linux_tune_tcp_keepalive_time` | `net.ipv4.tcp_keepalive_time` | `300` | Idle seconds before sending TCP keepalive probes |
| `linux_tune_tcp_keepalive_probes` | `net.ipv4.tcp_keepalive_probes` | `5` | Number of keepalive probes before closing dead connections |
| `linux_tune_tcp_keepalive_intvl` | `net.ipv4.tcp_keepalive_intvl` | `15` | Seconds between keepalive probes |

### Network Buffers, Backlogs & Conntrack Parameters

| Variable | Sysctl Key | Default | Description |
|---|---|---|---|
| `linux_tune_rmem_default` | `net.core.rmem_default` | `262144` | Default per-socket receive buffer in bytes (`<= rmem_max`) |
| `linux_tune_rmem_max` | `net.core.rmem_max` | `16777216` | Maximum per-socket receive buffer in bytes |
| `linux_tune_wmem_default` | `net.core.wmem_default` | `262144` | Default per-socket send buffer in bytes (`<= wmem_max`) |
| `linux_tune_wmem_max` | `net.core.wmem_max` | `16777216` | Maximum per-socket send buffer in bytes |
| `linux_tune_somaxconn` | `net.core.somaxconn` | `4096` | Maximum `listen()` socket accept backlog |
| `linux_tune_netdev_max_backlog` | `net.core.netdev_max_backlog` | `65536` | Maximum packets queued on interface receive ring |
| `linux_tune_optmem_max` | `net.core.optmem_max` | `25165824` | Maximum ancillary socket option buffer size in bytes |
| `linux_tune_tcp_mem` | `net.ipv4.tcp_mem` | `""` | Total TCP page vector `[low, pressure, high]` (omitted when empty to preserve kernel RAM auto-calculation) |
| `linux_tune_udp_mem` | `net.ipv4.udp_mem` | `""` | Total UDP page vector `[low, pressure, high]` (omitted when empty to preserve kernel RAM auto-calculation) |
| `linux_tune_tcp_rmem` | `net.ipv4.tcp_rmem` | `"8192 87380 16777216"` | TCP receive buffer auto-tuning `[min, default, max]` |
| `linux_tune_udp_rmem_min` | `net.ipv4.udp_rmem_min` | `16384` | Minimum UDP receive buffer in bytes |
| `linux_tune_tcp_wmem` | `net.ipv4.tcp_wmem` | `"8192 65536 16777216"` | TCP send buffer auto-tuning `[min, default, max]` |
| `linux_tune_udp_wmem_min` | `net.ipv4.udp_wmem_min` | `16384` | Minimum UDP send buffer in bytes |
| `linux_tune_tcp_max_tw_buckets` | `net.ipv4.tcp_max_tw_buckets` | `1440000` | Maximum simultaneous TIME_WAIT sockets |
| `linux_tune_tcp_tw_reuse` | `net.ipv4.tcp_tw_reuse` | `1` | Reuse TIME_WAIT sockets (`0`, `1`, or `2`) |
| `linux_tune_nf_conntrack_max` | `net.netfilter.nf_conntrack_max` | `65536` | Maximum Netfilter connection tracking entries |
| `linux_tune_nf_conntrack_tcp_timeout_time_wait` | `net.netfilter.nf_conntrack_tcp_timeout_time_wait` | `30` | Netfilter conntrack TIME_WAIT timeout in seconds |
| `linux_tune_sysctl_extra` | Custom sysctl keys | `{}` | Dictionary merged over built-in sysctls; set any key to `null` (`~`) to omit it |

### PAM Resource Limits Parameters

| Variable | Default | Description |
|---|---|---|
| `linux_tune_limits_domains` | `["*", "root"]` | PAM domains receiving baseline `nproc` and `nofile` limits (`root` is listed explicitly because `*` excludes uid 0) |
| `linux_tune_limits_nproc_soft` | `65536` | Soft max processes (`nproc`) |
| `linux_tune_limits_nproc_hard` | `65536` | Hard max processes (`nproc`, `>= soft`) |
| `linux_tune_limits_nofile_soft` | `65536` | Soft max open files (`nofile`, `<= fs.file-max`) |
| `linux_tune_limits_nofile_hard` | `65536` | Hard max open files (`nofile`, `>= soft` and `<= fs.file-max`) |
| `linux_tune_limits_extra` | `[]` | Extra PAM entries as `{ domain, type, item, value }` dicts |

## Operational Notes

* **Containers vs. Bare Metal / VMs**: `linux_tune_sysctl_strict: false` (default) ensures the complete `/etc/sysctl.d/99-zz-linux-tune.conf` drop-in is rendered while safely skipping host-global `/proc/sys` keys that are read-only or hidden in container namespaces. Set `linux_tune_sysctl_strict: true` on bare-metal/VM hosts when every parameter must be writable immediately.
* **PAM Limits Scope**: Entries under `/etc/security/limits.d/99-linux-tune.conf` apply to login and PAM-authenticated sessions. Systemd service units manage their own `LimitNOFILE`/`LimitNPROC` directives independently.

## Example Playbooks

### Default High-Traffic Server Tuning

```yaml
- name: Apply baseline Linux kernel and PAM resource limits tuning
  hosts: web_servers
  become: true
  roles:
    - role: hifra01.utils.linux_tune
```

### Database Host Customization

```yaml
- name: Tune database server with lower dirty ratio and memlock limits
  hosts: db_servers
  become: true
  roles:
    - role: hifra01.utils.linux_tune
      vars:
        linux_tune_vm_swappiness: 1
        linux_tune_vm_dirty_ratio: 15
        linux_tune_vm_dirty_background_ratio: 3
        linux_tune_conntrack_enabled: false
        linux_tune_limits_extra:
          - domain: "postgres"
            type: "soft"
            item: "memlock"
            value: "unlimited"
          - domain: "postgres"
            type: "hard"
            item: "memlock"
            value: "unlimited"
```

## License

MIT
