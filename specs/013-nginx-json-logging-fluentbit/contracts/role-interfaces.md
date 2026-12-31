# Role & Configuration Contracts

**Feature**: `013-nginx-json-logging-fluentbit`  
**Date**: 2026-12-25

## 1. `hifra01.utils.nginx` Role Variable Contract

### New User-Tunable Defaults (`roles/nginx/defaults/main.yml`)

```yaml
# Global Nginx logging configuration
nginx_access_log_format: "main"
nginx_access_log_path: "/var/log/nginx/access.log"
nginx_error_log_path: "/var/log/nginx/error.log"
nginx_error_log_level: "warn"

# Nginx logrotate configuration
nginx_logrotate_enabled: true
nginx_logrotate_rotate: 14
nginx_logrotate_frequency: "daily"
nginx_logrotate_compress: true
nginx_logrotate_delaycompress: true
nginx_logrotate_dateext: false
nginx_logrotate_create_mode: "0640"
nginx_logrotate_log_paths:
  - "/var/log/nginx/*.log"
```

### Rendered `/etc/nginx/nginx.conf` Logging Directives

```nginx
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';

    log_format json_analytics escape=json '{'
        '"msec": "$msec", '
        '"connection": "$connection", '
        '"connection_requests": "$connection_requests", '
        '"pid": "$pid", '
        '"request_id": "$request_id", '
        '"request_length": "$request_length", '
        '"remote_addr": "$remote_addr", '
        '"remote_user": "$remote_user", '
        '"remote_port": "$remote_port", '
        '"time_local": "$time_local", '
        '"time_iso8601": "$time_iso8601", '
        '"request": "$request", '
        '"request_uri": "$request_uri", '
        '"args": "$args", '
        '"status": "$status", '
        '"body_bytes_sent": "$body_bytes_sent", '
        '"bytes_sent": "$bytes_sent", '
        '"http_referer": "$http_referer", '
        '"http_user_agent": "$http_user_agent", '
        '"http_x_forwarded_for": "$http_x_forwarded_for", '
        '"http_host": "$http_host", '
        '"server_name": "$server_name", '
        '"request_time": "$request_time", '
        '"upstream": "$upstream_addr", '
        '"upstream_connect_time": "$upstream_connect_time", '
        '"upstream_header_time": "$upstream_header_time", '
        '"upstream_response_time": "$upstream_response_time", '
        '"upstream_response_length": "$upstream_response_length", '
        '"upstream_cache_status": "$upstream_cache_status", '
        '"ssl_protocol": "$ssl_protocol", '
        '"ssl_cipher": "$ssl_cipher", '
        '"scheme": "$scheme", '
        '"request_method": "$request_method", '
        '"server_protocol": "$server_protocol", '
        '"pipe": "$pipe", '
        '"gzip_ratio": "$gzip_ratio"'
    '}';

    access_log {{ nginx_access_log_path }} {{ nginx_access_log_format }};
    error_log {{ nginx_error_log_path }} {{ nginx_error_log_level }};
```

*(Note: `"upstream": "$upstream_addr"` matches the official Grafana Cloud Nginx integration `json_analytics` definition.)*

### Rendered `/etc/logrotate.d/nginx` Contract

```text
/var/log/nginx/*.log {
    daily
    missingok
    rotate 14
    compress
    delaycompress
    notifempty
    create 0640 <os_owner> <os_group>
    sharedscripts
    postrotate
        [ -s /run/nginx.pid ] && kill -USR1 "$(cat /run/nginx.pid)" || true
    endscript
}
```

- `dateext` is emitted only when `nginx_logrotate_dateext` is `true`.
- `compress` is emitted when `nginx_logrotate_compress` is `true`; `delaycompress` is emitted only when both `nginx_logrotate_compress` and `nginx_logrotate_delaycompress` are `true`.
- When `nginx_logrotate_compress` is `false`, `nocompress` is explicitly emitted so global `compress` settings in `/etc/logrotate.conf` are overridden.

## 2. `hifra01.utils.fluentbit` Role Variable Contract

### New User-Tunable Default (`roles/fluentbit/defaults/main.yml`)

```yaml
fluentbit_nginx_access_log_format: "combined"
```

### Rendered `/etc/fluent-bit/parsers.conf` Addition (Always Present)

```ini
[PARSER]
    Name        nginx_access_json
    Format      json
    Time_Key    time_iso8601
    Time_Format %Y-%m-%dT%H:%M:%S%z
    Time_Keep   On
```

### Rendered `/etc/fluent-bit/fluent-bit.conf` Nginx Access Filter Pipeline

When `fluentbit_nginx_access_log_format == 'combined'` (unchanged):

```ini
[FILTER]
    Name         parser
    Match        {{ fluentbit_nginx_access_tag }}
    Key_Name     log
    Parser       nginx_access
    Reserve_Data On
    Preserve_Key On

[FILTER]
    Name     modify
    Match    {{ fluentbit_nginx_access_tag }}
    Add      log_source nginx_access
    Add      level INFO
    Rename   log message
```

When `fluentbit_nginx_access_log_format == 'json'`:

```ini
[FILTER]
    Name         parser
    Match        {{ fluentbit_nginx_access_tag }}
    Key_Name     log
    Parser       nginx_access_json
    Reserve_Data On
    Preserve_Key Off

[FILTER]
    Name     modify
    Match    {{ fluentbit_nginx_access_tag }}
    Add      log_source nginx_access
    Add      level INFO
    Copy     request message
    Rename   log message
    Add      message nginx_access_json
```

All parsed Nginx access records continue to pass through the global `record_modifier` (`hostname ${HOSTNAME}`) and all enabled shared `[OUTPUT]` plugins (Graylog GELF, Grafana Loki, stdout, `fluentbit_extra_outputs`).
