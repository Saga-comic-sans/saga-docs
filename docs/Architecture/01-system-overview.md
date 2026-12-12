# System overview

How SAGA is built, in one page. Full detail, every layer and every diagram: [10 Distributed system design](10-distributed-system-design.md). Source of truth: [`saga-core/docs/architecture.md`](https://github.com/Saga-comic-sans/saga-core/blob/master/docs/architecture.md). Where this page and the code disagree, the code wins.

## In one sentence

Every hospital runs its own complete stack and keeps working fully offline; hospitals talk **directly** to each other over mutual TLS, with **live reads** (shown, never stored) and **targeted sends** (queued until the receiver is online, then stored by the receiver as its own data). No node stores another node's records, and no central server sits on the data path.

## Goals

| Goal | Meaning |
|---|---|
| Local-first hospitals | A hospital never stops because of the network, another hospital or the metadata service |
| Safe data exchange | No lost sends and no double effects |
| No single point of failure for care | No central node on the data path; the metadata service (PD) can fail without stopping care |
| Auditable | Every read and change, and every cross-hospital access, can be traced |
| Secure by default | Private CA and mutual TLS on every inter-hospital link |

## Core rules

1. **No cross-hospital consensus for patient data.** Majority agreement (Raft) is used only for network metadata in PD.
2. **Nodes never store other nodes' records.** No replicas, no version checks between nodes, no `last_synced_at` ([ADR-005](https://github.com/Saga-comic-sans/saga-core/blob/master/docs/adr/005-no-replicas-targeted-sends.md), decision D-27).
3. Data crosses nodes in exactly two ways:
   - **Request** (gRPC over mTLS): a live read. Shown to the user, not stored. If the peer is unreachable, the data is shown as **unavailable**.
   - **Send** (NATS JetStream): targeted and queued until the receiver is online. The receiver stores the data **as its own**, with `origin_peer_id` = sender.
4. **One node id everywhere:** `node-a`, `node-b`, `node-c` (`NODE_ID`), the same in config, database, NATS subjects and certificates.
5. **UUIDv7 ids**, generated anywhere without coordination.
6. **Outbox and inbox for every send**: written in the business transaction, delivered once.
7. **The app never blocks on a peer or on PD.**

## One hospital and its links

```mermaid
flowchart LR
    subgraph HOSP["hospital (node-a) - local network"]
        WEB["web<br/>Vite + React"] -->|"HTTP /api/v1"| NODE["node<br/>Go: API, relay, consumers"]
        NODE -->|SQL| PG[("postgres 16<br/>source of truth")]
        MIG["migrate<br/>goose, one-shot"] -->|schema| PG
        NODE -->|publish / consume| NATS["nats<br/>standalone, JetStream domain node-a"]
        NODE -.->|"Watch, cached member list"| PD["pd<br/>metadata, Raft"]
        PG -->|"WAL archive"| BK["backup agent<br/>age + signatures"]
    end
    subgraph PEERS["other hospitals"]
        PNATS["node-b, node-c nats"]
        PNODE["node-b, node-c backends"]
        PPD["pd b, pd c"]
    end
    NODE <-->|"consumers on peers' OUT_ streams, mTLS"| PNATS
    NODE <-->|"gRPC, mTLS"| PNODE
    PD <-->|"Raft, mTLS"| PPD
    BK -->|"backup/v1, mTLS"| PNODE
```

## Components

| Component | Role | State |
|---|---|---|
| **postgres** | PostgreSQL 16, the hospital's source of truth; goose migrations, sqlc queries on pgx/v5 | Built (14 migrations) |
| **node** (Go) | HTTP API for `web`, outbox relay, peer consumers; gRPC server and client for live reads | Built: API for identity, platform, patients, records, resources, notifications, search, analytics, workflows, events, backups, federated learning and outbreak surveillance; PD watcher and reconciler; gRPC over mTLS |
| **web** (Vite + React) | The hospital's single-page app, served as static files behind nginx | Built; workflows, network map and assistant still on in-browser mock data |
| **nats** | One standalone NATS server with JetStream per node, own domain; stream `OUT_<NODE>` | Built: direct mesh over mTLS |
| **pd** | Metadata service, one per hospital; Raft cluster of metadata only (members, addresses, CA fingerprints, leases, revocation list, config, backup placement) | Built: etcd Raft, learners and voters, `Watch`, admin API, revocation |
| **PKI** | Multi-layer: offline root, one name-constrained intermediate per node, 30-day SPIFFE service certificates, root-signed admin certificates, age keys for backups | Built: admission with offline signing, hot reload, PD revocation list |
| **backup agent** | Encrypted, signed WAL and base backups on 2 peers chosen by rendezvous hashing, over gRPC `backup/v1` | Built, with `saga-restore` and recovery drills |

## Consistency model (CAP)

- **Inside a hospital: CP.** One Postgres; every read sees the latest committed write.
- **Between hospitals: AP.** A hospital cut off from the others keeps admitting and treating patients; writes stay local and sends are delivered when links return.

AP is safe because nodes never share records: each node writes only its own rows, and a send hands data over to a receiver that stores it as its own. Two nodes never write the same row, so there is nothing to merge. See [07 Consensus and shared file](07-consensus-and-shared-file.md).

## Where to read next

| Topic | Page |
|---|---|
| How the containers and processes connect | [02 Component wiring](02-component-wiring.md) |
| Certificates, mTLS, sessions, audit | [05 Security](05-security.md) |
| Network layers, firewall, WireGuard, PD discovery | [06 Network and connectivity](06-network-and-connectivity.md) |
| Why no replicas; Raft only for metadata | [07 Consensus and shared file](07-consensus-and-shared-file.md) |
| Stack and versions | [08 Hardware and software](08-hardware-and-software.md) |
| What a real deployment needs | [09 Production target](09-production-target.md) |
| Outbox, relay, inbox, NATS | [Back-end 04 Sync](../Back-end/04-sync-and-consensus.md) |
