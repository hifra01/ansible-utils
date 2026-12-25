# Data Model: Nginx JSON Access Logging, Logrotate Retention, and Fluent Bit JSON Log Parsing

**Feature**: `013-nginx-json-logging-fluentbit`  
**Date**: 2026-12-25  
**Spec**: [spec.md](spec.md)

## 1. Nginx Global Logging Configuration (`roles/nginx`)

Managed in `roles/nginx/defaults/main.yml`, validated in `roles/nginx/tasks/main.yml`, and rendered in the `http` block of `/etc/nginx/nginx.conf` (global-only; no per-site `nginx_sites` overrides).

| Variable | Type | Default | Allowed Values / Validation Rules |
|---|---|---|---|
| `nginx_access_log_format` | `string` | `"main"` | Must be in `['main', 'json_analytics']` |
| `nginx_access_log_path` | `string` | `"/var/log/nginx/access.log"` | Non-empty string (e.g., `"/var/log/nginx/json_access.log"`) |
| `nginx_error_log_path` | `string` | `"/var/log/nginx/error.log"` | Non-empty string |
| `nginx_error_log_level` | `string` | `"warn"` | Must be in `['debug', 'info', 'notice', 'warn', 'error', 'crit', 'alert', 'emerg']` |

### State Transitions
- Changing any logging variable triggers `Configure main nginx.conf` → notifies `"validate and restart nginx"` → runs `nginx -t` → restarts Nginx only if syntax validation succeeds.
- Both `log_format main` and `log_format json_analytics escape=json` are always defined in `http { ... }`.

## 2. Nginx `json_analytics` Record Schema (36 Fields)

Emitted as a single-line JSON object per HTTP request when `nginx_access_log_format: "json_analytics"`. All 36 values are JSON-escaped strings (`escape=json`):

| Category | Fields |
|---|---|
| Timing & Identity | `msec`, `connection`, `connection_requests`, `pid`, `request_id`, `time_local`, `time_iso8601` |
| Client & Request | `request_length`, `remote_addr`, `remote_user`, `remote_port`, `request`, `request_uri`, `args`, `request_method`, `server_protocol`, `scheme`, `http_host`, `server_name` |
| Response & Headers | `status`, `body_bytes_sent`, `bytes_sent`, `http_referer`, `http_user_agent`, `http_x_forwarded_for`, `request_time`, `pipe`, `gzip_ratio` |
| Upstream | `upstream`, `upstream_connect_time`, `upstream_header_time`, `upstream_response_time`, `upstream_response_length`, `upstream_cache_status` |
| TLS | `ssl_protocol`, `ssl_cipher` |

Empty Nginx variables (e.g., `$upstream`, `$ssl_protocol`, `$gzip_ratio` on plain HTTP static requests) serialize cleanly as `""`.

## 3. Nginx Logrotate Policy (`roles/nginx`)

Managed in `roles/nginx/defaults/main.yml` (user-tunable) and `roles/nginx/vars/<OS>.yml` (OS-specific), rendered to `/etc/logrotate.d/nginx`.

### User-Tunable Defaults (`defaults/main.yml`)

| Variable | Type | Default | Validation Rules |
|---|---|---|---|
| `nginx_logrotate_enabled` | `bool` | `true` | Must be boolean |
| `nginx_logrotate_rotate` | `int` | `14` | Integer `>= 1` (validated when `nginx_logrotate_enabled` is `true`) |
| `nginx_logrotate_frequency` | `string` | `"daily"` | Must be in `['daily', 'weekly', 'monthly']` |
| `nginx_logrotate_compress` | `bool` | `true` | Must be boolean |
| `nginx_logrotate_delaycompress` | `bool` | `true` | Must be boolean (emitted only when `nginx_logrotate_compress` is `true`) |
| `nginx_logrotate_dateext` | `bool` | `false` | Must be boolean |
| `nginx_logrotate_create_mode` | `string` | `"0640"` | Non-empty quoted octal mode string matching `^0?[0-7]{3,4}$` |
| `nginx_logrotate_log_paths` | `list[string]` | `["/var/log/nginx/*.log"]` | Non-empty sequence of non-empty strings |

### OS-Specific Variables (`vars/Debian.yml`, `vars/RedHat.yml`)

| Variable | Debian-family (`vars/Debian.yml`) | RedHat-family (`vars/RedHat.yml`) |
|---|---|---|
| `nginx_logrotate_package` | `"logrotate"` | `"logrotate"` |
| `nginx_logrotate_create_owner` | `"www-data"` | `"nginx"` |
| `nginx_logrotate_create_group` | `"adm"` | `"root"` |

### State Transitions
- `nginx_logrotate_enabled: true`: Installs `nginx_logrotate_package` and renders `/etc/logrotate.d/nginx` (`mode: '0644'`). No Nginx service reload/restart is required.
- `nginx_logrotate_enabled: false`: Skips package install and file templating; existing `/etc/logrotate.d/nginx` is left untouched.

## 4. Fluent Bit Nginx Access Log Configuration (`roles/fluentbit`)

Managed in `roles/fluentbit/defaults/main.yml`, validated in `roles/fluentbit/tasks/main.yml`, and rendered into `/etc/fluent-bit/parsers.conf` and `/etc/fluent-bit/fluent-bit.conf`.

| Variable | Type | Default | Allowed Values / Validation Rules |
|---|---|---|---|
| `fluentbit_nginx_access_log_format` | `string` | `"combined"` | Must be in `['combined', 'json']` |

*(Existing variables `fluentbit_nginx_enabled`, `fluentbit_nginx_access_log_paths` defaulting to `["/var/log/nginx/*access*.log"]`, `fluentbit_nginx_access_tag`, `fluentbit_nginx_error_log_paths`, `fluentbit_nginx_error_tag`, and all shared output variables remain unchanged.)*

### Fluent Bit Parsed Record Shape (`fluentbit_nginx_access_log_format: "json"`)

| Record Case | Top-Level Keys Produced | `log` Key Retained? | `message` Value |
|---|---|---|---|
| Valid `json_analytics` line (with `request`) | All 36 JSON keys + `log_source: "nginx_access"`, `level: "INFO"`, `hostname`, `message` | No (`Preserve_Key Off`) | Copied from `request` |
| Valid JSON line without `request` | All parsed JSON keys + `log_source: "nginx_access"`, `level: "INFO"`, `hostname`, `message` | No (`Preserve_Key Off`) | Fallback `"nginx_access_json"` |
| Malformed / non-JSON line | `log_source: "nginx_access"`, `level: "INFO"`, `hostname`, `message` | Renamed to `message` | Raw original log line |
