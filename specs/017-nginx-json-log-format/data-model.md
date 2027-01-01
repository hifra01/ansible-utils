# Data Model: Compact Nginx JSON Access Log Format (`nginx`)

**Feature**: `017-nginx-json-log-format`
**Date**: 2027-01-01

## Entities

### 1. Compact JSON Access Log Record (`json`)

A single-line, compactly serialized JSON object emitted per HTTP request by Nginx (`log_format json escape=json`).

| # | Field Key | Nginx Variable | Type | Purpose / Notes |
|---|---|---|---|---|
| 1 | `time_iso8601` | `$time_iso8601` | string (ISO-8601 timestamp) | Event timestamp; consumed by Fluent Bit `nginx_access_json` `Time_Key` |
| 2 | `request_id` | `$request_id` | string (32-char hex) | Unique per-request ID for distributed tracing |
| 3 | `remote_addr` | `$remote_addr` | string (IPv4/IPv6) | Client IP (unwrapped via `real_ip` when trusted proxies/Cloudflare active) |
| 4 | `http_x_forwarded_for` | `$http_x_forwarded_for` | string (nullable/empty) | Proxy/CDN forwarded-for header chain |
| 5 | `http_host` | `$http_host` | string | Requested `Host` header (virtual host identification) |
| 6 | `request_method` | `$request_method` | string | HTTP method (`GET`, `POST`, etc.) |
| 7 | `request_uri` | `$request_uri` | string | Full original request URI including query arguments |
| 8 | `request` | `$request` | string | Full HTTP request line; copied to `message` by Fluent Bit for GELF compatibility |
| 9 | `status` | `$status` | string (numeric) | HTTP response status code |
| 10 | `body_bytes_sent` | `$body_bytes_sent` | string (numeric) | Response body bytes sent to client |
| 11 | `request_time` | `$request_time` | string (seconds, ms precision) | Total request processing time |
| 12 | `upstream_response_time` | `$upstream_response_time` | string (nullable/empty or comma-separated) | Backend upstream response time(s) |
| 13 | `http_referer` | `$http_referer` | string (nullable/empty) | HTTP `Referer` header |
| 14 | `http_user_agent` | `$http_user_agent` | string (nullable/empty) | HTTP `User-Agent` header |

**Validation & Serialization Rules**:
- Must serialize as valid single-line JSON using Nginx `escape=json`.
- No whitespace after `:` or `,` separators.
- Exact key set equals the 14 keys above (no extra keys, no missing keys).
- Empty Nginx variables serialize as `""`.

### 2. Global Access Log Format Selection (`nginx_access_log_format`)

| Attribute | Value |
|---|---|
| Variable Name | `nginx_access_log_format` |
| Type | `string` |
| Default | `"main"` |
| Allowed Values | `"main"`, `"json"`, `"json_analytics"` |
| Scope | Global `http` block in `nginx.conf` (`access_log {{ nginx_access_log_path }} {{ nginx_access_log_format }};`) |
| Validation | Pre-flight `ansible.builtin.assert` in `roles/nginx/tasks/main.yml` |
