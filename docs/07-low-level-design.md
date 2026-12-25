
# QueueLess
## Low-Level Design (LLD)

### 1. Queue Engine

The queue engine manages customer entries, token generation, queue ordering and service status transitions.

### 2. Queue Entry Lifecycle

A queue entry follows these states:

WAITING → CALLED → SERVING → COMPLETED

Additional transitions:

WAITING → CANCELLED

CALLED → SKIPPED

SKIPPED → WAITING (only through an authorized staff action)

### 3. Token Generation

1. Customer requests to join a queue.
2. Backend validates the request.
3. Database transaction locks the relevant queue record.
4. System allocates the next token number.
5. Queue entry is created.
6. Transaction commits.
7. Customer receives the generated token.

Token numbers must be unique within their queue.

### 4. FIFO Queue Processing

1. Retrieve eligible WAITING entries.
2. Apply configured priority rules.
3. For equal priority, order by joined_at and token number.
4. Select the next eligible entry.
5. Atomically transition it to CALLED.
6. Reject competing attempts to call the same entry.

### 5. Counter Assignment

1. Identify available counters.
2. Check service compatibility.
3. Select an eligible counter.
4. Assign the customer.
5. Update counter availability after service completion.

### 6. Waiting-Time Prediction

Estimated waiting time depends on:

- Number of customers ahead.
- Active counters.
- Historical service duration.
- Service category.
- Staff availability.
- Current queue workload.

The prediction service returns an estimate and, when available, an uncertainty interval.

### 7. Concurrency Handling

Multiple customers or staff members may interact with a queue simultaneously.

To maintain consistency:

- Use database transactions.
- Use row-level locking where appropriate.
- Enforce unique database constraints.
- Use atomic status transitions.
- Support idempotency keys.
- Handle transaction retries safely.

### 8. Real-Time Updates

1. Queue operation commits to PostgreSQL.
2. An outbox event is stored in the same transaction.
3. Background worker processes the event.
4. Event is published through Redis.
5. WebSocket server distributes the update.
6. Connected clients refresh their queue state.

### 9. Failure Recovery

- PostgreSQL remains the source of truth.
- Failed background jobs are retried safely.
- Duplicate events are handled idempotently.
- Clients resynchronize after reconnection.
- Redis cache can be rebuilt from persistent data.

### 10. Design Principles

- Separation of concerns.
- Modular architecture.
- Database consistency.
- Idempotent operations.
- Secure tenant isolation.
- Testable business logic.
- Clear error handling.
