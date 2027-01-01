# Role Interface Contract: `hifra01.utils.nginx` Logging Formats

**Feature**: `017-nginx-json-log-format`
**Date**: 2027-01-01

## Role Variables Contract

| Variable | Type | Default | Allowed Values | Behavior |
|---|---|---|---|---|
| `nginx_access_log_format` | string | `"main"` | `"main"`, `"json"`, `"json_analytics"` | Selects the active log format for the global `access_log` directive in `nginx.conf`. Invalid values fail pre-flight assertion. |
| `nginx_access_log_path` | string | `"/var/log/nginx/access.log"` | Non-empty path | Destination path for global access logs (unchanged). |

## Rendered `nginx.conf` Log Format Contract

The `http` block in `/etc/nginx/nginx.conf` MUST always define all three formats:

1. `log_format main ...` (unchanged plain-text combined format)
2. `log_format json escape=json ...` (new 14-field compact JSON format):

```nginx
    log_format json escape=json '{'
        '"time_iso8601":"$time_iso8601",'
        '"request_id":"$request_id",'
        '"remote_addr":"$remote_addr",'
        '"http_x_forwarded_for":"$http_x_forwarded_for",'
        '"http_host":"$http_host",'
        '"request_method":"$request_method",'
        '"request_uri":"$request_uri",'
        '"request":"$request",'
        '"status":"$status",'
        '"body_bytes_sent":"$body_bytes_sent",'
        '"request_time":"$request_time",'
        '"upstream_response_time":"$upstream_response_time",'
        '"http_referer":"$http_referer",'
        '"http_user_agent":"$http_user_agent"'
    '}';
```

3. `log_format json_analytics escape=json ...` (unchanged 36-field Grafana Cloud format)

## Downstream Compatibility Contract (`hifra01.utils.fluentbit`)

When `hifra01.utils.fluentbit` is configured with `fluentbit_nginx_access_log_format: "json"`, logs emitted by `log_format json` satisfy:
- `nginx_access_json` parser `Time_Key: time_iso8601` (`%Y-%m-%dT%H:%M:%S%z`)
- `modify` filter `Copy request message` (ensuring non-empty `short_message` for Graylog GELF)
