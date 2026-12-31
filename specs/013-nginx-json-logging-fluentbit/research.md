# Research Notes: Nginx JSON Access Logging, Logrotate Retention, and Fluent Bit JSON Log Parsing

**Feature**: `013-nginx-json-logging-fluentbit`  
**Date**: 2026-12-25  
**Spec**: [spec.md](spec.md)

## 1. Nginx `json_analytics` Format & JSON Escaping

- **Decision**: Always define both `log_format main` and `log_format json_analytics escape=json` in `roles/nginx/templates/nginx.conf.j2` inside the `http` block, and select the active global format and file path via `access_log {{ nginx_access_log_path }} {{ nginx_access_log_format }};` (defaulting to `/var/log/nginx/access.log` and `main`).
- **Rationale**:
  - Follows the exact 36-field Grafana Cloud Nginx integration schema (`escape=json`, all values double-quoted strings so empty Nginx variables such as `$upstream`, `$ssl_protocol`, `$gzip_ratio` emit `""` rather than invalid JSON).
  - `escape=json` has been supported since Nginx 1.11.8; all 8 CI matrix distributions (Ubuntu 22.04/24.04/26.04, Debian 12/13, Rocky Linux 8/9/10) ship Nginx 1.18+.
  - Keeping `main` defined alongside `json_analytics` ensures zero breaking changes for existing playbooks while allowing operators to switch formats with a single variable (`nginx_access_log_format: "json_analytics"`).
  - Global-only configuration in `http` (confirmed in Clarification Q1) applies uniformly to all sites without expanding the `nginx_sites` schema.
- **Alternatives considered**:
  - *Conditional `log_format` block (only defining `json_analytics` when selected)*: Rejected because FR-001 requires `json_analytics` to be available in the `http` context even when `main` is active.
  - *Unquoted numeric JSON fields (e.g., `"status": $status`)*: Rejected because Nginx variables can be empty or `-` on aborted/non-proxied requests, producing invalid JSON; Grafana's official `json_analytics` format quotes all 36 fields.
  - *Per-site `nginx_sites` access log overrides*: Rejected during clarification (Q1) to keep scope focused and avoid `nginx_sites` schema sprawl.

## 2. Nginx Logrotate Portability Across Debian and RedHat Families

- **Decision**: Add `logrotate` to OS-specific variables (`nginx_logrotate_package: logrotate`, `nginx_logrotate_create_owner`, `nginx_logrotate_create_group` in `vars/Debian.yml` and `vars/RedHat.yml`), install `logrotate` when `nginx_logrotate_enabled: true`, and render `/etc/logrotate.d/nginx` from `roles/nginx/templates/nginx.logrotate.j2`.
- **Rationale**:
  - OS-specific file ownership (`www-data`/`adm` on Debian-family, `nginx`/`root` on RedHat-family) matches each distribution's Nginx packaging conventions and satisfies Constitution Principle III (no hardcoded OS values in templates/tasks).
  - Post-rotation signal uses `[ -s /run/nginx.pid ] && kill -USR1 "$(cat /run/nginx.pid)" || true` inside `sharedscripts` / `postrotate ... endscript`. Because `roles/nginx/templates/nginx.conf.j2` explicitly sets `pid /run/nginx.pid;` on both OS families, this reliably reopens log files without dropping connections and exits cleanly if Nginx is stopped or the PID file is missing.
  - Default glob `["/var/log/nginx/*.log"]` covers both default `/var/log/nginx/access.log` and custom paths like `/var/log/nginx/json_access.log`.
  - When `nginx_logrotate_enabled: false`, the role skips installing/templating `/etc/logrotate.d/nginx`, leaving externally managed or package-default configs untouched.
- **Alternatives considered**:
  - *Hardcoding `su` directive in `/etc/logrotate.d/nginx`*: Deferred unless a specific distro requires it during Molecule `logrotate -d` verification, because `/var/log/nginx` ownership differs across RHEL/Debian releases (`root:root` vs `www-data:adm`); `create <mode> <owner> <group>` works cleanly when logrotate runs as root.
  - *Using `systemctl reload nginx` in `postrotate`*: Rejected because `USR1` only reopens log file descriptors without reloading worker processes or failing when systemd is unavailable/stopped.

## 3. Fluent Bit JSON Nginx Access Log Parsing & Message Normalization

- **Decision**:
  - Always register `[PARSER]` `nginx_access_json` in `roles/fluentbit/templates/parsers.conf.j2` (`Format json`, `Time_Key time_iso8601`, `Time_Format %Y-%m-%dT%H:%M:%S%z`, `Time_Keep On`).
  - Add `fluentbit_nginx_access_log_format` (`"combined"` default, or `"json"`) in `roles/fluentbit/defaults/main.yml` and validate it in `roles/fluentbit/tasks/main.yml`.
  - In `roles/fluentbit/templates/fluent-bit.conf.j2`, branch the Nginx access `[FILTER]` pipeline on `fluentbit_nginx_access_log_format`:
    - When `"combined"`: keep existing `nginx_access` regex parser (`Preserve_Key On`) and `Rename log message` unchanged.
    - When `"json"`:
      - `[FILTER]` `parser` with `Parser nginx_access_json`, `Reserve_Data On`, `Preserve_Key Off` (lifts all 36 JSON keys to top-level fields and drops `log` on success; preserves original `log` on malformed/non-JSON lines).
      - `[FILTER]` `modify` with ordered rules:
        1. `Add log_source nginx_access`
        2. `Add level INFO`
        3. `Copy request message` (populates `message` from `request` when present while keeping `request`)
        4. `Rename log message` (for malformed non-JSON lines where `log` was preserved, moves raw line into `message`)
        5. `Add message nginx_access_json` (fallback only when neither `request` nor `log` populated `message`, guaranteeing Graylog GELF `short_message` is never empty)
  - Route parsed records through the existing shared outputs (Loki, Graylog GELF, stdout, `fluentbit_extra_outputs`) with no dedicated Nginx-only Loki output block (confirmed in Clarification Q2).
- **Rationale**:
  - Pure native Fluent Bit filters (`parser` + `modify`) with zero Lua script overhead or external dependencies.
  - Handles all three record shapes cleanly: valid 36-field `json_analytics` records (no duplicate raw JSON string), valid JSON records missing `request` (safe fallback `message`), and malformed non-JSON lines (preserved in `message`, never dropped or crashing Fluent Bit).
  - Fluent Bit's `%Y-%m-%dT%H:%M:%S%z` parses Nginx `$time_iso8601` timestamps (including `±HH:MM` offsets and `Z`) while `Time_Keep On` preserves `time_iso8601` in the output record.
- **Alternatives considered**:
  - *Using `Preserve_Key On` with `Rename log message` in JSON mode*: Rejected because it embeds the entire raw JSON string inside `message`, duplicating payload size and violating FR-012.
  - *Using a Lua filter for `message` fallback*: Rejected because ordered `modify` directives (`Copy`, `Rename`, `Add`) achieve the exact same behavior declaratively without deploying an extra `.lua` script.
  - *Adding a dedicated `fluentbit_nginx_loki_*` output*: Rejected during clarification (Q2) to avoid duplicating output blocks; operators can use `fluentbit_loki_labels` or `fluentbit_extra_outputs` when separate Loki labels are required.

## 4. Verification Strategy Across 8 CI Matrix Distributions

- **Decision**:
  - Extend `roles/nginx/molecule/default/` (`converge.yml` and `verify.yml`) to enable `nginx_access_log_format: "json_analytics"`, `nginx_access_log_path: "/var/log/nginx/json_access.log"`, and `nginx_logrotate_rotate: 7`, verifying:
    - Both `main` and `json_analytics` log format definitions exist in `/etc/nginx/nginx.conf`.
    - Live HTTP requests (including special characters `"`, `\`, query strings, custom `Referer` and `User-Agent`) produce valid JSON parseable by `from_json` with all 36 Grafana fields.
    - `/etc/logrotate.d/nginx` contains the configured directives and passes `logrotate -d /etc/logrotate.d/nginx`.
    - Idempotency (`molecule idempotence`) passes with 0 changes.
  - Extend `roles/fluentbit/molecule/default/` (`converge.yml` and `verify.yml`) to set `fluentbit_nginx_access_log_format: "json"`, verifying:
    - Both `nginx_access` and `nginx_access_json` parsers exist in `/etc/fluent-bit/parsers.conf`.
    - Fluent Bit passes `--dry-run` validation and runs cleanly.
    - Injected 36-field `json_analytics` log lines in `/var/log/nginx/json_access.log` are parsed into top-level structured fields with `log_source: nginx_access`, `level: INFO`, `hostname`, and `message` equal to `request` (without a duplicate `log` key).
    - Injected malformed non-JSON lines are preserved in `message` without dropping events or crashing.
    - Existing Laravel multiline, Nginx error, system log, Loki receiver, Graylog GELF receiver, and SQLite offset DB assertions all continue to pass.
  - Run `yamllint .`, `ansible-lint`, and `./test-matrix.sh -r nginx,fluentbit` across all 8 CI matrix distros (Ubuntu 22.04/24.04/26.04, Debian 12/13, Rocky Linux 8/9/10).
- **Rationale**: Exercises every new code path and backward-compatibility invariant inside the existing CI matrix without adding extra Molecule scenarios that CI does not invoke.
