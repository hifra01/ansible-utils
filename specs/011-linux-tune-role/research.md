# Technical Research: Linux Server Kernel and Resource Limits Tuning Role (`linux_tune`)

**Feature**: `011-linux-tune-role`  
**Date**: 2026-11-28  
**Spec**: [spec.md](spec.md)

## Research Decisions

### 1. Declarative Drop-In Templates vs. Per-Parameter Module Loops

- **Decision**: Render `/etc/sysctl.d/99-zz-linux-tune.conf` via `templates/sysctl.conf.j2` and `/etc/security/limits.d/99-linux-tune.conf` via `templates/limits.conf.j2` atomically using `ansible.builtin.template` (`mode: '0644'`, `owner: root`, `group: root`), rather than iterating `ansible.posix.sysctl` (26+ parameters) or `community.general.pam_limits` (8+ rules) per item.
- **Rationale**:
  - Atomic template rendering guarantees that disabling a tuning category (`linux_tune_conntrack_enabled: false`) or omitting a parameter via `linux_tune_sysctl_extra: { key: null }` immediately removes those lines from the drop-in file on the next run.
  - Preserves clean category headers and readable formatting mirroring the referenced `sysctl.conf` and `limits.conf`.
  - Avoids 30+ individual module invocations and repeated intermediate sysctl reloads, keeping playbook convergence fast and predictable.
  - Leaves vendor `/etc/sysctl.conf` and `/etc/security/limits.conf` completely untouched.
- **Alternatives considered**:
  - Looping `ansible.posix.sysctl` across all 26+ keys and `community.general.pam_limits` across all rules: Leaves stale/orphaned entries behind when categories or overrides are turned off unless every possible key is tracked for `state: absent`, and triggers dozens of extra task round-trips.

### 2. Sysctl Drop-In Precedence & System-Wide Reload on Change or Removal (Q3 & Q4)

- **Decision**:
  - Default `linux_tune_sysctl_file` to `"/etc/sysctl.d/99-zz-linux-tune.conf"` so it sorts alphabetically after systemd's `99-sysctl.conf` symlink (`/etc/sysctl.d/99-sysctl.conf -> ../sysctl.conf`) and all lower-numbered distribution drop-ins (`10-*.conf`, `50-*.conf`, `99-sysctl.conf`).
  - Notify a `"reload system sysctl"` handler whenever `linux_tune_sysctl_file` is created, updated, or removed (`linux_tune_sysctl_enabled: false`), and run `ansible.builtin.meta: flush_handlers` at the end of `tasks/main.yml` so live kernel parameters are synchronized before the role exits.
  - In the handler, execute `sysctl --system` when `linux_tune_sysctl_strict` is `true`, or `sysctl -e --system` (tolerating container-restricted read-only/missing `/proc/sys` entries) when `linux_tune_sysctl_strict` is `false`.
- **Rationale**:
  - On modern Debian, Ubuntu, and RHEL/Rocky Linux systems, `systemd-sysctl` processes `/etc/sysctl.d/*.conf` in lexicographical order, where `99-sysctl.conf` loads `/etc/sysctl.conf` *after* `99-linux-tune.conf` (`l` < `s`). Naming the default file `99-zz-linux-tune.conf` (`z` > `s`) guarantees `linux_tune` wins across reboots over any pre-existing `/etc/sysctl.conf` entry (such as `net.core.somaxconn = 512` written by `redis_sysctl`).
  - Reloading the full system drop-in stack (`sysctl --system`) on file changes or removal (Q4) ensures any OS-defined or `/etc/sysctl.conf` defaults for removed keys are restored immediately in live kernel memory without waiting for a reboot.
- **Alternatives considered**:
  - Naming the file `99-linux-tune.conf`: Sorts before `99-sysctl.conf`, allowing legacy `/etc/sysctl.conf` entries to silently override `linux_tune` on reboot.
  - Running `sysctl -p <file>` only on the drop-in file: Fails to revert previously tuned parameters when keys are removed or `linux_tune_sysctl_enabled` is switched to `false`.

### 3. Live `/proc/sys` Runtime Drift Detection & Whitespace Normalization (FR-006)

- **Decision**:
  - When `linux_tune_sysctl_enabled` and `linux_tune_sysctl_apply` are `true`, after rendering `linux_tune_sysctl_file`, inspect current `/proc/sys/<key_path>` runtime values in a single read-only command (`changed_when: false`) across all keys in `_linux_tune_effective_sysctl`.
  - Normalize whitespace on both desired and current values (`split() | join(' ')`) so kernel tab-delimited multi-value files (such as `ip_local_port_range`, `tcp_rmem`, `tcp_wmem`, `tcp_mem`, and `udp_mem`) compare accurately against space-separated string values.
  - Apply only drifted, writable runtime keys via `sysctl -w "<key>=<value>"` (when `linux_tune_sysctl_strict: false`, cleanly skip `/proc/sys` paths that do not exist or fail write permissions due to container/namespace restrictions; when `linux_tune_sysctl_strict: true`, fail immediately on any missing or unwritable `/proc/sys` key).
- **Rationale**:
  - Catches out-of-band runtime drift (for example, an operator running `sysctl -w vm.swappiness=60` manually while `/etc/sysctl.d/99-zz-linux-tune.conf` on disk is still unchanged) and restores desired runtime state idempotently.
  - Whitespace normalization eliminates false-positive `changed` states caused by Linux `/proc/sys` returning `8192\t87380\t16777216` while `sysctl.conf` specifies `8192 87380 16777216`.
  - Container-safe non-strict default (`linux_tune_sysctl_strict: false`) ensures Molecule Docker tests and LXC/containerized hosts persist the complete drop-in file and tune all namespace-writable parameters without failing on host-global `/proc/sys` keys blocked by Docker's container isolation.
- **Alternatives considered**:
  - Running `sysctl --system` unconditionally on every role run: Causes `changed` on every run and fails `molecule idempotence`.
  - Relying solely on template change notification to apply sysctl values: Misses live kernel drift when the drop-in file on disk already matches.

### 4. `nf_conntrack` Kernel Module Persistence & Container-Safe Loading (FR-005)

- **Decision**:
  - When `linux_tune_sysctl_enabled` and `linux_tune_conntrack_enabled` are both `true`:
    1. Manage `linux_tune_modules_load_file` (default `"/etc/modules-load.d/linux-tune.conf"`, mode `'0644'`, owned by `root:root`) containing `nf_conntrack` via `ansible.builtin.copy`.
    2. Stat `/sys/module/nf_conntrack` via `ansible.builtin.stat`.
    3. Only when `/sys/module/nf_conntrack` does not exist, attempt `community.general.modprobe: name: nf_conntrack, state: present`. If `linux_tune_sysctl_strict` is `false`, tolerate environments where `/lib/modules` is unavailable (such as Docker containers); if `linux_tune_sysctl_strict` is `true`, fail if loading `nf_conntrack` fails.
  - When either `linux_tune_sysctl_enabled` or `linux_tune_conntrack_enabled` is `false`: ensure `linux_tune_modules_load_file` is absent without unloading `nf_conntrack` from the live kernel.
- **Rationale**:
  - Checking `/sys/module/nf_conntrack` avoids invoking `modprobe` unnecessarily when `nf_conntrack` is already built in or loaded by the host kernel (common in Docker containers where `/lib/modules/$(uname -r)` is absent inside the container rootfs), keeping repeat runs strictly `changed=0`.
  - Leaving a live `nf_conntrack` module loaded on disable avoids tearing down active firewall, NAT, or container networking state.
- **Alternatives considered**:
  - Calling `community.general.modprobe` unconditionally without checking `/sys/module/nf_conntrack`: Fails inside containers that lack kernel module trees even though the host kernel already has `nf_conntrack` active.

### 5. Effective Configuration Merging & Pre-Flight Guardrails (FR-002, Q1)

- **Decision**:
  - Construct `_linux_tune_effective_sysctl` in `tasks/validate.yml` by combining enabled built-in category mappings (applying Q1 defaults: `vm.dirty_ratio: 40`, `rmem_default`/`wmem_default: 262144`, `rmem_max`/`wmem_max: 16777216`, `optmem_max: 25165824`, `nf_conntrack_max: 65536`, omitting empty `linux_tune_tcp_mem` and `linux_tune_udp_mem`), merging `linux_tune_sysctl_extra`, and filtering out any key whose value is `none` (`null`) or empty string `""`.
  - Construct `_linux_tune_effective_limits` by expanding `linux_tune_limits_domains` across `nproc`/`nofile` (`soft`/`hard`) and appending `linux_tune_limits_extra`.
  - Run all pre-flight assertions against the merged effective structures before touching any files or kernel parameters:
    - Target file paths are absolute and never equal `/etc/sysctl.conf` or `/etc/security/limits.conf`.
    - `vm.swappiness` in `0..200`, `vm.dirty_ratio` and `vm.dirty_background_ratio` in `0..100` with `dirty_background_ratio < dirty_ratio`.
    - `net.core.rmem_default <= net.core.rmem_max` and `net.core.wmem_default <= net.core.wmem_max` (when both keys in a pair are present).
    - `net.ipv4.ip_local_port_range` matches two integers `min max` with `1024 <= min < max <= 65535`.
    - `net.ipv4.tcp_rmem`, `net.ipv4.tcp_wmem`, and (when present) `net.ipv4.tcp_mem` and `net.ipv4.udp_mem` match three integers `min default max` with `min <= default <= max`.
    - PAM entries use valid types (`soft`, `hard`, `-`), non-empty valid items, `soft <= hard` for matching `(domain, item)` pairs when numeric, and numeric `nofile` limits `<= fs.file-max` when `fs.file-max` is active.
- **Rationale**: Validating the merged effective state catches misconfigurations whether supplied via built-in role variables or `linux_tune_sysctl_extra` / `linux_tune_limits_extra`, while allowing operators to selectively suppress built-in keys by setting them to `null`.
- **Alternatives considered**: Validating only raw default variables (misses conflicting `linux_tune_sysctl_extra` overrides and breaks when an operator intentionally omits one key via `null`).

### 6. OS-Specific Packages & Rocky Linux 8 Python Compatibility (FR-003)

- **Decision**:
  - Isolate OS-specific package lists in `vars/Debian.yml` (`procps`, `kmod`, `libpam-modules`) and `vars/RedHat.yml` (`procps-ng`, `kmod`, `pam`).
  - Install only the package groups needed for enabled subsystems (`linux_tune_sysctl_enabled` and/or `linux_tune_limits_enabled`) with `retries: 3` and `delay: 5` (including `apt` cache update on Debian when packages are needed). Skip package tasks completely when both subsystems are disabled.
  - In `molecule/default/prepare.yml`, keep the RHEL/Rocky 8 `python39` `raw` bootstrap at the top without forcing `set_fact: ansible_python_interpreter: /usr/bin/python3.9`, allowing `ansible-core >= 2.21` to auto-discover Python 3.9 while letting `ansible.builtin.dnf` respawn onto `/usr/libexec/platform-python`.
- **Rationale**: Matches the proven 8-distro CI matrix pattern across `hifra01.utils` (commit `965fc57` and `roles/disk_mount`) and prevents `dnf` Python binding failures on Rocky Linux 8.
- **Alternatives considered**: Hardcoding `ansible_python_interpreter: /usr/bin/python3.9` in `prepare.yml` (breaks `ansible.builtin.package`/`dnf` on Rocky Linux 8).

### 7. Multi-Distro Molecule Verification Strategy Across All 8 CI Images

- **Decision**:
  - Use the standard collection Docker systemd `molecule.yml` baseline (`privileged: true`, `/sys/fs/cgroup:/sys/fs/cgroup:rw`, `cgroupns_mode: host`, `become_method: su`) across all 8 supported distributions (`ubuntu2204`, `ubuntu2404`, `ubuntu2604`, `debian12`, `debian13`, `rockylinux10`, `rockylinux9`, `rockylinux8`).
  - In `prepare.yml`, seed `/etc/sysctl.conf` with a baseline entry (`net.ipv4.tcp_fin_timeout = 45`) and record checksum/marker state on `/etc/security/limits.conf`.
  - In `converge.yml`, apply `hifra01.utils.linux_tune` with default tuning plus a sample `linux_tune_sysctl_extra` key and `linux_tune_limits_extra` entry to exercise extensibility alongside baseline parameters.
  - In `verify.yml`, assert:
    1. Drop-in files `/etc/sysctl.d/99-zz-linux-tune.conf`, `/etc/modules-load.d/linux-tune.conf`, and `/etc/security/limits.d/99-linux-tune.conf` exist with mode `0644`, `root:root` ownership, and all expected entries (and `tcp_mem`/`udp_mem` omitted by default).
    2. Vendor `/etc/sysctl.conf` and `/etc/security/limits.conf` remain unmodified.
    3. `99-zz-` precedence over `/etc/sysctl.conf`: `sysctl --system` keeps `net.ipv4.tcp_fin_timeout` at `15` rather than `/etc/sysctl.conf`'s `45`, and runtime `/proc/sys` writable parameters match configured values.
    4. PAM session inheritance: `su - root -c "ulimit -Sn && ulimit -Hn"` and `su - root -c "ulimit -Su && ulimit -Hu"` (or non-root test user session) reflect `65536` limits.
    5. Live `/proc/sys` drift self-healing: temporarily mutate a writable runtime key (e.g. `sysctl -w net.ipv4.tcp_fin_timeout=33`), re-run the role, and verify it detects drift and restores `15`.
    6. Pre-flight validation safety (`block`/`rescue`): invalid settings (`rmem_default > rmem_max`, `dirty_background_ratio >= dirty_ratio`, `soft > hard`, `nofile > fs.file-max`) fail without altering drop-in files.
    7. `null` key omission & `linux_tune_sysctl_enabled: false` rollback: verify omitting a key removes it from the file, and disabling `linux_tune_sysctl_enabled` removes `/etc/sysctl.d/99-zz-linux-tune.conf` and `/etc/modules-load.d/linux-tune.conf` and reloads `sysctl --system` so `/etc/sysctl.conf`'s `45` is restored at runtime, then restore the converged state cleanly.
- **Rationale**: Exercises every acceptance scenario, edge case, and clarification (Q1 through Q4) across all 8 target Linux distributions while keeping Molecule's `idempotence` step green (`changed=0`).
- **Alternatives considered**: Only checking rendered drop-in files without testing PAM session `ulimit`, `99-zz-` precedence against `/etc/sysctl.conf`, live drift recovery, or disable rollback (insufficient verification under Constitution Principle V).
