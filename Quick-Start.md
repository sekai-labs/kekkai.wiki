# Quick Start

## 1. Build from Source

```bash
git clone https://github.com/sekai-labs/kekkai.git
cd kekkai
make build
```

This produces `./bin/kekkai` with `-trimpath` and `CGO_ENABLED=0`.

## 2. Create a Configuration File

Create `config.yaml` (or `config.json`, or use `KEKKAI_*` environment variables):

```yaml
listen: "127.0.0.1:9443"
data_dir: "./data"
http_port: 8080
https_port: 8443
policy:
  allow_private_upstreams: true
```

## 3. Create an API Key

API keys are 32 random bytes, displayed **once** on creation, and stored only as SHA-256 hashes in `<data_dir>/keys.json`.

```bash
./bin/kekkai key create -config config.yaml -name admin-cli -scopes admin -ttl 720h
```

Manage keys at any time:

```bash
./bin/kekkai key list   -config config.yaml
./bin/kekkai key revoke -config config.yaml -name admin-cli
```

Available scopes:
- `read` — `GET /v1/sites`, `GET /v1/sites/{id}`, `GET /v1/system`
- `write` — `PUT /v1/sites/{id}`, `DELETE /v1/sites/{id}`, `POST /v1/apply` (implies `read`)
- `admin` — all `read` and `write` operations

## 4. Start kekkai

```bash
./bin/kekkai serve -config config.yaml
```

## 5. Manage Sites via `curl`

```bash
export KEKKAI_KEY="kk_..."

# Health check (unauthenticated)
curl -s http://127.0.0.1:9443/healthz

# Create or update a site
curl -s -X PUT http://127.0.0.1:9443/v1/sites/app1 \
  -H "Authorization: Bearer $KEKKAI_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "host": "app1.example.com",
    "upstreams": ["10.0.0.10:8080"],
    "tls": "off"
  }'

# List all sites
curl -s http://127.0.0.1:9443/v1/sites \
  -H "Authorization: Bearer $KEKKAI_KEY"

# Get a single site
curl -s http://127.0.0.1:9443/v1/sites/app1 \
  -H "Authorization: Bearer $KEKKAI_KEY"

# Re-apply current state (or send {"sites":[...]} to replace all API-managed sites)
curl -s -X POST http://127.0.0.1:9443/v1/apply \
  -H "Authorization: Bearer $KEKKAI_KEY"

# Check live RAM/CPU assumption review
curl -s http://127.0.0.1:9443/v1/system \
  -H "Authorization: Bearer $KEKKAI_KEY"

# Delete a site
curl -s -X DELETE http://127.0.0.1:9443/v1/sites/app1 \
  -H "Authorization: Bearer $KEKKAI_KEY"
```

If using a Unix socket (`listen: "unix:///run/kekkai/kekkai.sock"`):

```bash
curl --unix-socket /run/kekkai/kekkai.sock http://localhost/v1/sites \
  -H "Authorization: Bearer $KEKKAI_KEY"
```
