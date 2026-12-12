# Environment variables

Source: `saga-core/.env.example` and `backend/internal/platform/config`. The compose stack sets these per hospital; `.env.example` is for running binaries outside Docker. Secrets come only from the environment, never from code or the web bundle.

## node (`cmd/node`)

| Variable | Example | Meaning |
|---|---|---|
| `NODE_ID` | `node-a` | This node's id; the same in subjects, stream, consumers, JetStream domain and certificates |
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

## node: membership

| Variable | Example | Meaning |
|---|---|---|
| `PD_ADDR` | `pd.node-a.saga:7000` | Local PD (default `pd.<node>.saga:7000`) |
| `CLUSTER_CACHE` | `/var/lib/saga/cluster/members.json` | On-disk membership cache |
| `NATS_USERS_FILE` | `/nats-users/users.conf` | Where the backend writes NATS peer users |
| `RECONCILE_INTERVAL` | `15s` | Periodic reconcile |
| `STREAM_MAX_AGE` | `720h` | `OUT_` stream retention |
| `RETENTION_CHECK_INTERVAL` | `1m` | Retention alert / expired-send check |
| `PEERS` + `PEERS_STATIC=true` | | Static membership, dev and tests only |

## pd (`cmd/pd`)

| Variable | Example | Meaning |
|---|---|---|
| `PD_ID` | `node-a` | Node id |
| `PD_DATA_DIR` | `/data` | Raft WAL and snapshots |
| `PD_ADDR` / `PD_ADVERTISE_ADDR` | `:7000` / `pd.node-a.saga:7000` | gRPC listen / address other PDs dial |
| `HTTP_ADDR` | `:7080` | `/healthz`, `/status`, `/members`, `/backups` |
| `PD_ADMIN_ADDR` | `:7443` | Admin HTTPS (admin certificate) |
| `PD_BOOTSTRAP` | `true` on the first node only | Create a new cluster |
| `PD_SEEDS` / `PD_SEEDS_FILE` | `pd.node-a.saga:7000` / `seeds.json` | Where to join |
| `PD_JOIN_TIMEOUT` | `2m` | Give up joining |
| `PD_LEASE_INTERVAL` / `PD_LEASE_TTL` | `10s` / `30s` | Lease renewal / expiry |
| `PD_NODE_GRPC_ADDR`, `PD_NODE_NATS_URL`, `PD_BACKUP_ADDR` | | Addresses recorded in the member record |
| `PD_PROFILE_NAME`, `_CITY`, `_LAT`, `_LNG` | | Profile recorded at join |
| `TLS_CERT_FILE`, `TLS_KEY_FILE`, `TLS_ROOT_FILE` | `pd` certificate | PD identity |

## backup (`cmd/backup`)

| Variable | Example | Meaning |
|---|---|---|
| `NODE_ID` | `node-a` | Owner |
| `BACKUP_DIR` | `/var/lib/saga/backups` | Queue and peers' backups (also set in the Postgres container for `saga-backup push`) |
| `DATABASE_URL` | Postgres URL | Base backups (`pg_basebackup`) |
| `AGE_RECIPIENT_FILE` | `/keys/backup.pub` | Age **public** key |
| `TLS_*` | `backup` certificate | Agent identity |
| `BACKUP_RF`, `BACKUP_WRITE_QUORUM`, `BACKUP_KEEP_BASE`, `BACKUP_DOWN_GRACE`, `BACKUP_DIVERSE` | `2`, `1`, `3`, `24h`, `true` | Used until PD config (`backup.*`) exists |
| `BACKUP_QUOTA_BYTES` | `0` (none) | Per-owner quota for stored peers' backups |
| `BASE_BACKUP_EVERY` | `24h` | Base backup schedule |

## NATS container

`deploy/nats/entrypoint.sh` writes the server config (TLS 1.3, `verify_and_map`, JetStream domain = node id) and includes `users.conf`, written by the node backend from PD. It reloads NATS when that file changes. With `PEERS` set (dev/tests) it writes static users instead.
