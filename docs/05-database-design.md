
# QueueLess
## Database Design

### 1. Database Overview

QueueLess uses PostgreSQL as its primary relational database.

The database stores users, organizations, branches, services, staff, counters, queues, queue entries and appointments.

### 2. Main Entities

#### 1. Organizations
Stores organization information.

- id (PK)
- name
- email
- created_at

#### 2. Branches
Stores individual organization branches.

- id (PK)
- organization_id (FK)
- name
- address
- created_at

#### 3. Users
Stores customer and administrative user accounts.

- id (PK)
- name
- email (UNIQUE)
- password_hash
- role
- created_at

#### 4. Staff
Stores staff-specific information.

- id (PK)
- user_id (FK)
- branch_id (FK)
- is_active

#### 5. Services
Stores services offered by each branch.

- id (PK)
- branch_id (FK)
- name
- average_service_duration
- is_active

#### 6. Counters
Stores service counters.

- id (PK)
- branch_id (FK)
- service_id (FK)
- name
- status

#### 7. Queues
Stores queue configurations.

- id (PK)
- branch_id (FK)
- service_id (FK)
- queue_date
- status
- created_at

#### 8. Queue Entries
Stores individual customer queue tokens.

- id (PK)
- queue_id (FK)
- customer_id (FK)
- token_number
- priority
- status
- joined_at
- called_at
- service_started_at
- completed_at

#### 9. Appointments
Stores customer appointments.

- id (PK)
- customer_id (FK)
- branch_id (FK)
- service_id (FK)
- staff_id (FK, nullable)
- appointment_time
- status
- created_at

#### 10. Queue Events
Stores important queue state changes for auditing and analysis.

- id (PK)
- queue_entry_id (FK)
- event_type
- created_at
- metadata

### 3. Entity Relationships

- One organization can have multiple branches.
- One branch can have multiple staff members.
- One branch can offer multiple services.
- One branch can have multiple counters.
- One service can have multiple queues over time.
- One queue can contain multiple queue entries.
- One customer can have multiple queue entries over time.
- One customer can book multiple appointments.
- One queue entry can have multiple queue events.

### 4. ER Diagram

```mermaid
erDiagram
    ORGANIZATIONS ||--o{ BRANCHES : owns
    BRANCHES ||--o{ STAFF : employs
    USERS ||--o| STAFF : has
    BRANCHES ||--o{ SERVICES : offers
    BRANCHES ||--o{ COUNTERS : contains
    SERVICES ||--o{ COUNTERS : serves
    BRANCHES ||--o{ QUEUES : maintains
    SERVICES ||--o{ QUEUES : uses
    QUEUES ||--o{ QUEUE_ENTRIES : contains
    USERS ||--o{ QUEUE_ENTRIES : joins
    USERS ||--o{ APPOINTMENTS : books
    BRANCHES ||--o{ APPOINTMENTS : receives
    SERVICES ||--o{ APPOINTMENTS : provides
    STAFF ||--o{ APPOINTMENTS : handles
    QUEUE_ENTRIES ||--o{ QUEUE_EVENTS : generates
```

### 5. Important Database Constraints

- Every table must have a primary key.
- Foreign keys must maintain referential integrity.
- User email addresses must be unique.
- Token numbers must be unique within a queue.
- A customer must not have duplicate active entries in the same queue.
- Appointment conflicts must be prevented.
- Organization and branch data must be properly isolated.
- Critical queue operations must use database transactions.

### 6. Important Indexes

Potential indexes:

- users(email)
- branches(organization_id)
- services(branch_id)
- queues(branch_id, queue_date)
- queue_entries(queue_id, status)
- queue_entries(customer_id, status)
- appointments(staff_id, appointment_time)
- appointments(branch_id, appointment_time)

### 7. Database Design Decisions

- Use UUID primary keys for distributed-friendly identifiers.
- Use foreign keys to maintain relationships.
- Store timestamps consistently in UTC.
- Use database transactions for queue operations.
- Use constraints to prevent duplicate records.
- Use migrations to manage schema changes.
- Use organization-aware queries to enforce tenant isolation.
