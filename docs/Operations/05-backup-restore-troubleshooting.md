# Backup, restore and troubleshooting

## Backup (planned)

Nothing is backed up today; `deploy/backup/` is empty. The design (`saga-core/docs/architecture.md`, `pki-and-mtls.md`):

| Element | Plan |
|---|---|
| Tool | pgBackRest or WAL-G: base backups + continuous WAL archive |
| Where | Pushed to 1–2 peer hospitals over gRPC streams (not NATS) |
| In transit | mTLS between `backup` agents (`backup.<node>.saga`) |
| Secrecy at rest | Segments encrypted with the owner's age public key; only the offline age key decrypts them, so the hosting peer cannot read them |
| Integrity | Agent signs each segment's SHA-256 with its `backup` key; verified on restore |
| Locations | Recorded in PD |

Until then, in development: `docker compose exec postgres-a pg_dump -U saga saga > a.sql`. `make clean` deletes all volumes.

## Restore (planned)

Fetch segments from a peer, verify signatures, decrypt with the offline age key, restore base backup + WAL. After a restore, the node's consumers on peers resume from their stored positions (kept on the peers' servers), and the HLC is reseeded from `outbox`/`inbox`, so no send is lost or applied twice within the 30-day stream retention.

## Health

`GET /healthz` on each node (`make status`) reports:

- database and NATS status;
- the `OUT_` stream;
- every peer: reachable, pending messages;
- `outbox.unpublished`, `outbox.oldest_age_seconds`.

PD's `/healthz` checks its data directory is writable. NATS monitoring: ports 8231–8233.

## Troubleshooting

| Symptom | Likely cause | Check / fix |
|---|---|---|
| `make up` hangs or containers restart | VM too small for 19 containers | Give Docker 4 CPUs / 8 GB |
| NATS refuses the backend (TLS error) | Certificates missing or expired | `make certs-list`; `make certs` or `make certs-renew` |
| Outside Docker: certificate name mismatch | Host name ≠ certificate SAN | Map `nats.node-a.saga` etc. to `127.0.0.1` in `/etc/hosts` |
| `outbox.unpublished` grows | Local NATS down or relay stopped | `make logs S=node-a`, `make logs S=nats-a` |
| Peer shows pending messages that never drain | Pair link cut or peer down | `make link A=a B=b` / `make heal H=a`; check the peer's `/healthz` |
| Rows in `dead_letters` | Invalid envelope, wrong origin/target, unknown type (no handler yet), clock drift > 1 min | Read `reason`; fix the sender or add the handler; check clocks (NTP) |
| Added a peer but no exchange | NATS permissions built from `PEERS` at start | Update `PEERS` everywhere and restart NATS and node |
| Integration tests refuse to run | They target the dev DB | They use `saga_test`; check the test database URL |
| Web shows data but other hospitals never see it | Screen still on mock (network, workflows, assistant) | See [Front-end 01](../Front-end/01-surfaces-and-routes.md) |
| 403 `second_factor_required` | Session without second factor | Complete the second factor at sign-in |
