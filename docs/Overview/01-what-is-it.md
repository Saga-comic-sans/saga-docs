# What it is

**SAGA** is a hospital information system for Algeria that keeps working in a disaster.

## The problem

- Inside a hospital, departments depend on each other and on central services; when one stops, work stops.
- Between hospitals, transfers, referrals and results travel on paper carried by the patient, by phone and by fax. Requests get no answer or are refused for "no beds", and patients arrive unannounced (documented 1998–2026).
- The national electronic record is being rolled out centrally; a central system stops when its link or its data centre stops.

## The idea

1. **Each hospital runs its own instance** on its own server and local network, with no internet needed.
2. **The administrator installs only the modules the hospital needs**: Admission, Emergency, Care ward, Surgery, Maternity, Laboratory, Pharmacy, Radiology, plus Admin and Network (always installed). New services and forms are configuration, not code.
3. **Every ask is a request**, inside the hospital (ward → lab) or to another hospital (transfer, referral, sample, blood, report). Another hospital is just another contact, shown on a map with its specialties and free beds.
4. **Every request gets an answer and, if refused, a reason.** Refused requests can be forwarded or escalated to the wilaya health directorate (DSP).
5. **Shared patient records** are sent to the hospitals that need them, with a purpose and an expiry. A hospital never keeps a hidden copy of another hospital's data: it either reads it live (shown, not stored) or receives an explicit send and keeps that as its own. Nothing is overwritten; every record has versions.
6. **Offline**, requests queue and are delivered once on reconnection. If a hospital goes down, others still read what it shared with them; what was never shared shows as unavailable.
7. **Every access and change** is in a tamper-evident audit log; every share carries its legal basis (Loi 18-11, Loi 18-07/25-11).

## Who uses it

Administrator, admission agent, emergency doctor, ward doctor, nurse, biologist, pharmacist, radiologist, surgeon, midwife, transfer officer, data protection officer. Clinics, independent labs and pharmacies join with limited access; authorities (DSP, INSP, CNAS, civil status) receive reports.

## How it is built

Each hospital runs a Go back-end, PostgreSQL, its own NATS JetStream server and a web console, on its own server. Hospitals link directly to each other over mutual TLS with certificates from a private network root; there is no central server. See [System overview](../Architecture/01-system-overview.md).

Full requirements: [PRD](../../PRD.md).
