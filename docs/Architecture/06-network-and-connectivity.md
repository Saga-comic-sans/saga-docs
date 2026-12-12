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

## Discovery: PD

PD tells each node which other nodes exist, how to reach their gRPC, NATS, PD and backup endpoints, whether they are alive and whether they are revoked. **PD is never on the data path.**

- One PD per hospital, separate container; Raft (`go.etcd.io/raft/v3`) with PreVote and CheckQuorum, WAL and snapshots on a volume.
- 3 or 5 voters; every other hospital is a learner. Never 2 voters (two voters fail twice as often as one without tolerating a failure). Admin `promote`/`demote` refuse any other count.
- Member record: `node_id`, PD/gRPC/NATS/backup addresses, profile (name, city, coordinates), `status` (`approved`, `revoked`, `removed`), voter, `ca_fingerprint`, lease expiry, `down`.
- Liveness: lease renewed every 10 s, TTL 30 s. Expired lease = **down** (consumers kept). **Revoked/removed** = consumers deleted, NATS user removed, connections refused.
- Each node backend watches its local PD over mTLS (`Watch`), caches the member list on disk and reconciles `peers`, consumers, peer links and NATS permissions from it. Without PD quorum, nodes keep exchanging with the cached list (`/healthz` `cluster.source = cache`).
- Discovery says where to connect; mTLS proves who answered, so a wrong PD entry cannot make a node trust an impostor.

Details: [saga-core service-discovery](https://github.com/Saga-comic-sans/saga-core/blob/master/docs/service-discovery.md), [node-lifecycle](https://github.com/Saga-comic-sans/saga-core/blob/master/docs/node-lifecycle.md).

## Node lifecycle

| Step | What happens |
|---|---|
| Bootstrap | First node only: `PD_BOOTSTRAP=true` creates the Raft cluster with itself as the only voter. Refused when seeds are configured; two bootstraps would create two clusters |
| Identity | New node generates its intermediate key and CSR; an admin signs it offline. Signing is the approval |
| Admission bundle | `ca.crt`, `root.crt`, `backup.pub`, `seeds.json` (from `--seeds` or a running PD's `/members`), manifest |
| Join | PD calls `Join` on the first seed that answers; a seed forwards to the leader with the node's certificate chain; the leader verifies chain, expiry, revocation, SPIFFE id = node id; adds the node as **learner**, status `approved` |
| Connect | Every node's reconciler creates a `to-<new>` consumer, a peer link and a NATS user for it within seconds, no restarts |
| Grow | Learners are promoted by an admin (`POST /members/{id}/promote`); 1 → 3 promotes two at once |
| Restart | Restarts from its Raft state; seeds are not used |
| Re-admission | After `revoke-intermediate`, a destroyed node joins again under the same id with a new certificate; peers keep its consumers and queued messages ([Operations 05](../Operations/05-backup-restore-troubleshooting.md)) |
| Decommission | `POST /members/{id}/decommission {"new_owner"}`: revoke, record ownership transfer (applied once on every node), remove from Raft, promote a learner if it was a voter |

A node's local stack works before it joins; joining only enables exchange with other hospitals.

## When the network fails

| Situation | Effect |
|---|---|
| Receiver offline | Sends to it wait in each sender's `OUT_` stream; its consumers resume from their stored position when it returns |
| One pair link cut | The two nodes keep working with everyone else; sends between them wait |
| Hospital fully isolated | Local work continues; outgoing sends queue in its own NATS (publish is local); live reads of other hospitals show **unavailable** |
| PD without quorum | Exchange continues on the cached member list; membership changes wait |
| Receiver offline > 30 days | Unread sends expire from the sender's stream; an alert fires at 80 % of retention and expired sends are recorded for the sender (`outbox_expired`) |

## Local development

Docker Compose models the network on one machine: one private network per hospital (`saga-hospital-a`), one network per pair (`saga-wan-ab`, `saga-wan-ac`, `saga-wan-bc`) playing the WAN links, with aliases `nats.<node>.saga` and `grpc.<node>.saga`. `make partition H=a` / `make heal H=a` and `make cut A=a B=b` / `make link A=a B=b` simulate outages. See [Operations 01](../Operations/01-local-development.md).
