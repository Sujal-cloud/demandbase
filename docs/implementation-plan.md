# MarketPulse — Implementation Plan

**Status:** Proposed plan for faculty review; implementation not started.
**Architecture:** MERN modular monolith, MVC + service layer, private React management application and public ERP demo website.
**References:** [HLD](../architecture.md), [MVC structure](mvc-structure.md), [use cases and permissions](use-cases.md), original 27-page MarketPulse project documentation (§§13–16).
**Methodology:** Incremental delivery with requirement traceability, module-wise API verification, integration testing, and reviewed GitHub pull requests.

## 1. Planning gates

The SRS draft, HLD, MVC organization and use case design provide the current baseline. Before implementing the core backend, finalize the nine collection schemas and ER diagram, role/resource permissions, API contracts and relevant low-level workflows. Record agreed decisions for visitor identity, registration, campaign attribution, scoring consistency and reminders. Resolve remaining ambiguities before their affected module begins. No feature is considered implemented solely because its design document exists.

## 2. Phased implementation

| Phase | Tasks | Dependencies | Deliverable and acceptance criteria |
| --- | --- | --- | --- |
| P01 — Detailed design | ER diagram, field constraints, indexes, API contracts, service flows, UI wireframes and test cases | Existing SRS/HLD/MVC/use cases | Reviewed design with all eight mandatory modules mapped to requirements |
| P02 — Foundation | Initialize React clients and Express backend; configure MongoDB, environment examples, error handling, validation, routing and test setup | P01 | Applications start; health check and database connection work; no secrets committed |
| P03 — Authentication (FR-01) | User model, registration/activation, bcrypt, login/logout, JWT verification, RBAC, profile/password changes and admin user/settings management | P02 | Valid login works; invalid credentials, privilege escalation and unauthorized requests rejected |
| P04 — Accounts and contacts (FR-02/03) | Company/contact schemas, CRUD/archive, assignment, search/filter/sort/pagination and detail UI | P03 | Persistent records, valid references, resource-scoped access and functional listings |
| P05 — Leads (FR-03) | Lead schema, representative assignment, status transitions, notes, estimated deal value and pipeline UI | P04 | Assigned representatives manage permitted leads; invalid references and unauthorized changes rejected |
| P06 — ERP website and tracking (FR-04) | Public homepage/product/pricing/about/contact pages, brochure, enquiry, simulated identity, session/event IDs and ingestion API | P02, P04; P05 for optional enquiry lead creation | Six required activity types stored; company timeline visible; invalid events rejected |
| P07 — Intent scoring (FR-05) | Rule-based service, unique event ID, transactional activity/score updates, score breakdown and threshold classification | P06, P04 | Original example = 80; cap 100; boundaries 39/40/69/70; duplicate and concurrent events do not corrupt scores |
| P08 — Campaigns (FR-06) | Audience filters, persisted campaign membership, lifecycle, attributed enquiries/conversions and target tracking | P04, P05, P07 | Correct audience selection; attribution excludes unrelated activity; zero denominator handled |
| P09 — Tasks and notifications (FR-08) | Task assignment/status/due dates, reminder scheduler, persistent notification records, authenticated Socket.IO and history UI | P03, P05, P07, P08 | All five notification triggers covered; offline history, deduplication, overdue tasks and recipient isolation verified |
| P10 — Analytics (FR-07) | Role-scoped MongoDB aggregations, eight metrics, six required charts, dashboard UI and refetch after changes | P04–P09 | Charts reflect database data, not hardcoded values; scope and empty datasets verified |
| P11 — Optional AI | Authorized account summary or sales assistant, then other optional extensions if feasible | Stable mandatory functionality | AI output grounded in authorized data; core works without LLM credentials |
| P12 — System verification and deployment | Integration/security/E2E tests, defect fixes, deployment, README, API docs, Postman collection and sample configuration | P02–P10; P11 only if included | Working deployed application; recorded test results and known limitations; secrets kept private |
| P13 — Presentation | Seed fictional data, rehearse end-to-end scenario, explain HLD/ER/API/LLD, prepare slides and demo video | P12 | Candidate can demonstrate and explain major architectural choices and test evidence |

P09 spans multiple earlier modules: define the notification service contract during P01/P02, implement durable event-specific notification hooks alongside their originating modules, and complete reminders, Socket.IO and UI in P09. This avoids deferring consistency-critical writes in P07. Follow-up task contracts likewise precede lead integration. The analytics UI shell may be developed earlier, but real metrics require source records.

## 3. Dependency diagram

```mermaid
flowchart TD
    D[Detailed design] --> F[MERN foundation]
    F --> A[Authentication and RBAC]
    A --> C[Companies and contacts]
    C --> L[Leads]
    C --> W[ERP website and activity tracking]
    W --> I[Intent scoring]
    I --> M[Campaigns]
    L --> M
    L --> T[Tasks and notifications]
    I --> T
    M --> T
    M --> N[Analytics]
    T --> N
    N --> Q[System verification]
    N -.-> AI[Optional AI]
    AI -.-> Q
    Q --> DEP[Deployment]
    DEP --> P[Presentation and demo]
```

Independent work can overlap once prerequisites and interface contracts are defined. Testing accompanies every phase.

## 4. Proposed target schedule

This is an aggressive planning target for the upcoming interview, not a guaranteed estimate. Reassess scope and actual progress daily. Preserve correctness and mandatory requirements; defer optional AI and UI polish before cutting core features.

| Date (2026) | Target | Checkpoint |
| --- | --- | --- |
| Dec 9 | Finalize database design, API contracts, essential LLD and implementation plan | Design ready for development |
| Dec 10 | MERN setup, authentication, companies and contacts foundation | Secure account CRUD demonstrated |
| Dec 11 | Contacts, leads, ERP demo website and event ingestion | Sales and visitor flows demonstrated |
| Dec 12 | Intent scoring and transactional event notifications | Correct scores, duplicate handling and timeline verified |
| Dec 13 | Campaigns, tasks, real-time notifications and analytics | Integrated core workflows demonstrated |
| Dec 14 | Regression testing, deployment, documentation and presentation rehearsal | Demo-ready build or explicitly documented outstanding gaps |

Optional AI is stretch scope only. If integration or deployment slips, report the actual state rather than claim completion.

## 5. Module delivery workflow

1. Confirm requirements, schema and API contract.
2. Create a focused GitHub issue with acceptance criteria and a feature branch.
3. Implement models, validators, services, controllers, routes and relevant middleware.
4. Verify backend independently using automated tests and Postman.
5. Build React views with loading/error/empty states and integrate APIs.
6. Test role boundaries, edge cases and cross-module behavior.
7. Review diff, test evidence and documentation; open a pull request.
8. Merge after review and successful checks; update progress and rehearse explanation.

Suggested branches: feature/foundation, feature/auth-rbac, feature/accounts-contacts, feature/leads, feature/activity-tracking, feature/intent-scoring, feature/campaigns, feature/tasks-notifications, feature/analytics, feature/ai-assistant (optional), and chore/deployment. These are proposed names, not created branches.

Use ChatGPT for planning and reviews; Codex for bounded implementation tasks in a separate coding session; the developer validates results, understands the changes and authorizes merges. Do not assume automatic coordination or successful tests without evidence.

## 6. Verification plan

| Test category | Examples |
| --- | --- |
| Unit | Scoring weights, cap, classification, validators and date/metric helpers |
| API | Registration/login, CRUD, filtering, pagination, status codes, invalid ObjectIds |
| Integration | MongoDB transactions and concurrent event deduplication, lead/company references, campaign attribution |
| Security | JWT expiry/invalidation, RBAC, record-level scope, socket rooms, public ingestion abuse, secret leakage |
| End-to-end | Visitor activity → score → high-intent notification → follow-up → campaign/lead conversion → dashboard |
| UI | Responsive layouts, validation, loading, empty/error states and retry behavior |
| Deployment smoke | Environment configuration, HTTPS/CORS, database and live notifications |

Record expected/actual outcomes, pass/fail, defects and retest evidence. Postman collection and automated tests are deliverables, not existing evidence.

## 7. Definition of done

A module is complete when its mandatory requirements are implemented, data and permission constraints enforced, acceptance tests passed, frontend/backend integrated where applicable, no unresolved critical defects or exposed secrets remain, documentation is updated, and a reviewed PR is merged. The developer must be able to explain the request flow, schema, business rules and trade-offs.

## 8. Risks and mitigation

| Risk | Mitigation |
| --- | --- |
| Short preparation window | Prioritize mandatory vertical slices, defer optional AI, timebox polish |
| Incorrect or duplicate scoring | Stable event IDs, unique index, transaction-capable MongoDB, concurrency tests |
| Unauthorized data access | Deny by default, backend role/resource checks, negative tests |
| Campaign metrics ambiguity | Agree attribution and denominator before implementation |
| Missed notifications | Persist first, deduplicate, recover history on reconnect, reminder catch-up |
| AI-generated code defects | Small reviewed changes, automated tests and manual explanation |
| Hosting/configuration failure | Early deployment smoke test, environment examples, no committed secrets |

## 9. Final deliverables

Complete GitHub source, project documentation, database design, API documentation, Postman collection, sample environment configuration, deployed application, presentation and demo video. Include setup instructions and screenshots in the repository. These correspond to the original project documentation; none is claimed complete merely by this plan.

## 10. Current status

- SRS draft, HLD, MVC design and use cases/permissions prepared for review.
- Implementation plan prepared.
- Database design, API contracts, LLD and detailed test cases pending.
- Application implementation, test execution and deployment not started.

The schedule, branch names and module ordering are proposed engineering choices. The original project requirements remain the source of truth.
