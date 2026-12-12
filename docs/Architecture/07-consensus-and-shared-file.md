# Consensus and shared file

How hospitals agree, and how a patient's information reaches another hospital. This page replaces the earlier **single-writer replica** model (D-19) with the **no-replica** model of [ADR-005](https://github.com/Saga-comic-sans/saga-core/blob/master/docs/adr/005-no-replicas-targeted-sends.md) (decision D-27).

## What changed and why

| Before (D-19, data model v3) | Now (D-27, ADR-005) |
|---|---|
| Every record has a `home_peer_id`; others hold read-only **replicas** | No replicas. A node stores only its own rows |
| Replicas carry `last_synced_at`, `sync_state`, a cross-node `version`, `hlc` | Gone. `version` is a local optimistic-locking counter only |
| Corrections proposed to the home peer, committed in arrival order | No cross-node writes to the same row. A hospital that received data owns its copy and may edit it locally; to change the sender's record it asks the sender (a workflow run) |
| Reading another hospital's record falls back to the local replica | Live read over gRPC; if the peer is down the data is shown as **unavailable**, unless it was explicitly **sent** earlier |
| Three node id formats (`hospital_a`, `node-03`, `node-a`) | One: `node-a` |

**Why:** keeping replicas consistent needs version checks between nodes, conflict handling and reconciliation, and replica rows break local foreign keys (a copied patient points at another node's staff and departments). Two explicit kinds of exchange are simpler and still meet the brief.

## Where agreement is used

| State | Who decides | Mechanism |
|---|---|---|
| A hospital's own records | That hospital alone | One Postgres transaction (CP inside the hospital) |
| Data received from another hospital | The receiver, as its own row | Inbox + apply in one transaction; `origin_peer_id` = sender |
| Network membership, addresses, revocation, leases, backup placement | A majority of PD voters | Raft (PD) |

There is **no consensus protocol for patient data**. Raft fits metadata because it changes rarely and can wait for a majority. It does not fit patient data: a partitioned hospital would be in the minority and unable to write, which breaks the offline requirement.

## The shared file, without replicas

The brief asks that "a hospital going down must leave surviving hospitals able to retrieve the protected information they are authorised to use". With no replicas this is met by **sends**:

| Product action | Exchange | What the receiver holds |
|---|---|---|
| Share a record with a hospital (purpose, expiry) | Send `share.granted` to that peer | The shared content, stored as its own, `origin_peer_id` = sender |
| New signed version of a shared record | Send `record.version_committed` to peers with an active share | The new version |
| Revoke a share | Send `share.revoked` | Receiver stops showing it |
| Transfer or referral (workflow run) | Send `run.created` with the required data | The run and its data |
| Look at a patient held elsewhere, no share | gRPC live read (needs a share or legal basis) | Nothing; shown only |
| Request access (⌘K) | Send `access.requested`; answer `access.answered` | The request; then a share if granted |

So a doctor at hospital C can still read a discharge summary from hospital A while A is down **if A sent it to C** (by sharing it or attaching it to a run). What was never sent is unavailable while A is down.

## Rules that follow

1. Each node writes only its own rows. Received data is stored as the receiver's row with `origin_peer_id`; `NULL` means created here.
2. References in received data to another node's staff or departments are stored as text (names, labels), never as foreign keys, so every foreign key stays local and valid.
3. Unique keys are split: `mrn` and workflow `code` are unique among local rows (`origin_peer_id IS NULL`) and per sender for received rows.
4. Later changes on the sender are not propagated unless the sender makes another send. The UI shows when the received copy was received and from whom.
5. The receiver may change what it received like any of its rows (ADR-005; D-27 revises D-16). Its changes stay local: they never alter the sender's record and are not sent back unless it makes a new send. Share purpose and expiry still apply.
6. A disputed identity (same NIN, different data) is flagged for a human merge; nothing merges automatically.

## Ordering and time

- Events carry a **hybrid logical clock** (`hlc`): 48 bits of Unix milliseconds + 16 bits logical counter, monotonic even if the wall clock goes back; a remote clock more than 1 minute ahead is refused.
- The node seeds its clock at startup from the highest `hlc` in `outbox` and `inbox`.
- Order is per sender and by emit time; receivers must not rely on strict order across aggregates.

## Hospitals voting on a record

Multi-hospital agreement on one patient record is wanted for a later demo but out of scope now (D-25, NG-10). If it comes back, it will be an explicit workflow (a run with responses), not a replication protocol.

## Open questions

| # | Question | Source |
|---|---|---|
| 1 | A use case may need another node's data while it is offline (emergency history): consider an explicit, time-limited copy made by a send | ADR-005 "When to revisit" |
| 2 | `workflow_runs` received from another node reference a workflow defined only on the sender; decide how received runs refer to it | nats-architecture open question 3 |
| 3 | Product events other than `ping` have no receiving handler yet; they are dead-lettered as unknown types | nats-architecture open question 5 |
