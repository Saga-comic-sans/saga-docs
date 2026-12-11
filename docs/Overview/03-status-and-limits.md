# Status and limits

**As of 2026-12-11 (PRD v0.5).**

**Current focus:** wire the web app (`saga-core/web`) to the node API. Configurable roles, permissions and department assignment come next (D-23).

## Done

| Item | Where |
|---|---|
| Domain research: internal hospital operations | [Research 02](../Research/02-hospital-internal-operations.md) |
| Domain research: inter-establishment communication (24 cases) | [Research 03](../Research/03-hospital-ecosystem-communication.md) |
| Product requirements (PRD v0.1) | [PRD](../../PRD.md) |
| Data model, module catalogue, FHIR mapping | [Data model](../Architecture/04-data-model.md) |
| Patient journeys | [Journeys](../Architecture/03-patient-journeys.md) |
| Visual identity v1.1 (green), logos, status, self-hosted fonts | [Brand](../Brand/00-README.md) |
| UI design (Figma `saga-devfest`): Patients, Add column, ⌘K, Patient record, Resources, Analytics, Network, Workflows, Workflow builder, Settings | [PRD §13](../../PRD.md) |
| Data model v2 aligned with the UI | [Data model](../Architecture/04-data-model.md) |
| Front-end built (Vite + React, mock data in the browser): sign-in, join, Patients, record, Resources, Analytics, Network, Workflows and builder, Assistant, Settings; EN/FR/AR (RTL); phones and tablets | `Saga-comic-sans/saga-core` `web/` |
| Architecture and stack scaffolding: Go node, PostgreSQL, NATS JetStream leaf + hub over mTLS, PD (Raft, metadata only), dev PKI, Docker Compose for 3 hospitals | `saga-core/docs/architecture.md` |
| Data model v3 aligned with the built front-end | [Data model](../Architecture/04-data-model.md) |
| Product decisions D-01…D-22 | [Decision log](../Decisions/01-decision-log.md) |

## Not done (empty pages)

- Front-end not wired to the node API (runs on mock data).
- Back-end business logic: outbox/inbox, consumers, gRPC services, Raft (scaffolding only).
- Screens not built: hospital setup and department presets, roles editor, admission, emergency, lab, pharmacy, radiology, surgery, maternity, public-health reports, templates and view builder (PRD Q-10).

- Technical decisions doc in this repo (the stack is chosen in `saga-core`; see its ADRs).
- Architecture: system overview, component wiring, security audit, network, consensus, hardware, production target.
- All back-end, front-end and operations pages.
- Diagrams.

## Known limits of the research

- Field evidence is mostly 2016–2023 student theses covering a handful of hospitals.
- Operating theatre, ICU, lab and radiology workflows have almost no Algerian source.
- Official forms found: only the 2006 evacuation forms, the 2014 carnet de santé and the 2025 perinatal protocol. Other form fields are assumptions.
- Who may correct recorded entries is undocumented.
- The 27 Oct 2026 transfer note and the DME deadline are known only from press.
- joradp.dz and sante.gov.dz were unreachable during research; many items rest on press or search snippets.
