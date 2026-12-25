
# QueueLess
## High-Level Design (HLD)

### 1. Architecture Overview

QueueLess follows a modular monolithic architecture with a separately deployable ML service.

The application consists of:

1. React frontend.
2. FastAPI backend.
3. PostgreSQL database.
4. Redis cache and messaging.
5. Python ML service.
6. Celery background workers.

### 2. Technology Responsibilities

| Component | Technology | Responsibility |
|---|---|---|
| Frontend | React + TypeScript | User interfaces |
| Backend | FastAPI | Business logic and REST APIs |
| Database | PostgreSQL | Persistent application data |
| ORM | SQLAlchemy | Database operations |
| Cache | Redis | Fast access to frequently used data |
| Real-time | WebSockets | Live queue updates |
| Background Jobs | Celery | Notifications and scheduled tasks |
| ML Service | Python + Scikit-learn | Predictions and anomaly detection |
| Frontend Styling | Tailwind CSS | Responsive UI |
| Deployment | Docker | Containerization |

### 3. System Architecture

```mermaid
flowchart TD
    A[Customer Dashboard]
    B[Staff Dashboard]
    C[Admin Dashboard]

    A --> D[React Frontend]
    B --> D
    C --> D

    D --> E[FastAPI Backend]

    E --> F[Authentication and Authorization]
    E --> G[Queue Management Module]
    E --> H[Appointment Module]
    E --> I[Analytics Module]

    G --> J[PostgreSQL]
    H --> J
    I --> J
    F --> J

    E --> K[Redis]
    K --> L[Celery Workers]

    E --> M[WebSocket Manager]
    M --> D

    E --> N[Python ML Service]
    N --> O[Prediction Models]
    
    L --> P[Notification Services]
```

### 4. Core Backend Modules

#### Authentication Module
- User registration and login.
- JWT authentication.
- Role-based authorization.

#### Queue Management Module
- Token generation.
- FIFO processing.
- Counter assignment.
- Queue state transitions.

#### Appointment Module
- Appointment booking.
- Availability validation.
- Rescheduling and cancellation.

#### Prediction Module
- Waiting-time prediction.
- No-show prediction.
- Congestion forecasting.

#### Analytics Module
- Queue performance.
- Staff utilization.
- Branch analytics.

### 5. Data Flow

#### Customer Joins Queue

1. Customer submits a queue request from React.
2. FastAPI receives the request.
3. Authentication and authorization are validated.
4. Queue service processes the request.
5. PostgreSQL stores the queue entry.
6. Redis and WebSocket infrastructure distribute updates.
7. Customer receives the updated queue position.

#### Waiting-Time Prediction

1. Backend collects relevant queue information.
2. Backend sends prediction features to the ML service.
3. ML service processes the features.
4. Model returns the predicted waiting time.
5. Backend returns the prediction to the frontend.

### 6. Architectural Decisions

- Use a modular monolith initially to simplify development and deployment.
- Keep ML inference in a separate service.
- Use PostgreSQL as the source of truth.
- Use Redis for caching and messaging.
- Use WebSockets for real-time communication.
- Use background workers for asynchronous operations.
- Maintain tenant isolation across organizations.

### 7. Reliability Considerations

- Database transactions for critical queue operations.
- Unique constraints for token generation.
- Idempotency for retryable requests.
- Reconnection and state synchronization for WebSockets.
- Retry mechanisms for background jobs.
- Database-backed recovery after Redis failures.

### 8. Future Scalability

The system should support:
- Multiple organizations and branches.
- Horizontal scaling of backend instances.
- Multiple WebSocket connections.
- Independent scaling of ML inference.
- Background worker scaling.
- Database indexing and query optimization.
