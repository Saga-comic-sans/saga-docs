# SAGA Documentation

Central documentation for **SAGA**, a pluggable hospital information system where each Algerian hospital runs its own instance and exchanges patient information directly with other hospitals as an independent peer, with no central server. Built for **DevFest Algiers 2026, Challenge 01: Resilient Hospital Infrastructure for Algeria**.

> **Status:** design phase. Research, product requirements and the data model are written. No code exists yet. Empty pages are placeholders for work not done. See [Status and limits](Overview/03-status-and-limits.md).

## Start here

| You are | Read this |
|---|---|
| A reviewer with 10 minutes | [What it is](Overview/01-what-is-it.md), then the [PRD](../PRD.md) summary |
| Checking the domain research | [Research](Research/00-README.md) |
| Checking the data model | [Data model](Architecture/04-data-model.md) |
| Following a patient across hospitals | [Patient journeys](Architecture/03-patient-journeys.md) |
| Designing screens | [Brand](Brand/00-README.md) |
| Asking why it was designed this way | [Decisions](Decisions/00-README.md) |

## Map of this folder

| Section | Contents | State |
|---|---|---|
| [Overview](Overview/) | Product summary, glossary, status and limits | Written |
| [Research](Research/00-README.md) | Challenge analysis, Algerian hospital operations, inter-hospital communication, product scope | Written |
| [Architecture](Architecture/00-README.md) | System overview, wiring, journeys, data model, security, network, consensus, hardware, production target | Journeys and data model written; rest empty |
| [Back-end](Back-end/00-README.md) | Code map, API, exchanges, sync and consensus, auth | Empty |
| [Front-end](Front-end/00-README.md) | Surfaces, routes, web architecture | Empty |
| [Operations](Operations/00-README.md) | Local setup, environment, deployment, testing, backup and troubleshooting | Empty |
| [Brand](Brand/00-README.md) | Visual identity: mark, logo files, colour, type, tokens | Written |
| [Decisions](Decisions/00-README.md) | Product and technical decision log | Product decisions written; technical decisions empty |
| [Assets](Assets/diagrams/) | Diagrams | Empty |

The product requirements are in [`../PRD.md`](../PRD.md). If a page and the PRD disagree, the PRD wins until code exists; then the code wins.
