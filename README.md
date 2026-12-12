# AC Platform

**The Rankine Operating Company monorepo.**

Eight web surfaces. One gateway. One hierarchy. One backbone.

> Rankine is the network and the contracting entity. Operating firms keep their local names and equity (AC Services DFW is Works No. 1). Structure and marks are generated from `packages/tokens`.

## Status

Live: the front door at https://acservice.systems (Cloudflare Pages project `ac-services-site`, built from this repo's `main`) and the gateway at https://api.acservice.systems (Worker `ac-gateway` running the gateway container, `infra/cloudflare/wrangler.jsonc`). Surface status is in the table below.

## TL;DR

| What | Status | Principal |
|------|--------|-----------|
| Shared shell (S0) | ✅ Built | All |
| Front door (S1) | ✅ Built | Everyone, before sign-in |
| Service Manager (S2) | ✅ Built | Office |
| Dispatch Console (S3) | ✅ Built | Dispatcher |
| HQ Ops Dashboard (S4) | ✅ Built | Leadership (read-only) |
| Technician Web Fallback (S5) | ✅ Built | Technician |
| Customer Portal (S6) | ✅ Built + Site Card | Customer |
| Vendor Portal (S7) | 🟡 Built, disabled (Phase 4) | Vendor |
| Subcontractor Portal (S8) | ✅ Built | Firm |

**Core idea:** Expensive failures are *erosions*, not bugs. Every structural invariant is enforced by a reviewed diff on a named file (or a database trigger/policy), not by convention.

## Architecture

```mermaid
flowchart TB
    subgraph Surfaces["Surfaces (S1–S8)"]
        S1["S1 Front door<br/>Everyone · One sign-in, routed"]
        S2["S2 Service Manager<br/>Office · Hierarchy, Contracts, Network"]
        S3["S3 Dispatch<br/>Board + offline queue"]
        S4["S4 HQ Dashboard<br/>36 metrics, 15-min rollup"]
        S5["S5 Tech Fallback<br/>Device login"]
        S6["S6 Customer Portal<br/>Sites, work, site card"]
        S7["S7 Vendor Portal<br/>Procurement (phase-gated)"]
        S8["S8 Subcontractor<br/>Crews, docs, settlements"]
    end

    S0["S0 Shared Shell<br/>Login · Context · Events · Refusals"]
    GW["Gateway<br/>Operation catalogue → routes + client<br/>Unit of work · RLS binding"]
    DB[("PostgreSQL 16<br/>Row-Level Security<br/>Triggers · Migrations")]

    Surfaces --> S0
    S0 --> GW
    GW --> DB

    classDef surface fill:#e8f4f8,stroke:#0066cc
    classDef core fill:#fff3e0,stroke:#e65100
    classDef data fill:#e8f5e9,stroke:#2e7d32
    class S1,S2,S3,S4,S5,S6,S7,S8 surface
    class S0,GW core
    class DB data
```

Last checked: 2026-12-09 against the surface folders in `apps/` and `services/gateway/src/` (`db/unit-of-work.ts`).

### Key flows

```mermaid
sequenceDiagram
    participant U as User / Surface
    participant S0 as S0 Shell
    participant GW as Gateway
    participant DB as Postgres (RLS)

    U->>S0: Login / action
    S0->>GW: Operation (from catalogue)
    GW->>GW: Unit of work<br/>(allowlist · role · tenancy · audit + outbox)
    GW->>DB: Scoped transaction
    DB-->>GW: Result or refusal (SQLSTATE → typed)
    GW-->>S0: Response / SSE event
    S0-->>U: Screen update
```

Last checked: 2026-12-09 against `services/gateway/src/db/unit-of-work.ts`, `http/routes.ts` (SSE) and `http/refusals.ts` (SQLSTATE → typed refusals).

## Surfaces at a glance

| ID | Name | Who | Key capability | Status |
|----|------|-----|----------------|--------|
| **S0** | Shared shell | All | Login, hierarchy context, event subscription, typed refusals | ✅ |
| **S1** | Front door | Everyone | One sign-in; the gateway routes each login to its surface (or a choice); zero-copy ceiling | ✅ |
| **S2** | Service Manager | Office | Hierarchy, agreements (OQ5), network (firms/crews/docs/rates), purchasing | ✅ |
| **S3** | Dispatch Console | Dispatcher | Board, dispatch, offline-first mutation queue | ✅ |
| **S4** | HQ Ops Dashboard | Leadership | 36 figures across service, revenue, network, growth (15-min rollup) | ✅ |
| **S5** | Technician Web Fallback | Technician | Device-shaped login, offline replay | ✅ |
| **S6** | Customer Portal | Customer | Sites, work, agreements, **site card** (units, contacts, imagery, ledger) | ✅ |
| **S7** | Vendor Portal | Vendor | Catalogue, POs, shipments, 3-way match, returns | 🟡 Phase 4 |
| **S8** | Subcontractor Portal | Firm | Roster, documents, work, settlements (ack/dispute) | ✅ |

## Current build state (as of 2026-11-02)

- **Foundation** (Steps 0–2): Frame, backbone, S0 shell — complete.
- **Surface runtime + S2** (Step 3): Hierarchy, contracts, network — complete.
- **Items 4–11**: S3/S5, S6 (+ site card), S8, S1, S4, S7 (disabled) — complete.
- **Rev A** (late Sept 2026): Field-ops reference layout across all surfaces.
- **Notes 28–34** (2026-11-01 to 11-02): production database replaced; importer, regions and shift controls; S1 becomes the front door (one sign-in, routed); a technician's job has four states; an S5 front-door shift ends when its tab closes; offline shift entry from the front door to S5; "Marketing" wording retired from the token package.
- Next: S7 enablement pending partners’ D9 call.

All flows are proven in real browsers against the real gateway. Build notes 22–27 are in `docs/build-notes/`, notes 28–34 in `docs/history/`.

## Quick start

```bash
# Zero-install checks (Node 22.18+)
node tools/ci/schema-guard.ts
npm run guard:test          # ~300 unit tests
npm run guard:all

# With a database
export DATABASE_URL=postgres://user:pass@host/db
node tools/ci/migrate.ts
node tools/ci/migrate.ts --assert

# Seed test logins (idempotent)
AC_TEST_LOGIN_PASSWORD=… npm run db:seed-test-logins

# Integration + browser drives
npm run test:integration
npm run drive:s2-c4
npm run drive:s6
# … see package.json for full list

# Build & run a surface
node tools/ci/build-surface.ts S2
npm run gateway                 # :8080
npm run worker                  # outbox, SLA, expiry
```

**Production posture:** set `AC_SITE=ac.example` for Secure cookies and correct CORS.

## Repository map

```
apps/
  s1-front-door/ … s8-*/   surfaces
services/
  gateway/          sole access path (src/auth, src/db, src/http, src/handlers)
  worker/           outbox, SLA, expiry
packages/
  contracts/        operation catalogue (source of truth)
  sdk/              generated client
  shell/            S0
  ui/               Preact + htm + signals
  domain/           pure logic (SLA, money, compliance, D14, …)
  schema/           tables + migrations
  tokens/           brand + design tokens
tools/
  ci/               guards, emitters, migrate, build-surface
  drive/            browser end-to-end drives (Chrome over CDP)
  ops/              production scripts, test-login seeding
external/           apps outside the workspace (Electron logins app)
test/               integration tests (see test/README.md)
infra/              Cloudflare deployment
docs/               BACKBONE_CONTRACT.md, OPEN_DECISIONS.md, … (index: docs/README.md)
  generated/        BRAND.md, SURFACES.md (emitted — do not edit)
  build-notes/      build records 22–27
  history/          build records 28–34
  specs/  plans/    dated design specs and implementation plans
  critiques/        design critiques of individual screens
```

## Governing principle

> The expensive failures in this system are not bugs — they are **erosions**: a nullable `region_id` added under deadline, a `force` flag on the compliance gate, a helpful import between two invoicing paths, one handler that queries the database directly. Each is individually reasonable. Each is individually invisible. Together they are the difference between Tier 3 being a routing change and Tier 3 being a rewrite.
>
> **Make each erosion cost a reviewed diff on a named file, instead of costing nothing.**

This is enforced by:
- Operation catalogue as single source of truth (routes + client generated from it)
- Unit-of-work allowlist
- Database RLS + triggers (the real security boundary)
- Schema guards and zero-install CI checks
- Accent gate and brand layer (state colors never collide with tenant brand)

## Brand

Generated from tokens. Two mechanisms worth knowing:

- **Accent gate** — tenant colors cannot sit within 30° of state inks.
- **Brand layer** — house red is fenced the same way; state-bearing surfaces render neutral by default.

## Docs

- [`docs/README.md`](docs/README.md) — index of everything in `docs/`
- `docs/BACKBONE_CONTRACT.md` — the interface every block codes against
- `06_Software_Architecture_Frame.md` — the frame (not in this repo)
- `docs/generated/BRAND.md` — generated brand guide
- `docs/build-notes/`, `docs/history/` — detailed build notes for each item
- `docs/CLOUDFLARE_PAGES.md` — Cloudflare deployment runbook; `infra/README.md` — infra layout
- [AGENTS.md](AGENTS.md), [CLAUDE.md](CLAUDE.md), [GROK.md](GROK.md), [PRODUCT.md](PRODUCT.md) — agent and product notes

---

*Built so that the difference between “Tier 3 is a routing change” and “Tier 3 is a rewrite” is visible in the diff.*
