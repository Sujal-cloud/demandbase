# MarketPulse — MVC and Service Layer Design

**Status:** Proposed detailed design; no implementation.
**Baseline:** [High-level architecture](../architecture.md). The application remains a MERN modular monolith with logically separate management and public ERP interfaces.

## 1. Target repository structure

```text
demandbase/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── tests/
│   ├── utils/
│   ├── validators/
│   ├── app.js
│   ├── server.js
│   └── .env.example
├── frontend/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── layouts/
│       ├── hooks/
│       ├── context/
│       ├── services/
│       ├── routes/
│       └── utils/
├── demo-website/
│   └── src/
│       ├── pages/
│       ├── components/
│       └── tracking/
├── docs/
│   ├── mvc-structure.md
│   ├── use-cases.md
│   ├── database-design.md
│   ├── api-design.md
│   ├── lld.md
│   └── test-plan.md
├── architecture.md
├── README.md
└── .gitignore
```

This is a proposed target, not a claim that application files exist. Git does not track empty directories. The React applications handle the View; a backend views/ folder is unnecessary.

## 2. Backend responsibilities

| Layer | Responsibility |
| --- | --- |
| config | Environment and MongoDB connection configuration. |
| routes | Map HTTP methods and paths to middleware and controllers. |
| middleware | JWT verification, role checks, request handling and centralized errors. |
| validators | Reusable request schemas and field constraints; middleware invokes these validators. |
| controllers | Read validated input and actor context, invoke services, return HTTP responses. |
| services | Domain logic, resource-level access, cross-module orchestration and transaction boundaries. |
| models | Mongoose schemas, references, indexes and persistence operations. |
| utils | Small generic helpers, not domain rules. |
| tests | Unit, integration and authorization tests. |
| app.js | Compose Express middleware, routes and error handling; export application for testing. |
| server.js | Connect database, start HTTP and Socket.IO, manage reminder lifecycle and shutdown. |

## 3. Domain organization

Use consistent domain-based filenames inside each layer, for example company.routes.js, company.controller.js, company.service.js, company.model.js and company.validator.js. These are naming conventions, not created files.

| Domain | Proposed service responsibilities |
| --- | --- |
| Auth and users | Credentials, token lifecycle, role and user management |
| Companies | Account CRUD, assignment, search, filtering and score updates |
| Contacts and leads | Contact relationships, lead assignment, stages, notes and follow-ups |
| Activities | Event validation, identity association, deduplication and orchestration |
| Intent | Deterministic scoring from accepted activities |
| Campaigns | Audience selection, membership, attribution and performance |
| Analytics | Authorized MongoDB aggregates |
| Tasks | Follow-up scheduling and overdue/reminder rules |
| Notifications | Durable records, recipient selection and live delivery |

The nine core collections remain as specified in the HLD. Domain services need not have a one-to-one mapping to collections or HTTP controllers.

## 4. Request flow

```mermaid
flowchart TD
    V[React view] --> R[Express route]
    R --> M[Authentication, authorization, validation]
    M --> C[Controller]
    C --> S[Domain service]
    S --> D[Mongoose model]
    D --> DB[(MongoDB)]
    DB --> D
    D --> S
    S --> C
    C -->|JSON response| V
```

Example: GET /api/companies/:id authenticates the caller, validates the identifier, checks record-level access in the service, queries the model and returns a safe response. Frontend guards do not replace backend checks.

## 5. Core business flow: website activity

```mermaid
flowchart TD
    A[Public ERP website] --> B[Activity route and validation]
    B --> C[Activity controller]
    C --> D[Activity service]
    D --> E{Unique accepted event?}
    E -->|Duplicate| F[No additional points]
    E -->|New| G[Store activity and compute score in transaction]
    G --> H[Update company and persist eligible notifications]
    H --> I[Commit]
    I --> J[Emit authorized Socket.IO update]
```

Public ingestion is distinct from private CRM APIs. A stable event ID and unique index prevent duplicate processing. Scoring remains server-side and capped at 100. The HLD proposes transaction-capable MongoDB and bounded retries for concurrent writes. Socket notifications are emitted only after commit. Exact event identity and retry policies belong in subsequent detailed design.

## 6. Dependency and testing rules

- Routes call middleware and controllers; controllers call services; services use models and narrowly scoped domain services.
- Avoid cyclic service dependencies and internal HTTP calls between modules.
- Do not place business logic in React, controllers or generic helpers.
- Scope list, detail, mutation and analytics queries to authorized resources.
- Keep secrets outside version control; use environment examples without real credentials.
- Unit-test pure scoring and validation; integration-test persistence, duplicate events, access checks and API responses; test end-to-end flows separately.
- Frontend API services handle HTTP communication; React components handle rendering, interaction and UI states.

## 7. Interview rationale

MVC separates data, presentation and HTTP coordination. The additional service layer keeps complex rules (such as intent scoring, campaign selection and notification creation) out of controllers, supports reuse and enables focused tests. A modular monolith offers these boundaries without the deployment and operational overhead of microservices.

## 8. Next design deliverables

1. Actors, use case specifications and role/resource permission matrix.
2. Database collections, field constraints, relationships, indexes and ER diagram.
3. REST API contracts, error formats and low-level service workflows.
4. Test plan and implementation milestones.

No application initialization, dependencies, schemas or runtime code are introduced by this document.
