# Implementation Plan: Compact Nginx JSON Access Log Format (`nginx`)

**Branch**: `017-nginx-json-log-format` | **Date**: 2027-01-01 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/017-nginx-json-log-format/spec.md`

## Summary

Add a lightweight 14-field structured JSON access log format named `json` (`escape=json`, compact serialization with no extra whitespace) to `roles/nginx/templates/nginx.conf.j2` alongside the existing `main` and 36-field `json_analytics` formats. Update pre-flight validation in `roles/nginx/tasks/main.yml` to accept `json` in `nginx_access_log_format` (keeping `main` as default), document the new format in `roles/nginx/README.md`, and extend `roles/nginx/molecule/default/verify.yml` to verify both `json_analytics` and `json` emission, escaping, schema completeness, and payload size reduction across all 8 supported CI distributions.

## Technical Context

**Language/Version**: Ansible (`ansible-core >= 2.21.0`), Jinja2 templates, YAML
**Primary Dependencies**: `ansible.posix >= 1.5.0`, `community.general >= 9.0.0`, Nginx (distro packages supporting `log_format ... escape=json`, available since Nginx 1.11.8)
**Storage**: Local log files on target hosts (`/var/log/nginx/*.log`), rotated via `/etc/logrotate.d/nginx`
**Testing**: `yamllint .`, `ansible-lint`, Molecule (`molecule-plugins[docker]`) via `./test-matrix.sh -r nginx` across 8 distros (Ubuntu 22.04/24.04/26.04, Debian 12/13, Rocky Linux 8/9/10)
**Target Platform**: Debian-family (Ubuntu/Debian) and RedHat-family (Rocky/RHEL/Alma) Linux servers running `systemd`
**Project Type**: Ansible Collection (`hifra01.utils`) — existing `nginx` role enhancement
**Performance Goals**: At least 45% byte-size reduction per serialized log line compared to `json_analytics` for equivalent requests
**Constraints**: Zero breaking changes to `main` or `json_analytics`; 100% compatibility with existing `fluentbit` role (`nginx_access_json` parser requiring `time_iso8601` and `request`); strict idempotency on repeated role runs
**Scale/Scope**: Single role modification (`roles/nginx/`): 4 files modified (`templates/nginx.conf.j2`, `tasks/main.yml`, `README.md`, `molecule/default/verify.yml`), no new roles or CI matrix changes required

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- **I. Spec-Driven Role Development**: PASS — Feature branch `017-nginx-json-log-format` and `specs/017-nginx-json-log-format/spec.md` created via `.specify/scripts/bash/create-new-feature.sh` prior to implementation.
- **II. Official CLI Scaffolding & Role Isolation**: PASS — Modifies existing properly scaffolded role under `roles/nginx/`; does not touch `.ansible/` or `.specify/scripts|templates/`.
- **III. Multi-OS Portability & Variable Discipline**: PASS — Reuses existing `nginx_access_log_format` variable (`nginx_`-prefixed, documented in `defaults/main.yml` and `README.md`); works identically across Debian-family and RedHat-family hosts.
- **IV. Idempotency & Strict Ansible/YAML Hygiene**: PASS — All tasks use FQCNs, imperative names, 2-space indentation, <=160 char lines, quoted file modes; `nginx.conf.j2` changes trigger existing `"validate and restart nginx"` handler (`nginx -t` before restart).
- **V. Linter & Multi-Distro Molecule Verification (NON-NEGOTIABLE)**: PASS — Plan includes `yamllint .`, `ansible-lint`, and full 8-distro Molecule verification via `./test-matrix.sh -r nginx`.

*Post-Design Re-Check*: All Phase 1 artifacts (`data-model.md`, `contracts/role-interface.md`, `quickstart.md`) preserve full compliance with Principles I–V with zero violations.

## Project Structure

### Documentation (this feature)

```text
specs/017-nginx-json-log-format/
├── plan.md                      # This file (/speckit-plan command output)
├── research.md                  # Phase 0 output (/speckit-plan command)
├── data-model.md                # Phase 1 output (/speckit-plan command)
├── quickstart.md                # Phase 1 output (/speckit-plan command)
├── contracts/
│   └── role-interface.md        # Phase 1 output (/speckit-plan command)
└── tasks.md                     # Phase 2 output (/speckit-tasks command)
```

### Source Code (repository root)

```text
roles/nginx/
├── defaults/
│   └── main.yml                 # Unchanged default (nginx_access_log_format: "main")
├── tasks/
│   └── main.yml                 # Update nginx_access_log_format assert to ['main', 'json', 'json_analytics']
├── templates/
│   └── nginx.conf.j2            # Add log_format json escape=json alongside main and json_analytics
├── molecule/
│   └── default/
│       ├── converge.yml         # Continues testing json_analytics + idempotency
│       └── verify.yml           # Assert all 3 log formats defined; test json format emission, 14 fields, escaping, and size reduction
└── README.md                    # Document json format alongside main and json_analytics
```

**Structure Decision**: Enhance the existing `roles/nginx/` role in place. No changes to `roles/fluentbit/` or `.github/workflows/ci.yml` are needed because `nginx` is already registered in the CI matrix and `fluentbit`'s `nginx_access_json` parser already consumes `time_iso8601` and `request`.

## Complexity Tracking

No Constitution violations — table not required.
