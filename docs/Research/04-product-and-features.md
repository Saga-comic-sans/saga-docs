# Product and features

How the research turned into the product model. Details: [Data model](../Architecture/04-data-model.md), [PRD](../../PRD.md).

## From research to model

| Research finding | Product consequence |
|---|---|
| Buildings are physical; the legal structure is administrative (EPH: 4 sous-directions, 10 bureaux); medical services are customary | Modules follow who creates and owns information, not buildings (D-01) |
| Services behave alike: consultation, admission request, ward stay, registers, dossier | One generic Care ward module configured per service (D-06) |
| Admission number stays the same across internal transfers; BE sees every stay | Shared resources with an owner unit, not per-department stores (D-04) |
| All 24 inter-establishment cases are "one party asks another, gets an answer" | One Request primitive for internal and external asks (D-03) |
| Refusals for "no beds"; 2026 note requires reasons and transfer officers | Mandatory refusal reason; forward and escalate; published capacity; map |
| Information travels on paper and phone | Print every exchanged form; record off-system agreements after the fact |
| No shared identifier on paper; NIN announced | NIN-first matching, disputed identity state |
| Art. 169 care team; Loi 18-07 sensitive data; Loi 25-11 DPO and access log | Legal basis on every share; append-only audit; DPO export |

## Primitives

Peer, Unit, Role, Actor, Subject, Episode, Request, Entry, Resource + Booking, Item + Movement, Event, Template, View, Module.

## Modules

| Module | Inter-hospital features |
|---|---|
| Admin (always) | Public health reports |
| Network (always) | Contacts, map, inbox/outbox, forward/escalate, broadcast, capacity, shared file, identity reconciliation |
| Admission | Evacuation out/in, referrals in, civil-status declarations, CNAS approval |
| Emergency | Pre-hospital arrivals, evacuation |
| Care ward | Opinion requests, referral reply |
| Surgery | — |
| Maternity | In-utero and neonatal transfers, birth declaration |
| Laboratory | External samples, MDO from results |
| Pharmacy | PCH orders, loans, blood |
| Radiology | External exams |

## Case coverage

All 24 documented cases map to a Request type (`transfer`, `referral`, `service`, `supply`, `approval`, `report`, `alert`) addressed to a Peer, plus Entries. Out of scope: organ transplant matching (not operational in Algeria). Table: [Data model § Case coverage](../Architecture/04-data-model.md#case-coverage).
