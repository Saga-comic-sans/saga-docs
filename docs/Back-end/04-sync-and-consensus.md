# Sync and consensus

The machinery behind a send: outbox → relay → NATS → peer consumer → inbox. There are no replicas to sync; "sync" here means delivering sends exactly once in effect. Sources: `saga-core/docs/nats-architecture.md`, `events.md`, `implementation-status.md`. Why there is no consensus on patient data: [Architecture 07](../Architecture/07-consensus-and-shared-file.md).

## Pipeline

| Step | Component | Behaviour | State |
|---|---|---|---|
| 1. Write | `domain.Emitter` (`store.Events`) | Business rows + `outbox` row in one transaction; `to_peer_ids` names targets, `NULL` = all | Built |
| 2. Wake | Trigger `00013` | `pg_notify('outbox', '')` per statement | Built |
| 3. Relay | `outbox.Relay` | Session advisory lock (one relay per DB); `LISTEN outbox` + 30 s tick + drain at start; ≤ 500 rows per tx, `FOR UPDATE SKIP LOCKED`, ordered by `(created_at, event_id)`; first failure stops the batch; capped exponential backoff (max 30 s); marks rows published after the server confirms | Built |
| 4. Publish | `natsio.Publisher` | `jetstream.Publish` to the **local** server, `Nats-Msg-Id` = message id | Built |
| 5. Store | Stream `OUT_<NODE>` | Subjects `saga.<node>.>`, file storage, limits retention, MaxAge 30 days, duplicate window 2 min | Built |
| 6. Consume | `natsio.PeerConsumer` per peer | Fetches batches from durable pull consumer `to-<self>` on the **peer's** server; filters `saga.<peer>.to.<self>.>` and `saga.<peer>.to.all.>`; explicit ack; ack wait 30 s | Built |
| 7. Check | Consumer | Decodes envelope; origin = that peer; target = self or `all`; known type | Built |
| 8. Apply | `inbox.Process` | Merges HLC (refuses > 1 min ahead); one tx: insert `inbox(event_id)` + handler; duplicate → skip | Built |
| 9. Ack | Consumer | Double ack, only after commit | Built |

The **sender creates the consumers**: its own stream at startup, and one `to-<peer>` consumer per approved PD member, created and deleted by its reconciler (`internal/node/cluster`). Peers therefore never need create permissions, and each receiver's position is stored on the sender's server, so it resumes exactly where it stopped after any outage.

## Names

| Item | Format | Example |
|---|---|---|
| Node id | `NODE_ID` | `node-a` |
| JetStream domain | node id | `node-a` |
| Stream | `OUT_` + upper-case id, `-` → `_` | `OUT_NODE_A` |
| Subject | `saga.<from>.to.<to>.<type>` | `saga.node-a.to.node-b.ping` |
| Consumer | `to-<receiver>` on the sender's stream | `to-node-b` |

## Permissions (`verify_and_map`)

Each NATS server requires TLS 1.3 and a client certificate; the client's DNS SAN is its NATS user.

| User | Permissions |
|---|---|
| `grpc.<self>.saga` (own backend) | Full, on its own server |
| `grpc.<peer>.saga` (each peer's backend) | Publish only `$JS.API.CONSUMER.INFO.OUT_<SELF>.to-<peer>`, `$JS.API.CONSUMER.MSG.NEXT.OUT_<SELF>.to-<peer>`, `$JS.ACK.OUT_<SELF>.to-<peer>.>`; subscribe `_INBOX.>` |

A peer cannot publish to `saga.>`, read another peer's consumer or create consumers. The node backend writes these users from its PD snapshot into a file the NATS container includes; NATS reloads within about 2 s when it changes, disconnecting removed users ([ADR-006](https://github.com/Saga-comic-sans/saga-core/blob/master/docs/adr/006-nats-permissions-follow-pd.md)).

## Poison messages

- **Transient** error (database, network): `Nak` with a short delay, retried without limit.
- **Permanent** error (invalid envelope, wrong origin or target, unknown type, unknown origin, clock drift): retried 5 times; on the 5th delivery it is written to `dead_letters` (`origin_node`, `subject`, `stream_seq`, `deliveries`, `reason`, `data`) and terminated. Later messages keep flowing.

## Hybrid logical clock

`internal/platform/hlc`: 48 bits Unix ms + 16 bits logical counter, packed in a `bigint`. `Now` is monotonic even if the wall clock goes back; `Update(remote)` merges a received clock and refuses one more than 1 minute ahead (`hlc.ErrDrift`). Seeded at startup from `max(hlc)` of `outbox` and `inbox`.

Order is emit time, not commit time: of two concurrent transactions, the one stamped earlier may commit after the relay has published the later one. Receivers must not rely on strict order across aggregates.

## Failure scenarios

| Scenario | Outcome |
|---|---|
| Receiver offline | Messages wait in each sender's `OUT_` stream; consumers resume from stored positions |
| One pair link cut | Others unaffected; sends between the pair wait |
| Partial partition (a↔b, not c) | a's sends to c wait; nothing forwarded through b |
| PD without quorum | Sends continue on the cached member list |
| Relay crash after publish, before mark | Re-published; `Nats-Msg-Id` dedup within 2 min, inbox beyond |
| Consumer crash before ack | Redelivered; inbox makes the retry a no-op if the first attempt committed |
| Receiver offline > 30 days | Sends expire from the sender's stream; alert at 80 % of `STREAM_MAX_AGE`, expired sends recorded in `outbox_expired` for the sender |

These are exercised by `backend/test/chaos` against the running stack (`make partition`, `heal`, `cut`, `link`, restarts).

## Health and retention

`GET /healthz` reports DB and NATS status, the `OUT_` stream, every peer (reachable, pending messages), `outbox.unpublished` and `outbox.oldest_age_seconds`. `DeletePublishedOutboxOlderThan` and `DeleteInboxOlderThan` prune in bounded batches; no job runs them yet.

## Consensus (PD only)

Raft (`go.etcd.io/raft/v3`) across PD instances, metadata only: members, addresses, profiles, CA fingerprints, leases, revocation list, ownership transfers, backup placement reports. 3 or 5 voters, others learners; PreVote and CheckQuorum; WAL and snapshots on a volume. A minority PD serves stale reads and rejects writes; nodes keep working on their cached view. Details: [Architecture 06](../Architecture/06-network-and-connectivity.md#discovery-pd).

## Alternatives considered

| Option | Central point on data path | Offline publish | Verdict |
|---|---|---|---|
| **Direct links, standalone NATS per node** | No | Yes, to own server | **Chosen** |
| Hub cluster + leaf per node | Yes (hub) | Yes, to own leaf | Alternative if > 5–6 nodes or no inbound ports |
| Relay to a central server | Yes | No | Rejected |
| Kafka | Yes, or a cluster per node | No | Rejected: too heavy per hospital |
| Postgres logical replication / CDC | No | WAL held in slots | Rejected: fills disks, copies tables (contradicts no replicas) |
| Raft/Paxos across nodes for data | No | No, in a minority | Rejected: breaks offline writes |

## Open items

2. Whether one target's failing publish may block the others (order is global today).
3. `inbox.origin_peer` keeps its old name; business tables use `origin_peer_id`.
4. Retention job not scheduled.
