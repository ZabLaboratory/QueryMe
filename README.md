# QueryMe

Shared query toolkit for the Zablab platform: a descriptor-based,
whitelist-validated way for services to expose read-only (and, where
explicitly allowed, write) database access — without raw SQL.

> **Status: active, paused since August 2026 — last verified 2026-12-08.**
> **Version: 0.2.3** (2026-08-15, #13 — bounded `LIMIT`).
> Last commit: 2026-08-16 (#15 — QueryMe arm of the QueryDescriptor
> contract test, ADR 013 T4).

## What it is

A Python library consumed by **every database-backed service** of the
platform:

- **ZabTruth, ZabRanking** — read/write.
- **ZabAuth, ZabCam, ZabCanvas, Orion, Blue** — read-only.

It provides:

- A **descriptor schema** (`FROM` / `WHERE` / `JOIN` / `SELECT` /
  `ORDER` / `LIMIT`) — callers describe what they want, never raw SQL.
- A **compiler** descriptor → SQLAlchemy `Select`.
- A **whitelist validator**: only declared tables and columns are
  queryable; secrets (e.g. `password_hash`, `meet_token`) are excluded
  from catalogues by design.
- **Bounded `LIMIT`**: an unbounded `SELECT` is refused (#13).

`src/queryme/` holds the library (6 files). The repository is public.

## What it is NOT

- Not a database, not an ORM, not a service: QueryMe is a library,
  imported by the services. It has no port, no HTTP surface, no
  database of its own.
- Not a permission system: scopes and roles are enforced by each
  service (and by ZabGate upstream); QueryMe only guarantees that a
  descriptor cannot express anything outside its whitelist.
- Not a finished specification: the invariants and the normative
  surface manifest are still open (see below).

## Place in the ecosystem

```text
Blue / Orion / ZabCanvas / ZabCam / ZabAuth / ZabTruth / ZabRanking
        │  (import queryme, expose _schema / _query)
        ▼
     QueryMe  ──▶  SQLAlchemy Select ──▶ PostgreSQL 16
```

Each service exposes a read-only `_schema` / `_query` surface built on
QueryMe descriptors, gated behind its own service-token scope (e.g.
`zabcam.query.read`).

## Known open issues

Five specification / governance issues, open since 2026-08-15 and
unresolved as of 2026-12-08. For a library that guards query access,
this is trust debt:

- **#9** — spec: core invariants I1–I9 and mechanical verifiers
  (not yet verified mechanically).
- **#12** — gate: traceability of the ten clearances (§3.10).
- **#11** — version trajectory: freeze of v0.2.2 and major bump.
- **#8** — spec: schema of the normative surface manifest.
- **#6** — `[anchor]` ADR 001 persistence lease.

## Documentation

- `ADR 001` (+ Amendment 1, merged 2026-08-15) — the governing ADR.
- `docs/` — contracts and ADR 013 (QueryDescriptor contract test).
- [`docs/`](docs/README.md) — index de toute la documentation (architecture, gouvernance, contrats, ADR).
- [`docs/governance/GOVERNANCE.md`](docs/governance/GOVERNANCE.md) — issues #9, #12, #11, #8, #6 (invariants I1–I9, clearances, trajectoire de version).
