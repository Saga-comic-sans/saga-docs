# Component wiring

How the pieces of one hospital connect, and how hospitals connect to each other. Sources: `saga-core/docs/architecture.md`, `nats-architecture.md`, `deploy/compose/docker-compose.yml`.

## Inside one hospital

| From | To | Protocol | What |
|---|---|---|---|
| Browser | web (nginx) | HTTP | Static SPA; nginx proxies `/api/` to the node (same origin) |
| web | node | HTTP `/api/v1`, cookie session | All product calls; server-sent events on `/api/v1/events` for live updates |
| node | postgres | SQL (pgx/v5) | Business rows, `audit_events`, `outbox`, `inbox`, `dead_letters` |
| postgres | node relay | `LISTEN/NOTIFY outbox` | Wakes the relay on every outbox insert (trigger `00013`) |
| node relay | local nats | NATS, mTLS | Publishes outbox rows into `OUT_<NODE>` |
| node | pd | HTTP (today), mTLS (planned) | Member list, watched and cached on disk (planned) |
| migrate | postgres | SQL | goose migrations, one-shot at start |
| certs | volume | file copy | One-shot: copies the backend's `grpc` chain, key and root into a volume readable by the non-root node user |

## Between hospitals

| From | To | Protocol | What | State |
|---|---|---|---|---|
| node B consumer `to-node-b` | node A's nats | NATS pull over mTLS | Reads messages addressed to B (or `all`) from A's `OUT_NODE_A` | Built |
| node B | node A | gRPC over mTLS, with deadline | Live read, e.g. `GetPatient` | Planned (protos define only `Ping`) |
| pd B | pd A | Raft over mTLS | Metadata log replication | Planned |
| backup agent B | backup agent A | gRPC streams over mTLS | Encrypted WAL segments | Planned |

Every pair of nodes has one direct link carrying both directions. There is no hub, no leaf node and no NATS cluster.

## A send, end to end

```mermaid
sequenceDiagram
    autonumber
    participant API as node-a API
    participant PGA as node-a postgres
    participant R as node-a relay
    participant SA as node-a nats (OUT_NODE_A)
    participant CB as node-b consumer to-node-b
    participant PGB as node-b postgres

    API->>PGA: BEGIN; business rows + audit row + outbox row (to = node-b); COMMIT
    PGA-->>R: NOTIFY (or 30 s tick)
    R->>SA: publish saga.node-a.to.node-b.<type>, Nats-Msg-Id = event_id
    SA-->>R: stored
    R->>PGA: mark row published
    CB->>SA: fetch (filter saga.node-a.to.node-b.>, saga.node-a.to.all.>)
    SA-->>CB: next messages after the last acked one
    CB->>PGB: BEGIN; inbox(event_id) + store data as own (origin_peer_id = node-a); COMMIT
    CB->>SA: ack
```

If the a–b link is down, the fetch fails and is retried; messages wait in `OUT_NODE_A` (30-day retention). Details: [Back-end 04](../Back-end/04-sync-and-consensus.md).

## A live read (planned)

```mermaid
sequenceDiagram
    participant W as web (node-b)
    participant NB as node-b
    participant NA as node-a
    W->>NB: GET patient held by node-a
    NB->>NA: gRPC GetPatient (mTLS, deadline)
    alt node-a answers
        NA-->>NB: record (if a share or legal basis allows)
        NB-->>W: shown, not stored
    else timeout / unreachable
        NB-->>W: "unavailable on node-a"
    end
```

## Code boundaries

| Layer | Package | Rule |
|---|---|---|
| Binaries | `backend/cmd/node`, `cmd/pd` | Wire config, logger, DB, NATS, servers; no business rules |
| HTTP | `internal/node/api/<module>` | Decode, call `domain`, map result; no SQL |
| Domain | `internal/node/domain` | Rules; declares interfaces (`Tx`, `Emitter`); imports no pgx, NATS, gRPC or `net/http` |
| Store | `internal/node/store` | Implements domain interfaces on Postgres through sqlc |
| Exchange | `internal/node/outbox`, `inbox`, `natsio` | Envelope, relay, idempotent apply, NATS setup and consumers |
| Platform | `internal/platform/{config,log,mtls,hlc,ids}` | Shared kit; imports neither node nor pd |

These rules are enforced by `make check-arch`. See [Back-end 01 Code map](../Back-end/01-code-map.md).
