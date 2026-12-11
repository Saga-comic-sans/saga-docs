# Auth and access

Who may do what, for people (staff on one node) and for machines (nodes in the network). Sources: `saga-core/docs/api.md`, `guides/backend/security.md`, `docs/pki-and-mtls.md`; product rules in PRD FR-SEC, FR-SET and D-20, D-23.

## Staff on a node

Accounts exist **only on the node that created them**; there is no network-wide user directory.

```mermaid
sequenceDiagram
    participant A as Admin
    participant N as node API
    participant U as New staff member
    A->>N: POST /staff/invites {name, email, role, departmentId}
    N-->>A: Staff (pending) + 6-digit code (returned by the API only with SAGA_DEMO=1)
    A->>U: code, out of band
    U->>N: POST /auth/join {code, name, departmentId, password ≥ 12}
    N-->>U: signed in
    U->>N: POST /auth/join/security-key (WebAuthn)
```

| Step | Endpoint | Rule |
|---|---|---|
| Sign in | `POST /auth/sign-in` | Email + password → HTTP-only, Secure, SameSite session cookie; sliding expiry `SESSION_TTL` (12 h) |
| Second factor | `POST /auth/second-factor` | WebAuthn assertion or TOTP code marks the session |
| Patient data | middleware `RequireSecondFactor` | Every record operation returns `403 second_factor_required` until the session passed the second factor |
| Sessions | `GET /me/sessions`, `DELETE /me/sessions/{id}` | List and revoke devices |
| Password | `PUT /me/password` | `{current, next}` |
| Sign out | `POST /auth/sign-out` | Revokes the session |
| Remove staff | `DELETE /staff/{id}` | Soft delete (`removed_at`), revokes sessions; admin only |

## Roles and permissions

- Today: a fixed role list (`GET /roles`) and an `admin` flag. Admin-only: invites, staff changes, node settings, audit log.
- Target (D-23): configurable **Role** with permissions `{action, object_type, scope}`; actions `create`, `read`, `edit`, `sign`, `share`, `launch_workflow`, `answer_workflow`, `manage_schema`, `manage_workflows`. Comes after the web app is fully wired.
- Every handler checks role and department.

## Cross-hospital access

- A hospital sees another hospital's record only through an **active share** with purpose and expiry (D-16, D-24), or (planned) a gRPC read allowed by a share or legal basis.
- Shared data arrives as a send and is stored by the receiver; expiry and `share.revoked` stop its display.
- ⌘K **Request access** writes an `access_requests` row and sends `access.requested`; it is `queued` while the holder is offline.

## Audit

- `audit_events` is append-only and hash-chained (`prev_hash`, `hash`); `GET /audit/verify` walks the chain and returns `{valid, brokenAt}`.
- Written in the same transaction as every write and every patient-record read, file download and search that matched patients.
- Readable by admins (`GET /audit`); feeds the record Activity tab and Settings › Audit log.

## Node identity (machine to machine)

| Element | Rule |
|---|---|
| Identity | Each backend presents its `grpc` service certificate (`TLS_CERT_FILE`, `TLS_KEY_FILE`, `TLS_ROOT_FILE`) to its own NATS server and to peers' servers |
| NATS authorisation | Certificate DNS SAN = NATS user (`verify_and_map`); peers limited to their own consumer |
| gRPC authorisation (planned) | `mtls.RequireService("grpc")`; `PeerNodeID` gives the calling node for audit and share checks |
| Admission | Signed intermediate = approval to join (ADR-002); PD leader re-checks the chain (planned) |
| Removal | Intermediate on PD's revocation list, checked at every handshake (planned) |

Details: [Architecture 05 Security](../Architecture/05-security.md).
