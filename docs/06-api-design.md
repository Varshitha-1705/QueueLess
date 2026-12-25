
# QueueLess
## API Design Document

### 1. API Standards

- Base URL: /api/v1
- Communication: HTTP/HTTPS
- Data format: JSON
- Authentication: JWT Bearer Token
- API architecture: REST
- API documentation: OpenAPI / Swagger

### 2. Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /auth/register | Register a user |
| POST | /auth/login | Authenticate user |
| POST | /auth/refresh | Refresh access token |
| POST | /auth/logout | Log out user |
| GET | /auth/me | Get current user |

### 3. Organization APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /organizations | Create organization |
| GET | /organizations | List accessible organizations |
| GET | /organizations/{id} | Get organization details |
| PATCH | /organizations/{id} | Update organization |

### 4. Branch APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /branches | Create branch |
| GET | /branches | List branches |
| GET | /branches/{id} | Get branch details |
| PATCH | /branches/{id} | Update branch |

### 5. Service and Counter APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /branches/{id}/services | Create service |
| GET | /branches/{id}/services | List services |
| POST | /branches/{id}/counters | Create counter |
| GET | /branches/{id}/counters | List counters |
| PATCH | /counters/{id} | Update counter |

### 6. Queue APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /queues | Create queue |
| GET | /queues | List queues |
| GET | /queues/{id} | Get queue details |
| POST | /queues/{id}/join | Join queue |
| GET | /queues/{id}/status | Get queue status |
| POST | /queues/{id}/leave | Leave queue |
| POST | /queues/{id}/call-next | Call next customer |
| PATCH | /queue-entries/{id}/status | Update queue entry status |

### 7. Appointment APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /appointments | Book appointment |
| GET | /appointments | List appointments |
| GET | /appointments/{id} | Get appointment details |
| PATCH | /appointments/{id} | Reschedule appointment |
| POST | /appointments/{id}/cancel | Cancel appointment |

### 8. Prediction APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /predictions/queue/{id} | Predict queue waiting time |
| GET | /predictions/entry/{id} | Predict individual waiting time |
| GET | /predictions/congestion/{id} | Predict queue congestion |
| GET | /predictions/no-show/{id} | Predict appointment no-show risk |

### 9. Analytics APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /analytics/overview | Dashboard summary |
| GET | /analytics/waiting-times | Waiting-time statistics |
| GET | /analytics/peak-hours | Peak-hour analysis |
| GET | /analytics/counters | Counter utilization |

### 10. Example API Request

Endpoint:

POST /api/v1/queues/{queue_id}/join

Request body:

{
  "service_id": "service-uuid",
  "idempotency_key": "unique-request-key"
}

Example successful response:

{
  "queue_entry_id": "entry-uuid",
  "token_number": 24,
  "status": "WAITING",
  "position": 8
}

### 11. HTTP Status Codes

- 200: Successful request.
- 201: Resource created.
- 400: Invalid request.
- 401: Authentication required.
- 403: Permission denied.
- 404: Resource not found.
- 409: Resource conflict.
- 422: Validation error.
- 500: Internal server error.

### 12. API Security

- Validate all incoming requests.
- Require authentication for protected endpoints.
- Enforce role-based authorization.
- Validate organization and branch access.
- Use idempotency keys for retryable critical operations.
- Never expose password hashes or sensitive information.
- Apply rate limiting to sensitive endpoints.

### 13. API Versioning

All initial endpoints use the /api/v1 prefix.

Future breaking API changes will be introduced through a new version.
