# Code map

`backend/` is one Go module (`github.com/hikiuzrx/saga`). Run Go commands from `backend/`; Make targets from the repository root.

## Folders

```text
backend/
├── cmd/
│   ├── node/                 hospital backend: config, DB, NATS setup, relay, peer consumers, HTTP server
│   ├── pd/                   metadata service (stub: /healthz, data-dir check)
│   └── mtlssim/              dev-only simulation of nodes calling each other over mTLS
├── api/                      openapi.yaml (the HTTP contract) + oapi-codegen config
├── internal/
│   ├── node/
│   │   ├── api/              HTTP handlers per module; api/gen generated from openapi.yaml
│   │   ├── domain/           hospital model and rules; declares the interfaces it needs
│   │   ├── store/            implements domain interfaces on Postgres through sqlc
│   │   ├── outbox/           event envelope, type registry, Emitter, Relay, publishers
│   │   ├── inbox/            Process: idempotent apply in one transaction
│   │   ├── natsio/           JetStream setup, NATS publisher, peer consumers, dead letters, status
│   │   ├── seed/             demo data (SAGA_DEMO=1)
│   │   ├── cluster/          watches PD, caches membership, reconciler (peers, consumers, links, NATS users)
│   │   ├── grpc/             live reads between nodes (planned; package comment only)
│   │   └── workflow/         workflow runs and sagas (planned)
│   ├── pd/{raftnode,transport,fsm,api,server}/   Raft metadata service: membership, leases, revocation, admin, Watch
│   ├── backup/           backup agent: queue, age encryption, placement, storage, backup/v1, re-replication, restore planning
│   ├── platform/
│   │   ├── config/           env config for node, pd and backup
│   │   ├── log/              slog JSON logger
│   │   ├── mtls/             TLS 1.3 server/client configs, revocation hook, peer identity, hot reload
│   │   ├── hlc/              hybrid logical clock
│   │   └── ids/              id helpers (points to pkg/uuid)
│   └── database/{queries,sqlc}/   SQL input and generated code
├── pkg/{env,uuid,json}/      small public utilities
├── db/migrations/            goose migrations (also sqlc's schema)
├── proto/, gen/              protobuf (node/v1, pd/v1: Ping only) and generated code
├── events/v1/                event JSON schemas (envelope.schema.json)
├── test/integration/         against a dedicated saga_test database
├── test/chaos/               mesh tests against the running stack (-tags chaos)
└── docker/                   Dockerfiles: node, pd, migrate
```

## Dependency rules (checked by `make check-arch`)

| From → To | Allowed |
|---|---|
| `internal/node/*` → `internal/platform`, `pkg` | Yes |
| `internal/node` ↔ `internal/pd` | No |
| `internal/platform`, `pkg` → `internal/node`, `internal/pd` | No |
| `domain` → `net/http`, gRPC, pgx, sqlc, NATS | No: declare an interface, `store` implements it |
| `api`, `grpc` → `domain` | Yes |
| `api`, `grpc` → `store`, sqlc | No |
| `fmt.Print*`, `log.Print*` outside `cmd/` and tests | No: use `platform/log` |

Generated code (`gen/`, `internal/database/sqlc/`, `internal/node/api/gen/`) is never edited; `make gen-check` fails if it is stale.

## Writes

A write is **one transaction**: business rows + an `audit_events` row + (when another hospital must know) an `outbox` row through `domain.Emitter`. Handlers decode, call `domain`, map the result; no SQL and no rules in handlers.

## Migrations

| # | Contents |
|---|---|
| 00001 | Platform: `peers`, `node_settings`, `outbox`, `inbox`, `audit_events` |
| 00002 | Identity: departments, roles, staff, credentials, second factors, sessions, invites, preferences |
| 00003 | Patients, patient columns |
| 00004 | Records: versions, events, comments, vitals, medications, files, shares, access requests |
| 00005 | Resources, loans |
| 00006 | Workflows, runs, responses |
| 00007 | Notifications |
| 00008 | Assistant threads and messages |
| 00009–00011 | Record indexes, notifications by staff, trigram search indexes |
| 00012 | **No replicas**: drop `last_synced_at`, `sync_state`, business `hlc`, `home_peer_id`, `is_coordinator`, `sync_interval_sec`; add `origin_peer_id`; local `version` |
| 00013 | `pg_notify('outbox')` trigger; outbox ordering, retention and `hlc` indexes |
| 00014 | `dead_letters` (poison messages from peers) |

## Tests

| Command | Scope |
|---|---|
| `make test` | `go vet` + unit tests |
| `go test -tags integration ./test/integration` | Identity, patients, resources, search/analytics, peers, outbox/relay/inbox on `saga_test` (dropped and recreated per run; the dev DB is refused) |
| `make test-chaos` | Mesh tests against the running stack: permissions, cut links, restarts |
| `go test -race ./internal/platform/mtls/` | Handshake cases with a throwaway PKI |
| `make check` | The one gate: AI environment, architecture, gofmt, Go tests, web typecheck and build |
