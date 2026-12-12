# Architecture

System design, aligned with `saga-core/docs` (architecture, NATS, PKI, discovery, lifecycle, networking, ADR-001…005) as of 2026-12-12.

| Page | Contents | State |
|---|---|---|
| [01 System overview](01-system-overview.md) | Goals, core rules, components, CAP | Written |
| [02 Component wiring](02-component-wiring.md) | Who talks to whom, send and read flows, code boundaries | Written |
| [03 Patient journeys](03-patient-journeys.md) | Inside one hospital, between hospitals, demo | Written |
| [04 Data model](04-data-model.md) | Entities, relations, FHIR mapping, presets | Written (v4) |
| [05 Security and privacy audit](05-security.md) | Threats, PKI, mTLS, users, audit | Written |
| [06 Network and connectivity](06-network-and-connectivity.md) | Layers, direct mesh, WireGuard, PD, lifecycle, failures | Written |
| [07 Consensus and shared file](07-consensus-and-shared-file.md) | No replicas, sends vs reads, Raft for metadata only | Written |
| [08 Hardware and software](08-hardware-and-software.md) | Containers, stack, versions | Written |
| [09 Production target](09-production-target.md) | Gap list from dev stack to pilot | Written |
| [10 Distributed system design](10-distributed-system-design.md) | Multi-layer PKI, certificate custody in JetStream, mTLS, PD/Raft, gRPC, JetStream, offline sync, backups, recovery, failure matrix | Written |
