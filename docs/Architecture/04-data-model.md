# Data model — SAGA

**Version 4, 2026-12-11: no replicas.** Aligned with `saga-core` ADR-005 and migrations `00012`–`00014` (`origin_peer_id`, local `version`, outbox notify, dead letters), and with the node API (`backend/api/openapi.yaml`). Version 3 followed the built front-end; version 2 the Figma file `saga-devfest`.

One hospital = one instance = one **Peer** (a *node*, e.g. `node-a`). Every other hospital, clinic, lab, pharmacy or authority is also a Peer. Users work **inside a department** (department switcher "Cardiology · CHU Alger"). Inter-hospital work runs through **workflows** that hospitals define, publish to the network and launch.

Tags: **[UI]** built in the front-end · **[arch]** defined by the `saga-core` architecture (back-end; built or planned as stated) · **[model]** needed by the requirements, not built yet. Front-end names are given as `code` (e.g. `Hospital`, `NetworkRequest`) where they differ from the model names.

## What changed from version 3

| Change | Why (code) |
|---|---|
| **No replicas** (D-27): a node stores only its own rows. Removed `home_peer_id`, `last_synced_at`, business-table `hlc`, Entry `sync_state`, the single-writer rule and correction proposals to a home peer | ADR-005; migration `00012` |
| `origin_peer_id` on Subject, Entry (record versions), Resource, WorkflowDefinition and Actor: `NULL` = created here, otherwise the sender of a **send**; the receiver owns the row | ADR-005 |
| `version` is a **local** optimistic-locking counter (`If-Match`, 409 on conflict), never compared between nodes; WorkflowDefinition `version` renamed `published_version` | `00012` |
| Unique keys split: `mrn` and workflow `code` unique among local rows and per sender | `00012` |
| References to another node's staff or departments in received data stored as **text**, never as foreign keys | ADR-005 |
| One node id format `node-a` (`NODE_ID`); `peers` is a local projection of membership from `PEERS` (PD later); peer display profiles of other nodes are demo data (`profile_is_demo`) | ADR-005 |
| Dropped `peers.is_coordinator` and `node_settings.sync_interval_sec` (no coordinator node, no periodic sync) | `00012` |
| **Sync envelope** rewritten as the send envelope (`to`, `occurred_at`; no cross-node `version`); added **DeadLetter** | `events.md`, `00014` |

## What changed from version 2

| Change | Why (code) |
|---|---|
| ~~**Single-writer ownership**~~ (superseded in v4 by D-27): every record has a `home_peer_id`; only that peer writes it; others hold read-only replicas with `last_synced_at`. Entry `consensus_state` replaced by `sync_state`. Majority agreement (Raft) only for network metadata (**Member** record) | `docs/architecture.md` core rules |
| **Sync envelope**: every inter-hospital change is an **Event** in an **Outbox** row, delivered once through an **Inbox** row; ids are UUID v7, ordering uses a hybrid logical clock (`hlc`) | `docs/architecture.md`, `nats-architecture.md` |
| **Member** (network membership: addresses, CA fingerprint, approved/revoked, lease) and **Invite** (6-digit join code) | `service-discovery.md`, `/join` |
| **AssistantThread / AssistantMessage / AssistantSource** | `/assistant` |
| **Actor** gains `phone`, `title`, `shift`, `last_active_at`, `network_admin`; **Role** is a fixed list in the demo | Settings › Members |
| **Preferences** and **NodeSettings** as built | Settings |
| FieldDefinition type `checkbox`; Patient status `transfer`; Vitals with range and state | Patients, record |
| Resource status `on_loan`, `level`; WorkflowDefinition `code`, `description`, `nearest_first`, `max_responders`, `response_minutes`, `escalate_to`, block `approval`, resource kinds `records`, `staff`; field types `text`, `number`, `select`, `date` | Resources, workflow builder |
| WorkflowRun status as built: `pending`, `accepted`, `declined`, `fulfilled`, `expired`; `direction` incoming/outgoing | Workflows › Incoming / Outgoing |
| Analytics: request funnel and requests per hospital | Analytics |
| Integration kept as **[model]** (not built) | Settings |

## What changed from version 1

| Change | Why (screen) |
|---|---|
| **FieldDefinition**: custom columns on the patient schema of a department (type, format, required, share with network) | Patients · Add column |
| **Subject** gains MRN, blood type, structured **Allergy**, per-department **status** and custom values | Patients table, Patient record |
| **Record**: the department dossier of a patient, rich document with sections, live co-editing, versions (`v14 · live`), signed entries | Patient record |
| **Comment** (with @mentions, attached to a section) | Patient record · Comments |
| **ShareGrant** (read-only share with a hospital, purpose, expiry) and **AccessRequest** (request access to a record at another node) | Patient record "Share with hospital", ⌘K "Request access · offline node" |
| **Resource** now covers beds, equipment, blood bank and pharmacy stock in one table; **Item** merged into it; **Loan** added; `shared` = offered to the network; safety stock | Resources |
| **Request types are no longer fixed**: a **WorkflowDefinition** (trigger, executors, required data, resource, targets, danger level, response rules, escalation, notifications) is built, versioned and published to the network; a **WorkflowRun** is one launch; each target answers with a **Response** | Workflows, Workflow builder |
| **Peer** gains `node_id`, latency, sync progress, shared-resource counters | Network |
| **Episode** gains ICD-10 diagnosis and flow-stage timestamps | Analytics |
| **Notification** (bell, SMS on-call, banner in all hospitals) | Workflow builder, top bar |
| **Membership** (owner / member), **Integration** + delivery log, user **Preferences** | Settings |
| Templates and Views kept; modules become **department presets** (not shown in the UI yet) | — |

## Common fields (every entity)

| Field | Purpose |
|---|---|
| `id` | UUID v7, globally unique → sync without duplicates |
| `origin_peer_id` | `NULL` = created on this node; otherwise the peer that **sent** it. The receiver owns the row (D-27) [arch] |
| `created_by`, `created_at`, `updated_at` | Authorship |
| `version` | Local optimistic-locking counter, incremented on every change; never compared across nodes [arch] |
| `custom` | JSON of custom-field values (see FieldDefinition) |

## Organisation and people

### Peer — a node in the network (includes self) [UI]
| Field | Notes |
|---|---|
| `node_id` | `node-a`; shown in mono everywhere (`NODE_ID`) |
| `name`, `kind` | `CHU Oran`; kind `chu`, `eph`, `ehs`, `epsp`, `clinic`, `lab`, `pharmacy`, `dsp`, `semep`, `insp`, `cnas`, `civil_status`, `pch`, `blood_centre`, `ipa`, `protection_civile` |
| `tier` | `primary` (hospital: votes on network membership) · `secondary` (clinic, lab, pharmacy) · `authority` (reports only) |
| `wilaya`, `lat`, `lng` | Map (MapLibre + OpenStreetMap, cached for offline) |
| `status` | `local` (this hospital) · `online` · `syncing` · `offline` (filter: All / Online / Issues) |
| `latency_ms`, `last_sync_at`, `last_seen_at`, `sync_progress` | `42 ms`, `last sync 1 min ago`, `syncing 64%`, `last seen 3 h ago`. Demo data today; to come from PD leases, per-peer consumer lag and gRPC [arch] |
| `profile_is_demo` | True for other nodes' seeded profiles (name, city, coordinates, capacity) until PD and gRPC provide them [arch] |
| `removed` | Peer no longer in `PEERS`; rows are never deleted [arch] |
| `city` | `Oran` |
| `public_key`, `endpoint` | Identity and address; see **Member** for the network view [arch] |
| `is_self` | "this hospital" / "you" |
| `role_coordinator` | Product role: the peer named as "Network coordinator" escalation target (D-21). Not a technical coordinator: no node coordinates the network [model] |

Derived for the hospital card (front-end `Hospital`): `beds {free, total}`, `oNegUnits`, `ventilators`, `sharedResources`, `sharedWorkflows`, `departments` (from that peer's **shared** Resources and published workflows).

### Member — network membership record (metadata, agreed by majority) [arch]
| Field | Notes |
|---|---|
| `node_id` | Must match the name in the node's certificate |
| `grpc_addr`, `nats_addr`, `pd_addr` | Addresses peers dial |
| `ca_fingerprint` | Fingerprint of the node's intermediate CA |
| `status` | `approved` · `revoked` |
| `lease_expires_at` | Liveness lease |

Stored by the metadata service (PD, Raft). Never holds patient data. Nodes cache the last known list and keep working without quorum. Settings › Network and sync › Trusted nodes is a view of it.

### Unit — department [UI]
| Field | Notes |
|---|---|
| `name` | `Cardiology`. Demo: fixed `cardiology`, `emergency`, `icu`, `pediatrics`, `maternity`, `surgery`, `oncology` [UI] |
| `head`, `beds`, `floor` | `Dr. Yacine Haddad`, `64`, `Building B · floor 2` [UI] |
| `parent_id` | Optional hierarchy |
| `wards` | Locations inside the department: `Cardio A`, `Cardio B`, `ICU`, `Step-down`, `Day hospital` (Location entity below) |
| `head_actor_id` | Chef de service [model] |
| `patient_schema` | List of FieldDefinitions (custom columns) |
| `preset_key` | Department preset used to create it [model] |

### Location [UI]
| Field | Notes |
|---|---|
| `unit_id`, `name`, `kind` | `Cardio B · floor 2`, `ICU · floor 3`, `Blood bank · fridge 1`, `Cardio A · bay 7`; kind `ward`, `room`, `bay`, `storage` |
| `bed_capacity` | For bed-occupancy-by-ward analytics |

### Actor — a person [UI]
| Field | Notes |
|---|---|
| `name`, `email`, `initials`, `avatar` | `Dr. Y. Haddad` |
| `origin_peer_id` | Guests come from another peer |
| `memberships` | Units the actor can switch to (department switcher) |
| `title`, `phone` | Profile |
| `shift` | `on_shift` · `on_call` · `off`; on-call people get workflow SMS |
| `last_active_at` | Members list |
| `network_admin` | "Make network admin": manages members and hospital settings |
| `guest_until` | Temporary access [model] |
| `public_key` | Signs entries |

### Membership [UI]
| Field | Notes |
|---|---|
| `actor_id`, `peer_id` | |
| `org_role` | `owner` · `member` [model]; the built UI uses `Actor.network_admin` for now (D-23) |
| `unit_ids`, `role_ids` | Clinical roles per department |

### Role [model: configurable, D-23 · UI: fixed list for now]
| Field | Notes |
|---|---|
| `name` | Built list: `Attending physician`, `Resident`, `Head nurse`, `Nurse`, `Head of blood bank`, `Biomedical engineer`, `Pharmacist`, `Administrator`. Workflow executor roles are free text (`Intensivist`, `On-call doctor`) [model: transfer officer, biologist, DPO] |
| `permissions` | `{action, object_type, scope}`; actions `create`, `read`, `edit`, `sign`, `share`, `launch_workflow`, `answer_workflow`, `manage_schema`, `manage_workflows` |

### Preferences [UI]
`actor_id`, `locale` (`en`, `fr`, `ar`; Arabic is RTL), `theme` (`light`, `dark`, saved on the device), `notify_critical` (always on), `notify_requests`, `notify_records` (comments and mentions), `digest` (`off`, `daily`, `weekly`).

### NodeSettings [UI]
`hospital_name`, `node` (`node-a`), `share_by_default` (new free beds and idle equipment offered to the network), `offline_mode` (demo: simulate a network outage).

### Invite and credentials [UI]
**Invite**: `peer_id`, `node`, `code` (6 digits), `email`, `role`, `unit_id`, `expires_at` [model], `used_at`. **Credential**: password (≥ 12 characters at join), second factor (security key or authenticator app, required for record access). **Session**: device, signed-in at, last seen (Settings › Security › Active sessions).

## Patients

### FieldDefinition — custom column on a department's patient schema [UI]
"Adds a field to the patient schema of Cardiology. Existing records get an empty value."
| Field | Notes |
|---|---|
| `unit_id` | Schema owner |
| `key`, `label` | `cnas_no`, `CNAS no.` |
| `type` | `text` · `number` · `date` · `select` · `person` · `file` · `checkbox` |
| `options` | For `select` |
| `format` | Optional mask, e.g. `## #### #### ##` |
| `required` | "New patients cannot be saved without it" |
| `share_with_network` | "Sent with records exchanged between hospitals" |
| `position`, `visible` | Column order; Columns menu |
| `system` | True for built-in columns (MRN, Patient, Age · Sex, Blood, Ward · Bed, Attending, Status, Allergies) |

Values are stored in `Subject.custom[unit_id][key]`. Only fields with `share_with_network = true` leave the node. Seeded custom field: `cnas` (`CNAS no.`, number, format `## #### #### ##`, shared). Built-in columns can be hidden, not removed.

### Subject — the patient [UI]
| Field | Notes |
|---|---|
| `mrn` | Hospital record number, `0042-7781` (mono) |
| `nin` | National ID, primary matching key across peers [model] |
| `name`, `birth_date`, `sex` | Age shown as `34 · F` |
| `blood_type` | `O−`, `A+`, … |
| `allergies` | List of **Allergy** |
| `identity_status` | `provisional` · `verified` · `disputed` [model] |
| `merged_into_id` | After reconciling duplicates [model] |
| `phone`, `wilaya` | Contact and origin [UI] |
| `custom` | Per-department custom values (e.g. CNAS no.) |

### Allergy [UI]
`subject_id`, `substance` (`Penicillin`), `note` ("Do not prescribe penicillin-class antibiotics"), `confirmed_at`, `confirmed_by`. Shown in Alert red with an icon.

### Episode — the patient's stay in a department [UI]
| Field | Notes |
|---|---|
| `subject_id`, `unit_id` | |
| `status` | `admitted` · `critical` · `observation` · `outpatient` · `transfer` · `discharged` (tabs with counts on Patients) |
| `summary` | Second line in the table: "Admitted 2 Dec · chest pain", "Post-op day 2 · CABG", "Transferred from CHU Oran", "Awaiting transfer → EPH Blida" |
| `attending_id` | `Dr. Y. Haddad` |
| `location_id`, `bed_resource_id` | `Cardio B · 12B` |
| `admitted_at`, `discharged_at` | |
| `reason` | Reason for admission |
| `diagnosis` | `{code, label}`: `I21.4`, `NSTEMI` (Top diagnoses); `Pending diagnosis` at admission |
| `flow` | Timestamps `arrived_at`, `triaged_at`, `treatment_at`, `admitted_at`, `discharged_at` (Patient flow today: Waiting, Triage, In treatment, Admitted, Discharged, with medians) |
| `from_peer_id`, `to_peer_id` | Transfers |

### Record — the department dossier [UI]
One per Subject per Unit. Header: name, sex · age · department · bed, MRN, allergy chip, `node-a · local` (or `received from node-b` for a record that arrived by a send).
| Field | Notes |
|---|---|
| `subject_id`, `unit_id` | "MEDICAL RECORD · CARDIOLOGY" |
| `sections` | Ordered sections, each an **Entry**: identity card (date of birth, blood type, attending, admitted), allergy alert, clinical notes (dated), reason for admission, current treatment, vitals |
| `live_version` | `v14 · live` |
| `tabs` | Dossier · Timeline · Files |
| `saved_at`, `synced_at` | "Saved on this node · synced 3 s ago" |

Live presence ("2 editing now", cursor label "Dr. N. Saidi") is transient, not stored; edits are stored as Entry versions. Built: the dossier is one rich-text document (`recordHtml`); each save makes a new version (`v15 · live`); **Restore** copies an old version into a new one.

### Entry — a recorded fact (record section, note, result, form) [UI]
| Field | Notes |
|---|---|
| `record_id`, `subject_id`, `episode_id`, `run_id` | Context |
| `template` | `clinical_note`, `reason_for_admission`, `prescription`, `vitals`, `lab_result`, `imaging_report`, `discharge_summary`, `fiche_evacuation`, `fiche_reception`, custom template keys |
| `content` | Rich text or JSON (e.g. prescription rows) |
| `status` | `draft` → `signed` ("Sign entry"); `amended`, `superseded` |
| `prev_version_id` | Version chain (Versions tab); nothing is overwritten |
| `author_id`, `signed_by_id`, `signature` | |
| `share_scope` | `local` · `shared` · `restricted` |
| `visible_to` | For `restricted` |
| `legal_basis` | `care_team` · `consent` · `legal_duty` · `public_interest` |
| `origin_peer_id`, `received_at` | Set when the entry arrived by a send (share, run); shown as "received from node-b · date". The receiver may edit it locally; no stale flag: the sender's later changes arrive only by a new send [arch] |

**Prescription rows** [UI]: `medication`, `dose` (`2.5 mg`), `frequency` (`Once daily`, `SC every 12 h`), `prescribed_by`, `prescribed_at`. A dose change is a new version and an activity item ("changed Bisoprolol from 1.25 mg to 2.5 mg").
**Lab result** [UI]: `test` (`Troponin I`), `value`, `unit`, `section` (`Biochemistry`), `received_at`.
**Vitals** [UI]: `taken_at` and per measurement `label`, `value`, `unit`, `range` (reference), `state` (`normal` · `watch` · `critical`).

### Comment [UI]
`record_id`, `section` ("on Clinical notes"), `author_id`, `body`, `mentions` (`@Dr. Haddad`), `replies` (or `parent_id`), `resolved` [model]. Comments travel with the record when it is shared.

### File [UI]
`record_id`, `name`, `mime`, `size`, `hash`, `uploaded_by`. Record "Files" tab; also FieldDefinition type `file`.

### ShareGrant — record shared with another hospital [UI]
| Field | Notes |
|---|---|
| `record_id` or `subject_id` | |
| `peer_id` | `CHU Oran` |
| `mode` | `read_only` (UI label) · `read_write` [model]. Since D-27 the receiver always owns its copy; "read-only" means it cannot change the sender's record |
| `purpose` | "for second opinion"; required in the share dialog (D-24, to build) |
| `expires_at` | Chosen in the share dialog, default 7 days (D-24) |
| `legal_basis`, `granted_by` | |
| `status` | `active`, `expired`, `revoked` |

### AccessRequest [UI]
`subject_id`, `holder_peer_id` (EPH Blida), `requested_by`, `reason`, `status` (`pending` · `queued` when the node is offline · `granted` · `denied`).

## Resources

### Resource — beds, equipment, blood, pharmacy [UI]
| Field | Notes |
|---|---|
| `unit_id`, `location_id` | `Cardio B · floor 2` |
| `category` | `beds` · `equipment` · `blood_bank` · `pharmacy` (tabs with counts) |
| `name`, `code` | `Ventilator · Hamilton C3`, `VEN-ICU-02` (mono) |
| `tracking` | `unit` (one bed, one device) · `quantity` (blood units, drug stock) |
| `quantity`, `quantity_unit` | `8 units` |
| `safety_stock` | Front-end `threshold`. `Safety stock: 10 units` → "Below safety stock", "Low stock" (Alert red) |
| `status` | `available` · `ready` · `in_use` · `maintenance` · `reserved` · `on_loan` · `low_stock` (set automatically when `quantity < safety_stock`) |
| `group`, `level`, `level_label` | Grouping (`Beds · Cardio B`), fill level 0–100 %, `8 units` |
| `availability_note` | `Occupied`, `Free`, `Idle`, `Battery 100%`, `Back 12 Dec`, `First expiry 18 Dec`, `Reserved for OR 3 at 14:00`, `Calibration due` |
| `shared` | Toggle: offered to the network; default from `NodeSettings.share_by_default` |
| `loaned_to` | Peer, when `on_loan` |
| `occupant_subject_id`, `since` | Bed 12B: "Amina Belkacem · since 2 Dec" |
| `expiry`, `lot` | Pharmacy and blood |

KPI cards: Beds available `12 / 64` (81% occupied), Ventilators free `3 / 10`, O− blood units `8` (Below safety stock), Shared with network `5` (2 on loan).

### Booking [UI]
`resource_id`, `subject_id`, `episode_id`, `run_id`, `start`, `end`, `status` (`planned`, `active`, `done`, `cancelled`). Beds, OR slots, platelets reserved for OR 3.

### Movement [UI]
`resource_id`, `quantity`, `from` (location or peer), `to`, `reason` (`dispense`, `reserve`, `loan_out`, `loan_return`, `transfer_in`), `run_id`, `at`, `by_id`.

### Loan [UI]
`resource_id`, `quantity`, `to_peer_id` (`CHU Oran`), `run_id`, `since`, `due_at`, `status` (`on_loan`, `returned`). "2 on loan to CHU Oran".

## Workflows (inter-hospital and internal requests)

### WorkflowDefinition — built in the Workflow builder, published to the network [UI]
| Field | Notes |
|---|---|
| `code`, `name`, `description` | `WF-014`, `Blood transfer request`, "when to use it" |
| `defined_by_peer_id` | "Defined by" column |
| `version`, `status` | `Draft · v3`; `draft` · `active` · `archived`; History |
| `published_at`, `published_version` | "Publish to network" sends the definition to peers (`workflow.published`); each peer stores it as a received row |
| `blocks`, `edges`, `layout` | Canvas graph: nodes `{id, kind, x, y}`, kinds `trigger`, `executors`, `data`, `resource`, `targets`, `danger`, `approval`, `notify`, `response` |
| `runs` | Launch count |

Blocks:
| Block | Fields |
|---|---|
| **Trigger** | `kind` `manual`; `launch_from` `workflows`, `patient_record`, `command_palette` |
| **Executors** | `roles` (`Head of blood bank`, `On-call doctor`), `scope` (`any_department_this_hospital`) |
| **Required data** | Form fields `{id, label, type, required, options}`, types `text` · `number` · `select` · `date`: `Patient MRN` Text req., `Blood type` Select req., `Units` Number req., `Clinical note` Text |
| **Resource** | `resource_kind` (`bed`, `equipment`, `blood`, `pharmacy`, `records`, `staff`), `resource_ref` (`O− packed red cells`, Blood bank), `quantity_from` field (`Units`), `reserve_on` `accept` |
| **Targets** | `targets` `all` or list of `peer_ids`; `nearest_first`; `max_responders` 1, 2, 3 or 5 ("first 3 to accept") |
| **Danger level** | `low` (answer within 24 h) · `medium` (4 h) · `high` (1 h, paged on call) · `critical` (10 min, then escalate); `response_minutes` |
| **Approval** | Optional approval before sending [UI block, settings shared with Danger] |
| **On response** | `accepted` → actions (`reserve_units`, `notify_requester`); `declined` → `ask_next_hospital` |
| **Escalation** | `escalate`, after `response_minutes`, `escalate_to` (`Network coordinator`, `Director of the hospital`, `Regional health office`) |
| **Notify** | `notify_sms` (on-call executors at every target hospital), `banner` (every screen of all hospitals until answered; Critical only) |

Built-in definitions shipped as templates cover the 24 documented cases (transfer, referral, sample, opinion, blood, loan, PCH order, CNAS approval, MDO report, birth/death declaration, mass-casualty alert). Seeded in the front-end: WF-014 Blood transfer request, WF-011 ICU patient transfer, WF-009 Ventilator loan, WF-007 Second opinion on imaging, WF-005 Pharmacy stock exchange, WF-003 Mass casualty alert, WF-016 Maternal or newborn transfer (D-26), WF-002 Dialysis slot request.

### WorkflowRun — one launch (front-end `NetworkRequest`) [UI]
| Field | Notes |
|---|---|
| `definition_id`, `definition_version` | |
| `launched_by`, `launched_from` | Workflows, patient record, ⌘K |
| `from_unit_id`, `from_peer_id` | |
| `subject_id`, `episode_id` | When patient-related |
| `title`, `detail` | "CHU Oran requests 4 units of O− packed red cells" |
| `direction` | `incoming` · `outgoing` (relative to this node) |
| `data` | Values of the Required-data fields (front-end `values`; `response` holds the answer note) |
| `danger`, `due_at` | From danger level |
| `targets` | Resolved peers |
| `status` | Built: `pending` ("Waiting") → `accepted` · `declined` → `fulfilled`; `expired`. Model adds `queued` (offline), `escalated`, `cancelled` |
| `responder`, `responded_at` | First answer, shown in Outgoing |
| `parent_id` | Forward chain |
| `legal_basis` | Required to leave the node |
| `recorded_after`, `channel` | Agreed by phone/paper during outage [model] |

Workflows page tabs: **Workflows** (definitions), **Incoming** (runs waiting for this hospital's answer; count on the nav), **Outgoing**, **History**.

### Response — one target's answer [UI]
`run_id`, `peer_id`, `responder_id`, `decision` (`accepted` · `declined` · `no_answer`), `reason` (mandatory when declined), `answered_at`, `reserved_movement_id`.

### Notification [UI]
`actor_id` or `peer_id`, `kind` (`request`, `alert`, `record`, `sync`, `system`), `channel` (`in_app` bell · `sms` · `banner`), `run_id`, `title`, `body`, `href` (link to the screen), `at`, `read`.

## Audit, settings, customisation

### Event — audit log and activity feed (append-only) [UI]
| Field | Notes |
|---|---|
| `object_type`, `object_id`, `action` | `create`, `read`, `update`, `sign`, `share`, `deny`, `sync`, `merge`, `comment` |
| `actor_id`, `peer_id`, `at` | |
| `from`, `to` | Settings · Activity columns "Action / From / To"; record activity "changed Bisoprolol from 1.25 mg to 2.5 mg" |
| `prev_hash`, `hash`, `signature` | Tamper-evident chain |

Record "Activity" tab (kinds `edit`, `lab`, `share`, `sync`, `admit`, `comment`, `transfer`) and Settings › Audit log (`actor`, `action`, `target`, `at`, `node`) are filtered views of Event.

### Send envelope, Outbox, Inbox and DeadLetter [arch, built]
Everything that leaves a node is a **send**: an event with `event_id` (UUID v7), `origin` (node id), `to` (node ids or `all`), `type` (registered), `aggregate`, `aggregate_id`, `hlc` (hybrid logical clock), `schema_version`, `occurred_at`, `data`. Schema: `saga-core/backend/events/v1/envelope.schema.json`.
- **Outbox** row: written in the same transaction as the business change, with `to_peer_ids` (`NULL` = all); the relay publishes one message per target (message id = `event_id`, or `event_id:target`), so the broker drops duplicates.
- **Inbox** row: `event_id` recorded in the same transaction as the receiver storing the data as its own; a duplicate is skipped. Ack after commit.
- **DeadLetter**: `origin_node`, `subject`, `stream_seq`, `deliveries`, `reason`, `data`, `failed_at`; a message that cannot be applied after 5 deliveries.
- Reads of another hospital's data are **live reads** (gRPC, planned): shown, not stored; "unavailable" when the peer is down. There is no local copy to fall back to.
Details: [Back-end 03](../Back-end/03-requests-and-exchanges.md), [Back-end 04](../Back-end/04-sync-and-consensus.md).

### AssistantThread / AssistantMessage / AssistantSource [UI]
**AssistantThread**: `title`, `created_at`, `updated_at`, `subject_id` (when asked from a record), `messages`. **AssistantMessage**: `role` (`user`, `assistant`), `text`, `at`, `sources`. **AssistantSource**: `kind` (`patient`, `resource`, `hospital`, `request`), `id`, `label`, `sub`. Local to the node, never sent; an answer that uses patients writes an Event `asked the assistant about`.

### Integration [model]
`kind` (`webhook`), `url`, `secret`, `status` (`connected`, `disconnected`), owner-only; **Delivery** log `{integration_id, event_id, status, attempt, at}`. Webhook payloads must not contain patient data unless a ShareGrant or legal basis allows it. Not in the built Settings.

### Template — custom record type ("custom table") [model]
As v1: rows are Entries; `fields`, `workflow`, `share_scope_default`, `system`. Not in the UI yet; custom **columns** (FieldDefinition) are.

### View — saved screen [UI]
Tabs, filters (`All wards`, `All statuses`, `Any attending`), `Columns`, `Group by type`, sort, pagination are saved views over a primitive. Fields: `source`, `filters`, `columns`, `sort`, `group_by`, `display` (`table`, `map`, `canvas`, `chart`), `roles`.

### Department preset [model]
Replaces "Module". A preset creates a Unit with its locations, patient schema (FieldDefinitions), record sections (Entry templates), resources and starter workflows. Presets are listed in the catalogue below. Installing presets is not shown in the UI yet.

## Search (⌘K) [UI]
Searches local data and network: **Patients**, **Records & results**, **Across the network** (Subjects held by other peers: "Shared read-only · admission 2024" or "Request access · offline node"; hospitals by name or city), **Resources**, **Workflows**, **Actions** (New patient, Switch department, Launch workflow, Ask the assistant). Matches name, MRN and CNAS no. Footer: "6 of 7 hospitals reachable". Scope toggle: this hospital / All hospitals. Network results return only what ShareGrants or legal basis allow.

## Analytics (derived, no new storage) [UI]
| Widget | Source |
|---|---|
| Admissions per month, year vs previous | Episode `admitted_at` |
| Bed occupancy | Resource beds `in_use / total` |
| Bed occupancy by ward | Location `bed_capacity` vs occupied beds |
| Average stay, Length of stay histogram, median | Episode `admitted_at`–`discharged_at` |
| Inter-hospital requests, incoming | WorkflowRun |
| Patient flow today with medians | Episode `flow` |
| Top diagnoses | Episode `diagnosis_icd10` |
| Alerts ("ICU is full · 2 transfer requests sent") | Resource + WorkflowRun |
| Request funnel: received, accepted, fulfilled, within deadline | WorkflowRun `status`, `responded_at` vs `due_at` |
| Requests sent and received per hospital | WorkflowRun `direction`, peers |
Period: Weekly / Monthly / Yearly. Export report (CSV).

## Relations

```mermaid
erDiagram
  PEER ||--o{ UNIT : has
  PEER ||--o{ MEMBERSHIP : has
  ACTOR ||--o{ MEMBERSHIP : holds
  UNIT ||--o{ LOCATION : has
  UNIT ||--o{ FIELD_DEFINITION : schema
  UNIT ||--o{ RESOURCE : owns
  SUBJECT ||--o{ ALLERGY : has
  SUBJECT ||--o{ EPISODE : has
  SUBJECT ||--o{ RECORD : has
  RECORD ||--o{ ENTRY : sections
  RECORD ||--o{ COMMENT : has
  RECORD ||--o{ FILE : has
  RECORD ||--o{ SHARE_GRANT : shared_by
  SHARE_GRANT }o--|| PEER : to
  ENTRY |o--o| ENTRY : prev_version
  RESOURCE ||--o{ BOOKING : has
  RESOURCE ||--o{ MOVEMENT : moves
  RESOURCE ||--o{ LOAN : lent
  WORKFLOW_DEFINITION ||--o{ WORKFLOW_RUN : launches
  WORKFLOW_RUN ||--o{ RESPONSE : gets
  RESPONSE }o--|| PEER : from
  WORKFLOW_RUN ||--o{ NOTIFICATION : sends
  WORKFLOW_RUN |o--o{ WORKFLOW_RUN : forwards
  EVENT }o--|| ACTOR : by
  PEER ||--|| MEMBER : listed_as
  ACTOR ||--o{ ASSISTANT_THREAD : asks
  ASSISTANT_THREAD }o--o| SUBJECT : about
```

## FHIR mapping

| Model | FHIR |
|---|---|
| Peer | Organization + Endpoint |
| Unit, Location | Organization (department), Location |
| Actor, Membership, Role | Practitioner, PractitionerRole |
| Subject, Allergy | Patient, AllergyIntolerance |
| Episode | Encounter (+ Condition for ICD-10) |
| Record, Entry | Composition, Observation, DiagnosticReport, MedicationRequest, DocumentReference |
| Comment | Communication |
| ShareGrant, AccessRequest | Consent, Task |
| Resource, Booking, Movement, Loan | Device, Location, Slot, Appointment, SupplyDelivery, BiologicallyDerivedProduct, Medication |
| WorkflowDefinition, WorkflowRun, Response | PlanDefinition / ActivityDefinition, Task, ServiceRequest, Task output |
| Notification | Communication |
| Event | AuditEvent, Provenance |
| FieldDefinition | Extension definitions (StructureDefinition) |
| AssistantThread | none (local only, never exchanged) |
| Member | Endpoint (network metadata) |

## Rules

1. Nothing is deleted: corrections create a new Entry version; signed entries are immutable.
2. Every WorkflowRun, ShareGrant and shared Entry needs a `legal_basis`; otherwise it is denied and logged.
3. Peer `tier` caps access: `secondary` only sees runs and entries addressed to it; `authority` only receives reports.
4. Offline: runs and shares stay `queued` in the outbox and are delivered once on reconnection (deduplicated by `event_id`). Edits are saved on the local node first ("Saved on this node").
5. Identity conflict on receipt → `identity_status = disputed` until a human merges.
6. **No replicas** (D-27): a node writes only its own rows. Data received by a send is stored as the receiver's own row with `origin_peer_id`; the receiver may change it like any of its rows; its changes stay local and are not sent back unless it makes a new send (D-27 revises D-16). To change the sender's own record, ask that hospital (a workflow run). Network membership (Member) is the only state agreed by majority (Raft).
7. Custom fields leave the node only if `share_with_network = true`.
8. A ShareGrant expires automatically at `expires_at`; reads after expiry are denied and logged.
9. Declining a WorkflowRun requires a reason; unanswered runs escalate at `due_at` to `escalate_to` if the definition says so.
10. Every send goes through the Outbox and every receipt through the Inbox: exactly-once effect, no blocking call to another hospital for a write.
11. The assistant reads only this node's data and never sends it out.
12. Foreign keys always point at local rows; references to another node's staff or departments in received data are stored as text.

## Case coverage

| Case | Model |
|---|---|
| Referral and reply | Workflow `referral` → Response + Entry back |
| Evacuation / transfer (incl. maternal, neonatal, air, private clinic) | Workflow `transfer` + Entries `fiche_evacuation` / `fiche_reception`; Episode status `transfer` |
| Out-of-wilaya, DSP coordination, regulation centre | Escalation to coordinator peer; `parent_id` forward |
| SAMU / Protection civile drop-off | Run with `recorded_after` |
| Mass casualty | Workflow with targets `all`, danger `critical`, banner in all hospitals; Peer shared capacity |
| Lab sample, exam elsewhere, telemedicine opinion | Workflow `service` + Booking / Movement + Entry result; ShareGrant read-only for second opinion |
| Blood, PCH order, drug loan | Workflow with Resource block, Movement, Loan (e.g. Blood transfer request) |
| CNAS prise en charge, billing, care abroad | Workflow `approval` → CNAS peer |
| MDO, epidemic alert, haemovigilance, pharmacovigilance, registries | Workflow `report` (periodic, or urgent with danger level) |
| Birth, death, maternal death | Workflow `report` → civil status / DSP; sealed part = `restricted` Entry |
| Visiting team (jumelage) | Actor with `guest_until` |
| Record at another hospital | ⌘K network search → ShareGrant (read) or AccessRequest |
| Organ transplant matching | Out of scope (not operational in Algeria) |

## Department presets

> Formerly "Module catalogue". Each preset below lists what it creates. Request `type:subtype` notation now maps to **starter workflow definitions**; `Item` now means a Resource with `tracking = quantity`. Presets are not shown in the UI yet.

Notation: `sends` / `accepts` = Request `type:subtype`. Templates list their fields; every template also has the common fields and `subject`, `episode` links where relevant. `[ext]` = feature that talks to other peers.

### 1. Admin (always installed)
| Feature | What it does | Primitives |
|---|---|---|
| `hospital_setup` | Name, kind (EPH, CHU…), wilaya, coordinates, keys | Peer (self) |
| `modules` | Install / uninstall modules, toggle features | ModuleInstall |
| `units` | Create services, units, set chef de service | Unit |
| `roles` | Define roles and permissions | Role |
| `staff` | Invite actors, assign roles and units, guest access | Actor |
| `templates` | Create custom tables | Template |
| `views` | Build dashboard pages | View |
| `audit` | Browse and verify the event chain | Event |
| `public_health` `[ext]` | Weekly MDO report (incl. "néant"), urgent alerts, vigilance reports | Request `report:mdo`, `report:alert`, `report:vigilance` |

Templates
```yaml
mdo_declaration: {disease: select(MDO list), onset_date: date, age: number, sex: select, commune: text, wilaya: text, lab_confirmed: bool, anonymised: bool}
vigilance_report: {kind: select(pharmaco, materio, haemo), product: text, event: long_text, severity: select(serious, non_serious), date: date}
```
Views: `staff` (table), `audit` (table), `reports_due` (list, request type=report status=draft).

### 2. Network (always installed)
| Feature | What it does | Primitives |
|---|---|---|
| `contacts` | Saved hospitals and participants, kind, tier, capabilities | Peer |
| `map` | Peers on cached map, ranked by distance, filter by capability / free beds | Peer, View `map` |
| `peer_history` | All requests and entries exchanged with one peer | Request, Entry, Event |
| `inbox_outbox` `[ext]` | Incoming / outgoing requests, statuses, queued while offline | Request |
| `forward_escalate` `[ext]` | Forward refused request to another peer or DSP | Request `parent_id` |
| `broadcast` `[ext]` | Alert to many peers (mass casualty, outbreak) | Request `alert` |
| `capacity_publish` `[ext]` | Publish free beds per unit kind | Peer `capacity` |
| `shared_file` `[ext]` | Patient's entries received from other peers by sends: sender, date received, share purpose and expiry | Entry |
| `identity_reconcile` | Resolve disputed / duplicate subjects | Subject |
| `sync_status` | Online peers, queue length, last sync | Peer, Request |

Views: `map` (map), `inbox` (kanban by status), `outbox` (kanban), `peer_detail` (list), `disputed_identities` (table).

### 3. Admission
| Feature | What it does | Primitives |
|---|---|---|
| `register_patient` | Find / create subject, provisional identity | Subject |
| `admit` | Open stay, admission number, assign unit | Episode, Entry `admission` |
| `handover` | Hand episode to care team | Request `handover` |
| `schedule` | Visits and procedures | Booking |
| `beds` | Bed board for the hospital | Resource `bed`, Booking |
| `internal_transfer` | Move between units, same episode | Request `transfer` (self) |
| `discharge` | Close episode with reason | Episode, Entry `discharge` |
| `evacuation_out` `[ext]` | Transfer to another hospital, fiche d'évacuation, departure register | Request `transfer`, Entry `fiche_evacuation` |
| `evacuation_in` `[ext]` | Accept / refuse with reason, fiche de réception, arrival register | Request `transfer`, Entry `fiche_reception` |
| `referral_in` `[ext]` | Receive lettre d'orientation, book consultation, send reply | Request `referral` |
| `civil_status` `[ext]` | Birth (5 / 20 days) and death (24 h) declarations | Request `report:birth`, `report:death` |
| `approval` `[ext]` | CNAS prise en charge | Request `approval:prise_en_charge` |

sends: `handover`, `transfer`, `report:birth`, `report:death`, `approval:prise_en_charge` · accepts: `transfer`, `referral` · resources: `bed`

Templates
```yaml
admission: {admission_no: text, mode: select(consultation, emergency, transfer_in, referral), payer: select(cnas, casnos, das, self), insurance_no: text, unit: unit, bed: text}
discharge: {date: datetime, reason: select(discharge, transfer, death, left_against_advice), destination: peer}
fiche_evacuation: {reason: long_text, clinical_summary: long_text, care_given: long_text, destination: peer, transport: select(ambulance, medical_ambulance, air), escort: select(doctor, nurse), departure: datetime, receiving_doctor_accord: actor_or_text, director_accord: text}
fiche_reception: {arrival: datetime, state_on_arrival: select(alive, deceased), sender: peer, received_by: actor}
referral_letter: {specialty: text, reason: long_text, referring_doctor: text}
referral_reply: {findings: long_text, recommendations: long_text}
birth_declaration: {birth_datetime: datetime, sex: select, mother: subject, father_name: text, place: text}
death_notice: {death_datetime: datetime, place: text, medico_legal_obstacle: bool}
```
Views: `bed_board` (kanban by bed status), `admissions_today` (table), `transfers` (kanban), `declarations_due` (list).

### 4. Emergency
| Feature | What it does | Primitives |
|---|---|---|
| `intake` | Arrival, provisional identity, register entry | Subject, Episode `emergency` |
| `triage` | Priority level | Entry `triage` |
| `orders` | Lab, imaging requests | Request `service` |
| `orientation` | Send to ward or discharge | Request `handover` |
| `prehospital_in` `[ext]` | Patients from SAMU / Protection civile, recorded after arrival | Request `transfer`, `recorded_after` |
| `evacuate` `[ext]` | Uses Admission `evacuation_out` | Request `transfer` |

sends: `service:lab_test`, `service:imaging`, `handover`, `transfer` · accepts: `transfer` · resources: `bed` (boxes)

Templates
```yaml
triage: {arrival_mode: select(walk_in, protection_civile, samu, transfer), complaint: text, priority: select(1, 2, 3, 4, 5), vitals: {bp: text, hr: number, spo2: number, temp: number}}
```
Views: `waiting` (kanban by priority), `register` (table).

### 5. Care ward (generic: one install, configured per service)
| Feature | What it does | Primitives |
|---|---|---|
| `consultation` | Outpatient visit, notes | Episode `visit`, Entry `note` |
| `admission_request` | Demande d'hospitalisation | Request `handover` → Admission |
| `ward_beds` | Service beds and rooms | Resource `bed`, Booking |
| `clinical_notes` | Notes, nursing acts | Entry `note`, `nursing_act` |
| `orders` | Lab, imaging, medication | Request `service`, `supply:medication` |
| `discharge_summary` | Summary, released to shared file | Entry `discharge_summary` |
| `opinion_request` `[ext]` | Telemedicine / specialist opinion from another hospital | Request `service:opinion` |
| `referral_reply` `[ext]` | Reply to referring doctor | Entry `referral_reply` |

sends: `service:*`, `supply:medication`, `handover`, `transfer`, `referral` · accepts: `handover`, `transfer`, `service:opinion` · resources: `bed`

Templates
```yaml
note: {kind: select(consultation, progress, handover), text: long_text}
nursing_act: {act: text, drug: item, dose: text, time: datetime}
discharge_summary: {diagnosis: text, treatment: long_text, follow_up: long_text}
opinion_request: {question: long_text, attachments: file}
```
Views: `my_patients` (list), `ward_beds` (kanban), `pending_results` (table).

### 6. Surgery
| Feature | What it does | Primitives |
|---|---|---|
| `schedule_procedure` | Operating programme | Request `service:procedure`, Booking `room` |
| `readiness` | Pre-op checklist, room availability | Entry `readiness`, Resource `room` |
| `pre_anaesthetic` | Consultation | Entry `pre_anaesthetic` |
| `operating_report` | Report | Entry `operating_report` |
| `postop_handover` | Handover to post-op team | Request `handover` |

accepts: `service:procedure` · sends: `handover`, `supply:medication` · resources: `room`

Templates
```yaml
readiness: {consent_signed: bool, fasting: bool, labs_ok: bool, blood_reserved: bool, room_ready: bool}
pre_anaesthetic: {asa: select(1, 2, 3, 4, 5), allergies: text, notes: long_text}
operating_report: {procedure: text, surgeon: actor, anaesthetist: actor, start: datetime, end: datetime, findings: long_text, complications: long_text}
```
Views: `or_calendar` (calendar), `readiness_board` (kanban).

### 7. Maternity
| Feature | What it does | Primitives |
|---|---|---|
| `intake` | Midwife triage | Episode, Entry `triage` |
| `partogram` | Labour follow-up | Entry `partogram` |
| `delivery` | Delivery report, newborn subject created | Entry `delivery`, Subject |
| `newborn_exam` | Exam | Entry `newborn_exam` |
| `in_utero_transfer` `[ext]` | Transfer to level 3/4 with shared transfer file | Request `transfer`, Entry `perinatal_transfer` |
| `neonatal_transfer` `[ext]` | Receiving doctor agreement, liaison letter, father authorisation | Request `transfer`, Entry `perinatal_transfer` |
| `birth_declaration` `[ext]` | Uses Admission `civil_status` | Request `report:birth` |

sends: `transfer`, `report:birth` · accepts: `transfer` · resources: `bed`, `room` (delivery)

Templates
```yaml
partogram: {time: datetime, dilation_cm: number, fetal_hr: number, contractions: number, notes: text}
delivery: {datetime: datetime, mode: select(vaginal, caesarean), outcome: select(live, stillbirth), newborn: subject}
newborn_exam: {weight_g: number, apgar_1: number, apgar_5: number, notes: text}
perinatal_transfer: {kind: select(in_utero, neonatal), level_required: select(3, 4), reason: long_text, gestational_age_w: number, receiving_doctor_accord: text, father_authorisation: bool, maternal_blood_sent: bool}
```
Views: `labour_board` (kanban), `deliveries` (table).

### 8. Laboratory
| Feature | What it does | Primitives |
|---|---|---|
| `receive_orders` | Test orders from units | Request `service:lab_test` |
| `specimens` | Collect, label, track | Item `specimen`, Movement |
| `results` | Enter, verify, release to requester | Entry `result` (draft → verified → released) |
| `external_send` `[ext]` | Send sample to IPA / reference lab, receive result | Request `service:lab_test` → Peer, Movement |
| `mdo_from_lab` `[ext]` | Positive notifiable result → MDO report | Request `report:mdo` |

accepts: `service:lab_test` · sends: `service:lab_test` (external), `report:mdo` · items: `specimen`

Templates
```yaml
result: {test: text, value: text, unit: text, reference_range: text, abnormal: bool, verified_by: actor}
```
Views: `worklist` (kanban by status), `specimens` (table), `to_verify` (list).

### 9. Pharmacy
| Feature | What it does | Primitives |
|---|---|---|
| `receive_requests` | Medication requests from units | Request `supply:medication` |
| `stock` | Stock, lots, expiry | Item `drug` |
| `dispense` | Dispense, fulfilment status visible to care staff | Movement, Request status |
| `order_pch` `[ext]` | Order from PCH | Request `supply` → PCH |
| `loan` `[ext]` | Borrow / lend between hospitals | Request `supply` → Peer, Movement |
| `blood` `[ext]` | Blood products from blood centre | Request `supply:blood`, Item `blood_product` |

accepts: `supply:medication` · sends: `supply:*` (external) · items: `drug`, `blood_product`

Templates
```yaml
dispensing: {item: item, quantity: number, lot: text, dispensed_by: actor}
```
Views: `requests` (kanban), `stock` (table), `low_stock` (list, quantity < threshold).

### 10. Radiology
| Feature | What it does | Primitives |
|---|---|---|
| `receive_requests` | Imaging requests | Request `service:imaging` |
| `schedule_exam` | Book device / slot | Booking `device` |
| `exam_status` | Track status | Request status |
| `report` | Report, verify, release | Entry `imaging_report` |
| `external_exam` `[ext]` | Exam at another hospital / centre when device down | Request `service:imaging` → Peer |

accepts: `service:imaging` · sends: `service:imaging` (external) · resources: `device`, `slot_pool`

Templates
```yaml
imaging_report: {modality: select(xray, ct, mri, ultrasound), findings: long_text, conclusion: text, images: file}
```
Views: `exam_calendar` (calendar), `to_report` (list).
