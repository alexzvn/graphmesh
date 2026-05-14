# ADR-002: Rust Client over Go/Python

**Status**: Accepted
**Date**: 2025-01-14

## Context

The client needs to create and manage TUN devices, handle QUIC connections, and perform encryption — all at kernel level with zero tolerance for memory corruption.

## Decision

Build the client core in Rust, wrapped in a Tauri app for the GUI.

## Consequences

- **Pros**: Memory safety without GC, small binary (~5-10MB), mature crates (`tun`, `quinn`, `smoltcp`), excellent FFI for Tauri
- **Cons**: Slower iteration than Python, steeper learning curve for team
