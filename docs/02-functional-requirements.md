
# QueueLess
## Functional Requirements Document (FRD)

### 1. User Authentication

FR-01: Users must be able to register and log in.

FR-02: The system must support Customer, Staff, Branch Admin and Organization Admin roles.

FR-03: Users must only access resources permitted by their roles.

FR-04: The system must support secure logout and token expiration.

### 2. Queue Management

FR-05: Customers must be able to join an available queue.

FR-06: The system must generate a unique token for every queue entry.

FR-07: Queue entries must follow FIFO order by default.

FR-08: Staff must be able to call the next eligible customer.

FR-09: Staff must be able to mark a customer as serving, completed or skipped.

FR-10: Customers must be able to cancel their queue entry.

FR-11: The system must prevent duplicate active queue entries for the same customer and service.

FR-12: The system must support multiple service counters.

### 3. Appointment Management

FR-13: Customers must be able to book appointments.

FR-14: Customers must be able to view their upcoming appointments.

FR-15: Customers must be able to reschedule or cancel appointments.

FR-16: The system must prevent conflicting appointments for the same staff member or resource.

FR-17: Staff must be able to view their assigned appointments.

### 4. Waiting-Time Prediction

FR-18: The system must estimate customer waiting time.

FR-19: Predictions must consider queue length, service duration and available counters.

FR-20: Predictions must update when relevant queue conditions change.

FR-21: The system must record actual waiting times for model evaluation.

### 5. Queue Optimization

FR-22: The system must support priority-based queue handling.

FR-23: The system must assign eligible customers to available counters.

FR-24: The system must prevent starvation of regular customers.

FR-25: Queue changes must preserve valid queue state and ordering rules.

### 6. Real-Time Communication

FR-26: Customers must receive live queue position updates.

FR-27: Staff must receive queue changes in real time.

FR-28: The system must recover client state after a temporary connection loss.

### 7. Analytics

FR-29: Administrators must view daily customer volume.

FR-30: Administrators must view average waiting and service times.

FR-31: Administrators must view counter utilization.

FR-32: Administrators must view peak-hour trends.

### 8. Multi-Tenant Management

FR-33: Organizations must be able to manage multiple branches.

FR-34: Administrators must manage branch staff and services.

FR-35: Data belonging to one organization must not be accessible to another organization.

### 9. Acceptance Criteria

- Every queue entry receives a unique token.
- Concurrent join requests must not generate duplicate token numbers.
- FIFO ordering must be maintained for customers with equal priority.
- Appointment conflicts must be rejected.
- Unauthorized users must not access restricted operations.
- Waiting-time predictions must be evaluated against actual observations.
- Reconnecting clients must receive the latest queue state.
- Tenant isolation must be verified through automated tests.
