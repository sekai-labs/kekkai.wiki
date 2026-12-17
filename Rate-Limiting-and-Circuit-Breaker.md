# Rate Limiting, Circuit Breaker & Signed Cookies

kekkai compiles each site's traffic controls in strict security order before `reverse_proxy`:

```text
kekkai_cookie_gate -> kekkai_rate_limit -> kekkai_circuit_breaker -> reverse_proxy
```

## 1. Signed Cookie Gate (`cookie_gate`)

Requires requests to carry a valid HMAC-SHA256 signed cookie (`<subject>.<expires_unix>.<sig>` or IP-bound):

```json
{
  "host": "app.example.com",
  "upstreams": ["10.0.0.10:8080"],
  "tls": "auto",
  "cookie_gate": {
    "enabled": true,
    "cookie_name": "kekkai_allow",
    "exclude_paths": ["/login", "/healthz"],
    "bind_ip": true,
    "reject_status": 403
  }
}
```

## 2. Token-Bucket Rate Limiting (`rate_limit`)

Supports multiple zones per site, evaluated in order.

### Keying Modes (`mode`)
- `per_ip`: Client socket IP by default (ignores `X-Forwarded-For` unless `use_forwarded_ip: true`).
- `per_ip_subnet`: Masks IPv4/IPv6 addresses using `subnet_prefix` (e.g., `64` for IPv6 `/64`).
- `per_header`: Keys on a validated HTTP header (`header_name`, e.g., `X-API-Key`).
- `per_cookie`: Verifies an HMAC-SHA256 cookie (`cookie_name`); falls back to `per_ip` if missing/invalid, or rejects with `429` if `require_valid_cookie: true`.
- `global`: Single shared bucket for the zone/site.
- `adaptive`: Global bucket scaled by system health.

### Adaptive System-Health Scaling (`adaptive`)
Any zone can enable `adaptive` scaling. When container/host CPU, memory, or in-flight requests cross `*_start`, kekkai smoothly scales `requests_per_second` and `burst` down toward `min_scale`:

```json
{
  "rate_limit": {
    "zones": [
      {
        "name": "api-per-key",
        "mode": "per_header",
        "header_name": "X-API-Key",
        "requests_per_second": 100,
        "burst": 200,
        "paths": ["/api/*"],
        "adaptive": {
          "enabled": true,
          "min_scale": 0.1,
          "cpu_start": 0.70,
          "cpu_max": 0.95,
          "mem_start": 0.80,
          "mem_max": 0.95,
          "max_inflight": 5000
        }
      }
    ]
  }
}
```

## 3. Error-Based Circuit Breaker (`circuit_breaker`)

Blocks clients that trigger repeated error status codes (e.g., `500`s, `401`/`403`/`404` scans):

```json
{
  "circuit_breaker": {
    "zones": [
      {
        "name": "err-guard",
        "key_by": "per_ip",
        "status_codes": [500, 502, 503, 504],
        "error_threshold": 10,
        "window": "1m",
        "block_duration": "5m",
        "half_open_probes": 2,
        "block_status": 429
      }
    ]
  }
}
```

## 4. `local` vs `redis` Backend

Configure in `config.yaml` or env vars:

```yaml
traffic_control:
  backend: "redis" # "local" (default) or "redis"
  max_keys: 100000
  sweep_interval: "1m"
  key_ttl: "10m"
  redis:
    addr: "127.0.0.1:6379"
    password: "" # or KEKKAI_REDIS_PASSWORD
    db: 0
    key_prefix: "kekkai:tc:"
    fail_mode: "open" # "open" or "closed"
```
