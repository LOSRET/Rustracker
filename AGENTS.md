# AGENTS.md

Shared instructions for AI coding agents working in this repository (Claude Code, OpenCode, Codex, etc.).

For Linux production deployment, see [agent-install.md](./agent-install.md).

## Hard Rules

1. **No panics in production code.** Do not use `.unwrap()`, `.expect()`, or panicking indexing in `src/` outside `#[cfg(test)]`. Use `if let`, `match`, `.map()`, `.unwrap_or()`, or `?`. Tests, examples, and `build.rs` are exempt.
2. **Verify before committing.** Run the relevant checks from [Validation](#validation) before committing code changes.
3. **Never guess APIs or configs.** Verify uncertain crate/library signatures, options, and breaking changes in repository code or official docs before writing.
4. **Keep changes surgical.** Every changed line should trace directly to the user's request. Do not refactor, reformat, or "improve" unrelated code. Remove only orphans your own changes create; mention pre-existing dead code instead of deleting it.
5. **Security defaults.** Never print, log, or commit `RUSTRACKER_ADMIN_TOKEN`. Keep `--trust-proxy-headers` disabled (`false`) by default; only trust proxy headers behind a trusted reverse proxy.
6. **Git workflow.**
   - Sync before editing: `git fetch`, check `git status`; if clean `git pull`, if dirty stash or commit first.
   - Small changes (single file, simple fix, minor tweak): commit directly to the current branch.
   - Large changes (multi-file, new feature, refactor, version bump): create a new branch and open a PR with `gh pr create`.
   - Repository hooks live in `.githooks/` (enable with `git config core.hooksPath .githooks`). `commit-msg` strips solitary `@` lines; `post-commit` **auto-pushes** the checked-out branch to its upstream (or `origin/<branch>` if no upstream is set).

## Working Principles

- **Think first:** State assumptions explicitly. If requirements are ambiguous or a simpler approach exists, surface tradeoffs and ask before implementing.
- **Simplicity first:** Write the minimum code that solves the task. No speculative features, configurability, or single-use abstractions.
- **Goal-driven execution:** Turn tasks into verifiable criteria (e.g., reproduce bug with a test → fix → pass tests). For multi-step work, state a brief plan with a verification check per step.

## Project Overview

Rustracker is a lightweight, high-performance HTTP BitTorrent tracker in Rust (BEP 3 `announce`/`scrape`) with an embedded Vue 3 dashboard on the same port and compile-time peer ID client identification.

- **Requirements:** Rust 1.85+ (edition 2021); Node 20.19+ or 22.12+ for the `dashboard` feature.
- **Features:**
  - `dashboard` (default): embeds `frontend/` SPA via `build.rs` (runs `npm run build` automatically).
  - `personal-contact`: enabled at Vite build time via `VITE_PERSONAL_CONTACT=true` (set in `sync-deploy.yml`, unset in public `release.yml`).
- **Allocator:** `tikv-jemallocator` is the global allocator on Linux only; other platforms use the system allocator.

## Commands

### Build & Run

```bash
# Release build with embedded dashboard (requires frontend/node_modules)
cargo build --release

# Release build without dashboard (no Node required)
cargo build --release --no-default-features

# Run locally
cargo run --release -- --listen 127.0.0.1:8080
RUST_LOG=debug cargo run --release

# Cross-compile Linux musl from Windows (uses .cargo/config.toml zig-cc)
cargo build --release --target x86_64-unknown-linux-musl
```

### Frontend (`frontend/`, Vue 3 + Vite + Tailwind)

```bash
cd frontend && npm install     # first time only
cd frontend && npm run dev     # proxies /api, /announce, /scrape to 127.0.0.1:8080
cd frontend && npm run build   # outputs to ../dist/
```

### Validation

Matches `.github/workflows/ci.yml` and `.github/workflows/frontend.yml`:

```bash
# Rust (run before committing Rust changes)
cargo fmt --check
cargo clippy --lib --tests -- -D warnings
cargo test
cargo test --no-default-features

# Single test / doctests
cargo test <test_name>
cargo test --doc

# Frontend (run before committing frontend/ changes)
cd frontend && npm run lint -- --max-warnings=0
cd frontend && npm run typecheck
cd frontend && npm run format:check
cd frontend && npm run build
cargo test index_returns_dashboard_html
```

### Benchmarks & Load Tests

```bash
cargo run --release --example announce_load -- 2000 200 100
cargo run --release --example load_test -- --duration 60 --concurrency 500 --torrents 1000 --peers 50000
cargo run --release --example rps_bench
cargo run --release --example unified_bench
cargo run --release --example memory_tracker_bench
cargo run --release --example memory_jemalloc_bench
cargo run --release --example memory_mimalloc_bench
cargo run --release --example shrink_bench          # env: SHRINK_TORRENTS, SHRINK_BULK
```

## Architecture & Module Map

Three-layer design: `core/` → `protocol/` → `server/`.

| Path | Responsibility |
|---|---|
| `src/core/` | Pure tracker engine (no I/O). `tracker.rs` holds `BTreeMap<InfoHash, Swarm>`; `swarm.rs` stores packed binary peers (6B IPv4 / 18B IPv6) with `shrink_if_idle`; `counters.rs` O(1) snapshots; `topk.rs` top-K ranking; `types.rs` core types. |
| `src/protocol/` | Network-free BT protocol. `bencode.rs` serializer; `announce.rs` BEP 3 announce/scrape parsing; `client_id.rs` compile-time 256×256 peer ID lookup table. |
| `src/server/` | Axum HTTP layer. `pool.rs` 64-shard `RwLock<Tracker>`; `handlers.rs` `/announce`, `/scrape`, `/healthz`, `/api/*`, static dashboard; `admin.rs` authenticated `/api/blacklist` and shared `BlacklistAdmin` service; `mcp.rs` Streamable HTTP MCP endpoint at `/mcp` (stateless JSON, reuses `BlacklistAdmin`); `audit.rs` appends JSONL mutations to `<blacklist-stem>.audit.jsonl`; `blacklist.rs` 5s hot-reload + atomic rewrite; `trends.rs` + `trends/` 7-day ring buffer with 10-min JSONL persistence; `rps.rs` announce/scrape RPS meter. |
| `src/server.rs` | `AppState` shared across handlers (pool, trends, blacklist, audit log, admin token, `mcp_enabled`, RPS meter). |
| `src/main.rs` | CLI parsing (`clap` + env fallback), allocator setup, server startup, background tasks (1s expiry sweep, 10m trend sample, 5s blacklist watch). |
| `build.rs` | With `dashboard` feature, builds `frontend/` and embeds `dist/` into `$OUT_DIR/assets_manifest.rs`. |
| `frontend/` | Vue 3 + Vite + Tailwind SPA embedded into the binary when `dashboard` is enabled. |

## Testing Gotchas

- Integration tests in `tests/tracker_http.rs` use `axum::Router::oneshot()` with `tower::ServiceExt` (no real TCP socket).
- Use `app()`, `sharded_app()`, and `request_with_connect_info()` so handlers receive a mock `SocketAddr`.
- **MCP tests:** send `initialize`, then `tools/list` or `tools/call` with `MCP-Protocol-Version: 2025-06-18` **and a `Host` header** (`rmcp` validates `Host` even with host allowlist disabled).

## CLI Configuration

All flags accept env var fallbacks; CLI takes precedence.

| Flag | Env Var | Default | Notes |
|---|---|---|---|
| `--listen` | `RUSTRACKER_LISTEN` | `[::]:8080` (Linux); `[::]:8080` + `0.0.0.0:8080` (Windows) | Comma-separated and repeatable |
| `--interval-secs` | `RUSTRACKER_INTERVAL_SECS` | `1800` | Advertised to peers (expiry sweep is fixed at 1s) |
| `--peer-timeout-secs` | `RUSTRACKER_PEER_TIMEOUT_SECS` | `3000` | Peer expiry threshold |
| `--blacklist` | `RUSTRACKER_BLACKLIST` | none | Path to blacklist file |
| `--trends-file` | `RUSTRACKER_TRENDS_FILE` | none | Path to trends JSONL |
| `--admin-token` | `RUSTRACKER_ADMIN_TOKEN` | none | Bearer token for admin API & `/mcp` |
| `--no-mcp` | `RUSTRACKER_NO_MCP` | `false` | Disables `/mcp` even when admin token is set |
| `--trust-proxy-headers` | `RUSTRACKER_TRUST_PROXY_HEADERS` | `false` | Trust `CF-Connecting-IP` / `X-Real-IP` / `X-Forwarded-For` |

## Key Endpoints

- `GET /announce` — BEP 3 announce
- `GET /scrape` — BEP 3 scrape (max 200 `info_hash` params; >200 returns bencoded 400)
- `GET /healthz` — Returns `200 OK` with `ok`
- `GET /api/stats` — Runtime stats JSON (`tracker_rps` counts announce/scrape only)
- `GET /api/trends` — 7-day trend history (10-min sampling)
- `GET /api/clients` — Top 15 clients with time-series history
- `GET /api/clients/list` — All connected client types snapshot
- `GET /api/top100` — Top torrents (`limit` param, max 500)
- `GET /api/blacklist?info_hash=<40-hex>` — Auth required; check status
- `GET /api/blacklist?offset=<n>&limit=<n>` — Auth required; paginated list (default 100, max 1000)
- `POST /api/blacklist` — Auth required; append 40-char hex `info_hash`
- `DELETE /api/blacklist?info_hash=<40-hex>` — Auth required; idempotent atomic removal
- `POST /mcp` — Auth required (mounted only when admin token is non-empty and `--no-mcp` is false). Tools: `scrape`, `blacklist_check`, `blacklist_add`, `blacklist_list`, `blacklist_remove`.
- `GET /` — Web dashboard (`dashboard` feature)

Admin HTTP endpoints and MCP share `BlacklistAdmin`, so validation, persistence, and audit logging (`<blacklist>.audit.jsonl`) stay identical.

## CI/CD Workflows (`.github/workflows/`)

- `ci.yml` — Linux + Windows: `cargo fmt --check`, strict `clippy` (`--lib --tests -- -D warnings`), non-blocking example clippy, `cargo test` (default and `--no-default-features`).
- `frontend.yml` — `npm run lint -- --max-warnings=0`, `typecheck`, `format:check`, `build`, and `cargo test index_returns_dashboard_html`.
- `audit.yml` — Daily + lockfile-change security scan: `cargo audit` and `npm audit --omit=dev --audit-level=high`.
- `release.yml` — On push to `main` touching `Cargo.toml`: creates a GitHub Release with Linux/Windows binaries if `version` changed.
- `sync-deploy.yml` — Personal deploy build (version bump or manual dispatch), sets `VITE_PERSONAL_CONTACT=true`, no GitHub Release.
- `shrink-bench.yml` — Runs `shrink_bench` on `src/core/swarm.rs` changes or manual dispatch.
- `memory-benchmark.yml` — Manual dispatch allocator comparison (`unified_bench`, system vs jemalloc).
- `opencode.yml` — Triggers opencode agent on `/oc` or `/opencode` issue/PR comments.
