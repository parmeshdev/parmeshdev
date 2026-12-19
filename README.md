# Hi, I'm Parmeshwar 👋

**Staff Software Engineer** — Frontend Architecture (`React` / `Next.js` / `TypeScript`) • Backend Systems (`Rust` / `Axum`) • `Solana` 

12+ years building production web applications and micro-frontend architectures, now building reliable backend services in Rust and full-stack payment infrastructure on Solana.

---

## About Me

- **Frontend Engineering:** Designing fast, maintainable React, Next.js, and TypeScript applications with a focus on micro-frontends, offline-first architectures, and browser-native APIs.
- **Rust Backend Systems:** Building production-style services with Axum, Tokio, SQLx, and PostgreSQL—focused on explicit error handling, transactional integrity, concurrency safety, and observability.
- **Solana Development:** Working across the full Solana payment lifecycle—pairing on-chain Anchor programs with finality-aware off-chain Rust indexers and settlement bridges.
- **Building in Public:** Sharing practical notes on Rust ownership, lifetimes, Node.js runtime internals, and backend architecture on [LinkedIn](https://www.linkedin.com/in/parmeshwarmr).

---

## Focus & Architecture

```text
[ React / Next.js UI ] ──(HTTP / SSE)──> [ rust-ledger-engine (Axum + PostgreSQL) ]
                                                        ▲
                                                        │  idempotent transfers
[ Anchor Escrow Vault ] ──(Finalized)──> [ Settlement Bridge (Rust / Tokio) ]
```

---

## Tech Stack

- **Languages:** TypeScript • JavaScript • Rust • SQL
- **Frontend:** React • Next.js • Tailwind CSS • Micro-Frontends • Web Workers • Web Crypto API
- **Backend (Rust):** Axum • Tokio • SQLx • Serde • Tower / `tower-http` • Tracing
- **Solana:** Anchor • SPL / Token-2022 • LiteSVM • On-Chain Programs & Off-Chain Indexing
- **Data & Tooling:** PostgreSQL • SQLite • Docker • Server-Sent Events (SSE) • GitHub Actions

---

## Featured Projects

### 🔹 [`rust-ledger-engine`](https://github.com/parmeshdev/rust-ledger-engine) *(In Progress)*
Double-entry ledger, idempotent transfer API, and transactional outbox webhook engine built with **Rust, Axum, Tokio, and PostgreSQL (`sqlx`)**.
- Append-only debit/credit accounting with exact integer minor-unit math (`BIGINT`)
- Deadlock-free concurrent transfers using sorted-ID `SELECT ... FOR UPDATE` row locking
- `Idempotency-Key` enforcement to prevent duplicate charges on retries
- Background outbox worker delivering HMAC-signed webhooks with backoff retries and DLQ replay
- Live event streaming via Server-Sent Events (SSE)

### 🔹 [`solana-settlement-engine`](https://github.com/parmeshdev/solana-settlement-engine) *(Up Next)*
End-to-end Solana payment settlement combining an **on-chain Anchor escrow vault** with a finality-aware **Rust/Axum off-chain bridge**.
- On-chain PDA escrow vault supporting deposits, releases, and refunds with `transfer_checked` and `emit_cpi!` events
- Finality-aware off-chain watcher forwarding verified settlements into `rust-ledger-engine` via idempotent transfers
- In-process Rust integration tests using LiteSVM

---

## Currently

- Building **Phase 1** of `rust-ledger-engine` (PostgreSQL schema, Axum routes, atomic transfers, and concurrency tests)
- Writing technical breakdowns on Rust and backend systems on [LinkedIn](https://www.linkedin.com/in/parmeshwarmr)
- Open to connecting with teams building across **Frontend, Rust backend, and Solana**

---

## 📫 Connect With Me

- **LinkedIn:** [linkedin.com/in/parmeshwarmr](https://www.linkedin.com/in/parmeshwarmr)
- **GitHub:** [github.com/parmeshdev](https://github.com/parmeshdev)
