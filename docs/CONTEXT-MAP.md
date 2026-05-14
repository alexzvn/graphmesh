# Context Map

GraphMesh documentation is organized across multiple files. Use this map to navigate.

## Root

- **README.md** — Quick overview, architecture diagram, tech stack, getting started

## Domain

- **docs/CONTEXT.md** — Full domain context: concepts, protocol, NAT traversal, decision log

## Architecture Decisions

- **docs/adr/** — Architecture Decision Records (one per decision)
  - `001-layer3-over-layer2.md` — Layer 3 vs Layer 2
  - `002-rust-client.md` — Rust client vs alternatives
  - `003-bun-server.md` — Bun.js vs Node.js
  - `004-drizzle-orm.md` — Drizzle vs Prisma
  - `005-noise-over-tls.md` — Noise Protocol vs TLS

## Agents

- **docs/agents/domain.md** — Domain documentation guidelines
- **docs/agents/issue-tracker.md** — How issues are tracked
- **docs/agents/triage-labels.md** — Label vocabulary

## Project Structure

```
graphmesh/
├── README.md                    # Quick start + architecture overview
├── docs/
│   ├── CONTEXT-MAP.md           # This file
│   ├── CONTEXT.md               # Full domain context
│   ├── adr/                     # Architecture Decision Records
│   │   ├── 001-layer3-over-layer2.md
│   │   ├── 002-rust-client.md
│   │   ├── 003-bun-server.md
│   │   ├── 004-drizzle-orm.md
│   │   ├── 005-noise-over-tls.md
│   │   └── 006-tag-based-acls.md
│   └── agents/                  # Agent workflow docs
├── client/                      # Tauri + Vue 3 + Rust
└── server/                      # Bun.js server
```
