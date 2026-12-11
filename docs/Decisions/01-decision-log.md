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
| D-11 | 2026-12-11 | Clinical status colours separate from brand red, always with icon and label | Brand red marks the local node; red-as-alarm must never be confused with branding |

## Technical decisions

None yet.
