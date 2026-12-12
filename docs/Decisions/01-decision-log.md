# Decision log

## Product decisions

| ID | Date | Decision | Rationale |
|---|---|---|---|
| D-01 | 2026-12-10 | Model modules on who creates and owns information, not on buildings or the legal org chart | Buildings are physical; the legal structure is administrative only |
| D-02 | 2026-12-10 | Reference hospital: EPH | Only type with a documented legal structure (arrêté 20 Dec 2009); most representative |
| D-03 | 2026-12-11 | One set of abstract primitives; an inter-hospital exchange is the same Request as an internal one, addressed to a Peer | Covers all 24 documented cases with one lifecycle and one screen |
| D-04 | 2026-12-11 | Shared resources with an owner unit, not per-department data stores | Same admission number across services; transfers pull identity, stay and entries together |
| D-05 | 2026-12-11 | Custom tables are templates over Entry, local only; no runtime SQL tables | Keeps versioning, audit and sync; exchange needs fixed shared types |
| D-06 | 2026-12-11 | Departments are module presets; one generic Care ward module for all clinical services | Services behave alike; a new service is configuration |
| D-07 | 2026-12-11 | Every share carries a legal basis; every refusal carries a reason | Loi 18-11 / 18-07; 2026 transfer note |
| D-08 | 2026-12-11 | PRD stays technology-neutral; technical choices go in this log as TD-## | Technology can change without reopening requirements |
| D-09 | 2026-12-11 | Organ transplant matching out of scope | Not operational in Algeria |
| D-10 | 2026-12-11 | Product name: **SAGA**; visual identity v1.0 | Team identity; the mark's four tiles and gaps express the peer network |
| D-11 | 2026-12-11 | ~~Six clinical status colours~~ → **revised by D-13**: status = dot + label; green healthy, Ink needs attention, Slate neutral, Alert red clinical risk | Visual identity v1.1 |
| D-12 | 2026-12-11 | Requests are **user-defined workflows** built in a builder and published to the network; the documented cases ship as starter workflows | UI workflow builder; hospitals adapt rules (danger levels, targets, escalation) without code |
| D-13 | 2026-12-11 | Visual identity **v1.1**: Green `#00D084` only accent, new neutrals, Alert red `#C10007` for clinical risk only, glass for floating surfaces | Matches the app screens |
| D-14 | 2026-12-11 | Users work in a **department context**; patient list, schema, resources and analytics are per department | UI department switcher |
| D-15 | 2026-12-11 | Custom **columns** on the department patient schema, with an explicit "share with network" flag | UI Add column; minimisation by default |
| D-16 | 2026-12-11 | Record sharing with another hospital is **read-only, with purpose and expiry** → **revised by D-27**: the share sends a copy that the receiver owns and may edit locally; its edits never change the sender's record and are not sent back unless it makes a new send. Purpose and expiry stay | UI patient record activity; Loi 18-07 minimisation; ADR-005 |
| D-17 | 2026-12-11 | Item merged into Resource (unit or quantity tracking) | UI shows one Resources table for beds, equipment, blood and pharmacy |
| D-18 | 2026-12-11 | Keep the **assistant**, running on the node only, answering from node data with cited sources, every patient lookup audited | Built in `saga-core/web`; brief forbids sending patient data to AI tools |
| D-19 | 2026-12-11 | ~~**Single-writer ownership**: each record's home hospital alone accepts and orders its changes; others hold read-only replicas. Majority agreement (Raft) only for network metadata~~ → **superseded by D-27** | `saga-core/docs/architecture.md`: a partitioned hospital must keep writing |
| D-20 | 2026-12-11 | Hospitals join with a certificate signed by the network's trust root; staff join a node with an invite code and a security key | `saga-core` ADR-001…003; built `/join` |
| D-21 | 2026-12-11 | Escalation target chosen per workflow: network coordinator, director of the hospital, or regional health office | Built workflow builder |
| D-22 | 2026-12-11 | Demo departments fixed: Cardiology, Emergency, Intensive care, Pediatrics, Maternity, Surgery, Oncology | Built front-end |
| D-23 | 2026-12-11 | **Configurable staff roles** (Role with permissions) are the target model; the front-end's fixed role list and network-admin flag are temporary. Roles editor, permissions and department assignment come after the web app is wired to the node API | Team: current focus is API integration |
| D-24 | 2026-12-11 | The share dialog asks for a **purpose** and an **expiry date** (default 7 days) | FR-REC-009; Loi 18-07 minimisation |
| D-25 | 2026-12-11 | **Hospitals voting on a record** (multi-hospital agreement on one patient record) is wanted for a later demo, but out of scope now; D-27 (no replicas) is the model | Team; NG-10 |
| D-26 | 2026-12-11 | Starter workflow WF-016 becomes **Maternal or newborn transfer** (in utero or neonatal transfer to a higher-level unit); organ donor coordination removed | D-09 (transplant out of scope); documented case: 2025 perinatal protocol |
| D-27 | 2026-12-11 | **No replicas** (supersedes D-19): a hospital never stores another hospital's records. Data crosses hospitals as a **live read** (shown, not stored; "unavailable" when the peer is down) or a **targeted send** (queued until the receiver is online, then stored by the receiver as its own with `origin_peer_id`). A shared record reaches another hospital by a send; later changes travel only by another send. The receiver owns what it received and may change it like any of its rows; its changes stay local unless it sends them (revises D-16). `version` is local; no `last_synced_at`, `sync_state` or home-peer write rule | `saga-core` ADR-005: replicas need cross-node version checks, conflict handling and break local foreign keys |
| D-28 | 2026-12-11 | **One node id format** everywhere: `node-a`, `node-b`, `node-c` (`NODE_ID`); demo ids like `node-03` and `hospital_a` retired | ADR-005 |

## Technical decisions

Full records live in [`saga-core/docs/adr/`](https://github.com/Saga-comic-sans/saga-core/tree/master/docs/adr). TD-## numbers index them here.

| ID | Date | Decision | Source | State |
|---|---|---|---|---|
| TD-01 | 2026-12-11 | Offline root CA; one name-constrained intermediate CA per node; 30-day service certificates (`grpc`, `nats`, `pd`, `backup`) with DNS and SPIFFE names | ADR-001 | Dev hierarchy built; renewal planned |
| TD-02 | 2026-12-11 | Signing a node's intermediate is the approval to join; the PD leader re-verifies the chain (auto-approval) | ADR-002 | Built (#29) |
| TD-03 | 2026-12-11 | Seeds delivered in the admission bundle (`seeds.json`) or `PD_SEEDS`; DNS `_pd._tcp` fallback not built | ADR-003 | Built (#29) |
| TD-04 | 2026-12-11 | Direct connections with firewall allowlists by default; WireGuard optional (NAT, hidden ports); Headscale if no port can open | ADR-004 | Planned |
| TD-05 | 2026-12-11 | No replicas; live reads over gRPC, targeted sends over NATS; one node id format; `peers` is a local projection of PD membership | ADR-005 (D-27, D-28) | Built (migration 00012) |
| TD-06 | 2026-12-11 | **Direct NATS mesh**: one standalone JetStream server per node, stream `OUT_<NODE>`, subjects `saga.<from>.to.<to>.<type>`, durable consumer `to-<peer>` created by the sender; `verify_and_map` permissions; no hub, leaf or cluster (replaces the earlier hub + leaf scaffold) | `nats-architecture.md`, PR #35 | Built |
| TD-07 | 2026-12-11 | Transactional outbox + relay (LISTEN/NOTIFY, 30 s tick, ordered, advisory lock) and idempotent inbox; poison messages to `dead_letters` after 5 deliveries | `events.md`, PRs #27, #35 | Built |
| TD-08 | 2026-12-11 | Hybrid logical clock (48 bits ms + 16 bits counter), max drift 1 min, seeded from outbox/inbox | `events.md` | Built |
| TD-09 | 2026-12-11 | Raft (`go.etcd.io/raft/v3`) only for PD metadata; 3 or 5 voters, rest learners; never 2 voters | `service-discovery.md` | Built (#33, #29) |
| TD-10 | 2026-12-11 | Stack: Go 1.27, PostgreSQL 16, goose, sqlc on pgx/v5, oapi-codegen, gRPC/buf; Vite + React 19 SPA (not Next.js), TanStack Router and Query, Tailwind v4 | `architecture.md`, `guides/` | Built |
| TD-11 | 2026-12-11 | The OpenAPI spec is the single HTTP contract; Go models and web types are generated from it | `guides/contracts.md` | Built |
| TD-12 | 2026-12-12 | Backups: own agent (`saga-backup`), WAL archive + `pg_basebackup`, age-encrypted and signed, pushed over gRPC to RF peers by rendezvous placement; PD holds placement only (pgBackRest/WAL-G not used) | `backups.md` | Built (#31) |
| TD-13 | 2026-12-12 | Nodes take membership from PD (watch + disk cache + reconciler); static `PEERS` only for tests | `service-discovery.md` | Built (#30) |
| TD-14 | 2026-12-12 | NATS peer permissions follow PD by rewriting a users file and reloading NATS (not auth callout) | ADR-006 | Built (#30) |
| TD-15 | 2026-12-12 | Recovery: rejoin before restore; revoke only the old intermediate; re-admit under the same id; `saga-restore` picks a verified chain across replicas | `recovery.md` | Built (#32) |
