# Welcome to the Wasel Palestine Wiki

## Overview

Wasel Palestine is a backend API platform for smart mobility and checkpoint intelligence in the West Bank. The system enables citizens to track checkpoint statuses in real time, report road incidents, receive geo-targeted alerts, and estimate safe travel routes — all within a structured, role-based ecosystem.

The platform connects regular users, field moderators, and administrators into one coordinated system where reports are verified, incidents are tracked, and travel information is kept current.

---

## Core Features

**1. Authentication & Session Management**
Secure JWT-based authentication with access and refresh token support. Refresh tokens are stored hashed and individually revocable on logout.

**2. User Management**
Role-based accounts (user, moderator, admin) with profile management and soft-delete for account deactivation.

**3. Checkpoint Monitoring**
Full CRUD for physical checkpoint locations with real-time status updates and complete status change history.

**4. Incident Reporting**
Community-driven incident reporting with geo-coordinates, severity classification, moderator verification workflow, and automatic alert generation on verification.

**5. Community Reports & Moderation**
Report submission with abuse detection (10/hour limit), geo-based duplicate detection, community upvote/downvote voting, and a full moderation audit log.

**6. Alerts & Subscriptions**
System alerts triggered by verified incidents. Users can subscribe to geographic areas to receive relevant alerts.

**7. Route Estimation**
Estimates travel distance, duration, nearby active checkpoints, and live weather conditions between two coordinates using external APIs. Results are cached in Redis.

---

## Additional Features

**8. Duplicate Detection**
When a report is submitted, the system automatically checks for existing reports of the same category within 0.5 km and flags potential duplicates for moderators.

**9. Credibility Scoring**
User credibility scores update dynamically based on community votes on their submitted reports.

**10. Containerized Deployment**
Full stack orchestrated with Docker Compose — API, PostgreSQL, and Redis — with health check gating to ensure correct startup order.

---

## Project Architecture

The Wasel Palestine backend follows a layered architecture with clear separation of concerns. Each layer has a single responsibility and communicates only with the layer directly below it.

```
Client
  │
  ▼
API Layer  (/app/api/v1/endpoints/)
  │   Defines routes, handles HTTP, enforces auth guards
  ▼
Service Layer  (/app/services/)
  │   Contains all business logic, validation rules, and DB operations
  ▼
Model Layer  (/app/models/)
  │   SQLAlchemy ORM models representing database tables
  ▼
Database  (PostgreSQL via psycopg3)

Supporting layers:
  /app/schemas/    — Pydantic request/response models
  /app/core/       — Settings, security, dependency injection
  /app/utils/      — Geo calculations, pagination, caching, response helpers
```

**Overall flow:**

```
Client → FastAPI Router → Auth Dependency → Endpoint → Service → DB → Response
```

---

## Why FastAPI?

**Performance.** FastAPI is one of the fastest Python web frameworks, built on Starlette and Pydantic. Its async-capable architecture handles concurrent requests efficiently — critical for real-time mobility data.

**Automatic validation.** Pydantic v2 validates and serializes all request bodies, query parameters, and responses automatically, making the schema layer the single source of truth.

**Built-in interactive docs.** FastAPI generates OpenAPI-compliant `/api/docs` and `/api/redoc` pages from route definitions and schemas — immediately explorable with no extra tooling.

**Dependency injection.** Reusable auth guards (`CurrentUser`, `AdminOnly`, `ModeratorOrAdmin`) attach cleanly to any endpoint without repeated logic.

**Type safety.** Python type hints at every layer — schemas, services, endpoints — make the code self-documenting and IDE-friendly.

**Team familiarity.** The team had prior experience with FastAPI, reducing onboarding time and allowing focus on business logic.

---

## Tools and Technologies

| Category     | Technology                            |
|--------------|---------------------------------------|
| Framework    | FastAPI 0.135                         |
| Server       | Uvicorn                               |
| Database     | PostgreSQL 16                         |
| ORM          | SQLAlchemy 2.0                        |
| Migrations   | Alembic                               |
| Cache        | Redis 7                               |
| Auth         | JWT — PyJWT + Argon2 password hashing |
| Validation   | Pydantic v2                           |
| HTTP Client  | httpx                                 |
| Containers   | Docker + Docker Compose               |
| Load Testing | k6                                    |

---

## Database Schema
<img width="799" height="883" alt="wasel_db_erd" src="https://github.com/user-attachments/assets/698711f1-840b-4757-a1ed-5d954e1c5bf3" />


| Table                       | Description                                           |
|-----------------------------|-------------------------------------------------------|
| `users`                     | User accounts with role and credibility score         |
| `refresh_tokens`            | Hashed refresh tokens per active session              |
| `checkpoints`               | Physical checkpoint locations and operational status  |
| `checkpoint_status_history` | Audit log of every checkpoint status change           |
| `incidents`                 | Field incidents with geo-coordinates and severity     |
| `reports`                   | Community reports with confidence scoring             |
| `report_votes`              | Per-user upvote/downvote records on reports           |
| `moderation_logs`           | Full audit trail of all moderator actions             |
| `alerts`                    | System alerts triggered by verified incidents         |
| `alert_subscriptions`       | User subscriptions to geo-area alerts                 |


---

## API Documentation

The API follows the OpenAPI 3.0 standard. All endpoints are documented with request schemas, response models, and error codes. Two interfaces are available:

- **ApiDog**: [https://uvy7q6mf8n.apidog.io/](https://uvy7q6mf8n.apidog.io/)
- **Swagger UI** (interactive, try endpoints directly): `http://localhost:8000/api/docs`

---