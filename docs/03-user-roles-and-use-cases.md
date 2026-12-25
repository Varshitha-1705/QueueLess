
# QueueLess
## User Roles and Use Case Specification

### 1. Actors

#### 1. Customer
- Register and log in.
- Browse available services.
- Book appointments.
- Join a virtual queue.
- View token number and queue position.
- Track estimated waiting time.
- Cancel or reschedule appointments.
- Receive queue notifications.

#### 2. Staff
- Log in to the staff dashboard.
- View assigned service queues.
- Call the next eligible customer.
- Start and complete service.
- Skip or mark a customer as absent.
- View appointment schedules.

#### 3. Branch Administrator
- Manage branch information.
- Add and manage staff.
- Configure services and counters.
- Monitor active queues.
- View branch analytics.
- Manage operational settings.

#### 4. Organization Administrator
- Manage multiple branches.
- Create and configure branches.
- Manage branch administrators.
- View organization-wide analytics.
- Monitor overall system performance.

### 2. Main Use Cases

| ID | Use Case | Actor |
|---|---|---|
| UC-01 | Register account | Customer |
| UC-02 | Log in | All users |
| UC-03 | Browse services | Customer |
| UC-04 | Book appointment | Customer |
| UC-05 | Join queue | Customer |
| UC-06 | Track queue status | Customer |
| UC-07 | Cancel queue entry | Customer |
| UC-08 | Call next customer | Staff |
| UC-09 | Complete service | Staff |
| UC-10 | Manage counters | Branch Admin |
| UC-11 | Manage staff | Branch Admin |
| UC-12 | View analytics | Branch Admin |
| UC-13 | Manage branches | Organization Admin |
| UC-14 | View waiting-time prediction | Customer / Staff |
| UC-15 | Monitor organization performance | Organization Admin |

### 3. Important User Workflows

#### Workflow A: Customer Joins a Queue

1. Customer logs in.
2. Selects a branch and service.
3. Requests to join the queue.
4. Backend validates eligibility.
5. System generates a unique token.
6. Customer receives queue position.
7. Customer tracks estimated waiting time.
8. Staff calls the customer.
9. Service is completed.
10. Queue status is updated.

#### Workflow B: Staff Serves a Customer

1. Staff logs in.
2. Opens assigned counter.
3. Views eligible queue entries.
4. Calls the next customer.
5. Customer status changes to CALLED.
6. Staff starts service.
7. Status changes to SERVING.
8. Staff completes service.
9. Status changes to COMPLETED.
10. System updates queue statistics.

#### Workflow C: Customer Books an Appointment

1. Customer selects a branch.
2. Selects a service.
3. Views available appointment slots.
4. Selects a date and time.
5. System validates availability.
6. Appointment is created.
7. Customer receives confirmation.

### 4. Important Business Rules

- A customer cannot have duplicate active entries for the same service queue.
- Every queue entry must have a unique token within its queue.
- Regular customers follow FIFO ordering.
- Priority handling must follow configured rules.
- Only authorized staff can operate assigned counters.
- Organizations must not access another organization's data.
- Completed queue entries cannot be called again.

### 5. Future Extensions

- Customer feedback and ratings.
- SMS and email notifications.
- Automated appointment reminders.
- Multi-language support.
- What-if queue simulation.
