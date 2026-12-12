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
| Code | [`saga-core`](https://github.com/Saga-comic-sans/saga-core) |

Research: [`reports/`](reports/) (full reports), [`research_notes/`](research_notes/) (raw notes), challenge brief PDF at the root.

> **Status:** building. Front-end, node API, the direct mesh between hospitals, PD (Raft membership), encrypted peer backups and recovery run in the `saga-core` dev stack; live reads and receiving handlers for product events are not built. See [Status and limits](docs/Overview/03-status-and-limits.md).
