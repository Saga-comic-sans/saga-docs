# Back-end

The Go back-end in [`saga-core/backend`](https://github.com/Saga-comic-sans/saga-core/tree/master/backend): one module, two binaries (`node` per hospital, `pd` metadata service). Summaries of `saga-core/docs` and `guides/backend`; the code is the source of truth.

| Page | Contents |
|---|---|
| [01 Code map](01-code-map.md) | Folders, packages, dependency rules, migrations |
| [02 API reference](02-api-reference.md) | `/api/v1` modules and endpoints, with build state |
| [03 Requests and exchanges](03-requests-and-exchanges.md) | Live reads vs sends; event envelope and types |
| [04 Sync and consensus](04-sync-and-consensus.md) | Outbox, relay, NATS mesh, consumers, inbox, HLC, failures |
| [05 Auth and access](05-auth-and-access.md) | Sessions, second factor, invites, roles, audit, node identity |
