# Requirements writing guide

Load this when writing or reviewing `requirements.md`.

## EARS patterns (Easy Approach to Requirements Syntax)

| Pattern | Template | Example |
|---|---|---|
| Ubiquitous | The system shall <response>. | The system shall store all timestamps in UTC. |
| Event-driven | When <trigger>, the system shall <response>. | When a booking is paid, the system shall email a confirmation to the guest within 2 minutes. |
| State-driven | While <state>, the system shall <response>. | While a retreat is full, the system shall show a waitlist button instead of "Book". |
| Unwanted behaviour | If <condition>, then the system shall <response>. | If the payment provider times out, then the system shall keep the seat reserved for 15 minutes and show a retry option. |
| Optional feature | Where <feature is enabled>, the system shall <response>. | Where multi-currency is enabled, the system shall display prices in the guest's selected currency. |
| Complex | Combine: While …, when …, the system shall … | |

One requirement = one "shall". Split sentences that contain "and" between two behaviours.

## Weak words → replace with something measurable

| Weak | Ask instead |
|---|---|
| fast, quick, responsive | how many ms, at what percentile, at what load? |
| user-friendly, intuitive, easy | task completed in ≤ N steps / ≤ N seconds by a first-time user |
| secure | which threat, which control (OIDC, MFA, encryption at rest with …)? |
| scalable | how many users / records / requests per second, by when? |
| robust, reliable | uptime %, RPO/RTO, retry policy |
| flexible, extensible | which specific future change must be cheap? |
| etc., and so on, such as | list every item, or define the rule |
| and/or | decide: and, or, or both as separate requirements |
| should, may, might (in requirement text) | use "shall"; priority goes in the MoSCoW column |
| support, handle, manage | the exact behaviour the user sees |
| as appropriate, if necessary | the condition, explicitly |

## MoSCoW
- **Must** — product is useless or illegal without it. MVP.
- **Should** — important, painful to leave out, but there is a workaround.
- **Could** — nice to have; first to be cut.
- **Won't (this release)** — explicitly agreed to be out; keep the list, it prevents scope creep.

Rule of thumb: Must ≤ 60 % of total effort.

## INVEST for user stories
Independent · Negotiable · Valuable · Estimable · Small (fits one plan phase) · Testable.

## Acceptance criteria checklist
- At least one happy path and one failure/edge scenario per story.
- Observable outcomes only (what the user or an API client sees), never internal implementation.
- Concrete data in examples (`Given a retreat with 12 of 12 seats booked`), not placeholders.

## NFR checklist (ISO/IEC 25010 inspired)
Performance · Availability/reliability · Security · Privacy · Scalability · Usability/accessibility ·
Compatibility (browsers, devices, OS) · Maintainability/testability · Portability/hosting · Observability ·
Localisation · Legal/compliance · Cost limits.
Each NFR needs: target number, condition, and verification method.

## Traceability
Every FR/NFR must point to at least one of: a research section, a clarification answer (C#), a goal (G-#),
or be tagged `[ASSUMPTION]`. Every Must requirement must be covered by at least one user story or acceptance test.
