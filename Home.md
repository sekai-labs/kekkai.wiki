# kekkai Wiki

**kekkai** is a hardened, API-driven wrapper around [Caddy](https://caddyserver.com/) (`github.com/caddyserver/caddy/v2`) compiled into a single Go binary. It embeds Caddy as a library, disables Caddy's built-in Admin API (`{"admin":{"disabled":true}}`), and exposes an authenticated, policy-validated v1 Control API (plus optional Docker label discovery) as the only way to update Caddy's runtime configuration.

> **Disclaimer:** kekkai is an unofficial project and is not affiliated with or endorsed by Caddy or Light Code Labs.

## Documentation

- [[Quick Start|Quick-Start]] — Build, create API keys, start kekkai, and manage sites with `curl`
- [[Configuration|Configuration]] — YAML, JSON, and `KEKKAI_*` environment variables (Control API, mTLS, ACME/Cloudflare, Policy, Metrics)
- [[TLS & Providers|TLS-and-Providers]] — Caddy ACME (Let's Encrypt / ZeroSSL / Cloudflare DNS-01), Control API mTLS, and API vs Docker label overrides
- [[Rate Limiting & Circuit Breaker|Rate-Limiting-and-Circuit-Breaker]] — Token-bucket modes, `local` vs `redis`, adaptive CPU/RAM scaling, signed cookies (`cookie_gate`), and error-based circuit breaking
- [[Docker Label Discovery|Docker-Discovery]] — Traefik-style dynamic container routing using `kekkai.*` labels
- [[Deployment & Operations|Deployment]] — Hardened `systemd` unit, distroless Docker, Prometheus `/metrics`, and live resource review (`GET /v1/system`)

## Security Model Highlights

- **Caddy Admin API disabled:** Every generated Caddy config sets `{"admin":{"disabled":true}}`.
- **No raw Caddy JSON:** Clients manage a high-level `Site` model; kekkai validates and compiles deterministic Caddy JSON server-side.
- **Control API isolation:** Binds only to `127.0.0.1` / `::1` or a `unix://` socket, with optional mTLS, 1 MB body limit, `DisallowUnknownFields`, and per-IP + per-key rate limits.
- **Hashed API keys:** 32-byte random `kk_...` keys stored only as SHA-256 hashes and verified with `crypto/subtle.ConstantTimeCompare`.
- **SSRF protection:** Blocks loopback, link-local / cloud metadata (`169.254.169.254`), private RFC 1918 / ULA / CGNAT ranges, and `.internal`/`.local` upstreams by default.
- **Atomic rollback:** `caddy.Load()` runs before `state.json` is committed; failed reloads leave the previous state intact.
