# Production target

What has to change between the 3-hospital dev stack and a real pilot. Everything below is **planned**; the dev stack is the only deployment today.

## Gap list

| Area | Dev stack today | Production target | Source |
|---|---|---|---|
| Root CA | `deploy/pki/out/offline/` on the developer's disk | Air-gapped machine or hardware key, two-person custody | ADR-001, ADR-002 |
| Node CA | Script signs service certs on demand | Local CA on each node (step-ca or similar) with automatic renewal before 30 days | pki-and-mtls |
| Admission | `make certs-node NODE=node-d` | Node CSR signed offline → signed provisioning bundle → `Join` through a seed → auto-approval by PD leader | ADR-002, ADR-003 |
| Membership | Static `PEERS` per node; NATS users regenerated on restart | PD (Raft) member records, leases, watches; NATS permissions reloaded on change (config reload or auth callout, undecided) | service-discovery |
| Revocation | `AllowAll` hook | PD revocation list checked on every handshake (NATS still unsolved) | pki-and-mtls |
| Reachability | Docker pair networks | Direct links with firewall allowlists, nftables updated from PD; WireGuard for sites behind NAT | ADR-004 |
| Live reads | None (gRPC `Ping` only) | gRPC `GetPatient` etc. with deadlines and audit | architecture |
| Product events | Only `ping` has a receiving handler | Handlers for `share.*`, `run.*`, `workflow.published`, `record.version_committed`, `access.*`, `resource.shared_changed`, `peer.capacity_changed` | api.md |
| Backups | None | pgBackRest or WAL-G; base backups + WAL pushed to 1–2 peers over gRPC streams, encrypted with the owner's age key, signed with the `backup` key; locations recorded in PD | architecture, pki-and-mtls |
| Encryption at rest | None | Disk or tablespace encryption | architecture |
| Monitoring | `/healthz` (DB, NATS, `OUT_` stream, peers, outbox lag) | Per-pair link status, per-peer consumer lag, `OUT_` size, oldest unpublished outbox row; alerts well before 30-day retention | nats-architecture §8 |
| Retention jobs | Queries exist, no job | Prune published outbox and old inbox rows in bounded batches | events.md |
| Demo switches | `SAGA_DEMO=1`, `DEV_ENDPOINTS=true` | Both off | Operations 02 |
| Peer profiles | Demo-seeded, `profile_is_demo` | Static profile from PD; live capacity over gRPC | ADR-005 |

## Pilot shape (proposal)

- 3 hospitals in one wilaya, each with one server on its LAN, a UPS and an existing inter-site link or internet with public IP; WireGuard where needed.
- PD voters on all 3 (tolerates one failure); further sites join as learners.
- One offline root ceremony; each hospital generates its own intermediate.
- Success measured against [PRD §4.3](../../PRD.md) production metrics.

## Scaling limits to watch

- Direct mesh cost grows quadratically (45 links and 90 consumers at 10 hospitals). Revisit the hub-plus-leaf alternative beyond about 5–6 hospitals, or if hospital IT forbids inbound connections.
- PD voters stay at 3–5 regardless of network size.
- Sends to a hospital offline longer than 30 days expire on the sender: alert on lag first.
