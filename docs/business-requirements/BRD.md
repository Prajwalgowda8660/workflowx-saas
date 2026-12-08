# WorkFlowX – Business Requirements Document (BRD)
  
**Document status:** Draft – Day 01  
**Date created:** 07 December 2026  
**Requirements covered:** BR-001 to BR-019  
**Project:** WorkFlowX – Multi-Tenant SaaS Business Management Platform

> This document records the business decisions discussed during the initial requirements session. Requirements analysis is still in progress. Details may be refined as additional requirements are discussed.

## 1. Project Overview

WorkFlowX is planned as a multi-tenant SaaS business management platform. Multiple organizations use the same hosted application while each organization's data remains isolated from other organizations.

The initial scope focuses on organization and workspace management, employees, departments, expense requests, approval workflows, spending policies, budgets, payments, reports and audit history.

## 2. Problem Statement

Organizations may use separate tools and spreadsheets to manage employees, expenses and approvals. This can create fragmented information, manual work and difficulty tracking business operations.

WorkFlowX aims to bring these processes together in one centralized application.

## 3. Project Goals

- Understand how real-world SaaS applications are designed and developed.
- Provide a centralized place for organizations to manage employees, departments and expenses.
- Support controlled expense approvals and spending policies.
- Track budgets, payments and financial history.
- Protect each organization's data from other organizations.
- Provide useful reports and analytics.

## 4. User Roles

| Role | Initial responsibility |
|---|---|
| Platform Admin | Creates organizations and arranges initial Organization Admin access. |
| Organization Admin | Manages their own organization, employees, departments, expense policies, budgets and settings. |
| Manager | Reviews expense requests from assigned reporting employees and views permitted team/department information. |
| Finance Head | Oversees financial operations, reviews financial information, handles budget exceptions and can act as a temporary backup approver. |
| Finance User | Verifies expenses, records payments and handles permitted financial operations. |
| Employee | Submits actual expenses and advance requests, and views their own relevant information. |

## 5. Business Requirements

### BR-001 – Organization Onboarding

- Support both self-registration and Platform Admin-created organizations.
- During self-registration, a company creates its organization workspace and the first Organization Admin account.
- A Platform Admin can also create an organization and invite or assign its initial Organization Admin.

### BR-002 – Organization Administration

- Organization Admin manages their own organization's workspace.
- Responsibilities include adding, editing and deactivating employees; creating and managing departments; assigning employees to departments; assigning reporting managers; managing organization settings; and viewing organization-wide expense reports.
- Organization Admin may manage subscription settings within permitted plan controls.
- An Organization Admin must not access or manage another organization's data.

### BR-003 – Expense Approval Responsibility

- Expense approvals are handled by Managers and Finance users, rather than automatically by the Organization Admin.
- The intended full workflow is Employee submission → Reporting Manager review → Finance review.
- If the Manager rejects a request, it does not proceed to Finance.
- If Finance rejects a request, the employee can see the rejection reason.
- Only authorized users may approve or reject expenses.
- A simpler approval level may be implemented first, with multi-level approval as the target workflow.
- The exact routing rules and any threshold-based exceptions require further detailed design.

### BR-004 – Reporting Manager Assignment

- Organization Admin assigns a reporting manager when creating or editing an employee profile.
- The assigned reporting manager is the employee's normal first approver for expense requests.

### BR-005 – Manager and Employee Relationship

- One manager can manage many employees.
- Each employee has one primary reporting manager initially.
- This is a one-to-many, self-referencing relationship in the employee data model.
- The detailed model must account for organization administrators or platform administrators who may not be ordinary employees.

### BR-006 – Employee and Department Relationship

- An employee belongs to one department at a time.
- One department can contain many employees.

### BR-007 – Employee Onboarding

- Organization Admin enters employee details, including name and email, and assigns a department and reporting manager.
- WorkFlowX sends an invitation email.
- The employee opens the invitation and creates their own password.
- Invitation links expire and can be used only once.
- The employee is associated with the correct organization and must not access another tenant's workspace.
- Administrators must not set or share employees' passwords.

### BR-008 – Employee Deactivation and Historical Record Retention

- Organization Admin can deactivate an employee instead of permanently deleting the employee record.
- A deactivated employee cannot log in.
- The employee record and historical expense submissions remain available.
- Authorized Managers and Finance users can access relevant historical expense records for legitimate audit and financial reporting.
- Retention periods must follow company policy and applicable legal requirements.

### BR-009 – Expense Request Types

- Support both actual expense submissions and advance expense requests.
- Actual expense: employee spends money, submits the expense and supporting receipt, and the request is reviewed by Manager and Finance.
- Advance request: employee requests funds before a business trip or activity.
- After the trip or activity, the employee submits actual expenses and receipts.
- Finance reconciles actual expenses against the advance.
- An advance must be tracked separately from an actual expense. For example, if an employee receives an advance of ₹10,000 and reports actual expenses of ₹8,000, the remaining ₹2,000 must be accounted for under company policy.

### BR-010 – Expense Categories and Spending Limits

- Support category-based default limits and employee-specific limits.
- Organization Admin configures expense categories and default category limits.
- Employee-specific overrides replace the default limit for that employee and category; they are not added to the default.
- Example categories may include Travel, Food, Accommodation, Office Supplies, Internet and Other.
- An expense exceeding a limit is flagged for additional review or authorization. Exceeding a limit alone does not establish fraud.
- Employees may provide a justification, and authorized approvers decide whether an exception is acceptable.
- Missing receipts can be flagged where receipts are required.
- Duplicate submissions should be detected or warned about to reduce accidental duplicates.
- Repeated policy violations should be recorded in audit history.

### BR-011 – Individual and Period-Based Spending Controls

- Apply both an individual expense limit and a cumulative spending limit for a defined period.
- Initial periods may include monthly or quarterly limits.
- Check the amount of each expense as well as the employee's cumulative spending for the period.
- Pending and approved expenses must be considered appropriately so multiple simultaneous requests cannot bypass limits.
- Rejected expenses do not count toward spending totals.
- Approved but cancelled or reversed requests require a recorded adjustment.
- Track submitted, pending, approved and rejected amounts separately.
- Distinguish approval commitments from actual payments and actual spending.
- If either the individual or cumulative limit is exceeded, flag the request for exception review.

### BR-012 – Expense Policy Management and Permissions

- Organization Admin creates, edits and deactivates expense policies.
- Finance Head can review policy compliance and recommend changes but cannot directly modify policies in the initial design.
- Finance users verify expenses and handle financial processing within their permissions.
- Managers review employee expense requests.
- Employees view applicable limits and submit expenses.
- Role-based permissions must be enforced by the backend, not only by hiding user-interface controls.
- Users must not be able to grant themselves permissions.

### BR-013 – Expense Policy Change History and Audit Logging

- Record expense policy changes, including who changed the policy, when, previous and new values, the reason and the organization.
- Audit history should also cover important business actions, including employee creation, editing and deactivation; department changes; expense submissions and approvals; policy changes; role and permission changes; organization activation or suspension; and financial adjustments.
- Ordinary users must not be able to silently edit or delete audit records.
- Audit-log access and retention must be controlled.

### BR-014 – Expense Rejection, Correction and Resubmission

- When an expense is rejected, the employee may correct the information and resubmit the same expense request.
- The original rejection reason and approval history must be preserved.
- Original submission details must not be silently overwritten.
- Record who changed the request and when.
- Notify the relevant approver when the request is resubmitted.

### BR-015 – Temporary Backup Approval

- If an employee's reporting manager is unavailable, the Organization Admin can activate backup approval for a defined period.
- During that period, the Finance Head acts as the temporary backup approver for the affected pending approvals.
- The original reporting-manager assignment remains unchanged.
- Record the person who activated the backup, the backup period, the backup approver and the decisions made.

### BR-016 – Expense Payment Tracking

- Support both full and partial payments for an approved expense.
- For every payment, record the amount, payment date, payment method and transaction reference.
- Track the total amount paid and the remaining balance.
- When the full approved amount has been paid, the expense payment status becomes Paid.
- Approval and payment are separate events: an approved expense does not automatically mean the employee has received the money.

### BR-017 – Expense Cancellation

- An employee may cancel an expense only while its status is Pending Approval.
- The employee cannot cancel the request after it has been approved.
- The employee cannot cancel a paid request.
- Cancelled requests remain in the system for audit purposes and are not permanently deleted.
- Record who cancelled the request, when it was cancelled and the reason.
- Rejected requests follow the correction and resubmission process in BR-014.

### BR-018 – Budget Management

- Organization Admin creates, edits and deactivates department budgets.
- Initial budget periods are monthly and quarterly.
- WorkFlowX tracks allocated budgets, approved expenses, pending commitments, actual payments and remaining budget.
- The system provides warnings when spending reaches configured thresholds. Initial proposed defaults are 80%, 100% and above 100%.
- If an expense would exceed the department budget, the system flags it and requires an employee justification and additional authorization.
- Finance Head is the primary authority to approve or reject a budget exception.
- Organization Admin retains override authority.
- Every exception and override must record the decision-maker, reason, amount and date.
- Approved expenses and actual payments must be shown separately so budget reporting remains clear.

### BR-019 – Reports and Analytics

- Provide reports for expense summaries, departments, employees, budgets, approvals, payments and advances.
- Support interactive filters such as date range, department, employee, expense category, expense status, payment status and approval status.
- Provide dashboards, charts, monthly trends, category-wise spending, department budget utilization and approval information.
- Allow authorized users to export reports to XLSX, PDF and CSV.
- Report access is role-based and restricted to the user's organization and permitted scope.
- Organization Admin and Finance Head can access organization-wide reports within their responsibilities.
- Finance User can access operational expense, payment and advance reports needed for their work.
- Manager can access permitted department and reporting-employee information.
- Employee can access only their own expense and payment history.
- Distinguish approved amounts from paid amounts.
- Advance payments and actual expenses must not be double-counted.
- Historical reports should remain available for legitimate business reporting, including records belonging to deactivated employees.
- Scheduled automatic reports are excluded from the initial version.

## 6. Cross-Cutting Business Rules

### Tenant Data Isolation

- Each organization's records must be isolated from other organizations.
- The backend must derive tenant context from the authenticated user.
- The application must not trust a tenant ID supplied only by the browser.

### Authorization

- Permissions must be checked on the backend.
- Hiding a button in the user interface is not sufficient authorization.
- Users cannot grant themselves additional permissions.

### Auditability

- Important business actions and sensitive changes must be recorded.
- Audit records should identify who acted, when the action occurred, what changed and the reason where applicable.

### Financial State Clarity

- Keep submitted, pending, approved, rejected, cancelled, partially paid and paid states distinct.
- Track approval commitments separately from actual payments.
- Track advances separately from actual expenses and reconcile them.

### Historical Records

- Deactivation and cancellation must not erase records needed for legitimate business history, reporting and audit.

## 7. Scope Decisions and Deferred Items

- Scheduled automatic reports are not part of the initial release.
- Temporary backup approval is handled by the Finance Head when activated by the Organization Admin; delegation between multiple managers is not included in the initial approach.
- Implement essential workflows first and add advanced capabilities progressively.
- Subscription management is part of the broader product direction, but detailed subscription requirements remain to be defined.

## 8. Open Requirements

Requirements analysis is ongoing. The following areas still need discussion and confirmation:

- BR-020 – Notifications.
- Receipt and supporting-document upload, storage and access rules.
- Detailed role-permission matrix.
- Organization activation, suspension and closure.
- Detailed tenant-security requirements and verification scenarios.
- Subscription plans, billing and plan restrictions.
- Remaining workflow edge cases and acceptance criteria.

## 9. Document History

| Version | Date | Description |
|---|---|---|
| 0.1 | 07 December 2026 | Initial draft covering BR-001 to BR-019 based on Day 01 requirements discussions. |

---
*WorkFlowX – Business Requirements Document. This is a working draft and will be updated as requirements analysis continues.*
