# Requests and exchanges

How data crosses from one hospital to another. Sources: `saga-core/docs/nats-architecture.md`, `events.md`, `api.md`, ADR-005.

## Two kinds of exchange

| | Request (live read) | Send (targeted, queued) |
|---|---|---|
| Transport | gRPC over mTLS, directly to the peer | NATS JetStream, through the sender's own NATS server |
| Peer down | Fails; data shown as **unavailable** | Waits in the sender's stream until the receiver is back |
| Result | Shown, **not stored** | Stored by the receiver **as its own**, `origin_peer_id` = sender |
| Example | Viewing a patient held by node-b | node-a sends a transfer request to node-b |
| State | Planned (`Ping` proto only) | Built (mesh, relay, consumers); only `ping` has a receiving handler |

A node never caches a request's result. After a send, the receiver owns what it stored and may edit it; its edits stay local, and later changes on the sender travel only through another send.

Changes on another node never use a blocking call: they go through a send (and, for multi-step use cases, a workflow run).

## Event envelope

Schema: `backend/events/v1/envelope.schema.json`; Go type `outbox.Event`; JSON snake_case.

| Field | Meaning |
|---|---|
| `event_id` | UUIDv7 made by the origin; deduplication key |
| `origin` | Sender's node id (`node-a`); not stored in `outbox` (every row there is this node's) |
| `to` | `["node-b"]`, or `"all"` (`outbox.to_peer_ids` NULL) |
| `type` | Registered type (`ping` today) |
| `aggregate`, `aggregate_id` | What the event is about; `aggregate_id` defaults to `event_id` |
| `hlc` | Hybrid logical clock (48 bits ms + 16 bits counter); above 2^53, so not exact as a JavaScript number |
| `schema_version` | Version of `data` for this type |
| `occurred_at` | When written (UTC) |
| `data` | Type-specific object |

Aggregate versions are local (ADR-005) and are not part of the envelope.

## Subjects and message ids

- One message per target: `saga.<origin>.to.<target>.<type>` (e.g. `saga.node-a.to.node-b.share.granted`).
- Broadcast: one message on `saga.<origin>.to.all.<type>`.
- Message id = `event_id`; with several targets, `<event_id>:<target>`, so each copy is deduplicated on its own.

## Event types

| Type | When | Receivers | Handler |
|---|---|---|---|
| `ping` | `POST /dev/ping` | One peer | Built |
| `share.granted`, `share.revoked` | Record shared / revoked | That peer | Planned |
| `record.version_committed` | New version of a shared record | Peers with an active share | Planned |
| `access.requested`, `access.answered` | ⌘K request access | Holder / requester | Planned |
| `resource.shared_changed` | Resource shared or unshared | All | Planned |
| `peer.capacity_changed` | Shared resources change | All | Planned |
| `workflow.published` | Workflow published or archived | All, or its targets | Planned |
| `run.created` | Workflow launched | Targets | Planned |
| `run.responded` | Target accepts or declines | Requester | Planned |
| `run.fulfilled`, `run.escalated` | Run closed or escalated | Targets / escalation target | Planned |

Until a type has a handler, receivers dead-letter it as unknown. Some older writers (`share.*`, `access.requested`, resources) still insert outbox rows directly, target every peer and use unregistered types; they must move to `domain.Emitter` before their events are relayed in earnest.

## Adding a type

1. Register it in `outbox.DefaultRegistry` with schema version 1 (bump on incompatible `data` changes, keep reading the old one).
2. Add a schema for its `data` under `backend/events/v1/`.
3. Emit it from the domain service inside the business transaction:

```go
err := s.txr.InTx(ctx, func(ctx context.Context, tx domain.Tx) error {
    // business write and audit row, using tx...
    _, err := s.events.Emit(ctx, tx, domain.PeerEvent{
        Type: "ping", Aggregate: "node", To: []string{"node-b"},
        Data: map[string]string{"message": "ping"},
    })
    return err
})
```

4. On the receiving side, register a handler; the consumer applies it through `inbox.Process`.

`Emit` refuses unregistered types and unknown, inactive or self targets (422 `validation` through the API), and fills `event_id`, `origin`, `hlc`, `schema_version`, `occurred_at`.

## Mapping to the product

Every product exchange is a **workflow run** (D-12) or a **share** (D-16); both become sends. Live views of another hospital's data (capacity, a patient's record under a share) become gRPC reads once built. Until then, peer display profiles are demo data flagged `profile_is_demo`.
