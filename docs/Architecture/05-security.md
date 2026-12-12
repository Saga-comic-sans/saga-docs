# Security and privacy audit

How SAGA protects identities, links, data and access. Sources: `saga-core/docs/pki-and-mtls.md`, ADR-001, ADR-002, `guides/backend/security.md`, `docs/api.md`. Legal requirements: [PRD §8.15](../../PRD.md) (FR-SEC), Loi 18-07 / 25-11, Loi 18-11.

## Threats and answers

| Threat | Answer | State |
|---|---|---|
| A stranger connects to a hospital's NATS, gRPC or PD port | mTLS: client certificate must chain to the network root; firewall allowlist on top | NATS and PD built; gRPC planned |
| A compromised node issues certificates for other nodes | Each node's intermediate CA is name-constrained to `*.<node>.saga`; SPIFFE ID must match the DNS SAN | Built (`mtls`, dev PKI) |
| Stolen root key | Root key is offline (air-gapped machine or hardware key), never on a node | Process; dev stands in with `deploy/pki/out/offline/` |
| A node must be removed | Its intermediate goes on PD's revocation list (`revoke`, or `revoke-intermediate` to replace a destroyed node's identity), checked in PD and node handshakes; NATS access removed by the users-file reload | Built |
| A peer reads another peer's messages | NATS `verify_and_map`: each peer may only read its own consumer `to-<peer>` on each server | Built |
| A peer forges a send | Consumer checks envelope `origin` = the peer whose server it reads, and target = self or `all`; otherwise dead-lettered | Built |
| Replayed or duplicated send | `Nats-Msg-Id` dedup (2-minute window) + inbox unique `event_id` | Built |
| Stolen staff password | Second factor (security key or TOTP) required before any patient-record read or write | Built |
| Session theft | HTTP-only, Secure, SameSite cookie; sliding expiry (`SESSION_TTL`, 12 h); sessions listable and revocable | Built |
| Tampering with the audit trail | Hash-chained `audit_events`; `GET /api/v1/audit/verify` walks the chain | Built |
| Peer reads a record without a reason | Cross-hospital access only through a share with purpose and expiry (D-16, D-24) | Shares built; gRPC reads planned |
| Patient data sent to AI tools | Assistant answers from node data only, never sends data out (D-18) | Assistant API planned (UI on mock) |
| Backups readable by the hosting peer | Every file encrypted with the owner's age public key (private key offline); signed sidecar checked by replicas and by `saga-restore` | Built |
| Disk theft | Encryption at rest | Planned |

## Identity: certificate hierarchy

```mermaid
flowchart TD
    ROOT["Root CA<br/>self-signed, key offline"]
    IA["node-a intermediate<br/>permitted DNS: node-a.saga"]
    IB["node-b intermediate<br/>permitted DNS: node-b.saga"]
    ROOT --> IA
    ROOT --> IB
    IA --> SA["grpc · nats · pd · backup<br/>30-day certs"]
    IB --> SB["grpc · nats · pd · backup<br/>30-day certs"]
```

| Certificate | Lifetime | Names |
|---|---|---|
| Root | 10 years, `pathlen:1` | Trust anchor on every node |
| Node intermediate | 5 years, `pathlen:0` | Permitted `DNS:<node>.saga` |
| Service (`grpc`, `nats`, `pd`, `backup`) | 30 days | `DNS:<svc>.<node>.saga`, `URI:spiffe://saga/<node>/<svc>` |

Private keys never leave the machine that generated them; only CSRs and certificates move. **Signing a node's intermediate is the approval to join** (ADR-002): the PD leader re-verifies the chain, expiry, revocation and name before admitting the node (planned).

## Every connection between nodes

Checked in order; any failure closes the connection (`backend/internal/platform/mtls`):

1. TLS 1.3 only. Chain valid: service cert → node intermediate → root, none expired.
2. The intermediate stayed within its name constraint.
3. The server's certificate carries the name the client dialled.
4. The peer proves it holds the private key (handshake signature).
5. Revocation check passes (runs in `VerifyConnection`, so resumed sessions too).
6. Peer checks pass, e.g. `RequireService("grpc")`; `PeerNodeID` requires the DNS SAN and SPIFFE ID to name the same node.

Renewed key pairs are picked up without a restart (file modification time checked on each handshake).

## Users inside a hospital

| Control | Rule |
|---|---|
| Joining | Admin invites (name, email, role, department) → 6-digit code → user sets a password of 12+ characters and enrols a security key (D-20) |
| Sign-in | Email + password → session cookie; second factor (WebAuthn or TOTP) marks the session |
| Patient data | Every patient-record endpoint returns `403 second_factor_required` until the second factor passed |
| Authorisation | Role and department checked on every handler; configurable roles with permissions are the target (D-23) |
| Audit | Every patient-record read and every write produces an `audit_events` row in the same transaction |
| Input | Validated at the edge from the OpenAPI schema; parameterised SQL only; body size limits |

## Privacy by design

- **Minimisation:** custom columns leave the node only if flagged `shared` (D-15); shares carry purpose and expiry (default 7 days).
- **No copies by default:** a live read is shown and discarded. Data is stored at another hospital only through an explicit send (share, transfer, workflow run), which carries its legal basis.
- **Synthetic data only** in tests, logs, fixtures and AI tools.
- **Secrets** only through environment variables; dev keys in `deploy/pki/out/` are gitignored and never used outside local development.

## Open items

| Item | Source |
|---|---|
| Automatic renewal of service certificates before 30 days | pki-and-mtls open question 1 |
| NATS refuses a revoked peer because its user is removed, not by checking the revocation list in its handshake | ADR-006 |
| PD status port (`/members`, `/status`) is plain, unauthenticated HTTP | service-discovery open question 1 |
| Audit of cross-hospital reads (gRPC) | Planned with gRPC |
