# Feature Specification: Nginx JSON Access Logging, Logrotate Retention, and Fluent Bit JSON Log Parsing (`nginx`, `fluentbit`)

**Feature Branch**: `013-nginx-json-logging-fluentbit`

**Created**: 2026-12-25

**Status**: Draft

**Input**: User description: "modify nginx role to allow changing nginx log format to json as shown in https://grafana.com/docs/grafana-cloud/observe-and-act/monitor-infrastructure/integrations/integration-reference/integration-nginx/#before-you-begin , and allow adjusting logrotate to modify how many log files to keep. also update fluentbit to add ability to parse and send the json log. name the new branch based on the constitution."

## Clarifications

### Session 2026-12-25

- Q: Should operators be able to override the access log format and path per site in `nginx_sites`, or only globally in `nginx.conf`? → A: Global only — set `access_log` once in the `http` block of `nginx.conf` for all sites.
- Q: When Fluent Bit forwards parsed Nginx JSON access logs to Loki, should it use the existing shared Loki output block or add a dedicated Nginx-only Loki output with custom labels? → A: Shared Loki output only — Nginx JSON logs flow through the existing Loki output with `log_source: nginx_access` and existing label settings (operators can use `fluentbit_extra_outputs` if a separate job label is needed).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Switch Nginx Access Logs to Grafana-Compatible JSON Format (Priority: P1)

Infrastructure operators running Nginx web servers and reverse proxies need the ability to switch Nginx access logs from the default plain-text `main` format to the structured JSON `json_analytics` format specified in the Grafana Cloud Nginx integration guide, while optionally customizing the access log file path, so that HTTP request telemetry is machine-readable and directly compatible with Grafana Nginx dashboards and structured log pipelines.

**Why this priority**: Generating properly escaped, schema-compliant JSON access logs from Nginx is the foundational producer step required before log rotation policies or downstream Fluent Bit JSON parsing can deliver end-to-end observability value.

**Independent Test**: Can be fully tested by provisioning a host with the `nginx` role configured to use the `json_analytics` access log format, sending HTTP requests to an enabled site, and verifying that Nginx passes configuration validation, serves requests normally, and writes valid single-line JSON objects containing all 36 expected Grafana `json_analytics` fields to the configured access log file.

**Acceptance Scenarios**:

1. **Given** a supported Debian-family or RedHat-family host where the `nginx` role is applied with default settings, **When** no log format override is supplied, **Then** Nginx continues to write access logs in the existing plain-text `main` format to `/var/log/nginx/access.log` without breaking backward compatibility, while the `json_analytics` log format definition is also available in the HTTP configuration context.
2. **Given** a supported host where the operator configures the Nginx access log format to `json_analytics` (with either the default `/var/log/nginx/access.log` path or a custom path such as `/var/log/nginx/json_access.log`), **When** the `nginx` role is applied and an HTTP request is handled by Nginx, **Then** Nginx validates and reloads cleanly and appends a valid, properly JSON-escaped line to the configured access log path containing all 36 Grafana `json_analytics` fields (`msec`, `connection`, `connection_requests`, `pid`, `request_id`, `request_length`, `remote_addr`, `remote_user`, `remote_port`, `time_local`, `time_iso8601`, `request`, `request_uri`, `args`, `status`, `body_bytes_sent`, `bytes_sent`, `http_referer`, `http_user_agent`, `http_x_forwarded_for`, `http_host`, `server_name`, `request_time`, `upstream`, `upstream_connect_time`, `upstream_header_time`, `upstream_response_time`, `upstream_response_length`, `upstream_cache_status`, `ssl_protocol`, `ssl_cipher`, `scheme`, `request_method`, `server_protocol`, `pipe`, `gzip_ratio`).
3. **Given** an HTTP request containing characters that require JSON escaping (such as double quotes or backslashes in the query string, `Referer`, or `User-Agent` header), **When** Nginx writes the request using `json_analytics`, **Then** the emitted log entry remains strictly valid JSON with special characters properly escaped.

---

### User Story 2 - Configure Nginx Logrotate Retention Policy (Priority: P2)

Infrastructure operators need to control Nginx log rotation behavior—specifically how many rotated log files are retained on disk, along with rotation frequency and compression options—so that high-volume JSON or plain-text Nginx logs do not exhaust disk space while preserving an operator-defined history window across both Debian-family and RedHat-family hosts.

**Why this priority**: JSON access logs are significantly more verbose per request than traditional combined access logs; without configurable logrotate retention managed consistently across OS families, hosts risk filling disk volumes or silently drifting between distro-default retention counts.

**Independent Test**: Can be independently tested by applying the `nginx` role with a custom retention count (for example, keeping 7 rotated log files) and verifying that `/etc/logrotate.d/nginx` reflects the exact retention count and rotation directives, passes logrotate dry-run verification without errors, uses OS-appropriate log file ownership, covers both default and custom Nginx access log files (including `json_access.log`), and signals Nginx cleanly during rotation without dropping service availability.

**Acceptance Scenarios**:

1. **Given** a supported host where the `nginx` role is applied with logrotate management enabled (the default) and a specified retention count (e.g., `nginx_logrotate_rotate: 7`), **When** the role completes, **Then** `/etc/logrotate.d/nginx` is rendered with `rotate 7`, configured frequency and compression settings, OS-appropriate file creation ownership, and a post-rotation signal that instructs Nginx to reopen its log files without stopping the service.
2. **Given** a host using either `/var/log/nginx/access.log` or `/var/log/nginx/json_access.log`, **When** logrotate evaluates `/etc/logrotate.d/nginx` in verification/dry-run mode, **Then** logrotate parses the configuration cleanly with zero syntax or permission errors and matches all configured Nginx log files under `/var/log/nginx/`.
3. **Given** an operator who manages logrotate externally and disables role-managed logrotate (`nginx_logrotate_enabled: false`), **When** the `nginx` role is applied, **Then** the role does not overwrite `/etc/logrotate.d/nginx`.

---

### User Story 3 - Parse and Forward Nginx JSON Access Logs in Fluent Bit (Priority: P3)

Platform and site reliability engineers using the `fluentbit` role need to configure Fluent Bit to parse Nginx JSON access logs (`json_analytics` format) into structured event fields and forward them to configured destinations (Grafana Loki, Graylog via GELF, stdout, or custom outputs), while preserving full backward compatibility for existing plain-text Nginx access logs.

**Why this priority**: Parsing JSON logs in Fluent Bit completes the observability pipeline from Nginx to centralized logging backends (Loki and Graylog), enabling field-level querying, dashboard visualization, and alerting on status codes, latency, upstream timings, and request metadata.

**Independent Test**: Can be independently tested by configuring the `fluentbit` role with Nginx access log format set to `json`, writing sample Grafana `json_analytics` log entries to an Nginx access log file (such as `/var/log/nginx/json_access.log` or `/var/log/nginx/access.log`), and verifying that Fluent Bit passes configuration dry-run validation, parses all JSON keys into top-level structured fields with accurate timestamps and host/source metadata, populates a non-empty `message` field for Graylog GELF compatibility, and delivers structured records to configured outputs without errors.

**Acceptance Scenarios**:

1. **Given** a host where the `fluentbit` role is applied with default settings, **When** `fluentbit_nginx_access_log_format` is not overridden, **Then** Fluent Bit continues to parse Nginx access logs using the existing plain-text combined regex parser with zero behavior change, while the JSON parser definition is still registered in `parsers.conf` for optional reuse.
2. **Given** a host where the `fluentbit` role is configured with `fluentbit_nginx_access_log_format: "json"` and an output destination enabled (such as Grafana Loki, Graylog GELF, or stdout), **When** Nginx writes a `json_analytics` JSON log line to a monitored access log path (matching `/var/log/nginx/*access*.log` or a custom configured path), **Then** Fluent Bit parses the JSON object into top-level structured fields (preserving all Grafana `json_analytics` keys such as `remote_addr`, `status`, `request`, `request_method`, `request_uri`, `http_host`, `server_name`, `request_time`, `body_bytes_sent`, `bytes_sent`, `upstream`, `upstream_response_time`, `http_user_agent`, `time_iso8601`, `msec`), extracts the event timestamp from the log entry, enriches the record with `log_source: nginx_access`, `level: INFO`, and `hostname`, ensures a non-empty `message` field is present, and forwards the structured record to every enabled output.
3. **Given** both the `nginx` role (configured with `json_analytics`) and the `fluentbit` role (configured with `json` access log format) are applied to the same host, **When** live HTTP requests hit Nginx, **Then** end-to-end log flow works seamlessly: Nginx writes JSON access log entries, Fluent Bit tails and parses them into structured records, and all configured outputs receive valid structured events.

---

### Edge Cases

- **Invalid log format selection**: If an operator supplies an unsupported value for Nginx access log format (outside `main` and `json_analytics`) or Fluent Bit Nginx access log format (outside `combined` and `json`), pre-flight validation fails immediately with a clear, actionable error message before modifying host configuration.
- **Invalid logrotate retention or frequency settings**: If an operator configures a non-positive or non-integer retention count (e.g., `0` or `-1`) or an invalid rotation frequency, pre-flight validation fails fast before modifying `/etc/logrotate.d/nginx`.
- **Logrotate with Nginx stopped or missing PID file**: When logrotate runs its post-rotation hook while Nginx is stopped or `/run/nginx.pid` does not exist, the post-rotation command exits cleanly without reporting a rotation failure.
- **Custom access log file outside `/var/log/nginx/`**: If an operator points Nginx's access log to a non-default directory, they can also configure the logrotate log path list and Fluent Bit access log paths so rotation and ingestion stay aligned.
- **Malformed or mixed non-JSON line in JSON mode**: If a corrupted or non-JSON line appears in an Nginx access log file while Fluent Bit is configured in `json` mode, Fluent Bit does not drop the event or crash; it preserves the raw log line in `message` along with standard metadata (`log_source`, `level`, `hostname`) and continues processing subsequent valid JSON lines.
- **Empty or missing optional fields in Nginx JSON logs**: For static or non-proxied requests, Nginx emits empty strings for upstream and TLS fields (e.g., `"upstream": ""`, `"ssl_protocol": ""`, `"gzip_ratio": ""`). Both Nginx JSON escaping and Fluent Bit JSON parsing handle empty string values cleanly without parse errors or dropped records.
- **Graylog GELF `short_message` requirement with JSON logs**: Because Graylog drops GELF events lacking a non-empty `short_message` key, Fluent Bit ensures every parsed JSON access log record carries a non-empty `message` field (populated from the request line, or a safe fallback if `request` is missing) without duplicating the entire raw JSON payload as an escaped nested string.
- **Strict idempotency across repeated runs**: Re-applying either the `nginx` role or the `fluentbit` role with unchanged variables produces zero changed tasks and zero unnecessary service reloads or restarts across all supported Linux distributions.

## Requirements *(mandatory)*

### Functional Requirements

#### Nginx Role — JSON Access Logging

- **FR-001**: The `nginx` role MUST define the Grafana Cloud `json_analytics` log format (with JSON escaping enabled) in the global Nginx `http` block, containing all 36 fields specified in the Grafana Cloud Nginx integration documentation (`msec`, `connection`, `connection_requests`, `pid`, `request_id`, `request_length`, `remote_addr`, `remote_user`, `remote_port`, `time_local`, `time_iso8601`, `request`, `request_uri`, `args`, `status`, `body_bytes_sent`, `bytes_sent`, `http_referer`, `http_user_agent`, `http_x_forwarded_for`, `http_host`, `server_name`, `request_time`, `upstream`, `upstream_connect_time`, `upstream_header_time`, `upstream_response_time`, `upstream_response_length`, `upstream_cache_status`, `ssl_protocol`, `ssl_cipher`, `scheme`, `request_method`, `server_protocol`, `pipe`, `gzip_ratio`), while keeping the existing `main` log format definition intact.
- **FR-002**: The `nginx` role MUST provide user-tunable, `nginx_`-prefixed global logging defaults in `defaults/main.yml` applied once in the `http` block of `nginx.conf` (no per-site `nginx_sites` access log overrides):
  - `nginx_access_log_format`: string selecting the active global access log format (`"main"` or `"json_analytics"`, defaulting to `"main"` for backward compatibility).
  - `nginx_access_log_path`: string specifying the global access log file path (defaulting to `"/var/log/nginx/access.log"`, allowing operators to point to `"/var/log/nginx/json_access.log"` or another path).
  - `nginx_error_log_path`: string specifying the global error log file path (defaulting to `"/var/log/nginx/error.log"`).
  - `nginx_error_log_level`: string specifying the global error log severity level (`debug`, `info`, `notice`, `warn`, `error`, `crit`, `alert`, `emerg`; defaulting to `"warn"`).
- **FR-003**: The `nginx` role MUST validate all logging configuration parameters at the start of execution (ensuring `nginx_access_log_format` is an allowed format, log paths are non-empty strings, and `nginx_error_log_level` is a valid Nginx error log level) and fail fast with a descriptive assertion message on invalid input.
- **FR-004**: Changes to Nginx logging configuration MUST trigger configuration syntax validation prior to reloading or restarting the Nginx service so an invalid configuration never disrupts a running web server.

#### Nginx Role — Logrotate Retention Management

- **FR-005**: The `nginx` role MUST support managing `/etc/logrotate.d/nginx` across both Debian-family and RedHat-family systems via user-tunable, `nginx_`-prefixed defaults in `defaults/main.yml`:
  - `nginx_logrotate_enabled`: boolean toggling whether the role manages `/etc/logrotate.d/nginx` (default `true`).
  - `nginx_logrotate_rotate`: positive integer specifying how many rotated log files to keep (default `14`).
  - `nginx_logrotate_frequency`: rotation interval (`"daily"`, `"weekly"`, or `"monthly"`, default `"daily"`).
  - `nginx_logrotate_compress`: boolean enabling compression of rotated log files (default `true`).
  - `nginx_logrotate_delaycompress`: boolean deferring compression of the most recent rotated log file by one cycle (default `true`, applied only when compression is enabled).
  - `nginx_logrotate_dateext`: boolean toggling date-based suffixes on rotated archives (default `false`).
  - `nginx_logrotate_create_mode`: quoted octal permission mode string for newly created log files (default `"0640"`).
  - `nginx_logrotate_log_paths`: non-empty list of log file paths or globs covered by rotation (default `["/var/log/nginx/*.log"]`).
- **FR-006**: The `nginx` role MUST isolate OS-specific logrotate file creation owner/group values (`www-data`/`adm` on Debian-family; `nginx`/`root` on RedHat-family) and the `logrotate` package dependency in OS-specific variable files rather than hardcoding them in tasks or templates.
- **FR-007**: When `nginx_logrotate_enabled` is `true`, the `nginx` role MUST ensure `logrotate` is installed, validate logrotate parameters (positive integer retention count, allowed frequency, valid mode string, non-empty log path list), render `/etc/logrotate.d/nginx` with a safe `postrotate` hook that sends `USR1` to `/run/nginx.pid` only when the PID file is present, and avoid interrupting Nginx connections.
- **FR-008**: When `nginx_logrotate_enabled` is `false`, the `nginx` role MUST skip managing `/etc/logrotate.d/nginx` so operator-managed or package-default rotation files are left untouched.

#### Fluent Bit Role — JSON Nginx Access Log Parsing & Forwarding

- **FR-009**: The `fluentbit` role MUST provide a user-tunable variable `fluentbit_nginx_access_log_format` in `defaults/main.yml` supporting `"combined"` (default, preserving existing regex parsing behavior) and `"json"` (for structured JSON access logs such as Nginx `json_analytics`).
- **FR-010**: The `fluentbit` role MUST validate `fluentbit_nginx_access_log_format` at the start of execution, failing fast with a descriptive error if an unsupported value is provided.
- **FR-011**: The `fluentbit` role MUST register a JSON parser (`nginx_access_json`) in `/etc/fluent-bit/parsers.conf` configured to parse JSON-formatted Nginx access log lines, extract the event timestamp from `time_iso8601` (preserving the `time_iso8601` field in the output record), and decode all top-level JSON fields.
- **FR-012**: When `fluentbit_nginx_enabled` is `true` and `fluentbit_nginx_access_log_format` is `"json"`, the `fluentbit` role MUST configure the Nginx access log pipeline to:
  - Tail the configured `fluentbit_nginx_access_log_paths` (whose default `/var/log/nginx/*access*.log` matches both `access.log` and `json_access.log`) with persistent offset tracking in `fluentbit_storage_dir`.
  - Parse each incoming log line with the `nginx_access_json` parser while reserving existing record data on parse failure (preventing silent drops of malformed lines) and lifting all parsed JSON keys to top-level structured fields without embedding a redundant raw JSON string copy.
  - Enrich parsed records with `log_source: nginx_access`, `level: INFO`, and `hostname`, and populate a non-empty `message` field (from the parsed `request` field when present, or the preserved raw log / fallback string when absent) so records flow cleanly through the existing shared outputs (Grafana Loki, Graylog GELF, stdout, and `fluentbit_extra_outputs`) without adding a dedicated Nginx-only Loki output block.
- **FR-013**: Existing Nginx error log collection (`nginx_error`), Laravel multiline log collection, system log collection, and all output plugins (Graylog GELF, Grafana Loki, stdout, extra outputs) MUST continue to function identically regardless of whether Nginx access logs use `"combined"` or `"json"` format.

#### Cross-Role Compliance & Portability

- **FR-014**: Both modified roles (`nginx` and `fluentbit`) MUST maintain full multi-OS support across all 8 CI matrix Linux distributions (Ubuntu 22.04, Ubuntu 24.04, Ubuntu 26.04, Debian 12, Debian 13, Rocky Linux 8, Rocky Linux 9, Rocky Linux 10), pass collection linting (`yamllint` and `ansible-lint`), update their respective `README.md` documentation for all new variables and usage examples, and remain strictly idempotent on consecutive runs.

### Key Entities

- **Nginx Access Log Format (`main` | `json_analytics`)**: The structured or plain-text schema emitted by Nginx for every HTTP request, where `json_analytics` defines the 36-field JSON-escaped telemetry object specified by the Grafana Cloud Nginx integration.
- **Nginx Logrotate Policy (`/etc/logrotate.d/nginx`)**: The host-level rotation configuration governing which Nginx log files are rotated, how frequently rotation occurs, how many archived log files are retained (`rotate`), whether archives are compressed, file creation permissions/ownership, and how Nginx is signaled to reopen log files.
- **Fluent Bit Nginx Access Log Pipeline**: The ingestion, JSON/regex parsing, metadata enrichment, and message normalization pipeline that converts raw Nginx access log lines into structured records forwarded to Loki, Graylog, stdout, or custom destinations.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: When configured with `json_analytics`, 100% of HTTP requests served by Nginx produce single-line, valid JSON access log entries containing all 36 Grafana `json_analytics` fields (including requests with special characters requiring JSON escaping) across all 8 supported Linux distributions.
- **SC-002**: Operators can change the number of retained Nginx log files via a single role variable, and 100% of supported hosts render a syntax-valid `/etc/logrotate.d/nginx` policy matching the requested retention count and passing logrotate dry-run verification without errors.
- **SC-003**: When Fluent Bit is configured for JSON Nginx access logs, 100% of valid `json_analytics` log entries written to monitored access log paths are parsed into structured top-level fields with accurate timestamps, host/source metadata, and a non-empty `message` field, and delivered to configured outputs within 5 seconds of being written.
- **SC-004**: Existing playbooks that do not override the new logging or format variables experience 0 breaking changes (Nginx retains `main` format on `/var/log/nginx/access.log`; Fluent Bit retains `combined` regex parsing).
- **SC-005**: Re-running either the `nginx` or `fluentbit` role with identical configuration produces 0 changed tasks and 0 unnecessary service restarts across all 8 supported Linux distributions.

## Assumptions

- **GeoIP2 country mapping out of scope by default**: The optional GeoIP2 extension shown in the Grafana Cloud documentation (`geoip_country_code` with `/etc/nginx/GeoLite2-Country.mmdb`) requires an external MaxMind GeoLite2 database and license key that cannot be bundled or assumed present; therefore, the built-in `json_analytics` format implements the standard 36-field schema without GeoIP2. Operators needing GeoIP2 can extend Nginx via custom configuration or site templates.
- **Default Nginx access log path preserved**: Even when `nginx_access_log_format` is set to `json_analytics`, `nginx_access_log_path` defaults to `/var/log/nginx/access.log` (and can be explicitly set to `/var/log/nginx/json_access.log` if preferred) to avoid leaving stale `/var/log/nginx/access.log` files on hosts switching formats. Because Fluent Bit's default `fluentbit_nginx_access_log_paths` glob is `["/var/log/nginx/*access*.log"]` and logrotate's default glob is `["/var/log/nginx/*.log"]`, both `/var/log/nginx/access.log` and `/var/log/nginx/json_access.log` work automatically without changing glob defaults.
- **Single active access log format per Fluent Bit Nginx pipeline**: A host running Fluent Bit's built-in Nginx access pipeline parses its monitored access logs using either `"combined"` (regex) or `"json"` mode. Hosts requiring simultaneous parsing of both plain-text and JSON Nginx access logs on different paths can reuse the always-registered `nginx_access_json` parser via `fluentbit_extra_inputs` and `fluentbit_extra_filters`.
- **Nginx PID file consistency**: Because the `nginx` role explicitly configures `pid /run/nginx.pid;` in `nginx.conf` across both Debian-family and RedHat-family hosts, `/etc/logrotate.d/nginx` reliably signals `/run/nginx.pid` with `USR1` on all supported distributions.
- **Grafana Cloud / Loki label customization**: The `fluentbit` role already exposes `fluentbit_loki_labels` and `fluentbit_loki_line_format` (defaulting to `"json"`), allowing operators integrating with Grafana Cloud Nginx dashboards to customize labels (such as `job=integrations/nginx`) without requiring separate hardcoded Loki output blocks.
