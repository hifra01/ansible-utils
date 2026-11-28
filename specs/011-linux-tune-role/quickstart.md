# Quickstart & Validation Guide: `hifra01.utils.linux_tune`

**Feature**: `011-linux-tune-role`  
**Date**: 2026-11-28  
**Contracts**: [role-interface.md](contracts/role-interface.md) | **Data Model**: [data-model.md](data-model.md)

## Prerequisites

- Python virtual environment with repository dev/test dependencies installed (`requirements.txt`):
  ```bash
  python3 -m venv .venv
  source .venv/bin/activate
  pip install -r requirements.txt
  ```
- Docker daemon running locally (required for Molecule multi-distro container verification).

## 1. Linting Validation

Run the exact linters executed in CI from the repository root:

```bash
yamllint .
ansible-lint
```

**Expected outcome**: Both commands exit with status `0` and zero errors.

## 2. Multi-Distro Molecule Verification

Run the parallel matrix test runner across all 8 supported Linux distributions (`ubuntu2204`, `ubuntu2404`, `ubuntu2604`, `debian12`, `debian13`, `rockylinux10`, `rockylinux9`, `rockylinux8`):

```bash
./test-matrix.sh -r linux_tune
```

Or run against a single distribution during iteration:

```bash
./test-matrix.sh -r linux_tune -o ubuntu2404
```

Or directly inside the role directory:

```bash
cd roles/linux_tune
MOLECULE_DISTRO=geerlingguy/docker-rockylinux9-ansible:latest molecule test
```

## 3. End-to-End Validation Scenarios Covered

The `roles/linux_tune/molecule/default/` scenario verifies all acceptance criteria from [spec.md](spec.md):

1. **Baseline Sysctl Tuning & `99-zz-` Precedence (US1, Q1, Q3, SC-001, SC-002)**:
   - Seeds `/etc/sysctl.conf` (`net.ipv4.tcp_fin_timeout = 45`) and `/etc/security/limits.conf` in `prepare.yml`.
   - Converges `hifra01.utils.linux_tune` with baseline tuning plus sample `linux_tune_sysctl_extra` and `linux_tune_limits_extra` entries.
   - Verifies `/etc/sysctl.d/99-zz-linux-tune.conf` and `/etc/modules-load.d/linux-tune.conf` exist with mode `0644` and `root:root` ownership, `net.ipv4.tcp_mem`/`net.ipv4.udp_mem` are omitted by default, `/etc/sysctl.conf` is untouched, and `sysctl --system` preserves `net.ipv4.tcp_fin_timeout = 15` over `/etc/sysctl.conf`'s `45`.
2. **PAM Resource Limits & Login Session Inheritance (US2, Q2, SC-003)**:
   - Verifies `/etc/security/limits.d/99-linux-tune.conf` contains all 8 baseline rules (`*` and `root` soft/hard `nproc` and `nofile` at `65536`) plus the extra rule, `/etc/security/limits.conf` is unchanged, and a PAM login shell (`su - root`) inherits `65536` soft/hard `nofile` and `nproc` limits (where container cgroup caps permit).
3. **Live Runtime `/proc/sys` Drift Self-Healing (US1, FR-006)**:
   - Mutates a writable runtime key (`sysctl -w net.ipv4.tcp_fin_timeout=33`) without editing the drop-in file, re-runs the role, and verifies `net.ipv4.tcp_fin_timeout` is restored to `15`.
4. **Strict Idempotency (SC-004)**:
   - Molecule's `idempotence` step re-runs `converge.yml` unchanged and asserts `changed=0` across all 8 distributions.
5. **Pre-Flight Guardrails, `null` Omission & Rollback on Disable (US3, Q4, SC-005)**:
   - Verifies invalid combinations (`rmem_default > rmem_max`, `dirty_background_ratio >= dirty_ratio`, `soft > hard` limits, `nofile > fs.file-max`) fail fast before touching files.
   - Verifies setting a built-in parameter to `null` in `linux_tune_sysctl_extra` omits it from `/etc/sysctl.d/99-zz-linux-tune.conf`.
   - Verifies `linux_tune_sysctl_enabled: false` removes `/etc/sysctl.d/99-zz-linux-tune.conf` and `/etc/modules-load.d/linux-tune.conf` and triggers `sysctl --system` so `/etc/sysctl.conf`'s `45` takes effect immediately, then restores converged state.

## 4. Production Playbook Examples

Refer to [role-interface.md](contracts/role-interface.md) and [data-model.md](data-model.md) for the complete `linux_tune_*` variable schema.

### Default High-Traffic Web / API / NAT Server

```yaml
- name: Tune Linux kernel and PAM limits for high-traffic workloads
  hosts: web_servers
  become: true
  roles:
    - role: hifra01.utils.linux_tune
```

### Database Server Override Profile

```yaml
- name: Tune PostgreSQL / MySQL host with conservative dirty cache and memlock limits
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
