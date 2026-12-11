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
| D-16 | 2026-12-11 | Record sharing with another hospital is **read-only, with purpose and expiry** | UI patient record activity; Loi 18-07 minimisation |
| D-17 | 2026-12-11 | Item merged into Resource (unit or quantity tracking) | UI shows one Resources table for beds, equipment, blood and pharmacy |
| D-18 | 2026-12-11 | Keep the **assistant**, running on the node only, answering from node data with cited sources, every patient lookup audited | Built in `saga-core/web`; brief forbids sending patient data to AI tools |
| D-19 | 2026-12-11 | **Single-writer ownership**: each record's home hospital alone accepts and orders its changes; others hold read-only replicas. Majority agreement (Raft) only for network metadata | `saga-core/docs/architecture.md`: a partitioned hospital must keep writing |
| D-20 | 2026-12-11 | Hospitals join with a certificate signed by the network's trust root; staff join a node with an invite code and a security key | `saga-core` ADR-001…003; built `/join` |
| D-21 | 2026-12-11 | Escalation target chosen per workflow: network coordinator, director of the hospital, or regional health office | Built workflow builder |
| D-22 | 2026-12-11 | Demo departments fixed: Cardiology, Emergency, Intensive care, Pediatrics, Maternity, Surgery, Oncology | Built front-end |
| D-23 | 2026-12-11 | **Configurable staff roles** (Role with permissions) are the target model; the front-end's fixed role list and network-admin flag are temporary. Roles editor, permissions and department assignment come after the web app is wired to the node API | Team: current focus is API integration |
| D-24 | 2026-12-11 | The share dialog asks for a **purpose** and an **expiry date** (default 7 days) | FR-REC-009; Loi 18-07 minimisation |
| D-25 | 2026-12-11 | **Hospitals voting on a record** (multi-hospital agreement on one patient record) is wanted for a later demo, but out of scope now; D-19 single-writer stays the model | Team; NG-10 |
| D-26 | 2026-12-11 | Starter workflow WF-016 becomes **Maternal or newborn transfer** (in utero or neonatal transfer to a higher-level unit); organ donor coordination removed | D-09 (transplant out of scope); documented case: 2025 perinatal protocol |

## Technical decisions

Recorded in `saga-core/docs/adr/` (ADR-001 offline root CA with one intermediate per node, ADR-002 certificate-based auto-approval, ADR-003 seeds in the provisioning bundle, ADR-004 WireGuard optional).
