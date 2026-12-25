# Implementation Plan: Nginx JSON Access Logging, Logrotate Retention, and Fluent Bit JSON Log Parsing (`nginx`, `fluentbit`)

**Branch**: `013-nginx-json-logging-fluentbit` | **Date**: 2026-12-25 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/013-nginx-json-logging-fluentbit/spec.md`

## Summary

Extend the existing `hifra01.utils.nginx` and `hifra01.utils.fluentbit` roles in-place to support:
1. **Grafana-compatible JSON access logging in `nginx`**: Define the 36-field `json_analytics` format (`escape=json`) alongside `main` in the global `http` block of `nginx.conf.j2`, with global-only `nginx_access_log_format` (default `"main"`), `nginx_access_log_path`, `nginx_error_log_path`, and `nginx_error_log_level` variables and pre-flight assertions.
2. **Configurable Nginx logrotate retention**: Manage `/etc/logrotate.d/nginx` via `nginx_logrotate_*` defaults (retention count, frequency, compression, mode, paths, toggle) and OS-specific ownership/package vars in `vars/Debian.yml` and `vars/RedHat.yml`, with a safe `USR1` `postrotate` hook against `/run/nginx.pid`.
3. **Fluent Bit JSON Nginx access log parsing & forwarding**: Register the `nginx_access_json` JSON parser in `parsers.conf.j2`, add `fluentbit_nginx_access_log_format` (`"combined"` default or `"json"`), and branch the Nginx access filter pipeline in `fluent-bit.conf.j2` to lift JSON keys cleanly without duplicating raw JSON while preserving malformed lines and ensuring a non-empty `message` field for all shared outputs (Loki, Graylog GELF, stdout, custom outputs).

## Technical Context

**Language/Version**: Ansible (`ansible-core >= 2.21.0`), Jinja2 templates, YAML, Bash (`test-matrix.sh`)  
**Primary Dependencies**: `ansible.posix >= 1.5.0`, `community.general >= 9.0.0`, `community.docker >= 3.10.2`, Nginx (`escape=json`), `logrotate`, Fluent Bit (`parser` and `modify` filters)  
**Storage**: Host filesystem (`/etc/nginx/nginx.conf`, `/etc/logrotate.d/nginx`, `/var/log/nginx/*.log`, `/etc/fluent-bit/parsers.conf`, `/etc/fluent-bit/fluent-bit.conf`, `/var/lib/fluent-bit/nginx_access.db`)  
**Testing**: `yamllint .`, `ansible-lint`, Molecule (`molecule-plugins[docker]`) via `./test-matrix.sh -r nginx,fluentbit`  
**Target Platform**: Linux servers — 8 CI matrix distributions (Ubuntu 22.04, 24.04, 26.04; Debian 12, 13; Rocky Linux 8, 9, 10)  
**Project Type**: Ansible Collection (`hifra01.utils`) modifying two existing roles (`nginx`, `fluentbit`)  
**Performance Goals**: Zero service interruption on Nginx log rotation (`USR1` reopen) and config validation (`nginx -t` before reload/restart); Fluent Bit parses and flushes JSON access logs within 5 seconds  
**Constraints**: Strict backward compatibility (existing playbooks without new overrides retain `main` format and `combined` regex parsing); strict idempotency (0 changed tasks on second run); global-only Nginx access log scope; reuse shared Fluent Bit outputs (no dedicated Nginx-only Loki output)  
**Scale/Scope**: 2 existing roles (`roles/nginx`, `roles/fluentbit`), their Molecule `default` scenarios, and their `README.md` docs; no new roles or CI matrix changes required (`nginx` and `fluentbit` are already registered in `.github/workflows/ci.yml`)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Pre-Design Gate | Post-Design Re-Check | Evidence / Notes |
|---|---|---|---|
| **I. Spec-Driven Role Development** | PASS | PASS | `spec.md`, clarifications, `research.md`, `data-model.md`, `contracts/role-interfaces.md`, `quickstart.md`, and `plan.md` all live under `specs/013-nginx-json-logging-fluentbit/` on sequential branch `013-nginx-json-logging-fluentbit`. |
| **II. Official CLI Scaffolding & Role Isolation** | PASS | PASS | Modifying existing scaffolded roles under `roles/nginx/` and `roles/fluentbit/`; no hand-crafted role skeletons; no edits to `.ansible/` or `.specify/scripts/`. |
| **III. Multi-OS Portability & Variable Discipline** | PASS | PASS | Both roles keep `ansible.builtin.assert` platform guards at top of `tasks/main.yml`. All new variables use `nginx_` or `fluentbit_` prefixes in `defaults/main.yml`. OS-specific logrotate package and owner/group (`www-data`/`adm` vs `nginx`/`root`) are isolated in `roles/nginx/vars/Debian.yml` and `roles/nginx/vars/RedHat.yml`. |
| **IV. Idempotency & Strict Ansible/YAML Hygiene** | PASS | PASS | All tasks use FQCNs, imperative `name:` labels, 2-space indent, `<= 160` char lines, quoted octal modes (`'0644'`, `'0640'`), `true`/`false` booleans, and `validate and restart nginx` / `validate and reload nginx` handlers. |
| **V. Linter & Multi-Distro Molecule Verification** | PASS | PASS | Plan verifies with `yamllint .`, `ansible-lint`, and `./test-matrix.sh -r nginx,fluentbit` across all 8 CI matrix distros. Both `README.md` files will be updated. |

No Constitution violations — Complexity Tracking table is not required.

## Project Structure

### Documentation (this feature)

```text
specs/013-nginx-json-logging-fluentbit/
├── spec.md              # Feature specification + Session 2026-12-25 clarifications
├── plan.md              # This file (/speckit-plan output)
├── research.md          # Phase 0 technical decisions & rationale
├── data-model.md        # Phase 1 variable schemas, validation rules, record shapes
├── quickstart.md        # Phase 1 validation & usage guide
├── checklists/
│   └── requirements.md  # Spec quality checklist (16/16 passing)
├── contracts/
│   └── role-interfaces.md # Public role variable & rendered config contracts
└── tasks.md             # Phase 2 output (/speckit-tasks - NOT created here)
```

### Source Code (repository root)

```text
roles/nginx/
├── defaults/
│   └── main.yml                 # Add nginx_access_log_*, nginx_error_log_*, nginx_logrotate_* defaults
├── vars/
│   ├── Debian.yml               # Add nginx_logrotate_package, nginx_logrotate_create_owner/group (www-data/adm)
│   └── RedHat.yml               # Add nginx_logrotate_package, nginx_logrotate_create_owner/group (nginx/root)
├── tasks/
│   └── main.yml                 # Add assertions for logging & logrotate vars; install logrotate & template /etc/logrotate.d/nginx
├── templates/
│   ├── nginx.conf.j2            # Add 36-field json_analytics log_format; parameterize access_log & error_log
│   └── nginx.logrotate.j2       # New template for /etc/logrotate.d/nginx
├── molecule/default/
│   ├── converge.yml             # Enable json_analytics + /var/log/nginx/json_access.log + rotate: 7
│   └── verify.yml               # Verify 36-field JSON output, special-char escaping, logrotate config & dry-run
└── README.md                    # Document new logging and logrotate variables + examples

roles/fluentbit/
├── defaults/
│   └── main.yml                 # Add fluentbit_nginx_access_log_format (default "combined")
├── tasks/
│   └── main.yml                 # Add assertion for fluentbit_nginx_access_log_format in ['combined', 'json']
├── templates/
│   ├── parsers.conf.j2          # Register nginx_access_json parser (Format json, Time_Key time_iso8601)
│   └── fluent-bit.conf.j2       # Branch Nginx access filter pipeline on fluentbit_nginx_access_log_format
├── molecule/default/
│   ├── converge.yml             # Enable fluentbit_nginx_access_log_format: "json"
│   └── verify.yml               # Verify JSON field extraction, message normalization, malformed-line fallback, Loki/Graylog delivery
└── README.md                    # Document fluentbit_nginx_access_log_format + JSON pipeline example
```

**Structure Decision**: Modify the existing `roles/nginx/` and `roles/fluentbit/` roles in-place rather than introducing new roles. Both roles are already registered in `.github/workflows/ci.yml` and `test-matrix.sh`, so no CI workflow edits are needed.

## Complexity Tracking

No Constitution violations or complexity exceptions.
