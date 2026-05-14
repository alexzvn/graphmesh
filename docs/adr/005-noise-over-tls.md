# ADR-005: Noise Protocol over TLS

**Status**: Accepted
**Date**: 2025-01-14

## Context

The tunnel needs a secure handshake and encrypted transport. Options include TLS 1.3, Noise Protocol Framework, or custom encryption.

## Decision

Use the Noise Protocol Framework (XX or XK pattern) with ChaCha20-Poly1305.

## Consequences

- **Pros**: Forward secrecy by design, simpler handshake than TLS, designed for binary protocols, same protocol as Signal/WireGuard/Tailscale
- **Cons**: Less tooling support than TLS, manual certificate management not needed (but key management is)
