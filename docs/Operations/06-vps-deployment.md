# VPS deployment

The public SAGA network: four complete hospital stacks on one VPS, each isolated in its own Incus system container on its own bridge, reachable only through a self-hosted tunnel relay. Browsers get real HTTPS; hospitals talk to each other with mTLS end to end through the relay. Kit: [`saga-core/deploy/vps`](https://github.com/Saga-comic-sans/saga-core/tree/master/deploy/vps). Design: [Distributed system design](../Architecture/10-distributed-system-design.md).

## Live links

| Hospital | Node | City | PD role | Console |
|---|---|---|---|---|
| CHU Mustapha | `node-a` | Algiers | voter | <https://node-a.189-105-62-56.sslip.io> |
| CHU Oran | `node-b` | Oran | voter | <https://node-b.189-105-62-56.sslip.io> |
| CHU Constantine | `node-c` | Constantine | voter | <https://node-c.189-105-62-56.sslip.io> |
| CHU Tlemcen | `node-d` | Tlemcen | learner, admitted live | <https://node-d.189-105-62-56.sslip.io> |

No domain is needed: `sslip.io` resolves `node-a.189-105-62-56.sslip.io` to `189.105.62.56`.

## State checked on 2026-12-12

| Item | Value |
|---|---|
| Host | Ubuntu 26.04.1 LTS, kernel 7.0, KVM, 2 vCPU, 7.7 GiB RAM, 96 GB disk |
| Release running | `e8e7f61` on every hospital (images `ghcr.io/saga-comic-sans/saga-core/{node,pd,web,backup,ngrok}:e8e7f61…`, `nats:2.15.3-alpine`) |
| Hospitals | `hosp-a`, `hosp-b`, `hosp-c`, `hosp-d`: all 7 containers healthy in each |
| Node health | `status ok`, `db ok`, `cluster.source = pd` on all four; every peer link `ok` in both directions |
| PD | voters `node-a`, `node-b`, `node-c`; learner `node-d`; leader `node-c`; term 23; 4 members |
| Relay | `ngrokd` active; public 80, 443, 4443 and the PD/NATS/backup ports of all four hospitals |
| Public TLS | Let's Encrypt (issuer YE1), SANs `node-a…d.189-105-62-56.sslip.io`, valid until 2027-03-12 |
| Consoles | all four answer `200` over HTTPS |

## Topology

```mermaid
flowchart TB
    U(("Browsers")) -->|"HTTPS 443<br/>Let's Encrypt"| RELAY
    subgraph VPS["VPS 189.105.62.56 · Ubuntu 26.04 · Incus"]
        subgraph RB["relaybr 10.10.0.0/24"]
            RELAY["relay container<br/>ngrokd :80 :443 :4443<br/>TCP :1700N PD · :1400N NATS · :1900N backup"]
        end
        subgraph HA["hospa 10.11.0.0/24"]
            A["hosp-a<br/>Docker: postgres · nats · pd · node · backup · web · uplink"]
        end
        subgraph HB["hospb 10.12.0.0/24"]
            B["hosp-b<br/>same stack"]
        end
        subgraph HC["hospc 10.13.0.0/24"]
            C["hosp-c<br/>same stack"]
        end
        subgraph HD["hospd 10.14.0.0/24"]
            D["hosp-d<br/>same stack"]
        end
    end
    A -- "uplink tunnel" --> RELAY
    B -- "uplink tunnel" --> RELAY
    C -- "uplink tunnel" --> RELAY
    D -- "uplink tunnel" --> RELAY
    RELAY -. "peer traffic, mTLS end to end<br/>(relay sees ciphertext only)" .- A & B & C & D
```

- **Isolation:** each hospital has its own bridge, and the bridges are firewalled from each other. A hospital reaches a peer only through the relay, exactly as two real sites reach each other over the internet.
- **Every byte between hospitals goes through that hospital's uplink.** Cutting the uplink is a faithful "the hospital lost its internet" test.
- **The relay never terminates hospital-to-hospital TLS.** PD, NATS and backup traffic are raw TCP tunnels; mTLS runs between the two hospitals.
- **Local doors:** `:300N` on the host gives staff a path that does not use the uplink, the offline-first path.

### Ports per hospital N (a=1 … d=4)

| Port | Service | Protocol |
|---|---|---|
| `1700N` | PD (Raft and `PDService`) | gRPC, mTLS, `pd` certs |
| `1400N` | NATS JetStream | NATS over TLS, `verify_and_map` |
| `1900N` | Backup agent (`backup/v1`) | gRPC, mTLS, `backup` certs |
| `300N` | Local door (web) | HTTP, hospital LAN |
| 443 | Console `node-x.<ip>.sslip.io` | HTTPS (public) |

### Incus layout

| Instance | Network | Profile |
|---|---|---|
| `relay` | `relaybr` 10.10.0.0/24 | ngrokd from pinned source, systemd unit |
| `hosp-a…d` | `hospa…hospd` 10.11–14.0.0/24 | 2 CPU, 1.5 GB RAM, 20 GB, nested Docker |

`*.saga` names (`pd.node-a.saga`, `nats.node-b.saga`, …) resolve inside each hospital to the relay ports, so certificates carry the same names in dev, on the VPS and in production.

## Bring-up

### 1. Fresh VPS (once)

```bash
git clone https://github.com/Saga-comic-sans/saga-core.git && cd saga-core
sudo apt-get install -y incus && sudo adduser "$USER" incus-admin && newgrp incus-admin
deploy/vps/vps.sh bootstrap
```

`bootstrap` is idempotent: swap, firewall, Incus storage, five bridges, the hospital profile, bridge isolation, the relay with its public ports, `hosp-a/b/c` with Docker and local doors, `*.saga` DNS and the Let's Encrypt certificate.

### 2. Continuous deployment

```mermaid
flowchart LR
    DEV["merge to master"] --> GA["GitHub Actions<br/>Deploy to VPS (manual)"]
    GA -->|"build 6 images"| GHCR[("GHCR<br/>ghcr.io/saga-comic-sans/saga-core/*:sha")]
    GA -->|"SSH (deploy key)"| VPS["vps.sh deploy"]
    VPS --> R1["hosp-a: pull, up, wait healthy"]
    R1 --> R2["hosp-b"] --> R3["hosp-c"] --> R4["hosp-d"]
    VPS -. "optional: relay" .-> RL["restart ngrokd"]
```

Rolling: one hospital at a time, each must be healthy before the next starts, so the network never loses PD quorum during a deploy. Secrets: `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`, `VPS_KNOWN_HOSTS`.

### 3. Admitting a hospital (root key stays on the laptop)

```bash
VPS_IP=189.105.62.56 deploy/vps/admit.sh a "CHU Mustapha" Algiers 36.7538 3.0588
VPS_IP=189.105.62.56 deploy/vps/admit.sh b "CHU Oran" Oran 35.6971 -0.6308
VPS_IP=189.105.62.56 deploy/vps/admit.sh c "CHU Constantine" Constantine 36.3650 6.6147
```

```mermaid
sequenceDiagram
    participant L as Laptop (offline root)
    participant V as VPS · hosp-x
    L->>V: vps.sh env + csr (hospital generates its own key)
    V-->>L: CSR + fingerprint
    L->>L: confirm fingerprint · pki.sh sign-node
    L->>V: admission bundle (public files only)
    V->>V: install · issue service certs · up
    V->>V: PD joins via pd.node-a.saga:17001
```

`hosp-a` bootstraps PD; the others join through it. Demo data: `incus exec hosp-<h> -- docker exec node /node seed`.

### 4. Adding a hospital live

```bash
deploy/vps/vps.sh add-hospital d                                                   # VPS
VPS_IP=189.105.62.56 deploy/vps/admit.sh d "CHU Tlemcen" Tlemcen 34.8828 -1.3167   # laptop
```

Within seconds every hospital links to it, PD lists it as a learner and its encrypted backups get two replicas. No existing container restarts.

## Operations

| Task | Command |
|---|---|
| Health of everything | `deploy/vps/vps.sh status` |
| One hospital's logs | `incus exec hosp-b -- docker logs -f node` |
| Restore point / roll back | `incus snapshot create hosp-b demo` / `incus snapshot restore hosp-b demo` |
| Renew public HTTPS | `vps.sh relay-tls && vps.sh relay-up` |
| PD admin API | `vps.sh admin-door`, then `ssh -N -L 7441:127.0.0.1:7441 <user>@<ip>` |
| Promote two learners | `POST https://pd.node-a.saga:7441/members/node-b/promote?with=node-c` (admin cert) |
| Chaos | `CHAOS_TARGET=incus CHAOS_HOSPITALS="a b c" deploy/chaos/chaos.sh list` |
| Narrated demo | `deploy/chaos/demo.sh` or `deploy/chaos/demo.sh --auto 8` |
| Without a registry | `vps.sh build`, `vps.sh ship b`, `vps.sh relay-up` |

## Capacity watch

| Volume | hosp-a | hosp-b | hosp-c | hosp-d |
|---|---|---|---|---|
| All Docker volumes | 5.2 GB | 10.9 GB | 15.7 GB | 15.7 GB |
| of which `saga_backups` (hosp-c) | | | 15.5 GB | |

The backup volumes grow with every WAL segment each hospital holds for its peers. Retention keeps the last 3 base backups plus their WAL; on a 96 GB demo host, lower `backup.keep_base` or set `BACKUP_QUOTA_BYTES` per owner, and prune the Docker build cache (`docker builder prune`, 3.6 GB reclaimable on `hosp-a`).

## Hardening notes

- `ngrokd` does not authenticate tunnel clients: restrict port 4443 at the provider firewall to the VPS itself. SAGA's own traffic is unaffected, because every hospital link is mTLS against the SAGA root.
- The relay is shared by the four demo hospitals; in production each site has its own uplink, and a hospital keeps working locally while its uplink is down.
- The PD admin API is never exposed publicly: it is reachable only through `vps.sh admin-door` and an SSH tunnel, with a root-signed admin certificate.
