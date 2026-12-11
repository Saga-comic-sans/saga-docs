# Surfaces and routes

Routes are file-based (TanStack Router, `web/src/routes`). `_app` is the signed-in layout; it redirects to `/login?next=…` without a session. Product requirements per screen: [PRD §13](../../PRD.md) and §8.16–8.23.

| Route | Screen | Users | Data source | PRD |
|---|---|---|---|---|
| `/` | Landing: what SAGA does, how a node joins | Public | Static | — |
| `/login` | Sign in, second factor | Public | Node API | FR-SET |
| `/join` | Join a node with a 6-digit invite code, password, security key | Public | Node API | FR-SET, D-20 |
| `/patients` | Department patient list: tabs, filters, custom columns, add/import, CSV export | Clinical staff | Node API | FR-PAT |
| `/patients/$id` | Patient record: live dossier (Tiptap), versions, sign, restore, comments with mentions, vitals, medications, files, share with hospital (purpose, expiry), activity, presence | Clinical staff | Node API (second factor required) | FR-REC |
| `/resources` | Beds, equipment, blood, pharmacy per department; share with network; loans | Clinical staff, admins | Node API | FR-RES |
| `/analytics` | Department analytics, week / month / year, CSV export | Heads, admins | Node API | FR-ANA |
| `/network` | Map and list of hospitals (status, latency, capacity, shared resources and workflows) | All | **Mock** (`src/api/network.ts`); the node already serves `GET /hospitals` | FR-NET |
| `/workflows` | Definitions, Incoming, Outgoing, History; launch a run; respond | All | **Mock** (`src/api/workflows.ts`) | FR-WFL |
| `/workflows/$id` | Workflow builder canvas (`@xyflow/react`): trigger, executors, data, resource, targets, danger, approval, notify, response, escalation | Admins | **Mock** | FR-WFL |
| `/assistant` | Local assistant with cited sources, threads | All | **Mock** (`mocks/assistant-engine.ts`) | FR-AST, D-18 |
| `/settings` | Profile, notifications, appearance, security (sessions), members and invites, node, network, audit log | All; admin tabs for admins | Node API | FR-SET |

Shell-wide: department switcher (D-14), ⌘K search palette (node `GET /search`), notifications bell (node API), live updates through server-sent events (`GET /api/v1/events`).

## What "on mock" means

Mock screens run on an in-memory dataset seeded in the browser (`web/src/mocks`). They look complete but do not reach the node or other hospitals. They switch to the API when the back-end implements workflows (`/workflows`, `/requests`) and the assistant (both return 501 today). The network map needs live peer capacity, which comes from gRPC reads and PD (planned); until then peer profiles are demo data on the node (`profile_is_demo`).

## Devices and languages

- Phones, tablets and desktops.
- English, French, Arabic (right-to-left).
- Light and dark themes, saved on the device.
