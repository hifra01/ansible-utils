# Quickstart Validation Guide: Nginx JSON Logging, Logrotate Retention, and Fluent Bit JSON Parsing

**Feature**: `013-nginx-json-logging-fluentbit`  
**Date**: 2026-12-25  
**Contracts**: [contracts/role-interfaces.md](contracts/role-interfaces.md) | **Data Model**: [data-model.md](data-model.md)

## Prerequisites

- Python virtual environment with collection tooling installed (`requirements.txt`)
- Docker daemon running for Molecule container tests
- Ansible collections installed (`ansible.posix`, `community.general`, `community.docker`)

```bash
source .venv/bin/activate
```

## 1. Lint Validation

Run collection-wide YAML and Ansible linters from the repository root:

```bash
yamllint .
ansible-lint
```

**Expected outcome**: Both commands exit `0` with zero errors.

## 2. Role Verification — Single Distro Fast Iteration

Test the `nginx` role (JSON access logging + logrotate retention) on a single distro:

```bash
./test-matrix.sh -r nginx -o ubuntu2404
```

Test the `fluentbit` role (JSON access log parsing + Loki/Graylog forwarding) on a single distro:

```bash
./test-matrix.sh -r fluentbit -o ubuntu2404
```

**Expected outcomes**:
- `nginx`:
  - `/etc/nginx/nginx.conf` defines both `main` and `json_analytics` formats and passes `nginx -t`.
  - Live HTTP requests (including quotes/backslashes/query parameters) emit valid single-line JSON containing all 36 Grafana `json_analytics` fields to `/var/log/nginx/json_access.log`.
  - `/etc/logrotate.d/nginx` reflects configured retention (`rotate 7`), OS-specific file ownership, and passes `logrotate -d /etc/logrotate.d/nginx` with exit code `0`.
  - Molecule idempotence step reports `changed=0`.
- `fluentbit`:
  - `/etc/fluent-bit/parsers.conf` defines both `nginx_access` and `nginx_access_json`.
  - `fluent-bit --dry-run` succeeds and service is `active`.
  - Sample 36-field `json_analytics` entries written to `/var/log/nginx/json_access.log` are parsed into top-level structured fields with `log_source: nginx_access`, `level: INFO`, `hostname`, and `message` populated from `request` (no redundant `log` key).
  - Sample malformed non-JSON lines are preserved in `message` without dropping events or crashing Fluent Bit.
  - Loki and Graylog GELF receivers both receive payloads, and Molecule idempotence reports `changed=0`.

## 3. Full Multi-Distro CI Matrix Verification

Run both modified roles across all 8 supported CI distributions (Ubuntu 22.04/24.04/26.04, Debian 12/13, Rocky Linux 8/9/10):

```bash
./test-matrix.sh -r nginx,fluentbit
```

**Expected outcome**: All 16 `(role, distro)` matrix jobs pass (`0` failures).

## 4. End-to-End Playbook Usage Example

```yaml
- name: Configure Nginx JSON logging with Fluent Bit forwarding
  hosts: webservers
  become: true
  roles:
    - role: hifra01.utils.nginx
      vars:
        nginx_access_log_format: "json_analytics"
        nginx_access_log_path: "/var/log/nginx/json_access.log"
        nginx_logrotate_enabled: true
        nginx_logrotate_rotate: 7
    - role: hifra01.utils.fluentbit
      vars:
        fluentbit_nginx_enabled: true
        fluentbit_nginx_access_log_format: "json"
        fluentbit_loki_enabled: true
        fluentbit_loki_host: "loki.example.internal"
```
