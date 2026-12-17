# TLS & Providers Guide

kekkai separates **public proxy TLS** (handled by embedded Caddy) from **Control API TLS / mTLS** (protecting kekkai's management plane), and separates **daemon-level providers** (config/env) from **per-site rules** (API or Docker labels).

---

## 1. Caddy Proxy TLS (`tls: "auto"` vs `"off"`)

Each site specifies `tls: "auto"` or `tls: "off"`:

- **`"auto"`:** Served on `https_port` (default `:443`). Caddy automatically obtains, renews, and stores certificates in `data_dir`.
- **`"off"`:** Served on `http_port` (default `:80`) with `automatic_https` disabled (use behind an external TLS terminator or for local testing).

### Choosing an ACME Certificate Provider (`acme.provider`)

Configured at the daemon level via YAML, JSON, or `KEKKAI_*` environment variables:

#### Option A: Default (Let's Encrypt & ZeroSSL)
Uses **HTTP-01** and **TLS-ALPN-01** challenges (ports `80`/`443` must be reachable from the internet):

```yaml
http_port: 80
https_port: 443
acme:
  provider: "default"
  email: "ops@example.com"
```

#### Option B: Cloudflare DNS-01
Uses Cloudflare DNS-01 (works behind Cloudflare proxy / orange cloud or internal-only servers without exposing port `80` for challenges). Create a scoped Cloudflare API token with `Zone:DNS:Edit` (and optionally a `Zone:Read` token):

```yaml
acme:
  provider: "cloudflare"
  email: "ops@example.com"
  cloudflare:
    api_token: "your-cloudflare-api-token"
    zone_token: "" # optional
```

Or via environment variables:

```bash
export KEKKAI_ACME_PROVIDER=cloudflare
export KEKKAI_ACME_EMAIL=ops@example.com
export KEKKAI_ACME_CLOUDFLARE_API_TOKEN=your-cloudflare-api-token
```

---

## 2. Control API TLS & mTLS

Because the Control API binds only to `127.0.0.1`, `::1`, or a `unix://` socket, public ACME CAs cannot issue certificates for it. Use your own internal CA or self-signed certificates.

### Generate mTLS Certificates (`openssl` example)

```bash
# 1. Create a local CA
openssl req -x509 -newkey rsa:4096 -days 3650 -nodes \
  -keyout ca.key -out ca.crt -subj "/CN=kekkai-ca"

# 2. Create the Control API server cert (SAN: 127.0.0.1)
openssl req -newkey rsa:4096 -nodes \
  -keyout server.key -out server.csr -subj "/CN=127.0.0.1"
printf "subjectAltName=IP:127.0.0.1,DNS:localhost\n" > ext.cnf
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out server.crt -days 365 -extfile ext.cnf

# 3. Create a client cert for mTLS
openssl req -newkey rsa:4096 -nodes \
  -keyout client.key -out client.csr -subj "/CN=kekkai-admin-client"
openssl x509 -req -in client.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out client.crt -days 365
```

### Enable TLS / mTLS in `config.yaml`

```yaml
listen: "127.0.0.1:9443"
tls:
  cert_file: "/etc/kekkai/tls/server.crt"
  key_file: "/etc/kekkai/tls/server.key"
  client_ca_file: "/etc/kekkai/tls/ca.crt" # omit for TLS-only without mTLS
```

### Calling the Control API with mTLS

```bash
curl --cacert ca.crt --cert client.crt --key client.key \
  -H "Authorization: Bearer $KEKKAI_KEY" \
  https://127.0.0.1:9443/v1/sites
```

---

## 3. Configuring Providers: Daemon vs API vs User/Labels

| Setting | Where it is configured | Who controls it |
| :--- | :--- | :--- |
| `acme.provider`, `cloudflare.api_token` | `config.yaml` / `json` / `KEKKAI_ACME_*` | Operator (startup) |
| `cookie.secret` | `config.yaml` / `json` / `KEKKAI_COOKIE_SECRET` | Operator (startup) |
| `traffic_control.backend` (`local` / `redis`) | `config.yaml` / `json` / `KEKKAI_TRAFFIC_*` | Operator (startup) |
| `discovery.docker.enabled` | `config.yaml` / `json` / `KEKKAI_DISCOVERY_*` | Operator (startup) |
| Per-site `tls`, `rate_limit`, `circuit_breaker`, `cookie_gate` | Control API (`PUT /v1/sites/{id}`) or Docker labels (`kekkai.*`) | API user / container owner |

### Overriding a Docker-Discovered Site via API

If a container is discovered from Docker labels (`source: "docker"`), an API user with `write` scope can override it using `PUT /v1/sites/{id}`:

1. `PUT /v1/sites/{id}` replaces the full `Site` record and marks it `source: "api"`.
2. Future Docker events **will not** overwrite the `"api"`-managed site.
3. Calling `DELETE /v1/sites/{id}` removes the override; the next Docker sync re-creates the site from labels if the container is still running.

*(Note: `PUT /v1/sites/{id}` is a full replacement, not a partial patch. If `upstreams` uses a private Docker bridge IP, `policy.allow_private_upstreams: true` is required for API `PUT`s.)*

```bash
curl -s -X PUT http://127.0.0.1:9443/v1/sites/my-app \
  -H "Authorization: Bearer $KEKKAI_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "host": "example.com",
    "upstreams": ["172.17.0.2:8080"],
    "tls": "auto",
    "rate_limit": {
      "zones": [
        {
          "name": "api-override",
          "mode": "per_ip",
          "requests_per_second": 20,
          "burst": 40
        }
      ]
    }
  }'
```
