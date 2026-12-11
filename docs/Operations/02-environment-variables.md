# Environment variables

Source: `saga-core/.env.example` and `backend/internal/platform/config`. The compose stack sets these per hospital; `.env.example` is for running binaries outside Docker. Secrets come only from the environment, never from code or the web bundle.

## node (`cmd/node`)

| Variable | Example | Meaning |
|---|---|---|
| `NODE_ID` | `node-a` | This node's id; the same in subjects, stream, consumers, JetStream domain and certificates |
| `PEERS` | `node-b=grpc.node-b.saga:9090\|tls://nats.node-b.saga:4232,node-c=…` | The other nodes: `<node>=<grpc host:port>\|<nats url>`, comma-separated. Upserted into `peers` at startup; missing peers marked removed. Replaced by PD later |
| `DATABASE_URL` | `postgres://saga:saga@localhost:5441/saga?sslmode=disable` | Postgres connection |
| `NATS_URL` | `tls://nats.node-a.saga:4231` | Own NATS server; host must match its certificate |
| `TLS_CERT_FILE` | `…/node-a/grpc.chain.crt` | Backend identity: `grpc` certificate + intermediate |
| `TLS_KEY_FILE` | `…/node-a/grpc.key` | Its private key |
| `TLS_ROOT_FILE` | `…/root.crt` | Network trust anchor |
| `HTTP_ADDR` | `:8080` | HTTP listen address |
| `LOG_LEVEL` | `info` | slog level |
| `SAGA_DEMO` | `1` | Demo node: `node seed`, `POST /api/v1/dev/reset`, invite codes returned by the API. **Off in production** |
| `DEV_ENDPOINTS` | `true` | Developer endpoints such as `POST /api/v1/dev/ping`. **False in production** |
| `SESSION_TTL` | `12h` | Sliding session expiry |
| `FILES_DIR` | `./.data/files` | Patient attachments (compose mounts a volume at `/data/files`) |

## pd (`cmd/pd`)

| Variable | Example | Meaning |
|---|---|---|
| `PD_ID` | `pd-a` | PD instance id |
| `PD_DATA_DIR` | `./.data/pd-a` | Reserved for Raft WAL and snapshots (checked writable by `/healthz`) |
| `HTTP_ADDR` | `:7080` | Health endpoint |
| `PD_BOOTSTRAP` | `true` on the first node only | Planned: create a new Raft cluster |

## NATS container

`deploy/nats/entrypoint.sh` reads `NODE_ID` and `PEERS` and generates the server config: TLS 1.3, `verify_and_map`, JetStream domain = node id, full permissions for `grpc.<self>.saga`, consumer-only permissions for each `grpc.<peer>.saga`. Changing `PEERS` needs a NATS restart.
