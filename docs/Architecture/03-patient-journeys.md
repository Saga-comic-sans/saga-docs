# Patient journeys

Synthetic patients. [D] documented in an Algerian source, [A] team assumption to verify. Primitives: [Data model](04-data-model.md).

## 1. Inside one hospital: referred diabetes patient (admit → lab → treat → discharge)

| # | Step | Module | Who acts | Records | Evidence |
|---|---|---|---|---|---|
| 1 | Arrives with lettre d'orientation; reception routes to the diabetes consultation | Care ward | Reception / secretary | Request `referral` (if from a peer) | D (cardiology EHS); booking A |
| 2 | Identified or registered | Admission | Secretary / BE agent | Subject | A (BE role for outpatients contradictory) |
| 3 | Consultation: exam, blood tests ordered, decides hospitalisation | Care ward | Doctor | Episode `visit`, Entry `note`, Request `service:lab_test`, Request `handover` (demande d'hospitalisation) | D |
| 4 | BE checks identity and payer, issues admission number, bulletin d'admission, fiche navette, logs entry | Admission | BE agent | Episode `stay`, Entry `admission` | D |
| 5 | Ward assigns bed and room, opens dossier | Care ward | Surveillant, nurse | Booking `bed` | D |
| 6 | Specimen taken, result entered, verified, released to ward | Laboratory | Nurse, technician, biologist | Item `specimen`, Movement, Entry `result` | Validation role D, workflow A |
| 7 | Prescription, ward request to pharmacy, dispensing, administration | Pharmacy, Care ward | Doctor, pharmacist, nurse | Request `supply:medication`, Movement, Entry `nursing_act` | Prescribing and ward stock D, flow A |
| 8 | Optional internal transfer to another service, same admission number | Admission | Doctor, BE agent | Request `transfer` (self peer) | D |
| 9 | Discharge summary; BE closes stay, counts days | Care ward, Admission | Doctor, BE agent | Entry `discharge_summary`, Episode closed | D |
| 10 | Dossier archived; later release needs director and chef de service | Admin | Chef de service, director | Event | Limited (one hospital) |

**Outages:** BE closed or down → ward admits on provisional identity, BE reconciles later [A]. Lab down → order queued, result pending, care continues [A]. Pharmacy down → ward stock [D].

## 2. Between hospitals: emergency evacuation (EPH A → CHU B)

Head injury at EPH A, no neurosurgeon. Rules: Instruction 007/2006 [D], note of 27 Oct 2026 [D, press].

| # | Step | Peer: module | Who acts | Records | Evidence |
|---|---|---|---|---|---|
| 1 | Arrival, triage, urgences register, provisional identity if needed | A: Emergency | Urgences doctor | Subject, Episode `emergency`, Entry `triage` | D |
| 2 | Stabilisation; evacuation decided for lack of means | A: Emergency | Urgences doctor | Entry `note` | D |
| 3 | Pick target on map (specialty, free beds, distance); create transfer request with identity (NIN, social-security no.), summary, care given, reason, urgency, lab result | A: Network, Admission | Urgences doctor | Request `transfer` + Entries | D content, A electronic |
| 4 | Legal basis checked (care continuity); sent to B's transfer officer and duty neurosurgeon | A → B: Network | System | Event `share` | A (today: phone) |
| 5 | Medical accord (doctor) and administrative accord (director / duty director) | B: Admission | Neurosurgeon, director | Request `accepted` or `refused` + reason | D |
| 6 | Fiche d'évacuation issued; departure register | A: Admission | Director, doctor, surveillant | Entry `fiche_evacuation` | D |
| 7 | Ambulance with escort; paper fiche + same data electronically | A | Escort | Request `in_progress` | D paper, A electronic |
| 8 | Arrival: fiche de réception (time, state on arrival); arrival register | B: Admission | Duty doctor, surveillant | Entry `fiche_reception` | D |
| 9 | Receipt to A; A closes episode with reason `transfer` | B → A: Network, Admission | System | Request `done`, Episode closed | A |
| 10 | B admits: admission number, ward, dossier with A's summary | B: Admission, Care ward | BE agent, ward | Episode, Booking `bed` | D |
| 11 | Optional reply to A or GP at discharge | B: Care ward | Neurosurgeon | Entry `referral_reply` | A (contre-référence not practised) |

**Variants**

- **A offline:** request queues in outbox; staff phone B and print the fiche; on reconnection the request syncs once, marked `recorded_after` if agreed by phone [A].
- **B refuses:** reason mandatory; "no beds in one service" not valid alone [D, 2026 note]. A forwards to C or escalates to the DSP peer [D]. Urgent reply due in 48 h [D, Dec 2025, press].
- **B never answers:** flagged at due date, escalation proposed [A].
- **Death on the way:** fiche de réception `deceased`; death declaration at B [D].

## 3. Demo journey (brief's example)

Referral from hospital A through hospital B's admissions desk, including the lab result needed for the transfer: journey 2 with steps 3–8, the lab result produced by journey 1 step 6 at A and attached as a shared Entry. Final choice: PRD Q-03.
