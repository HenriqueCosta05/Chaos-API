<h1 align="center">ChaosAPI</h1>
<h3 align="center">A reverse proxy that injects controlled HTTP failures, to test how services cope</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

Point your client at ChaosAPI instead of the real service and it adds latency, errors, timeouts, disconnects, truncated or corrupted responses according to policies in a YAML file or set through a REST API. It is a single Go binary and needs no Kubernetes or sidecar.

**Status:** MVP, still being completed. See [docs/TODO.md](docs/TODO.md) and [Known limitations](#known-limitations).

## How it works

![Request path: client, proxy, policy engine, upstream, with the admin API setting policies and metrics on a separate port](.github/assets/proxy-pipeline.svg)

The policy engine applies the first matching policy.

## Fault policies

| Policy | What it does | Parameters |
|---|---|---|
| `latency` | Adds fixed or random delay | `fixed_ms`, `min_ms`, `max_ms` |
| `error` | Returns a status without calling the upstream | `status_code`, `body`, `headers` |
| `timeout` | Cancels the upstream request after N ms | `timeout_ms` |
| `disconnect` | Closes the TCP connection with a reset | none |
| `truncate` | Cuts the response body after N bytes | `max_bytes` |
| `corrupt` | Corrupts random bytes in the response | `probability`, `byte_range` |

Selectors (combined with AND): path regex, header (exact or regex), query parameter, method and probability.

On WebSocket upgrades the connection is passed through. `latency`, `error`, `timeout` and `disconnect` act on the handshake; individual frames are not touched ([ADR-005](docs/adr/005-defer-websocket-frame-chaos.md)).

## Quick start

```bash
git clone https://github.com/HenriqueCosta05/Chaos-API
cd Chaos-API

./scripts/bootstrap/bootstrap.sh --run          # Linux, macOS
.\scripts\bootstrap\bootstrap.ps1 -Run           # Windows
```

The script prepares a local config, runs the tests, builds and starts the proxy. To write the config yourself (see [`chaosapi.yaml.example`](application/configs/examples/chaosapi.yaml.example)):

```yaml
server:
  port: 8080
  read_timeout: 30s
  write_timeout: 30s

upstream:
  url: "https://api.payment-gateway.com"
  timeout: 10s
  tls_skip_verify: false

policies:
  - name: "payment-latency"
    selector:
      path_regex: "^/api/v1/payments"
      probability: 100
    latency:
      min_ms: 500
      max_ms: 2000

  - name: "notification-errors"
    selector:
      path_regex: "^/api/v1/notifications"
      probability: 10
    error:
      status_code: 503
      body: '{"error": "service unavailable"}'

metrics:
  enabled: true
  port: 9090

logging:
  level: info
  format: json
```

Run it, or only validate the config (useful in CI):

```bash
./application/bin/chaosapi -config application/configs/chaosapi.yaml
./application/bin/chaosapi -config application/configs/chaosapi.yaml -validate-config
```

| Exit code | Meaning |
|---|---|
| `0` | Success |
| `1` | Unclassified error |
| `2` | Invalid config |
| `3` | Invalid upstream URL |
| `4` | Proxy failed to start |
| `5` | Could not bind the server port |

## Admin API (port 8080, same as the proxy)

| Method | Path | Description |
|---|---|---|
| `GET` | `/healthz`, `/readyz` | Liveness and readiness |
| `GET`, `POST` | `/admin/policies` | List or create policies |
| `GET`, `PUT`, `DELETE` | `/admin/policies/{id}` | Read, update or delete one |
| `POST` | `/admin/reload` | Re-apply the in-memory policies to the engine |

`POST /admin/reload` does not read the file again. `SIGHUP` does, and it replaces the engine and admin state with what is on disk, so changes made through the API are lost on the next `SIGHUP` or restart.

```json
{
  "name": "api-timeout",
  "selector": { "path_regex": "^/api/.*", "methods": ["POST", "PUT"], "probability": 50 },
  "timeout": { "timeout_ms": 100 }
}
```

## Metrics

Served on the metrics port (`9090`): `chaosapi_request_duration_seconds`, `chaosapi_policy_matches_total`, `chaosapi_upstream_requests_total`, `chaosapi_config_reloads_total`, plus `chaosapi_requests_total` and `chaosapi_proxy_overhead_seconds`, which are declared but not yet measured.

## Configuration

Sections: `server`, `upstream`, `policies`, `metrics`, `logging`, `admin_api` (optional `api_key`). Environment overrides include `CHAOSAPI_SERVER_PORT`, `CHAOSAPI_UPSTREAM_URL`, `CHAOSAPI_LOG_LEVEL`, `CHAOSAPI_METRICS_ENABLED` and `CHAOSAPI_ADMIN_API_KEY`.

## Known limitations

- `jitter`, `admin_api.mtls`, `admin_api.port` and `hot_reload.signal` are accepted in the config but have no effect. The reload signal is always `SIGHUP`.

## Docker

```bash
docker build -f deployment/Dockerfile -t chaosapi .
docker run -p 8080:8080 -p 9090:9090 \
  -v $(pwd)/application/configs/chaosapi.yaml:/etc/chaosapi/chaosapi.yaml:ro chaosapi
docker compose -f deployment/docker-compose.yml up   # includes Prometheus and Grafana
```

## Development

Go 1.26 or newer (see `application/go.mod`). `golangci-lint`, `air` and GNU Make are optional.

```bash
cd application
go test ./...
go test -race ./...
go build -o ./bin/chaosapi ./cmd/chaosapi
```

`scripts/publish/publish.sh` builds a distributable binary with a checksum.

```
application/
  cmd/chaosapi/   entry point
  internal/       config, policy, proxy, admin, metrics, logging, health
  pkg/models/     shared types
  configs/        config example
deployment/       Dockerfile, docker-compose, Prometheus
docs/             PRD, conventions, design, TODO, changelog, ADRs
scripts/          bootstrap and publish
```

## Contributing

Read [docs/CONVENTIONS.md](docs/CONVENTIONS.md), open an issue before large changes, keep pull requests small with tests and docs, and make sure `go test ./...` passes.

## License

Intended to be MIT, but the repository has no `LICENSE` file yet.

## More

[PRD](docs/PRD.md) · [Conventions](docs/CONVENTIONS.md) · [Design](docs/DESIGN.md) · [Changelog](CHANGELOG.md)
