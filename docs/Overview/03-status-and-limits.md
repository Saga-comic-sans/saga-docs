# Status and limits

**As of 2026-12-11 (PRD v0.6, `saga-core` at `2e7feca`).**

**Current focus:** back-end for workflows and the assistant, then receiving handlers for product events (shares, runs, access requests) so hospitals exchange real data over the mesh. Configurable roles and permissions follow (D-23).

## Done

| Item | Where |
|---|---|
| Domain research: internal hospital operations | [Research 02](../Research/02-hospital-internal-operations.md) |
| Domain research: inter-establishment communication (24 cases) | [Research 03](../Research/03-hospital-ecosystem-communication.md) |
| Product requirements (PRD v0.6) | [PRD](../../PRD.md) |
| Data model v4 (no replicas), module catalogue, FHIR mapping | [Data model](../Architecture/04-data-model.md) |
| Patient journeys | [Journeys](../Architecture/03-patient-journeys.md) |
| Visual identity v1.1 (green), logos, status, self-hosted fonts | [Brand](../Brand/00-README.md) |
| UI design (Figma `saga-devfest`) | [PRD §13](../../PRD.md) |
| Front-end (Vite + React): sign-in, join, Patients, record, Resources, Analytics, Network, Workflows and builder, Assistant, Settings; EN/FR/AR (RTL); phones and tablets | [Front-end](../Front-end/00-README.md) |
| Node API on PostgreSQL: identity (sessions, second factor, invites), platform (hospitals, settings, hash-chained audit, SSE), patients, records, shares, access requests, resources and loans, notifications, search, analytics | [API reference](../Back-end/02-api-reference.md) |
| Web wired to the node for auth, settings, patients, record, resources, analytics, search, notifications | [Front-end 01](../Front-end/01-surfaces-and-routes.md) |
| No-replica schema, one node id format, static `PEERS` (ADR-005) | [Architecture 07](../Architecture/07-consensus-and-shared-file.md) |
| Event envelope, transactional outbox, relay, inbox, hybrid logical clock | [Back-end 04](../Back-end/04-sync-and-consensus.md) |
| Direct NATS mesh: standalone JetStream per node over mTLS, `verify_and_map`, `OUT_<NODE>` streams, peer consumers, dead letters | [Back-end 04](../Back-end/04-sync-and-consensus.md) |
| Dev PKI (offline root, per-node intermediate, 30-day service certs) and `mtls` package | [Architecture 05](../Architecture/05-security.md) |
| Docker Compose for 3 hospitals with outage drills; integration and chaos tests | [Operations](../Operations/00-README.md) |
| Product decisions D-01…D-28; technical decisions TD-01…TD-12 | [Decision log](../Decisions/01-decision-log.md) |

## Not built yet

| Item | Effect today |
|---|---|
| Workflows and assistant API | Those screens and the network map run on browser mock data |
| Receiving handlers for product events | Only `ping` crosses hospitals; other types are dead-lettered |
| gRPC live reads | Another hospital's record cannot be read live |
| PD (Raft), discovery, leases, revocation list, join | Membership is static `PEERS`; adding a node needs a restart |
| Certificate renewal, firewall automation, WireGuard | Manual (`make certs-renew`) or absent |
| Backups, encryption at rest | None |
| Configurable roles (D-23) | Fixed role list and admin flag |

## Known limits of the design

- Reading another hospital's data needs that hospital online, unless the data was sent earlier (D-27).
- The direct mesh grows quadratically; revisit the hub-plus-leaf alternative beyond about 5–6 hospitals.
- Sends to a hospital offline longer than 30 days expire on the sender.

## Known limits of the research

- Field evidence is mostly 2016–2023 student theses covering a handful of hospitals.
- Operating theatre, ICU, lab and radiology workflows have almost no Algerian source.
- Official forms found: only the 2006 evacuation forms, the 2014 carnet de santé and the 2025 perinatal protocol. Other form fields are assumptions.
- Who may correct recorded entries is undocumented.
- The 27 Oct 2026 transfer note and the DME deadline are known only from press.
- joradp.dz and sante.gov.dz were unreachable during research; many items rest on press or search snippets.
