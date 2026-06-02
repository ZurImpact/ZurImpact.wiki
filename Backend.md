## Tech Stack

- **Java 21** with **Spring Framework**
- **PostgreSQL 16** as the primary database
- **Redis** (optional, for caching)
- **Firebase Admin SDK** for token validation

## Folder Structure

```
backend/
├── src/main/java/
│   └── com/zhaw/backend/
│       ├── config/          # Configuration (e.g. Persistence/Security)
│       ├── controller/      # REST controllers (endpoints)
│       ├── enums/           # Domain enums
│       ├── mappers/         # Mapping (e.g. Entity ↔ DTO)
│       ├── model/           # Entities/domain models
│       ├── security/        # Auth/security setup
│       ├── service/         # Business logic
│       └── validator/       # Validation
├── src/main/resources/
│   ├── db/migration/        # Flyway migrations
│   ├── db.dummydata/        # Seed/dummy data
│   └── swagger-test-payloads.md
├── src/test/java/
│   ├── ch/zhaw/zurimpact/   # Tests (config/dao/service)
│   └── com/zhaw/backend/    # Tests (controller/mappers/service/validator)
└── pom.xml
```

## API Structure

All endpoints are available under `/api/v1/`.

| Method | Path                                  | Description                                                          |
|--------|---------------------------------------|----------------------------------------------------------------------|
| GET    | /api/actions                          | List actions with optional filters (text, points, tags, validUntil). |
| GET    | /api/actions/{id}                     | Get a single action by ID (includes subtasks).                       |
| POST   | /api/actions                          | Create a new action (optionally with subtasks).                      |
| PUT    | /api/actions/{id}                     | Update an existing action by ID.                                     |
| DELETE | /api/actions/{id}                     | Delete an action by ID.                                              |
| POST   | /api/actions/startAction              | Mark an action as started for a user.                                |
| POST   | /api/actions/completeAction           | Mark an action as completed for a user.                              |
| POST   | /api/actions/cancelAction             | Cancel an in‑progress action for a user.                             |
| POST   | /api/auth/login                       | Authenticate user and issue a session cookie.                        |
| POST   | /api/auth/logout                      | Invalidate session and clear auth cookie.                            |
| GET    | /api/settings                         | Return settings info for the authenticated user.                     |
| PATCH  | /api/settings/username                | Request a username change for the authenticated user.                |
| POST   | /api/subTasks/completeSubTask         | Complete a subtask for a user.                                       |
| PUT    | /api/subTasks/{id}                    | Update an existing subtask by ID.                                    |
| DELETE | /api/subTasks/{id}                    | Delete a subtask by ID.                                              |
| GET    | /api/userActionHistory/getUserActions | Get a user's action history (optionally filter by active).           |
| GET    | /api/vouchers                         | List all vouchers.                                                   |

## Running Locally

```bash
DB
------
rename .env.example to .env
fill in password for DB
build and run docker container
------
Backend
------
Configure Tomcat:
use war exploded
VM options same as in .env file
mvn clean install
start tomcat
```

Or via the root Makefile:

```bash
make backend
```

API available at `http://localhost:8080/backend_war_exploded/swagger-ui/index.html`

## User Management: Early Phase Strategy

In this development phase, we have transitioned from in-memory user maps to a **Database-Driven Authentication** system. To facilitate testing without a registration UI, we use "Seeded Users" managed via Flyway migrations.

### Key Credentials

| Role        | Permissions           |
|-------------|-----------------------|
| **Admin**   | ROLE_USER, ROLE_ADMIN |
| **User**    | ROLE_USER             |
| **Partner** | ROLE_PARTNER          |

### Technical Implementation

- **Database Seeding:** Users are injected via `V8__add_roles_to_users.sql`. Roles are stored as comma-separated strings (e.g., `"ROLE_USER,ROLE_ADMIN"`).
- **DAO Layer:** The `UserDao` uses a custom `RowMapper` to split the database string into a Java `Set<Role>` for the application logic.
- **Security:** The `AuthService` performs real BCrypt password matching against the database records.
- **DTO Strategy:** All API responses use `UserDto` via `UserMapper` to ensure the `passwordHash` is never leaked to the frontend.

---

### Data Flow

```
# Data Flow Through the Application
This section describes how data typically flows through the backend.
1) **Client → API**
- A client (web or mobile) sends an HTTP request to a REST endpoint in the controller layer.
2) **Controller → Service**
- The controller validates inputs (or triggers validation) and delegates the request to the service layer.
3) **Service → Domain & Persistence**
- The service applies business rules, orchestrates operations, and calls the persistence layer as needed.
- Entities are created/updated based on the domain model.
4) **Persistence → Database**
- Repositories (or DAO equivalents) read/write data in the database.
5) **Database → Service → Controller**
- Retrieved entities are returned to the service, optionally mapped into DTOs.
- The controller prepares the HTTP response.
6) **Controller → Client**
- The response is serialized to JSON and returned to the client.
## Cross‑Cutting Concerns
- **Security**: Authentication/authorization checks may occur before or within controller/service execution.
- **Validation**: Input and domain validation ensure data integrity.
- **Error Handling**: All exceptions propagate to a single `GlobalExceptionHandler`; see [Error Handling](#error-handling) below.
- **Mappers**: Convert between entities and API models where necessary.
- **Migrations**: Schema changes are handled by migration scripts at startup/deployment.
```

---

## Error Handling

Every error response is `application/problem+json` following [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457).

### Principles

- **Services decide meaning, one place decides format.** A service throws a typed exception describing *what* went wrong; controllers are pass-throughs; a single `GlobalExceptionHandler` (plus two security handlers) renders the wire format.
- **No `throws Exception`, no try/catch-to-status in controllers.** All exceptions are unchecked and propagate to the global handler.
- **Never leak internals.** 5xx responses carry a generic message + an `incidentId`; the full stack trace is logged server-side only.

### Exception Model

Expected/business failures extend `ApiException` (carries `status` + `type` slug + `title`; the message becomes `detail`). Genuine "should never happen" failures stay a plain `RuntimeException` and fall through to a generic 500.

```mermaid
classDiagram
    class RuntimeException
    class ApiException {
        <<abstract>>
        +HttpStatus status
        +String typeSlug
        +String title
        +String getMessage() detail
    }
    RuntimeException <|-- ApiException
    ApiException <|-- BadRequestException        : 400 bad-request
    ApiException <|-- UnauthorizedException      : 401 unauthorized
    ApiException <|-- ForbiddenException         : 403 forbidden
    ApiException <|-- NotFoundException          : 404 not-found
    ApiException <|-- ConflictException          : 409 conflict
    ApiException <|-- BusinessRuleException      : 422 business-rule
    RuntimeException <|-- OtherRuntimeException  : -> generic 500
```

### Routing — How an Error Becomes a Response

```mermaid
flowchart TD
    A[Request] --> B{Authenticated & authorized?}
    B -- "no auth (anonymous)" --> EP[AuthenticationEntryPoint]
    B -- "denied at filter chain" --> AD[AccessDeniedHandler]
    EP --> P401[401 problem+json]
    AD --> P403[403 problem+json]
    B -- yes --> C[Controller method]
    C --> S[Service]
    S -->|throws ApiException| H1["@ExceptionHandler(ApiException)"]
    S -->|throws RuntimeException / NPE / DB| H2["@ExceptionHandler(Exception)"]
    C -->|"@Valid body invalid"| H3[handleMethodArgumentNotValid]
    C -->|"@PreAuthorize denial"| H4["@ExceptionHandler(AccessDeniedException)"]
    H1 --> R[ProblemDetail: status/type/title/detail]
    H3 --> RV["400 + errors[] extension"]
    H4 --> R403[403 problem+json]
    H2 --> R500["500 generic + incidentId (stack logged only)"]
    R --> OUT[application/problem+json]
    RV --> OUT
    R403 --> OUT
    R500 --> OUT
    P401 --> OUT
    P403 --> OUT
```

`GlobalExceptionHandler` lives in `com.zhaw.backend.controller` (the only package the DispatcherServlet/MVC context scans). It is marked `@Hidden` so springdoc does not introspect its inherited handlers (which breaks `/v3/api-docs`). `RootConfig` excludes `@ControllerAdvice` from the parent context to avoid a duplicate bean.

### Path A — Typed Business Error

```mermaid
sequenceDiagram
    participant C as Client
    participant Ctl as VoucherController
    participant Svc as VoucherServiceImpl
    participant H as GlobalExceptionHandler
    C->>Ctl: POST /api/vouchers/99/redeem
    Ctl->>Svc: redeemVoucher(user, 99)
    Svc-->>Ctl: throw NotFoundException("Voucher not found")
    Note over Ctl: no try/catch — propagates
    Ctl-->>H: exception bubbles up
    H->>H: read status=404, type=not-found, title, detail
    H-->>C: 404 application/problem+json
```

```json
{
  "type": "https://zurimpact.ch/problems/not-found",
  "title": "Not Found",
  "status": 404,
  "detail": "Voucher not found",
  "instance": "/api/vouchers/99/redeem"
}
```

### Path B — Unexpected Failure (No Leak)

```mermaid
sequenceDiagram
    participant C as Client
    participant Ctl as Controller
    participant Svc as Service
    participant H as GlobalExceptionHandler
    participant Log as Server log
    C->>Ctl: request
    Ctl->>Svc: call
    Svc-->>H: RuntimeException / NPE / DB error
    H->>Log: log.error(stack trace, incidentId)
    H-->>C: 500 problem+json (generic detail + incidentId)
```

```json
{
  "type": "https://zurimpact.ch/problems/internal-error",
  "title": "Internal Server Error",
  "status": 500,
  "detail": "An unexpected error occurred.",
  "incidentId": "924f8fab-19b9-46ff-8903-ea3f06d48561"
}
```

The `incidentId` is the only correlation handle the client gets; it matches the server log line so support can trace the incident without any internals leaking.

### Path C — Security Denial (Never Reaches a Controller)

```mermaid
sequenceDiagram
    participant C as Client
    participant F as ExceptionTranslationFilter
    participant EP as AuthenticationEntryPoint
    participant AD as AccessDeniedHandler
    C->>F: request to protected endpoint
    alt unauthenticated (anonymous)
        F->>EP: commence()
        EP-->>C: 401 problem+json (unauthorized)
    else authenticated but not allowed
        F->>AD: handle()
        AD-->>C: 403 problem+json (forbidden)
    end
```

`@PreAuthorize` denials surface through the DispatcherServlet and are caught by `@ExceptionHandler(AccessDeniedException.class)` in the global handler — same 403 shape.

### Validation Errors (400 + `errors` Extension)

A `@Valid @RequestBody` failure produces a field-level `errors` array (an RFC 9457 extension member):

```json
{
  "type": "https://zurimpact.ch/problems/validation-error",
  "title": "Validation failed",
  "status": 400,
  "detail": "One or more fields are invalid.",
  "errors": [
    { "field": "name", "message": "must not be blank" }
  ]
}
```

### Type / Status Reference

| `type` slug        | Status | Source                                                                   |
|--------------------|--------|--------------------------------------------------------------------------|
| `validation-error` | 400    | `@Valid` body failure (`handleMethodArgumentNotValid`)                   |
| `bad-request`      | 400    | `BadRequestException` (invalid input / unsupported subtask)              |
| `unauthorized`     | 401    | `UnauthorizedException`, `AuthenticationEntryPoint`                      |
| `forbidden`        | 403    | `ForbiddenException`, `AccessDeniedHandler`, `@PreAuthorize` denial      |
| `not-found`        | 404    | `NotFoundException`                                                      |
| `conflict`         | 409    | `ConflictException` (duplicate username/email)                           |
| `business-rule`    | 422    | `BusinessRuleException` (expired voucher, no codes, insufficient points) |
| `internal-error`   | 500    | catch-all (`RuntimeException`, NPE, DB) — generic + `incidentId`         |

Base URI `https://zurimpact.ch/problems/` is a stable identifier namespace; per RFC 9457 it need not resolve to a live page.

### Enumeration-Safety (Auth Endpoints)

These deliberately keep fixed responses to avoid user enumeration:

- `POST /api/auth/resend-verification`, `POST /api/auth/password-reset/request` → always **204**, even for unknown addresses.
- `POST /api/auth/login` → generic **401** for every credential failure; **403** `email_not_verified` only for a correct-but-unverified login.
- Token endpoints (`verify-email`, `password-reset/confirm`, `verify-email-change`) → generic **400** "Invalid or expired token" (no "exists vs invalid" distinction).
