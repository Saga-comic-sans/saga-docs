# SAGA Documentation

Central documentation for **SAGA**, a pluggable hospital information system where each Algerian hospital runs its own instance and exchanges patient information directly with other hospitals as an independent peer, with no central server. Built for **DevFest Algiers 2026, Challenge 01: Resilient Hospital Infrastructure for Algeria**.

> **Status:** running. Four hospitals are live on the VPS ([links](Operations/06-vps-deployment.md#live-links)) with the direct mTLS mesh, PD (Raft), JetStream messaging, encrypted backups, recovery and chaos testing. See [Status and limits](Overview/03-status-and-limits.md).

## Start here

| You are | Read this |
|---|---|
| A reviewer with 10 minutes | [What it is](Overview/01-what-is-it.md), then the [PRD](../PRD.md) summary |
| Checking the system design | [Distributed system design](Architecture/10-distributed-system-design.md), then [System overview](Architecture/01-system-overview.md) |
| Trying the live network | [VPS deployment](Operations/06-vps-deployment.md) |
| Seeing it survive failures | [Chaos testing](Operations/07-chaos-testing.md) |
| Checking the domain research | [Research](Research/00-README.md) |
| Checking the data model | [Data model](Architecture/04-data-model.md) |
| Following a patient across hospitals | [Patient journeys](Architecture/03-patient-journeys.md) |
| Writing back-end code | [Back-end](Back-end/00-README.md) |
| Writing front-end code | [Front-end](Front-end/00-README.md) |
| Running the stack | [Local development](Operations/01-local-development.md) |
| Designing screens | [Brand](Brand/00-README.md) |
| Asking why it was designed this way | [Decisions](Decisions/00-README.md) |

## Map of this folder

| Section | Contents | State |
|---|---|---|
| [Overview](Overview/) | Product summary, glossary, status and limits | Written |
| [Research](Research/00-README.md) | Challenge analysis, Algerian hospital operations, inter-hospital communication, product scope | Written |
| [Architecture](Architecture/00-README.md) | System overview, wiring, journeys, data model, security, network, consensus, hardware, production target, full distributed system design | Written |
| [Back-end](Back-end/00-README.md) | Code map, API, exchanges, sync, auth | Written |
| [Front-end](Front-end/00-README.md) | Surfaces, routes, web architecture | Written |
| [Operations](Operations/00-README.md) | Local setup, environment, deployment, testing, backup and troubleshooting | Written (dev stack, live VPS, chaos testing) |
| [Brand](Brand/00-README.md) | Visual identity: mark, logo files, colour, type, tokens | Written |
| [Decisions](Decisions/00-README.md) | Product (D-##) and technical (TD-##) decision log | Written |
| [Assets](Assets/diagrams/) | Diagrams (inline Mermaid in the pages for now) | Empty |

The product requirements are in [`../PRD.md`](../PRD.md). Technical pages summarise `saga-core/docs`; when they disagree, `saga-core` and its code win. When the PRD and the code disagree on product behaviour, raise it and record a decision.
