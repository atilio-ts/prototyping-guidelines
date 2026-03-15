# Lovable Prompt Engineering Specification
## How to Write High-Quality Prompts to Bootstrap an Application

This document defines the **best practices, structure, and mindset** required to create effective prompts when building an application using Lovable.

The goal is to help Lovable:

- Understand the **product vision**
- Build the **correct architecture**
- Implement **clean, scalable code**
- Avoid **assumptions and silent errors**
- Produce **maintainable systems**

---

# Core Philosophy

## 1. Never Assume — Always Specify

A major source of bugs when working with APIs, edge functions, and integrations comes from **assuming the structure of data instead of verifying it**.

Golden rule:

> Never assume the structure of responses. Always verify the actual data shape before using it.

Best practices:

- Log external API responses
- Confirm schema structures
- Validate request methods
- Verify environment variables

This mindset prevents silent failures in integrations and distributed systems.

---

# The Lovable Prompt Framework

Every **high-quality Lovable prompt** should contain the following sections.

```
Context
Goal
System Architecture
Core Features
Database Design
Authentication
API Integrations
Edge Functions
UI/UX Requirements
Error Handling
Performance Requirements
Constraints
Expected Output
```

---

# 1. Context

Describe the **product and business purpose**.

### Example

```
You are helping me build a SaaS application.

The application helps content creators track brand sponsorship deals, payments, and deliverables.

Users should be able to manage deals, track contract status, and see analytics about revenue.
```

Include:

- Target users
- Problem being solved
- Product category

---

# 2. Goal

Clearly state **what you want Lovable to build**.

### Example

```
Build the initial version of this application with:

- Authentication
- Dashboard
- Deal management
- Revenue tracking
```

Avoid vague requests like:

```
Build a dashboard.
```

Instead say:

```
Build a dashboard that shows:

- Total revenue
- Deals in progress
- Deals completed
- Upcoming deliverables
```

---

# 3. System Architecture

Always define the **stack**.

Example:

```
Tech Stack:

Frontend:
- React
- TypeScript
- Tailwind

Backend:
- Supabase

Database:
- PostgreSQL (Supabase)

Authentication:
- Supabase Auth

Server logic:
- Supabase Edge Functions
```

This ensures Lovable builds **compatible components**.

---

# 4. Core Features

Break features into **explicit modules**.

Example:

```
Core Features:

1. Authentication
2. Dashboard
3. Deal Management
4. Revenue Tracking
5. Notifications
6. Analytics
```

Then expand each.

Example:

```
Deal Management

Users should be able to:

- Create a deal
- Edit a deal
- Delete a deal
- Track deliverables
- Track payment status
```

---

# 5. Database Design

Define the **database schema early**.

Example:

```
Tables:

users
- id
- email
- created_at

deals
- id
- user_id
- brand_name
- deal_value
- payment_status
- deliverable_due_date
- created_at
```

Always specify:

- Primary keys
- Relationships
- Foreign keys

Example:

```
Relationship:

deals.user_id -> users.id
```

---

# 6. Authentication

Specify the **auth model**.

Example:

```
Authentication Requirements:

- Supabase Auth
- Email/password login
- Protected routes
- User-specific data access
```

Also define **security rules**.

Example:

```
Each user can only access their own deals.
```

---

# 7. API Integrations

If the app uses external APIs, specify:

```
API
Authentication method
Response structure
Rate limits
Error handling
```

Example:

```
Integration:

Stripe API

Purpose:
Handle subscription billing.

Requirements:

- Create subscription
- Handle webhooks
- Track billing status
```

Always log responses before parsing them to avoid incorrect assumptions.

---

# 8. Edge Functions

Describe backend logic handled by **Supabase Edge Functions**.

Example:

```
Edge Function: create-deal

Responsibilities:

- Validate request body
- Insert deal into database
- Return created deal
```

Add logging:

```
console.log("Incoming request", body)
```

---

# 9. UI / UX Requirements

Define the **design system and layout**.

Example:

```
UI Requirements:

- Clean SaaS dashboard
- Sidebar navigation
- Responsive layout
- Dark mode support
```

Pages:

```
/login
/dashboard
/deals
/settings
```

---

# 10. Error Handling

Specify how errors should be handled.

Examples:

```
Error Handling Rules:

- All API calls must have try/catch
- Log errors clearly
- Show user-friendly messages
- Prevent silent failures
```

---

# 11. Performance Requirements

Define performance expectations.

Example:

```
Performance Requirements:

- Avoid unnecessary re-renders
- Use React Query caching
- Paginate large lists
- Avoid N+1 database queries
```

---

# 12. Constraints

Define development constraints.

Examples:

```
Constraints:

- Use TypeScript
- Maintain type safety
- No use of "any"
- Follow clean component architecture
```

---

# 13. Expected Output

Tell Lovable **how to respond**.

Example:

```
When implementing:

1. First explain the architecture.
2. Then show the database schema.
3. Then implement the backend.
4. Then implement the frontend components.
```

This prevents chaotic responses.

---

# Example of a Complete Lovable Prompt

```
You are helping me build a SaaS application.

Context:
The application helps creators manage brand sponsorship deals.

Goal:
Build the MVP.

Tech Stack:

Frontend
React
TypeScript
Tailwind

Backend
Supabase

Core Features

Authentication
Deal management
Revenue dashboard

Database Tables

users
deals
payments

Requirements:

Users can:

Create deals
Track payment status
View revenue analytics

UI Pages

/login
/dashboard
/deals

Use Supabase Auth and Row Level Security.

Each user can only access their own deals.

Edge Functions should validate inputs before writing to the database.

Use React Query for data fetching.

Explain architecture before writing code.
```

---

# Debugging Mindset

When something breaks:

1. Reproduce the issue
2. Check logs
3. Inspect API responses
4. Verify database state
5. Confirm data flow

The process should follow a **scientific method**:

```
Observe
Hypothesize
Test
Analyze
Conclude
```

---

# Prompt Optimization Tips

## Use Explicit Instructions

Bad:

```
Build a dashboard.
```

Good:

```
Build a dashboard that shows:

- Total revenue
- Active deals
- Completed deals
- Monthly growth
```

---

## Avoid Mental Shortcuts

Never assume:

- API responses
- database shapes
- environment variables

Instead verify them first.

---

# Final Rule

The quality of the output depends on the **clarity of the prompt**.

Clear prompt → predictable system.

Vague prompt → unstable system.

---

# Summary

To bootstrap an application with Lovable:

1. Define the product clearly
2. Specify architecture
3. Define the database
4. Describe features explicitly
5. Specify integrations
6. Design UI structure
7. Define constraints
8. Specify output expectations

Good prompts create **predictable systems**.

Poor prompts create **fragile software**.