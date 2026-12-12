# Distributed system design

The complete design of the SAGA network in one page: every layer from the offline root key to a patient record arriving in another hospital, how the network survives failures, and how a destroyed hospital comes back. Companion pages: [VPS deployment](../Operations/06-vps-deployment.md), [Chaos testing](../Operations/07-chaos-testing.md). Code: [`saga-core`](https://github.com/Saga-comic-sans/saga-core).

## Live deployment

| Hospital | Node | City | PD role | Console |
|---|---|---|---|---|
| CHU Mustapha | `node-a` | Algiers | voter | <https://node-a.189-105-62-56.sslip.io> |
| CHU Oran | `node-b` | Oran | voter | <https://node-b.189-105-62-56.sslip.io> |
| CHU Constantine | `node-c` | Constantine | voter | <https://node-c.189-105-62-56.sslip.io> |
| CHU Tlemcen | `node-d` | Tlemcen | learner (joined live) | <https://node-d.189-105-62-56.sslip.io> |

Each console is a full, independent hospital stack running in its own isolated container. Setup and operations: [VPS deployment](../Operations/06-vps-deployment.md).

## Contents

1. [Design principles](#1-design-principles)
2. [The network at a glance](#2-the-network-at-a-glance)
3. [Inside one hospital](#3-inside-one-hospital)
4. [Multi-layer public key infrastructure](#4-multi-layer-public-key-infrastructure)
5. [No loose certificates: custody in JetStream KV and Object Store](#5-no-loose-certificates-custody-in-jetstream-kv-and-object-store)
6. [mTLS on every link](#6-mtls-on-every-link)
7. [PD: Raft for network metadata](#7-pd-raft-for-network-metadata)
8. [gRPC services](#8-grpc-services)
9. [JetStream messaging: outbox, relay, consumers, inbox](#9-jetstream-messaging-outbox-relay-consumers-inbox)
10. [Offline-first design and sync](#10-offline-first-design-and-sync)
11. [Backups: encrypted, signed, replicated](#11-backups-encrypted-signed-replicated)
12. [Recovery](#12-recovery)
13. [Failure matrix](#13-failure-matrix)
14. [Chaos testing](#14-chaos-testing)

---

## 1. Design principles

| # | Principle | Consequence |
|---|---|---|
| 1 | **Local-first hospitals** | A hospital admits, treats and records patients with no network at all. Nothing on the care path waits for another hospital, PD or the internet |
| 2 | **No central server** | No node, hub or shared service sits on the data path between two hospitals. Every pair talks directly |
| 3 | **Single-writer ownership** | Each row has one owner hospital. Nodes never store other nodes' records, so there is nothing to merge and no conflict to resolve |
| 4 | **Consensus only for metadata** | Raft (PD) agrees on membership, addresses, leases, revocations and backup placement, never on patient data |
| 5 | **Exactly-once effects** | Outbox written in the business transaction, idempotent inbox keyed by `event_id` |
| 6 | **Zero trust between sites** | Every connection is mutual TLS 1.3 against a private, multi-layer PKI. A packet without a valid certificate chain is dropped at the handshake |
| 7 | **Nothing loose on disk** | Certificates, WAL segments and backups live in JetStream KV and Object Store buckets with integrity checks, not scattered files |
| 8 | **Recoverable from nothing** | A hospital whose disks, keys and state are gone is rebuilt from offline material plus encrypted copies its peers hold |

**Consistency model (CAP).** Inside a hospital: **CP** (one PostgreSQL, every read sees the latest committed write). Between hospitals: **AP** (a cut-off hospital keeps writing; sends are delivered when links return). AP is safe because two hospitals never write the same row.

## 2. The network at a glance

```mermaid
flowchart TB
    subgraph OFF["Offline admin machine (air-gapped)"]
        ROOT["Root CA key<br/>age private keys<br/>issued.json"]
    end

    subgraph NET["SAGA network: full mesh, mTLS 1.3 on every edge"]
        direction LR
        subgraph A["node-a · Algiers · PD voter"]
            A_PD["pd"]; A_N["nats JS"]; A_G["node gRPC"]; A_B["backup"]
        end
        subgraph B["node-b · Oran · PD voter"]
            B_PD["pd"]; B_N["nats JS"]; B_G["node gRPC"]; B_B["backup"]
        end
        subgraph C["node-c · Constantine · PD leader"]
            C_PD["pd"]; C_N["nats JS"]; C_G["node gRPC"]; C_B["backup"]
        end
        subgraph D["node-d · Tlemcen · PD learner"]
            D_PD["pd"]; D_N["nats JS"]; D_G["node gRPC"]; D_B["backup"]
        end
    end

    A_PD <-->|Raft| B_PD
    B_PD <-->|Raft| C_PD
    A_PD <-->|Raft| C_PD
    C_PD -.->|log replication| D_PD

    A_N <-->|JetStream consumers| B_N
    A_N <-->|JetStream consumers| C_N
    B_N <-->|JetStream consumers| C_N
    D_N <-->|JetStream consumers| A_N

    A_B -->|"backup/v1: encrypted WAL"| C_B
    A_B -->|"backup/v1"| D_B

    ROOT -. "signs intermediates<br/>(CSR in, certificate out, by hand)" .-> NET
```

Four planes run over the same mesh, each with its own certificate identity:

| Plane | Carries | Transport | Identity |
|---|---|---|---|
| **Control** | Membership, addresses, leases, revocation list, config, backup placement | PD Raft stream (gRPC, bidirectional) | `spiffe://saga/<node>/pd` |
| **Data (async)** | Targeted sends: transfers, referrals, notifications | NATS JetStream, pull consumers | `spiffe://saga/<node>/nats`, `.../grpc` |
| **Data (sync)** | Live reads, shown and never stored | gRPC | `spiffe://saga/<node>/grpc` |
| **Durability** | Encrypted WAL segments and base backups | gRPC `backup/v1` client streams | `spiffe://saga/<node>/backup` |

## 3. Inside one hospital

```mermaid
flowchart LR
    subgraph H["hospital stack (one Incus container on the VPS, one site in production)"]
        direction LR
        WEB["web<br/>nginx + React SPA"] -->|"/api/v1 (HTTP, session cookie)"| NODE
        NODE["node (Go)<br/>API · domain · outbox relay<br/>peer consumers · cluster watcher<br/>gRPC server"]
        NODE -->|"pgx, one tx per change"| PG[("PostgreSQL 16<br/>source of truth<br/>archive_mode=on")]
        MIG["migrate<br/>goose, one-shot"] --> PG
        NODE <-->|"publish OUT_NODE_X<br/>KV / Object Store"| NATS["NATS 2.15 + JetStream<br/>domain node-x"]
        NODE -->|"Watch (mTLS)"| PD["pd<br/>etcd raft v3<br/>WAL + snapshots"]
        PG -->|"archive_command<br/>saga-backup push"| BK["backup agent<br/>age encrypt · sign · place"]
        BK -->|"ReportBackup"| PD
        BK <-->|"segments + sidecars"| NATS
        UP["uplink<br/>tunnel client"] --- WEB
    end
    STAFF(("staff on the<br/>hospital LAN")) -->|"local door :300N"| WEB
    NET(("other hospitals<br/>and the internet")) <-->|"uplink tunnel"| UP
```

| Container | Image | Role |
|---|---|---|
| `postgres` | `saga-core/backup` (Postgres 16 + `saga-backup`) | Hospital database; WAL archived every 60 s |
| `migrate` | `saga-core/node` | goose migrations, one-shot |
| `node` | `saga-core/node` (distroless, non-root) | HTTP API, outbox relay, peer consumers, cluster reconciler, gRPC |
| `nats` | `nats:2.15.3-alpine` | Standalone JetStream server, own domain, mTLS `verify_and_map` |
| `pd` | `saga-core/pd` | Raft metadata service |
| `backup` | `saga-core/backup` | Backup agent: encrypt, sign, replicate, serve restores |
| `web` | `saga-core/web` | nginx serving the SPA and proxying `/api/` |
| `uplink` | `saga-core/ngrok` | The hospital's only door to the internet and its peers |

## 4. Multi-layer public key infrastructure

SAGA's PKI has distinct layers, each with its own key, scope, lifetime and blast radius. A compromise at one layer is contained by the layer above it.

```mermaid
flowchart TD
    subgraph L0["Layer 0 · Trust anchor (offline, air-gapped)"]
        ROOT["Root CA<br/>ECDSA P-256 · 10 years · pathlen:1<br/>private key never on a networked machine"]
    end

    subgraph L1["Layer 1 · Hospital intermediates (one per node, key generated on the node)"]
        IA["node-a CA<br/>5 years · pathlen:0<br/>nameConstraints: permitted DNS:node-a.saga"]
        IB["node-b CA<br/>permitted DNS:node-b.saga"]
        IC["node-c CA<br/>permitted DNS:node-c.saga"]
        ID["node-d CA<br/>permitted DNS:node-d.saga"]
    end

    subgraph L2["Layer 2 · Service identities (30 days, hot-reloaded)"]
        SG["grpc.node-a.saga<br/>spiffe://saga/node-a/grpc"]
        SN["nats.node-a.saga<br/>spiffe://saga/node-a/nats"]
        SP["pd.node-a.saga<br/>spiffe://saga/node-a/pd"]
        SB["backup.node-a.saga<br/>spiffe://saga/node-a/backup"]
    end

    subgraph L3["Layer 3 · Operators"]
        ADM["admin certificates<br/>spiffe://saga/admin/&lt;name&gt;<br/>signed by root directly · client auth · 30 days"]
    end

    subgraph L4["Layer 4 · Data at rest"]
        AGE["age key pair per hospital<br/>public key on the node · private key offline<br/>encrypts every WAL segment and base backup"]
        SIG["backup signatures<br/>ECDSA with the backup service key<br/>.sig.json sidecar per file"]
    end

    subgraph L5["Layer 5 · Public edge"]
        LE["Let's Encrypt certificate<br/>node-a..d.189-105-62-56.sslip.io<br/>browser HTTPS only, never trusted between hospitals"]
    end

    ROOT -->|signs CSR| IA & IB & IC & ID
    ROOT -->|signs| ADM
    IA -->|signs| SG & SN & SP & SB
    SB -->|signs| SIG
    ROOT -. "generated with the intermediate,<br/>private half stays offline" .-> AGE
```

| Layer | Key lives | Signs | Lifetime | If compromised |
|---|---|---|---|---|
| 0 Root | Offline machine only | Intermediates, admin certs | 10 years | Rebuild the network (organisational procedure, two people) |
| 1 Intermediate | The hospital that generated it | That hospital's service certs, **only** names under `<node>.saga` | 5 years | Revoke its fingerprint in PD; other hospitals untouched |
| 2 Service | The service that generated it | TLS handshakes, backup signatures | 30 days | Expires on its own; renewed without restart |
| 3 Admin | Operator | PD admin calls (promote, revoke, decommission) | 30 days | Short-lived, root-signed, no intermediate |
| 4 Age | Public: node · private: offline | Encrypts backups | Per hospital | Peers hold only ciphertext they cannot read |
| 5 Public edge | Relay | Browser HTTPS | 90 days | Browsers only; no inter-hospital trust |

**Name constraints** make a stolen intermediate useless outside its hospital: `node-a`'s CA cannot issue `grpc.node-b.saga`. Because constraints cover DNS names only, every handshake also cross-checks that the SPIFFE URI matches the DNS SAN (`PeerNodeID`), so `node-a` cannot mint `spiffe://saga/node-b/grpc` either.

### Admission: signing is joining

```mermaid
sequenceDiagram
    autonumber
    participant H as New hospital (node-d)
    participant OP as Operator (phone, out of band)
    participant RT as Offline root machine
    participant PD as PD leader
    participant P as Every other hospital

    H->>H: pki.sh node-csr node-d (intermediate key never leaves)
    H-->>OP: CSR fingerprint
    H->>RT: ca.csr (public)
    OP-->>RT: confirm fingerprint (two-person rule)
    RT->>RT: sign-node: CN=node-d CA, pathlen:0, permitted DNS:node-d.saga
    RT->>H: admission bundle: ca.crt, root.crt, backup.pub, seeds.json, manifest
    H->>H: node-install (verifies every field), issue grpc/nats/pd/backup
    H->>PD: Join over mTLS through a seed
    PD->>PD: verify chain, expiry, revocation, SPIFFE = node-d
    PD-->>H: approved, learner
    PD-->>P: Watch snapshot: new member
    P->>P: reconciler: to-node-d consumer, NATS user, peer link (no restart)
```

Only public material ever moves. Private keys stay where they were born.

## 5. No loose certificates: custody in JetStream KV and Object Store

Certificates, chains, WAL segments and base backups do not lie around as loose files copied between containers and hosts. Each hospital keeps them in **JetStream buckets on its own NATS server**: versioned, checksummed, access-controlled by the same `verify_and_map` permissions as messaging, and replayable after a crash.

```mermaid
flowchart LR
    subgraph NATS["hospital NATS server · JetStream domain node-x"]
        direction TB
        subgraph KV["Key-Value buckets"]
            KV1["KV saga_pki<br/>chain/&lt;svc&gt; → fingerprint, serial, notAfter<br/>root → fingerprint<br/>revoked/&lt;fp&gt; → node, time (mirror of PD)"]
            KV2["KV saga_backup_index<br/>wal/&lt;segment&gt; → sha256, size, replicas acked<br/>base/&lt;label&gt; → start segment, time<br/>acks/&lt;replica&gt; → last safe segment"]
        end
        subgraph OBJ["Object Store buckets"]
            O1["OBJ saga_certs<br/>root.crt · ca.crt<br/>&lt;svc&gt;.chain.crt (public only)"]
            O2["OBJ saga_wal<br/>&lt;segment&gt;.age + .sig.json"]
            O3["OBJ saga_base<br/>base-&lt;time&gt;.age + .sig.json"]
            O4["OBJ saga_peers_&lt;owner&gt;<br/>encrypted copies held for peers"]
        end
    end

    PKI["pki.sh issue / renew"] -->|"put chain, update KV"| O1
    PKI --> KV1
    SVC["node · pd · backup<br/>(mtls package)"] -->|"watch saga_pki → hot reload"| KV1
    ARCH["Postgres archive_command"] -->|"put segment"| O2
    BK["backup agent"] -->|"encrypt, sign, index"| KV2
    BK -->|"backup/v1 push"| O4
```

| What | Bucket | Why there |
|---|---|---|
| Root and intermediate certificates, service chains (public) | Object Store `saga_certs` | One authoritative copy per hospital; digest-checked on read |
| Certificate inventory: fingerprint, serial, expiry per service | KV `saga_pki` | Services **watch** the key and hot-reload on change; expiry is queryable; history kept per key |
| Revocation list | KV `saga_pki` `revoked/*`, mirrored from PD | Checked locally on every handshake even while PD has no quorum |
| WAL segments (encrypted `.age` + signed sidecar) | Object Store `saga_wal` | Chunked, SHA-256 digest per object, survives agent restarts |
| Base backups | Object Store `saga_base` | Large objects stream in chunks; same integrity guarantees |
| Peers' backups held here | Object Store `saga_peers_<owner>` | Ciphertext only; the age private key is offline |
| Backup index: per-file hash, replicas acked, safe watermark | KV `saga_backup_index` | Atomic compare-and-set on ack state; drives re-replication and retention |

**Rules that keep it tight**

- **Private keys are never put in a bucket.** Only public certificates, fingerprints and ciphertext are stored. A service's private key stays in the service's own read-only volume (mode 600, non-root owner).
- **One writer per bucket.** `pki.sh` writes `saga_certs` and `saga_pki`; the backup agent writes `saga_wal`, `saga_base` and `saga_backup_index`. Every other identity gets read-only or no access through `verify_and_map`.
- **Peers never read a hospital's buckets.** Peer NATS users can only pull their own `to-<self>` consumer; buckets are invisible to them.
- **Integrity on every read.** Object Store digests catch bit rot; the `.sig.json` sidecar catches tampering; the certificate chain to the root catches forgery.
- **History, not overwrite.** KV keeps prior revisions, so a bad renewal is visible and reversible.

## 6. mTLS on every link

Every inter-service connection is **TLS 1.3, mutual**, verified against `root.crt` only. TLS 1.2 is refused.

| Link | Server identity | Client identity | Port (VPS relay) | Extra checks |
|---|---|---|---|---|
| PD ↔ PD Raft stream | `pd.<node>.saga` | `pd` cert | `1700N` | Sender's Raft id must equal the id derived from its cert; member not revoked or removed |
| node → PD (`Watch`, `Members`) | `pd.<node>.saga` | `grpc` cert | local | Own node only for `Watch` and `UpdateProfile` |
| PD admin | `pd.<node>.saga:7443` | admin cert | SSH tunnel only | `RequireAdmin`: root-signed, `spiffe://saga/admin/*` |
| node → NATS (own and peers') | `nats.<node>.saga` | `grpc` cert | `1400N` | `verify_and_map`: the cert's SAN becomes the NATS user; a peer may only pull `to-<self>` |
| node ↔ node gRPC | `grpc.<node>.saga` | `grpc` cert | via peer link | `RequireService("grpc")` |
| backup ↔ backup | `backup.<node>.saga` | `backup` cert | `1900N` | `RequireService("backup")`, caller is the owner or a current replica |

```mermaid
sequenceDiagram
    autonumber
    participant A as node-a (client)
    participant B as node-b (server)
    A->>B: ClientHello (TLS 1.3, SNI grpc.node-b.saga)
    B->>A: service cert + node-b intermediate (chain)
    A->>A: chain → root ✔ · not expired ✔ · name = grpc.node-b.saga ✔<br/>inside DNS:node-b.saga constraint ✔ · SPIFFE matches DNS ✔<br/>intermediate fingerprint not in revocation list ✔
    B->>A: CertificateRequest
    A->>B: service cert + node-a intermediate, CertificateVerify (signs transcript)
    B->>B: same checks on node-a · RequireService("grpc") ✔<br/>signature over transcript proves possession of the private key
    Note over A,B: Encrypted channel. Revocation runs in VerifyConnection, so resumed sessions are re-checked
```

Renewed certificates are picked up on the next handshake with no restart; a half-written file keeps the last good pair in use.

## 7. PD: Raft for network metadata

One PD per hospital. Voters form a Raft cluster (`go.etcd.io/raft/v3`, PreVote + CheckQuorum, WAN-tuned timers); other hospitals are learners that replicate the log without voting.

```mermaid
flowchart LR
    subgraph V["voters (quorum 2 of 3)"]
        PA["pd node-a<br/>follower"]
        PB["pd node-b<br/>follower"]
        PC["pd node-c<br/>LEADER · term 23"]
    end
    PD4["pd node-d<br/>learner"]
    PC <-->|"AppendEntries / heartbeats 300 ms"| PA
    PC <-->|"AppendEntries / heartbeats"| PB
    PA <-->|"votes (PreVote first)"| PB
    PC -->|"log + snapshots (256 KiB chunks)"| PD4
```

| Setting | Value | Why |
|---|---|---|
| Tick | 100 ms | |
| Heartbeat | 3 ticks (300 ms) | Several fit in one WAN round trip |
| Election | 30 ticks (3 s) | WAN jitter never triggers an election |
| Snapshot | every 10 000 entries, keep 5 000 | Bounded restart time; slow followers catch up from the log |
| Voters | 1, 3 or 5, never 2 or 4 | 2 voters fail twice as often as 1 and tolerate nothing |
| Lease | renewed 10 s, TTL 30 s | Liveness without heartbeating the data plane |

**Replicated state (FSM):** member records (addresses, profile, status, voter, CA fingerprint, lease), revocation list, ownership transfers, `config` key/value store (`backup.*` settings), backup reports. Commands are versioned envelopes; apply is deterministic (no clock, no randomness).

**Ready loop: persist before send.** Snapshot and entries are fsynced to the etcd WAL before any message leaves, so no peer ever sees a vote this node could forget.

```mermaid
stateDiagram-v2
    [*] --> Joining: Join via seed (mTLS)
    Joining --> Learner: leader verifies chain, adds as learner
    Learner --> Voter: admin promote (pairs: 1→3→5)
    Voter --> Learner: admin demote
    Learner --> Down: lease expired (computed, not stored)
    Voter --> Down: lease expired
    Down --> Learner: lease renewed
    Down --> Voter: lease renewed
    Learner --> Revoked: revoke
    Voter --> Revoked: revoke
    Revoked --> Learner: revoke-intermediate + re-admission (same id, new cert)
    Learner --> Removed: decommission (ownership transferred)
    Voter --> Removed: decommission
    Removed --> [*]
```

Each hospital's backend **watches** its local PD and caches the member list on disk. The reconciler turns each snapshot into `peers` rows, `to-<peer>` consumers, peer links and NATS users, idempotently and without restarts. Without quorum, the cache keeps the hospital exchanging (`/healthz` → `cluster.source = cache`).

## 8. gRPC services

| Service | RPCs | Who may call |
|---|---|---|
| `pd.v1.RaftService` | `Stream` (bidirectional) | Other PDs (`pd` cert) |
| `pd.v1.PDService` | `Join`, `Members`, `Status`, `GetConfig`, `SetConfig`, `Watch`, `UpdateProfile`, `ReportBackup`, `Ping` | Own backend and backup agent; `Join` from `pd` certs |
| `backup.v1.BackupService` | `PushWAL`, `PushBaseBackup` (client streams, 256 KiB chunks), `ListBackups`, `Fetch` (server stream), `Delete` | Owner's `backup` identity; current replicas for re-replication |
| `node.v1.HealthService` | `Ping` | Peer backends (`grpc` cert) |

Reads (`GetConfig`, `Members`) are **linearizable** by default (Raft `ReadIndex`) or **local** (may be stale, returns the applied index). Writes without quorum fail fast with `Unavailable` after 5 s; nothing on the care path makes them.

## 9. JetStream messaging: outbox, relay, consumers, inbox

```mermaid
sequenceDiagram
    autonumber
    participant API as node-a API
    participant PGA as node-a Postgres
    participant R as node-a relay
    participant SA as node-a NATS · stream OUT_NODE_A
    participant CB as node-b consumer "to-node-b"
    participant PGB as node-b Postgres

    API->>PGA: BEGIN · business rows + outbox(event_id, to=[node-b]) · COMMIT
    PGA-->>R: NOTIFY outbox (or 30 s safety tick)
    R->>SA: publish saga.node-a.to.node-b.patient.transfer<br/>Nats-Msg-Id = event_id (dedup window)
    SA-->>R: PubAck (stored, file storage, MaxAge 30 d)
    R->>PGA: mark published, record stream sequence
    loop pull, from the position stored on node-a's server
        CB->>SA: Fetch (filter saga.node-a.to.node-b.>, saga.node-a.to.all.>)
        SA-->>CB: messages after last ack
        CB->>PGB: BEGIN · insert inbox(event_id) · store as own (origin_peer_id=node-a) · COMMIT
        CB->>SA: Ack
    end
    Note over CB,SA: duplicate event_id → inbox conflict → skipped, then acked<br/>5 failed deliveries → dead_letters
```

| Piece | Guarantee |
|---|---|
| Outbox in the business transaction | No send without the change, no change without the send |
| Publish to the **own** server | Works while the hospital is cut off from everyone |
| `Nats-Msg-Id = event_id` | Relay retries never duplicate in the stream |
| Durable consumer position on the **sender's** server | Receiver resumes exactly where it stopped after any outage |
| Inbox unique `event_id`, ack after commit | Each event applied once |
| `verify_and_map` permissions | A peer can read only messages addressed to it |
| Retention watch | Alert at 80 % of `MaxAge`; expired sends recorded in `outbox_expired` for the sender |

## 10. Offline-first design and sync

Offline is the normal case, not an error. SAGA is designed for three levels of disconnection, and each one degrades gracefully instead of stopping care.

```mermaid
flowchart TB
    subgraph L1["Level 1 · A peer is unreachable"]
        a1["Live reads of that peer's data show <b>unavailable</b>"]
        a2["Sends to it wait in our OUT_ stream"]
        a3["Everything else unchanged"]
    end
    subgraph L2["Level 2 · Our hospital is cut off (WAN / uplink down)"]
        b1["Staff use the <b>local door</b> on the hospital LAN"]
        b2["Postgres, API, own NATS, own PD all local: admissions, records, prescriptions continue"]
        b3["Outbox keeps publishing into our own stream"]
        b4["WAL archives to local disk; replicas catch up later"]
    end
    subgraph L3["Level 3 · PD has no quorum"]
        c1["Nodes run on the <b>cached member list</b>"]
        c2["Messaging, reads and backups continue"]
        c3["Only joins, revocations and promotions wait"]
    end
```

### What runs where when the cable is cut

| Function | Needs the network? | While offline |
|---|---|---|
| Sign in, sessions, 2FA | No (local DB) | Works |
| Patients, records, prescriptions, resources | No | Works, written locally |
| Sending a transfer or referral | No (outbox + own stream) | Queued, delivered on reconnect |
| Receiving from peers | Yes | Waits on the peer's server, nothing lost |
| Viewing another hospital's live record | Yes | Shown as **unavailable**, never stale data |
| WAL archiving | No (local copy + fsync) | Continues; replication lags |
| Membership | No (disk cache) | Last known view |

### Sync on reconnect

```mermaid
sequenceDiagram
    autonumber
    participant B as node-b (Oran, back online)
    participant SA as node-a NATS (OUT_NODE_A)
    participant SB as node-b NATS (OUT_NODE_B)
    participant A as node-a consumer "to-node-a"
    participant PD as PD
    participant BR as node-b's backup replicas

    Note over B: uplink returns after N minutes offline
    B->>PD: lease renewed → member no longer down
    PD-->>A: Watch: node-b up
    B->>SA: to-node-b resumes Fetch from its stored position
    SA-->>B: every message queued for node-b, in order
    B->>B: inbox dedup · apply · ack
    A->>SB: to-node-a resumes Fetch
    SB-->>A: everything node-b published while offline
    B->>BR: backup workers resume from persisted acks, WAL contiguity checked
    Note over B,BR: no merge step: each hospital only ever wrote its own rows
```

Why there is no conflict resolution: a send **hands over** data; the receiver stores it as its own with `origin_peer_id`. Two hospitals never edit the same row, so reconnection is replay, not merge. Order is per sender stream; idempotency is per `event_id`.

### Connectivity states as the UI sees them

```mermaid
stateDiagram-v2
    [*] --> Online
    Online --> PeerUnreachable: fetch / dial fails
    PeerUnreachable --> Online: link back, consumers resume
    Online --> Isolated: own uplink down
    Isolated --> Syncing: uplink back
    Syncing --> Online: queues drained, lag 0
    Online --> CacheMode: PD without quorum
    CacheMode --> Online: PD leader back
```

## 11. Backups: encrypted, signed, replicated

```mermaid
flowchart LR
    PG["Postgres<br/>archive_timeout 60 s"] -->|"saga-backup push %p %f<br/>(local, fsync, no network)"| IN[("incoming")]
    BB["pg_basebackup<br/>daily / on demand"] --> IN
    IN --> ENC["1. SHA-256 plaintext<br/>2. age encrypt (node public key)<br/>3. sign sidecar (backup key)"]
    ENC --> OBJ[("Object Store saga_wal / saga_base<br/>+ KV saga_backup_index")]
    OBJ -->|"backup/v1, mTLS<br/>one worker per replica"| R1["replica 1<br/>(rendezvous hash)"]
    OBJ -->|"backup/v1"| R2["replica 2<br/>(different city)"]
    R1 & R2 -->|"verify size, sha256, signature,<br/>WAL contiguity, quota · fsync · ack"| ACK["safe after W acks"]
    ACK -.->|"ReportBackup"| PD["PD: placement + latest safe segment"]
```

- **Placement:** `replicas(owner) = top rf by sha256(owner, member)`, owner excluded, preferring different cities. Every node computes the same answer from the same member list; adding a member moves few placements.
- **Defaults:** `rf = 2`, `W = 1`, keep 3 base backups, `down_grace = 24h`, all tunable through PD config.
- **Replicas cannot read what they hold:** ciphertext only; the age private key is offline.
- **Re-replication:** a replica never drops a file until the new placement holds `min(rf, replicas)` valid copies. If the owner is gone, replicas pull from each other.

## 12. Recovery

A hospital that burns down comes back from offline material and its peers' copies. **Rejoin before restore**: PD does not depend on Postgres, so identity and membership come back first, and the placement read from PD says where the backups are.

```mermaid
sequenceDiagram
    autonumber
    participant ADM as Admin (admin cert)
    participant PD as PD cluster
    participant RT as Offline root
    participant NB as New node-b machine
    participant RC as Replicas (node-c, node-d)
    participant PEERS as node-a, node-c NATS

    ADM->>PD: POST /members/node-b/revoke-intermediate
    Note over PD,PEERS: node-b stays approved: its to-node-b consumers and queued messages survive
    NB->>RT: new CSR (same node id)
    RT-->>NB: new intermediate, same age key
    NB->>NB: issue service certs · start only PD + backup agent
    NB->>PD: rejoin; leader sees new unrevoked cert → re-add as learner
    PD-->>NB: full state incl. backup placement
    NB->>RC: ListBackups(node-b) · verify every signature
    NB->>NB: newest valid base + longest contiguous WAL chain (any holder)
    RT-->>NB: age private key on stdin (never written to disk)
    NB->>RC: Fetch · verify again · decrypt · replay · promote
    NB->>NB: start node, NATS, web
    PEERS-->>NB: every message sent to node-b while it was gone
```

| Can be lost | Bound |
|---|---|
| Transactions after the last replicated WAL segment | ≈ 60 s (`archive_timeout`) + push time |
| Sends queued in node-b's own stream but not yet pulled | Since the last peer fetch |
| Messages to node-b older than stream `MaxAge` | 30 days, with alerts from day 24 |

**PD quorum loss:** `pd recover` on a survivor rewrites the snapshot so it is the only voter; the others rejoin empty as learners and are promoted back. Members and revocations survive.

## 13. Failure matrix

| Failure | Detection | Effect on care | Self-heals? |
|---|---|---|---|
| Hospital uplink cut | peer fetch / lease | None locally; peers see it offline | Yes, queues drain exactly once |
| 800 ms latency, 20 % loss, 5 % corruption | — | Slower | Yes; TLS drops corrupted records; leader stable |
| PD leader killed | Raft election (3 s) | None | Yes, new leader; old one rejoins as follower |
| 2 of 3 PD voters down | `cluster.source = cache` | None | Yes when voters return; `pd recover` if lost for good |
| Postgres frozen | `/healthz` db | That hospital's console errors | Yes, outbox drains, archiving catches up |
| Backup replica down | replica lag | None | Yes, catches up in order |
| Hospital destroyed | lease expired | That hospital offline | Recovery procedure (§12) |
| Stolen intermediate | — | None | Revoke fingerprint in PD; checked in every handshake |
| Relay down | all tunnels | Hospitals keep working locally | Yes, tunnels re-dial |

## 14. Chaos testing

Every row of the failure matrix is exercised by a Pumba scenario with automatic pass/fail checks, both on the dev stack and on the live VPS. See [Chaos testing](../Operations/07-chaos-testing.md).
