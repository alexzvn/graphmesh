# ADR-001: Layer 3 (IP) over Layer 2 (Ethernet)

**Status**: Accepted
**Date**: 2025-01-14

## Context

A VPN overlay can operate at Layer 2 (Ethernet frames) or Layer 3 (IP packets). Hamachi uses Layer 2. Tailscale uses Layer 3.

## Decision

Use Layer 3 (IP packets) for the overlay network.

## Consequences

- **Pros**: Simpler protocol, supports routing, scales better, mature tooling, easier NAT traversal
- **Cons**: Doesn't support non-IP protocols (ARP, IPv6 NDP), slightly more complex IP allocation
