# Deployment

There is no production deployment yet. This page describes what one hospital node runs and how a node is added, in the dev stack today and in the target. Gap list: [Architecture 09](../Architecture/09-production-target.md).

## One hospital node

Start order (compose dependencies and healthchecks):

1. `postgres` (healthy) → `migrate` (goose, one-shot).
2. `certs` (one-shot: installs the backend's `grpc` chain, key and root for uid 65532) and `certs-pd`.
3. `nats` (config generated from `NODE_ID` and `PEERS`).
4. `node` (`/node`, distroless, non-root): connects to Postgres and NATS, runs `natsio.Setup` (stream `OUT_<NODE>` + one consumer per peer), starts the relay and one consumer per peer, serves HTTP. `/node healthcheck` is the container healthcheck.
5. `pd` (`/pd`), `web` (nginx serving the SPA, proxying `/api/` to the node).

Images: [Architecture 08](../Architecture/08-hardware-and-software.md).

## Adding a hospital

| Step | Dev stack | Target (planned) |
|---|---|---|
| Identity | `make certs-node NODE=node-d` signs its intermediate with the dev root and issues service certs | Node generates its key and CSR; admin signs offline; signing = approval (ADR-002) |
| Membership | Add `node-d` to every node's `PEERS`, add compose services and pair networks, restart NATS and nodes | Signed provisioning bundle with seeds; `Join` through a seed; PD leader admits it as learner; others create consumers and permissions automatically |
| Network | Docker pair networks | Firewall allowlists (or WireGuard) updated from PD |

Existing nodes' certificates are untouched when a node is added; the new node is trusted through the root alone.

## Removing a hospital

- Dev: remove it from `PEERS` (rows in `peers` are kept and marked removed) and restart.
- Target: add its intermediate to PD's revocation list; every node drops its connections and consumers at the next handshake.

## Certificates

Service certificates last 30 days. `make certs-renew` reissues them; running services pick them up without restart (hot reload). Automatic renewal is planned.

## Production checklist (target)

- `SAGA_DEMO` and `DEV_ENDPOINTS` off.
- Root key offline; dev keys never used.
- Firewall: gRPC, NATS and PD ports open only to member IPs.
- Monitoring on `/healthz` (outbox lag, per-peer pending messages) and NATS monitoring.
- Backups configured and a restore tested ([05](05-backup-restore-troubleshooting.md)).
