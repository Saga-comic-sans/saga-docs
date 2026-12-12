# Local development

Source: `saga-core/README.md`, `Makefile`, `deploy/compose/docker-compose.yml`. Run Make targets from the `saga-core` root.

## Prerequisites

- Docker with Compose v2. The stack is 19 containers: give the VM at least 4 CPUs / 8 GB (e.g. `colima start --cpu 4 --memory 8`).
- Go 1.27+.
- Node.js 22+ and pnpm, only to work on `web/` outside Docker.
- `openssl` and `make`.

sqlc and buf run from pinned Docker images; goose is built into the migrate image.

## Quickstart

```sh
make certs    # dev-only PKI: root, node-a/b/c intermediates, service certs → deploy/pki/out/
make gen      # sqlc + buf code generation
make up       # build and start hospitals a, b, c; waits until healthy
make status   # each node's /healthz
```

Open http://localhost:3001, :3002 and :3003 (one console per hospital). With `SAGA_DEMO=1`, `make seed H=a` resets hospital a to the demo data.

## Ports (host)

| Service | a | b | c |
|---|---:|---:|---:|
| web | 3001 | 3002 | 3003 |
| node HTTP | 8081 | 8082 | 8083 |
| pd HTTP | 7081 | 7082 | 7083 |
| pd admin (HTTPS) | 7441 | 7442 | 7443 |
| backup agent HTTP | 9181 | 9182 | 9183 |
| postgres | 5441 | 5442 | 5443 |
| nats client (mTLS) | 4231 | 4232 | 4233 |
| nats monitoring | 8231 | 8232 | 8233 |

Postgres dev credentials: `saga` / `saga`, database `saga`. NATS client ports need TLS 1.3 and a client certificate from the dev PKI.

## Networks

- `saga-hospital-a|b|c`: one private network per hospital, all its services.
- `saga-wan-ab`, `saga-wan-ac`, `saga-wan-bc`: one per pair, playing the WAN links. Each node's `nats` and `node` join their pairs with aliases `nats.<node>.saga` and `grpc.<node>.saga`, the names on the certificates.

## Make targets

| Target | Does |
|---|---|
| `make gen` | sqlc (`internal/database/sqlc`) + protobuf (`backend/gen`) |
| `make gen-openapi`, `make gen-openapi-ts` | Go models and `web/src/shared/api/schema.gen.ts` from the OpenAPI spec |
| `make certs` | Dev PKI for every node in `NODES` (default `node-a node-b node-c`) |
| `make certs-node NODE=node-d` | Admit one more node and issue its certs |
| `make certs-renew` / `certs-list` / `certs-clean` | Reissue service certs / show expiries / delete `deploy/pki/out` |
| `make build` | `go build ./...` + all Docker images |
| `make up` / `make down` | Start (wait for healthy) / stop, keeping volumes |
| `make clean` | Stop and **delete all volumes** |
| `make logs [S=node-a]` | Follow logs |
| `make status` | `curl` each node's `/healthz` |
| `make migrate-new NAME=create_x` | New goose migration |
| `make new-feature NAME=patients` | Scaffold a web feature |
| `make hooks` | Enable git hooks for this clone |
| `make check` | The quality gate ([04](04-testing-and-ci.md)) |
| `make recover NODE=node-b` | Recover a destroyed node after revoke + re-admit ([05](05-backup-restore-troubleshooting.md)) |
| `make drill-restore NODE=node-b` | Destroy, re-admit, recover and verify a node (dev only) |
| `make drill-decommission NODE=… NEW_OWNER=node-a` | Decommission drill |
| `make drill-pd-quorum SURVIVOR=node-a` | Lose two PD voters and recover from the third (dev only) |

## Outage drills

| Command | Effect |
|---|---|
| `make partition H=a` | Disconnect node a's `nats` and `node` from all its pair networks (hospital a isolated) |
| `make heal H=a` | Reconnect them with their aliases |
| `make cut A=a B=b` | Cut the a–b link only |
| `make link A=a B=b` | Restore it |
| `make test-chaos` | Mesh tests against the running stack (permissions, cut links, restarts) |

Demo flow: send `POST /api/v1/dev/ping` from a to b (admins, `DEV_ENDPOINTS=true`), `make cut A=a B=b`, ping again, check `/healthz` on a (pending message for b), `make link A=a B=b`, and watch it arrive once.

## Working on code directly

- Go: `cd backend && go build ./... && go test ./...`. Outside Docker, map `nats.node-a.saga` etc. to `127.0.0.1` in `/etc/hosts` and use `.env.example` ([02](02-environment-variables.md)).
- Web: `cd web && pnpm install && pnpm dev` (port 3000).
