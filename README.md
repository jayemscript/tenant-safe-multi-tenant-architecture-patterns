# Tenant-Safe Multi-Tenant Architecture Patterns

A practical guide for building secure multi-tenant backend systems with strict data isolation, membership validation, and consistent tenant-scoped data access.

This document focuses on backend architecture patterns commonly used in SaaS systems such as inventory management, POS systems, and workflow-based business applications.

---

# 1. Overview

Multi-tenant architecture allows a single application instance to serve multiple independent customers (tenants) while keeping their data isolated.

Each tenant represents a logical boundary within the system where users, data, and operations are scoped.

---

# 2. Core Concept Model

## Entities

* User: Represents an individual account identity
* Tenant: Represents a company, organization, or workspace
* Membership: Defines relationship between user and tenant
* tenant_id: Primary isolation key for all tenant-owned data

## Relationship

* A tenant has many users through membership
* A user can belong to one or multiple tenants depending on design
* All business data is always scoped by tenant_id

---

# 3. When to Use This Architecture

Use multi-tenant architecture when:

* A single application serves multiple companies
* Data must be isolated between customers
* Subscription-based SaaS model is required
* Shared infrastructure is desired

Do not use when:

* Application is single-user only
* Each client has fully isolated deployment

---

# 4. Request Lifecycle (Tenant-Safe Pipeline)

Every request must follow this flow:

1. Authentication

   * Validate user identity
   * Confirm session or JWT validity

2. Tenant Resolution

   * Determine active tenant from request context (JWT, system key, or header)

3. Membership Validation

   * Verify user belongs to resolved tenant

4. Tenant Context Propagation

   * Attach tenant_id to request context for downstream use

5. Data Access Execution

   * Perform database operations scoped by tenant_id

---

# 5. Database Design Rules

## Required Fields in Tenant-Owned Tables

Every business table must include:

* tenant_id (required)
* created_by
* updated_by
* created_at
* updated_at

## Example Table

categories:

* id
* tenant_id
* name
* description
* created_by
* updated_by
* created_at
* updated_at

---

# 6. Tenant Membership Design

## Purpose

Defines whether a user has access to a tenant.

## Table Structure

tenant_members:

* id
* tenant_id
* user_id
* role
* status
* created_at

## Role Examples

* admin
* member
* viewer

---

# 7. Tenant Guard Logic

The tenant guard is responsible for:

* Extracting tenant context
* Validating user identity
* Checking membership existence
* Blocking unauthorized access

Validation rule:

user is allowed if:

* user exists
* tenant exists
* membership exists between user and tenant

---

# 8. Data Access Rules

## Read Operations

All queries must include tenant filtering:

SELECT * FROM table WHERE tenant_id = current_tenant

## Write Operations

All inserts and updates must enforce tenant ownership:

* tenant_id must come from server context
* never from client input

---

# 9. Scoped Uniqueness Rules

Uniqueness must be enforced per tenant:

UNIQUE (tenant_id, inventory_no)

This ensures that different tenants can use the same business identifiers without conflict.

---

# 10. Cross-Tenant Protection

The system must prevent:

* Accessing records from another tenant via direct ID guessing
* Missing tenant filters in queries
* Unauthorized data modifications

Every data access must validate tenant ownership.

---

# 11. Background Job Rules

Async jobs must:

* Include tenant_id explicitly
* Never rely on request context
* Process data per tenant

---

# 12. Audit Logging

All actions must be logged with:

* tenant_id
* user_id
* action type
* target entity
* before state
* after state

This ensures traceability per tenant.

---

# 13. Performance Considerations

* Index all tenant_id columns
* Use composite indexes where needed
* Implement pagination for large datasets
* Avoid full-table scans across tenants

---

# 14. Common Mistakes

* Missing tenant_id in queries
* Trusting client-provided tenant identifiers
* Not enforcing membership checks
* Global uniqueness constraints on business fields
* Background jobs without tenant context

---

# 15. Security Principle

Tenant isolation is not optional. It must be enforced at:

* Request layer (guards)
* Service layer
* Database layer (constraints)

---

# 16. Summary

Multi-tenant architecture requires strict enforcement of tenant context across all layers of the system. Every request must be scoped to a validated tenant, and all data operations must respect
