# Challenge analysis

Source: DevFest Algiers 2026, Challenge 01 brief (`1. DevFest challenge - Hospital Infrastructure.pdf`).

## What is asked

1. **One representative Algerian hospital, standalone.** Core operations (page 2–3): Admission (identify/register, record admission, hand over to care team, schedule visits and procedures, beds, transfers, discharge), Surgery (schedule, readiness and room, post-op handover), Pharmacy and Laboratory (medication requests, stock and dispensing, fulfilment status, test orders, specimens, verify and release results), Radiology (requests, scheduling, status, reports). Must add operations the workflows need, e.g. emergency intake, maternity. Essential work continues when another part or an outside service is offline.
2. **Peer network.** Each hospital runs its own instance as an independent peer. Peers reach consensus on the shared patient file without a central authority. Clinics, labs and pharmacies are secondary participants with limited access. A hospital going down must leave others able to retrieve the protected information they are authorised to use.
3. **Shared file.** Link records to the right patient, define what stays local or is shared, who may propose/read/correct each entry type; preserve originating organisation, author and version.
4. **Isolation.** Queue updates needing agreement, label stale information, hold unconfirmed changes; on reconnection reconcile pending changes, retries, disputed identities.
5. **Demo.** Hospital outage, isolation and recovery (no duplicates, audit survives), normal consensus with an authorised cross-hospital handoff, an unauthorised request denied, the audit trail. Reproducible with synthetic records and separately stoppable instances. No single point of failure for identity, hosting, routing or keys.

## Conditions

Autonomy (no internet, cloud or external identity provider; open source; minimum power and equipment stated), distribution, scalability and integration (portable, HL7 FHIR where it fits), safety (mandatory privacy and security audit per component and flow), alignment (confidentiality, languages, low literacy, weak hardware, intermittent connectivity).

## Deliverables

Repository (README, install, fixtures, peer enrolment, outage and recovery instructions, architecture diagram, security audit, licences, backup/restore), solution document ≤ 4 pages (problem scoping, existing solutions, what is new, impact, launch), 3–5 min video.

## Scoring

| Criterion | Weight |
|---|---|
| System design and technical execution (one hospital, local workflows, disruptions, controls) | 35% |
| Distributed architecture (consensus, protection, isolation, failure, recovery) | 25% |
| Completeness and deployment readiness | 25% |
| Problem, impact and innovation | 10% |
| Usability and communication | 5% |

## Consequences for the product

- The internal system must be complete enough for 35%, but the distributed part is the differentiator.
- Example journey suggested by the brief: referral from the sending hospital through the receiving hospital's admissions desk, including the lab result needed for the transfer.
- Never put patient data into AI tools; synthetic data only.
