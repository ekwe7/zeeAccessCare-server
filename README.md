# Zee Access Care — Server

Healthcare access & brokerage platform backend for Nigeria and Africa. Zee Access Care connects patients, doctors, and hospitals through a modular monolith, and is being built to eventually sit as a distribution/access layer over licensed HMOs before pursuing its own HMO/NHIA accreditation.

> **Current phase:** Phase 1 — Core Clinical Loop
> Patient registration → doctor search → appointment booking → consultation → prescription. No subscriptions, claims, payments, or admin console yet — see [Roadmap](#roadmap).

---

## Table of contents

- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Running the app](#running-the-app)
- [Database & migrations](#database--migrations)
- [API overview](#api-overview)
- [Authentication](#authentication)
- [Domain events](#domain-events)
- [Testing](#testing)
- [Module boundary rules](#module-boundary-rules)
- [Roadmap](#roadmap)
- [Contributing](#contributing)

---

## Architecture

Zee Access Care is built as a **modular monolith with event-driven communication between modules**.

- Each business capability (Identity, Patient, Doctor, Hospital, Appointment, Clinical) is a self-contained module with its own `controller`, `dto`, `model`, `repository`, `service`, `mapper`, and `event` packages.
- Modules **never** reach into another module's internals. They communicate in two ways only:
  1. **Synchronous facade calls** — a narrow public `XxxFacade` interface, used when a module needs an immediate answer (e.g. "does this doctor exist and is it verified?").
  2. **Domain events** — published via Spring's `ApplicationEventPublisher` and consumed with `@TransactionalEventListener(phase = AFTER_COMMIT)`, used for anything that's a *reaction* to something happening elsewhere (e.g. an appointment being marked completed unlocks the ability to record a consultation).
- All modules currently share a single PostgreSQL database, but each module owns its own schema. This keeps ownership boundaries clean and makes extracting a module into its own service later (most likely `claims` or `clinical`, once volume justifies it) a mechanical change rather than a rewrite.
- Package boundaries are enforced with **ArchUnit tests** (see [Module boundary rules](#module-boundary-rules)) so the "monolith" doesn't quietly turn into a ball of mud as it grows.

This gives us clean bounded contexts and low coupling now, without the operational overhead of running microservices before we have the traffic or team size to justify it.

---

## Tech stack

| Concern | Choice |
|---|---|
| Language / framework | Java, Spring Boot |
| Security | Spring Security, JWT (access + refresh tokens) |
| Persistence | Spring Data JPA, PostgreSQL |
| Migrations | Flyway |
| Events | Spring `ApplicationEventPublisher` (in-process for now; abstracted so it can move to Kafka/RabbitMQ later without touching business logic) |
| Containerization | Docker |
| API docs | springdoc-openapi (Swagger UI) |
| Testing | JUnit 5, Mockito, ArchUnit, Testcontainers |

> Redis and Kubernetes are intentionally **not** part of Phase 1. They're deferred until a later phase actually generates the load or scaling need that justifies them — see [Roadmap](#roadmap).

---

## Project structure

```text
com.ekwe_hub.zeeaccesscare-server
│
├── ZeeAccessCareApplication.java
│
├── common/                     # shared kernel: security, base event classes, global exception
│                                # handling, generic response wrappers, cross-cutting utils
│
└── modules/
    ├── identity/                # User, auth, OTP verification
    ├── patient/                 # Patient profile
    ├── doctor/                  # Doctor profile, hospital assignment, license verification
    ├── hospital/                # Hospital directory
    ├── appointment/             # Booking lifecycle — the hub module
    └── clinical/                # Consultation + Prescription

```

Each module follows the same internal layout:

```text
modules/<module-name>/
├── controller/
├── dto/
│   ├── request/
│   └── response/
├── model/
├── repository/
├── service/
│   ├── <Module>Service.java        # internal — can be as detailed as needed
│   ├── impl/
│   ├── <Module>Facade.java         # PUBLIC — the only thing other modules may call
│   └── impl/
├── mapper/
├── event/
│   ├── <Something>Event.java       # events this module publishes
│   └── listener/                   # listeners for events published by OTHER modules
└── util/
```

---

## Getting started

### Prerequisites

- Java 21+
- Maven 3.9+ (or the included `mvnw` wrapper)
- Docker & Docker Compose
- PostgreSQL 15+ (or use the provided Docker Compose service)

### Clone & install

```bash
git clone https://github.com/ekwe-hub/zee-access-care-backend.git
cd zee-access-care-backend
./mvnw clean install
```

---

## Configuration

Copy the example environment file and fill in your local values:

```bash
cp .env.example .env
```

Key environment variables:

```env
# Database
DB_URL=jdbc:postgresql://localhost:5432/zee_access_care
DB_USERNAME=zee_user
DB_PASSWORD=change_me

# JWT
JWT_SECRET=replace_with_a_long_random_secret
JWT_ACCESS_TOKEN_EXPIRY_MINUTES=15
JWT_REFRESH_TOKEN_EXPIRY_DAYS=7

# OTP / SMS provider (pick one — Termii or Africa's Talking recommended for Nigeria)
SMS_PROVIDER_API_KEY=
SMS_PROVIDER_SENDER_ID=ZeeAccessCare
OTP_EXPIRY_MINUTES=10
OTP_MAX_REQUESTS_PER_10_MIN=3

# App
SERVER_PORT=8080
SPRING_PROFILES_ACTIVE=local
```

Never commit `.env` — it's already listed in `.gitignore`.

---

## Running the app

### With Docker Compose (recommended for local dev)

```bash
docker compose up -d
```

This spins up PostgreSQL and the application together, with migrations applied automatically on startup.

### Standalone

```bash
# start Postgres separately, then:
./mvnw spring-boot:run
```

The API will be available at `http://localhost:8080`.
Swagger UI: `http://localhost:8080/swagger-ui.html`

---

## Database & migrations

Schema is managed with **Flyway** — migrations live under:

```text
src/main/resources/db/migration/
├── V1__init_identity_schema.sql
├── V2__init_patient_schema.sql
├── V3__init_doctor_schema.sql
├── V4__init_hospital_schema.sql
├── V5__init_appointment_schema.sql
└── V6__init_clinical_schema.sql
```

Never hand-edit the schema directly — every change goes through a new versioned migration file. Migrations run automatically on application startup in all environments.

---

## API overview

Full interactive documentation is available via Swagger UI once the app is running. High-level endpoint map for Phase 1:

| Method | Endpoint | Description | Role |
|---|---|---|---|
| POST | `/api/auth/register` | Register a patient | Public |
| POST | `/api/auth/verify-otp` | Verify OTP, activate account | Public |
| POST | `/api/auth/login` | Login, issue JWT pair | Public |
| POST | `/api/auth/refresh` | Refresh access token | Authenticated |
| POST | `/api/doctors` | Onboard a doctor | Hospital Admin |
| GET | `/api/doctors` | Search doctors by specialty/hospital | Patient |
| POST | `/api/hospitals` | Register a hospital | Super Admin |
| POST | `/api/appointments` | Book an appointment | Patient |
| PATCH | `/api/appointments/{id}/confirm` | Confirm an appointment | Doctor |
| PATCH | `/api/appointments/{id}/reject` | Reject an appointment | Doctor |
| POST | `/api/appointments/{id}/consultation` | Record a consultation, mark appointment completed | Doctor |
| POST | `/api/consultations/{id}/prescriptions` | Issue a prescription | Doctor |
| GET | `/api/patients/me/appointments` | View own appointment history | Patient |
| GET | `/api/patients/me/prescriptions` | View own prescription history | Patient |

---

## Authentication

- **JWT-based**: short-lived access token (~15 min) + longer-lived refresh token (~7 days).
- **Password hashing** via BCrypt (Spring Security).
- **OTP verification** required before a newly registered patient account becomes active. OTP is single-use, expires in 5–10 minutes, and is rate-limited to protect against abuse.
- **RBAC** is enforced at the method level with `@PreAuthorize`, not just at the controller/route level.
- **Doctor accounts are not self-service** in Phase 1 — they're created by a Hospital Admin (or Super Admin), so license verification is a manual gate before the account can be used.

Roles in Phase 1: `PATIENT`, `DOCTOR`, `HOSPITAL_ADMIN`, `SUPER_ADMIN`. The full platform-management role set (`SYSTEM_OWNER`, `HMO_MANAGER`, `OPERATIONS_MANAGER`, `FINANCE_MANAGER`, `COMPLIANCE_MANAGER`) is introduced in Phase 5.

---

## Domain events

Modules communicate reactively through domain events rather than direct calls wherever the interaction is "something happened, others may care." Example — the core Phase 1 flow:

```text
AppointmentCompletedEvent
        │
        ▼
clinical module listens → unlocks RecordConsultationService
        │
        ▼
ConsultationRecordedEvent
        │
        ▼
(Phase 6: notification module will listen here to alert the patient —
 not built yet, but the seam already exists)
```

Events are published with Spring's `ApplicationEventPublisher` and consumed via `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` — this guarantees a listener never reacts to a change that later gets rolled back. The publishing side never knows or cares who is listening.

The `common/event/DomainEventPublisher` abstraction exists specifically so the underlying transport (currently in-process) can be swapped for Kafka or RabbitMQ later without any module's business logic changing.

---

## Testing

```bash
./mvnw test
```

- **Unit tests**: service-layer logic, mocked repositories/facades.
- **Integration tests**: Testcontainers spin up a real PostgreSQL instance per test run — no mocking the database.
- **Architecture tests**: ArchUnit enforces module boundaries as part of the build (see below). A PR that violates a boundary rule fails CI, not just code review.
- **Acceptance target for Phase 1**: an end-to-end integration test covering register → verify OTP → book appointment → confirm → record consultation → issue prescription, exercised through real HTTP calls against a real (containerized) database.

---

## Module boundary rules

Enforced automatically via ArchUnit so the modular monolith stays modular as the team grows:

```java
@ArchTest
static final ArchRule modules_only_talk_through_facade =
    classes().that().resideInAPackage("..modules.(*)..")
        .and().resideOutsideOfPackage("..service.(*)Facade..")
        .and().resideOutsideOfPackage("..service.impl.(*)FacadeImpl..")
        .should().onlyBeAccessed().byClassesThat()
        .resideInAnyPackage("..modules.(*)..", "..common..");
```

Rules in force:

- A module's `model/`, `repository/`, `service/impl/` (non-facade), and `mapper/` packages are never imported by another module — only its `XxxFacade` interface is.
- Facades return DTOs (`XxxSummaryResponse`), never JPA entities — this prevents accidental cross-module lazy-loading of another module's entity graph.
- A module's own events live in `event/`; listeners for *other* modules' events live in `event/listener/` — so dependency direction is visible from folder structure alone.

If you need something from another module that its facade doesn't expose, extend that module's facade — don't reach around it.

---

## Roadmap

| Phase | Focus |
|---|---|
| **Phase 1** *(current)* | Core clinical loop: registration, auth, appointment booking, consultation, prescription |
| **Phase 2** | Subscriptions & coverage — resolve own-paid-plan vs. partner-HMO-coverage data model, gate access by active subscription |
| **Phase 3** | Claims & payments — real claims tied to actual consultations/prescriptions, Paystack/Flutterwave integration, patient-visible claim status tracking (our core differentiator vs. incumbents) |
| **Phase 4** | Pharmacy integration — medication fulfillment tied to prescriptions, pharmacy claims |
| **Phase 5** | Admin & platform management — System Owner, HMO Manager, Operations Manager, Finance Manager, Compliance Manager roles; hospital/pharmacy approval workflows; analytics dashboards; audit log UI |
| **Phase 6** | Fraud detection (rule-based first), analytics, corporate HMO plans, WhatsApp/USSD-first transactional UX, FHIR-based EMR interoperability |

Do not scaffold packages for a future phase's module before that phase starts — an empty `claims/` or `fraud/` package sitting unused is a sign scope crept ahead of schedule.

---

## Contributing

1. Branch from `main`: `feature/<short-description>` or `fix/<short-description>`.
2. Every new entity change goes through a new Flyway migration file — never edit an existing one that's already been applied anywhere.
3. New cross-module interactions must go through a facade method or a domain event — PRs that import another module's `model`/`service.impl`/`repository` package directly will fail the ArchUnit check in CI.
4. Run `./mvnw test` locally before opening a PR.
5. Keep modules scoped to their current roadmap phase — see [Roadmap](#roadmap).

---

## License

Proprietary — Ekwe Hub / Zee Access Care. All rights reserved.