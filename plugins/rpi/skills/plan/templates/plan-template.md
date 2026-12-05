---
title: "Implementation Plan — <Product name>"
slug: <slug>
phase: plan
status: draft            # draft | reviewed | approved | in-progress | done
version: 0.1
date: <YYYY-MM-DD>
inputs: [requirements.md, research.md]
next: /rpi:implement
---

# Implementation Plan — <Product name>

## 1. Overview
<3–5 sentences: what will be built, for whom, and the delivery approach (walking skeleton → vertical slices → hardening).>

### 1.1 Scope of this plan
- **Covers:** <MVP / release name, list of Must + selected Should IDs>
- **Does not cover:** <Won't items, deferred Should/Could>

### 1.2 Decisions confirmed with the user
| # | Decision | Date |
|---|---|---|

## 2. Architecture
### 2.1 Context diagram
```mermaid
flowchart LR
  User([User]) --> Web[Web app]
  Web --> API[ASP.NET Core API]
  API --> DB[(PostgreSQL)]
  API --> Ext[External service]
```

### 2.2 Solution structure
```
src/
  <Product>.Api/            # ASP.NET Core host, endpoints, DI, config
  <Product>.Application/    # use cases, validators, DTOs
  <Product>.Domain/         # entities, value objects, domain rules
  <Product>.Infrastructure/ # EF Core, external clients, email, storage
  <product>-web/            # frontend (if any)
tests/
  <Product>.UnitTests/
  <Product>.IntegrationTests/
```
<adjust to the chosen architecture; explain layer responsibilities and dependency direction>

### 2.3 Architecture decision records
#### ADR-001 — <title>
- **Context:** …
- **Decision:** …
- **Consequences:** + … / − …
- **Alternatives considered:** …

### 2.4 Cross-cutting concerns
| Concern | Approach | Phase introduced |
|---|---|---|
| Authentication / authorisation | | |
| Validation & error handling (ProblemDetails) | | |
| Logging / tracing / metrics | | |
| Configuration & secrets | | |
| Localisation / time zones / currency | | |
| Caching | | |
| Background jobs | | |

## 3. Data model
```mermaid
erDiagram
  ENTITY_A ||--o{ ENTITY_B : has
```
| Entity | Key fields | Constraints / indexes | Notes |
|---|---|---|---|

Migration strategy: <EF Core migrations, naming, seed data>

## 4. API contracts
| Method | Route | Auth | Request | Response | Errors | Covers |
|---|---|---|---|---|---|---|
| POST | /api/v1/… | role | `{ … }` | 201 `{ … }` | 400, 409 | FR-001 |

## 5. Test strategy
| Level | Tooling | What is covered | Run command |
|---|---|---|---|
| Unit | xUnit | domain rules, validators | `dotnet test tests/<Product>.UnitTests` |
| Integration | xUnit + WebApplicationFactory + Testcontainers | endpoints + DB | `dotnet test tests/<Product>.IntegrationTests` |
| E2E | Playwright (if UI) | critical user journeys | `npx playwright test` |
| NFR | k6 / NBomber, axe, ZAP baseline | NFR-xxx | |

## 6. Phases

> Rules: each phase leaves the solution building and all tests green. Do not start phase N+1 until phase N's manual
> verification is confirmed by a human.

### Phase 0 — Walking skeleton
**Goal:** <empty but deployable solution with CI, health check, test harness, conventions>
**Covers:** NFR-007, …   **Depends on:** —   **Size:** S

#### Changes
- [ ] Create solution and projects per §2.2 (`dotnet new …`)
- [ ] Add `Directory.Build.props` (nullable, warnings as errors, analyzers)
- [ ] `GET /health` endpoint
- [ ] CI pipeline: restore, build, test
- [ ] …

#### Tests
- [ ] Integration test: `/health` returns 200

#### Success criteria
**Automated**
- [ ] `dotnet build` succeeds with 0 warnings
- [ ] `dotnet test` passes
**Manual**
- [ ] Run the API locally and open `/health` in a browser

#### Risks / rollback
- …

---

### Phase 1 — <vertical slice name>
**Goal:** …
**Covers:** FR-001, FR-002, US-001   **Depends on:** Phase 0   **Size:** M

#### Changes
**Domain** (`src/<Product>.Domain/…`)
- [ ] New: `…`
**Application**
- [ ] …
**Infrastructure**
- [ ] Migration `AddXxx`
**API**
- [ ] Endpoint `POST /api/v1/…`
**Frontend**
- [ ] …

#### Tests
- [ ] Unit: <rule> (US-001 scenario "…")
- [ ] Integration: <endpoint happy path + error>

#### Success criteria
**Automated**
- [ ] `dotnet test` passes
- [ ] …
**Manual**
- [ ] <observable behaviour a human checks>

#### Risks / rollback
- …

<repeat per phase>

---

### Phase N — Hardening & release
- [ ] NFR verification (performance, security baseline, accessibility)
- [ ] Observability dashboards / alerts
- [ ] Deployment pipeline and environment config
- [ ] Runbook / README

## 7. Traceability
| Requirement | Phase | Tests | Status |
|---|---|---|---|
| FR-001 | 1 | Unit X, Integration Y | ☐ |

## 8. Risks and mitigations
| ID | Risk | Phase | Mitigation / spike |
|---|---|---|---|

## 9. Open questions
| ID | Question | Needed by phase | Owner |
|---|---|---|---|

## 10. Implementation log
<filled in by /rpi:implement: date, phase, summary, deviations from plan and why>
