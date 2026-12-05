---
title: "Requirements Specification — <Product name>"
slug: <slug>
phase: research
status: draft            # draft | reviewed | approved
version: 0.1
date: <YYYY-MM-DD>
source: research.md
next: plan.md
---

# Requirements Specification — <Product name>

## 1. Introduction
### 1.1 Purpose
<what this document is for and who reads it>

### 1.2 Product vision
<one paragraph: For <target user> who <need>, <product> is a <category> that <key benefit>. Unlike <alternative>, it <differentiator>.>

### 1.3 Goals and success metrics
| ID | Goal | Metric | Target | Measured how |
|---|---|---|---|---|
| G-01 | | | | |

### 1.4 Definitions
See glossary in `research.md` §5.1. Additional terms:

## 2. Scope
### 2.1 In scope (this release)
### 2.2 MVP cut
<the smallest set of Must requirements that delivers the core value>
### 2.3 Out of scope / Won't (this release)
### 2.4 Future considerations

## 3. Users, roles and permissions
| Role | Description | Key permissions |
|---|---|---|

### 3.1 Permission matrix
| Capability | Anonymous | User | Admin | … |
|---|---|---|---|---|

## 4. Functional requirements

### 4.1 Feature: <name>
**Description:** <short>

| ID | Requirement (EARS style) | Priority | Source |
|---|---|---|---|
| FR-001 | When <trigger>, the system shall <response>. | Must | research §x / C2 / [ASSUMPTION] |

#### User stories
**US-001 — <title>** (Priority: Must; covers FR-001, FR-002)
As a <role>, I want <capability>, so that <benefit>.

Acceptance criteria:
```gherkin
Scenario: <happy path>
  Given <context>
  When <action>
  Then <observable outcome>

Scenario: <edge / error case>
  Given …
  When …
  Then …
```

<repeat 4.x per feature>

## 5. Business rules
| ID | Rule | Applies to | Source |
|---|---|---|---|
| BR-001 | | | |

## 6. Data requirements
### 6.1 Core entities (conceptual, not a schema)
| Entity | Description | Key attributes | Owner role | Retention |
|---|---|---|---|---|

### 6.2 Data quality, privacy and retention
<PII classification, consent, deletion/export rights, backups>

## 7. External interfaces and integrations
| ID | System | Direction | Purpose | Protocol / format | Criticality |
|---|---|---|---|---|---|
| INT-001 | | in/out | | REST/webhook/… | Must |

### 7.1 User interface requirements
<platforms, responsive breakpoints, languages/localisation, accessibility level>

## 8. Non-functional requirements
| ID | Category | Requirement | Target | Verification |
|---|---|---|---|---|
| NFR-001 | Performance | p95 API response time for <operation> | ≤ 300 ms at <N> concurrent users | load test |
| NFR-002 | Availability | Monthly uptime | ≥ 99.5 % | monitoring |
| NFR-003 | Security | Authentication | <OIDC / MFA for admins…> | pen-test checklist |
| NFR-004 | Privacy | GDPR data-subject requests | export/delete within 30 days | manual test |
| NFR-005 | Scalability | | | |
| NFR-006 | Accessibility | WCAG level | 2.2 AA | audit tool + manual |
| NFR-007 | Maintainability | Automated test coverage of domain logic | ≥ 80 % | CI report |
| NFR-008 | Observability | | | |
| NFR-009 | Localisation | | | |

## 9. Constraints
<technical (stack, hosting), budget, timeline, team, legal>

## 10. Assumptions and dependencies
| ID | Assumption / dependency | Impact if wrong |
|---|---|---|

## 11. Risks
<reference research.md §8; add requirement-specific risks>

## 12. Open questions
| ID | Question | Options | Owner | Blocking for plan? |
|---|---|---|---|---|

## 13. Traceability matrix
| Requirement | User story | Research finding / source | Goal |
|---|---|---|---|
| FR-001 | US-001 | research §5.2 | G-01 |

## 14. Review log
| Date | Reviewer | Result | Notes |
|---|---|---|---|
