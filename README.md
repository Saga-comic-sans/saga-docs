<div align="center">
  <img alt="SAGA" src="docs/Brand/logo/saga-logo-color.svg" width="280" />
</div>

# SAGA documentation

Hospital management for a network of Algerian hospitals. Every hospital runs its own complete system; the network lets them support each other and share patient records, with no central server. Built for **DevFest Algiers 2026, Challenge 01: Resilient Hospital Infrastructure for Algeria**.

| Start here | |
|---|---|
| [Documentation](docs/README.md) | Overview, research, architecture, back-end, front-end, operations, brand, decisions |
| [System overview](docs/Architecture/01-system-overview.md) | How hospitals run and exchange data without a central server |
| [PRD](PRD.md) | Product requirements (what and why) |
| [Data model](docs/Architecture/04-data-model.md) | Primitives, modules, FHIR mapping |
| [Visual identity](docs/Brand/00-README.md) | Mark, logos, colour, type, tokens |
| [Distributed system design](docs/Architecture/10-distributed-system-design.md) | Multi-layer PKI, mTLS, PD/Raft, gRPC, JetStream, offline sync, backups, recovery |
| [VPS deployment](docs/Operations/06-vps-deployment.md) | The live four-hospital network |
| [Chaos testing](docs/Operations/07-chaos-testing.md) | Pumba scenarios, drills and the seven-act demo |
| Code | [`saga-core`](https://github.com/Saga-comic-sans/saga-core) |

## Live network

| Hospital | Console |
|---|---|
| CHU Mustapha, Algiers (`node-a`) | <https://node-a.189-105-62-56.sslip.io> |
| CHU Oran (`node-b`) | <https://node-b.189-105-62-56.sslip.io> |
| CHU Constantine (`node-c`) | <https://node-c.189-105-62-56.sslip.io> |
| CHU Tlemcen (`node-d`) | <https://node-d.189-105-62-56.sslip.io> |

Research: [`reports/`](reports/) (full reports), [`research_notes/`](research_notes/) (raw notes), challenge brief PDF at the root.

> **Status:** running. Four hospitals live on the VPS: front-end, node API, the direct mTLS mesh, PD (Raft membership), JetStream messaging, encrypted peer backups, recovery and Pumba chaos testing. See [Status and limits](docs/Overview/03-status-and-limits.md).
