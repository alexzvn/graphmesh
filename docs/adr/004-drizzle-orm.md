# ADR-004: Drizzle ORM over Prisma

**Status**: Accepted
**Date**: 2025-01-14

## Context

Need a database layer that supports SQLite for development and PostgreSQL for production, with minimal configuration and a clear migration path.

## Decision

Use Drizzle ORM with SQLite in development and PostgreSQL in production.

## Consequences

- **Pros**: SQLite zero-config dev, single schema works for both, SQL-like queries, lightweight runtime
- **Cons**: Less auto-generated client code than Prisma, smaller community
