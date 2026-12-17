# Configuration

kekkai supports **YAML** (`.yaml`/`.yml`), **JSON** (`.json`), and **`KEKKAI_*` environment variables**. Unknown fields in YAML/JSON files are rejected at startup.

**Precedence:** `defaults` → `config file (-config or KEKKAI_CONFIG)` → `KEKKAI_* env vars` → `strict validation`.

## Control API Listener & mTLS

- `listen` (`KEKKAI_LISTEN`): Must be `unix://<path>` or a loopback TCP address (`127.0.0.1:<port>` / `[::1]:<port>`). Default: `"127.0.0.1:9443"`.
- `unix_mode` (`KEKKAI_UNIX_MODE`): File mode for Unix socket (default `0660`).
- `tls.cert_file` (`KEKKAI_TLS_CERT_FILE`), `tls.key_file` (`KEKKAI_TLS_KEY_FILE`): Enables TLS 1.2+ on the Control API.
- `tls.client_ca_file` (`KEKKAI_TLS_CLIENT_CA_FILE`): Enables mTLS (`RequireAndVerifyClientCert`).

## Caddy Ports & ACME TLS

- `http_port` (`KEKKAI_HTTP_PORT`): Default `80`.
- `https_port` (`KEKKAI_HTTPS_PORT`): Default `443`.
- `acme.provider` (`KEKKAI_ACME_PROVIDER`):
  - `"default"` (or empty): Let's Encrypt & ZeroSSL (HTTP-01 / TLS-ALPN-01).
  - `"cloudflare"`: Cloudflare DNS-01 challenge.
- `acme.email` (`KEKKAI_ACME_EMAIL`): ACME account email.
- `acme.cloudflare.api_token` (`KEKKAI_ACME_CLOUDFLARE_API_TOKEN`): Scoped Cloudflare API token (`Zone.DNS:Edit`). Required when `acme.provider == "cloudflare"`.
- `acme.cloudflare.zone_token` (`KEKKAI_ACME_CLOUDFLARE_ZONE_TOKEN`): Optional `Zone:Read` token.

## Signed Cookies

- `cookie.secret` (`KEKKAI_COOKIE_SECRET`): HMAC-SHA256 secret (32+ bytes recommended). Required if any site uses `cookie_gate` or `per_cookie` mode.
- `cookie.cookie_name` (`KEKKAI_COOKIE_NAME`): Default `"kekkai_allow"`.
- `cookie.ttl` (`KEKKAI_COOKIE_TTL`): Default `"24h"`.

## Policy & SSRF Protection

- `policy.max_sites` (`KEKKAI_POLICY_MAX_SITES`): Default `256`.
- `policy.allow_private_upstreams` (`KEKKAI_POLICY_ALLOW_PRIVATE_UPSTREAMS`): Default `false`.
- `policy.allow_loopback_upstreams` (`KEKKAI_POLICY_ALLOW_LOOPBACK_UPSTREAMS`): Default `false`.
- `policy.allow_link_local_upstreams` (`KEKKAI_POLICY_ALLOW_LINK_LOCAL_UPSTREAMS`): Default `false` (blocks `169.254.169.254` metadata).
- `policy.allow_container_ips` (`KEKKAI_POLICY_ALLOW_CONTAINER_IPS`): Default `false` (allows RFC 1918 IPs **only** for Docker-discovered sites while keeping API SSRF blocks active).
- `policy.resolve_upstream_dns` (`KEKKAI_POLICY_RESOLVE_UPSTREAM_DNS`): Default `false`.

## Prometheus Metrics (Opt-in)

- `metrics.enabled` (`KEKKAI_METRICS_ENABLED`): Default `false`.
- `metrics.listen` (`KEKKAI_METRICS_LISTEN`): Loopback TCP or `unix://` only (default `"127.0.0.1:9100"`, must differ from `listen`).
- `metrics.path` (`KEKKAI_METRICS_PATH`): Default `"/metrics"`.
- `metrics.caddy_metrics` (`KEKKAI_METRICS_CADDY_METRICS`): Default `true` (includes Caddy `caddy_http_*` metrics with `per_host: true` and `observe_catchall_hosts: false`).
