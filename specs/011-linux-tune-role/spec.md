# Feature Specification: Linux Server Kernel and Resource Limits Tuning Role (`linux_tune`)

**Feature Branch**: `011-linux-tune-role`

**Created**: 2026-11-28

**Status**: Draft

**Input**: User description: "create new ansible role to tune linux server based on referenced file. name branch based on constitution."

## Clarifications

### Session 2026-11-28

- Q: Which baseline default values should the role ship with for the four kernel parameters where your uploaded `sysctl.conf` differs from the high-traffic tuning guide? (FR-008) → A: Match `sysctl.conf` (`vm.dirty_ratio = 40`, `optmem_max = 25165824`, `nf_conntrack_max = 65536`), adjusting only `rmem_default`/`wmem_default = 262144` so `default <= max` holds.
- Q: Should resource limit tuning manage only PAM login limits (`/etc/security/limits.d/`), or also support systemd service manager default limits (`/etc/systemd/system.conf.d/`) for background daemons? (FR-007) → A: Manage PAM limits only (`/etc/security/limits.d/99-linux-tune.conf`), leaving systemd daemon limits to service units.
- Q: Should the default sysctl drop-in filename sort after `99-sysctl.conf` (for example `/etc/sysctl.d/99-zz-linux-tune.conf`) so `linux_tune` takes precedence over `/etc/sysctl.conf` across reboots, or keep `/etc/sysctl.d/99-linux-tune.conf` so `/etc/sysctl.conf` overrides win? (FR-004) → A: Default to `/etc/sysctl.d/99-zz-linux-tune.conf` so `linux_tune` sorts after `99-sysctl.conf` and wins across reboots.
- Q: When previously managed sysctl keys are removed or `linux_tune_sysctl_enabled` is set to `false` (while `linux_tune_sysctl_apply` is `true`), how should live runtime kernel settings be handled? (FR-004) → A: Reload remaining system sysctl configs (`sysctl --system`) whenever the drop-in file changes or is removed, restoring any OS-defined defaults immediately.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Tune Kernel Memory, Network Stack, and Connection Tracking Parameters (Priority: P1)

Operators managing high-traffic web/API, proxy/NAT, and database Linux servers need to apply baseline kernel parameter tuning across memory and file-descriptor management, TCP/IP security and keepalive behavior, socket buffers, connection backlogs, TIME_WAIT handling, and Netfilter connection tracking so that tuned settings take effect immediately at runtime and persist across server reboots via a dedicated drop-in configuration file (`/etc/sysctl.d/99-zz-linux-tune.conf`).

**Why this priority**: Applying and persisting kernel memory, TCP/IP, socket buffer, and connection-tracking tuning is the core capability required to prevent connection drops, ephemeral port exhaustion, conntrack table overflow, and premature swapping on high-traffic Linux servers.

**Independent Test**: Can be fully tested by applying the `linux_tune` role with default settings to a clean supported Linux host, verifying that `/etc/sysctl.d/99-zz-linux-tune.conf` is created with all enabled parameters, verifying that Netfilter connection tracking module loading is configured when conntrack tuning is enabled, verifying that writable runtime kernel parameters match their configured values, and confirming that a second run makes zero changes (idempotent).

**Acceptance Scenarios**:

1. **Given** a clean supported Linux host (`Debian`-family or `RedHat`-family), **When** the operator applies the `linux_tune` role with default settings, **Then** `/etc/sysctl.d/99-zz-linux-tune.conf` is rendered with all enabled memory, network security, network performance, and connection-tracking parameters, boot-time `nf_conntrack` module loading is configured (and loaded at runtime when available), and all writable runtime kernel parameters are applied immediately.
2. **Given** an already tuned host with unchanged role variables, **When** the operator re-runs the `linux_tune` role, **Then** no files are rewritten, no kernel parameters are re-applied unnecessarily, and the run completes with zero changes (idempotent).
3. **Given** a previously tuned host where `linux_tune_sysctl_enabled` is changed to `false`, **When** the operator applies the role, **Then** `/etc/sysctl.d/99-zz-linux-tune.conf` and `/etc/modules-load.d/linux-tune.conf` are removed cleanly while leaving vendor `/etc/sysctl.conf` untouched, and remaining system sysctl configurations are reloaded immediately when `linux_tune_sysctl_apply` is `true` so any OS-defined defaults take effect at runtime.

---

### User Story 2 - Configure User and Root PAM Resource Limits (Priority: P2)

System administrators need to configure persistent soft and hard process (`nproc`) and open file descriptor (`nofile`) resource limits for both regular users (`*`) and `root` via a dedicated PAM limits drop-in file (`/etc/security/limits.d/99-linux-tune.conf`) so high-concurrency services and interactive administrative sessions do not hit low OS defaults without overwriting the vendor `/etc/security/limits.conf`.

**Why this priority**: Raising global kernel file-descriptor capacity (`fs.file-max`) alone is insufficient if user-space login and PAM sessions remain constrained by low per-user `nofile` and `nproc` defaults.

**Independent Test**: Can be independently tested by applying the `linux_tune` role on a clean Linux host, verifying `/etc/security/limits.d/99-linux-tune.conf` contains soft and hard `nproc` and `nofile` entries set to `65536` for both `*` and `root`, verifying `/etc/security/limits.conf` remains unaltered, and confirming a new PAM login session inherits the configured limits.

**Acceptance Scenarios**:

1. **Given** a clean supported Linux host with default `linux_tune` settings, **When** the role is applied, **Then** `/etc/security/limits.d/99-linux-tune.conf` is created containing all 8 baseline rules (`*` and `root` with soft and hard `nproc` and `nofile` set to `65536`), `/etc/security/limits.conf` is untouched, and new PAM sessions reflect the configured limits.
2. **Given** custom values for `linux_tune_limits_nofile_*`, `linux_tune_limits_nproc_*`, or per-user/per-group entries in `linux_tune_limits_extra`, **When** the role is applied, **Then** `/etc/security/limits.d/99-linux-tune.conf` reflects the custom entries idempotently.
3. **Given** a host where `linux_tune_limits_enabled` is set to `false`, **When** the role is applied, **Then** `/etc/security/limits.d/99-linux-tune.conf` is removed cleanly.

---

### User Story 3 - Customize, Override, and Validate Workload-Specific Tuning Profiles (Priority: P3)

Platform engineers need to tailor tuning to specific workloads (for example, lowering `vm.swappiness` or `vm.dirty_ratio` for databases, raising socket buffer limits for 10G+ interfaces, explicitly configuring `tcp_mem`/`udp_mem` vectors when needed, disabling Netfilter conntrack tuning on stateless hosts, or appending custom parameters via `linux_tune_sysctl_extra`) while relying on pre-flight validation to catch dangerous or contradictory settings before modifying the host.

**Why this priority**: Production fleets combine diverse roles (web proxies, databases, NAT gateways, stateless workers) that need safe overrides and strict guardrails against misconfigured thresholds.

**Independent Test**: Can be independently tested by supplying workload overrides and `linux_tune_sysctl_extra` (including setting an override to `null` to omit a key and toggling `linux_tune_conntrack_enabled: false`), verifying only expected keys appear in `/etc/sysctl.d/99-zz-linux-tune.conf`; and separately passing invalid combinations (such as `rmem_default > rmem_max` or `soft > hard` limits) to verify pre-flight validation fails before any files or kernel state change.

**Acceptance Scenarios**:

1. **Given** custom overrides for built-in variables or entries in `linux_tune_sysctl_extra` (including setting a key to `null` or disabling a category such as `linux_tune_conntrack_enabled: false`), **When** the role is applied, **Then** targeted parameters are updated, omitted keys and disabled categories are excluded from `/etc/sysctl.d/99-zz-linux-tune.conf`, and remaining active defaults stay intact.
2. **Given** default empty values for `linux_tune_tcp_mem` and `linux_tune_udp_mem`, **When** the role is applied, **Then** `net.ipv4.tcp_mem` and `net.ipv4.udp_mem` are omitted so the kernel retains RAM-proportional auto-tuning; when explicitly provided as valid 3-integer vectors, they are rendered and applied.
3. **Given** invalid or contradictory parameters (such as `rmem_default > rmem_max`, `wmem_default > wmem_max`, `dirty_background_ratio >= dirty_ratio`, inverted port ranges or buffer triplets, or `soft > hard` PAM limits), **When** the role is executed, **Then** pre-flight validation fails fast with a clear diagnostic error before modifying any files or live kernel settings.

---

### Edge Cases

- **Unsupported operating system family**: When executed on an OS family outside `Debian` and `RedHat`, execution fails immediately at the start with a descriptive error before installing packages or altering configuration files.
- **Unloaded `nf_conntrack` kernel module**: On minimal hosts where Netfilter connection tracking is not yet loaded, `/proc/sys/net/netfilter/nf_conntrack_*` keys do not exist until `nf_conntrack` is loaded; when `linux_tune_conntrack_enabled` is `true`, the role loads `nf_conntrack` (when available in the kernel) and persists it in `/etc/modules-load.d/linux-tune.conf` before applying kernel parameters, and removes that file when conntrack or sysctl tuning is disabled.
- **Containerized or namespace-restricted environments**: In Linux containers or restricted network namespaces, certain host-global `/proc/sys` keys (such as `net.core.rmem_max`, `net.core.wmem_max`, `net.core.optmem_max`, `net.core.netdev_max_backlog`, or `net.netfilter.nf_conntrack_max`) may be absent or read-only. When `linux_tune_sysctl_strict` is `false` (default), the role persists the full drop-in file on disk, applies every present and writable `/proc/sys` parameter at runtime, and cleanly skips unavailable or read-only `/proc/sys` entries without failing; when `linux_tune_sysctl_strict` is `true`, missing or unwritable `/proc/sys` keys fail execution.
- **Inverted socket buffer defaults vs. maximums**: Legacy configs sometimes set `net.core.rmem_default` or `net.core.wmem_default` larger than `rmem_max` or `wmem_max`; pre-flight validation enforces `rmem_default <= rmem_max` and `wmem_default <= wmem_max`, as well as `min <= default <= max` across 3-integer TCP/UDP buffer vectors.
- **PAM wildcard (`*`) exclusion of `root`**: In Linux PAM resource limits syntax, the `*` wildcard domain does not apply to `root` (`uid 0`); the default `linux_tune_limits_domains` list (`["*", "root"]`) explicitly includes both `*` and `root` so superuser processes receive the same raised limits as non-root users.
- **File descriptor ceiling alignment**: Pre-flight validation ensures numeric PAM `nofile` soft and hard limits do not exceed `linux_tune_fs_file_max` (when memory/file-descriptor tuning is enabled) and that `soft <= hard`.
- **Both subsystems disabled**: When both `linux_tune_sysctl_enabled` and `linux_tune_limits_enabled` are `false`, any previously managed drop-in files are removed and subsequent runs complete cleanly with zero changes.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The `linux_tune` role MUST validate at the beginning of execution that the target host belongs to a supported OS family (`Debian` or `RedHat`), failing fast with a descriptive error message otherwise.
- **FR-002**: The `linux_tune` role MUST perform pre-flight validation of all enabled tuning parameters before modifying system files or live kernel settings, rejecting:
  - Invalid or empty sysctl parameter keys;
  - Out-of-range `vm.swappiness` (`0` to `200`) or dirty ratios (`0` to `100` with `dirty_background_ratio < dirty_ratio`);
  - Socket buffer defaults exceeding their maximums (`rmem_default > rmem_max` or `wmem_default > wmem_max`);
  - Malformed or inverted `ip_local_port_range` (must be two integers `min max` with `1024 <= min < max <= 65535`);
  - Malformed or inverted 3-integer vectors (`min <= default <= max`) for `tcp_rmem`, `tcp_wmem`, and (when non-empty) `tcp_mem` and `udp_mem`;
  - Invalid PAM limit types (outside `soft`, `hard`, `-`) or items, numeric `soft > hard` limits, or numeric `nofile` limits exceeding `linux_tune_fs_file_max` when memory tuning is enabled.
- **FR-003**: The `linux_tune` role MUST isolate OS-specific prerequisite package names (such as `procps` vs. `procps-ng` and kernel module utilities) in OS-family variable definitions (`Debian` and `RedHat`) and ensure required packages are installed when tuning is enabled.
- **FR-004**: When `linux_tune_sysctl_enabled` is `true`, the role MUST manage kernel parameters in a dedicated drop-in file (`linux_tune_sysctl_file`, default `"/etc/sysctl.d/99-zz-linux-tune.conf"`, mode `'0644'`, owned by `root:root`) without modifying `/etc/sysctl.conf`; when `linux_tune_sysctl_enabled` is `false`, the role MUST ensure `linux_tune_sysctl_file` is absent and, if the file existed and `linux_tune_sysctl_apply` is `true`, reload remaining system sysctl configurations (`sysctl --system`) so OS-defined defaults are restored immediately.
- **FR-005**: When `linux_tune_sysctl_enabled` and `linux_tune_conntrack_enabled` are both `true`, the role MUST persist `nf_conntrack` module loading in `linux_tune_modules_load_file` (default `"/etc/modules-load.d/linux-tune.conf"`, mode `'0644'`, owned by `root:root`) and ensure `nf_conntrack` is loaded at runtime when available in the host kernel prior to applying `net.netfilter.nf_conntrack_*` parameters; when either toggle is `false`, the role MUST ensure `linux_tune_modules_load_file` is absent.
- **FR-006**: When `linux_tune_sysctl_enabled` and `linux_tune_sysctl_apply` are both `true`, the role MUST apply configured kernel parameters to the active runtime kernel whenever values drift from the desired state, and reload system sysctl configurations (`sysctl --system`) whenever `linux_tune_sysctl_file` changes (including when previously managed keys are removed) so any OS-defined defaults for removed keys are restored immediately. When `linux_tune_sysctl_strict` is `false` (default), absent or read-only `/proc/sys` keys in containerized or restricted namespaces MUST be skipped cleanly while all writable keys are applied; when `linux_tune_sysctl_strict` is `true`, any missing or unwritable `/proc/sys` parameter MUST fail execution.
- **FR-007**: When `linux_tune_limits_enabled` is `true`, the role MUST manage PAM resource limits in a dedicated drop-in file (`linux_tune_limits_file`, default `"/etc/security/limits.d/99-linux-tune.conf"`, mode `'0644'`, owned by `root:root`), rendering soft and hard `nproc` and `nofile` entries for every domain in `linux_tune_limits_domains` plus any entries in `linux_tune_limits_extra`, without modifying `/etc/security/limits.conf`; when `linux_tune_limits_enabled` is `false`, the role MUST ensure `linux_tune_limits_file` is absent.
- **FR-008**: The `linux_tune` role MUST provide user-tunable, `linux_tune_`-prefixed variables with clear defaults and comments covering all parameters from the referenced configuration files and tuning guide:
  - **Control toggles and file paths**:
    - `linux_tune_sysctl_enabled` (`true`)
    - `linux_tune_sysctl_file` (`"/etc/sysctl.d/99-zz-linux-tune.conf"`)
    - `linux_tune_sysctl_apply` (`true`)
    - `linux_tune_sysctl_strict` (`false`)
    - `linux_tune_memory_enabled` (`true`)
    - `linux_tune_network_security_enabled` (`true`)
    - `linux_tune_network_performance_enabled` (`true`)
    - `linux_tune_conntrack_enabled` (`true`)
    - `linux_tune_modules_load_file` (`"/etc/modules-load.d/linux-tune.conf"`)
    - `linux_tune_limits_enabled` (`true`)
    - `linux_tune_limits_file` (`"/etc/security/limits.d/99-linux-tune.conf"`)
  - **Memory and file descriptor parameters**:
    - `linux_tune_fs_file_max` (`2097152` for `fs.file-max`)
    - `linux_tune_vm_swappiness` (`10` for `vm.swappiness`)
    - `linux_tune_vm_dirty_ratio` (`40` for `vm.dirty_ratio`)
    - `linux_tune_vm_dirty_background_ratio` (`2` for `vm.dirty_background_ratio`)
  - **Network security and TCP/IP behavior parameters**:
    - `linux_tune_tcp_synack_retries` (`2` for `net.ipv4.tcp_synack_retries`)
    - `linux_tune_ip_local_port_range` (`"2000 65535"` for `net.ipv4.ip_local_port_range`)
    - `linux_tune_tcp_rfc1337` (`1` for `net.ipv4.tcp_rfc1337`)
    - `linux_tune_tcp_fin_timeout` (`15` for `net.ipv4.tcp_fin_timeout`)
    - `linux_tune_tcp_keepalive_time` (`300` for `net.ipv4.tcp_keepalive_time`)
    - `linux_tune_tcp_keepalive_probes` (`5` for `net.ipv4.tcp_keepalive_probes`)
    - `linux_tune_tcp_keepalive_intvl` (`15` for `net.ipv4.tcp_keepalive_intvl`)
  - **Network buffers, backlogs, and TIME_WAIT parameters**:
    - `linux_tune_rmem_default` (`262144` for `net.core.rmem_default`)
    - `linux_tune_rmem_max` (`16777216` for `net.core.rmem_max`)
    - `linux_tune_wmem_default` (`262144` for `net.core.wmem_default`)
    - `linux_tune_wmem_max` (`16777216` for `net.core.wmem_max`)
    - `linux_tune_somaxconn` (`4096` for `net.core.somaxconn`)
    - `linux_tune_netdev_max_backlog` (`65536` for `net.core.netdev_max_backlog`)
    - `linux_tune_optmem_max` (`25165824` for `net.core.optmem_max`)
    - `linux_tune_tcp_mem` (`""` for `net.ipv4.tcp_mem`; omitted when empty to preserve kernel RAM-based auto-calculation)
    - `linux_tune_udp_mem` (`""` for `net.ipv4.udp_mem`; omitted when empty to preserve kernel RAM-based auto-calculation)
    - `linux_tune_tcp_rmem` (`"8192 87380 16777216"` for `net.ipv4.tcp_rmem`)
    - `linux_tune_udp_rmem_min` (`16384` for `net.ipv4.udp_rmem_min`)
    - `linux_tune_tcp_wmem` (`"8192 65536 16777216"` for `net.ipv4.tcp_wmem`)
    - `linux_tune_udp_wmem_min` (`16384` for `net.ipv4.udp_wmem_min`)
    - `linux_tune_tcp_max_tw_buckets` (`1440000` for `net.ipv4.tcp_max_tw_buckets`)
    - `linux_tune_tcp_tw_reuse` (`1` for `net.ipv4.tcp_tw_reuse`)
  - **Netfilter connection tracking parameters**:
    - `linux_tune_nf_conntrack_max` (`65536` for `net.netfilter.nf_conntrack_max`)
    - `linux_tune_nf_conntrack_tcp_timeout_time_wait` (`30` for `net.netfilter.nf_conntrack_tcp_timeout_time_wait`)
  - **Custom sysctl dictionary**:
    - `linux_tune_sysctl_extra` (`{}`: dictionary merged over built-in parameters; setting any key's value to `null` omits that key from the rendered config)
  - **PAM resource limit variables**:
    - `linux_tune_limits_domains` (`["*", "root"]`)
    - `linux_tune_limits_nproc_soft` (`65536`)
    - `linux_tune_limits_nproc_hard` (`65536`)
    - `linux_tune_limits_nofile_soft` (`65536`)
    - `linux_tune_limits_nofile_hard` (`65536`)
    - `linux_tune_limits_extra` (`[]`: list of dictionaries with `domain`, `type`, `item`, and `value`)
- **FR-009**: All operations MUST be strictly idempotent across repeated runs, comply with the collection's documentation and code-quality standards, be registered in the repository's continuous-integration matrix and role catalog, and pass verification across all 8 supported Linux distributions (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`, `Rocky Linux 10`, `Rocky Linux 9`, `Rocky Linux 8`).

### Key Entities

- **Sysctl Drop-In Configuration (`/etc/sysctl.d/99-zz-linux-tune.conf`)**: Persistent declarative kernel parameter file grouped by tuning category (memory management, network security, network performance, Netfilter connection tracking, and custom overrides).
- **Kernel Module Persistence Record (`/etc/modules-load.d/linux-tune.conf`)**: Boot-time kernel module entry ensuring `nf_conntrack` is loaded before sysctl settings are applied on reboot when connection-tracking tuning is active.
- **PAM Resource Limits Drop-In Configuration (`/etc/security/limits.d/99-linux-tune.conf`)**: Persistent PAM `nproc` and `nofile` soft/hard limit definitions for configured domains (`*`, `root`, and custom entries) isolated from vendor `/etc/security/limits.conf`.
- **Runtime Kernel State (`/proc/sys` tunables)**: Active kernel settings synchronized immediately upon configuration changes (respecting namespace writability under `linux_tune_sysctl_strict`).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Operators can apply baseline kernel and PAM resource limit tuning across all 8 supported Linux distributions (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`, `Rocky Linux 10`, `Rocky Linux 9`, `Rocky Linux 8`) in a single automated run without requiring a manual server reboot for writable runtime settings to take effect.
- **SC-002**: 100% of enabled kernel parameters are persisted in the managed drop-in configuration file, and 100% of kernel parameters writable in the target host's kernel namespace match their configured values immediately after execution.
- **SC-003**: 100% of configured PAM resource limit entries (`nproc` and `nofile` soft/hard limits for `*`, `root`, and any custom domains) are persisted in the managed limits drop-in file without altering `/etc/security/limits.conf`, and new login sessions reflect the configured limits (`65536` by default).
- **SC-004**: Running the role a second consecutive time with unchanged inputs produces 0 changed tasks and 0 configuration file rewrites across all 8 supported Linux distributions.
- **SC-005**: 100% of invalid or contradictory tuning configurations (such as default socket buffers exceeding maximum socket buffers, inverted dirty ratios or port ranges, or soft limits exceeding hard limits) are rejected during pre-flight validation before any system file or live kernel setting is modified.
- **SC-006**: Repository linting checks pass with zero errors and automated multi-distribution verification passes across all 8 target Linux distributions.

## Assumptions

- Target hosts run a supported `Debian`-family (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`) or `RedHat`-family (`Rocky Linux 8`, `Rocky Linux 9`, `Rocky Linux 10`) Linux distribution with superuser (`root`) privileges.
- The role name is `linux_tune` (`hifra01.utils.linux_tune`), matching the collection's descriptive `snake_case` naming convention (`linux_users`, `disk_mount`, `apt_mirror`).
- Dedicated drop-in files (`/etc/sysctl.d/99-zz-linux-tune.conf` and `/etc/security/limits.d/99-linux-tune.conf`) are managed instead of overwriting `/etc/sysctl.conf` or `/etc/security/limits.conf` so vendor defaults and co-located service roles (such as `redis`) remain isolated; the `99-zz-` prefix ensures `linux_tune` sorts alphabetically after `99-sysctl.conf` and lower-numbered distribution drop-ins across reboots.
- Safe defaults reconcile discrepancies found between the raw uploaded `sysctl.conf` snippet and the accompanying high-traffic Linux tuning guide:
  1. `net.core.rmem_default` and `net.core.wmem_default` default to `262144` (256 KiB) rather than `31457280` (30 MiB) so default per-socket buffers never exceed `rmem_max`/`wmem_max` (`16777216`, 16 MiB) or exhaust RAM under high concurrency.
  2. All other enabled kernel parameters match the referenced `sysctl.conf` directly, including `vm.dirty_ratio` (`40`), `net.core.optmem_max` (`25165824`), and `net.netfilter.nf_conntrack_max` (`65536`), and every parameter remains directly user-overridable.
  3. `net.ipv4.tcp_mem` and `net.ipv4.udp_mem` default to empty/omitted, matching the commented-out lines in `sysctl.conf` and the tuning guide's recommendation to rely on kernel RAM-proportional auto-calculation unless explicitly set.
- PAM limits in `/etc/security/limits.d/` govern login and PAM-authenticated user sessions only; systemd manager default limits (`/etc/systemd/system.conf.d/`), per-unit systemd service `LimitNOFILE`/`LimitNPROC` overrides, CPU power/governor profiles, disk I/O schedulers, and Transparent Huge Pages (THP) tuning are out of scope for this role.
