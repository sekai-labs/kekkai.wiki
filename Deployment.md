# Deployment & Operations

## Hardened systemd Service (Linux Host)

Install `bin/kekkai` and `deploy/kekkai.service`:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin kekkai
sudo install -m 0755 bin/kekkai /usr/local/bin/kekkai
sudo install -d -o kekkai -g kekkai -m 0700 /var/lib/kekkai
sudo install -d -m 0755 /etc/kekkai
sudo cp config.example.yaml /etc/kekkai/config.yaml
sudo cp deploy/kekkai.service /etc/systemd/system/kekkai.service
sudo systemctl daemon-reload
sudo systemctl enable --now kekkai
```

`deploy/kekkai.service` runs as non-root `kekkai:kekkai`, grants only `CAP_NET_BIND_SERVICE`, and enforces `NoNewPrivileges=true`, `ProtectSystem=strict`, `ProtectHome=true`, `PrivateTmp=true`, `ReadOnlyPaths=/etc/kekkai`, `ReadWritePaths=/var/lib/kekkai`, `RuntimeDirectory=kekkai`, and `UMask=0077`.

## Distroless Container (Read-Only Root FS)

```bash
docker build -t kekkai:local .
docker run -d \
  --read-only \
  -p 80:80 -p 443:443 \
  -v kekkai-data:/var/lib/kekkai \
  -v ./config.yaml:/etc/kekkai/config.yaml:ro \
  kekkai:local
```

## Live Resource & Assumption Review (`GET /v1/system`)

With `health.enabled: true` (default), kekkai samples cgroup v2/v1 CPU & memory limits (falling back to `/proc/stat` & `/proc/meminfo`), process RSS, Go heap/GC stats, goroutines, and active traffic keys:

```bash
curl -s http://127.0.0.1:9443/v1/system \
  -H "Authorization: Bearer $KEKKAI_KEY"
```

The response reports `status` (`"healthy"`, `"degraded"`, or `"overloaded"`), live ratios, adaptive `scale`, and any `warnings` when configured assumptions (`max_sites`, `max_keys`, memory/CPU thresholds) are approached.

## Audit Log

Every Control API auth failure, policy rejection, and config reload writes a JSON line to `audit_log` (default `<data_dir>/audit.jsonl`) with `timestamp`, `key_name`, `action`, `site_id`, `config_hash`, and `result`. Raw key material is never logged.
