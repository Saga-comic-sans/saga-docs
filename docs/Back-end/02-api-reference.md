# API reference

The HTTP API the web app calls on its **own** hospital's node. Contract: `backend/api/openapi.yaml` (77 operations); full table with front-end mapping: [`saga-core/docs/api.md`](https://github.com/Saga-comic-sans/saga-core/blob/master/docs/api.md). Hospitals never call each other's HTTP API; they use sends and gRPC ([03](03-requests-and-exchanges.md)).

## Conventions

| Topic | Rule |
|---|---|
| Base path | `/api/v1`, same origin as the web app (nginx proxies `/api/`) |
| JSON | camelCase, shapes of the front-end types; the OpenAPI spec is the contract and generates both Go models and `web/src/shared/api/schema.gen.ts` |
| Ids | UUIDv7 strings made by the node; departments keep slug ids (`cardiology`) |
| Auth | `POST /auth/sign-in` sets an HTTP-only session cookie; patient-record endpoints also need the second factor (`403 second_factor_required`) |
| Errors | `{"error": "<code>", "message": "...", "fields": {...}}`: 400 `invalid`, 401 `unauthenticated`, 403 `forbidden` / `second_factor_required`, 404 `not_found`, 409 `conflict` (stale `version`), 422 `validation` |
| Concurrency | Mutable rows carry a local `version`; `PATCH`/`PUT` may send `If-Match: <version>` and get 409 |
| Lists | `page`, `pageSize` (default 10, max 100) |
| Writes | Business rows + `audit_events` + optional `outbox` row, one transaction |
| Live updates | `GET /api/v1/events` (server-sent events: `notification`, `request`, `patient`, `resource`, `sync`); the web app invalidates queries on each |

## Modules and build state

| Module | Main endpoints | State |
|---|---|---|
| **Platform** | `GET /healthz`; `GET /hospitals`, `/hospitals/{id}`; `GET/PATCH /settings`; `GET /audit`, `/audit/verify`; `GET /events` (SSE); `POST /dev/reset` (`SAGA_DEMO=1`); `POST /dev/ping` (`DEV_ENDPOINTS=true`) | Built |
| **Identity** | `POST /auth/sign-in`, `/auth/sign-out`, `/auth/second-factor`, `/auth/join`, `/auth/join/security-key`; `GET/PATCH /me`, `PUT /me/password`, `GET /me/sessions`, `DELETE /me/sessions/{id}`; `GET /departments`, `/roles`, `/staff`; `POST /staff/invites`; `PATCH/DELETE /staff/{id}` | Built |
| **Patients** | `GET /departments/{dept}/patients` (tabs, filters, sort, counts); `POST /patients`, `/patients/import`; `GET/PATCH /patients/{id}`; columns CRUD under `/departments/{dept}/columns`; `GET .../patients.csv` | Built |
| **Records** | `PUT /patients/{id}/record`; `POST .../record/sign`, `.../record/versions/{v}/restore`; comments, vitals, medications, files; `POST/DELETE /patients/{id}/shares`; `POST /access-requests`; `GET /files/{id}` (audited) | Built |
| **Resources** | `GET /departments/{dept}/resources`; `POST /resources`; `PATCH /resources/{id}`; `PUT /resources/{id}/shared`; `POST /resources/{id}/loans`; `POST /loans/{id}/return` | Built |
| **Notifications** | `GET /notifications`; `POST /notifications/read` | Built |
| **Search** | `GET /search?q=&dept=` (patients, records, network, resources, workflows; audited when patients match) | Built |
| **Analytics** | `GET /departments/{dept}/analytics?period=week\|month\|year`; `.../analytics.csv` | Built |
| **Workflows** | `GET/POST /workflows`; `GET/PUT /workflows/{id}`; `POST /workflows/{id}/publish`; `PATCH .../status`; `POST /workflows/{id}/runs`; `GET /requests`; `POST /requests/{id}/respond`, `/requests/{id}/fulfil` | **501** (web on mock) |
| **Assistant** | `GET /assistant/threads`, `/assistant/threads/{id}`; `POST /assistant/ask`; `PATCH/DELETE /assistant/threads/{id}` | **501** (web on mock) |

Unbuilt operations are served by a fallback that returns `501 not_implemented`, so the contract is complete before the code.

## Notable behaviours

- **Create patient:** new MRN; first record version "Admission note"; 422 if a required column is empty. Import is all-or-nothing.
- **Save record:** new `record_versions` row; 409 if the live version is signed or a newer one exists. Sign locks the live version; Restore copies an old version into a new live one.
- **Share record:** `{hospitalId, purpose, expiresAt}` (default 7 days, D-24); emits `share.granted`; revoke emits `share.revoked`.
- **Request access:** `{hospitalId, patientRef, reason}` → 202 with `queued` when the peer is offline, else `pending`; emits `access.requested`.
- **Resources:** `quantity < threshold` → `low`; `shared` defaults to `node_settings.share_by_default`; `PUT .../shared` emits `resource.shared_changed`.
- **Hospitals:** self has `status: "local"`; with `offlineMode` every other peer is shown `offline`.
- **Workflow run (planned):** validates required fields; `due_at` = now + `response_minutes`; emits `run.created` to targets; a background job escalates runs past `due_at`.

## Build order

1. Identity, platform (done) · 2. Patients and records (done) · 3. Resources (done) · 4. Workflows and notifications (notifications done), then outbox handlers per type · 5. Search, analytics (done), assistant.

For each module: sqlc queries → handlers → move the matching web feature from the mock to the client.
