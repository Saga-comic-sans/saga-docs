# PRD — SAGA: Resilient, Pluggable Hospital Information System and Peer Hospital Network (Algeria)

| Field | Value |
|---|---|
| Product | **SAGA** (D-10). Code: `Saga-comic-sans/saga-core`. Docs: `Saga-comic-sans/saga-docs`. Visual identity: `docs/Brand/` |
| Document status | **DRAFT v0.5, for team review** |
| Owner | Product lead: TBD · Tech lead: TBD |
| Approvers | Whole team (sign-off table in §20) |
| Created / updated | 2026-12-11 |
| Context | DevFest Algiers 2026, **Challenge 01: "Resilient Hospital Infrastructure for Algeria"** (track: Healthcare Technology & Distributed Systems) |
| Related docs | This PRD is the **what and why**, technology-neutral (D-08). Entity fields, module manifests and FHIR mapping: [`docs/Architecture/04-data-model.md`](docs/Architecture/04-data-model.md). The **how** (stack, consensus protocol, sync, deployment): `docs/technical-decisions.md` (to write, TD-##). Built front-end and architecture: `saga-core` (`web/`, `docs/architecture.md`). Domain research: [`reports/Algerian hospital internal operations.md`](reports/Algerian%20hospital%20internal%20operations.md), [`reports/Algerian hospital ecosystem communication.md`](reports/Algerian%20hospital%20ecosystem%20communication.md). |

**How to read this document**

- Requirement IDs are stable and are never renumbered:
  - `US-#` user story
  - `FR-<AREA>-###` functional requirement
  - `NFR-<CAT>-###` non-functional requirement
  - `SC-###` success criterion
  - `AC-…` acceptance criterion
  - `Q-##` open question
  - `D-##` product decision
  - `R-##` risk
  - `A-##` assumption · `C-##` constraint
  - Technical decisions use `TD-##` in the technical-decisions doc.
- Priority uses **MoSCoW**: `[M]` Must, `[S]` Should, `[C]` Could, `[W]` Won't (this time). Functional requirements use **EARS** syntax; acceptance criteria use **Given/When/Then**.
- Evidence tags from the research: **[D]** documented in an Algerian source, **[A]** team assumption to verify in a pilot.
- `[NEEDS CLARIFICATION: …]` marks open items. Agents must stop and ask; they must not guess.
- **When technology changes, edit the technical-decisions doc, not this PRD.** Edit the PRD only when product behaviour, a requirement, a success criterion or a product constraint changes.

---

## 1. Change history

| Version | Date | Author | Change |
|---|---|---|---|
| 0.1 | 2026-12-11 | Team + Claude | First full draft, built from the two research reports, the challenge brief and `docs/Architecture/04-data-model.md` |
| 0.2 | 2026-12-11 | Team + Claude | Product named SAGA (D-10), visual identity added (`docs/Brand/`), clinical status colours (D-11) |
| 0.3 | 2026-12-11 | Team + Claude | Aligned with the UI (Figma `saga-devfest`): department context, custom patient columns, patient record (co-editing, comments, versions, sign, share with expiry), resources with sharing and loans, user-defined workflows (builder, danger levels, escalation), network map, ⌘K, analytics, settings. Visual identity v1.1 (green accent). New areas PAT, REC, RES, WFL, SRCH, ANA, SET (§8.16–§8.22); D-12…D-17; Q-08…Q-12 |
| 0.4 | 2026-12-11 | Team + Claude | Aligned with the **built front-end** (`saga-core/web`, Vite + React on mock data) and the `saga-core` architecture. Agreement on the shared file is now **single-writer ownership by the home hospital**; network metadata is agreed by majority (D-19). New area AST (local assistant, §8.23); sign-in and join with invite code; settings rebuilt for hospitals (members, node, sync, trusted nodes, audit); workflow launch, incoming/outgoing runs and starter workflows; analytics request funnel; Arabic RTL, phones and tablets. D-18…D-22; Q-08, Q-09, Q-12 resolved; Q-13…Q-16 |
| 0.5 | 2026-12-11 | Team + Claude | Q-14 resolved (D-23: configurable roles, after API integration), Q-15 resolved (D-24: share purpose and expiry), Q-16 resolved (D-25, NG-10: record voting out of scope now). Current focus: wire the web app to the node API; Q-13 resolved (D-26: WF-016 becomes Maternal or newborn transfer) |

---

## 2. Summary (press-release style)

> **Algiers, [demo day]:** SAGA gives every Algerian hospital its own information system that keeps working when the network, the power grid of a building, or a neighbouring department goes down, and lets hospitals exchange patient information directly with each other, with no central server.
>
> Staff work inside their department. Each department keeps its own patient list, adding the columns it needs without code, a live patient record that several clinicians edit together, and its beds, equipment, blood and drugs. Any of these can be offered to the network.
>
> Hospitals build their own request workflows, such as "Blood transfer request": the data to fill in, which resource to reserve, which hospitals to ask, how urgent it is and what happens if nobody answers. They publish them to the network.
>
> When a patient must be transferred or blood runs short, a clinician picks hospitals on the map, by free beds, blood units or ventilators, launches the workflow and gets answers with reasons within the time the danger level sets. If the network is down, the request waits in the outbox and is sent automatically when the link returns, without duplicates.
>
> Every hospital keeps a copy of the patient records it is allowed to hold. Each record has one home hospital that alone accepts and orders its changes, so every hospital ends up with the same version without having to vote on patient data. Every read, change and refusal is written to a tamper-evident audit trail.

---

## 3. Problem and context

### 3.1 Problem statement (from the brief)

Build a standalone system for **one representative Algerian hospital** covering admission and bed management, surgery, pharmacy, laboratory, radiology and administration, plus the operations the modelled workflows need (emergency intake, maternity). Essential work must continue when another part of the hospital or an outside service goes offline.

At deployment, each hospital runs its own instance and participates as **an independent peer**. Peers must reach **consensus on the shared patient file** without a central authority. Clinics, independent labs and pharmacies join as secondary participants with limited access. A hospital going down must leave surviving hospitals able to retrieve the protected information they are authorised to use.

Source: DevFest Algiers 2026 Challenge 01 brief (PDF, 11 pages).

### 3.2 Evidence (Algeria, 2026)

All facts are sourced in the two research reports.

| Fact | Status |
|---|---|
| Inter-hospital evacuation is governed by Instruction 007/2006: doctor-to-doctor accord "par tout moyen", receiving director's accord, **fiche d'évacuation** and **fiche de réception**, registers at both ends | [D] primary text via thesis |
| Ministerial note of 27 Oct 2026: transfer officer in every establishment, reasoned reply mandatory, "no bed in one service" no longer a valid refusal, DSP coordination | [D] press only |
| Dec 2025 statement: 48 h maximum reply to urgent transfer requests; transfer requests arrive through "multiple, poorly coordinated channels" | [D] press |
| Information moves on **paper carried by the patient, phone and fax**; no electronic exchange between hospitals confirmed | [D] |
| National electronic medical record (DME) rollout announced with a 15 Nov 2026 deadline; no news found on whether it was met; interoperability "still a goal" | [D] press |
| Notifiable diseases (MDO): weekly relevé service → SEMEP → DSP → INSP; CHU Constantine 2024: 98% of lab notifications > 1 week late | [D] |
| Deaths in hospital notified to civil status within 24 h; births declared within 5 days (20 in the South) | [D] Ord. 70-20 |
| No shared patient identifier on paper; NIN announced as the key of the DME | [D] |
| Loi 18-11 Art. 169 allows sharing only within the care team; Loi 18-07 classes health data as sensitive and Art. 19 requires ANPDP authorisation to interconnect public files; Loi 25-11 requires a DPO and an access log per controller | [D] primary text |
| No Algerian bed-availability system found; refusals for "no beds" recur 1998–2026 | [D] |

### 3.3 Why now and why us

- The ministry is digitising (DME, transfer platform announced) but **centrally**; a disaster or a cut link stops a central system. The brief explicitly asks for no central authority.
- Transfers, referrals and lab results already follow written circuits (2006 instruction, 2025 perinatal protocol, MDO chain). We digitise **existing** forms and steps, not invent new ones.
- One abstract model covers all 24 documented inter-establishment cases (D-03), so the system stays small.

---

## 4. Goals and success metrics

### 4.1 Product goals

- **G1:** One hospital runs its core operations reliably on its own, even when a department, the internet or a peer is down.
- **G2:** Hospitals exchange transfers, referrals, results and reports **directly, peer to peer**, with an answer and a reason for every request.
- **G3:** Peers agree on the shared patient file: who may propose, read or correct each entry, and which version is final.
- **G4:** Every access and change is authorised, minimal and auditable (Loi 18-11, 18-07, 25-11).
- **G5:** Each hospital installs only what it needs; adding a department or a form is configuration, not code.

### 4.2 Success criteria (hackathon demo)

| ID | Criterion | Target | How measured |
|---|---|---|---|
| SC-001 | Demo patient journey (referral → receiving admission → lab result → transfer) runs end to end across 2+ peers | 2 consecutive clean rehearsals, zero manual DB edits | Rehearsal checklist |
| SC-002 | Department isolation: one department's service stopped, others keep working | All other modules usable | Demo step |
| SC-003 | Hospital isolation: external link cut, local work continues; outgoing requests queued | 100% of queued requests delivered after reconnection, **0 duplicates** | Sync log |
| SC-004 | Site failure: one peer stopped, another peer still reads the authorised shared entries | Authorised entries readable; unauthorised denied | Demo step |
| SC-005 | Agreement: a correction proposed by one peer is committed by the record's home peer and reaches the others | Final state identical on all online peers | Version hash comparison |
| SC-006 | Unauthorised cross-hospital request denied and logged | Denied, Event written | Audit view |
| SC-007 | Recovery time after reconnection | Report it honestly; aim ≤ 60 s for the demo dataset | Sync log timestamps |
| SC-008 | Clean install from the README by a teammate | Instance + peers + demo journey + outage in ≤ 30 min | Clean-install check |

### 4.3 Production success metrics (pilot, informative)

- Median time from transfer request to reasoned answer (baseline: unmeasured; 48 h rule).
- Share of transfers arriving with a complete fiche d'évacuation.
- Repeated lab/imaging exams after transfer.
- MDO notification delay (baseline CHU Constantine 2024).

---

## 5. Non-goals (Won't, this time)

| ID | Non-goal | Why |
|---|---|---|
| NG-01 | Replacing the national DME or CNAS systems | We are interoperable (FHIR-mappable), not a replacement |
| NG-02 | Central server, central identity provider or cloud dependency | Brief: no central authority; autonomy without internet |
| NG-03 | Billing engine, HR payroll, procurement (marchés publics), maintenance | Not on the patient path; brief lists administration but judges focus on core operations |
| NG-04 | Organ transplant matching | Not operational in Algeria; no documented workflow |
| NG-05 | Runtime-generated SQL tables for custom entities | Custom tables are templates over Entry (D-05) |
| NG-06 | Sharing custom (non-system) **templates** between peers | Other peers cannot interpret them (D-05). Custom **columns** marked "Share with network" are the exception: they travel with their label and type (D-15) |
| NG-07 | Real connection to DSP, INSP, CNAS, civil-status systems | No access; they are simulated peers of tier `authority` |
| NG-08 | AI features on patient data | Brief: never put patient data into AI tools |
| NG-09 | Native mobile apps | Web app on local network covers the need |
| NG-10 | Hospitals voting on a patient record (multi-hospital agreement on one record) | Wanted for a later demo (D-25); now each record has one home hospital (D-19) |

---

## 6. Users and stakeholders

| Persona | Context | Primary needs | Surface |
|---|---|---|---|
| **P1 Hospital administrator** | Sets up the instance, often the "digitisation officer" | Install modules, units, roles, staff, templates, views, peers | Admin |
| **P2 Admission agent** (bureau des entrées) | Central registrar, day hours | Register patient, admission number, beds, transfers, declarations | Admission |
| **P3 Emergency doctor** | Urgences, 24 h, frequent evacuations | Triage, orders, transfer to nearest capable hospital | Emergency, Network |
| **P4 Ward doctor / chef de service** | Clinical service | Consultations, notes, orders, discharge summary, opinion requests | Care ward |
| **P5 Nurse / surveillant médical** | Ward | Beds, nursing acts, medication requests | Care ward |
| **P6 Biologist / lab technician** | Lab | Worklist, specimens, verify and release results, external samples | Laboratory |
| **P7 Pharmacist** | Hospital pharmacy | Requests, stock, dispensing, PCH orders, loans | Pharmacy |
| **P8 Radiologist** | Imaging | Requests, schedule, reports | Radiology |
| **P9 Surgeon / anaesthetist** | Bloc | Programme, readiness, operating report, handover | Surgery |
| **P10 Midwife / obstetrician** | Maternity | Partogram, delivery, perinatal transfers | Maternity |
| **P11 Transfer officer** | Per establishment (2026 note) | Inbox of transfer requests, answer with reason, escalate | Network |
| **P12 DPO / auditor** | Loi 25-11 | Access log, processing register, integrity | Admin (audit) |
| **P13 Secondary participant** (clinic, lab, pharmacy) | Limited access | Only requests addressed to them | Network (restricted) |
| **P14 Jury** | Hackathon | Run it, break it, watch it recover | Demo + README |

**Institutional stakeholders** (pitch, not integration now): Ministry of Health (DGSI), DSP of each wilaya, SEMEP, INSP, CNAS, ANPDP, PCH, Institut Pasteur, blood transfusion centres, Protection civile, SAMU.

---

## 7. User stories (prioritized, each independently testable)

| ID | Priority | Story | Independent test |
|---|---|---|---|
| US-1 | P1 [M] | As an **administrator**, I want to create my hospital and install only the modules and features I need, so that the system matches my establishment. | Fresh instance: create hospital, install Admission + Emergency + Laboratory; only their menus appear. |
| US-2 | P1 [M] | As an **administrator**, I want to define units, roles and permissions and invite staff, so that each person sees only what their job needs. | A nurse account cannot verify a lab result; the attempt is denied and logged. |
| US-3 | P1 [M] | As an **admission agent**, I want to register or find a patient (provisional identity allowed), open a stay and assign a bed, so that care can start. | Register unknown patient → provisional identity, admission number, bed occupied on the bed board. |
| US-4 | P1 [M] | As a **doctor**, I want to order a lab test and see its status and released result, so that I treat on verified data. | Order → specimen → result draft → verified → released; visible to the requesting unit only after release. |
| US-5 | P1 [M] | As an **emergency doctor**, I want to find the nearest hospital with the needed specialty and free beds on a map and send a transfer request with the relevant entries, so that the patient goes to the right place. | Map ranks peers; request sent with fiche d'évacuation + lab result. |
| US-6 | P1 [M] | As a **transfer officer**, I want to accept or refuse an incoming transfer with a mandatory reason, and forward or escalate a refused one, so that no patient is left without an answer. | Refuse without reason → blocked. Refuse with reason → sender sees reason; forward creates a linked request. |
| US-7 | P1 [M] | As the **receiving admission agent**, I want the incoming patient pre-registered from the request and to issue the fiche de réception, so that both registers are complete. | Arrival recorded; sender's request moves to `done`; both registers show the transfer. |
| US-8 | P1 [M] | As **staff of an isolated hospital**, I want to keep working locally and have outgoing requests queued and sent later without duplicates, so that an outage does not stop care. | Cut link, create 3 requests, reconnect: 3 delivered once each. |
| US-9 | P1 [M] | As a **doctor at another hospital**, I want to read the patient's shared entries even if the originating hospital is down, if I am authorised, so that care continues. | Stop peer A; peer C reads replicated authorised entries; unauthorised entries denied. |
| US-10 | P1 [M] | As **peers**, we want a correction to a shared record to be accepted and ordered by the record's home hospital and versioned with author and origin, so that everyone relies on the same version. | Correction proposed at B → committed by home A → same version id and hash on A, B, C. |
| US-11 | P1 [M] | As a **DPO/auditor**, I want an append-only, tamper-evident log of every read, change, share and denial, so that access is accountable. | Altering an event breaks chain verification and names the event. |
| US-12 | P2 [S] | As a **ward doctor**, I want to receive a referral and send a reply (contre-référence) to the referring doctor, so that the loop closes. | Referral in → consultation → reply entry delivered to sender peer. |
| US-13 | P2 [S] | As a **surgeon**, I want to schedule a procedure, track readiness and room availability, and hand over to post-op, so that the bloc runs safely. | Booking on room; readiness checklist complete; handover request accepted by ward. |
| US-14 | P2 [S] | As a **pharmacist**, I want to receive medication requests, track stock and dispensing, and make fulfilment status visible to care staff. | Request → dispensed; stock decremented; ward sees `done`. |
| US-15 | P2 [S] | As a **radiologist**, I want to receive imaging requests, schedule exams, and release reports. | Request → booking → report released to requester. |
| US-16 | P2 [S] | As a **midwife**, I want to follow labour, record the delivery, and transfer in utero or a newborn to a higher-level maternity with the shared transfer file. | Perinatal transfer request with level, reason, receiving accord. |
| US-17 | P2 [S] | As an **administrator**, I want to create custom tables (templates) and dashboard views without code, so that local needs are covered. | New template "diabetes follow-up" + table view; rows versioned and audited. |
| US-18 | P2 [S] | As a **hospital**, I want to publish free beds per unit kind and broadcast an alert in a mass-casualty event, so that peers can plan. | Capacity visible on peers' map; alert appears in all online peers' inbox. |
| US-19 | P2 [S] | As an **admission agent**, I want to resolve a disputed identity after sync, so that one patient has one record. | Two subjects same NIN → `disputed` → merge → references follow. |
| US-20 | P3 [C] | As a **SEMEP/admin user**, I want weekly MDO reports (including "néant") and urgent alerts sent to the DSP peer, and birth/death declarations to civil status, so that legal duties are met on time. | Weekly report generated; overdue declaration flagged. |
| US-21 | P3 [C] | As a **pharmacist**, I want to order from the PCH and borrow from another hospital. | Supply request to PCH peer; loan creates two movements. |
| US-22 | P3 [C] | As a **lab**, I want to send a sample to a reference lab (IPA) and receive the result back. | External service request; result entry received. |
| US-23 | P3 [C] | As a **ward doctor**, I want to request a remote specialist opinion from another hospital. | Opinion request → reply entry. |
| US-24 | P1 [M] | As a **clinician**, I want to work inside my department (switcher "Cardiology · CHU Alger") and see its patients by status, so that I see only my patients. | Switch department; table, tabs and counts change. |
| US-25 | P1 [M] | As a **head of department**, I want to add a column to my department's patient schema (text, number, date, select, person, file; format; required; share with network), so that we record what we need without code. | Add "CNAS no." Number `## #### #### ##`; existing rows show empty; new patient cannot be saved without it if required. |
| US-26 | P1 [M] | As a **clinician**, I want to edit the patient record with colleagues at the same time, comment with @mentions and sign entries, with every version kept, so that the record is current and accountable. | Two users edit; "2 editing now"; v14 → v15; signed entry is read-only; comment notifies the mentioned user. |
| US-27 | P1 [M] | As a **clinician**, I want to share a record read-only with another hospital for a purpose and until a date, so that a second opinion is possible without giving the record away. | Share with CHU Oran, 7 days; CHU Oran reads; after expiry, read denied and logged. |
| US-28 | P1 [M] | As a **clinician**, I want ⌘K to find patients, records, results and the same patient at other hospitals, and to request access when needed, so that I find information fast. | Type "amina": local patient, record, troponin, "at CHU Oran · Shared read-only", "at EPH Blida · Request access · offline node". |
| US-29 | P1 [M] | As a **department**, I want to manage beds, equipment, blood and pharmacy stock with status, safety stock, sharing with the network and loans, so that others can count on what we offer. | Blood O− below safety stock shows Alert red; toggle Shared; loan 2 units to CHU Oran shows "2 on loan". |
| US-30 | P1 [M] | As a **hospital**, I want to build a workflow (trigger, executors, required data, resource, targets, danger level, response rules, escalation, notifications), test it and publish it to the network, so that our requests follow agreed rules. | Build "Blood transfer request" v3; Test run; Publish; it appears at peers. |
| US-31 | P1 [M] | As an **executor at a target hospital**, I want incoming requests "Waiting for your answer" with their danger level and deadline, and to accept or decline with a reason, so that urgent requests are answered in time. | Critical run: SMS to on-call executors; accept reserves units; no answer in 10 min escalates to the coordinator. |
| US-32 | P2 [S] | As **staff**, I want a network map with each hospital's status, latency, last sync and shared resources, and to send a request from it. | Click CHU Oran: 18 beds free, 12 O− units, 4 ventilators; "Send request" launches a workflow. |
| US-33 | P2 [S] | As a **head of department**, I want analytics (admissions, occupancy by ward, average stay, inter-hospital requests, patient flow, length of stay, top ICD-10 diagnoses) and to export a report. | Monthly view matches seeded data; export produces a file. |
| US-34 | P2 [S] | As an **owner**, I want to manage the hospital profile, members and their roles, integrations and see the activity log, and as a **user** my profile, password, language and notifications. | Owner changes a member role; member cannot. |
| US-35 | P2 [S] | As a **clinician**, I want to import and export the patient list and export a record as PDF. | CSV import creates patients; PDF matches the record. |
| US-36 | P2 [S] | As a **clinician**, I want to ask an assistant questions about my department's patients, resources and requests, with every answer citing the rows it used, without any data leaving the hospital. | Ask "Who is critical in Cardiology?": answer lists patients with source links; the question is in the audit log. |
| US-37 | P1 [M] | As **new staff**, I want to join my hospital's node with an invite code, set a password and enrol a security key, so that only invited people reach patient data. | Wrong 6-digit code refused; right code → account on that node; record access asks for the second factor. |
| US-38 | P1 [M] | As an **executor**, I want to launch a workflow, fill its required data, choose target hospitals and follow my outgoing runs and their answers, so that I know who will help. | Launch Blood transfer request (O−, 4 units) to all; Outgoing shows `Waiting`, then `Accepted by CHU Oran`; a notification arrives. |
| US-39 | P2 [S] | As **staff**, I want the app in Arabic (right-to-left), French or English, on a desktop, tablet or phone, so that everyone can use it. | Switch to Arabic: layout mirrors; on a phone the nav becomes a bottom dock. |

---

## 8. Functional requirements

Areas:

- `ADM` administration, modules, roles
- `NET` peers, map, exchanges
- `SHF` shared patient file and agreement
- `OFF` isolation, queueing, reconciliation
- `ADT` admission and beds
- `EMR` emergency
- `WRD` care ward
- `SUR` surgery
- `MAT` maternity
- `LAB` laboratory
- `PHA` pharmacy
- `RAD` radiology
- `PUB` public health and legal reports
- `CUS` custom templates and views
- `SEC` security, privacy, audit
- `PAT` patients and department context · `REC` patient record · `RES` resources · `WFL` workflows · `SRCH` search · `ANA` analytics · `SET` settings, sign-in and join · `AST` assistant

Primitive names (Peer, Unit, Actor, Role, Subject, Episode, Request, Entry, Resource, Booking, Item, Movement, Event, Template, View, Module) are defined in §12 and `docs/Architecture/04-data-model.md`.

### 8.1 Administration (ADM)

- **FR-ADM-001 [M]** The system shall let an administrator create the hospital (self Peer) with name, kind (CHU, EPH, EHS, EPSP, clinic), wilaya, coordinates and key pair.
- **FR-ADM-002 [M]** The system shall let the administrator install, uninstall and toggle features of modules from a catalogue. Installing a module shall create only its templates, views, roles and unit kind.
- **FR-ADM-003 [M]** WHEN a module is uninstalled, the system shall keep all its data and audit history and hide its screens.
- **FR-ADM-004 [M]** The system shall enforce module dependencies (e.g. Surgery requires Admission).
- **FR-ADM-005 [M]** The system shall let the administrator create units in a hierarchy and attach a head (chef de service).
- **FR-ADM-006 [M]** The system shall let the administrator define roles as permissions `{action, object type, subtype, scope}` with actions create, read, verify, release, correct, share.
- **FR-ADM-007 [M]** The system shall let the administrator invite actors, assign roles and units, and grant guest access with an expiry date.
- **FR-ADM-008 [S]** The system shall ship default role presets per module (doctor, nurse, biologist, pharmacist, admission agent, transfer officer, DPO).

### 8.2 Peers, map and exchanges (NET)

- **FR-NET-001 [M]** The system shall keep a directory of Peers (saved contacts) with kind, tier (`primary`, `secondary`, `authority`), wilaya, coordinates, capabilities, published capacity, public key, address and online status.
- **FR-NET-002 [M]** The system shall enrol a new peer only when its identity certificate is signed by the network's trust root (signing is the approval) and shall let any node list trusted nodes and see revoked ones. A revoked node's messages are rejected. *(Enrolment procedure: `saga-core/docs/node-lifecycle.md`, TD.)*
- **FR-NET-003 [M]** The system shall show peers on a map that works without internet (map data shipped with the app: Algeria and its wilayas), with a hospital list filtered All / Online / Issues, and for each hospital: node id, status (this hospital, online, syncing with progress, offline), latency, last sync, free beds, O− units, ventilators, departments, resources and workflows shared.
- **FR-NET-004 [M]** The system shall model every exchange as a Request of type `transfer`, `referral`, `service`, `supply`, `approval`, `report`, `handover` or `alert`, addressed to an internal Unit or an external Peer, with the same lifecycle: `draft → queued → sent → received → accepted | refused → in_progress → done` (`cancelled`, `acknowledged` for reports and alerts).
- **FR-NET-005 [M]** WHEN a Request is refused, the system shall require a reason.
- **FR-NET-006 [M]** The system shall let a user forward or escalate a Request to another Peer, linking it to its parent.
- **FR-NET-007 [M]** The system shall show, per Peer, the full history of Requests and Entries exchanged with it.
- **FR-NET-008 [M]** The system shall provide an inbox and outbox with status, due date and queued state.
- **FR-NET-009 [S]** The system shall let a hospital publish free beds per unit kind and show each peer's capacity with its age.
- **FR-NET-010 [S]** The system shall let a user broadcast an `alert` to many peers; recipients acknowledge.
- **FR-NET-011 [S]** WHEN a Request with a due date (e.g. 48 h urgent transfer reply) is unanswered at the due date, the system shall flag it and propose escalation.
- **FR-NET-012 [S]** The system shall let a user record a Request agreed off-system (phone, paper, fax) after the fact, marked `recorded_after` with channel, author and time.
- **FR-NET-013 [S]** The system shall print any Request and its Entries as the matching paper form (fiche d'évacuation, fiche de réception, lettre d'orientation).
- **FR-NET-014 [M]** The system shall limit `secondary` peers to Requests addressed to them and their attached Entries, and `authority` peers to `report` Requests.

### 8.3 Shared patient file and agreement (SHF)

- **FR-SHF-001 [M]** Every Entry shall carry origin peer, author, version, previous version and `share_scope` (`local`, `shared`, `restricted`).
- **FR-SHF-002 [M]** The system shall replicate `shared` Entries of a Subject to the primary peers that hold a care relationship with that Subject (sent or received a Request about them), and `restricted` Entries only to listed recipients.
- **FR-SHF-003 [M]** The system shall link records to the right patient across peers using NIN first, then social-security number, then name + birth date; uncertain matches become `disputed`.
- **FR-SHF-004 [M]** The system shall define per Entry template which roles and peer tiers may propose, read and correct it.
- **FR-SHF-005 [M]** A correction shall create a new version; nothing is overwritten or deleted.
- **FR-SHF-006 [M]** Each record shall have one **home peer** (the hospital that created it). Only the home peer shall accept, order and commit changes to it. Another peer shall propose a correction as a workflow run to the home peer; the correction stays `pending` until the home peer commits it as a new version. A version is **final** when the home peer has committed it; other peers then receive it as a read-only replica (D-19).
- **FR-SHF-007 [M]** The system shall show for each replicated record its home peer, its last sync time and whether the local copy may be stale.
- **FR-SHF-008 [M]** The system shall keep agreed shared Entries readable at any surviving authorised peer when the originating peer is down.
- **FR-SHF-009 [S]** WHEN two peers propose corrections to the same record, the home peer shall handle them one after the other in the order it receives them; a proposal based on an outdated version shall be returned to its author to review, never merged silently.
- **FR-SHF-010 [M]** Network membership (which hospitals are in the network, their addresses and certificate fingerprints, revocations) shall be agreed by a majority of hospitals. A hospital cut off from the majority shall keep working on its last known membership and shall not change it. Patient data shall never depend on this agreement.

### 8.4 Isolation and reconciliation (OFF)

- **FR-OFF-001 [M]** Every module shall keep working on local data when external peers are unreachable.
- **FR-OFF-002 [M]** Each department shall keep working when another department's service is stopped; internal Requests to it shall queue.
- **FR-OFF-003 [M]** Outgoing Requests and shared Entries shall be queued while offline and delivered on reconnection exactly once (globally unique ids).
- **FR-OFF-004 [M]** The system shall label information received from peers with its last sync time and mark it stale after a configurable delay.
- **FR-OFF-005 [M]** Corrections proposed to another peer's record shall be held as `pending` and never shown as final until the home peer commits them.
- **FR-OFF-006 [M]** On reconnection, the system shall reconcile queued requests, retries, disputed identities and conflicting updates, and log each reconciliation as an Event.
- **FR-OFF-007 [S]** The system shall show a sync status page: online peers, queue length, last sync, pending corrections. Settings › Network and sync shall show the sync interval and trusted nodes, and offer a **simulated network outage** for demos (other hospitals shown offline, local work continues).

### 8.5 Admission and beds (ADT)

- **FR-ADT-001 [M]** The system shall let an admission agent find or register a Subject, with a provisional identity for unknown emergency patients.
- **FR-ADT-002 [M]** The system shall open an Episode (visit, stay, emergency) with an admission number, mode (consultation, emergency, transfer in, referral) and payer.
- **FR-ADT-003 [M]** The system shall hand an Episode over to the responsible care unit by a `handover` Request.
- **FR-ADT-004 [M]** The system shall show a bed board of all units with bed status (available, occupied, out of service).
- **FR-ADT-005 [M]** The system shall manage internal transfers between units under the same admission number.
- **FR-ADT-006 [M]** The system shall close an Episode with a reason (discharge, transfer, death, left against advice).
- **FR-ADT-007 [M]** The system shall issue an outgoing evacuation as a `transfer` Request to a Peer with a fiche d'évacuation (reason, clinical summary, care given, destination, transport, escort, accords) and record it in the departure register.
- **FR-ADT-008 [M]** The system shall receive an incoming transfer, pre-register the patient, and on arrival issue a fiche de réception (arrival time, state on arrival, sender) and record it in the arrival register; the sender's Request moves to `done`.
- **FR-ADT-009 [S]** The system shall schedule visits and procedures as Bookings.
- **FR-ADT-010 [S]** The system shall receive referrals (lettre d'orientation) and book a consultation.
- **FR-ADT-011 [C]** The system shall send a CNAS prise-en-charge `approval` Request.

### 8.6 Emergency (EMR)

- **FR-EMR-001 [M]** The system shall record arrivals in the urgences register with arrival mode (walk-in, Protection civile, SAMU, transfer), allowing provisional identity.
- **FR-EMR-002 [M]** The system shall record triage priority and vitals.
- **FR-EMR-003 [M]** The system shall let the doctor order lab and imaging tests and orient the patient to a ward or evacuate (FR-ADT-007).
- **FR-EMR-004 [S]** The system shall record patients brought by SAMU / Protection civile after arrival (`recorded_after`).
- **FR-EMR-005 [S]** The system shall show a waiting board by priority.

### 8.7 Care ward (WRD)

- **FR-WRD-001 [M]** One generic ward module shall serve every clinical service (cardiology, diabetology…), configured per unit.
- **FR-WRD-002 [M]** The system shall record consultations, notes and nursing acts as versioned Entries.
- **FR-WRD-003 [M]** The system shall issue a demande d'hospitalisation as a `handover` Request to Admission.
- **FR-WRD-004 [M]** The system shall let the ward order tests, imaging and medication and see their status.
- **FR-WRD-005 [M]** The system shall produce a discharge summary, `shared` by default.
- **FR-WRD-006 [S]** The system shall send a referral reply (contre-référence) to the referring peer.
- **FR-WRD-007 [C]** The system shall request a remote specialist opinion from a peer and receive the reply as an Entry.

### 8.8 Surgery (SUR)

- **FR-SUR-001 [S]** The system shall schedule procedures as Bookings on operating rooms from `service:procedure` Requests.
- **FR-SUR-002 [S]** The system shall track readiness (consent, fasting, labs, blood, room) and room availability.
- **FR-SUR-003 [S]** The system shall record the pre-anaesthetic consultation and the operating report.
- **FR-SUR-004 [S]** The system shall record handover to the post-operative team as a `handover` Request.

### 8.9 Maternity (MAT)

- **FR-MAT-001 [S]** The system shall record midwife triage, partogram entries, delivery and newborn exam; a delivery creates the newborn Subject.
- **FR-MAT-002 [S]** The system shall send in-utero and neonatal transfers with the shared perinatal transfer file (level required, reason, gestational age, receiving doctor accord, father authorisation, maternal blood sent).
- **FR-MAT-003 [C]** The system shall trigger the birth declaration (FR-PUB-003).

### 8.10 Laboratory (LAB)

- **FR-LAB-001 [M]** The system shall receive test orders and show a worklist.
- **FR-LAB-002 [M]** The system shall track specimens as Items with Movements (collected, received, analysed).
- **FR-LAB-003 [M]** The system shall let authorised staff enter results, a biologist or authorised practitioner verify them, and release them to the requesting care team; unreleased results are invisible to the requester.
- **FR-LAB-004 [C]** The system shall send samples to an external lab peer and receive results back.
- **FR-LAB-005 [C]** WHEN a released result matches a notifiable disease, the system shall propose an MDO declaration.

### 8.11 Pharmacy (PHA)

- **FR-PHA-001 [S]** The system shall receive medication requests from units.
- **FR-PHA-002 [S]** The system shall track stock by item, lot and expiry, and dispensing as Movements.
- **FR-PHA-003 [S]** The system shall make fulfilment status visible to authorised care staff.
- **FR-PHA-004 [C]** The system shall order from the PCH peer and borrow from / lend to other hospitals.
- **FR-PHA-005 [C]** The system shall request blood products from a blood-centre peer.

### 8.12 Radiology (RAD)

- **FR-RAD-001 [S]** The system shall receive imaging requests and schedule exams on devices.
- **FR-RAD-002 [S]** The system shall track exam status.
- **FR-RAD-003 [S]** The system shall let the radiologist write, verify and release reports with relevant images to authorised staff.
- **FR-RAD-004 [C]** WHEN a device is out of service, the system shall let the request be sent to a peer.

### 8.13 Public health and legal reports (PUB)

- **FR-PUB-001 [C]** The system shall generate the weekly MDO report (including "néant") to the DSP/SEMEP peer and send urgent alerts above thresholds immediately.
- **FR-PUB-002 [C]** The system shall anonymise HIV declarations on export.
- **FR-PUB-003 [C]** The system shall track birth (5 days, 20 in the South) and death (24 h) declarations to the civil-status peer and flag overdue ones.
- **FR-PUB-004 [C]** The system shall send the sealed medical cause of death as a `restricted` Entry readable only by DSP/INSP peers.
- **FR-PUB-005 [W]** Pharmacovigilance and registry reports.

### 8.14 Custom templates and views (CUS)

- **FR-CUS-001 [S]** The system shall let an administrator create templates (custom tables) with typed fields (text, number, date, select, links to subject, actor, unit, peer, item, file) and a status workflow; rows are Entries.
- **FR-CUS-002 [S]** The system shall let an administrator create views on any primitive or template with filters, columns, sort, grouping and display (table, kanban, list, calendar, map, form), restricted by role.
- **FR-CUS-003 [S]** Custom templates shall stay local and never be replicated to peers (NG-06). Custom patient columns follow FR-PAT-006.
- **FR-CUS-004 [S]** The system shall let the administrator add custom fields to module templates.

### 8.15 Security, privacy and audit (SEC)

- **FR-SEC-001 [M]** The system shall authenticate users locally, with no external identity provider.
- **FR-SEC-002 [M]** The system shall check role, unit and patient relationship on every read and write.
- **FR-SEC-003 [M]** Every outgoing Request and shared Entry shall carry a legal basis (`care_team`, `consent`, `legal_duty`, `public_interest`); without one, the share is denied and logged.
- **FR-SEC-004 [M]** The system shall deny unauthorised cross-hospital requests and log the denial.
- **FR-SEC-005 [M]** The system shall log every read, change, share, denial, sync and merge in an append-only, hash-chained Event log, signed by the peer.
- **FR-SEC-006 [M]** The system shall provide an integrity check of the Event chain that names the first broken event.
- **FR-SEC-007 [M]** Peer-to-peer traffic shall be encrypted and mutually authenticated with peer keys.
- **FR-SEC-008 [S]** The system shall export a processing register and access log for the DPO (Loi 25-11).

---

### 8.16 Patients and department context (PAT) [UI]

- **FR-PAT-001 [M]** The system shall scope every screen to the current department and hospital, chosen in a department switcher limited to the user's memberships.
- **FR-PAT-002 [M]** The system shall list the department's patients with columns MRN, Patient (name + one-line summary), Age · Sex, Blood, Ward · Bed, Attending, Status, Allergies, plus custom columns; with status tabs and counts (All, Admitted, Critical, Observation, Outpatient, Transfer, Discharged), filters (ward, status, attending), search (name, MRN, custom identifiers), sort, column chooser, row selection and pagination.
- **FR-PAT-003 [M]** The system shall show the sync state of the list ("Synced with N hospitals · time").
- **FR-PAT-004 [M]** The system shall let authorised users add a column to the department's patient schema with name, type (`text`, `number`, `date`, `select`, `person`, `file`, `checkbox`), options for `select`, optional format mask, `required` and `share with network`; existing patients get an empty value.
- **FR-PAT-005 [M]** WHEN a field is `required`, the system shall refuse to save a new patient without it.
- **FR-PAT-006 [M]** The system shall send custom values to other hospitals only for fields marked `share with network`.
- **FR-PAT-007 [S]** The system shall import patients from CSV with column matching, row-by-row validation and a downloadable sample file, admitting all valid rows in one transaction; and export the list to CSV.
- **FR-PAT-008 [M]** The system shall show allergies and critical status in Alert red with an icon and label.
- **FR-PAT-009 [M]** The system shall admit a new patient with first and last name, sex, date of birth, blood type, ward, bed, attending, reason for admission, allergies and required custom fields (CNAS no.); the patient gets an MRN and an admission note.
- **FR-PAT-010 [S]** The system shall let users hide and show columns, and authorised users rename or remove custom columns; built-in columns cannot be removed.

### 8.17 Patient record (REC) [UI]

- **FR-REC-001 [M]** The system shall show a record header with name, sex, age, department, bed, MRN, allergy chip and the node holding it (`node-03 · local`).
- **FR-REC-002 [M]** The system shall present the record as a document with sections (identity card, allergy alert, clinical notes, reason for admission, current treatment, vitals) and tabs Dossier, Timeline, Files.
- **FR-REC-003 [M]** The system shall let several users edit the record at the same time, show who is editing, and save on the local node first ("Saved on this node · synced N s ago").
- **FR-REC-004 [M]** The system shall keep every version (`v14 · live`), list them, let users open any earlier version read-only, and restore it as a new version (nothing is overwritten).
- **FR-REC-005 [M]** The system shall let the author sign an entry; signed entries cannot be edited, only amended by a new version.
- **FR-REC-006 [M]** The system shall show an activity feed per record (edits with before/after values, results received, shares, syncs).
- **FR-REC-007 [S]** The system shall support comments on a section with @mentions and replies, notifying mentioned users.
- **FR-REC-008 [M]** The system shall record prescriptions as rows (medication, dose, frequency, prescriber, date).
- **FR-REC-009 [M]** The system shall let a user share the record with another hospital (chosen from the network list) in read-only mode, with a purpose and an expiry date (default 7 days), and revoke it.
- **FR-REC-010 [M]** WHEN a share expires or is revoked, the system shall deny further reads and log them.
- **FR-REC-011 [S]** The system shall export the record as PDF.
- **FR-REC-012 [S]** The system shall attach files to the record.
- **FR-REC-013 [M]** The system shall show vitals with value, unit, reference range and state (`normal`, `watch`, `critical`); `critical` uses Alert red.
- **FR-REC-014 [S]** The system shall let a user open the assistant with the patient as context (FR-AST-003).

### 8.18 Resources (RES) [UI]

- **FR-RES-001 [M]** The system shall manage the department's resources in categories Beds, Equipment, Blood bank and Pharmacy, each with name, code, location, status (`available`, `ready`, `in use`, `maintenance`, `reserved`, `on loan`, `low stock`), level, shared flag and last update; and let users add a resource (name, category, location, quantity).
- **FR-RES-002 [M]** The system shall track unit resources (a bed, a device) and quantity resources (blood units, drug stock) with safety stock; WHEN quantity falls below safety stock, the system shall flag it in Alert red.
- **FR-RES-003 [M]** The system shall show KPI cards: beds available / total with occupancy, ventilators free, blood units, resources shared with the network and on loan.
- **FR-RES-004 [M]** The system shall let a user offer a resource to the network (shared toggle); only shared resources are visible to peers.
- **FR-RES-005 [M]** The system shall record loans to other hospitals (quantity, peer, since, due) and returns.
- **FR-RES-006 [S]** The system shall group resources by type with a summary per group, filter by location and status, and search.
- **FR-RES-007 [M]** The system shall let a user request a resource from the network, which launches a workflow.
- **FR-RES-008 [S]** WHEN the hospital setting "Share new resources by default" is on, the system shall offer new free beds and idle equipment to the network as soon as they are added.

### 8.19 Workflows (WFL) [UI]

- **FR-WFL-001 [M]** The system shall let authorised users build workflow definitions on a canvas from blocks: Trigger, Executors, Required data, Resource, Targets, Danger level, Approval, Notify, On response. Each definition has a code (`WF-014`), a name and a "when to use it" description.
- **FR-WFL-002 [M]** Trigger: manual launch from the Workflows page, a patient record or ⌘K.
- **FR-WFL-003 [M]** Executors: roles allowed to launch and answer, and scope (any department of this hospital, or listed departments).
- **FR-WFL-004 [M]** Required data: form fields with name, type (`text`, `number`, `select`, `date`) and required flag.
- **FR-WFL-005 [M]** Resource: kind (beds, equipment, blood bank, pharmacy, records, staff) and which resource is requested, quantity taken from a field, reserved on accept.
- **FR-WFL-006 [M]** Targets: chosen hospitals or all hospitals, optionally **nearest first**, with responders "first 1, 2, 3 or 5 to accept".
- **FR-WFL-007 [M]** Danger level: Low (answer within 24 h), Medium (4 h), High (1 h, paged on call), Critical (10 min, then escalate).
- **FR-WFL-008 [M]** On response: actions on accept (reserve units, notify requester) and on decline (ask the next hospital); declining requires a reason.
- **FR-WFL-009 [M]** WHEN nobody answers within the danger-level time and escalation is on, the system shall escalate to the target chosen in the definition: network coordinator, director of the hospital or regional health office (DSP) (D-21).
- **FR-WFL-010 [S]** Notify: SMS to on-call executors at every target hospital; for **Critical** workflows only, a banner on every screen of all hospitals until answered.
- **FR-WFL-011 [M]** The system shall version definitions (`Draft · v3`), keep history, allow a test run, and publish a definition to the network.
- **FR-WFL-012 [M]** The system shall show tabs **Workflows** (definitions: active, draft, archived; filter by danger level; columns code, name, defined by, resource, danger, targets, runs), **Incoming** (runs waiting for this hospital's answer, with a count on the nav), **Outgoing** (runs this hospital launched) and **History**; and let users archive and restore definitions.
- **FR-WFL-013 [M]** The system shall ship starter workflows for the documented cases (transfer, referral, sample, opinion, blood, loan, PCH order, CNAS approval, MDO, birth/death declaration, mass-casualty alert). These replace the fixed Request types of FR-NET-004 as editable definitions. The demo ships: WF-014 Blood transfer request (Critical), WF-011 ICU patient transfer (High), WF-009 Ventilator loan (High), WF-007 Second opinion on imaging (Medium), WF-005 Pharmacy stock exchange (Low), WF-003 Mass casualty alert (Critical), WF-016 Maternal or newborn transfer (Critical, D-26), WF-002 Dialysis slot request (Medium).
- **FR-WFL-014 [M]** The system shall launch a workflow from a dialog that asks for its required data and lets the user send to all allowed hospitals or choose some; the run gets a deadline from the danger level.
- **FR-WFL-015 [M]** A run shall have status `Waiting`, `Accepted`, `Declined`, `Fulfilled` or `Expired`, with responder, answer time and an optional answer note; the requester is notified of each answer.

### 8.20 Search (SRCH) [UI]

- **FR-SRCH-001 [M]** The system shall open a command palette (⌘K) with result groups Patients, Records & results, Across the network, Resources and Workflows, plus actions (New patient, Switch department, Launch workflow, Ask the assistant), with keyboard shortcuts; `?` opens the shortcuts sheet.
- **FR-SRCH-002 [M]** Network results shall show only what the user may see: "Shared read-only" when a share exists, otherwise "Request access" (queued if the holding node is offline).
- **FR-SRCH-003 [S]** The palette shall show how many hospitals are reachable.

### 8.21 Analytics (ANA) [UI]

- **FR-ANA-001 [S]** The system shall show for the department: admissions (with change vs previous year), bed occupancy, average stay, inter-hospital requests (incoming), admissions per month vs previous year, bed occupancy by ward, patient flow today (waiting, triage, in treatment, admitted, discharged, with medians), length-of-stay distribution with median, top ICD-10 diagnoses, the request funnel (received, accepted, fulfilled, within the deadline) and requests sent and received per hospital.
- **FR-ANA-002 [S]** The system shall switch period (weekly, monthly, yearly) and export a report as CSV.
- **FR-ANA-003 [S]** The system shall surface capacity alerts linked to workflow runs ("ICU is full · 2 transfer requests sent").

### 8.22 Settings (SET) [UI]

- **FR-SET-001 [S]** Personal: profile (name, title, e-mail, phone, language) and appearance (light or dark).
- **FR-SET-002 [M]** Members: list staff with department, shift state (on shift, on call, off) and role; invite a member (name, work e-mail, role, department); change a role; grant or remove network-admin rights; remove a member. Only admins manage members and hospital settings.
- **FR-SET-003 [S]** Notifications: critical alerts (allergies, critical patients, blood shortage) always on; requests from the network; comments and mentions; e-mail digest off, daily or weekly.
- **FR-SET-004 [M]** Audit log: every read and change of clinical data, with actor, action, target, time and node; it cannot be edited.
- **FR-SET-005 [M]** Integrations, if added later, shall not send patient data unless a share or legal basis allows it. *(Webhooks are not in the built UI.)*
- **FR-SET-006 [M]** Security: password change, two-factor authentication (security key or authenticator app) required for record access, and a list of active sessions.
- **FR-SET-007 [M]** Hospital and node: hospital name, node id, the identity used for encrypted links, local storage, software version (updated during a night window).
- **FR-SET-008 [M]** Sign-in with work e-mail and password. Joining: choose the hospital and node, enter a 6-digit invite code, then name, department and a password of at least 12 characters, then enrol a security key.

### 8.23 Assistant (AST) [UI]

- **FR-AST-001 [S]** The system shall provide an assistant page with conversations that users can start, rename and delete.
- **FR-AST-002 [S]** The assistant shall answer only from this node's data (patients, resources, hospitals, workflow runs) and every answer shall cite its sources, each linking to the patient, resource, hospital or request it used.
- **FR-AST-003 [S]** The system shall let users ask from a patient record (that patient as context) and from the command palette.
- **FR-AST-004 [M]** The assistant shall run on the hospital's own node; no question, answer or patient data shall be sent to an external AI service (C-01, NFR-PRIV-002).
- **FR-AST-005 [M]** WHEN an answer uses patient data, the system shall write an audit event naming the patients.

## 9. Acceptance criteria (key, Given/When/Then)

- **AC-ADM-002.1:** **Given** a fresh instance, **when** the admin installs Admission, Emergency and Laboratory, **then** only those modules' menus, templates and views exist.
- **AC-ADM-003.1:** **Given** Laboratory holds 10 results, **when** it is uninstalled and reinstalled, **then** the 10 results and their audit events are intact.
- **AC-NET-005.1:** **Given** an incoming transfer request, **when** the transfer officer refuses without a reason, **then** the refusal is blocked; **with** a reason, **then** the sender sees `refused` and the reason.
- **AC-NET-006.1:** **Given** hospital B refused, **when** the sender forwards to hospital C, **then** a new request linked to the first is created and both appear in the peer histories.
- **AC-OFF-003.1:** **Given** peer A is disconnected from all peers, **when** 3 transfer requests are created and the link is restored, **then** each is received exactly once and statuses update on both sides.
- **AC-OFF-002.1:** **Given** the Laboratory service is stopped, **when** a ward orders a test, **then** the order is queued and the ward keeps working; **when** Laboratory restarts, **then** the order appears in its worklist.
- **AC-SHF-008.1:** **Given** a discharge summary from A is agreed and replicated to C, **when** A is stopped, **then** an authorised doctor at C reads it, and a user at secondary peer D is denied and the denial is logged.
- **AC-SHF-006.1:** **Given** B proposes a correction to a record whose home peer is A, **when** A commits it, **then** A, B and C hold the same version id and content hash, and the previous version remains readable; **while** A is unreachable, **then** B shows the correction as `pending`.
- **AC-SHF-003.1:** **Given** A and B each registered the same NIN with different names while isolated, **when** they sync, **then** both subjects are `disputed` and nothing is merged until a human decides.
- **AC-LAB-003.1:** **Given** a result in `draft`, **when** the requesting doctor opens the patient, **then** the result is not visible; **after** a biologist verifies and releases it, **then** it is.
- **AC-SEC-006.1:** **Given** an Event row is modified directly in storage, **when** the integrity check runs, **then** it returns `invalid` and names that event.
- **AC-SEC-003.1:** **Given** a share without legal basis, **when** it is sent, **then** it is denied and an Event `deny` is written.
- **AC-PAT-004.1:** **Given** Cardiology has 248 patients, **when** a head of department adds column "CNAS no." (Number, format `## #### #### ##`, share with network on), **then** the column appears, all 248 rows show an empty value, and a patient sent to CHU Oran carries the CNAS no. with its label.
- **AC-REC-010.1:** **Given** a record shared read-only with CHU Oran for 6 days, **when** a CHU Oran user opens it on day 7, **then** access is denied and an Event `deny` is written at both nodes.
- **AC-WFL-009.1:** **Given** a Critical "Blood transfer request" sent to 7 hospitals with first 3 to accept, **when** nobody answers within 10 min, **then** the run is `escalated`, the network coordinator is notified, and on-call executors received an SMS.
- **AC-WFL-008.1:** **Given** a run is accepted by CHU Oran, **when** the answer arrives, **then** the requested units are reserved at CHU Oran (Movement `reserve`) and the requester is notified; a decline without a reason is blocked.
- **AC-SRCH-002.1:** **Given** EPH Blida is offline, **when** a user searches "amina", **then** "Amina Belkacem at EPH Blida" shows "Request access · offline node" and the request is queued.
- **AC-AST-004.1:** **Given** the node has no internet link, **when** a user asks the assistant about a patient, **then** the answer arrives with source links, no outbound request leaves the node, and the audit log shows "asked the assistant about" that patient.
- **AC-SET-008.1:** **Given** an invite for CHU Alger `node-03`, **when** a user enters a wrong 6-digit code, **then** joining is refused; **with** the right code, a 12-character password and a security key, **then** the account exists only on `node-03`.
- **AC-WFL-015.1:** **Given** CHU Alger launches WF-014 to all hospitals, **when** CHU Oran accepts, **then** the outgoing run shows `Accepted` with responder and time, and CHU Alger gets a notification.
- **AC-ADT-008.1:** **Given** an accepted transfer from A, **when** the patient arrives at B and the fiche de réception is saved, **then** A's request is `done`, A's episode is closed with reason `transfer`, and both registers list the patient.

---

## 10. Edge cases and error handling

| ID | Case | Expected behaviour |
|---|---|---|
| E-01 | Transfer accepted, patient dies on the way | Fiche de réception `deceased`; death declaration flow starts at B |
| E-02 | Receiving peer never answers | Due-date flag; escalate to DSP peer or forward (FR-NET-011) |
| E-03 | Phone agreement during outage | Recorded after the fact with channel `phone` (FR-NET-012) |
| E-04 | Unknown, unconscious patient | Provisional identity; reconciled later |
| E-05 | Same patient registered twice while isolated | `disputed` on sync; human merge |
| E-06 | Two peers correct the same record while isolated | Only the home peer writes; each proposal stays `pending` and the home peer handles them in order on reconnection; a proposal based on an old version goes back to its author (FR-SHF-009) |
| E-07 | Peer key compromised or peer decommissioned | Admin revokes peer; its future messages rejected; past agreed entries kept |
| E-08 | Request to a secondary peer for data outside its scope | Denied and logged |
| E-09 | Duplicate delivery after retry | Ignored by id; logged as duplicate |
| E-10 | Module uninstalled with open requests | Uninstall blocked until requests closed or reassigned |
| E-11 | Lab result released then found wrong | New version `amended`; requester notified; old version kept |
| E-12 | Capacity data old | Shown with age; stale beyond threshold |
| E-13 | Clock drift between peers | Ordering does not rely on wall clocks alone (hybrid logical clocks in `saga-core`) |
| E-14 | Hospital cut off from the majority of the network | Keeps working with its last known membership; cannot change membership until it rejoins (FR-SHF-010) |

---

## 11. Non-functional requirements (ISO/IEC 25010:2023 categories)

| ID | Category | Requirement |
|---|---|---|
| NFR-REL-001 | Reliability | One hospital instance runs fully on a local network with no internet, cloud service or external identity provider. |
| NFR-REL-002 | Reliability | Stopping one department's service never stops another department. |
| NFR-REL-003 | Reliability | No queued request or pending entry is lost across a restart. |
| NFR-REL-004 | Reliability | No single shared identity, hosting, routing or key service: each peer can run and be enrolled without a central node. |
| NFR-PERF-001 | Performance | Common screens respond p95 ≤ 500 ms on the minimum hardware (NFR-FLEX-002). |
| NFR-PERF-002 | Performance | A 5-peer demo network converges after reconnection in ≤ 60 s for the demo dataset. |
| NFR-SEC-001 | Security | Encrypted, mutually authenticated traffic between peers; encrypted storage of patient data at rest. |
| NFR-SEC-002 | Security | Event log append-only; the application cannot modify or delete it. |
| NFR-SEC-003 | Security | Documented privacy and security audit per component and data flow: information touched, who accesses and why, risks, controls, how tested, residual risk. |
| NFR-PRIV-001 | Privacy | Minimisation: only `shared` entries leave the hospital, only to peers with a care relationship; `local` by default for notes. |
| NFR-PRIV-002 | Privacy | No patient data sent to any external AI tool or third-party service; the assistant runs on the node (FR-AST-004). Demo uses synthetic records only. |
| NFR-COMP-001 | Compatibility | Primitives map to HL7 FHIR resources (`docs/Architecture/04-data-model.md`); FHIR export of shared entries. |
| NFR-INT-001 | Interaction | UI in Arabic (RTL), French and English; medical terms in French as used in Algerian hospitals. |
| NFR-INT-002 | Interaction | Usable by staff with low digital literacy: core tasks ≤ 3 steps; printable paper fallback for every exchanged form. |
| NFR-INT-003 | Interaction | Follow the SAGA visual identity v1.1 (`docs/Brand/`): Green `#00D084` is the only accent, one green element per screen, Ink text on green, never green text; Alert red `#C10007` only for clinical risk, always with icon or label; glass only on floating surfaces; Geist / Geist Mono self-hosted; Phosphor icons. |
| NFR-INT-004 | Interaction | Light and dark themes; keyboard access to search and actions (⌘K; P, R, A, N, W, I, S for pages; `?` for the shortcuts sheet). |
| NFR-INT-005 | Interaction | Responsive: desktop, tablet and phone (bottom dock and compact header on phones); Arabic mirrors the layout (RTL). |
| NFR-FLEX-001 | Flexibility | New department = configuration (module preset), not code. Portable to other MENA hospitals by changing presets and forms. |
| NFR-FLEX-002 | Flexibility | Runs on one modest on-premises server per hospital and standard PCs/tablets on the LAN. *(Minimum power and hardware: TD.)* |
| NFR-MAINT-001 | Maintainability | Every `[M]` requirement covered by an automated test or a demo-checklist step (§21). |
| NFR-LIC-001 | Licensing | Open-source components, permissive licences on the core path. |

---

## 12. Key entities (data)

Exact fields, module manifests and FHIR mapping: `docs/Architecture/04-data-model.md`.

| Entity | What it represents |
|---|---|
| **Peer** | Any participant: this hospital, other hospitals, clinics, labs, pharmacies, authorities (DSP, INSP, CNAS, civil status, PCH, IPA, blood centre). Saved contact, map point, capacity, tier, key |
| **Unit / Location** | A department (the user's working context) and its wards, rooms and storage |
| **Membership** | A person's role in the hospital (Owner, Member) and departments |
| **FieldDefinition** | A custom column on a department's patient schema (type, format, required, shared with network) |
| **Allergy** | Structured allergy shown as a clinical alert |
| **Record** | The department dossier of a patient: sections, live co-editing, versions, signed entries, files |
| **Comment** | Comment on a record section with @mentions |
| **ShareGrant / AccessRequest** | Read-only share of a record with a hospital (purpose, expiry); request for access to a record held elsewhere |
| **Loan** | Resource lent to another hospital |
| **WorkflowDefinition / WorkflowRun / Response** | A request process built in the workflow builder and published to the network; one launch; each target's answer |
| **Notification** | In-app (kinds: request, alert, record, sync, system), SMS on-call or banner alert |
| **AssistantThread / Message** | A conversation with the local assistant; answers carry cited sources. Never leaves the node |
| **Integration** | Webhook and its delivery log (not in the built UI) |
| **Role** | A set of permissions |
| **Actor** | A staff member (role, department, shift state, network-admin flag), possibly a time-limited guest from another peer |
| **Subject** | The patient, with NIN, social-security number and identity status |
| **Episode** | A visit, stay or emergency episode |
| **Request** | Now **WorkflowRun**. Any ask between units or peers, launched from a workflow definition. Single, broadcast or forwarded |
| **Entry** | Any recorded fact (note, form, result, report, fiche). Versioned, signed, with share scope, legal basis, home peer and sync state |
| **Resource / Booking / Movement** | Beds, equipment, blood and pharmacy stock (unit or quantity, safety stock, shared flag), reservations and stock movements |
| **Event** | Append-only, hash-chained audit log |
| **Template / View** | Custom tables (rows are Entries) and saved dashboard screens |
| **Department preset** | Formerly Module: creates a department with schema, record sections, resources and starter workflows (not in the UI yet) |

---

## 13. UX surfaces

Built in `saga-core/web` (Vite + React, mock data stored in the browser; wiring to the node API is planned). Shell: glass nav rail (logo, Patients `P`, Resources `R`, Analytics `A`, Network `N`, Workflows `W` with incoming count, Assistant `I`, Settings `S`, green + New patient; profile, dark mode, sign out), bottom dock on phones; top bar with page title, ⌘K search, department switcher, notifications. Languages: English, French, Arabic (RTL).

| Surface | Route | Users | Screens | Requirements |
|---|---|---|---|---|
| Sign-in · Join | `/login`, `/join` | All | E-mail + password · join a node with invite code, name, department, password, security key | FR-SET-008 |
| Patients | `/patients` | P2–P10 | List with status tabs, filters, sort, pagination · Columns menu · Add column · New patient · CSV import | FR-PAT |
| Patient record | `/patients/:id` | P3–P10 | Identity bar · Dossier (rich text) / Timeline / Files · vitals · Activity / Comments / Versions · Share with hospital · Sign entry · Ask the assistant · Print | FR-REC |
| Resources | `/resources` | P5, P7, department heads | Beds, Equipment, Blood bank, Pharmacy · KPI cards · Shared toggle · Add resource · Request from network | FR-RES |
| Analytics | `/analytics` | Department heads, P1 | KPIs, admissions, occupancy by ward, patient flow, length of stay, top diagnoses, request funnel, requests by hospital · Weekly / Monthly / Yearly · Export | FR-ANA |
| Network | `/network` | All, P11 | Offline map, hospital list (All / Online / Issues), hospital card, Send request | FR-NET |
| Workflows | `/workflows`, `/workflows/:id` | P11, executors | Workflows / Incoming / Outgoing / History · Launch dialog · Builder (canvas, block inspector, Publish) | FR-WFL |
| Assistant | `/assistant` | Clinicians | Conversations, answers with sources | FR-AST |
| Settings | `/settings` | All, admins | Profile · Notifications · Appearance · Security · Members · Node · Network and sync · Audit log | FR-SET |
| Command palette | ⌘K | All | Search groups and actions · shortcuts sheet `?` | FR-SRCH |
| Print | browser print | All | Record (print styles); fiche d'évacuation, fiche de réception, lettre d'orientation not built | FR-NET-013, FR-REC-011 |

**Not in the UI yet:** hospital setup and department presets (FR-ADM-001..004; the seven departments are fixed), roles editor, permissions and department assignment (FR-ADM-006, D-23; after API integration; roles are a fixed list for now), admission desk, emergency, surgery, maternity, laboratory, pharmacy and radiology screens (FR-ADT, EMR, SUR, MAT, LAB, PHA, RAD), record pending/stale states and disputed identities (FR-SHF-007, FR-OFF-007), public health reports (FR-PUB), custom templates and view builder (FR-CUS-001..002), share purpose and expiry (FR-REC-009, D-24: to add), forward and recorded-after runs (FR-NET-006, FR-NET-012), integrations. See Q-10.

---

## 14. Solution concept (non-technical summary)

1. **Install.** Each hospital runs its own node and joins the network with a certificate signed by the network's trust root.
2. **Work locally.** Departments record patients, stays, orders, results, beds and stock. Every department keeps working if another one stops.
3. **Ask.** Every ask, inside the hospital or to another hospital, is a request with an answer and a reason. The other hospital is just another contact on the map.
4. **Share.** Only entries marked shared, with a legal basis, go to hospitals caring for the same patient.
5. **Agree.** Each record's home hospital alone orders and commits its changes, so all copies converge on the same version; hospitals agree by majority only on who is in the network. Nothing is overwritten.
6. **Survive.** Offline, requests queue and shared data stays readable at other hospitals; on reconnection everything reconciles without duplicates.
7. **Prove.** Every access and change is in a tamper-evident log.

**How each step is built** (stack, sync, consensus protocol, key management): technical-decisions doc.

---

## 15. External services and cost constraint

**C-01:** No external service is required to run a hospital instance or the peer network (autonomy, NG-02). Development tools may be external; runtime may not.

---

## 16. Assumptions, dependencies and constraints

**Assumptions**

- **A-01:** The reference hospital is an **EPH** (best-documented structure, most representative) (D-02).
- **A-02:** Field lists of forms are inferred from the research; only the 2006 evacuation forms, the 2014 carnet de santé and the 2025 perinatal protocol are documented. Pilot must verify.
- **A-03:** Who may correct recorded entries is undocumented in Algeria; we assume author + verifying role per template.
- **A-04:** Appointment booking ownership is unknown; modelled as a per-service choice.
- **A-05:** Each hospital has at least one on-premises server and a LAN; inter-hospital links are intermittent.
- **A-06:** The NIN is available for most patients; emergencies may lack it.
- **A-07:** Authorities (DSP, INSP, CNAS, civil status, PCH, IPA) are simulated peers in the demo.
- **A-08:** The UI examples (CHU Alger as `node-03`, 8 hospitals, 7 departments, staff, patients, 8 starter workflows) are synthetic demo data, seeded in the browser by the front-end.
- **A-09:** One hospital acts as **network coordinator** for escalations (shown in the workflow builder); how it is chosen is open (Q-12).

**Dependencies**

- Open-source components (listed in technical-decisions doc).
- OpenStreetMap data for the offline map.

**Constraints**

- **C-01:** Runtime autonomy (§15).
- **C-02:** Loi 18-11 (secret médical, Art. 169 care team, Arts 38–39 MDO, Art. 177 record keeping), Loi 18-07 as amended by Loi 25-11 (sensitive data, consent, ANPDP interconnection authorisation, DPO, access log).
- **C-03:** Synthetic data only; no patient data in AI tools.
- **C-04:** Submission: repository + 4-page solution document + 3–5 min video; clean-install check.
- **C-05:** `[NEEDS CLARIFICATION: hackathon schedule, team size and roles → Q-02]`

---

## 17. Risks

| ID | Risk | Likelihood / impact | Mitigation |
|---|---|---|---|
| R-01 | Over-building internal modules, under-building the distributed part (60% of the score) | H / H | Demo scope fixed in §20; Should/Could modules as presets with minimal screens |
| R-02 | Consensus protocol too complex to finish | M / H | Single-writer records need no vote (D-19); Raft (proven library) only for membership metadata |
| R-03 | Sync duplicates or lost updates in the demo | M / H | Global ids, idempotent delivery, automated outage test from day 1 |
| R-04 | Custom templates/views eat build time | M / M | `[S]`; cut before any `[M]` |
| R-05 | Legal claim challenged by jury (sharing between establishments) | M / M | Legal-basis field on every share; cite Art. 169 limits and ANPDP Art. 19; say "pilot requires ANPDP authorisation" |
| R-06 | Forms do not match real Algerian practice | M / M | Label assumptions; field-interview list in research report §gaps |
| R-07 | Clean-install fails for reviewers | M / H | Teammate runs README-only install before submission |

---

## 18. Open questions

| ID | Question | Owner | Due |
|---|---|---|---|
| Q-01 | ~~Product name and repository / org~~ → **resolved**: SAGA (D-10); org `Saga-comic-sans` | Team | — |
| Q-02 | Hackathon schedule, team size and roles | Team lead | Now |
| Q-03 | Which demo journey exactly: brief's example (referral → receiving admission → lab result for transfer) or emergency evacuation? | Team | Day 1 |
| Q-04 | How many peers in the demo (3 hospitals + 1 clinic + 1 DSP?) | Team | Day 1 |
| Q-05 | Access to challenge authors to validate assumptions (A-02, A-03)? | Team lead | Day 1 |
| Q-06 | Clickable prototype first, or build directly? | Designer + frontend | Day 1 |
| Q-07 | ~~Which peers take part in consensus for a given patient?~~ → **resolved** by D-19: the home peer alone; replicas go to peers with a care relationship (FR-SHF-002) | Tech lead | — |
| Q-08 | ~~The *AI chat* screen is copied from a contracts product. The brief says never to put patient data into AI tools. Drop it, or limit it to a local model over non-patient documents (protocols, workflows)?~~ → **resolved** by D-18 | Team | — |
| Q-09 | ~~Settings screens show contract content~~ → **resolved**: the built Settings are hospital settings (FR-SET) | Designer | — |
| Q-10 | Hospital setup, department presets, roles editor and the admission, emergency, lab, pharmacy, radiology, surgery and maternity screens are not designed. Design them, or cover the brief's operations through Patients + Record + Resources + Workflows? | Team | Day 1 |
| Q-11 | Dark-mode tokens beyond background and text are not defined in visual identity v1.1 | Designer | Before P4 |
| Q-12 | ~~Who receives escalations?~~ → **resolved** by D-21 (per workflow). Still open: which peer plays "network coordinator" | Team | Before P2 |
| Q-13 | ~~WF-016 Organ donor coordination contradicts D-09~~ → **resolved** by D-26: replaced by Maternal or newborn transfer | Team | — |
| Q-14 | ~~Fixed staff roles or configurable Roles?~~ → **resolved** by D-23: configurable roles, after API integration | Tech lead | — |
| Q-15 | ~~Add purpose and expiry to the share dialog?~~ → **resolved** by D-24: yes | Frontend | — |
| Q-16 | ~~Is single-writer enough, or show hospitals voting on a record?~~ → **resolved** by D-25: voting wanted later, out of scope now (NG-10) | Team | — |

---

## 19. Decision log (product decisions)

| ID | Date | Decision | Rationale |
|---|---|---|---|
| D-01 | 2026-12-10 | Model modules on who creates and owns information, not on buildings or the legal org chart | Research: buildings are physical; legal structure is administrative only |
| D-02 | 2026-12-10 | Reference hospital: EPH | Only type with a documented legal structure (arrêté 20 Dec 2009); most representative |
| D-03 | 2026-12-11 | One set of abstract primitives; an inter-hospital exchange is the same Request as an internal one, addressed to a Peer | Covers all 24 documented inter-establishment cases with one lifecycle and one screen |
| D-04 | 2026-12-11 | Shared resources with owner unit, not per-department data stores | Same admission number across services; transfers pull identity, stay and entries together |
| D-05 | 2026-12-11 | Custom tables are templates over Entry, local only; no runtime SQL tables | Keeps versioning, audit and sync; exchange needs fixed shared types |
| D-06 | 2026-12-11 | Departments are module presets (configuration), one generic Care ward module for all clinical services | Services behave alike; new service = configuration |
| D-07 | 2026-12-11 | Every share carries a legal basis; refusals carry a reason | Loi 18-11 / 18-07; 2026 transfer note |
| D-08 | 2026-12-11 | PRD stays technology-neutral; technical choices in the technical-decisions doc | Same as previous team practice |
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
| D-19 | 2026-12-11 | **Single-writer ownership**: each record's home hospital alone accepts and orders its changes; others hold read-only replicas with last sync time. Majority agreement (Raft) only for network metadata. Revises FR-SHF-006/007/009 | `saga-core/docs/architecture.md`: a partitioned hospital must keep writing (AP between hospitals) |
| D-20 | 2026-12-11 | Hospitals join with a certificate signed by the network's trust root (signing is the approval); staff join a node with an invite code and a security key | `saga-core` ADR-001…003; built `/join` |
| D-21 | 2026-12-11 | Escalation target is chosen per workflow: network coordinator, director of the hospital, or regional health office | Built workflow builder |
| D-22 | 2026-12-11 | Demo departments are fixed: Cardiology, Emergency, Intensive care, Pediatrics, Maternity, Surgery, Oncology | Built front-end; presets later (Q-10) |
| D-23 | 2026-12-11 | **Configurable staff roles** (Role with permissions) are the target model; the front-end's fixed role list and network-admin flag are temporary. Roles editor, permissions and department assignment come after the web app is wired to the node API | Team: current focus is API integration |
| D-24 | 2026-12-11 | The share dialog asks for a **purpose** and an **expiry date** (default 7 days) | FR-REC-009; Loi 18-07 minimisation |
| D-25 | 2026-12-11 | **Hospitals voting on a record** (multi-hospital agreement on one patient record) is wanted for a later demo, but out of scope now; D-19 single-writer stays the model | Team; NG-10 |
| D-26 | 2026-12-11 | Starter workflow WF-016 becomes **Maternal or newborn transfer** (in utero or neonatal transfer to a higher-level unit); organ donor coordination removed | D-09 (transplant out of scope); documented case: 2025 perinatal protocol |

---

## 20. Milestones and launch readiness

| Phase | Exit criterion | Requirements covered |
|---|---|---|
| **P0 Foundation** | Repo, primitives, local auth, Event log, one instance runs on LAN; 3 instances start from one command with synthetic fixtures | FR-ADM-001, FR-SEC-001, FR-SEC-005 |
| **P1 One hospital** | Admin + Admission + Emergency + Care ward + Laboratory usable; department isolation works | US-1..4, FR-ADM, FR-ADT-001..008, FR-EMR-001..003, FR-WRD-001..005, FR-LAB-001..003, FR-OFF-002 |
| **P2 Network** | Peer enrolment, map, inbox/outbox, transfer with reasoned answer, forward, shared file replication, offline queue and reconciliation | US-5..9, FR-NET, FR-OFF, FR-SHF-001..005, FR-SHF-008 |
| **P3 Agreement and audit** | Home-peer commit of corrections, majority agreement on membership, disputed identities, integrity check, unauthorised denial | US-10, US-11, US-19, FR-SHF-006..009, FR-SEC |
| **P4 Breadth** | Surgery, Pharmacy, Radiology, Maternity presets; templates and views; capacity and broadcast | US-12..18 |
| **P5 Freeze** | Tag `demo-v1`; privacy/security audit written; two clean rehearsals of journey + outage + recovery (SC-001..008); clean-install check | All `[M]` |

**Launch-readiness checklist (demo day)**

- [ ] `demo-v1` tagged; README install verified by a teammate.
- [ ] Synthetic fixtures load on all peers.
- [ ] Demo journey rehearsed twice.
- [ ] Department outage, hospital isolation and site failure rehearsed; recovery time recorded.
- [ ] Unauthorised request denial shown.
- [ ] Audit integrity check shown.
- [ ] Privacy and security audit in the repo.
- [ ] Architecture diagram, backups/restore and troubleshooting docs in the repo.
- [ ] Solution document ≤ 4 pages read by every teammate.
- [ ] Video 3–5 min with subtitles.

**Sign-off**

| Name | Role | Approved (date) |
|---|---|---|
| | Product | |
| | Tech lead | |
| | Backend / distributed | |
| | Frontend | |
| | Design | |
| | Video / pitch | |

---

## 21. Traceability

Each `[M]` requirement is covered by at least one automated test or one demo-checklist step. Tests reference requirement IDs in their names (method: technical-decisions doc).

---

## 22. Glossary

| Term | Meaning |
|---|---|
| CHU / EPH / EHS / EPSP | University hospital / public hospital / specialised hospital / local health establishment |
| Bureau des entrées (BE) | Central admission office of a hospital |
| Fiche d'évacuation / de réception | Paper forms of an inter-hospital transfer (Instruction 007/2006) |
| Lettre d'orientation | Referral letter |
| Contre-référence | Reply to the referring doctor |
| MDO | Maladies à déclaration obligatoire, notifiable diseases |
| SEMEP / DSP / INSP | Hospital epidemiology unit / wilaya health directorate / national public-health institute |
| CNAS | National social-insurance fund |
| PCH | Pharmacie Centrale des Hôpitaux |
| IPA | Institut Pasteur d'Algérie |
| NIN | National identification number |
| ANPDP | National personal-data protection authority |
| DPO | Data protection officer |
| Peer | Any participant in the network, including this hospital |
| Consensus | How peers agree: for patient records, the home peer alone orders and commits versions (single writer); for network membership, a majority of hospitals agrees (Raft) |
| Home peer | The hospital that created a record; its only writer |
| Node | One hospital's installation (`node-03`) |
| FHIR | HL7 Fast Healthcare Interoperability Resources |

---

## 23. References

- **Challenge:** DevFest Algiers 2026, Challenge 01 brief: `1. DevFest challenge - Hospital Infrastructure.pdf`.
- **Research:**
  - `reports/Algerian hospital internal operations.md`
  - `reports/Algerian hospital ecosystem communication.md`
  - notes in `research_notes/`
- **Data model:** `docs/Architecture/04-data-model.md`.
- **Code:** `Saga-comic-sans/saga-core` (`web/` front-end; `docs/architecture.md`, `nats-architecture.md`, `node-lifecycle.md`, ADRs).
- **PRD method:**
  - EARS: https://alistairmavin.com/ears/
  - Given/When/Then: https://martinfowler.com/bliki/GivenWhenThen.html
  - ISO/IEC 25010:2023: https://www.iso.org/standard/78176.html
  - HL7 FHIR R4: https://hl7.org/fhir/R4/
  - GitHub Spec Kit: https://github.com/github/spec-kit
