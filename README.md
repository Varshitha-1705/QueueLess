<h1 align="center">QueueLess — Predict. Optimize. Orchestrate.</h1>

<p align="center">
  <strong>AI-Powered Real-Time Queue Intelligence & Appointment Orchestration Platform</strong>
</p>

<p align="center">
  An intelligent queue management platform that predicts waiting times, optimizes service allocation, forecasts congestion, and synchronizes customer experiences in real time.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/AI%2FML-XGBoost%20%7C%20Scikit--learn-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Infrastructure-Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
</p>

---

## Contents

1. [Overview](#overview)
2. [Problem Statement](#problem-statement)
3. [Features](#features)
4. [System Architecture](#system-architecture)
5. [Tech Stack](#tech-stack)
6. [AI/ML Intelligence Engine](#aiml-intelligence-engine)
7. [Project Structure](#project-structure)
8. [Getting Started](#getting-started)
9. [Configuration](#configuration)
10. [API Overview](#api-overview)
11. [Database and System Design](#database-and-system-design)
12. [Testing and Quality Engineering](#testing-and-quality-engineering)
13. [Performance and Observability](#performance-and-observability)
14. [Development Roadmap](#development-roadmap)

---

## Overview

QueueLess is an AI-powered, real-time queue intelligence and appointment orchestration platform designed to improve how organizations manage customer flow, appointments, service availability, and operational efficiency.

Traditional queue management systems primarily rely on fixed FIFO (First In, First Out) ordering and basic token generation.

QueueLess goes beyond conventional queue management by combining real-time distributed systems, machine learning, intelligent scheduling, and predictive analytics.

The platform aims to help organizations:

- Manage virtual queues and appointments.
- Predict individual customer waiting times.
- Optimize service counter and staff allocation.
- Detect unusual delays and queue congestion.
- Forecast future service demand.
- Maintain fair and consistent queue scheduling.
- Provide real-time updates to customers and staff.

**The core idea:** Instead of simply showing customers how many people are ahead of them, QueueFlow predicts how long they will actually wait and helps organizations make smarter operational decisions.

## Problem Statement

Traditional queue systems struggle with unpredictable customer arrivals, varying service durations, appointment cancellations, no-shows, changing staff availability, and sudden demand spikes.

These limitations lead to:

- Unpredictable waiting times.
- Inefficient utilization of service counters.
- Overcrowding during peak hours.
- Poor appointment scheduling.
- Limited operational visibility.
- Delayed responses to unexpected congestion.

QueueFlow addresses these challenges through an intelligent queue orchestration engine that combines predictive machine learning models with real-time queue processing and scheduling algorithms.

## Features

| Module | Capabilities |
|---|---|
| **Smart Queue Management** | Virtual token generation, FIFO processing, live queue tracking, cancellation and no-show handling |
| **Appointment Management** | Appointment booking, rescheduling, availability management and conflict prevention |
| **AI Waiting-Time Prediction** | ML-based waiting-time estimation, dynamic prediction updates and prediction intervals |
| **Intelligent Scheduling** | Automatic counter assignment, priority scheduling, fairness and starvation prevention |
| **Congestion Forecasting** | Predict future queue load and identify overloaded departments |
| **Anomaly Detection** | Identify unusual service durations, operational delays and abnormal queue behaviour |
| **Multi-Tenant Administration** | Organization management, branch management, staff roles and tenant isolation |
| **Predictive Analytics** | Peak-hour forecasting, staff utilization, service performance and operational reports |
| **Real-Time Communication** | WebSocket-based updates, live notifications and queue synchronization |

## System Architecture

QueueLess is designed around a modular monolith architecture with independently deployable ML services and asynchronous background workers.

```text
                  CUSTOMER / STAFF / ADMIN
                            |
                            v
                 React + TypeScript
                     Frontend
                            |
                    REST API / WebSocket
                            |
                            v
                    FastAPI Backend
                            |
          +-----------------+-----------------+
          |                 |                 |
          v                 v                 v
      Queue Engine    Appointment Engine   Auth & RBAC
          |                 |                 |
          +-----------------+-----------------+
                            |
                +-----------+-----------+
                |                       |
                v                       v
            PostgreSQL                Redis
          Source of Truth         Cache / Pub-Sub
                |                       |
                +-----------+-----------+
                            |
                    Background Workers
                         Celery
                            |
             +--------------+--------------+
             |              |              |
             v              v              v
        Notifications   Analytics      ML Service
                                        FastAPI
                                           |
                                  Prediction Models
                                           |
                               Scikit-learn / XGBoost
```

### Architecture Principles

- Modular backend architecture with clear service boundaries.
- PostgreSQL as the primary source of truth.
- Redis for caching, distributed coordination and Pub/Sub.
- WebSockets for real-time client synchronization.
- Asynchronous processing for background operations.
- Independent ML service for prediction workloads.
- Transactional outbox pattern for reliable event publishing.
- Tenant-aware authorization and data isolation.

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | React.js | User interface |
| Language | TypeScript | Type-safe frontend development |
| Styling | Tailwind CSS | Responsive UI |
| Components | Shadcn UI | Reusable UI components |
| Server State | TanStack Query | API state management |
| Charts | Recharts | Analytics visualization |
| Backend | Python, FastAPI | REST APIs and business logic |
| ORM | SQLAlchemy | Database operations |
| Validation | Pydantic | Request and response validation |
| Migrations | Alembic | Database schema management |
| Database | PostgreSQL | Persistent transactional storage |
| Caching | Redis | Caching and Pub/Sub |
| Background Jobs | Celery | Asynchronous processing |
| AI/ML | Scikit-learn, XGBoost | Prediction and classification |
| Data Processing | NumPy, Pandas | Data preparation and feature engineering |
| ML Tracking | MLflow | Experiment tracking and model versioning |
| Testing | Pytest | Backend testing |
| E2E Testing | Playwright | Browser automation |
| Load Testing | k6 | Performance and load testing |
| Containerization | Docker | Application containerization |
| CI/CD | GitHub Actions | Automated testing and deployment |
| Monitoring | Prometheus, Grafana | Metrics and monitoring |
| Observability | OpenTelemetry | Distributed tracing |

## AI/ML Intelligence Engine

Machine learning is a core component of QueueFlow rather than an external API integration.

The platform is designed to train, evaluate and serve models using historical and real-time queue information.

### 1. Intelligent Waiting-Time Prediction

**Problem:** Traditional FIFO systems cannot accurately estimate waiting times when service durations vary.

**Approach:** Train regression models to estimate individual customer waiting times.

Input features:

- Number of people ahead in the queue.
- Number of active service counters.
- Average historical service duration.
- Service category.
- Time of day.
- Day of the week.
- Current queue load.
- Staff availability.

Models:

- Linear Regression.
- Random Forest Regressor.
- XGBoost Regressor.

Evaluation metrics:

- Mean Absolute Error (MAE).
- Root Mean Squared Error (RMSE).
- R² Score.
- Peak-hour prediction error.

Advanced implementation: Quantile Regression or Conformal Prediction for calibrated waiting-time intervals.

### 2. No-Show Prediction

Predict the probability of a customer missing an appointment.

Input features:

- Previous appointment attendance.
- Historical cancellations.
- Appointment booking time.
- Appointment time and day.
- Reminder response.

Models:

- Logistic Regression.
- Random Forest Classifier.
- XGBoost Classifier.

The prediction can be used to prioritize reminders and improve operational planning without automatically cancelling appointments.

### 3. Queue Congestion Forecasting

Predict whether a service department is likely to experience congestion in the next 15–30 minutes.

Input features:

- Historical customer arrival rates.
- Current queue size.
- Service completion rate.
- Active counters.
- Time and day patterns.

Models:

- XGBoost.
- Random Forest.
- Prophet or SARIMA as forecasting baselines.

### 4. Operational Anomaly Detection

Identify unusual operational behaviour, including:

- Unexpectedly long service durations.
- Sudden queue congestion.
- Abnormal cancellation patterns.
- Underperforming service counters.

Initial approach: Isolation Forest and statistical anomaly detection.

### ML Evaluation and Monitoring

Model development will include:

- Dataset preparation and validation.
- Feature engineering.
- Training and validation splits.
- Model comparison.
- Experiment tracking using MLflow.
- Model versioning.
- Prediction monitoring.
- Periodic model evaluation.

**Design principle:** ML models generate predictions; the queue engine makes the final scheduling decisions while maintaining operational rules and fairness.

## Project Structure

```text
QueueLess/
│
├── README.md
├── .gitignore
├── docker-compose.yml
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── store/
│   │   ├── types/
│   │   └── utils/
│   ├── package.json
│   └── Dockerfile
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── repositories/
│   │   ├── services/
│   │   │   ├── queue_engine.py
│   │   │   ├── scheduling_engine.py
│   │   │   ├── prediction_service.py
│   │   │   └── notification_service.py
│   │   ├── workers/
│   │   ├── websocket/
│   │   ├── events/
│   │   └── main.py
│   │
│   ├── migrations/
│   ├── tests/
│   ├── load_tests/
│   ├── requirements.txt
│   └── Dockerfile
│
├── ml-service/
│   ├── data/
│   ├── notebooks/
│   ├── features/
│   ├── models/
│   ├── training/
│   ├── evaluation/
│   ├── inference/
│   ├── monitoring/
│   └── main.py
│
├── infrastructure/
│   ├── docker/
│   ├── prometheus/
│   └── grafana/
│
├── docs/
│   ├── requirements/
│   ├── architecture/
│   ├── database/
│   ├── api/
│   └── design-decisions/
│
└── .github/
    └── workflows/
        └── ci.yml
```

*The structure represents the proposed architecture and will evolve during development.*

## Getting Started

### Prerequisites

Install the following tools:

- Python 3.11+
- Node.js 20+
- PostgreSQL
- Redis
- Docker and Docker Compose
- Git

### Clone the Repository

```bash
git clone https://github.com/Varshitha-1705/QueueLess.git

cd QueueFlow
```

### Backend Setup

```bash
cd backend

python -m venv venv
```

Activate the environment:

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI development server:

```bash
uvicorn app.main:app --reload
```

API documentation:

```text
http://localhost:8000/docs
```

### Frontend Setup

```bash
cd frontend

npm install

npm run dev
```

### Infrastructure Setup

Once the Docker Compose configuration is implemented:

```bash
docker compose up --build
```

This will be used to run the application infrastructure and services locally.

## Configuration

The application will use environment variables for service configuration.

Example `.env` configuration:

```env
# Application
APP_ENV=development
SECRET_KEY=your_secret_key

# PostgreSQL
DATABASE_URL=postgresql+psycopg://user:password@localhost:5432/queueflow

# Redis
REDIS_URL=redis://localhost:6379/0

# ML Service
ML_SERVICE_URL=http://localhost:8001

# Backend
BACKEND_PORT=8000

# Frontend
FRONTEND_URL=http://localhost:5173
```

Use a `.env.example` file for documenting required variables. Never commit actual credentials, passwords or secret keys.

## API Overview

The planned REST API will use versioned endpoints under `/api/v1`.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/register` | Register a user |
| POST | `/auth/login` | Authenticate a user |
| POST | `/queues` | Create a queue |
| POST | `/queues/{id}/join` | Join a queue |
| GET | `/queues/{id}/status` | Get live queue status |
| POST | `/appointments` | Book an appointment |
| PATCH | `/appointments/{id}` | Reschedule an appointment |
| POST | `/staff/call-next` | Call the next customer |
| GET | `/predictions/{id}` | Retrieve waiting-time prediction |
| GET | `/analytics/forecast` | Retrieve demand forecasts |

Real-time communication will use WebSockets for queue position changes, token status updates and service notifications.

*Endpoints are part of the planned API contract and may change during implementation.*

## Database and System Design

QueueLess will use PostgreSQL as its primary transactional database and Redis for caching and real-time coordination.

### Key Engineering Challenges

| Challenge | Engineering Approach |
|---|---|
| Concurrent queue joining | Transactions, row-level locking and atomic token allocation |
| Duplicate requests | Idempotency keys |
| Race conditions | Atomic status transitions and conditional updates |
| Real-time synchronization | WebSockets, Redis Pub/Sub and versioned events |
| Reliable event delivery | Transactional outbox pattern |
| Cache consistency | PostgreSQL source of truth and cache reconciliation |
| Multi-tenancy | Organization-level data isolation |
| Appointment conflicts | Database constraints and transactional validation |
| Failure recovery | Safe retries, rollback and reconciliation |
| Scalability | Horizontal API scaling and optimized database access |

### Important System Design Concepts

- Modular monolith architecture.
- Distributed caching.
- Database indexing and query optimization.
- Transaction isolation and concurrency control.
- Event-driven architecture.
- Asynchronous processing.
- Fault tolerance and recovery.
- Rate limiting.
- Idempotent API design.
- Horizontal scalability.
- Multi-tenant architecture.

## Testing and Quality Engineering

Testing will be integrated throughout the development lifecycle.

| Testing Type | Tools | Purpose |
|---|---|---|
| Unit Testing | Pytest | Validate individual business functions |
| Integration Testing | Pytest, Testcontainers | Test database and service interactions |
| E2E Testing | Playwright | Validate complete customer and staff workflows |
| Load Testing | k6 | Evaluate concurrent workloads |
| API Testing | Postman | Validate API contracts |
| Code Quality | Ruff, MyPy | Linting and static type checking |

### Important Test Scenarios

- Multiple users joining the same queue simultaneously.
- Duplicate appointment booking requests.
- Two staff members attempting to serve the same token.
- Redis becoming temporarily unavailable.
- Background worker failures.
- WebSocket disconnections and reconnections.
- ML prediction service unavailability.
- Cross-tenant data access prevention.

## Performance and Observability

The project will incorporate production-oriented monitoring and debugging practices.

| Tool | Purpose |
|---|---|
| Prometheus | Collect application metrics |
| Grafana | Visualize performance dashboards |
| OpenTelemetry | Distributed tracing |
| Python Debugger | Step-by-step debugging |
| PostgreSQL EXPLAIN ANALYZE | Query performance investigation |
| Redis CLI | Cache and Pub/Sub debugging |
| Sentry | Exception tracking |

Performance testing will measure:

- Requests per second.
- p50, p95 and p99 API latency.
- Error rate.
- Database query performance.
- Redis latency.
- WebSocket delivery latency.
- Concurrent-user behaviour.

Performance results will be documented using actual test measurements rather than assumed benchmarks.

## Development Roadmap

| Phase | Focus | Planned Deliverables |
|---|---|---|
| 1 | Requirements and Design | PRD, SRS, HLD, LLD and ER diagrams |
| 2 | Backend Foundation | FastAPI, authentication, PostgreSQL and APIs |
| 3 | Queue Engine | FIFO, token allocation, concurrency and scheduling |
| 4 | Frontend Development | Customer, staff and admin dashboards |
| 5 | Real-Time Infrastructure | Redis, WebSockets and background workers |
| 6 | AI/ML Integration | Waiting-time prediction, no-show prediction and congestion forecasting |
| 7 | Advanced Engineering | Intelligent allocation, anomaly detection and failure recovery |
| 8 | Testing and Optimization | Unit, integration, E2E and load testing |
| 9 | DevOps and Monitoring | Docker, CI/CD, Prometheus and Grafana |
| 10 | Production Readiness | Deployment, documentation and performance evaluation |

---

## Project Goals

QueueLess aims to demonstrate practical software engineering across:

- Full-stack application development.
- Backend architecture and API engineering.
- Machine learning model development and evaluation.
- Real-time distributed systems.
- Database concurrency and consistency.
- System design and scalability.
- Automated testing and debugging.
- DevOps and observability.
- Complete Software Development Life Cycle (SDLC).


---

<p align="center">
  <strong>QueueLess — Smarter Queues. Better Predictions. Faster Service.</strong>
</p>

<p align="center">
  Built with a focus on intelligent systems, scalable architecture and real-world engineering.
</p>
