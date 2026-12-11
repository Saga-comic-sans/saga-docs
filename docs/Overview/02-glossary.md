# Glossary

| Term | Meaning |
|---|---|
| CHU | Centre Hospitalo-Universitaire, university hospital |
| EPH | Établissement Public Hospitalier, public hospital (reference hospital for this project) |
| EHS | Établissement Hospitalier Spécialisé, specialised hospital |
| EPSP | Établissement Public de Santé de Proximité, local health establishment |
| Bureau des entrées (BE) | Central admission office: admission number, registers, transfers, billing |
| Chef de service | Head of a clinical service |
| Surveillant médical | Head nurse of a service |
| Fiche navette | Admission follow-up sheet |
| Fiche d'évacuation / fiche de réception | Paper forms of an inter-hospital transfer (Instruction 007/2006) |
| Lettre d'orientation | Referral letter |
| Contre-référence | Reply to the referring doctor (not practised today) |
| Lettre de liaison | Liaison letter accompanying a patient |
| MDO | Maladies à déclaration obligatoire, notifiable diseases |
| SEMEP | Hospital epidemiology and preventive medicine unit |
| DSP | Direction de la santé et de la population, wilaya health directorate |
| INSP | Institut National de Santé Publique |
| CNAS / CASNOS | Social-insurance funds |
| PCH | Pharmacie Centrale des Hôpitaux |
| IPA | Institut Pasteur d'Algérie |
| CTS / ANS | Blood transfusion centre / national blood agency |
| SAMU | Emergency medical service |
| DME | Dossier médical électronique, national electronic medical record |
| NIN | National identification number |
| ANPDP | National personal-data protection authority |
| DPO | Data protection officer (Loi 25-11) |
| Peer | Any participant in the network, including this hospital |
| Primary / secondary / authority peer | Hospital (votes on network membership) / clinic, lab, pharmacy (limited access) / authority (receives reports) |
| Request | Any ask between units or peers, with a lifecycle and a reason when refused |
| Entry | Any recorded fact: note, form, result, report; versioned and signed |
| Consensus | Majority agreement; used only for network metadata (PD, Raft), never for patient data (D-27) |
| Module | Installable preset of templates, views and roles |
| Template / View | Custom table (rows are entries) / saved dashboard screen |
| FHIR | HL7 Fast Healthcare Interoperability Resources |
| Node | One hospital's installation; id `node-a`, `node-b`, `node-c` (`NODE_ID`) |
| Live read | A request to another node over gRPC; the result is shown, not stored; "unavailable" if the node is down |
| Send | Targeted delivery over NATS, queued until the receiver is online; the receiver stores the data as its own (`origin_peer_id`) |
| Replica | Not used: no node stores another node's records (D-27, ADR-005) |
| Outbox / Inbox | Table rows that make sends reliable: written in the business transaction / recorded once on receipt so duplicates are skipped |
| Relay | Background process that publishes outbox rows to the node's own NATS server |
| `OUT_<NODE>` | A node's outgoing JetStream stream, e.g. `OUT_NODE_A` |
| HLC | Hybrid logical clock: wall-clock milliseconds plus a counter; orders events without trusting clocks |
| Dead letter | A received message that can never be applied, kept in `dead_letters` after 5 attempts |
| PD | Placement/metadata service: Raft cluster storing members, addresses, certificate fingerprints, leases, revocation list; never patient data |
| Voter / learner | PD member that votes in Raft (3–5) / one that only receives the log |
| Lease | Liveness timer each node renews in PD; expired = down |
| Root CA / intermediate | Offline network trust anchor / per-node CA limited to that node's names |
| mTLS | Mutual TLS: both sides present and verify certificates |
| SPIFFE ID | Service identity in a certificate: `spiffe://saga/<node>/<service>` |
| Seed | Any existing member address a new node contacts to join |
| Provisioning bundle | Signed file given to a new node: root, its intermediate, seeds |
| WireGuard | Optional encrypted tunnel for nodes behind NAT |
