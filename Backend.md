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

| Method | Path | Description |
|---|---|---|
| GET | /api/actions | List actions with optional filters (text, points, tags, validUntil). |
| GET | /api/actions/{id} | Get a single action by ID (includes subtasks). |
| POST | /api/actions | Create a new action (optionally with subtasks). |
| PUT | /api/actions/{id} | Update an existing action by ID. |
| DELETE | /api/actions/{id} | Delete an action by ID. |
| POST | /api/actions/startAction | Mark an action as started for a user. |
| POST | /api/actions/completeAction | Mark an action as completed for a user. |
| POST | /api/actions/cancelAction | Cancel an in‑progress action for a user. |
| POST | /api/auth/login | Authenticate user and issue a session cookie. |
| POST | /api/auth/logout | Invalidate session and clear auth cookie. |
| GET | /api/settings | Return settings info for the authenticated user. |
| PATCH | /api/settings/username | Request a username change for the authenticated user. |
| POST | /api/subTasks/completeSubTask | Complete a subtask for a user. |
| PUT | /api/subTasks/{id} | Update an existing subtask by ID. |
| DELETE | /api/subTasks/{id} | Delete a subtask by ID. |
| GET | /api/userActionHistory/getUserActions | Get a user's action history (optionally filter by active). |
| GET | /api/vouchers | List all vouchers. |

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

| Role | Permissions |
|---|---|
| **Admin** | ROLE_USER, ROLE_ADMIN |
| **User** | ROLE_USER |
| **Partner** | ROLE_PARTNER |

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
- **Mappers**: Convert between entities and API models where necessary.
- **Migrations**: Schema changes are handled by migration scripts at startup/deployment.
```
