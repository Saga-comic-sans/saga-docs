# Network and connectivity

How hospitals reach each other, find each other, and keep working when they cannot. Sources: `saga-core/docs/networking.md`, `service-discovery.md`, `node-lifecycle.md`, `nats-architecture.md`, ADR-003, ADR-004.

## Five layers

```mermaid
flowchart TB
    L1["1. Identity (PKI)<br/>root → node intermediate → service certs"]
    L2["2. Reachability<br/>direct IP/DNS + firewall allowlists, or WireGuard"]
    L3["3. Secure channel (mTLS)<br/>verify chain, prove key, encrypt"]
    L4["4. Discovery (PD)<br/>members, addresses, liveness, revocation"]
    L5["5. Data<br/>NATS sends + gRPC reads"]
    L1 --> L2 --> L3 --> L4 --> L5
```

Each layer depends on the one below. A node that is reachable but has no valid identity is rejected at layer 3. See [05 Security](05-security.md) for layers 1 and 3.

## Topology: direct pairs, no hub

- One standalone NATS server with JetStream per node, in its own domain (`node-a`). No leaf nodes, no cluster.
- One direct link per pair of nodes, mTLS on all; each carries both directions plus gRPC and PD traffic.
- Links grow as N×(N−1)/2 and durable consumers as N×(N−1): 10 hospitals → 45 links, 90 consumers.
- No forwarding: in a partial partition (a reaches b, not c), a's sends to c wait for the a–c link.

**Rejected or deferred alternatives:** a hub cluster with one leaf per node (simpler firewalls, linear connections, but a central point on the data path; worth revisiting beyond ~5–6 hospitals or if hospital IT forbids inbound connections); a relay to a central server; Kafka; Postgres logical replication; Raft across nodes for data. Reasons: [Back-end 04](../Back-end/04-sync-and-consensus.md#alternatives-considered).

## Reachability (ADR-004)

| Mode | When | How |
|---|---|---|
| **Direct (default)** | Public IPs or DNS, or an existing private network between sites | gRPC, NATS and PD ports open only to the other nodes' IPs (firewall allowlists); planned: each node updates its own nftables rules from PD's member list |
| **WireGuard (optional)** | Nodes behind NAT, or ports must not be exposed | One UDP port; machine keys separate from the PKI; mTLS still runs inside the tunnel |
| **Headscale** | No node can open any port | Central coordination server, data still flows node to node |

Switching modes only changes the addresses registered in PD; certificates and code are unaffected as long as the SANs cover the new addresses.

## Discovery: PD (planned)

PD tells each node which other nodes exist, how to reach their gRPC, NATS and PD endpoints, whether they are alive and whether they are revoked. **PD is never on the data path.**

- One PD per hospital, separate container; Raft (`go.etcd.io/raft/v3`) with PreVote and CheckQuorum, WAN-tuned timeouts, WAL and snapshots on a volume.
- 3–5 voters; every other hospital is a learner. Never 2 voters (two voters fail twice as often as one without tolerating a failure).
- Member record: `node_id`, `grpc_addr`, `nats_addr`, `pd_addr`, `ca_fingerprint`, `status` (`approved`, `revoked`), `lease_expires_at`.
- Liveness: lease renewed ~every 10 s, TTL ~30 s. Expired lease = **down** (consumers kept, gRPC marked unreachable). **Revoked** = consumers and permissions deleted, connections refused.
- Nodes watch their local PD and cache the member list on disk. Without PD quorum, nodes keep sending and receiving with the cached list; only joins, removals and status changes wait.
- Discovery says where to connect; mTLS proves who answered, so a wrong PD entry cannot make a node trust an impostor.

**Today:** membership is the static `PEERS` variable (`node-b=grpc.node-b.saga:9090|tls://nats.node-b.saga:4232,...`). `store.SyncPeers` upserts it into the local `peers` table at startup and marks missing peers removed. NATS permissions are generated from `PEERS` when the NATS container starts, so a membership change needs a restart.

## Node lifecycle (planned)

| Step | What happens |
|---|---|
| Bootstrap | First node only: `PD_BOOTSTRAP=true` creates the Raft cluster. Off by default; two bootstraps would create two clusters that never merge |
| Identity | New node generates its intermediate key and CSR; an admin signs it offline. Signing is the approval |
| Provisioning bundle | Signed bundle: root cert, node intermediate, seed list exported from current PD members (ADR-003). Fallback: DNS `_pd._tcp`, then static config |
| Join | Node calls `Join` on a seed; seed forwards to the leader; leader verifies chain, expiry, revocation, name = node id; adds node as **learner**, status `approved` |
| Connect | Existing nodes create consumers and permissions for the new node; it does the same and starts renewing its lease |
| Grow | 2nd node stays learner; at 3 nodes, nodes 2 and 3 are promoted (3 voters); optionally up to 5 |
| Restart | Rejoins with persisted Raft state and cached member list; no join request |
| Removal | Intermediate added to revocation list → connections dropped, consumers deleted, joins refused, record `revoked` |

A node's local stack works before it joins; joining only enables exchange with other hospitals.

## When the network fails

| Situation | Effect |
|---|---|
| Receiver offline | Sends to it wait in each sender's `OUT_` stream; its consumers resume from their stored position when it returns |
| One pair link cut | The two nodes keep working with everyone else; sends between them wait |
| Hospital fully isolated | Local work continues; outgoing sends queue in its own NATS (publish is local); live reads of other hospitals show **unavailable** |
| PD without quorum | Exchange continues on the cached member list; membership changes wait |
| Receiver offline > 30 days | Unread sends expire from the sender's stream; planned: lag alerts well before, expired sends surfaced as **failed** |

## Local development

Docker Compose models the network on one machine: one private network per hospital (`saga-hospital-a`), one network per pair (`saga-wan-ab`, `saga-wan-ac`, `saga-wan-bc`) playing the WAN links, with aliases `nats.<node>.saga` and `grpc.<node>.saga`. `make partition H=a` / `make heal H=a` and `make cut A=a B=b` / `make link A=a B=b` simulate outages. See [Operations 01](../Operations/01-local-development.md).
