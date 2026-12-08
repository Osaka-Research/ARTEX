<div align="center">

# ARTEX

**Autonomous multi-agent penetration testing platform in a single Go + Next.js binary — uniting a dual asset/exploration graph, MITM traffic capture, and human-in-the-loop command interception.**

Fork of [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) (English translation of [Autumn-27's ARTEX](https://github.com/Autumn-27)) · Maintained under AGPL-3.0

[![Go 1.26](https://img.shields.io/badge/Go-1.26-00ADD8?logo=go&logoColor=white)](go.mod)
[![Next.js 16](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)](web/package.json)
[![CI](https://github.com/Osaka-Research/ARTEX/actions/workflows/ci.yml/badge.svg)](https://github.com/Osaka-Research/ARTEX/actions/workflows/ci.yml)
[![License: AGPL-3.0](https://img.shields.io/github/license/Osaka-Research/ARTEX)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/Osaka-Research/ARTEX?style=social)](https://github.com/Osaka-Research/ARTEX)

[Quick Start](#quick-start) · [Why ARTEX](#why-artex) · [Features](#features) · [How It Works](#how-it-works) · [Configuration](#configuration) · [Screenshots](#screenshots)

<br/>

<img src="screenshots/dashboard.png" alt="ARTEX Dashboard — overview, token usage, and live activity stream" width="100%" />

</div>

---

## Why ARTEX

Single-turn LLM security wrappers lose context across multi-step attack chains, report unverified guesses without HTTP proof, and execute raw shell commands without guardrails. ARTEX separates **asset discovery** from **task reasoning** into two PostgreSQL-backed graphs, routes execution through a recording MITM proxy and AST-validated command gate, and verifies findings against captured evidence.

| Capability | Ad-hoc LLM CLI Wrappers | Traditional Scanners | ARTEX |
| :--- | :--- | :--- | :--- |
| **Attack-Chain State** | Stateless chat history | Fixed check templates | Dual Asset + Exploration graphs with cross-wakeup planner todolist |
| **Command Guardrails** | Unchecked shell execution | N/A | `string` / `regex` / `argv` Bash AST rules (`mvdan.cc/sh/v3`) + human approval |
| **Evidence & Verification** | Unchecked model claims | Signature matches only | Recording MITM proxy (`:8788`), Chrome extension, and POE body verification |
| **Deployment** | Multiple runtimes & scripts | Heavy SaaS / agents | Single `CGO_ENABLED=0` binary (embedded UI) or Docker Compose stack |
| **LLM Support** | Single vendor lock-in | N/A | Anthropic, OpenAI, OpenAI Responses, and keyless local Ollama |

---

## Features

- **Dual-Graph Attack Planning**: Separates a globally shared **Asset Graph** (`root_domain` → `subdomain` → `service` → `endpoint`) from a per-task **Exploration Graph** (`goal` → `intent` → `fact` → `finding`), linked via `exploration_anchors` for live test coverage tracking.
- **Deterministic Multi-Step Chains**: An event-driven planner maintains a persistent per-task todolist and dispatches intents only when prerequisite facts exist, while workers search peer execution traces (`search_all_worker_traces`, `get_worker_trace`) to reuse raw observations.
- **AST-Validated Command Interception**: Intercept rules support `string`, `regex`, and `argv` prefix matching parsed with `mvdan.cc/sh/v3` (rejecting pipes, subshells, wrappers, and variable expansions), alongside human-in-the-loop approval and an API-level `target_gate`.
- **Verified Findings & Dedicated Retester**: Findings track `poe_level` (0–4), `counterevidence`, and `confidence_rationale`; `verified` status requires bound HTTP proof and verbatim quote matching against decoded response bodies. A dedicated `retester` agent re-validates fixes on demand.
- **Full-Traffic Capture (MITM Proxy + Browser Extension)**: The built-in `go-mitmproxy` listener on `127.0.0.1:8788` records tool traffic, while the unpacked MV3 extension (`extension/`) streams authenticated browser sessions (2FA/CAPTCHA flows) to `POST /api/traffic/ingest` (256 KiB body cap, batched every 10 entries).
- **Rate Pacing, Prompt Hardening & Budgets**: Optional `ARTEX_NOISE_PROFILE` (`quiet` / `balanced` / `aggressive`) paces target HTTP calls with 429/503 backoff and GET deduplication; nonce-tagged boundaries isolate untrusted tool output by default; token/turn budgets cap task and worker spend.
- **Batteries-Included Docker Toolbox & Asset Sync**: Docker builds package pinned, checksum-verified `nuclei`, `httpx`, `subfinder`, `katana`, `ffuf`, `dalfox`, `sqlmap`, `bbot`, `nmap`, and Playwright Chromium, plus one-click asset import from [ScopeSentry](https://github.com/Autumn-27/ScopeSentry).

---

## Quick Start

> **Prerequisites**: Docker + Docker Compose (recommended), or Go `1.26+`, Node.js `22+`, and PostgreSQL `16+` for local builds. LLM credentials (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, or local Ollama) can be provided via environment variables or configured in the web UI.

### Option 1: Docker Compose (3 Steps)

```bash
# 1. Clone and configure environment
git clone https://github.com/Osaka-Research/ARTEX.git
cd ARTEX
cp .env.example .env   # set POSTGRES_PASSWORD (and optionally ANTHROPIC_API_KEY / OPENAI_API_KEY)

# 2. Build locally and start PostgreSQL + ARTEX
docker compose up -d --build

# 3. Grab the one-time setup token and open http://localhost:8787/setup
docker compose logs artex | grep "Setup token"
```

*Alternatively, run `./install.sh` for an interactive guided setup (Docker or local build).*

> [!NOTE]
> The Docker image is built locally from your checkout (`artex:local`). The web UI binds to `127.0.0.1:8787` by default; set `ARTEX_BIND_ADDR=0.0.0.0` in `.env` if accessing from another host or Windows over WSL.

### Option 2: Build Single Binary from Source

```bash
# 1. Export static Next.js frontend into the Go embed directory
cd web && npm ci && npm run build:static && cd ..
rm -rf server/webui/dist && cp -r web/out server/webui/dist

# 2. Compile the single binary with embedded UI
CGO_ENABLED=0 go build -tags embedui -o artex ./cmd/artex

# 3. Configure PostgreSQL and launch via the supervisor script
cp config.example.json config.json   # fill in database host/port/user/password/dbname
./start.sh                           # listens on http://127.0.0.1:8787 (proxy on 127.0.0.1:8788)
```

For cross-platform release archives (`linux/amd64`, `linux/arm64`, `darwin/amd64`, `darwin/arm64`, `windows/amd64`), run `./build.sh --release` (outputs to `dist/` with `SHA256SUMS`).

### Option 3: Local Development

```bash
./dev.sh   # backend (:8787) + MITM proxy (:8788) + Next.js dev server (:5173)
```

- Run Go unit/integration tests: `go test ./...` (DB tests use `ARTEX_PG_DSN` when set).
- Preview UI without a backend: `cd web && NEXT_PUBLIC_MOCK=1 npm run dev`.

---

## How It Works

ARTEX embeds a Next.js static UI inside a Go `net/http` server (`cmd/artex`), driven by an event-driven scheduling engine and the [`norma`](https://github.com/Autumn-27/norma) agent SDK.

### System Layering

```mermaid
flowchart TB
  subgraph FE["Frontend Next.js (embedded via go:embed)"]
    UI["Dashboard · Tasks · Assets · Coverage Graph · Traffic · Workspace · Settings"]
  end
  subgraph SRV["server (Go net/http)"]
    API["REST /api/* · JWT Auth · SSE"]
    ENG["Engine Scheduling Loop"]
    MGR["Manager (task / engine / store lifecycle)"]
  end
  subgraph AG["agent (norma SDK)"]
    GO["goals (decomposition + scope)"]
    PL["planner (sole intent generator)"]
    WK["worker (executor ×N)"]
    MA["mainagent (human-in-the-loop)"]
  end
  subgraph DB["PostgreSQL"]
    AGRAPH["Asset Graph (assets / companies / task_scope)"]
    EGRAPH["Exploration Graph (nodes / anchors / activity)"]
  end
  subgraph SUB["Supporting Subsystems"]
    PROXY["Recording MITM Proxy (:8788)"]
    GUARD["Guard / Intercept (approval gate)"]
    ENR["Enrich (async DNS / HTTP)"]
    EXT["MCP · Skills · Memory · Report"]
  end

  UI -->|HTTP / SSE| API
  API --> MGR --> ENG
  ENG --> PL
  ENG --> WK
  API --> MA
  API --> GO
  PL --> DB
  WK --> DB
  MA --> DB
  GO --> DB
  WK -->|"Bash / HTTP traced"| PROXY
  WK --> GUARD
  WK --> ENR
  PL -.-> EXT
  WK -.-> EXT
  MA -.-> EXT
```

### Dual-Graph & Closed-Loop Execution

The **Asset Graph** deduplicates and structures targets (`root_domain → subdomain → service → endpoint`) across tasks. The **Exploration Graph** tracks per-task reasoning (`goal → intent → fact → finding`) linked back to concrete assets through `exploration_anchors`.

```mermaid
flowchart LR
  subgraph EG["Exploration Graph (per-task reasoning chain)"]
    direction TB
    G["goal"] -->|spawns| I1["intent A"]
    I1 -->|yields| F1["fact"]
    F1 -->|derived_from| I2["intent B"]
    I2 -->|proves| FD["finding"]
  end
  subgraph AG["Asset Graph (globally shared)"]
    direction TB
    RD["root_domain"] --> SD["subdomain"] --> SV["service"] --> EP["endpoint"]
  end
  I1 -. anchor .-> SD
  F1 -. anchor .-> SV
  I2 -. anchor .-> EP
  FD -. anchor .-> EP
```

Every graph write-back triggers a debounced wake-up of the planner, which reads the current coverage and shared todolist, dispatches new intents only for uncovered directions, and repeats until goals are proven via `prove_goal`:

```mermaid
sequenceDiagram
  autonumber
  participant EV as Graph-Change Debounce
  participant P as Planner
  participant FR as Frontier Intent Queue
  participant W as Worker
  participant PX as MITM Proxy (:8788)
  participant DB as Dual Graphs + Activity

  EV-->>P: wake up
  P->>DB: read graph_overview + coverage + todolist
  P->>FR: dispatch 0..N intents (with asset_ids)
  W->>FR: claimNext()
  W->>DB: fetch initial asset context
  W->>PX: execute tools (Bash / HTTP / MCP)
  PX-->>W: traced response
  W->>DB: write back facts / assets / findings + step activity
  DB-->>EV: emit graph change
```

### Worker Trace Sharing & Multi-Round Todolist

- **Process-level trace exchange**: Workers inspect peer execution steps before facts are formalized using `list_worker_traces`, `search_all_worker_traces(q)`, and `get_worker_trace(intent_id, step_ids=[...])` while remaining scoped to their own claimed intent.
- **Persistent planner todolist**: Because each planner wake-up runs in a fresh session, the per-task shared todolist records multi-step dependency chains (e.g., *injection point → credentials → lateral movement → privilege escalation*) and dispatches each stage only after prerequisites produce observed facts.

### Repository Layout

| Path | Purpose |
| :--- | :--- |
| `cmd/artex/` | CLI entrypoint (`-addr`, `-data`, `-proxy`), banner, and graceful shutdown |
| `agent/` | Planner, worker, mainagent, retester, budgets, prompt guards, and toolsets |
| `server/` | HTTP/SSE API, JWT auth, task lifecycle manager, MCP discovery, embedded UI |
| `db/` | PostgreSQL (`pgx`) schema and idempotent startup migrations |
| `guard/` & `intercept/` | Rule matching (`string`, `regex`, `argv` AST), judge, and approval gates |
| `traffic/` & `evidence/` | `go-mitmproxy` recorder, SQLite stores, POE verification, external ingest |
| `egress/` & `enrich/` | Target rate-limiting noise profiles, retries, async DNS/HTTP enrichment |
| `extension/` | Chrome/Edge MV3 browser extension for authenticated traffic capture |
| `skills/` | Built-in security skills (`api-recon`, `api-security`, `bbot-recon`, `codeaudit`, etc.) |
| `web/` | Next.js 16 + React 19 + shadcn/ui + `@antv/g6` frontend |

---

## Configuration

### CLI Flags (`./artex` / `./start.sh`)

| Flag | Default | Description |
| :--- | :--- | :--- |
| `-addr` | `127.0.0.1:8787` | HTTP server listen address (serves UI, REST API, and SSE) |
| `-proxy` | `127.0.0.1:8788` | MITM traffic recording proxy address (empty string disables it) |
| `-data` | `<exe_dir>/data` | Directory for local SQLite stores and task workspace files |

*Always launch prebuilt binaries via `./start.sh` (`start.bat` on Windows) rather than `./artex` directly—the supervisor script restarts the process with exponential backoff (up to 60s) on abnormal exits and forwards `SIGTERM` cleanly.*

### Environment Variables

Precedence for database and skills: environment variables override `config.json` (`ARTEX_CONFIG` overrides the config file path).

| Variable | Default | Description |
| :--- | :--- | :--- |
| `ARTEX_PG_DSN` | — | Full PostgreSQL DSN (overrides `config.json` `database` fields) |
| `ARTEX_CONFIG` | `./config.json` | Custom path to JSON config file |
| `ARTEX_SKILL_DIR` | `./skills` | Root directory containing skill subdirectories (`SKILL.md`) |
| `ARTEX_BIND_ADDR` | `127.0.0.1` | Docker Compose host bind address for port `8787` |
| `ARTEX_JWT_KEY_DIR` | `<exe_dir>` (`/app/keys` in Docker) | Directory storing `jwt.key` and `secret.key` |
| `ARTEX_SECRET_KEY` | Auto-generated `keys/secret.key` | 32-byte key (base64 or hex, e.g. `openssl rand -base64 32`) for DB secret encryption |
| `ARTEX_TRUSTED_PROXIES` | Empty (disabled) | Comma-separated proxy CIDRs trusted for `X-Forwarded-For` login rate limiting |
| `ANTHROPIC_API_KEY` | — | Anthropic API key (can also be configured in the UI) |
| `OPENAI_API_KEY` | — | OpenAI API key (can also be configured in the UI) |
| `ARTEX_LLM_PROVIDER` | — | Provider format: `anthropic`, `openai`, `openai-responses`, or `ollama` |
| `ARTEX_LLM_MODEL` | — | Default LLM model identifier |
| `ARTEX_LLM_BASE_URL` | — | Custom API base URL (Anthropic: no `/v1`; OpenAI/Ollama: include `/v1`) |
| `ARTEX_LLM_PROXY` | — | Outbound HTTP/SOCKS proxy URL for LLM requests |
| `ARTEX_UNTRUSTED_BOUNDARY` | On (`1`) | Wraps tool results in nonce-tagged markers; set `0`/`false`/`off`/`no` to disable |
| `ARTEX_NOISE_PROFILE` | `off` | Target HTTP pacing for WebFetch/http tools/enrich: `off`, `quiet`, `balanced`, `aggressive` |
| `ARTEX_TARGET_USER_AGENT` | Empty | Fallback `User-Agent` header applied when `ARTEX_NOISE_PROFILE` is active |
| `ARTEX_TASK_BUDGET_TOKENS` | `0` (unlimited) | Max tokens across a full task (recommended `>70000` for multi-worker exploration) |
| `ARTEX_TASK_BUDGET_TURNS` | `0` (unlimited) | Max turns across a full task |
| `ARTEX_INTENT_BUDGET_TOKENS` | `0` (unlimited) | Max tokens per single worker intent execution |
| `ARTEX_INTENT_BUDGET_TURNS` | `0` (unlimited) | Max turns per single worker intent execution |
| `ARTEX_UPDATE_CHECK` | Off | Set `1` to enable daily check against GitHub Releases API for a UI update banner |
| `ARTEX_NOTIFY_ALLOW_LOCAL` | Off | Set `1` to permit webhook notifications to local/loopback targets |

<details>
<summary><strong>Operational Guides: Reverse Proxy (HTTPS + SSE), Backups, Upgrades, Browser Extension & Asset Sync</strong></summary>

#### Reverse Proxy Deployment (Nginx + SSE)
UI, REST API, and SSE share port `8787` on the same origin, so `NEXT_PUBLIC_SSE_BASE` does not need to be set unless using a separate SSE subdomain (which requires rebuilding the frontend). Disable proxy buffering so SSE events stream in real time, and configure `ARTEX_TRUSTED_PROXIES` (e.g. `127.0.0.1/32` for host installs, or the Docker bridge gateway IP for Compose) so login rate limiting (10 attempts/min per IP) tracks real client IPs:

```nginx
server {
    listen 443 ssl;
    server_name your.domain.com;

    location / {
        proxy_pass http://127.0.0.1:8787;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 3600s;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }
}
```

#### Backups & Secret Keys
Back up both PostgreSQL and `keys/secret.key` (stored LLM keys, task credentials, and custom tool secrets are encrypted at rest; ARTEX refuses to start if encrypted rows exist without a matching key):

```bash
scripts/backup.sh --with-data          # dumps Postgres + archives data/, keeps 14 rotations
gunzip -c backups/artex-db-<ts>.sql.gz | docker compose exec -T postgres psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"
```

#### Upgrading
Restarting ARTEX automatically applies idempotent `schema.sql` updates while preserving `pgdata`, `./data`, `./keys`, and `./skills`:

```bash
./update.sh   # interactive Docker or local rebuild (if upgrading a clone from before 2026-10-23, reset to origin/main first)
```

#### Traffic Capture Browser Extension (`extension/`)
1. Open Chrome/Edge → Extensions → enable **Developer Mode** → **Load unpacked** → select `extension/`.
2. Enter your ARTEX URL and auth token in the popup, then click **Start capture**.
3. Browse authenticated flows (including 2FA/CAPTCHAs); text request/response pairs (truncated at 256 KiB, skipping images/fonts/media) are batched every 10 entries to `POST /api/traffic/ingest`.

#### ScopeSentry Asset Sync & Remote MCP
- **ScopeSentry**: In **Asset Sync**, provide your ScopeSentry URL and API key to import domains, subdomains, IPs, ports, and endpoints directly into the shared asset graph.
- **Remote MCP**: Supports both Streamable HTTP (`http`) and legacy SSE (`sse`, e.g., URL ending in `/sse` with `Authorization=Bearer <token>` header) under System Settings.

</details>

---

## Screenshots

| Dashboard (overview / token usage / activity stream) | Task list |
| :---: | :---: |
| ![Dashboard](screenshots/dashboard.png) | ![Tasks](screenshots/tasks.png) |

| Execution (sessions / tool calls) | Exploration graph |
| :---: | :---: |
| ![Execution](screenshots/sessions.png) | ![Exploration graph](screenshots/graph.png) |

| Findings & POE verification | Assets |
| :---: | :---: |
| ![Findings](screenshots/findings.png) | ![Assets](screenshots/assets.png) |

| Asset coverage graph (force-directed layout · tested highlights) |
| :---: |
| ![Asset coverage graph](screenshots/assets_test.png) |

| Traffic recording | Human-in-the-loop chat |
| :---: | :---: |
| ![Traffic](screenshots/traffic.png) | ![Chat](screenshots/chat.png) |

| Agent management | LLM configuration |
| :---: | :---: |
| ![Agent](screenshots/agents.png) | ![LLM](screenshots/llm.png) |

| Interception approvals | Backend logs |
| :---: | :---: |
| ![Interception](screenshots/intercept.png) | ![Logs](screenshots/logs.png) |

---

## References

- [Autumn-27/norma](https://github.com/Autumn-27/norma)
- [oritera/Cairn](https://github.com/oritera/Cairn)

---

## License & Authorized Use

Licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)** — see [LICENSE](LICENSE). Derivative works and network-hosted modifications must disclose complete source code under AGPL-3.0.

> [!CAUTION]
> **Authorized Testing Only**: ARTEX is an offensive security platform. Run it **only** against systems you own, isolated lab environments, or authorized targets within the explicit written scope and rules of engagement of an organization or bug bounty program. Scanning, probing, or exploiting systems without authorization is strictly prohibited, and all legal responsibility rests with the user. The software is provided "as is" without warranty.

---

<p align="center">
  If ARTEX is useful in your security workflows or research, consider giving it a ⭐ so others can find it.
</p>
