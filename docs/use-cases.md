# MarketPulse — Use Cases and Role Permissions

**Status:** Proposed detailed design for review, not implementation.
**Baseline:** Original MarketPulse project documentation, sections 5–7, and [high-level architecture](../architecture.md), [MVC design](mvc-structure.md). FR identifiers follow the project SRS draft. Optional AI is outside this core design.

## 1. Actors

| Actor | Goal |
| --- | --- |
| Admin | Manage users, roles, accounts, settings and global oversight. |
| Sales Manager | Manage representatives, assign accounts/leads and monitor sales performance. |
| Sales Representative | Work assigned accounts and leads, record interactions and manage follow-ups. |
| Marketing Manager | Select target accounts, create campaigns and monitor marketing performance. |
| Website Visitor | Browse the public ERP website, download a brochure and submit enquiries. |
| Internal reminder scheduler | Supporting automated component that checks deadlines; not an external human actor. |

All internal roles share authentication, profile and authorized notification access. Public visitors cannot access private CRM resources.

## 2. Use case overview

GitHub-renderable Mermaid representation of UML-style actor/use-case associations (not strict UML notation). Admin inherits all authorized internal business operations; arrows do not imply execution order.

```mermaid
flowchart LR
    A[Admin]
    M[Sales Manager]
    R[Sales Representative]
    K[Marketing Manager]
    V[Website Visitor]
    subgraph MP[MarketPulse system boundary]
        U1([UC-01 Authenticate])
        U2([UC-02 Manage users and roles])
        U3([UC-03 Manage accounts])
        U4([UC-04 Manage contacts])
        U5([UC-05 Manage leads])
        U6([UC-06 Record website activity])
        U7([UC-07 Calculate intent])
        U8([UC-08 Manage campaigns])
        U9([UC-09 View analytics])
        U10([UC-10 Manage tasks])
        U11([UC-11 Receive notifications])
        U12([UC-12 Profile and settings])
    end
    A --- U1 & U2 & U3 & U4 & U5 & U8 & U9 & U10 & U11 & U12
    M --- U1 & U2 & U3 & U4 & U5 & U9 & U10 & U11 & U12
    R --- U1 & U3 & U4 & U5 & U9 & U10 & U11 & U12
    K --- U1 & U3 & U4 & U8 & U9 & U11 & U12
    V --- U6
    U6 -.->|associated valid activity| U7
    U7 -.->|high intent transition| U11
    U5 -.->|assignment or status change| U11
    U8 -.->|target reached| U11
    U10 -.->|due reminder| U11
```

Associations represent participation, not unrestricted CRUD permission. Automated intent calculation is triggered by activity ingestion, not an arbitrary user operation.

## 3. Detailed use case specifications

### UC-01 — Authenticate (FR-01)
- Actors: All staff; prospective staff for registration.
- Preconditions: Login requires an active account. Registration does not require prior authentication.
- Main flow: Register with validated details; hash password; create pending unprivileged user. Admin activates and assigns a role. User logs in; backend verifies credentials and issues JWT. Protected requests validate token and current user authorization. Logout invalidates tokens using the proposed per-user version.
- Alternatives: Duplicate email, invalid input, inactive account, invalid credentials, expired token or forbidden access produce safe errors.
- Postconditions: Authorized user session or no access granted.
- Acceptance: Password never returned; privileged registration rejected; unauthorized requests fail; logout invalidates existing tokens.

### UC-02 — Manage users and roles (FR-01)
- Actors: Admin; Sales Manager for team management only.
- Preconditions: Authenticated with appropriate privileges.
- Main flow: Admin lists, creates, activates, edits or disables users and assigns roles. Manager views and manages permitted representative assignments within their team.
- Alternatives: Invalid role, duplicate email, cross-team action or deletion with dependent records is rejected or handled by deactivation policy.
- Postconditions: User and team relationships remain valid.
- Acceptance: Manager cannot elevate privileges; disabled user cannot access protected APIs. Exact manager CRUD rights and last-admin protection remain proposed policy.

### UC-03 — Manage company accounts (FR-02)
- Actors: Admin, Sales Manager, Sales Representative, Marketing Manager (scope varies).
- Preconditions: Authenticated; mutation requires explicit permission.
- Main flow: Admin creates/edits/archives companies. Authorized users search, filter by industry/location/size/status, sort by revenue/intent and paginate. Manager assigns accounts to eligible representatives. Detail view exposes authorized contacts, activities and score breakdown.
- Alternatives: Invalid data, missing record, forbidden assignment, or invalid pagination rejected. Archive preserves historical links.
- Postconditions: Company data and assignments updated; visible results scoped by role.
- Acceptance: Records appear in listing after creation; filtering and sorting use backend data; representative cannot access unassigned accounts.

### UC-04 — Manage contacts (FR-03)
- Actors: Admin; other roles read within permitted scope.
- Preconditions: Valid company reference and appropriate access.
- Main flow: Create contact with name, email, phone and designation; list/search company contacts; update or delete subject to reference integrity.
- Alternatives: Missing company, invalid contact fields, cross-account access or linked lead preventing deletion.
- Postconditions: Contact remains linked to the correct company.
- Acceptance: Cross-company contact references are rejected. Additional non-admin mutation rights are not assumed.

### UC-05 — Manage and assign leads (FR-03)
- Actors: Admin, Sales Manager, Sales Representative.
- Preconditions: Valid company/contact relationship; authorized actor and eligible assignee.
- Main flow: Create lead; assign representative; record notes/interactions; progress through New, Contacted, Qualified, Proposal, Negotiation, Converted or Lost; optionally schedule follow-up. Persist relevant assignment/status notifications.
- Alternatives: Invalid stage, mismatched company/contact, cross-team assignment or unauthorized update rejected. Exact stage transition restrictions and whether conversion automatically updates company status remain open.
- Postconditions: Lead stage, assignment and applicable notifications/tasks are stored consistently.
- Acceptance: Representative sees and updates only assigned leads; manager sees team leads; conversion reflected in analytics.

### UC-06 — Record website activity (FR-04)
- Actor: Website Visitor.
- Preconditions: Public demo website; valid event type, page, session and stable event ID.
- Main flow: Browse homepage/product/pricing/about/contact; download brochure or submit enquiry. Track the six specified scored events, including repeated visits. Backend validates identity association and stores accepted activity; associated activity triggers UC-07. Enquiry may optionally create a lead.
- Alternatives: Duplicate retry adds no points; conflicting duplicate payload rejected; invalid event rejected; unassociated visitor event retained without affecting a company score.
- Postconditions: Valid activity stored and visible on authorized company timeline when associated.
- Acceptance: All six event types recorded; no arbitrary private CRM access from ingestion endpoint. About/contact page visits themselves are not assigned extra points by the original scoring rules.

### UC-07 — Calculate buying intent (FR-05)
- Trigger: Accepted company-associated activity or later identity association.
- Preconditions: Valid association and deduplicated activity records.
- Main flow: Sum homepage 5, product 10, pricing 20, brochure 15, enquiry 30, repeated visit 10; cap at 100; classify Low 0–39, Medium 40–69, High 70–100; update company and persist high-intent notification on threshold crossing.
- Alternatives: Duplicate retry does not increase score; concurrent writes use transaction conflict retry; failure rolls back applicable writes; unknown visitor does not affect a company.
- Postconditions: Activity, stored score and eligible notification records consistent; live notification follows commit.
- Acceptance: Original example = 80; test thresholds, cap, duplicate and concurrent events, and score breakdown. No score decay in mandatory baseline.

### UC-08 — Manage marketing campaigns (FR-06)
- Actors: Marketing Manager, Admin.
- Preconditions: Authorized user; valid criteria and dates.
- Main flow: Create campaign; filter accounts by industry, location, minimum intent and company size; select and persist audience; manage Draft/Active/Completed state; record or simulate attributed engagement; view targeted companies/contacts, enquiries, converted leads and conversion rate; notify on target crossing.
- Alternatives: Invalid dates/criteria, empty audience, duplicate membership, invalid attribution or unauthorized mutation.
- Postconditions: Campaign, audience and attributable metrics are available.
- Acceptance: Audience filters match records; zero denominator returns zero; no unrelated engagement counted. Proposed conversion rate uses distinct targeted companies with attributed converted leads divided by targeted companies; raw converted lead count reported separately. Target metric and attribution policy require approval.

### UC-09 — View analytics (FR-07)
- Actors: All staff within permitted scope (representative own-scope analytics is proposed).
- Preconditions: Authenticated and authorized.
- Main flow: Request dashboard; apply authorization filters before MongoDB aggregation; return total companies, contacts, leads, high-intent accounts, active campaigns, converted leads, conversion rate and open revenue pipeline; render six required charts: lead status, industry, monthly leads, campaigns, high-intent companies and representative performance.
- Alternatives: No matching data returns zero/empty datasets; backend failure shows error and retry state.
- Postconditions: Current database-derived scoped metrics displayed.
- Acceptance: No hardcoded values; zero denominator defined; inaccessible records excluded; mutation/refetch reflects changes. Currency, date scope and pipeline semantics require review.

### UC-10 — Manage follow-up tasks (FR-08)
- Actors: Admin, Sales Representative, Sales Manager (proposed team scope).
- Preconditions: Authorized user, valid assignee and company/lead reference.
- Main flow: Create/assign task, set due date, update Pending/In Progress/Completed, view overdue tasks; scheduler checks approaching deadlines and triggers UC-11.
- Alternatives: Invalid reference/date, unauthorized assignee, completed task excluded from reminder/overdue checks.
- Postconditions: Task state persists; reminders deduplicated.
- Acceptance: Assigned user can manage permitted task; overdue derived from due date and non-completion. Proposed reminder window 24 hours, scan every five minutes, UTC storage.

### UC-11 — Generate and receive notifications (FR-08)
- Actors: Authorized staff; internal business services trigger events.
- Preconditions: Valid business event and eligible recipient.
- Main flow: Generate on high intent, new lead assignment, approaching task due date, lead status change or campaign target reached; persist notification with recipient/event deduplication key; emit Socket.IO after commit to authorized user room; retrieve history through REST; optionally mark read.
- Alternatives: Duplicate trigger suppressed; offline recipient retrieves history later; invalid socket token or unauthorized subscription rejected.
- Postconditions: Durable notification exists even if live delivery fails.
- Acceptance: All five triggers covered; no cross-user leakage; reconnect recovers history. Read state and exact recipient policy are proposed.

### UC-12 — Manage profile and settings (FR-01)
- Actors: All staff for own profile; Admin for system settings.
- Preconditions: Valid authenticated user.
- Main flow: Read/edit permitted profile fields; change password after credential verification; invalidate prior tokens; admin views/updates defined system settings.
- Alternatives: Invalid current password, duplicate email, forbidden role/status changes or non-admin settings access rejected.
- Postconditions: Safe profile/settings persisted; sensitive fields not exposed.
- Acceptance: Users cannot modify their own role; password hash protected; system settings admin-only. Exact settings fields/storage still open.

## 4. Proposed role/resource permissions

A = global access, T = team scope, O = assigned/own scope, G = targeting scope, R = read, W = permitted write, — = deny. Admin full internal access subject to validation and integrity. Permissions marked * are proposed rather than explicitly required. Deny by default.

| Operation | Admin | Sales Manager | Sales Representative | Marketing Manager |
| --- | --- | --- | --- | --- |
| User CRUD/role assignment | A RW | — | — | — |
| Representative team management | A RW | T RW* | — | — |
| Company listing/details | A R | A R | O R | G R |
| Company create/edit/archive | A W | — | — | — |
| Account assignment | A W | T W | — | — |
| Contact list/detail | A R | T R | O R | G R |
| Contact create/edit/delete | A W | — | — | — |
| Lead list/detail | A R | T R | O R | — |
| Lead creation | A W | T W* | O W* | — |
| Lead assignment | A W | T W | — | — |
| Lead status/notes | A W | T W* | O W | — |
| Activity timeline/score breakdown | A R | T R | O R | G R* |
| Campaign CRUD/audience | A RW | — | — | A RW |
| Analytics | A R | T sales R | O R* | Marketing R |
| Tasks | A RW | T RW* | O RW | — |
| Notifications/history | O RW | O RW | O RW | O RW |
| Own profile/password | O RW | O RW | O RW | O RW |
| System settings | A RW | — | — | — |

Marketing targeting access is a minimal projection of company/contact data needed for campaigns, not unrestricted sales records. Manager assignment must validate eligible representatives. Representative task assignment is self-only unless explicitly expanded. Notification history is recipient-scoped even for admin by default; administrative auditing is not assumed. No client can supply its own role or bypass resource checks.

## 5. Business walkthrough for interview

1. Admin activates staff, creates prospect accounts and contacts.
2. Sales Manager assigns accounts/leads to representatives.
3. Demo visitor selects a simulated company and performs tracked activities.
4. Backend records unique events, recalculates intent and alerts eligible staff when high intent is crossed.
5. Marketing Manager selects high-potential companies for a campaign.
6. Representative records lead progress and follow-ups.
7. Managers view scoped analytics from actual stored records.

## 6. Decisions to resolve before schema/API freeze

- Registration activation, first-admin bootstrap, last-admin protection and manager team mutation rights.
- Exact contact/lead creation and deletion rights; lead stage transitions and conversion-to-company status.
- Visitor session lifetime, identity association and repeated-visit semantics; public event abuse controls.
- Campaign attribution, target metric and distinct-company conversion denominator.
- Revenue currency, analytics date filters, archived record visibility.
- Task reminder recipients, task assignment rights, notification read state and admin settings fields.

These specifications are planning artifacts; no code or tests have been executed. Next: database design, field types, constraints, indexes and ER diagram, then API contracts and LLD.
