# WorkFlowX – Technical Decision Log

This document records important design and technical decisions made during WorkFlowX development.

## TDL-001 – Multi-Tenant Architecture

**Status:** Proposed

**Decision:** WorkFlowX will support multiple organizations using one hosted application.

**Reason:** Multiple companies should be able to use the same platform without accessing each other's data.

**Proposed approach:**
- Use tenant identification for organization-owned records.
- Enforce tenant isolation in backend logic.
- Never trust tenant IDs supplied only by the frontend.

## TDL-002 – Role-Based Access Control

**Status:** Confirmed business requirement; technical implementation proposed

**Decision:** WorkFlowX will use role-based access control with six roles.

**Roles:**
- Platform Admin
- Organization Admin
- Finance Head
- Finance User
- Manager
- Employee

**Reason:** Different users have different responsibilities and permissions.

**Proposed approach:**
- Assign only one role to each user within an organization in the initial release.
- Organization Admin assigns and changes employee roles.
- Prevent users from granting themselves permissions.
- Verify permissions on the backend.
- Invalidate active sessions after a role change.

## TDL-003 – Audit Logging

**Status:** Confirmed business requirement; technical implementation proposed

**Decision:** Important business activities must be recorded.

**Reason:** Organizations need accountability and a history of important changes.

**Proposed approach:**
- Record who performed an action.
- Record when it happened.
- Record previous and new values where applicable.
- Record the reason for important changes.
- Protect audit records from unauthorized modification or deletion.

## TDL-004 – Expense Payment Tracking

**Status:** Confirmed business requirement

**Decision:** Support both full and partial payments.

**Reason:** Companies may pay an approved expense in multiple transactions.

**Proposed approach:**
- Maintain individual payment records.
- Calculate total paid and remaining balance.
- Mark the expense as Paid after the full approved amount is paid.
- Keep approval and payment as separate activities.

## TDL-005 – Expense Approval Workflow

**Status:** Confirmed business requirement; detailed workflow implementation proposed

**Decision:** Use a multi-level approval workflow as the target design.

**Reason:** Expense requests should be reviewed by the appropriate Manager and Finance users.

**Proposed approach:**
- Manager reviews first.
- Finance reviews next.
- Preserve approval history.
- Support temporary backup approval through the Finance Head.
- Prevent users from approving their own expense requests.
- Send a request to another authorized approver when the normal approver is also the requester.

## TDL-006 – Budget Exception Handling

**Status:** Confirmed business requirement

**Decision:** Use warnings and additional approval instead of automatically blocking all expenses that exceed a department budget.

**Reason:** Organizations may have legitimate expenses that exceed their planned budgets.

**Proposed approach:**
- Require employee justification.
- Finance Head is the primary exception approver.
- Organization Admin retains override authority.
- Record every exception and override.

## TDL-007 – Reporting and Analytics

**Status:** Confirmed business requirement

**Decision:** Provide interactive dashboards, filters, charts and downloadable reports.

**Reason:** Organizations need visibility into expenses, budgets, approvals and payments.

**Initial export formats:**
- Excel
- PDF
- CSV

Scheduled automatic reports are excluded from the initial release.

## TDL-008 – Planned Technology Stack

**Status:** Proposed – Not yet implemented

| Area | Planned technology |
|---|---|
| Frontend | React.js and TypeScript |
| Backend | Node.js and Express.js |
| Database | PostgreSQL |
| ORM | Prisma |
| Authentication | JWT |
| Caching | Redis |
| Background Jobs | BullMQ |
| Testing | Jest and Supertest |
| API Documentation | Swagger / OpenAPI |

Technology choices will be reviewed before implementation.

## TDL-009 – Authentication and Session Security

**Status:** Confirmed business requirement; technical implementation proposed

**Decision:** WorkFlowX will use email and password authentication with controlled session management.

**Reason:** User accounts and organizational information must be protected from unauthorized access.

**Proposed approach:**
- Require registered email and password for login.
- Store passwords using secure hashing.
- Provide expiring, single-use password-reset links.
- Apply account protection after repeated failed login attempts.
- Automatically log out users after 30 minutes of inactivity.
- Support multiple active sessions across devices.
- Provide an option to log out from all devices.
- Invalidate sessions after role changes.
- Exclude two-factor authentication from the initial release.

## TDL-010 – Organization Lifecycle and Subscription Management

**Status:** Confirmed business requirement; technical implementation proposed

**Decision:** Each organization will have an independent subscription lifecycle.

**Reason:** WorkFlowX is intended to operate as a subscription-based SaaS platform.

**Proposed approach:**
- Provide a 14-day free trial after email verification.
- Support predefined subscription plans.
- Support monthly and yearly billing.
- Allow subscription upgrades, downgrades and cancellation.
- Restrict normal workspace access after subscription expiration or cancellation.
- Retain organizational data during restricted access.
- Restore the existing workspace after renewal or reactivation.
- Allow Platform Admin to suspend or reactivate organizations.

## TDL-011 – Tenant Data Isolation and Security

**Status:** Confirmed business requirement; technical implementation proposed

**Decision:** Organization-owned data must remain isolated between tenants.

**Reason:** One organization must never be able to view or modify another organization's business information.

**Proposed approach:**
- Associate every organization-owned record with an organization identifier.
- Identify the user's organization through the authenticated account.
- Enforce organization-level access checks in backend operations.
- Protect uploaded documents and expense attachments.
- Apply tenant isolation to reports, searches, exports and background jobs.
- Reject unauthorized cross-organization requests.
- Record cross-tenant access attempts for security monitoring.

## TDL-012 – Role Assignment and Permission Enforcement

**Status:** Confirmed business requirement; technical implementation proposed

**Decision:** Each user will have one assigned role within an organization in the initial release.

**Reason:** A clear role structure makes responsibilities and access permissions easier to manage.

**Proposed approach:**
- Organization Admin assigns and changes employee roles.
- Employees cannot change their own roles.
- Multiple roles per user are excluded from the initial release.
- Enforce permissions in the backend rather than relying only on frontend visibility.
- Reject unauthorized API requests and restricted resource access.
- Prevent users from approving their own expense requests.
- Record role changes in the audit log.
- Invalidate active sessions after role changes.

## TDL-013 – Initial Release Scope: Notifications

**Status:** Confirmed – Excluded from initial release

**Decision:** A dedicated notification system will not be included in the initial release.

**Reason:** The initial development scope should remain manageable and focus on core business workflows.

**Scope decision:**
- Email notifications are excluded.
- Push notifications are excluded.
- An in-app notification center is excluded.
- Users will check request statuses and pending work through dashboards and relevant expense and approval pages.
- A dedicated notification system may be considered for a future version.

---

**Last Updated:** 09 December 2026

**Document Version:** 0.2
