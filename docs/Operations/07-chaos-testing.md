# Chaos testing

SAGA is tested by breaking it. Faults are injected with [Pumba](https://github.com/alexei-led/pumba) (`gaiaadm/pumba:0.11.4`, `netem` through `pumba-alpine-nettools`) into the real containers of a hospital, on the dev stack and on the live VPS network. Each scenario injects one fault, checks the network's reaction automatically, waits for the fault to end and checks that everything healed. Code: [`saga-core/deploy/chaos`](https://github.com/Saga-comic-sans/saga-core/tree/master/deploy/chaos), [`deploy/recovery`](https://github.com/Saga-comic-sans/saga-core/tree/master/deploy/recovery), Go chaos suite `backend/test/chaos`.

## How a scenario runs

```mermaid
sequenceDiagram
    autonumber
    participant OP as chaos.sh / demo.sh
    participant PB as Pumba (inside the hospital)
    participant H as target container
    participant NET as every hospital's /healthz + PD /status

    OP->>NET: preflight: all hospitals ok, every link up, PD leader known
    OP->>NET: overview table "before"
    OP->>PB: start fault in background (netem / stop / pause / kill)
    PB->>H: inject
    loop check with timeout
        OP->>NET: expected degraded behaviour?
    end
    OP->>NET: overview table "during"
    PB-->>H: fault ends (duration elapsed, container restarted)
    loop check with timeout
        OP->>NET: healed? queues drained? exactly once?
    end
    OP->>NET: overview table "after" · ✔ or ✖ on the scorecard
```

Targets: `CHAOS_TARGET=compose` (dev stack) or `CHAOS_TARGET=incus` (VPS: Pumba runs inside each `hosp-x` against its Docker).

```bash
deploy/chaos/chaos.sh list                 # scenarios and arguments
deploy/chaos/chaos.sh uplink-cut b 2m      # one scenario
deploy/chaos/chaos.sh all                  # the safe set, in demo order
deploy/chaos/demo.sh                       # narrated 7-act demo, Enter between steps
deploy/chaos/demo.sh --auto 8              # unattended, 8 s between steps
```

## Scenarios

| Scenario | Fault (Pumba) | Automatic checks |
|---|---|---|
| `uplink-cut [b] [2m]` | `netem loss 100%` on the hospital's `uplink` | Peers see it unreachable · it keeps working locally (DB + own NATS ok) · every hospital healthy after · the send queued during the cut arrives **exactly once** |
| `bad-network [delay\|loss\|corrupt] [90s]` | `netem delay 800ms jitter 300ms`, or `loss 20%`, or `corrupt 5%` on two uplinks | A send arrives through the degraded link · PD leader stable · every hospital healthy after |
| `pd-leader-kill [20s]` | `stop --time 0 --restart` on the leader's `pd` | Another PD becomes leader · the killed PD restarts and catches up · every hospital healthy |
| `pd-quorum-loss [90s]` | `stop` two of three PD voters | Nodes serve from cached membership (`cluster.source = cache`) · **messaging continues without quorum** · PD has a leader again and nodes are back on PD |
| `db-pause [c] [60s]` | `pause` the hospital's `postgres` | Hospital reports its DB unavailable · outbox drains after thaw · every hospital healthy |
| `backup-agent-down [a] [60s]` | `stop --restart` the `backup` agent on one of the owner's replicas | Owner queues for the missing replica (lag rises) · replica catches up in order · files on it are encrypted |
| `add-node [d] [name city lat lng]` | (VPS) a new hospital is created, signed on the laptop, admitted | Up and healthy · PD admitted it as a learner · every hospital reaches it and it reaches every hospital · it reads membership from PD · its encrypted backups placed on 2 peers |

### Destructive drills (not in `all`)

| Drill | Command | Proves |
|---|---|---|
| Restore | `deploy/recovery/drill-restore.sh node-b` (`make drill-restore`) | Known rows written and safe → Postgres, PD, NATS, backups and certificates **destroyed** → old intermediate revoked → re-admitted → restored: row count and checksum equal, node approved and alive, a ping from node-a processed |
| Decommission | `deploy/recovery/drill-decommission.sh <node> <new-owner>` | Member removed and revoked everywhere, ownership transfer applied once on every node, every owner back to RF backup copies with no lag |
| PD quorum loss for good | `deploy/recovery/drill-pd-quorum.sh node-a` | Two voters destroyed, nodes keep messaging from cache, `pd recover` on the survivor, others rejoin as learners and are promoted, members and revocations unchanged |

## The live demo: seven acts

`deploy/chaos/demo.sh` plays the scenarios as narrated acts with a live event feed and a network table before, during and after each act.

```mermaid
flowchart LR
    P["Preflight<br/>all green"] --> A1["1 · Oran loses<br/>its internet"]
    A1 --> A2["2 · PD leader<br/>crashes"]
    A2 --> A3["3 · PD loses<br/>its majority"]
    A3 --> A4["4 · Slow, unreliable<br/>network"]
    A4 --> A5["5 · A database<br/>freezes"]
    A5 --> A6["6 · A backup replica<br/>goes away"]
    A6 --> A7["7 · Tlemcen joins<br/>the network"]
    A7 --> S["Scorecard ✔ / ✖"]
```

| Act | What happens | What the audience sees |
|---|---|---|
| 1 | Oran's uplink cut 60 s (`netem` 100 % loss) | Algiers' network page: Oran offline. Oran's local door: still works. After: Oran online, the message sent meanwhile arrives once |
| 2 | PD leader stopped | Consoles unaffected; feed shows `PD leader: X → Y` |
| 3 | Two of three PD voters stopped | Patients, records and requests keep working; feed: "keeps running on its cached member list" |
| 4 | Algiers and Oran get 800 ms ± 300 ms | Slower, nothing breaks, same leader |
| 5 | Constantine's Postgres frozen 45 s | Its console errors, the others are fine; it recovers and drains |
| 6 | One of Algiers' backup replicas stopped | Algiers keeps archiving; replica catches up in order; the replica cannot read Algiers' files |
| 7 | Tlemcen created, signed on the laptop, started | Appears on every network map, links to every hospital, backups on two peers |

Each act starts from a healthy network; an Incus snapshot of every hospital taken before the session is the fallback.

## Extended scenario catalogue

Beyond the seven acts, these scenarios are part of the demo plan and the Go chaos suite:

| Scenario | Fault | Pass condition |
|---|---|---|
| Identity: only certified hospitals talk | Connect to a hospital's NATS with a certificate from another root; use node-b's certificate to read node-c's consumer | Both refused (TLS error / permission violation) |
| Oran burns down | `incus delete --force hosp-b`, then full recovery (§12 of the [design](../Architecture/10-distributed-system-design.md#12-recovery)) | Row count and checksum equal, pings sent while it was gone arrive, old certificate refused |
| A hospital leaves | `POST /members/node-d/decommission {"new_owner":"node-a"}` | Revoked everywhere, ownership moved once, backups back to 2 copies |
| Messages about to expire | Short `STREAM_MAX_AGE`, cut a hospital past 80 % of it | Retention alert in `/healthz`; expired sends listed in `outbox_expired` |
| Encrypted at rest | Inspect a WAL file on a replica | Starts with `age-encryption.org/v1`; `.sig.json` names the owner |

## Coverage map

```mermaid
flowchart TB
    subgraph Layers
        PKI["PKI / mTLS"]
        PD["PD / Raft"]
        JS["NATS JetStream"]
        DB["Postgres / outbox"]
        BK["Backups"]
        REC["Recovery"]
        NET["Network / uplink"]
    end
    S1["uplink-cut"] --> NET & JS
    S2["bad-network"] --> NET & PD & PKI
    S3["pd-leader-kill"] --> PD
    S4["pd-quorum-loss"] --> PD & JS
    S5["db-pause"] --> DB & BK
    S6["backup-agent-down"] --> BK
    S7["add-node"] --> PKI & PD & JS & BK
    S8["drill-restore"] --> REC & BK & PKI & PD
    S9["drill-decommission"] --> PD & BK & PKI
    S10["drill-pd-quorum"] --> PD & REC
```
