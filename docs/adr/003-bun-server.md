# ADR-003: Bun.js Server over Node.js

**Status**: Accepted
**Date**: 2025-01-14

## Context

The server needs native HTTP/3 support for the DERP relay, fast async I/O for thousands of concurrent connections, and low memory footprint for cost-effective deployment.

## Decision

Use Bun.js for the server runtime.

## Consequences

- **Pros**: Native HTTP/3 server, native TypeScript, fast startup (~5ms), low memory (~10-15MB), single binary deployment
- **Cons**: Newer ecosystem, fewer battle-tested edge cases than Node.js
