# GraphMesh — Domain Context

## What We're Building

GraphMesh is a **peer-to-peer mesh VPN** that lets devices form secure virtual networks over the internet. Think of it as a modern alternative to Hamachi or Tailscale.

Devices join a "mesh" (called a **network** or **tailnet**), get virtual IP addresses, and can communicate directly via encrypted tunnels — or through relay servers when direct connections aren't possible.

## Core Concepts

### Mesh / Network
A group of devices that can communicate with each other. One mesh = one virtual LAN.

### Node
A device running the GraphMesh client. Each node has:
- A unique identity (Noise public key pair)
- A virtual IP address (from 100.64.0.0/10 range)
- Optional tags (e.g., `tag:database`, `tag:web`)
- Online/offline status

### TUN Device
A virtual network interface created by the client. The OS routes packets through it, the client intercepts them, encrypts them, and sends them over the mesh.

### DERP Relay
A fallback relay server. When two nodes can't establish a direct P2P connection (due to restrictive NATs/firewalls), traffic flows through the relay. Encrypted end-to-end.

### ACL (Access Control List)
Rules that define which nodes can talk to which other nodes, on which ports. Uses **tags** instead of IPs for flexibility.

## Domain Model

```
User
  └── owns → Device(s)
       └── belongs_to → Network(s)
            └── has → ACL Rules
            └── uses → Subnet (e.g., 100.64.1.0/24)
```

### Entities

| Entity | Key Fields |
|---|---|
| **User** | id, email, displayName, avatarUrl |
| **Device** | id, userId, name, key (Noise pubkey), os, version, ipAddress, tags, lastSeen |
| **Network** | id, name, subnet |
| **NetworkMember** | networkId, deviceId, joinedAt |
| **ACLRules** | networkId, srcTag, dstTag, dstPort, action |

### Tag-Based ACL Example

```typescript
// Allow any node tagged "web" to reach nodes tagged "db" on port 5432
{
  srcTag: "tag:web",
  dstTag: "tag:db",
  dstPort: "5432",
  action: "accept"
}
```

Tags are more stable than IPs. A device can change its IP but keep its tags.

## Protocol Layers

### Layer 1: Transport
- **Primary**: QUIC (UDP-based, multiplexed, 0-RTT)
- **Fallback**: HTTP/3 over QUIC (DERP relay)

### Layer 2: Security
- **Handshake**: Noise Protocol Framework (XX or XK pattern)
- **Encryption**: ChaCha20-Poly1305 (symmetric)
- **Key exchange**: Curve25519 (ECDH)

### Layer 3: Application
- **gRPC**: Node registration, topology exchange, heartbeat
- **REST**: User management, network management, device listing
- **WebSocket**: Live status updates, ACL changes

## NAT Traversal Strategy

```
          ┌──────────┐
          │  Node A  │
          │ 10.0.0.1 │
          └────┬─────┘
               │ NAT (restricted)
               │
    ┌──────────┼──────────┐
    │          │          │
    ▼          ▼          ▼
  Server     DERP      Server
(known      (relay)   (known
 address)            address)
    │          │          │
    └──────────┼──────────┘
               │
          ┌────┴─────┐
          │  Node B  │
          │ 10.0.0.2 │
          └──────────┘
```

1. **Direct P2P** (preferred): Hole punching via QUIC — both nodes send UDP to each other's known addresses
2. **DERP Relay** (fallback): Traffic encrypted end-to-end, routed through relay server

## Decision Log

### ADR-001: Layer 3 (IP) over Layer 2 (Ethernet)
**Decision**: Use Layer 3 (IP packets) instead of Layer 2 (Ethernet frames).
**Rationale**: Layer 3 is simpler, supports routing, scales better. Hamachi's Layer 2 approach doesn't scale past ~100 nodes on a single network. IP routing is well-understood and has mature tooling.

### ADR-002: Rust Client over Go/Python
**Decision**: Build the client core in Rust.
**Rationale**: TUN device access requires low-level system calls. Rust provides memory safety without GC pauses, small binary size (~5-10MB), and mature crates (`tun`, `quinn`, `smoltcp`). Critical for a network tool that runs at kernel level.

### ADR-003: Bun.js Server over Node.js
**Decision**: Use Bun.js for the server.
**Rationale**: Native HTTP/3 support is essential for the DERP relay. Bun's native HTTP/3 server eliminates the need for nginx/Caddy reverse proxy. Faster startup, lower memory, native TypeScript execution.

### ADR-004: Drizzle ORM over Prisma
**Decision**: Use Drizzle ORM for database access.
**Rationale**: SQLite support is first-class. Schema is code, not a separate DSL. Query builder is SQL-like and transparent. Easier to migrate from SQLite (dev) to PostgreSQL (prod) with the same schema and queries.

### ADR-005: Noise Protocol over TLS
**Decision**: Use Noise Protocol Framework for the tunnel handshake.
**Rationale**: TLS is designed for HTTP. Noise is designed for custom binary protocols. Provides forward secrecy by design, simpler handshake, and is the same protocol used by Signal, WireGuard, and Tailscale.

### ADR-006: Tag-Based ACLs over IP-Based
**Decision**: ACLs reference node tags, not IP addresses.
**Rationale**: IPs change (DHCP, reconnection), tags are stable. `src:tag:database → dst:tag:web → ports:5432` is cleaner and more maintainable than IP-based rules. Tags can also express intent ("this is a database server") beyond network topology.

## Development Priorities

1. **Correctness over performance** — A VPN that drops packets is worse than a slow one
2. **P2P over relay** — Every packet through the relay costs money; design to avoid it
3. **Security by default** — Encrypt everything, authenticate every connection
4. **Simple over clever** — The protocol should be implementable by another team in another language
