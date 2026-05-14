# GraphMesh

A peer-to-peer mesh VPN service — like Tailscale/Hamachi, built with Rust + Bun.js.

## Architecture

```
┌─────────────────────────────────────┐
│           Tauri App (Client)        │
│  ┌─────────────┐   ┌─────────────┐ │
│  │  Vue 3 UI   │   │  Rust Core  │ │
│  │  (browser)  │   │  (native)   │ │
│  └─────────────┘   └──────┬──────┘ │
│                           │ TUN     │
│                     quinn (QUIC)    │
└─────────────────────────────────────┘
              │
         QUIC / gRPC
              │
┌─────────────────────────────────────┐
│         Bun.js Server               │
│  ┌────────────────────────────────┐ │
│  │   Coordination Plane           │ │
│  │   - gRPC (node registration)   │ │
│  │   - WebSocket (live events)    │ │
│  │   - Topology exchange          │ │
│  └────────────────────────────────┘ │
│  ┌────────────────────────────────┐ │
│  │   DERP Relay (HTTP/3)          │ │
│  │   - QUIC tunnel fallback       │ │
│  │   - Bandwidth accounting       │ │
│  └────────────────────────────────┘ │
│  ┌────────────────────────────────┐ │
│  │   Control Plane                │ │
│  │   - REST API (auth, devices)   │ │
│  │   - ACL evaluation (tag-based) │ │
│  │   - IP allocation (100.64.0.0) │ │
│  └────────────────────────────────┘ │
│                                     │
│  ┌────────────┐ ┌────────────────┐ │
│  │ SQLite     │ │    Redis       │ │
│  │ (dev)      │ │ (state/cache)  │ │
│  └────────────┘ └────────────────┘ │
└─────────────────────────────────────┘
```

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| **Client GUI** | Tauri 2 + Vue 3 | Native OS integration, tiny binary |
| **Client Core** | Rust (TUN, QUIC, encryption) | Memory-safe, zero-cost, system access |
| **QUIC** | `quinn` crate | Production-ready, built-in NAT traversal |
| **Encryption** | Noise protocol (`noise-rs`) | Forward secrecy, mutual auth |
| **Virtual NIC** | `tun` crate + `smoltcp` | Pure Rust TCP/IP stack |
| **Server** | Bun.js | Native HTTP/3, fast async I/O, native TS |
| **Server gRPC** | `@grpc/grpc-js` | Coordination between client and server |
| **Server Relay** | Bun native HTTP/3 | DERP fallback when P2P fails |
| **Database** | Drizzle ORM + SQLite (dev) / PostgreSQL (prod) | Single schema, zero-config dev |
| **Cache** | Redis | Online/offline status, rate limiting |
| **Auth** | OAuth2 (GitHub/Google) + JWT | Familiar login, device registration |

## Protocol

### Handshake (Noise Protocol)
```
Client → Server: ClientHello (public key, nonce)
Server → Client: ServerHello (public key, nonce, signed)
Client → Server: ClientFinished (encrypted ack)
Server → Client: ServerFinished (encrypted ack)
→ Shared secret established, mutual auth
```

### NAT Hole Punching
```
1. Both nodes register with coordination server
2. Server learns each node's public IP:port
3. Server tells each node about the other
4. Both send UDP packets → holes opened in NATs
5. If both succeed → direct P2P QUIC connection
6. If either fails → fall back to DERP relay
```

### Packet Flow
```
App → TUN device → Rust client → encrypt → QUIC → peer → decrypt → peer's TUN → OS
```

## Key Design Decisions

1. **Layer 3 (IP) over Layer 2 (Ethernet)** — Simpler, supports routing, scales better
2. **QUIC over raw UDP** — Multiplexing, 0-RTT, built-in NAT traversal
3. **Noise protocol over TLS** — Custom protocol, forward secrecy by design
4. **DERP as fallback, not primary** — P2P is default; relay is expensive
5. **Tag-based ACLs over IP-based** — Tags don't change, IPs do

## Project Structure

```
graphmesh/
├── client/                 # Tauri desktop app
│   ├── src/                # Vue 3 frontend
│   └── src-tauri/          # Rust backend + Tauri config
│       ├── src/
│       │   ├── lib.rs      # Tauri commands
│       │   └── main.rs     # Entry point
│       └── Cargo.toml
├── server/                 # Bun.js server
│   ├── src/
│   │   ├── coordination/   # gRPC node coordination
│   │   ├── relay/          # HTTP/3 DERP relay
│   │   ├── control/        # REST API, ACL, IPAM
│   │   └── auth/           # OAuth2 + JWT
│   ├── drizzle/            # Schema + migrations
│   └── package.json
└── docs/
    └── CONTEXT.md          # Domain context & architecture
```

## Getting Started

### Prerequisites
- Rust (latest stable)
- Bun.js (latest)
- Node.js 18+ (for Tauri tooling)
- Redis (optional, for cache)

### Client
```bash
cd client
bun install
bun tauri dev
```

### Server
```bash
cd server
bun install
bunx drizzle-kit push    # Initialize SQLite database
bun run src/index.ts     # Start server
```

## Development Phases

| Phase | Scope |
|---|---|
| **Phase 1** | P2P tunnel — TUN device, QUIC connection, manual peer addressing |
| **Phase 2** | Virtual network — IP allocation, smoltcp stack, packet routing |
| **Phase 3** | DERP relay — Fallback relay, encrypted relay traffic, server selection |
| **Phase 4** | ACL + management — Auth, tags, ACL engine, web dashboard |

## License

MIT
