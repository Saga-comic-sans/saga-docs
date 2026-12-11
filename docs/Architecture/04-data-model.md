# Data model — Resilient Hospital Infrastructure (DevFest Algiers 2026)

One hospital = one instance = one **Peer**. Every other hospital, clinic, lab, pharmacy or authority is also a **Peer** (saved contact). Internal and inter-hospital work use the same objects: a Request to an internal Unit or to an external Peer.

## Common fields (every entity)

| Field | Purpose |
|---|---|
| `id` | UUID v7, globally unique → sync without duplicates |
| `origin_peer_id` | Hospital that created the record |
| `created_by`, `created_at`, `updated_at` | Authorship |
| `version` | Incremented on every change |
| `custom` | JSON, admin-defined extra fields |

## Entities

### Peer — a participant in the network (includes self)
| Field | Notes |
|---|---|
| `name`, `kind` | `chu`, `eph`, `ehs`, `epsp`, `clinic`, `lab`, `pharmacy`, `dsp`, `semep`, `insp`, `cnas`, `civil_status`, `pch`, `blood_centre`, `ipa`, `protection_civile` |
| `tier` | `primary` (hospital, consensus member) · `secondary` (clinic, lab, pharmacy: limited access) · `authority` (receives reports only) |
| `wilaya`, `lat`, `lng` | Map, distance ranking |
| `capabilities` | List of specialties / services offered |
| `capacity` | JSON `{unit_kind: free_beds}` + `capacity_updated_at` (published status) |
| `public_key`, `endpoint` | Identity and address on the network |
| `status`, `last_seen_at` | `online` / `offline` |
| `is_self` | True for this instance |

### Unit — department, service or desk inside the hospital
| Field | Notes |
|---|---|
| `parent_id` | Hierarchy (service → unit) |
| `name`, `kind` | Preset key: `admission`, `emergency`, `ward`, `surgery`, `maternity`, `lab`, `pharmacy`, `radiology`, `admin` |
| `config` | JSON preset: request types sent/accepted, entry templates, resources |
| `active` | Installed / disabled |

### Role
| Field | Notes |
|---|---|
| `name` | e.g. doctor, nurse, biologist, pharmacist, transfer_officer, admin |
| `permissions` | List of `{action, object_type, subtype, scope}` — action: `create`, `read`, `verify`, `release`, `correct`, `share`; scope: `own_unit`, `all_units` |

### Actor — a person
| Field | Notes |
|---|---|
| `name`, `home_peer_id` | Guest actors come from another Peer |
| `role_ids`, `unit_ids` | Access |
| `guest_until` | Temporary access (visiting teams, telemedicine) |
| `public_key` | Signs entries |

### Subject — the patient
| Field | Notes |
|---|---|
| `nin`, `social_security_no` | Matching keys |
| `name`, `birth_date`, `sex`, `contact` | Fallback matching |
| `identity_status` | `provisional` (emergency, unknown) · `verified` · `disputed` |
| `merged_into_id` | Set after reconciling duplicates |

### Episode — a period of care
| Field | Notes |
|---|---|
| `subject_id`, `unit_id` | Current unit |
| `kind` | `visit`, `stay`, `emergency` |
| `status`, `opened_at`, `closed_at` | |
| `close_reason` | `discharge`, `transfer`, `death`, `left_against_advice` |

### Request — one party asks another to act (internal or inter-hospital)
| Field | Notes |
|---|---|
| `type` | `transfer`, `referral`, `service`, `supply`, `approval`, `report`, `handover`, `alert` |
| `subtype` | e.g. `lab_test`, `imaging`, `procedure`, `opinion`, `medication`, `blood`, `mdo`, `birth`, `death`, `prise_en_charge` |
| `subject_id`, `episode_id` | Optional (supply orders have none) |
| `from_unit_id`, `from_peer_id` | Sender |
| `targets` | List `{peer_id, unit_id}` — one = normal, many = broadcast, self peer = internal |
| `parent_id` | Forward / escalation chain (B refused → C, or → DSP) |
| `status` | `draft` → `queued` → `sent` → `received` → `accepted` / `refused` → `in_progress` → `done`; also `cancelled`, `acknowledged` (reports, alerts) |
| `status_reason` | Mandatory on `refused` |
| `priority`, `due_at` | Deadlines (48 h reply, 24 h death, 5 days birth) |
| `schedule` | Periodic reports (weekly MDO, quarterly activity) |
| `legal_basis` | `care_team`, `consent`, `legal_duty`, `public_interest` |
| `channel`, `recorded_after` | `system`, `phone`, `paper`, `fax`; true if agreed off-system and entered later |
| `payload` | JSON, form data per subtype |
| `entry_ids` | Entries travelling with the request |

### Entry — a recorded fact (note, form, result, report, fiche)
| Field | Notes |
|---|---|
| `subject_id`, `episode_id`, `request_id`, `unit_id` | Context |
| `template` | `note`, `result`, `imaging_report`, `discharge_summary`, `triage`, `partogram`, `fiche_evacuation`, `fiche_reception`, `death_cause`… |
| `content` | JSON |
| `status` | `draft` → `verified` → `released`; `amended`, `superseded` |
| `prev_version_id` | Version chain — corrections are new versions, never overwrite |
| `author_id`, `verified_by_id`, `signature` | Responsibility |
| `share_scope` | `local` · `shared` (replicated to the patient's care Peers) · `restricted` |
| `visible_to` | Peer / role list when `restricted` (e.g. sealed cause of death → DSP, INSP) |
| `anonymise_on_export` | e.g. HIV in MDO reports |
| `legal_basis` | As Request |
| `consensus_state` | `local`, `pending`, `agreed`, `rejected` |
| `synced_at` | Stale if old while peer offline |

### Resource + Booking — things scheduled or occupied
| Resource field | Notes |
|---|---|
| `unit_id`, `kind`, `label` | `bed`, `room`, `device`, `slot_pool` |
| `capacity`, `status` | `available`, `occupied`, `out_of_service` |

| Booking field | Notes |
|---|---|
| `resource_id`, `subject_id`, `episode_id`, `request_id` | |
| `start`, `end`, `status` | `planned`, `active`, `done`, `cancelled` |

### Item + Movement — things counted and moved
| Item field | Notes |
|---|---|
| `kind` | `drug`, `blood_product`, `specimen`, `supply` |
| `code`, `label`, `lot`, `expiry` | |
| `unit_id`, `quantity`, `status` | Location and stock |
| `subject_id` | Specimens only |

| Movement field | Notes |
|---|---|
| `item_id`, `quantity` | |
| `from`, `to` | Unit or Peer |
| `request_id`, `at`, `by_id` | Dispensing, loan, return, specimen shipment |

### Event — audit log (append-only)
| Field | Notes |
|---|---|
| `object_type`, `object_id`, `action` | `create`, `read`, `update`, `share`, `deny`, `sync`, `merge` |
| `actor_id`, `peer_id`, `at` | |
| `diff` | Before / after |
| `prev_hash`, `hash`, `signature` | Tamper-evident chain |

### Template — admin-defined record type ("custom table")
Rows of a template are Entries (`Entry.template = Template.key`), so they get versioning, audit and sync for free.
| Field | Notes |
|---|---|
| `key`, `name` | `key` is referenced by `Entry.template` |
| `module_key`, `unit_id` | Owner; null `unit_id` = whole hospital |
| `fields` | JSON list `{key, label, type, required, options}` — type: `text`, `long_text`, `number`, `date`, `datetime`, `bool`, `select`, `multi_select`, `subject`, `actor`, `unit`, `peer`, `item`, `file` |
| `workflow` | Allowed statuses, e.g. `[draft, verified, released]` |
| `share_scope_default` | `local`, `shared`, `restricted` |
| `system` | True for module-shipped templates (exchangeable between peers); false for custom ones (local only) |

### View — saved screen on any primitive or template
| Field | Notes |
|---|---|
| `name`, `module_key`, `unit_id` | Where it appears in the dashboard |
| `source` | Primitive (`request`, `entry`, `subject`, `episode`, `resource`, `booking`, `item`, `peer`, `event`) or `template:<key>` |
| `filters` | JSON, e.g. `{type: "transfer", status: ["sent","received"]}`; `$me`, `$my_unit` variables |
| `columns`, `sort`, `group_by` | |
| `display` | `table`, `kanban` (by status), `list`, `calendar` (bookings), `map` (peers), `form` |
| `roles` | Who sees it |

### Module — installable preset
Modules ship as a **manifest** (code-side JSON). Installing one writes its templates, views and roles into the hospital; nothing else.
| Manifest field | Notes |
|---|---|
| `key`, `name`, `depends_on` | e.g. `surgery` depends on `admission` |
| `unit_kind` | Unit kind created on install |
| `features` | List of feature manifests (below) |

| Feature manifest field | Notes |
|---|---|
| `key`, `name`, `default_on` | Toggle per hospital |
| `sends`, `accepts` | Request `type:subtype` list |
| `resources`, `items` | Kinds used |
| `templates`, `views`, `roles` | Shipped definitions |

| ModuleInstall (stored) | Notes |
|---|---|
| `module_key`, `installed_at`, `installed_by` | |
| `enabled_features` | List of feature keys |
| `config` | JSON overrides (e.g. bed count, deadlines) |

Uninstalling sets the module inactive; its data stays (rule 1).

## Relations

```mermaid
erDiagram
  PEER ||--o{ UNIT : has
  PEER ||--o{ ACTOR : home_of
  UNIT ||--o{ RESOURCE : owns
  UNIT ||--o{ ITEM : stocks
  ACTOR }o--o{ ROLE : has
  SUBJECT ||--o{ EPISODE : has
  EPISODE ||--o{ ENTRY : records
  EPISODE ||--o{ REQUEST : triggers
  REQUEST }o--o{ PEER : targets
  REQUEST ||--o{ ENTRY : carries
  REQUEST |o--o{ REQUEST : forwards
  RESOURCE ||--o{ BOOKING : has
  ITEM ||--o{ MOVEMENT : moves
  ENTRY |o--o| ENTRY : prev_version
  TEMPLATE ||--o{ ENTRY : rows
  MODULE_INSTALL ||--o{ TEMPLATE : ships
  MODULE_INSTALL ||--o{ VIEW : ships
  VIEW }o--|| TEMPLATE : shows
```

## FHIR mapping

| Model | FHIR |
|---|---|
| Peer | Organization (+ Endpoint) |
| Unit | Organization (department) / HealthcareService |
| Actor | Practitioner + PractitionerRole |
| Subject | Patient |
| Episode | Encounter |
| Request | ServiceRequest, MedicationRequest, Task, Communication |
| Entry | Observation, DiagnosticReport, DocumentReference, Composition |
| Resource / Booking | Location, Device, Slot, Appointment |
| Item / Movement | Medication, Specimen, SupplyDelivery |
| Event | AuditEvent, Provenance |

## Rules

1. Nothing is deleted: corrections create a new Entry version; uninstalling a Unit keeps its data.
2. Every outgoing Request or shared Entry needs a `legal_basis`; otherwise it is denied and logged as an Event.
3. Peer `tier` caps access: `secondary` only sees Entries tied to Requests addressed to it; `authority` only receives `report`.
4. Offline: Requests stay `queued`, shared Entries stay `consensus_state = pending`; synced by `id` on reconnect (no duplicates).
5. Identity conflict on sync → Subject `identity_status = disputed` until a human merges.
6. Only `primary` Peers take part in consensus on shared Entries.

## Case coverage

| Case | Model |
|---|---|
| Referral and reply | Request `referral` → Entry back |
| Evacuation / transfer (incl. maternal, neonatal, air, private clinic) | Request `transfer` + Entries `fiche_evacuation` / `fiche_reception` |
| Out-of-wilaya, DSP coordination, regulation centre | `transfer` + `parent_id` forward to DSP / regulator Peer |
| SAMU / Protection civile drop-off | `transfer` with `recorded_after` |
| Mass casualty | `alert` broadcast + Peer `capacity` |
| Lab sample, exam elsewhere, telemedicine opinion | Request `service` + Item (specimen) / Booking + Entry result |
| Blood, PCH order, drug loan | Request `supply` + Movement |
| CNAS prise en charge, billing, care abroad | Request `approval` → CNAS Peer |
| MDO, epidemic alert, haemovigilance, pharmacovigilance, registries | Request `report` (periodic via `schedule`, urgent via `priority`) |
| Birth, death, maternal death | Request `report` → civil status / DSP; sealed part = `restricted` Entry |
| Visiting team (jumelage) | Actor with `guest_until` |
| Organ transplant matching | Out of scope (not operational in Algeria) |

## Module catalogue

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
| `shared_file` `[ext]` | Patient's shared entries from all peers, version, consensus state, stale flag | Entry |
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
