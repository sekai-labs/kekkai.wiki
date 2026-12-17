# Docker Label Discovery

kekkai includes a lightweight, opt-in Docker/Podman label scanner over `/var/run/docker.sock`. Discovered sites have `source: "docker"` and never overwrite or delete API-managed (`source: "api"`) sites.

## Enable Discovery

```yaml
discovery:
  docker:
    enabled: true
    socket: "/var/run/docker.sock"
    debounce: "250ms"
    label_prefix: "kekkai."
policy:
  allow_container_ips: true
```

Or via environment variables:

```bash
KEKKAI_DISCOVERY_DOCKER_ENABLED=true
KEKKAI_POLICY_ALLOW_CONTAINER_IPS=true
```

## Docker Compose Example (with Automatic HTTPS)

```yaml
services:
  kekkai:
    image: ghcr.io/sekai-labs/kekkai:main
    environment:
      KEKKAI_DATA_DIR: /var/lib/kekkai
      KEKKAI_HTTP_PORT: "80"
      KEKKAI_HTTPS_PORT: "443"
      KEKKAI_DISCOVERY_DOCKER_ENABLED: "true"
      KEKKAI_POLICY_ALLOW_CONTAINER_IPS: "true"
      # Optional Cloudflare DNS-01 instead of default Let's Encrypt/ZeroSSL:
      # KEKKAI_ACME_PROVIDER: "cloudflare"
      # KEKKAI_ACME_EMAIL: "you@example.com"
      # KEKKAI_ACME_CLOUDFLARE_API_TOKEN: "${CLOUDFLARE_API_TOKEN}"
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./kekkai-data:/var/lib/kekkai

  app:
    image: my-app
    labels:
      - kekkai.enable=true
      - kekkai.host=example.com
      - kekkai.tls=auto
      - kekkai.port=8080
      - kekkai.rate_limit.mode=per_ip
      - kekkai.rate_limit.rps=50
      - kekkai.rate_limit.burst=100
      - kekkai.circuit_breaker.threshold=10
      - kekkai.circuit_breaker.window=1m
      - kekkai.circuit_breaker.block=5m
```

## Supported Container Labels

- **Core:** `kekkai.enable=true`, `kekkai.host`, `kekkai.id`, `kekkai.port`, `kekkai.tls=auto|off`
- **Cookie Gate:** `kekkai.cookie_gate.enabled`, `kekkai.cookie_gate.cookie_name`, `kekkai.cookie_gate.paths`, `kekkai.cookie_gate.exclude_paths`, `kekkai.cookie_gate.bind_ip`, `kekkai.cookie_gate.reject_status`
- **Rate Limit:** `kekkai.rate_limit.mode`, `kekkai.rate_limit.rps`, `kekkai.rate_limit.burst`, `kekkai.rate_limit.header_name`, `kekkai.rate_limit.cookie_name`, `kekkai.rate_limit.subnet_prefix`, `kekkai.rate_limit.paths`, `kekkai.rate_limit.methods`, `kekkai.rate_limit.adaptive`
- **Circuit Breaker:** `kekkai.circuit_breaker.key_by`, `kekkai.circuit_breaker.status_codes`, `kekkai.circuit_breaker.threshold`, `kekkai.circuit_breaker.window`, `kekkai.circuit_breaker.block`, `kekkai.circuit_breaker.probes`, `kekkai.circuit_breaker.block_status`
