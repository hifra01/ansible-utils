# Quickstart Validation Guide: Compact Nginx JSON Access Log Format

**Feature**: `017-nginx-json-log-format`
**Role**: `hifra01.utils.nginx`

## Prerequisites

- Python virtual environment activated with repository dev dependencies (`requirements.txt`)
- Docker daemon running locally for Molecule container testing

```bash
source .venv/bin/activate
```

## 1. Lint Validation

Run from the repository root:

```bash
yamllint .
ansible-lint
```

**Expected outcome**: Both commands exit with code `0` and zero errors.

## 2. Multi-Distro Molecule Verification

Run the `nginx` role test matrix across all 8 supported distributions:

```bash
./test-matrix.sh -r nginx
```

To iterate quickly on a single distribution before running the full matrix:

```bash
./test-matrix.sh -r nginx -o ubuntu2404
```

**Expected outcome**:
- All 8 distributions (`ubuntu2204`, `ubuntu2404`, `ubuntu2604`, `debian12`, `debian13`, `rockylinux8`, `rockylinux9`, `rockylinux10`) pass `converge`, `idempotence`, and `verify`.
- Verification confirms:
  - `/etc/nginx/nginx.conf` defines `main`, `json`, and `json_analytics`.
  - `json_analytics` continues to emit all 36 Grafana fields unchanged.
  - Switching to `nginx_access_log_format: "json"` validates via `nginx -t`, emits valid JSON containing all 14 fields defined in [data-model.md](data-model.md), properly escapes special characters, and reduces log line byte size by at least 45% compared to `json_analytics`.

## 3. Usage Example in a Playbook

See [contracts/role-interface.md](contracts/role-interface.md) for the variable interface:

```yaml
- name: Configure Nginx with compact JSON access logging
  hosts: web_servers
  become: true
  roles:
    - role: hifra01.utils.nginx
      vars:
        nginx_access_log_format: "json"
        nginx_access_log_path: "/var/log/nginx/json_access.log"
```
