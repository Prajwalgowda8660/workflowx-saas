# WorkFlowX – System Architecture Overview

**Document Status:** Proposed – Initial Design  
**Version:** 0.1  
**Last Updated:** 9 December 2026

## 1. Introduction

This document describes the initial system architecture of WorkFlowX, a multi-tenant SaaS business management platform.

The purpose of this architecture is to define how the frontend, backend, database and supporting services will work together.

The architecture is based on the initial business requirements BR-001 to BR-023.

This is a proposed design. Detailed technical decisions and implementation details will be finalized during subsequent system-design phases.

## 2. High-Level System Architecture

WorkFlowX will follow a client-server architecture.

The main components are:

1. Frontend – React.js and TypeScript.
2. Backend – Node.js and Express.js.
3. Database – PostgreSQL.
4. File Storage – Stores receipts and expense documents.
5. Email Service – Handles employee invitations and password-reset emails.
6. Background Jobs – Handles suitable asynchronous and scheduled tasks.
7. External Integrations – Payment services or other integrations, if required.

### 2.1 Request Flow

1. Users interact with the WorkFlowX frontend.
2. The frontend sends HTTP requests to the backend APIs.
3. The backend authenticates the user and checks permissions.
4. The backend identifies the user's organization.
5. The backend validates the request and applies business rules.
6. The backend accesses the database when required.
7. The backend returns a response to the frontend.
8. The frontend displays the result.

**Important:** The frontend does not directly access the database. The backend controls business decisions, authorization and database access.

## 3. Backend Architecture

The backend will be organized into separate layers to maintain clear responsibilities and make the application easier to maintain.

### 3.1 Proposed Backend Layers

**1. Routes**

- Define API endpoints.
- Direct incoming requests to the appropriate middleware and controller.
- Example: `POST /api/expenses`.

**2. Middleware**

- Authentication.
- Role-based authorization.
- Tenant identification.
- Request validation.
- Reject unauthorized or invalid requests before they reach business operations.

**3. Controllers**

- Handle HTTP requests and responses.
- Receive validated request information.
- Call the appropriate service.
- Return responses to the frontend.

**4. Services**

- Contain business logic and rules.
- Apply expense policies and spending limits.
- Handle budget checks.
- Manage approval workflows.
- Prevent employees from approving their own expenses.

**5. Repositories / Data Access**

- Handle database operations.
- Create, retrieve, update and query records.
- Communicate with PostgreSQL through the selected ORM.

**6. Database**

- Permanently stores WorkFlowX application records.

### 3.2 Supporting Backend Responsibilities

- Audit logging records important actions and changes.
- Centralized error handling manages application errors.
- Database transactions protect related operations from partial updates.

### 3.3 Proposed Backend Folder Structure

```text
backend/
└── src/
    ├── routes/
    ├── middleware/
    ├── controllers/
    ├── services/
    ├── repositories/
    ├── utils/
    ├── config/
    └── app.js
```

The exact folder structure will be refined during implementation.

## 4. Frontend Architecture

The frontend will use React.js and TypeScript.

Its responsibility is to display information and provide an interface through which users interact with WorkFlowX.

### 4.1 Main Frontend Responsibilities

**Components**
- Reusable buttons, forms, tables, navigation and status indicators.

**Pages**
- Login.
- Dashboard.
- My Expenses.
- Submit Expense.
- Approvals.
- Employees.
- Departments.
- Expense Policies.
- Budgets.
- Reports.
- Subscription Management.

**Routing**
- Manages navigation between application pages.
- Displays pages according to the user's role and permissions.

**State Management**
- Maintains relevant application information.
- Handles user session information, form state and loaded data.

**API Communication**
- Sends requests to backend APIs.
- Receives responses.
- Displays success messages, errors and updated information.

### 4.2 Proposed Frontend Folder Structure

```text
frontend/
└── src/
    ├── components/
    ├── pages/
    ├── layouts/
    ├── hooks/
    ├── services/
    ├── context/
    ├── routes/
    ├── types/
    ├── utils/
    ├── App.tsx
    └── main.tsx
```

The structure may be refined as the application develops.

## 5. Database Architecture

PostgreSQL is the proposed relational database for WorkFlowX.

The database will contain separate tables for organizations, users, employees, expenses, approvals, policies, budgets, payments and other application records.

### 5.1 Main Database Groups

**Organization and Account Management**
- organizations
- users
- employee_profiles
- departments
- invitations
- sessions

**Expense Management**
- expenses
- expense_categories
- expense_attachments
- expense_payments

**Approval Management**
- approval_steps

**Expense Policies and Spending Controls**
- expense_policies
- employee_policy_overrides
- spending_limits

**Budget Management**
- budgets

**Advance Management**
- expense_advances
- advance_reconciliations

**Subscription Management**
- plans
- subscriptions

**Security and Auditing**
- audit_logs
- login_attempts

This is an initial table inventory. Exact table boundaries and columns will be finalized during detailed database design.

### 5.2 Database Relationships

The initial conceptual relationships include:

- One organization has many users.
- One user may have one employee profile.
- One organization has many departments.
- One department has many employees.
- One employee can report to another employee.
- One employee can submit many expenses.
- One expense can have multiple approval steps.
- One expense can have multiple payment records.
- One expense can have multiple attachments.
- One organization can have multiple budgets.
- One plan can be associated with multiple organization subscriptions over time.

### 5.3 Primary Keys and Foreign Keys

- Every table will have an appropriate primary key.
- Foreign keys will establish relationships between tables.
- Database constraints will help prevent invalid relationships and duplicate records.

### 5.4 Multi-Tenant Database Design

WorkFlowX will use a shared application and shared database for multiple organizations.

Important principles:

- Every organization-owned business record must be associated with the correct organization.
- Organization identification will come from the authenticated user's account context.
- Users must not be able to select another organization's identity through frontend input.
- Backend queries must enforce tenant isolation.
- Cross-tenant access attempts must be rejected and recorded.
- Uploaded expense documents must follow the authorization rules of their associated records.

Having an organization ID in a table alone is not sufficient. Backend enforcement and appropriate database safeguards are also required.

## 6. Important Architectural Principles

### 6.1 Separation of Responsibilities

Frontend, backend, business logic and database access should have clearly defined responsibilities.

### 6.2 Backend Security

The backend must independently enforce authentication, authorization and business rules.

Frontend restrictions alone are not sufficient for security.

### 6.3 Tenant Isolation

One organization must never access another organization's private business records.

### 6.4 Data History

Important business actions and changes must preserve their history through appropriate records and audit logs.

### 6.5 Database Consistency

Related database operations should use transactions where necessary to avoid partially saved records.

### 6.6 Role-Based Access

Backend permissions will be enforced according to the user's assigned role and the applicable business requirements.

## 7. Supporting Services

The proposed architecture may include:

- File storage for receipts and expense documents.
- Email service for employee invitations and password resets.
- Background job processing for suitable asynchronous tasks.
- External payment integrations if required.

A dedicated notifications system, including an in-app notification center, push notifications and general notifications, is excluded from the initial release.

## 8. Proposed Technology Stack

| Component | Proposed Technology |
|---|---|
| Frontend | React.js |
| Frontend Language | TypeScript |
| Backend | Node.js |
| Backend Framework | Express.js |
| Database | PostgreSQL |
| ORM | Prisma |
| Authentication | JWT – subject to security design |
| Caching | Redis |
| Background Jobs | BullMQ |
| Testing | Jest and Supertest |
| API Documentation | Swagger / OpenAPI |

The technology stack is proposed and will be reviewed before implementation.

## 9. Remaining System Design Work

The following areas are not finalized yet:

1. Detailed backend architecture and module boundaries.
2. Detailed frontend architecture and state-management approach.
3. Complete database schema, including columns and data types.
4. Primary keys, foreign keys, indexes and constraints.
5. Complete entity relationship diagram.
6. API endpoint design.
7. Detailed expense submission and approval workflows.
8. Authentication, session and tenant-isolation implementation details.
9. File storage and external integration decisions.

## 10. Document Status

This document records the initial conceptual architecture discussed during WorkFlowX system design.

It will be updated as detailed technical decisions are made.

**Current Status:** Initial architecture documented. Detailed design is ongoing.
