# MarketPulse — High-Level System Architecture

**Status:** Proposed for review; no application implementation  
**Source of truth:** MarketPulse – AI-Powered B2B Sales & Marketing Intelligence Platform, PROJECT DOCUMENTATION (27 pages), particularly §§4–12 and 14.  
**Scope:** Mandatory educational MERN application, including its demonstration ERP website. Optional extensions are explicitly separated below.

## 1. System Overview

MarketPulse helps a fictional ERP software vendor identify and prioritize prospective business customers, manage contacts and leads, record website activity, calculate buying intent, target campaigns, and monitor sales performance. It serves four internal roles: Admin, Sales Manager, Sales Representative, and Marketing Manager. External visitors interact with a demonstration website, not the private CRM dashboard.

The proposed architecture is a **modular monolith**: one Node.js/Express backend, one MongoDB database, a React management application and a logically separate public demonstration website. REST APIs are the main interface; Socket.IO provides real-time notifications. Domain modules are logical boundaries in the same backend process, not independently deployed microservices.

The core intent engine is deterministic and rule-based, despite the project's AI-powered title. No LLM is necessary for the mandatory functionality (§6, Module 5; §12).

## 2. Architectural Goals

- Cover all eight mandatory modules, all four roles, and the public demonstration website.
- Separate presentation, HTTP transport, authorization, business rules and persistence.
- Enforce backend validation and resource-level permissions regardless of frontend controls.
- Preserve accurate, deduplicated activity records and scores; derive analytics from database records.
- Keep notifications durable and deliver live updates to authorized connected users.
- Support responsive pages, paginated lists, efficient queries and understandable failures.
- Keep development, deployment and interview explanation straightforward; leave optional AI features isolated from the core.

The SRS specifies qualitative performance, reliability, security and usability goals (§11), not traffic estimates, latency targets or availability SLAs. This design does not invent those commitments.

## 3. High-Level Architecture Diagram (Mermaid)

```mermaid
flowchart TB
    staff["Admin / Sales Manager / Sales Representative / Marketing Manager"]
    visitor["ERP website visitor"]
    subgraph client["Client / presentation layer"]
        ui["React management app<br/>Protected routes, forms, dashboards"]
        demo["Public ERP demo website<br/>Pages, brochure, enquiry, event tracker"]
    end
    staff --> ui
    visitor --> demo

    subgraph backend["Single Node.js + Express backend"]
        subgraph transport["Transport and access control"]
            api["Private REST API<br/>JWT, RBAC, scoped access"]
            authapi["Public auth endpoints<br/>Registration / login"]
            ingest["Public activity ingestion<br/>Validation, rate limits, demo identity"]
            socket["Socket.IO gateway<br/>Authenticated user rooms"]
            errors["Shared validation and error handling"]
        end
        subgraph business["Domain service layer"]
            auth["1. Authentication & users"]
            accounts["2. Companies / accounts"]
            leads["3. Contacts & leads"]
            activities["4. Website activities"]
            scoring["5. Intent scoring"]
            campaigns["6. Campaigns"]
            analytics["7. Analytics"]
            tasks["8a. Tasks"]
            notifications["8b. Notifications"]
            scheduler["In-process reminder check"]
        end
        persistence["Mongoose models, queries and transactions"]
    end

    ui -->|"HTTPS REST / JSON"| api
    ui -->|"Registration / login"| authapi
    demo -->|"HTTPS activity events / enquiries"| ingest
    ui <-->|"Authenticated Socket.IO"| socket
    api --- errors
    authapi --- errors
    ingest --- errors

    authapi --> auth
    api --> auth
    api --> accounts
    api --> leads
    api --> activities
    api --> campaigns
    api --> analytics
    api --> tasks
    api --> notifications
    accounts -->|"Assignment / account rules"| leads
    ingest --> activities
    activities -->|"Unique company activity"| scoring
    activities -->|"Optional enquiry lead"| leads
    scoring -->|"Score / classification update"| accounts
    scoring -->|"Crosses high-intent threshold"| notifications
    leads -->|"Assignment / status change"| notifications
    campaigns -->|"Target reached"| notifications
    tasks -->|"Follow-up reminder"| notifications
    scheduler --> tasks
    campaigns -->|"Audience selection"| accounts
    leads -->|"Schedule follow-up"| tasks
    notifications -->|"After durable commit"| socket

    auth --> persistence
    accounts --> persistence
    leads --> persistence
    activities --> persistence
    scoring --> persistence
    campaigns --> persistence
    analytics --> persistence
    tasks --> persistence
    notifications --> persistence
    persistence <-->|"MongoDB queries / writes"| db[("MongoDB<br/>9 core collections")]
```

Arrows show logical dependencies and data flow. REST reads and writes return responses to their originating clients. Authenticated notification history is retrieved through REST; Socket.IO only pushes live updates. All business modules share the same persistence layer. The in-process reminder check is a proposed implementation detail, not an independent service.

### Optional extension boundary (SRS §12)

```mermaid
flowchart LR
    UI["React management app"] --> API["Protected Express API"]
    API --> AI["Optional AI service module"]
    AI --> CORE["Authorized domain queries / aggregates"]
    CORE --> DB[("MongoDB")]
    AI -.->|"Minimal authorized context"| LLM["Optional external LLM provider"]
    CORE --> AI
```

This extension is not required for core deployment. It may later support account summaries, sales assistance, natural-language search and campaign text generation. Advanced scoring using recency, frequency, company size, interactions and conversion history can evolve the scoring module separately. No external provider, AI model or vector database is selected at this stage. AI-generated results must not override authorization or mutate records without an authorized, validated action.

## 4. System Components and Responsibilities

### 4.1 Presentation layer

| Component | Responsibilities |
| --- | --- |
| React management application | Login, Register, Dashboard, Companies, Company Details, Contacts, Leads, Campaigns, Campaign Details, Tasks, Notifications, User Management and Profile pages (§7). |
| Shared UI and API client | Reusable forms, tables, charts, navigation and layouts; React Router guards; loading/error/success states; responsive design; debounced search and server-side pagination; authenticated API and Socket.IO clients. |
| Demonstration ERP website | Homepage, product, pricing, about and contact pages; brochure download; enquiry form; capture specified activity types with a session identifier and simulated company or visitor association. |

The two client surfaces may be deployed as separate static sites or separate route groups in one frontend deployment. They remain logically distinct. Public visitors do not receive internal CRM privileges.

### 4.2 Backend boundaries and SRS traceability

| SRS module | Responsibility | Primary collections | API surface (SRS initial reference) |
| --- | --- | --- | --- |
| 1. Authentication and User Management | Registration, login/logout, bcrypt password hashing, JWT verification, user CRUD, role assignment, profile and password changes; admin settings responsibility | Users | /api/auth, /api/users |
| 2. Company and Account Management | CRUD/archive, account assignments, search by name, industry/location/size/status filters, sorting by intent/revenue, pagination and account details | Companies | /api/companies |
| 3. Contact and Lead Management | Contact CRUD/search; company/contact linkage; lead creation, representative assignment, notes, stage changes, conversion and follow-ups | Contacts, Leads | /api/contacts, /api/leads |
| 4. Website Activity and Visitor Tracking | Validate and record page visits, downloads, enquiries and repeated visits; resolve demo identity; timeline retrieval; optional enquiry lead creation | Activities | /api/activities |
| 5. Buying Intent Scoring | Calculate score from accepted activities, cap at 100, classify, deduplicate and return score breakdown | Activities, Companies | Internal service; results via company APIs |
| 6. Marketing Campaign Management | Campaign CRUD/archive, audience filters, selected accounts, lifecycle, engagement attribution and performance | Campaigns, CampaignAccounts; reads Companies, Contacts, Activities, Leads | /api/campaigns |
| 7. Analytics Dashboard | Scoped database aggregations for metrics and charts; refresh when source records change | Reads relevant collections | /api/analytics/dashboard |
| 8. Task Management and Notifications | Task CRUD/assignment, company or lead links, due dates, status, overdue views; notification generation, persistence, history and live delivery | Tasks, Notifications | /api/tasks, /api/notifications; Socket.IO |

Lead stages: New, Contacted, Qualified, Proposal, Negotiation, Converted, Lost. Campaign stages: Draft, Active, Completed. Task stages: Pending, In Progress, Completed, Overdue. Company statuses: Prospect, Customer, Inactive. These are SRS-defined values; validate them on the backend.

### 4.3 Logical backend layering (§9)

| Layer / SRS folder | Responsibility |
| --- | --- |
| routes/ | Map HTTP verbs and paths to middleware and controllers. |
| middleware/ | Authentication, role/resource authorization, request validation, centralized error handling and cross-cutting HTTP concerns. |
| controllers/ | Translate requests into service calls; return consistent HTTP status codes and safe JSON responses. |
| services/ | Domain rules, authorized queries, orchestration, transaction boundaries, scoring and notification generation. |
| models/ | Mongoose schemas, field validation, references, indexes and timestamps. |
| config/ | Database and environment configuration. |
| utils/ | Small reusable helpers; no core domain rules. |
| app.js | Express application composition, middleware and route registration. |
| server.js | HTTP server startup, MongoDB initialization, Socket.IO attachment, reminder lifecycle and graceful shutdown. |

Controllers must not reproduce business rules. Services invoke other domain services in-process, not by calling their own REST endpoints. Avoid cyclic service dependencies: the intent service computes score and delegates a score-only account update; the account service does not call scoring. Assignment and lead/task orchestration use narrow service operations.

### 4.4 Data layer (§8)

| Collection | Architectural responsibility and references |
| --- | --- |
| Users | Identity, password hash, role, profile; manager relationship and proposed token/session invalidation metadata. |
| Companies | Account information, status, intent score and representative assignment. |
| Contacts | Contact data and company reference. |
| Leads | Company/contact references, assigned representative, stage, notes, estimated value and optional campaign attribution. |
| Activities | Company or visitor association, event type, page, timestamp, session ID, metadata and proposed unique event ID. |
| Campaigns | Criteria, dates, status, creator and proposed measurable target. |
| CampaignAccounts | Association between campaign and selected company; compound unique campaign/company pair. |
| Tasks | Assigned user, company or lead reference, due date, status. |
| Notifications | Recipient, type, related record, timestamp, read state (proposed) and deduplication key. |

These are logical collection responsibilities, **not a final schema or ER diagram**. The SRS requires database/ER design before complete backend development; detailed types, indexes and cardinalities will be reviewed in that deliverable. Use ObjectId references, validate referenced records, enforce timestamps and avoid unnecessary duplication. Preserve useful historical links when archiving rather than orphaning related records.

### 4.5 Analytics coverage (§6, Module 7)

| Required metrics | Data origin |
| --- | --- |
| Total companies, contacts, leads | Companies, Contacts, Leads counts |
| High-intent accounts | Companies with score >= 70 |
| Active campaigns | Campaigns with Active status |
| Converted leads / conversion rate | Leads with Converted status; converted divided by total scoped leads |
| Revenue pipeline | Sum of estimated values of open scoped opportunities |

Required charts: leads by status, companies by industry, monthly lead generation, campaign performance, high-intent companies and representative performance. Use MongoDB aggregation pipelines with authorization filters applied before grouping. Chart values must never be hardcoded. For zero denominators, return a defined zero rate. The exact pipeline value semantics and date scope are assumptions for later validation.

Campaign analytics include targeted companies, targeted contacts, enquiries, converted leads and campaign conversion rate. Use recorded or simulated campaign attribution, not unrelated activity from a targeted company. No external email or advertising delivery is required.

## 5. Component Communication

| Interaction | Mechanism | Access / contract |
| --- | --- | --- |
| Management app to auth routes | HTTPS REST / JSON | Registration and login are public; registration cannot self-assign privileged roles. |
| Management app to private API | HTTPS REST / JSON | JWT and backend role plus resource checks on every protected request. |
| Demo website to activity intake | HTTPS POST /api/activities | Public, tightly validated event-only surface; no private read or arbitrary CRM write access. |
| Authorized staff to activity timeline | HTTPS GET /api/activities | Protected; restricted to authorized accounts. |
| Controller to domain services | In-process function calls | Validated inputs and authenticated actor or restricted ingestion context. |
| Services to data layer | Mongoose queries / transactions | Explicit field projection, scoped filters, references and schema validation. |
| Notifications to staff | Authenticated Socket.IO | Server-assigned user rooms; only after notification persistence; REST history on reconnect. |
| Reminder check to tasks | In-process scheduled scan | Queries approaching deadlines, persists deduplicated reminders. |

The SRS endpoint list is an initial reference (§9), not the final API specification. Additional routes for logout, password changes, edits/deletes, assignment, campaign details, settings and notification read state can be defined during API design. Return appropriate 2xx, 400, 401, 403, 404, 409, 429 and 500 statuses as applicable without leaking internals. Collection-specific failures use consistent error payloads.

## 6. Request and Data Flow

### 6.1 Login and protected request

```mermaid
sequenceDiagram
    actor U as Staff user
    participant R as React app
    participant A as Express auth / RBAC
    participant S as Domain service
    participant D as MongoDB
    U->>R: Submit login
    R->>A: POST /api/auth/login
    A->>D: Find user and password hash
    D-->>A: User record
    A->>A: bcrypt compare and issue JWT
    A-->>R: Token and safe profile
    R->>A: Protected request with JWT
    A->>A: Verify token and current role
    A->>S: Authorized request context
    S->>D: Resource-scoped query or update
    D-->>S: Result
    S-->>A: Safe result
    A-->>R: JSON / HTTP status
```

Invalid credentials produce a generic error; invalid or expired tokens return 401, and insufficient permissions return 403 or a consistent non-disclosing 404 for inaccessible records. Server-side checks are authoritative. Logout and password changes invalidate authentication as described in §8.

### 6.2 Website activity, scoring and notification

```mermaid
sequenceDiagram
    actor V as Demo visitor
    participant W as Demo website
    participant A as Activity intake / service
    participant I as Intent and notification services
    participant D as MongoDB
    participant N as Socket.IO
    actor U as Authorized staff
    V->>W: View page / download / submit enquiry
    W->>A: POST activity with stable event ID and session ID
    A->>A: Validate type and demo identity
    A->>D: Start transaction; insert unique event
    alt Duplicate event ID
        D-->>A: Duplicate detected
        A-->>W: Already accepted (no new points)
    else New event
        A->>I: Recompute score for associated company
        I->>D: Read activities; update score and classification
        opt Crosses from below 70 to at least 70
            I->>D: Persist recipient notification records
        end
        opt Enquiry and enabled lead creation
            A->>D: Create or link lead through lead service
        end
        A->>D: Commit transaction
        A-->>W: Event accepted
        I->>N: Emit committed notifications if any
        N-->>U: Live update for authorized recipient
    end
```

The SRS scoring rules are authoritative:

| Event | Points |
| --- | ---: |
| Homepage visit | 5 |
| Product page visit | 10 |
| Pricing page visit | 20 |
| Brochure download | 15 |
| Contact form submission | 30 |
| Repeated website visit | 10 |

Score = minimum of 100 and the sum of points from unique associated activities. Low: 0–39; Medium: 40–69; High: 70–100. Store the capped value on the company for listing/sorting; derive a breakdown from activity records and show the effect of the cap. The SRS example totals 80 (High). No decay, weighting model or external AI is introduced in the core.

A stable event ID is reused on retry; a unique index enforces deduplication. A new legitimate visit uses a new event ID. Repeated visits are explicit event types detected using the proposed visitor/session policy in §10. The backend does not trust client-supplied points or timestamps for scoring.

Activity insertion, optional lead creation, company score update and resulting persisted notifications form a transaction when applicable. Recompute from associated activities and serialize concurrent score updates via conflicting writes to the company document with bounded transaction retry; do not use an unprotected read-modify-write increment. Abort on failure and do not emit uncommitted notifications. Handle a duplicate event by checking the committed original; conflicting payloads with the same ID are rejected. Unassociated activities can be retained by visitor ID but do not alter a company score until association is resolved. Recompute on association.

### 6.3 Campaign and sales workflow

```mermaid
flowchart TD
    A["Marketing manager defines audience filters"] --> B["Campaign service queries eligible companies"]
    B --> C["Select and persist campaign accounts"]
    C --> D["Record or simulate attributed engagement"]
    D --> E["Link enquiries and converted leads"]
    E --> F["Aggregate campaign metrics"]
    F --> G{"Configured target reached?"}
    G -->|Yes, first transition| H["Persist and push notification"]
    G -->|No| I["Display current performance"]
    H --> I
    J["Sales manager assigns account / lead"] --> K["Persist assignment and notification"]
    K --> L["Representative updates lead stage / notes"]
    L --> M["Persist status-change notification and optional follow-up"]
    M --> N["Reminder check and overdue task views"]
    E --> O["Scoped analytics dashboard"]
    L --> O
    N --> O
```

The audience service filters by industry, location, minimum intent and company size. Selected companies are persisted separately from changing search results. Lead status transitions, assignment and follow-up operations are validated against role and resource scope. Dashboard requests aggregate current database state; mutation success and relevant notifications trigger refetches, with manual refresh as a fallback.

### 6.4 Notification lifecycle

Generate notifications for all five SRS triggers: high-intent company identified, new lead assigned, approaching task due date, lead status changed, and campaign target reached. Determine recipients from authorized assignments or applicable manager roles. Persist records before sending socket messages. Deduplicate by recipient plus business-event key, including reminder windows. Offline users retrieve previous notifications via REST; socket delivery is best effort, not the source of truth.

## 7. Technology Stack and Justification

| Technology | Purpose | Rationale |
| --- | --- | --- |
| React.js, JavaScript, HTML5, CSS3 | Frontend | Required MERN presentation technology and reusable component model. |
| React Router | Navigation | Mandatory routing and protected pages. |
| Tailwind CSS | Styling | Selected from SRS alternatives (Tailwind or Bootstrap); responsive layout with a small learning/maintenance footprint. |
| Fetch API | REST client | Selected from Axios or Fetch; built-in client avoids extra dependency. |
| Recharts | Dashboard charts | Selected from Recharts or Chart.js; integrates naturally with React. |
| Node.js + Express.js | Backend and REST | Required MERN stack; supports middleware and domain service layering. |
| JWT + bcrypt | Auth and password hashing | Explicit SRS requirements. |
| MongoDB + Mongoose | Persistence | Required document database and schema/reference/query layer; aggregation pipelines for analytics. |
| MongoDB Atlas or local replica set | Database deployment | SRS permits Atlas or local MongoDB; a transaction-capable replica set is proposed for consistent scoring and notifications. |
| Socket.IO | Real-time notifications | Required by Module 8; use the same HTTP server. |
| Git/GitHub, Postman | Version control and API testing | Required tooling; not runtime components. |

Multer is listed by the SRS only where applicable. The required brochure is a download, so file upload support is not necessary unless the later implementation introduces a justified upload requirement. No Redis, Kafka, Kubernetes, microservices, external email delivery, advertising integrations or LLM infrastructure are required for the core.

## 8. Security Considerations

### 8.1 Role and resource boundaries (§5)

| Role | Allowed responsibility / scope |
| --- | --- |
| Admin | Full application access, user creation/edit/delete, role assignment, system settings and global analytics. |
| Sales Manager | View company accounts; manage representatives and assignments; view team leads, conversions and sales analytics. |
| Sales Representative | Assigned companies and leads only; scoped activity timelines, status updates, notes, interactions and follow-up tasks. |
| Marketing Manager | Create/manage campaigns, define/select target companies, view campaign performance and marketing analytics; read only account/contact information necessary for targeting. |

Apply deny-by-default to undefined operations. Admin owns general account/user CRUD unless additional permissions are explicitly agreed. Manager access to lead/team records and representative membership is checked against the stored relationship, not a user-controlled query parameter. Enforce authorization on detail, mutation, list, aggregate, reference and socket subscription paths. Frontend route guards improve UX but are not security boundaries.

### 8.2 Controls

- Hash passwords with bcrypt and never return hashes or secrets. Validate credentials and profile updates.
- Issue short-lived signed JWTs; verify signature, expiry, user status and current authorization. Proposed simple logout policy: a per-user token version in Users, checked on private requests and socket authentication; logout/password change invalidates all of that user's existing tokens and disconnects their live sockets. Re-login is required; no refresh-token infrastructure is assumed.
- Public registration creates an unprivileged pending/inactive user until an admin enables and assigns a role. Never accept privileged roles from registration payloads. Bootstrap the first admin securely outside public registration.
- Use HTTPS; keep secrets in environment variables and out of version control, URLs, logs and responses. Use an approved origin policy for REST and Socket.IO; CORS is not an authentication mechanism.
- Proposed bearer-token handling: keep JWT in frontend memory; reload may require login. Avoid persistent browser token storage. If persistent cookies are later chosen, use secure HttpOnly cookie controls and CSRF protection.
- Validate request bodies, allowed field updates, query parameters, ObjectIds and referenced records. Reject unexpected properties and unsafe query operators; escape rendered user text; cap pagination and request sizes.
- Rate-limit login and public activity intake; allowlist event types and permitted pages, use server timestamps, validate simulated company association, and minimize visitor metadata. Treat activity and intent as educational signals, not verified identity or purchase predictions. No IP-based company identification.
- Authenticate socket handshakes, assign rooms server-side, reject unauthorized subscriptions, enforce token expiry and disconnect on invalidation or permission changes.
- Use centralized error handling and sanitized logging; avoid exposing personal contact data outside permitted roles. Use least-privilege database credentials.
- Archive where practical and apply reference checks for deletion. Keep security-relevant changes attributable to authenticated actors using timestamps and identifiers.

## 9. Scalability and Reliability

| Concern | Initial solution |
| --- | --- |
| Growing lists | Server-side pagination, bounded page size, debounced search, indexed filters and stable sorting. |
| Database performance | Index company name/filter/score fields based on query patterns, lead assignments/status, activity company/time and unique event ID, campaign-account pairs, task recipient/due date and notification recipient/time. Verify query plans before adding excessive indexes. |
| Analytics | Scoped MongoDB aggregation, selective projections, limit expensive requests and refetch only when relevant data changes. |
| Scoring correctness | Unique event key, transaction with bounded conflict retries, capped score, recomputation from stored activities; no duplicate points. |
| Notification durability | Persist before socket push; recover history on reconnect; deduplicated business-event keys; best-effort live delivery. |
| Task reminders | Small periodic check in the single backend process; overdue status derived from due date and completion; dedupe reminders and scan eligible outstanding tasks after restart. |
| Failure handling | Centralized HTTP errors, database startup validation, bounded timeouts/retries for transient failures, graceful shutdown and clear frontend loading/error states. |
| Recovery | Database backup and restoration procedure appropriate to deployment; no claim of tested disaster recovery or availability SLA. |
| Growth path | Scale static frontend independently; optimize queries and measure load before increasing backend instances. Multi-instance deployment would require coordinated reminders and a Socket.IO adapter; neither is required initially. |

A single backend instance is a deliberate starting point. If it is down, APIs and live notifications are unavailable; persistent records remain in MongoDB subject to database durability. The reminder check is not a guaranteed distributed job queue. No unsubstantiated throughput or uptime guarantee is made.

### Architecture validation and planned testing

| SRS requirement group | Design coverage | Planned acceptance checks (not executed) |
| --- | --- | --- |
| Authentication / roles | §§4, 6.1, 8 | Valid/invalid registration/login, password change, logout, unauthorized API access, cross-role and cross-assignment access. |
| Account / contact / lead management | §§4, 5, 6.3 | CRUD, filters, pagination, valid references, lead assignment/stages, archive integrity. |
| Tracking / scoring | §§3, 6.2, 9 | All six events, SRS example = 80, boundaries 39/40/69/70/100, retries and duplicate/concurrent events, unknown visitor, timeline. |
| Campaigns | §§4.2, 4.5, 6.3 | Audience filters, membership, lifecycle, attributed enquiries/conversions, zero denominator, target notification. |
| Analytics | §§4.5, 6.3 | Eight metrics, six charts, role-scoped aggregations, refresh after mutations. |
| Tasks / notifications | §§4, 6.4, 9 | Assignment, completion, overdue and reminder checks; all five triggers; authenticated sockets; history after reconnect. |
| UI and NFRs | §§2, 4.1, 8, 9 | Responsive screens, loading/error states, server pagination, meaningful validation, no secret leakage, failed API recovery. |

Use Postman for API verification and frontend checks for success/failure cases (§14). This is design validation against the SRS, not a claim that any application code or tests exist. Detailed ER diagram and API contracts are separate subsequent deliverables (§§8–9, 15).

## 10. Architectural Assumptions and Trade-offs

The following are proposed decisions where the SRS gives alternatives, does not define behavior, or leaves implementation open. Review them before implementation.

| ID | Decision / assumption | Rationale and trade-off |
| --- | --- | --- |
| A1 | Modular monolith, one backend instance, one database; React management app and public demo site are logical surfaces. | Simpler to build, debug and present; less independent scaling/isolation than distributed services. Deployment provider is undecided. |
| A2 | One internal ERP-selling organization; Companies represent prospective/customer accounts, not separate application tenants. | SRS describes one vendor and four internal roles; multi-tenant SaaS isolation is not specified. |
| A3 | Admin-controlled registration activation and role assignment; manager-to-representative relationship and account/lead assignments modeled with references. | Prevents privilege escalation and enables team-scoped access. Exact CRUD permissions, approval flow and system settings fields/persistence require review; no extra Settings collection is assumed yet. |
| A4 | In-memory bearer JWT and per-user version invalidation, including all-session logout. | Straightforward immediate invalidation, but page reload may require login and logout affects all sessions. |
| A5 | Simulated company identity or explicit demo form selection; anonymous activity may remain visitor-associated. Repeated visit = one extra repeat event when the same demo visitor returns in a new session; retry keeps the same event ID. | Covers SRS educational scope without IP enrichment. Session lifetime, association policy and repeated-visit definition need confirmation. |
| A6 | Stable unique event IDs, capped cumulative score with no decay, score stored on Companies; transactional scoring and notification writes on a replica set. | Fast sorted lists and consistent retry behavior; replica-set setup is more involved than standalone MongoDB. Score source remains Activities; no ML needed. |
| A7 | Create high-intent notification only when crossing into High; campaign target notification only on first crossing; approaching due date initially means within 24 hours, checked every five minutes. | Limits spam and avoids a separate scheduler service. Reminder window/cadence, recipients and timezone are proposed, not SRS-defined. Use UTC timestamps and display local time. |
| A8 | Campaign audience selection is a persisted snapshot; explicit campaign attribution on recorded/simulated enquiries and leads. Campaign target uses a configurable converted-lead count; conversion rate = attributed converted leads / targeted companies, counting distinct converted companies for that numerator and returning zero on empty audience. | Enables meaningful campaign analytics without delivery integrations. Target metric, attribution policy and conversion definition are not specified and need business approval. Report raw converted-lead count separately. |
| A9 | Leads include estimated opportunity value; revenue pipeline sums values for non-Converted/non-Lost leads. Use a single agreed demo currency, with currency chosen before implementation. | Required dashboard metric otherwise lacks a source field. Valuation and currency are unspecified. |
| A10 | Prefer archive for companies/campaigns with historical references; validate contact/lead links before destructive deletes. | Preserves timelines and analytics; archive visibility and deletion policy need review. |
| A11 | Tailwind, Fetch and Recharts selected from SRS alternatives; no upload or external campaign delivery in the core. | Keeps dependencies minimal; alternatives remain possible if requirements justify them. |
| A12 | Synchronous domain orchestration, transactionally stored notifications and best-effort socket push. | Avoids queues and brokers. A missed live push is recoverable through persisted history, not guaranteed instant delivery. |
| A13 | Optional LLM integration is a later service boundary, restricted to authorized data; no provider chosen. | Core remains functional and testable without AI cost, credentials or network dependency. |
| A14 | Qualitative NFRs only; establish numeric performance/load/retention targets after collecting requirements and measuring the implementation. | Avoids unjustified capacity and availability claims. |

**Explicit exclusions:** commercial-grade visitor identification, mandatory LLM/ML predictions, advertising/email delivery, distributed microservices, separate event brokers and unrequested application code. The mandatory SRS features remain in scope. The next design deliverable should resolve the open policy assumptions and define the database schema/ER diagram before complete backend development.
