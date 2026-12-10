# WorkFlowX – Database Design

**Status:** Draft – In Progress  
**Version:** 0.1  
**Purpose:** Document the proposed database entities, columns, relationships, and business rules for WorkFlowX.

## 1. Database Overview

WorkFlowX will use PostgreSQL as its relational database.

The database will store:
- Organization and user information.
- Employee and department details.
- Authentication and account-management records.
- Expense requests and supporting documents.
- Expense approvals and payments.
- Spending policies and limits.
- Department budgets.
- Expense advances and reconciliations.
- Subscription information.
- Audit and security records.

### Multi-Tenant Database Design

WorkFlowX supports multiple organizations using one hosted application.

Every organization-owned business record must be associated with an `organization_id`.

**Example:**
- ABC Technologies – ORG001
- XYZ Solutions – ORG002

Users from ABC Technologies must never access XYZ Solutions' business data.

The backend must enforce tenant isolation. Having an `organization_id` column alone is not sufficient.

---

## 2. Organization and User Management

### 2.1 Organizations (`organizations`)

Stores information about registered organizations.

| Column | Purpose |
|---|---|
| organization_id | Unique organization ID |
| organization_name | Organization name |
| status | Organization status |
| created_at | Creation timestamp |
| updated_at | Last modification timestamp |

### 2.2 Users (`users`)

Stores application login and account information.

| Column | Purpose |
|---|---|
| user_id | Unique user ID |
| organization_id | Associated organization |
| full_name | User's name |
| email | Registered email |
| password_hash | Securely hashed password |
| role | Assigned application role |
| account_status | Account status |
| created_at | Creation timestamp |
| updated_at | Last modification timestamp |

**Important decisions:**
- Store password hashes, never plaintext passwords.
- Use an appropriate password-hashing algorithm such as Argon2id.
- One user has one role within an organization.
- The six roles are Platform Admin, Organization Admin, Finance Head, Finance User, Manager and Employee.
- Platform Admin is managed separately at platform level. Its exact database representation is still to be finalized.

### 2.3 Employee Profiles (`employee_profiles`)

Separates employee employment information from login credentials.

| Column | Purpose |
|---|---|
| employee_profile_id | Unique employee profile ID |
| user_id | Associated user account |
| organization_id | Associated organization |
| employee_code | Employee identification code |
| department_id | Employee's department |
| reporting_manager_id | Employee's reporting manager |
| designation | Job designation |
| date_of_joining | Joining date |
| created_at | Creation timestamp |
| updated_at | Last modification timestamp |

**Relationships:**
- One user can have one employee profile.
- One department can have many employees.
- One manager can have many direct reports.
- An employee has one primary reporting manager initially.

The `user_id` in employee profiles must be unique.

### 2.4 Departments (`departments`)

Stores organization-specific departments.

| Column | Purpose |
|---|---|
| department_id | Unique department ID |
| organization_id | Associated organization |
| department_name | Department name |
| description | Department description |
| status | Active or Inactive |
| created_at | Creation timestamp |
| updated_at | Last modification timestamp |

**Business rules:**
- One department can have multiple employees.
- An employee belongs to one department at a time.
- Employees cannot be assigned to departments belonging to another organization.
- Deactivating a department must not delete employees or historical transactions.
- Employees may be transferred to another active department.

---

## 3. Account Management

### 3.1 Invitations (`invitations`)

Stores employee invitation records.

| Column | Purpose |
|---|---|
| invitation_id | Unique invitation ID |
| organization_id | Associated organization |
| user_id | Invited user |
| invited_by | User who sent the invitation |
| invitation_token_hash | Securely stored token hash |
| expires_at | Invitation expiry time |
| accepted_at | Invitation acceptance time |
| status | Pending, Accepted, Expired or Revoked |
| created_at | Creation timestamp |

**Business rules:**
- Invitations expire after a defined period.
- Each invitation can be accepted only once.
- Resending an invitation invalidates the previous invitation.
- Expired invitation records remain available for history.
- Employees cannot log in before accepting their invitation and creating a password.

### 3.2 Sessions (`sessions`)

Tracks authenticated user sessions across devices.

| Column | Purpose |
|---|---|
| session_id | Unique session ID |
| user_id | Associated user |
| organization_id | Associated organization |
| token_hash | Stored session-token hash |
| created_at | Session creation time |
| last_activity_at | Last recorded activity |
| expires_at | Session expiry time |
| revoked_at | Session revocation time |

**Business rules:**
- Multiple active sessions across devices are allowed.
- Sessions expire after 30 minutes of inactivity.
- Users can log out from all devices.
- Role changes invalidate all active sessions.
- Expired and revoked sessions cannot access protected resources.

The final session and token implementation will be decided during authentication design.

### 3.3 Login Attempts (`login_attempts`)

Records login attempts for security monitoring.

| Column | Purpose |
|---|---|
| login_attempt_id | Unique attempt ID |
| user_id | Identified user, if available |
| email_attempted | Email entered during login |
| ip_address | Source IP address |
| success | Whether authentication succeeded |
| attempted_at | Attempt timestamp |

**Business rules:**
- Five consecutive failed login attempts trigger a 15-minute lockout.
- A successful login resets the consecutive failure counter.
- Previous failed-attempt records must not be deleted when the counter resets.
- Passwords entered by users must never be stored.
- Generic login errors must avoid revealing whether an account exists.

The final method of storing and managing the current lockout state is pending.

---

## 4. Expense Management

### 4.1 Expenses (`expenses`)

Stores employee expense requests.

| Column | Purpose |
|---|---|
| expense_id | Unique expense ID |
| organization_id | Associated organization |
| employee_id | Employee who submitted the expense |
| department_id | Department at submission time |
| category_id | Selected expense category |
| amount | Claimed amount |
| expense_date | Date the expense occurred |
| description | Expense explanation |
| status | Current expense status |
| rejection_reason | Rejection explanation, if applicable |
| cancelled_at | Cancellation timestamp |
| cancelled_by | User who cancelled the expense |
| submitted_at | Submission timestamp |
| created_at | Creation timestamp |
| updated_at | Last modification timestamp |

**Business rules:**
- Every expense belongs to one organization.
- Employees can submit actual expense requests.
- The department at submission must be preserved for historical reporting.
- Expense history must remain available after employee or department changes.
- Rejected expenses can be corrected and resubmitted.
- Resubmission must preserve earlier rejection and approval history.
- Employees can cancel expenses only while they are Pending Approval.
- Expense cancellation must retain the original record.

Proposed expense statuses include Draft, Pending Approval, Approved, Rejected, Cancelled, Partially Paid and Paid. The exact status model will be refined.

### 4.2 Expense Categories (`expense_categories`)

Stores organization-specific expense categories.

| Column | Purpose |
|---|---|
| category_id | Unique category ID |
| organization_id | Associated organization |
| category_name | Category name |
| description | Category description |
| status | Active or Inactive |
| created_at | Creation timestamp |
| updated_at | Last modification timestamp |

Examples:
- Travel
- Food
- Accommodation
- Equipment

**Business rules:**
- Each organization manages its own categories.
- Inactive categories cannot be selected for new expenses.
- Historical expenses under inactive categories remain available in reports.
- Categories must not be permanently deleted when historical records depend on them.

### 4.3 Expense Attachments (`expense_attachments`)

Stores references and metadata for uploaded receipts and supporting documents.

| Column | Purpose |
|---|---|
| attachment_id | Unique attachment ID |
| expense_id | Associated expense |
| organization_id | Associated organization |
| file_name | Original file name |
| file_path | File storage reference |
| file_type | File type |
| uploaded_by | User who uploaded the file |
| uploaded_at | Upload timestamp |

**Business rules:**
- One expense can have multiple attachments.
- Files are stored separately from the database.
- The database stores file references and metadata.
- Backend authorization must protect access to files.
- Changing a file ID or URL must not bypass access restrictions.

### 4.4 Expense Payments (`expense_payments`)

Stores individual payments made against approved expenses.

| Column | Purpose |
|---|---|
| payment_id | Unique payment ID |
| organization_id | Associated organization |
| expense_id | Related expense |
| amount | Amount paid in this transaction |
| payment_date | Payment date |
| payment_method | Payment method |
| transaction_reference | Payment transaction reference |
| recorded_by | User who recorded the payment |
| created_at | Creation timestamp |

**Business rules:**
- One expense can have multiple payment records.
- Full and partial payments are supported.
- Approval and payment are separate activities.
- Total recorded payments must not exceed the approved amount.
- Expense becomes Paid only when the full approved amount is paid.
- Partial payments must be represented as Partially Paid.

---

## 5. Approval Management

### 5.1 Approval Steps (`approval_steps`)

Stores the approval stages and decisions associated with expenses.

| Column | Purpose |
|---|---|
| approval_step_id | Unique approval-step ID |
| organization_id | Associated organization |
| expense_id | Related expense |
| approver_user_id | Assigned approver |
| approval_level | Manager or Finance stage |
| status | Pending, Approved or Rejected |
| comments | Approver remarks |
| decided_at | Decision timestamp |
| created_at | Creation timestamp |

**Business rules:**
- Normal approval flow: Employee → Reporting Manager → Finance.
- Managers and Finance users have approval responsibilities.
- Users cannot approve their own expenses.
- A manager rejection ends the current approval process.
- Every approval decision must be preserved.
- Historical approver identity must not change when an employee changes managers.
- Deactivated approvers must remain identifiable in historical records.

The exact structure for handling multiple approval rounds after rejection and resubmission requires further design.

---

## 6. Spending Policies and Limits

### 6.1 Expense Policies (`expense_policies`)

Stores organization-wide default expense policies.

| Column | Purpose |
|---|---|
| policy_id | Unique policy ID |
| organization_id | Associated organization |
| category_id | Related expense category |
| policy_name | Policy name |
| maximum_amount | Default allowed amount |
| status | Active or Inactive |
| created_by | Admin who created the policy |
| created_at | Creation timestamp |
| updated_at | Last modification timestamp |

**Business rules:**
- Organization Admin manages expense policies.
- Finance Head can review and recommend changes but cannot edit policies.
- Employees can view their applicable limits.
- Expenses exceeding limits require justification and review.
- Policy changes must be recorded in audit logs.

### 6.2 Employee Policy Overrides (`employee_policy_overrides`)

Stores employee-specific policy exceptions.

| Column | Purpose |
|---|---|
| override_id | Unique override ID |
| organization_id | Associated organization |
| employee_id | Employee receiving the override |
| policy_id | Policy being overridden |
| override_amount | Individual allowed amount |
| created_by | Admin who created the override |
| created_at | Creation timestamp |
| updated_at | Last modification timestamp |

**Business rules:**
- Individual limits replace default policy limits.
- They must not be added to organization-wide default limits.
- An employee's override must not affect other employees.

### 6.3 Spending Limits (`spending_limits`)

Stores spending-control rules.

| Column | Purpose |
|---|---|
| spending_limit_id | Unique spending-limit ID |
| organization_id | Associated organization |
| policy_id | Related expense policy |
| limit_type | Individual or Period-based |
| limit_amount | Maximum allowed amount |
| period_type | Monthly or Quarterly |
| created_at | Creation timestamp |
| updated_at | Last modification timestamp |

**Business rules:**
- Support individual expense limits.
- Support monthly and quarterly cumulative limits.
- Pending and approved commitments count toward cumulative limits.
- Rejected expenses do not count.
- Cancelled or reversed approved expenses must be adjusted.
- Approved commitments and actual payments must be tracked separately.

The final relationship between default limits, employee overrides and spending-limit records is pending refinement.

---

## 7. Budget Management

### 7.1 Budgets (`budgets`)

Stores department-level budget allocations.

| Column | Purpose |
|---|---|
| budget_id | Unique budget ID |
| organization_id | Associated organization |
| department_id | Department receiving the budget |
| budget_name | Budget name |
| allocated_amount | Total allocated amount |
| period_type | Monthly or Quarterly |
| start_date | Budget period start |
| end_date | Budget period end |
| status | Active or Inactive |
| created_by | Admin who created the budget |
| created_at | Creation timestamp |
| updated_at | Last modification timestamp |

**Business rules:**
- Organization Admin manages department budgets.
- Track allocated amounts, approved expenses, pending commitments, payments and remaining budget.
- Budget warnings are proposed at 80%, 100% and above.
- Exceeding the budget requires justification and additional authorization.
- Finance Head is the primary approver for budget exceptions.
- Organization Admin can override an exception with an audit record.

---

## 8. Expense Advances

### 8.1 Expense Advances (`expense_advances`)

Stores advance requests made before business expenses occur.

| Column | Purpose |
|---|---|
| advance_id | Unique advance ID |
| organization_id | Associated organization |
| employee_id | Employee requesting the advance |
| requested_amount | Requested amount |
| approved_amount | Approved amount |
| purpose | Reason for requesting the advance |
| trip_start_date | Trip starting date |
| trip_end_date | Trip ending date |
| status | Advance status |
| requested_at | Request timestamp |
| created_at | Creation timestamp |
| updated_at | Last modification timestamp |

**Business rules:**
- Employees can request advances before business trips.
- Advances are separate from normal expense reimbursements.
- An approved advance is not automatically an expense.
- After the trip, employees must reconcile the advance.

### 8.2 Advance Reconciliations (`advance_reconciliations`)

**Status: Pending Design**

This entity will record how employees settle advances after completing their trips.

Example:

- Advance received: ₹15,000
- Actual expenses: ₹12,000
- Unused amount: ₹3,000

The reconciliation structure, proposed columns and settlement rules will be designed in the next database-design session.

---

## 9. Entities Yet to Be Designed

The following entities remain in our initial inventory:

| Entity | Purpose |
|---|---|
| Audit Logs (`audit_logs`) | Records important user and system actions |
| Plans (`plans`) | Stores subscription plans and their limits |
| Subscriptions (`subscriptions`) | Tracks organization subscriptions |

Their columns, relationships and business rules will be added in subsequent sessions.

---

## 10. Important Database Design Principles

1. **Tenant isolation:** Organization-owned records must remain isolated.
2. **Historical preservation:** Important business records must not be deleted just because an employee, department, category or approver becomes inactive.
3. **Referential integrity:** Foreign keys and database constraints must protect relationships.
4. **Role-based authorization:** Backend permissions must be enforced for every protected operation.
5. **Auditability:** Important changes and decisions must be traceable.
6. **Data consistency:** Related database operations must use transactions where appropriate.
7. **Secure file storage:** Receipts and documents must be protected through backend authorization.
8. **Historical reporting:** Changes to current employee details must not incorrectly alter historical transactions.

## 11. Current Design Status

This document represents the conceptual database design discussed so far. It is not the final database schema.

The following work remains:
- Complete all remaining entities.
- Finalize relationships and cardinalities.
- Review every proposed column.
- Define data types, primary keys and foreign keys.
- Define unique constraints, indexes and validation rules.
- Resolve platform-level user representation.
- Design the complete ER diagram.
- Review the schema against all approved business requirements.

**Next session:** Continue with Advance Reconciliations and complete the remaining database entities.
