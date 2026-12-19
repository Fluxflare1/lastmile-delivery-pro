# Last Mile Delivery Pro — Software Requirements Specification

**Document status:** Draft 0.1 — evidence-derived baseline for owner review  
**Prepared:** 19 December 2026  
**Repository:** `Fluxflare1/lastmile-delivery-pro`  
**Working branch:** `development`  
**Baseline commit:** `e8566eb81a827b7e6dbd056de810172245ebb203`

> This draft reconciles the repository's current code with its existing architecture document. It is not yet an approved final product specification. Requirements that cannot be established from the available repository evidence are explicitly marked **OWNER DECISION REQUIRED**. Acronyms are retained as written; no undocumented expansions are supplied.

---

## 1. Purpose and authority

This SRS defines the intended product scope, user-facing applications, backend capabilities, interfaces, quality requirements and acceptance approach for Last Mile Delivery Pro.

The existing `docs/REPO_STRUCTURE.md` describes a seven-UI product and a broader backend architecture. The current repository contains only one of those seven frontend applications and a partial set of backend services. Therefore:

1. The intended product architecture must not be limited to what happens to exist in the repository today.
2. Existing code is evidence of current implementation, not automatic proof of an approved requirement.
3. Proposed requirements remain subject to the owner's approval.
4. Missing or unclear behaviour must be recorded as an open decision rather than invented.
5. Implementation must follow the approved SRS and the project continuation record.

## 2. Product overview

The repository describes a multi-tenant delivery and courier services platform supporting LMDSP and DCSD operations. It includes an intended public marketing presence, customer-facing and business-facing interfaces, courier operations, internal administration and platform-level administration.

The current backend code provides partial foundations for identity, tenant management, order processing, pricing, tracking, payment, notifications, analytics and support. The architecture document additionally identifies DCSD, shared shipping, an API gateway, shared backend libraries and a central database foundation.

The product is expected to connect its seven UIs to a coordinated backend rather than operate as seven unrelated applications.

## 3. Goals

The following goals are supported by the architecture and code inventory and form the proposed product baseline:

- Provide distinct interfaces for public visitors, customers, business clients, couriers, LMDSP operations, DCSD internal operations and platform administration.
- Support tenant-aware accounts, users and operational data.
- Support order creation and management, pricing and negotiation.
- Support courier assignment, dispatch, workload visibility and delivery tracking.
- Support payment collection, transaction records, invoices and courier payouts.
- Support operational notifications through configurable delivery channels.
- Provide analytics, operational reporting and customer support workflows.
- Provide a maintainable service architecture, deployment configuration, monitoring and backup foundations.

**OWNER DECISION REQUIRED:** Confirm whether this list is complete and whether any additional product lines, business models or user-facing applications are intended.

## 4. Product scope

### 4.1 Intended frontend applications — seven UIs

The names below follow the existing repository architecture document. The descriptions are retained from that document and are not treated as proof that the applications have already been implemented.

| ID | Intended UI | Intended responsibility | Current repository position |
|---|---|---|---|
| UI-01 | `marketing-site` | Public website for product and service information | Not present |
| UI-02 | `customer-app` | React Native — LMDSP B2C Customer App | Not present |
| UI-03 | `client-portal` | DCSD B2B Client Portal (Next.js) | Not present |
| UI-04 | `courier-app` | Unified Courier App (React Native) | Not present |
| UI-05 | `lmdsp-admin` | LMDSP Admin Portal (Next.js) | Present, partial |
| UI-06 | `dcsd-admin` | DCSD Internal Admin (Next.js) | Not present |
| UI-07 | `platform-admin` | Platform Super Admin Portal (Next.js) | Not present |

Only `frontend/lmdsp-admin` currently exists. Its current route groups include login, dashboard, orders, couriers, customers, financial, operations and system configuration. These are sections within UI-05, not separate UIs.

### 4.2 Backend and platform components

The following is the logical backend inventory. Status refers to the repository at the baseline commit, not a production-readiness certification.

| ID | Module / component | Intended responsibility | Current repository evidence |
|---|---|---|---|
| BE-01 | Identity Service | Accounts, authentication, verification, recovery, tokens, user identity and access control | Partial implementation present |
| BE-02 | Tenant Management | Tenant records, subscriptions and tenant-user relationships | Partial implementation present |
| BE-03 | LMDSP Order Service | LMDSP orders, order items, pricing and negotiation | Partial implementation present |
| BE-04 | DCSD Service | DCSD project intents, job cards, client management, partner management, execution and analytics | Not present |
| BE-05 | Shipping Service | Shared shipping management | Not present |
| BE-06 | Dispatch Service | Courier assignment, workload, dispatch and routing | Only assignment and courier-load models present |
| BE-07 | Tracking Service | Courier locations, route progress, real-time tracking and SLA events | Partial implementation present |
| BE-08 | Payment Service | Payment initialization/verification, transactions, invoices, refunds and payouts | Partial implementation present |
| BE-09 | Notification Service | Notification orchestration and email, SMS and push channels | Partial implementation; SMS and push are stubs |
| BE-10 | Analytics Service | Event ingestion, aggregation, metrics and dashboards | Partial implementation present |
| BE-11 | Support Service | Tickets, comments, priorities, SLA and support operations | Partial implementation; directory split and missing serializers observed |
| BE-12 | API Gateway | Common entry point, routing and edge controls | NGINX configuration exists; documented gateway application is absent |
| BE-13 | Shared backend libraries | Reusable common services, utilities and libraries | Not present as described |
| BE-14 | Database foundation | Shared data model, migrations, seeds and database documentation | No central database foundation found in the tree |

The tree contains both `support-service` and `support_service` directories. Their relationship must be reconciled before the support module is treated as a single complete service.

### 4.3 Supporting infrastructure

Repository infrastructure includes Docker-related configuration, NGINX, Kubernetes deployment files, Prometheus/Grafana-related configuration, Alertmanager, logging configuration and backup, restore, SSL and security scripts.

These files establish configuration groundwork only. They do not prove that a complete, secure and repeatable deployment has been achieved.

## 5. User classes and access model

The current Identity model defines user types `customer`, `courier`, `admin` and `manager`. The architecture document also names business clients, DCSD internal users and platform super administrators.

The following user classes are therefore proposed for requirements mapping:

- Public visitor.
- Customer.
- Courier.
- LMDSP business owner/administrator and operational staff.
- DCSD client user.
- DCSD internal staff and administrators.
- Platform super administrator.
- Support personnel.
- Finance or payment operations personnel.

**OWNER DECISION REQUIRED:** Confirm the complete user-class list, whether one person can hold multiple roles, whether users can belong to multiple tenants, and the permission boundaries for each role. Do not treat the existing `user_type` field as the final RBAC design.

## 6. Functional requirements

Requirement labels in this section are proposed identifiers for traceability. They do not imply that the behaviour is already implemented.

### 6.1 Identity, authentication and access

- **FR-AUTH-001:** The platform shall support user registration and sign-in for the user classes approved for each UI.
- **FR-AUTH-002:** The platform shall support secure session/token issuance, renewal and termination.
- **FR-AUTH-003:** The platform shall support email verification and password recovery.
- **FR-AUTH-004:** The platform shall support social sign-in only where enabled by approved configuration.
- **FR-AUTH-005:** Authenticated requests shall be authorized against the user's role, tenant and resource permissions.
- **FR-AUTH-006:** Administrative and sensitive actions shall be auditable.
- **FR-AUTH-007:** The authentication contract, token format, route paths and response envelope shall be consistent across backend services and all UIs.

**Acceptance evidence:** documented role/permission matrix; successful and rejected authentication journeys; verified recovery; session/token lifecycle tests; authorization tests for cross-role and cross-tenant access; audit records for defined sensitive actions.

### 6.2 Tenant management

- **FR-TEN-001:** Authorized platform personnel shall be able to create, view, update, activate and deactivate tenants.
- **FR-TEN-002:** The platform shall associate users and operational records with the correct tenant where tenant scope applies.
- **FR-TEN-003:** Tenant subscription information and applicable limits shall be maintained.
- **FR-TEN-004:** Tenant-scoped users shall not read or modify another tenant's protected records.
- **FR-TEN-005:** Tenant creation, membership changes and subscription changes shall be auditable.

**Acceptance evidence:** tenant lifecycle tests, membership tests, subscription tests and explicit cross-tenant isolation tests.

### 6.3 LMDSP orders

- **FR-ORD-001:** Authorized users shall be able to create and retrieve orders.
- **FR-ORD-002:** An order shall record the applicable tenant, customer, service type, pickup and delivery details, pricing information and lifecycle status.
- **FR-ORD-003:** Authorized users shall be able to view and filter orders using approved search and status criteria.
- **FR-ORD-004:** Order status transitions shall follow an approved lifecycle and be enforced by the backend.
- **FR-ORD-005:** Order assignment shall be persisted by the backend and linked to a valid dispatch/assignment record.
- **FR-ORD-006:** Order creation, changes, cancellation and completion shall produce the required audit or domain events.
- **FR-ORD-007:** Bulk import/export shall be supported only after file format, validation, error handling and permission rules are approved.

**OWNER DECISION REQUIRED:** Confirm the complete order lifecycle, mandatory order fields, cancellation rules, amendment rules, proof-of-delivery requirements, failed-delivery handling and bulk processing rules.

### 6.4 Pricing and negotiation

- **FR-PRC-001:** The platform shall support tenant-scoped pricing configuration.
- **FR-PRC-002:** The pricing engine shall support the pricing modes approved for the product. Existing code names DYNAMIC, FIXED, NEGOTIATED and HYBRID.
- **FR-PRC-003:** Price estimates shall use validated inputs and the applicable tenant/service pricing configuration.
- **FR-PRC-004:** Where negotiation is enabled, offers and responses shall be recorded against the relevant order.
- **FR-PRC-005:** The backend shall enforce configured negotiation boundaries and prevent unauthorized price alteration.
- **FR-PRC-006:** Price calculations shall be reproducible and traceable to the pricing configuration used.

**OWNER DECISION REQUIRED:** Confirm taxes, surcharges, discounts, distance source, weight rules, rounding, currency policy, price validity, commission handling and the exact HYBRID decision rules.

### 6.5 Dispatch and courier management

- **FR-DSP-001:** The platform shall maintain courier availability and workload information.
- **FR-DSP-002:** Authorized users or approved automated processes shall be able to assign an order to an eligible courier.
- **FR-DSP-003:** Assignment shall account for the approved eligibility, workload, service-area, capacity and operational constraints.
- **FR-DSP-004:** Assignment acceptance, rejection, reassignment and completion shall be represented as explicit backend state transitions.
- **FR-DSP-005:** Dispatch decisions and manual overrides shall be auditable.
- **FR-DSP-006:** The platform shall expose the operational information needed by the LMDSP and courier UIs.

**OWNER DECISION REQUIRED:** Confirm manual versus automatic dispatch, assignment scoring/priority, service-area rules, courier eligibility, maximum active load, batching and reassignment rules. The current repository contains models but not a complete dispatch engine.

### 6.6 Tracking and SLA

- **FR-TRK-001:** The platform shall record courier location updates associated with an authorized courier identity.
- **FR-TRK-002:** Authorized users shall be able to retrieve current and historical tracking information within their tenant/resource permissions.
- **FR-TRK-003:** The platform shall maintain route progress for active deliveries.
- **FR-TRK-004:** The platform shall record relevant SLA events and route deviations.
- **FR-TRK-005:** Real-time updates shall be delivered to authorized subscribers.
- **FR-TRK-006:** Location ingestion and WebSocket access shall be authenticated, authorized, rate-limited and validated.
- **FR-TRK-007:** Location retention, precision and access policies shall be configurable in accordance with approved privacy requirements.

**OWNER DECISION REQUIRED:** Confirm location update frequency, retention, customer-visible tracking detail, geofence behaviour, offline courier behaviour and the SLA rules.

### 6.7 Payments, invoices and payouts

- **FR-PAY-001:** The platform shall initialize payment transactions through enabled payment providers.
- **FR-PAY-002:** Transaction verification shall be performed against the relevant provider's authoritative verification mechanism.
- **FR-PAY-003:** Provider webhooks shall be authenticated and validated before financial records are changed.
- **FR-PAY-004:** Transaction status changes shall be idempotent and auditable.
- **FR-PAY-005:** The platform shall maintain invoice records and their payment status.
- **FR-PAY-006:** Refunds and reversals shall follow approved authorization and reconciliation rules.
- **FR-PAY-007:** Courier payouts shall only be marked completed after authoritative provider/bank confirmation.
- **FR-PAY-008:** Financial records shall be tenant-scoped and protected against unauthorized access.

**OWNER DECISION REQUIRED:** Confirm payment providers, settlement model, fees, taxes, refunds, chargebacks, payout approval, payout schedule, reconciliation policy and supported currencies. The existing code has a Paystack client and references other provider clients that were not found in the tree; payout task currently simulates completion.

### 6.8 Notifications

- **FR-NOT-001:** The platform shall generate notifications from approved business events.
- **FR-NOT-002:** Notification channels shall include only the channels approved and configured for the deployment/tenant.
- **FR-NOT-003:** Provider integrations shall be configurable and replaceable without embedding a single provider throughout business logic.
- **FR-NOT-004:** Notification delivery attempts, outcomes and retry states shall be recorded.
- **FR-NOT-005:** User notification preferences and consent rules shall be enforced where applicable.
- **FR-NOT-006:** Sensitive information shall not be exposed in notification content or logs.

**OWNER DECISION REQUIRED:** Confirm channels, provider-neutral adapter requirements, templates, event-to-recipient rules, delivery retries, user preferences, consent and escalation policy. Existing SMS and push implementations are stubs.

### 6.9 Analytics and reporting

- **FR-ANL-001:** The platform shall ingest approved business and operational events.
- **FR-ANL-002:** Analytics shall provide tenant-scoped operational and business metrics.
- **FR-ANL-003:** Metric definitions, aggregation windows and source events shall be documented.
- **FR-ANL-004:** Reports shall clearly distinguish live values, aggregated values and estimates.
- **FR-ANL-005:** Dashboard and report access shall follow role and tenant permissions.
- **FR-ANL-006:** Financial metrics shall reconcile to authoritative transaction and payout records.

**OWNER DECISION REQUIRED:** Confirm KPI definitions, dashboard audiences, report filters, export formats, retention and refresh expectations. Current aggregation code includes placeholder values and an unresolved import.

### 6.10 Support

- **FR-SUP-001:** Authorized users shall be able to create and view support tickets.
- **FR-SUP-002:** Tickets shall support status, priority, assignment and optional links to a customer, courier, order and tenant.
- **FR-SUP-003:** Ticket comments and relevant status changes shall be retained.
- **FR-SUP-004:** SLA rules shall be evaluated and breaches recorded.
- **FR-SUP-005:** Ticket access shall be restricted to authorized users and tenant scope.

**OWNER DECISION REQUIRED:** Confirm support channels, ticket visibility, escalation, attachments, response-time targets and closure/reopening rules.

### 6.11 DCSD

The existing architecture document names the following DCSD areas: project intents, job cards, client management, partner management, execution and analytics.

- **FR-DCSD-001:** The DCSD capability shall provide the approved client and partner records and workflows.
- **FR-DCSD-002:** The platform shall support the approved project-intent and job-card lifecycle.
- **FR-DCSD-003:** Execution records shall be linked to the relevant client/project/job records.
- **FR-DCSD-004:** DCSD users shall access only the functions and records permitted by their role and organization.
- **FR-DCSD-005:** DCSD analytics shall use approved definitions and authoritative source records.

**OWNER DECISION REQUIRED:** The repository contains no DCSD implementation or detailed DCSD process specification. The above is a scope placeholder derived only from the named architecture areas; workflows, states, fields, permissions and acceptance criteria must be supplied or approved before implementation.

### 6.12 Platform administration

- **FR-ADM-001:** Platform administrators shall have an approved interface to manage tenants, platform users, access policies and platform-level configuration.
- **FR-ADM-002:** Platform-level administrative actions shall be audited.
- **FR-ADM-003:** Platform administrators shall have controlled visibility into service health and operational status.
- **FR-ADM-004:** Platform administration shall be separate from tenant-level administration.

**OWNER DECISION REQUIRED:** Confirm platform admin role hierarchy, delegated administration, support impersonation policy, subscription enforcement, platform-wide settings and audit access.

## 7. Data domains and relationships

The current source indicates these data domains:

- Identity: user, social account and blacklisted token.
- Tenant: tenant and subscription.
- Orders: order, order item, pricing rule, pricing mode and negotiation history.
- Dispatch: assignment and courier load.
- Tracking: courier, courier location, order route, SLA event and integration log.
- Payments: transaction, invoice and payout.
- Notifications: notification and tenant channel configuration.
- Analytics: analytics event, courier metrics and revenue metrics.
- Support: ticket, ticket comment and SLA rule.

The current models frequently use UUID identifiers across service boundaries rather than declared relational foreign keys. The target data ownership, canonical identifiers, event contracts, migration ownership and cross-service consistency rules must be specified in the architecture/design stage.

## 8. External interfaces and integration requirements

The product may integrate with payment providers, email/SMS/push providers, Redis/Celery, geospatial/location services, mapping/routing services and external client systems.

For each integration, the implementation design shall define:

- Provider-neutral interface where provider substitution is required.
- Credentials and secret storage.
- Authentication and signature validation.
- Request/response schemas and versioning.
- Timeout, retry, idempotency and failure handling.
- Logging, monitoring and reconciliation.
- Sandbox/test mode and production configuration.

No external provider should be treated as confirmed unless its use is approved and its integration is implemented and verified.

## 9. Non-functional requirements

The following quality requirements are mandatory design concerns. Numeric targets remain open until approved.

- **NFR-SEC-001 Security:** Apply least privilege, secure secret handling, validated inputs, secure transport, secure token/session handling and auditable privileged actions.
- **NFR-SEC-002 Tenant isolation:** Enforce tenant/resource boundaries in backend queries and service-to-service calls, not merely in frontend navigation.
- **NFR-SEC-003 Financial integrity:** Protect transaction, invoice, refund and payout state changes against spoofing, replay and duplicate processing.
- **NFR-REL-001 Reliability:** Define failure handling, retries, idempotency, health checks and recovery for critical workflows.
- **NFR-PERF-001 Performance:** Establish measurable response-time and throughput targets for each critical API and real-time workflow.
- **NFR-SCALE-001 Scalability:** Support growth in tenants, users, orders, courier locations and background jobs without cross-tenant interference.
- **NFR-OBS-001 Observability:** Provide structured logs, metrics, traces/correlation identifiers and actionable alerts.
- **NFR-PRIV-001 Privacy:** Define personal-data access, location-data retention, consent and deletion requirements.
- **NFR-UX-001 Usability:** Each UI shall be responsive and appropriate to its device and user context.
- **NFR-ACC-001 Accessibility:** Establish an accessibility standard and test key user journeys against it.
- **NFR-MAINT-001 Maintainability:** Keep service boundaries, shared contracts, dependency manifests and deployment instructions consistent.
- **NFR-BCP-001 Backup and recovery:** Define backup frequency, retention, restore testing and approved recovery objectives.

**OWNER DECISION REQUIRED:** Confirm availability target, recovery time objective, recovery point objective, API latency targets, expected concurrent users, throughput, data retention periods and supported device/browser matrix.

## 10. Security and compliance baseline findings

The repository currently contains tracked root `.env` and `.env.prod` files, and the tree also contains a frontend `.env.local`. Their values are not reproduced in this document. Any real credentials in tracked environment files must be treated as potentially exposed, rotated where applicable, removed from version control and addressed in repository history. Secret values must not be committed.

Other inspected code findings that block production acceptance include:

- Broad `AllowAny` default permission configuration in Identity Service.
- Permissive CORS configuration.
- Payment webhook handler changes transaction status without provider-signature verification.
- Payout task marks payout completed without a real disbursement provider.
- Tracking WebSocket consumer accepts connections without an evident authentication gate.
- Tenant scoping is inconsistent or not demonstrated across services.
- Notification SMS and push providers are placeholders.
- Frontend/backend authentication routes and response contracts do not align.
- Several missing modules, imports, serializers and service integrations require reconciliation.

These are baseline findings, not an exhaustive security audit.

## 11. Current frontend integration findings

The existing LMDSP Admin UI includes:

- Dashboard and KPI/activity/map sections.
- Order listing, filters, creation and bulk-operation UI.
- Courier listing, filters, profile and performance UI.
- Customer listing, filters, profile and feedback UI.
- Financial overview, billing, revenue, cost and profitability UI.
- Operations areas for service areas, route optimization, resource management, capacity planning and operational efficiency.
- System configuration areas for business profile, service types, pricing, roles/permissions, API keys and webhooks.

Several sections use hard-coded/mock data or local-only state. Examples include customer and financial pages, courier creation/status changes and order assignment/status updates. The frontend also imports `useAuth` from a path not matching the observed hook location, and the system configuration API imports an `api` export not provided by `src/lib/api.ts`. These issues must be resolved as part of frontend integration work.

## 12. Verification and acceptance approach

A module or UI shall not be marked complete solely because its files exist or its page renders.

Acceptance requires, as applicable:

1. Requirements-to-code traceability.
2. Dependency and import resolution.
3. API contract consistency between producer and consumer.
4. Unit tests for business rules.
5. Integration tests against the required backing services.
6. Authorization and tenant-isolation tests.
7. Failure, retry and idempotency tests.
8. End-to-end tests for the user journeys.
9. Build, lint and static/type checks for the affected applications.
10. Documented results and an explicit acceptance decision.

No tests, builds, migrations or runtime verification are claimed by this document unless recorded in the continuation log with evidence.

## 13. Open decisions register

| ID | Decision required | Why it matters |
|---|---|---|
| OD-001 | Confirm seven-UI architecture and final names | Establishes product surface and delivery sequence |
| OD-002 | Confirm user classes, role hierarchy and multi-tenant membership rules | Establishes identity and authorization |
| OD-003 | Approve LMDSP order lifecycle and required fields | Establishes order contracts and UI workflows |
| OD-004 | Approve DCSD processes, entities and job-card lifecycle | DCSD has no implementation or detailed process specification |
| OD-005 | Approve shipping scope and relationship to LMDSP/DCSD | Determines shared service boundaries |
| OD-006 | Approve dispatch model and assignment rules | Current dispatch service is only model groundwork |
| OD-007 | Approve tracking privacy, update frequency and SLA rules | Determines location and real-time behaviour |
| OD-008 | Approve payment providers, fees, refund and payout rules | Determines financial integrity requirements |
| OD-009 | Approve provider-neutral notification channels and delivery rules | Current SMS/push integrations are stubs |
| OD-010 | Approve analytics KPI definitions and report audiences | Prevents invented or inconsistent metrics |
| OD-011 | Approve support workflow and SLA targets | Current support implementation is incomplete |
| OD-012 | Approve security, availability, performance and recovery targets | Makes non-functional acceptance measurable |
| OD-013 | Approve deployment environments and infrastructure target | Determines delivery and operations design |
| OD-014 | Approve data retention, privacy and deletion rules | Required for customer, courier and location data |

## 14. Change control

Every approved requirement shall receive a stable identifier. Changes shall be recorded with:

- Requirement ID and description.
- Reason for change.
- Owner approval reference/date.
- Affected UIs, backend modules, data contracts and integrations.
- Implementation commit(s).
- Verification evidence.
- Acceptance status.

The master continuation document is the authoritative chronological record of decisions, implementation checkpoints and next actions. This SRS is the authoritative requirements baseline once approved.
