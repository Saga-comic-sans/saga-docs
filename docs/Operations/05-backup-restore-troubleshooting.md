# Backup, restore and troubleshooting

Sources: `saga-core/docs/backups.md`, `recovery.md`, `service-discovery.md`. Nothing here is a central store: each hospital's backups live, encrypted, on two other hospitals.

## What is backed up

| | Base backup | WAL segment |
|---|---|---|
| What | Full copy of the hospital's database at one moment | Every change since, in 16 MB files |
| Made by | `pg_basebackup`, daily (and on demand) | Postgres `archive_command`, about every minute |
| Alone | The database at backup time | Nothing; replayed on top of a base |

`base (02:00) + WAL until 13:59 = the database as of 13:59`. Base backups keep replay short; WAL keeps a loss to about a minute.

## How it works

| Piece | Behaviour |
|---|---|
| `archive_command = 'saga-backup push %p %f'` | Copies each finished WAL file to a local queue and fsyncs it. Never touches the network, so archiving keeps working with every peer down |
| Backup agent (`backup-<h>`) | Encrypts each file with the hospital's age **public** key, signs it with its `backup` certificate, pushes it to its replicas, stores other hospitals' backups. Never holds the age private key |
| Placement | Rendezvous hashing over approved PD members: each hospital's backups go to `RF` others (default 2), avoiding two in the same city; every node computes the same answer |
| Safety | A file is safe once `W` replicas acked it (default 1). Replicas check sender, placement, checksum, signature, WAL continuity and quota, and fsync before acking |
| Re-replication | When a member joins, leaves or stays down longer than 24 h, copies move to the new replicas; an old copy is deleted only after the new one confirms |
| Retention | Last 3 base backups and the WAL after the oldest of them |
| PD | Stores placement and progress reports (`GET :7080/backups`), never backup data |

Settings live in PD (`backup.default_rf`, `write_quorum`, `keep_base`, `down_grace`, `diverse`), changed with `PUT /config/backup.<key>` on the PD admin port (admin certificate).

## Recovery of a destroyed hospital

Example: node-b's disk dies at 14:00; its backups live on node-c and node-d.

1. **Automatically:** node-b's lease expires and PD shows it **down**. It stays a member, and node-a and node-c keep messages for it in their streams (30 days).
2. **Revoke the old certificate:** `POST /members/node-b/revoke-intermediate` on any PD. Only the old intermediate is revoked; queued messages survive.
3. **Re-admit:** on the new server `node-csr`; offline `sign-node` (same node id, **same age key**); `node-install`; `issue`.
4. **Recover:** `make recover NODE=node-b`:
   - starts only PD and the backup agent; node-b's PD rejoins (as a learner, then promoted) and learns its placement;
   - `saga-restore` lists node-c and node-d, verifies every file, picks the newest valid base and the longest unbroken WAL chain (taking each file from whichever replica has a valid copy), fetches, decrypts with the offline age key (piped in, never stored), replays and promotes;
   - starts the rest; peers deliver what node-b missed.
5. **Report:** base used, last WAL segment, time of the last transaction, files rejected and why.

**Lost:** transactions after the last WAL segment that reached a replica (about a minute), and sends node-b had queued but peers had not pulled. Nothing addressed to node-b.

`saga-restore` options: `--target-time` (point in time), `--dry-run` (verify and report only), `--members <file>` (placement when PD is unreachable).

## Drills

| Command | Proves |
|---|---|
| `make drill-restore NODE=node-b` | Destroy, re-admit, recover; data checksum equal; ping from node-a received |
| `make drill-decommission NODE=… NEW_OWNER=node-a` | Removal and revocation everywhere, ownership transfer applied once, every owner back to RF copies |
| `make drill-pd-quorum SURVIVOR=node-a` | Two PD voters lost for good; `pd recover` on the third; others rejoin; members and revocations intact; messaging continues meanwhile |

They destroy dev state: run them before a release, not nightly.

## Health

| Endpoint | Shows |
|---|---|
| Node `GET :808x/healthz` (`make status`) | DB, NATS, `OUT_` stream, each peer (reachable, pending), outbox, `cluster.source` (`pd` / `cache`) and age, `retention` per peer (oldest pending age, alert, expired) |
| Backup agent `GET :918x/healthz` | Queue size, oldest unsafe file, last base backup, lag and last error per replica, under-replication, quota rejections |
| PD `GET :708x/status`, `/members`, `/backups` | Raft role, voters, learners, members with `down`, backup reports |

## Troubleshooting

| Symptom | Likely cause | Check / fix |
|---|---|---|
| `make up` hangs or containers restart | VM too small for the stack | Give Docker 4 CPUs / 8 GB |
| NATS refuses the backend (TLS error) | Certificates missing or expired | `make certs-list`; `make certs` or `make certs-renew` |
| `cluster.source = cache` | Local PD down or without quorum | Exchange continues; check PD `/status` on the voters |
| A peer joined but no exchange | Reconciler not run yet, or PD lacks the member | Node `/healthz` `cluster`; PD `/members`; reconcile runs within 15 s |
| Backup agent restarting, "malformed recipient" | Missing or wrong `backup.pub` | `pki.sh backup-key <node>` (dev) |
| Postgres `failed_count` grows in `pg_stat_archiver` | `saga-backup push` failing | `docker logs saga-postgres-<h>` |
| Backup `lag` grows for one replica | Replica down or over quota | Agent `/healthz` `replicas.<node>.last_error`, `rejections` |
| Migration error "already exists" after pulling | Dev DB recorded an old migration number | `make clean && make up`, then `make seed H=a\|b\|c` |
| `outbox.unpublished` grows | Local NATS down or relay stopped | `make logs S=node-a`, `make logs S=nats-a` |
| Rows in `dead_letters` | Invalid envelope, wrong origin/target, unknown type, clock drift > 1 min | Read `reason`; fix the sender or add the handler; check NTP |
| `retention.<peer>.alert` | A peer has not consumed for ~24 days | Bring the peer back before 30 days, or handle the expired sends |
| 403 `second_factor_required` | Session without second factor | Complete the second factor at sign-in |
