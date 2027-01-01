# Feature Specification: Compact Nginx JSON Access Log Format (`nginx`)

**Feature Branch**: `017-nginx-json-log-format`

**Created**: 2027-01-01

**Status**: Draft

**Input**: User description: "add the new json log format to nginx.conf without replacing json_analytics"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Select Compact `json` Format for Nginx Access Logs (Priority: P1)

Infrastructure operators running high-traffic Nginx web servers and reverse proxies need a lightweight, structured JSON access log format named `json` that captures essential request, client, tracing, latency, and upstream timing metadata without the disk and log-ingestion overhead of the 36-field `json_analytics` format.

**Why this priority**: Providing a lighter structured JSON option directly reduces disk consumption, logrotate volume, and centralized logging ingestion costs while preserving the core fields needed for troubleshooting, tracing, and latency monitoring.

**Independent Test**: Can be fully tested by applying the `nginx` role with `nginx_access_log_format` set to `"json"`, sending HTTP requests (including requests with special characters requiring JSON escaping), and verifying that Nginx validates cleanly, serves traffic normally, and appends valid, compact single-line JSON records containing all 14 specified fields to the configured access log path.

**Acceptance Scenarios**:

1. **Given** a supported Debian-family or RedHat-family host where the `nginx` role is applied with `nginx_access_log_format: "json"`, **When** Nginx processes an HTTP request, **Then** Nginx passes configuration validation, reloads/restarts cleanly, and writes a valid single-line JSON object to the configured access log path containing exactly the 14 fields: `time_iso8601`, `request_id`, `remote_addr`, `http_x_forwarded_for`, `http_host`, `request_method`, `request_uri`, `request`, `status`, `body_bytes_sent`, `request_time`, `upstream_response_time`, `http_referer`, and `http_user_agent`.
2. **Given** an HTTP request containing characters that require JSON escaping (such as double quotes or backslashes in the query string, `Referer`, or `User-Agent` header), **When** Nginx writes the log entry using the `json` format, **Then** the emitted log entry remains strictly valid JSON with special characters properly escaped.
3. **Given** an emitted `json` access log entry compared against a `json_analytics` entry for the same request, **When** measuring the serialized log payload, **Then** the `json` format omits redundant fields and extraneous JSON whitespace (no spaces after colons or commas), producing a substantially smaller log line while preserving `time_iso8601` and `request` for seamless downstream log ingestion.

---

### User Story 2 - Preserve Coexistence with `main` and `json_analytics` Log Formats (Priority: P2)

Operators who already use the default plain-text `main` format or the 36-field Grafana Cloud `json_analytics` format need all three log format definitions (`main`, `json_analytics`, and `json`) to coexist in the global HTTP configuration without changing default behavior or breaking existing playbooks and custom virtual hosts.

**Why this priority**: Backward compatibility ensures existing deployments experience zero unexpected log schema changes, while also allowing custom site configurations (`custom_config` / `template`) to reference any of the three formats explicitly.

**Independent Test**: Can be independently tested by applying the `nginx` role with default settings (`main`) and with `json_analytics`, verifying that all three format definitions (`main`, `json_analytics`, `json`) are always present in `nginx.conf` and that switching between them works cleanly and idempotently.

**Acceptance Scenarios**:

1. **Given** a supported host where the `nginx` role is applied with default settings, **When** `nginx_access_log_format` is not overridden, **Then** Nginx continues to use `main` for the global `access_log` directive while defining all three formats (`main`, `json`, and `json_analytics`) in the `http` block.
2. **Given** a supported host where the operator configures `nginx_access_log_format: "json_analytics"`, **When** the `nginx` role is applied and HTTP requests are served, **Then** Nginx continues to emit the unchanged 36-field `json_analytics` log entries without regression.
3. **Given** a supported host where an operator supplies an unsupported value for `nginx_access_log_format` (anything other than `main`, `json`, or `json_analytics`), **When** the `nginx` role starts execution, **Then** pre-flight validation fails immediately with a clear error before modifying Nginx configuration.

---

### Edge Cases

- **Empty optional request values**: For static or direct non-proxied requests, variables such as `http_x_forwarded_for`, `upstream_response_time`, and `http_referer` are empty; the `json` format MUST still emit valid JSON with empty string values (`""`) rather than malformed or unquoted tokens.
- **Multiple upstream attempts**: When Nginx retries an upstream and `$upstream_response_time` contains comma-separated timings (e.g., `"0.002, 0.015"`), quoting the value as a JSON string ensures the log entry remains valid JSON.
- **Special characters in headers or URIs**: Double quotes, backslashes, and control characters in `request`, `request_uri`, `http_referer`, or `http_user_agent` MUST be escaped so every line is valid JSON.
- **Downstream Fluent Bit JSON parsing compatibility**: Because the existing `fluentbit` role's `nginx_access_json` parser extracts timestamps from `time_iso8601` and copies `request` to `message` for GELF/Graylog compatibility, the `json` format MUST preserve both `time_iso8601` and `request` key names verbatim.
- **Strict idempotency**: Re-applying the `nginx` role with `nginx_access_log_format: "json"` (or `"main"` / `"json_analytics"`) produces zero changed tasks and zero service restarts on repeated runs across all supported Debian-family and RedHat-family distributions.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The `nginx` role MUST define a new compact JSON log format named `json` (with JSON escaping enabled) in the global `http` block of `nginx.conf`, alongside the existing `main` and `json_analytics` log formats without modifying or removing either existing format.
- **FR-002**: The `json` log format MUST emit compact single-line JSON (without extraneous whitespace after colons or commas) containing exactly the following 14 fields:
  - `time_iso8601` (`$time_iso8601`)
  - `request_id` (`$request_id`)
  - `remote_addr` (`$remote_addr`)
  - `http_x_forwarded_for` (`$http_x_forwarded_for`)
  - `http_host` (`$http_host`)
  - `request_method` (`$request_method`)
  - `request_uri` (`$request_uri`)
  - `request` (`$request`)
  - `status` (`$status`)
  - `body_bytes_sent` (`$body_bytes_sent`)
  - `request_time` (`$request_time`)
  - `upstream_response_time` (`$upstream_response_time`)
  - `http_referer` (`$http_referer`)
  - `http_user_agent` (`$http_user_agent`)
- **FR-003**: The `nginx` role MUST accept `"json"` as a valid value for `nginx_access_log_format` in addition to `"main"` and `"json_analytics"`, while keeping `"main"` as the default in `defaults/main.yml`.
- **FR-004**: Pre-flight configuration validation in the `nginx` role MUST allow `nginx_access_log_format` values in `['main', 'json', 'json_analytics']` and fail fast on any other value.
- **FR-005**: Role documentation (`roles/nginx/README.md`) MUST be updated to document the new `json` log format alongside `main` and `json_analytics`, including its 14-field scope and usage example.
- **FR-006**: Automated Molecule verification MUST confirm that `log_format json escape=json` is defined in `nginx.conf` alongside `main` and `json_analytics`, and that selecting `nginx_access_log_format: "json"` produces valid JSON log entries containing all 14 expected fields (including properly escaped special characters) across all supported Debian-family and RedHat-family distributions.

### Key Entities *(include if feature involves data)*

- **Compact JSON Access Log Record (`json`)**: A single-line, compactly serialized JSON object emitted per HTTP request by Nginx containing 14 string-typed fields covering timestamp (`time_iso8601`), request correlation (`request_id`), client/proxy identity (`remote_addr`, `http_x_forwarded_for`, `http_referer`, `http_user_agent`), request target (`http_host`, `request_method`, `request_uri`, `request`), response outcome (`status`, `body_bytes_sent`), and latency (`request_time`, `upstream_response_time`).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Selecting `nginx_access_log_format: "json"` produces valid, parseable single-line JSON entries containing all 14 required fields on 100% of test requests, including requests with special characters requiring escaping.
- **SC-002**: Serialized `json` log lines are at least 45% smaller in byte size than equivalent `json_analytics` log lines for typical HTTP requests.
- **SC-003**: Existing `main` and `json_analytics` configurations remain 100% backward compatible with zero changes to their field schemas or default selection (`main`).
- **SC-004**: The `nginx` role passes all linting checks (`yamllint .`, `ansible-lint`) and multi-distro Molecule verification (including idempotency) across all 8 supported CI matrix distributions without error.

## Assumptions

- The default value of `nginx_access_log_format` remains `"main"` to preserve backward compatibility for existing users.
- Global `access_log` selection remains configured once in the `http` block of `nginx.conf` (consistent with `013-nginx-json-logging-fluentbit`); custom virtual hosts can still explicitly reference `main`, `json`, or `json_analytics` in their own `access_log` directives if desired.
- No changes to the `fluentbit` role are required because the existing `nginx_access_json` parser (`Time_Key time_iso8601`) and `modify` filter (`Copy request message`) are already compatible with the `json` format's field names.
- All field values in the `json` format are emitted as quoted JSON strings via Nginx's `escape=json` directive, matching `json_analytics` and avoiding invalid JSON when optional fields (such as `$upstream_response_time`) are empty or multi-valued.
