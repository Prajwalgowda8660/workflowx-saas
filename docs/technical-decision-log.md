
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

**Status:** Proposed

**Decision:** WorkFlowX will use role-based access control.

**Reason:** Different users have different responsibilities and permissions.

**Proposed approach:**
- Define roles such as Organization Admin, Manager, Finance Head, Finance User and Employee.
- Verify permissions on the backend.
- Prevent users from granting themselves permissions.

## TDL-003 – Audit Logging

**Status:** Proposed

**Decision:** Important business activities must be recorded.

**Reason:** Organizations need accountability and a history of important changes.

**Proposed approach:**
- Record who performed an action.
- Record when it happened.
- Record previous and new values where applicable.
- Record the reason for important changes.

## TDL-004 – Expense Payment Tracking

**Status:** Confirmed business requirement

**Decision:** Support both full and partial payments.

**Reason:** Companies may pay an approved expense in multiple transactions.

**Proposed approach:**
- Maintain individual payment records.
- Calculate total paid and remaining balance.
- Mark the expense as Paid after the full approved amount is paid.

## TDL-005 – Expense Approval Workflow

**Status:** Proposed

**Decision:** Use a multi-level approval workflow as the target design.

**Reason:** Expense requests should be reviewed by the appropriate Manager and Finance users.

**Proposed approach:**
- Manager reviews first.
- Finance reviews next.
- Preserve approval history.
- Support temporary backup approval through the Finance Head.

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

---

**Last Updated:** 07 December 2026
