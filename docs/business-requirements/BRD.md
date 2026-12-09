# WorkFlowX – Business Requirements Document (BRD)
  
**Document status:** Draft – Requirements analysis (Day 02)  
**Date created:** 07 December 2026  
**Requirements covered:** BR-001 to BR-023  
**Project:** WorkFlowX – Multi-Tenant SaaS Business Management Platform

> This document records the business decisions discussed during Day 01 and Day 02 requirements sessions. Requirements BR-001 to BR-023 have been documented. Remaining details and acceptance criteria may be refined during design and implementation.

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

| Role               | Initial responsibility                                                                                                              |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| Platform Admin     | Creates organizations and arranges initial Organization Admin access.                                                               |
| Organization Admin | Manages their own organization, employees, departments, expense policies, budgets and settings.                                     |
| Manager            | Reviews expense requests from assigned reporting employees and views permitted team/department information.                         |
| Finance Head       | Oversees financial operations, reviews financial information, handles budget exceptions and can act as a temporary backup approver. |
| Finance User       | Verifies expenses, records payments and handles permitted financial operations.                                                     |
| Employee           | Submits actual expenses and advance requests, and views their own relevant information.                                             |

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
- The relevant approver can identify resubmitted requests through the applicable expense and approval pages.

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

### BR-020 – Authentication and Account Management

- Users must log in using their registered email address and password.
- Third-party login options are excluded from the initial release.
- Users can reset forgotten passwords through a password-reset link sent to their registered email address.
- Password-reset links must expire after a defined period and can only be used once.
- Users can log out through the account menu. Logging out must invalidate the active session.
- Protected information must not become accessible through the browser's Back button after logout.
- Organization Admin can activate or deactivate employee accounts.
- Deactivated users must not be able to log in, but their historical business records must be retained.
- Organization Admin can reactivate previously deactivated accounts.
- Users must be automatically logged out after 30 minutes of inactivity. User activity resets the inactivity timer.
- Passwords must contain at least 8 characters, including an uppercase letter, a lowercase letter and a number.
- Passwords must be securely hashed and never stored as plain text.
- Users can change their passwords but cannot reuse their current password.
- After 5 consecutive failed login attempts, further login attempts must be blocked for 15 minutes.
- A successful login resets the failed-attempt counter.
- Login error messages must not reveal whether an email address is registered.
- Repeated failed login attempts must be recorded for security monitoring.
- Users can maintain multiple active sessions across different devices.
- Logging in on a new device must not automatically terminate existing sessions.
- Users must have an option to log out from all devices, which invalidates all their active sessions.
- Employees cannot change their registered email address themselves.
- Organization Admin can change an employee's registered email address, subject to verification of the new address.
- Employees can update their phone number and optionally upload, change or remove their profile picture.
- Employees cannot independently change their official name, email address, department, reporting manager or role.
- Organization Admin must not be able to view or directly set an employee's password. Admin can trigger or resend a password-reset request.
- Employee accounts remain inactive until the invitation is accepted and the employee creates a password.
- Invitation links must expire and be usable only once.
- If an invitation expires, Organization Admin can resend it. A newly generated invitation link must invalidate the previous link.
- Reactivating an existing employee must restore the existing account rather than create a duplicate account.
- Organization Admin can change an employee's role without creating a new account.
- After a role change, all active sessions belonging to that user must be invalidated, and the user must log in again for the new permissions to take effect.
- Organization suspension must prevent users from accessing normal workspace features while retaining organizational records.
- After renewal or reactivation, access must be restored according to the user's account status and assigned role.
- Users can view their recent successful login activity, including date and time.
- Detailed security logs, including failed login attempts, must only be accessible to authorized administrators.
- Two-factor authentication (2FA) is excluded from the initial release and may be considered as a future enhancement.

### BR-021 – Organization Lifecycle and Subscription Management

- Organizations can register themselves directly without prior Platform Admin approval.
- Upon successful registration, the system must create a separate organization workspace and assign the registering user as the first Organization Admin.
- Organizations must verify their registered email address before activating the free trial.
- Business-document verification is excluded from the initial release.
- Each newly registered organization receives a 14-day free trial after successful email verification.
- Organizations can access the core platform features during the free trial.
- Organizations do not need to provide payment details to start the free trial.
- Organization Admin can purchase a subscription during the free trial.
- If an organization does not purchase a subscription before the trial expires, its normal workspace access must be restricted.
- The platform must provide predefined subscription plans with different prices, billing periods and feature limits.
- Organization Admin can view available plans and select, upgrade or downgrade a subscription.
- Subscription pricing and exact plan limits will be defined separately.
- Organizations can choose monthly or yearly billing.
- Organization Admin can enable or disable automatic subscription renewal.
- If a subscription expires without renewal, normal workspace access must be restricted while organizational data is retained.
- Organization Admin can cancel a subscription. Cancellation must stop future automatic renewals.
- After cancellation, the organization can continue using the platform until the end of its already-paid billing period.
- Once the paid period ends, normal workspace access must be restricted.
- After subscription expiration or cancellation, Organization Admin must retain access to the subscription and billing section to renew the subscription.
- When an organization renews its subscription, its existing workspace and historical records must be restored without creating a new organization account.
- Platform Admin can suspend or reactivate an organization when required.
- Suspended organizations and their users must not be able to access normal workspace features.
- Platform Admin must provide a reason when suspending an organization.
- Organization suspension and reactivation actions must be recorded in the audit log.
- Organizational data must be retained when a subscription expires, is cancelled or an organization is suspended.
- Permanent deletion and data-retention periods must follow applicable legal requirements and platform policies.
- The system must maintain the following organization subscription statuses:
  - Trial
  - Active
  - Expired
  - Cancelled
  - Suspended
- The organization's subscription status must determine which platform features and workspace access are permitted.

### BR-022 – Tenant Data Isolation and Security

- Each organization must have its own isolated workspace and business data.
- Users must only be able to access data belonging to their own organization, based on their assigned roles and permissions.
- The system must reject attempts to access another organization's data.
- Cross-organization access attempts must not expose any information about the other organization's records.
- Every organization must have a unique organization identifier.
- All organization-owned business records must be associated with the correct organization identifier.
- The system must identify the user's organization through their authenticated account.
- Users must not be able to change their organization identifier to access another organization's data.
- Platform Admin can manage organization accounts, subscription statuses and platform-level settings.
- Platform Admin must not automatically receive unrestricted access to private organizational business data.
- Any exceptional access to an organization's private data must require explicit authorization and must be recorded in the audit log, including who accessed it, when and why.
- Reports, dashboards, searches, filters and exports must display only data belonging to the user's authorized organization.
- Uploaded documents, expense receipts and bills must remain private to their respective organizations.
- Users must only access documents they are authorized to view.
- Changing a document URL or file identifier must not allow users to bypass access restrictions.
- Document access must follow the permissions of the associated business record.
- Background jobs must be associated with the correct organization identifier and must process only that organization's records.
- Background processing must not retrieve or modify records belonging to another organization.
- Every organization-owned database record must be associated with its organization identifier.
- All database operations, including create, read, update and delete, must enforce organization-level data isolation.
- The backend and database access rules must prevent accidental cross-organization data access.

### BR-023 – User Roles and Permissions

- The system must support the following six user roles:
  - Platform Admin
  - Organization Admin
  - Finance Head
  - Finance User
  - Manager
  - Employee
- Platform Admin operates at the platform level and manages organization accounts, subscriptions and platform settings.
- Organization Admin manages users, employee roles and organization-level settings within their own organization.
- Finance Head oversees financial operations, reviews financial exceptions and performs responsibilities assigned to the role.
- Finance User handles permitted financial operations, including expense verification, payment processing and related activities.
- Manager reviews and approves expense requests submitted by employees assigned to them.
- Employee can submit expense requests, request advances and view their own permitted records.
- Each user must have only one assigned role within an organization in the initial release.
- Assigning multiple roles to one user is excluded from the initial release.
- Organization Admin assigns roles when creating or editing employee accounts.
- Employees must not be able to assign or change their own roles.
- Users must not be able to grant themselves additional permissions.
- Organization Admin can change an employee's assigned role without creating a new account.
- Every role change must be recorded in the audit log, including the previous role, new role, person who made the change and date/time.
- After a role change, all active sessions belonging to that user must be invalidated.
- The user must log in again for the updated permissions to take effect.
- Users must not be allowed to approve their own expense requests.
- If the normal approver is also the requester, the expense request must be sent to another authorized approver.
- The system must not automatically approve an expense request because the requester and approver are the same person.
- All role-based permissions must be enforced by the backend.
- Hiding buttons or pages in the frontend alone must not be considered sufficient access control.
- Unauthorized API requests and attempts to access restricted resources must be rejected by the backend.
- Users must not gain access to restricted information by manually changing URLs, request parameters or identifiers.
- Users must only access organization data and features permitted by their assigned role.
- Role and permission changes must follow the audit and session-security requirements defined in BR-020.

## 6. Cross-Cutting Business Rules

### Tenant Data Isolation

- Each organization's records must be isolated from other organizations.
- The backend must derive tenant context from the authenticated user.
- The application must not trust a tenant ID supplied only by the browser.
- Organization-owned records, reports, documents and background jobs must remain associated with and restricted to the correct organization.

### Authorization and User Roles

- The initial release supports Platform Admin, Organization Admin, Finance Head, Finance User, Manager and Employee roles.
- Each user has only one assigned role within an organization in the initial release.
- Permissions must be checked and enforced by the backend.
- Hiding a button or page in the user interface is not sufficient authorization.
- Users cannot grant themselves additional permissions.
- Users must not approve their own expense requests.
- Role changes must be recorded in the audit log and invalidate the affected user's active sessions.

### Auditability

- Important business actions and sensitive changes must be recorded.
- Audit records should identify who acted, when the action occurred, what changed and the reason where applicable.
- Ordinary users must not be able to silently edit or delete audit records.

### Financial State Clarity

- Keep submitted, pending, approved, rejected, cancelled, partially paid and paid states distinct.
- Track approval commitments separately from actual payments.
- Track advances separately from actual expenses and reconcile them.
- Approval and payment are separate events.

### Historical Records

- Deactivation, cancellation, subscription expiry and organization suspension must not automatically erase records needed for legitimate business history, reporting and audit.
- Data retention and permanent deletion must follow applicable legal requirements and platform policies.

### Notifications

- A dedicated notifications system, including push notifications and an in-app notification center, is excluded from the initial release.
- Users will check request statuses and pending work through dashboards and the relevant expense and approval pages.
- Essential transactional emails, such as account invitations and password-reset links, remain part of the related account workflows.

## 7. Scope Decisions and Deferred Items

- A dedicated notifications system (email, push and in-app notification center) is excluded from the initial release. Users will check statuses and pending work through dashboards and relevant pages.
- Scheduled automatic reports are excluded from the initial release.
- Two-factor authentication (2FA) is excluded from the initial release and may be considered as a future enhancement.
- Multiple roles per user are excluded from the initial release; each user has one assigned role within an organization.
- Advanced background-processing capabilities are excluded from the initial release; essential organization-level isolation must still be enforced.
- Temporary backup approval is handled by the Finance Head when activated by the Organization Admin; delegation between multiple managers is not included in the initial approach.
- Subscription plans, exact prices, feature limits and detailed billing rules will be defined separately.
- Implement essential workflows first and add advanced capabilities progressively.

## 8. Open Requirements and Deferred Details

The core business requirements BR-001 to BR-023 have been discussed and documented. The following implementation details still require definition during solution design:

- Detailed role-permission matrix, including the exact actions permitted for each role.
- Exact subscription plan prices, feature limits, billing-provider integration and payment-failure handling.
- Receipt and supporting-document file types, size limits, storage arrangements and retention periods.
- Detailed approval routing rules, including any threshold-based exceptions.
- Exact retention periods and permanent-deletion procedures, subject to applicable legal requirements.
- Acceptance criteria and validation scenarios for each business requirement.
- Detailed handling of exceptional workflow states and edge cases.

## 9. Document History

| Version | Date             | Description                                                                                              |
| ------- | ---------------- | -------------------------------------------------------------------------------------------------------- |
| 0.1     | 07 December 2026 | Initial draft covering BR-001 to BR-019 based on Day 01 requirements discussions.                        |
| 0.2     | 09 December 2026 | Added BR-020 to BR-023 and updated cross-cutting rules, scope decisions and open implementation details. |

---
*WorkFlowX – Business Requirements Document. Requirements BR-001 to BR-023 have been documented; detailed design and acceptance criteria remain to be completed.*
