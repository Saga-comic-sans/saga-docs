# Testing and CI

Source: `saga-core/Makefile`, `guides/general/quality-gates.md`, `guides/backend/testing.md`, `guides/frontend/testing.md`.

## The one gate

```sh
make check   # check-ai + check-arch + fmt-check + test + web-check
```

| Part | Checks |
|---|---|
| `check-ai` | Guides, skills, agents, hooks and `AGENTS.md` agree |
| `check-arch` | Architecture rules for web and backend (dependency directions, single API client, legacy ratchet, no colour literals, package names) |
| `fmt-check` | `gofmt` clean |
| `test` | `go vet ./...` + `go test ./...` in `backend/` |
| `web-check` | `pnpm build` (Vite build + `tsc --noEmit`) |

`make gen-check` regenerates sqlc, protobuf and OpenAPI code and fails if committed generated code is stale.

## Suites

| Suite | Command | Needs |
|---|---|---|
| Go unit | `make test` | Nothing |
| mTLS handshakes | `cd backend && go test -race ./internal/platform/mtls/` | Nothing (throwaway PKI) |
| Integration | `cd backend && go test -tags integration ./test/integration` | Hospital a's Postgres running; uses a dedicated `saga_test` database, dropped and recreated per run; refuses the dev database |
| Chaos (mesh) | `make test-chaos` | `make up`; cuts and restores links, restarts containers, checks permissions and delivery |
| mTLS simulation | `cd backend && go run ./cmd/mtlssim [node-a node-b …]` | `make certs` |
| Web typecheck | `cd web && pnpm typecheck` | `pnpm install --frozen-lockfile` |

Integration tests cover identity, patients, resources, search and analytics, peers, and the outbox (rolled-back transaction leaves no row, duplicate inbox `event_id` is a no-op, HLC seed, dev ping).

## Git workflow

- `make hooks` enables `pre-commit` and `commit-msg` hooks (`.githooks`).
- Conventional commit messages (`feat(backend): …`, `docs: …`, `build(deploy): …`).
- One issue per branch (`feat/<issue>-<slug>`), merged through pull requests.

## Not yet

- No hosted CI pipeline is described in the repo; `make check` is the gate run locally and by hooks.
- No end-to-end browser tests.
