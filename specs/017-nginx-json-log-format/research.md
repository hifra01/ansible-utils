# Research: Compact Nginx JSON Access Log Format (`nginx`)

**Feature**: `017-nginx-json-log-format`
**Date**: 2027-01-01

## Decisions

### 1. Log Format Name: `json` (Coexisting with `main` and `json_analytics`)

- **Decision**: Define `log_format json escape=json` in the `http` block of `roles/nginx/templates/nginx.conf.j2` while keeping `main` and `json_analytics` completely intact.
- **Rationale**: `json` is concise and intuitive for operators who want standard structured JSON logs without the 36-field Grafana Cloud schema (`json_analytics`). Keeping all three formats defined in `nginx.conf` preserves 100% backward compatibility and allows custom virtual hosts (`custom_config` / `template`) to reference any format directly.
- **Alternatives considered**:
  - `json_compact` / `json_lite`: Clear, but more verbose to type; user explicitly selected `json`.
  - Replacing `json_analytics`: Rejected because it would break Grafana Cloud Nginx integration dashboards and existing deployments.

### 2. 14-Field Schema Selection

- **Decision**: Include 14 essential fields: `time_iso8601`, `request_id`, `remote_addr`, `http_x_forwarded_for`, `http_host`, `request_method`, `request_uri`, `request`, `status`, `body_bytes_sent`, `request_time`, `upstream_response_time`, `http_referer`, and `http_user_agent`.
- **Rationale**:
  - Drops 22 redundant or low-signal fields from `json_analytics` (`msec`, `time_local`, `args`, `server_protocol`, `bytes_sent`, `request_length`, `upstream_response_length`, `server_name`, `scheme`, `connection`, `connection_requests`, `pid`, `remote_port`, `remote_user`, `pipe`, `gzip_ratio`, `upstream`, `upstream_connect_time`, `upstream_header_time`, `upstream_cache_status`, `ssl_protocol`, `ssl_cipher`).
  - Retains `request_id` for end-to-end distributed request tracing.
  - Retains `time_iso8601` and `request` for drop-in compatibility with `roles/fluentbit/` (`nginx_access_json` parser uses `Time_Key time_iso8601` and the `modify` filter copies `request` into `message` for Graylog GELF).
  - Retains `request_time` alongside `upstream_response_time` to distinguish Nginx overhead from backend latency.
- **Alternatives considered**:
  - Dropping `request_method` and `request_uri` (relying solely on `request`): Saves slightly more space, but degrades structured filtering in Loki/Graylog without extra regex extraction.
  - Dropping `request_id`: Rejected per user requirement to preserve request correlation.

### 3. Compact JSON Serialization and String Typing

- **Decision**: Omit whitespace after `:` and `,` (`"key":"$var",`) and emit all values as double-quoted JSON strings using `escape=json`.
- **Rationale**:
  - Removing formatting whitespace saves ~28–70 bytes per line with zero data loss.
  - Quoting all values matches `json_analytics` and prevents invalid JSON when Nginx variables are empty (e.g., `$upstream_response_time` on static responses) or multi-valued (e.g., `"0.002, 0.015"` on upstream retries).
  - `escape=json` is supported in Nginx >= 1.11.8, which is satisfied by all 8 target distributions (Ubuntu 22.04+, Debian 12+, Rocky Linux 8+).
- **Alternatives considered**:
  - Unquoted numeric fields for `$status`, `$body_bytes_sent`, `$request_time`: Risk of type mismatch with existing log index mappings (e.g., Graylog/OpenSearch fields indexed as keyword/string from `json_analytics`) and invalid JSON if upstream timing variables are unquoted.

### 4. Multi-Distro Molecule Verification Strategy

- **Decision**: Keep `roles/nginx/molecule/default/converge.yml` configured with `nginx_access_log_format: "json_analytics"` (preserving Molecule's built-in idempotency check and full `json_analytics` coverage), and extend `roles/nginx/molecule/default/verify.yml` to:
  1. Assert all three formats (`main`, `json`, `json_analytics`) are defined in `/etc/nginx/nginx.conf`.
  2. Switch the existing second `include_role: hifra01.utils.nginx` call in `verify.yml` to `nginx_access_log_format: "json"` with `nginx_access_log_path: "/var/log/nginx/compact_json_access.log"`.
  3. Send an HTTP request containing special characters requiring JSON escaping (`"`, `\`), parse `/var/log/nginx/compact_json_access.log`, assert exact 14-key schema match, assert proper escaping, and assert byte-size reduction >= 45% compared to `json_analytics`.
- **Rationale**: Tests both `json_analytics` and `json` thoroughly in a single Molecule run per distro without slowing down the 8-distro CI matrix.
- **Alternatives considered**:
  - Adding a second Molecule scenario: Doubles CI container runtime for a minor format addition.
