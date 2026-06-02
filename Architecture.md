# Architecture

ZürImpact is a web-based platform that rewards sustainable actions in Zürich with credits redeemable at local partners. Users (tourists and residents) earn credits through eco-friendly behaviors and exchange them for experiences and services.

---

## 1. Introduction and Goals

### Requirements Overview

**Functional Requirements:**
- User registration/authentication (tourists & residents)
- Action tracking system (QR codes, GPS verification)
- Credit earning and balance management
- Partner offers browsing and redemption
- Admin panel for managing actions, partners, users
- Multi-language support (DE/EN minimum)

**Quality Requirements:**
- Security: HTTPS, encrypted data, GDPR compliant
- Performance: <2s page load, handle 1K concurrent users
- Usability: Works on mobile browsers, intuitive UX
- Reliability: 99% uptime during tourist season

**Technical Constraints:**
- Web-first (responsive design for mobile)
- Swiss data residency preferred
- 3-month development timeline

### Stakeholders

| Role | Expectations | Concerns |
| ---- | ------------ | -------- |
| **End Users (Tourists)** | Easy-to-use, valuable rewards, multilingual | Privacy, mobile usability |
| **End Users (Residents)** | Convenient sustainable habits, local benefits | Long-term value, ease of use |
| **Business Partners** | Simple redemption process, customer insights | Integration effort, revenue impact |
| **City of Zürich** | Environmental impact data, tourism management | Data accuracy, scalability |
| **Development Team (9 students)** | Clear architecture, learning opportunity, manageable scope | Time constraints, technical complexity |
| **University (ZHAW)** | Demonstration of software engineering skills | Documentation, project management |

---

## 2. Constraints

### Technical Constraints

| Constraint | Description | Impact |
| ---------- | ----------- | ------ |
| **Web-Only Platform** | No native mobile apps; responsive web design required | Limits offline capabilities, requires camera/GPS web APIs |
| **Swiss Data Privacy** | GDPR compliance, Swiss data residency preferred | Hosting choices, data handling procedures |
| **Multi-Language** | Support German and English minimum (French/Italian desirable) | i18n framework required from start |
| **Browser Compatibility** | Support modern browsers (Chrome, Safari, Firefox, Edge) | Testing effort |
| **ZHAW Infrastructure** | Must deploy on ZHAW Kubernetes cluster via Rancher/ArgoCD | Infrastructure decisions predetermined, limits flexibility |

### Organizational Constraints

| Constraint | Description | Impact |
| ---------- | ----------- | ------ |
| **Team Size** | 9 part-time student developers | Parallel work streams, communication overhead |
| **Timeline** | 12 weeks (4 ECTS = 120h/student = 1,080h total) | Strict scope management, MVP focus |
| **Budget** | None | Free-tier prioritization, reliant on school provisioned infra |
| **Student Availability** | Part-time alongside studies, exam periods | Flexible sprint planning, knowledge redundancy |
| **Skill Level** | Mixed experience levels | Mentoring needs, pair programming |

### Conventions

| Convention | Standard | Tool/Method |
| ---------- | -------- | ----------- |
| **Code Style** | ESLint + Prettier configuration | Automated formatting |
| **Version Control** | Git Flow (feature branches, PR reviews) | ZHAW GitHub |
| **API Design** | RESTful principles, OpenAPI documentation | Swagger/OpenAPI 3.0 |
| **Testing** | Minimum 70% code coverage for critical functionalities | Jest, JUnit |
| **Documentation** | arc42 template, inline code comments | Markdown, JSDoc |

---

## 3. System Context

### Business Context

```mermaid
graph LR
    Tourist([Tourist])
    Resident([Resident])
    Partner([Business Partner])
    Admin([City Admin])

    subgraph ZürImpact
        SYS[ZürImpact Platform]
    end

    Tourist -->|Complete actions, redeem offers| SYS
    Resident -->|Complete actions, redeem offers| SYS
    Partner -->|Validate redemptions, manage offers| SYS
    Admin -->|Define actions, configure policies| SYS

    SYS -->|Credits earned, redemption codes| Tourist
    SYS -->|Credits earned, redemption codes| Resident
    SYS -->|Customer insights, reports| Partner
    SYS -->|Impact analytics, user data| Admin
```

**Communication Channels:**

| Partner | Input | Output |
| ------- | ----- | ------ |
| **Users** | Browser (HTTPS), actions completed, redemptions | Credits earned, offers available, redemption codes |
| **Partners** | Redemption validation, offer updates | Customer insights, redemption reports |
| **City Admins** | Policy configurations, action definitions | Impact analytics, user behavior data |

**Competitor Analysis:**

| Competitor | Type | Strengths | Weaknesses | Differentiation |
| ---------- | ---- | --------- | ---------- | --------------- |
| **CopenPay (Copenhagen)** | Public initiative | Established brand, city backing, proven concept | Limited to Copenhagen, seasonal program | First in Switzerland, year-round operation |
| **Too Good To Go** | Food waste app | Large user base, established partnerships | Single-purpose (food only), no city integration | Broader sustainability scope, city-endorsed |
| **Coop/Migros Loyalty Programs** | Retail loyalty | Massive reach, existing infrastructure | Not sustainability-focused, retail-only | Pure sustainability mission, diverse partners |
| **myswitzerland.com / Zürich Tourism Apps** | Tourism platforms | Official tourism authority, comprehensive info | No gamification, no sustainability rewards | Gamified engagement, tangible rewards |

**Market Positioning:** ZürImpact occupies a unique niche as the first city-integrated, sustainability-focused rewards platform in Switzerland, combining elements of loyalty programs (rewards), tourism apps (local experiences), and civic initiatives (environmental impact).

**Competitive Advantages:**
- First-mover in Swiss market
- Direct city partnership potential
- Combines tourism and resident engagement
- Measurable environmental impact

### Technical Context

```mermaid
graph TB
    subgraph Client["Client Browser"]
        FE[React Frontend]
        Leaflet[Leaflet Maps Library]
    end

    subgraph ZHAW["ZHAW Infrastructure"]
        K8S[Kubernetes Cluster]
        subgraph K8S_Apps["Deployed on K8S"]
            BE["Java Backend API\n(incl. AuthCookieFilter)"]
            DB[(PostgreSQL 16)]
        end
    end

    FE -->|HTTPS/JSON| BE
    FE -->|Renders maps| Leaflet
    BE -->|TCP/SQL| DB

    K8S -.->|Manages| BE
    K8S -.->|Manages| DB
```

**External Interfaces:**

| System | Interface Type | Protocol | Purpose |
| ------ | -------------- | -------- | ------- |
| **ZHAW Kubernetes Cluster** | Container orchestration | kubectl/Rancher | Hosting, scaling, deployment management |
| **Custom Session Auth** | Cookie/HTTP filter | HTTPS | User authentication, session management |
| **Leaflet / React-Leaflet** | JavaScript library | - | Geolocation display, map rendering |
| **PostgreSQL** | Database driver | TCP/SSL | Persistent data storage |

**Data formats:** JSON over HTTPS (client–server) · SQL (database) · environment variables (configuration)

---

## 4. Solution Strategy

### Technology Decisions

**Frontend:**
- **React 19** with TypeScript - component-based, strong typing, team familiarity
- **Tailwind CSS** - rapid responsive design, mobile-first
- **React Router** - client-side routing
- **i18next** - internationalization framework

**Backend:**
- **Java 21** - team familiarity
- **PostgreSQL 16** - team familiarity

**Infrastructure:**
- **ZHAW Kubernetes cluster** - container orchestration and hosting
- **Rancher** - Kubernetes management interface
- **ArgoCD** - GitOps continuous deployment
- **GitHub Actions** - CI/CD pipeline

**Development Tools:**
- **GitHub** - version control, project management
- **Figma** - design collaboration
- **Atlassian Jira** - issue tracking and sprint management

### Organizational Decisions

**Development Process:**
- **Methodology:** Kanban Agile - Caretaker model with 2-week sprints
- **Team Organization:**
  - 3 backend developers (Java/Spring)
  - 2 frontend developers (React/TypeScript)
  - 2 full-stack developers (bridge between layers)
  - 2 DevOps/infrastructure focus (K8s deployment)
- **Code Review:** All PRs require 2 approvals before merge
- **Testing Strategy:** Unit tests (70% coverage), integration tests, E2E tests for critical paths

**Third-Party Delegation:**
- **Authentication:** Custom cookie-based session management via `AuthCookieFilter`
- **Maps/Geolocation:** Leaflet / React-Leaflet (open-source, no API key required)
- **Infrastructure:** Delegated to ZHAW K8s (predetermined constraint)

**Knowledge Management:**
- Pair programming for complex features
- Comprehensive README and setup documentation
- Architecture Decision Records (ADRs) for major choices

**Communication:**
- **WhatsApp:** Chat communication channel between team members
- **MS Teams:** Main channel for weekly syncs and calls

---

## 5. Building Block View

```mermaid
graph TB
    subgraph Frontend["Frontend Layer"]
        UI[React SPA]
        subgraph UI_Modules["UI Modules"]
            AUTH_UI[Auth Module]
            ACTIONS_UI[Actions Module]
            VOUCHERS_UI[Vouchers Module]
            ADMIN_UI[Admin Module]
        end
    end

    subgraph Backend["Backend Layer (Java/Spring MVC)"]
        API[REST API]
        subgraph Services["Service Layer"]
            USER_SVC[User Service]
            ACTION_SVC[Action Service]
            SUBTASK_SVC[SubTask Service]
            VOUCHER_SVC[Voucher Service]
            HISTORY_SVC[UserActionHistory Service]
        end
        subgraph Domain["Domain Layer"]
            USER_DOM[User Domain]
            ACTION_DOM[Action Domain]
            VOUCHER_DOM[Voucher Domain]
        end
    end

    subgraph Data["Data Layer"]
        DB[(PostgreSQL 16)]
    end

    UI --> API
    API --> Services
    Services --> Domain
    Domain --> DB
```

### Module Responsibilities

| Module | Responsibility | Key Components |
| ------ | -------------- | -------------- |
| **User Service** | Authentication, profile management | User entity, LoginController, AuthCookieFilter |
| **Action Service** | Action definition, filtering, completion | Action entity, ActionController, GPS/QR validation |
| **SubTask Service** | Sub-task tracking within actions | SubTask entity, SubTaskController, SubTaskValidator |
| **Voucher Service** | Voucher and partner offer management | Voucher entity, VoucherController, VoucherCode entity |
| **UserActionHistory Service** | User progress and action history tracking | UserActionHistory entity, UserActionHistoryController |

### 5.2 Auth Subsystem - Black-Box Responsibilities

| Block | Responsibility | Key contract |
|---|---|---|
| `AuthController` | Public auth lifecycle endpoints. Maps domain results to HTTP semantics (201/204/401/403/400). | Constructor: `(AuthService, SessionService, UserService)`. |
| `DevAuthController` | Password-less login for local development. Registers only when Spring profile `dev` is active. | `@Profile("dev")` on the class. |
| `AuthService` | Domain orchestration. Owns transactional boundaries for register / verify / reset / change. Throws `BadCredentialsException` and `DisabledException` for login failures. | Pure POJO; no `HttpServletRequest` knowledge. |
| `SessionService` (`DbSessionService`) | Issue / validate / invalidate opaque session tokens. Stores `sha256(rawToken)` as PK. TTL = 8 h. | Interface keeps the door open for an in-memory or Redis impl later without touching `AuthCookieFilter`. |
| `AuthCookieFilter` | Pre-controller filter that reads `AUTH_SESSION` cookie, calls `SessionService.validate`, populates `SecurityContext` with an `AuthenticatedUser` principal. Runs for every request, including public ones (no-op when cookie absent). | Spring `OncePerRequestFilter`. |
| `EmailVerificationTokenService` / `PasswordResetTokenService` | Mint single-use, time-bound tokens; consume on use. Hash at rest. TTL = 24 h / 30 min respectively. | Stateless services over the corresponding DAO + `TokenHashing` util. |
| `MailService` (`SmtpMailService`) | Build + send plaintext verify and reset emails. Reads `app.mail.from`, `app.base-url` from config. | Interface so future template engine / Mailgun client / outbox queue can drop in. |

### 5.3 Persistence Schema (Auth-Owned Tables)

**Migrations**

| Version | Adds |
|---|---|
| `V14` | `email_verified BOOL NOT NULL DEFAULT FALSE` on `users` |
| `V15` | `auth_session` |
| `V16` | `email_verification_token` |
| `V17` | `password_reset_token` |
| `V18` | Relax `address_id` (nullable, non-unique) |
| `V20` | `email_change_token` |

Plus a functional index `idx_users_email_lower` for case-insensitive email lookups.

**Tables**

| Table | Purpose | Owner migration |
|---|---|---|
| `users` (extended) | `email_verified BOOLEAN NOT NULL`. `address_id` relaxed to nullable / non-unique. | `V14`, `V18` |
| `auth_session` | Persistent session rows: `token_hash CHAR(64) PK`, `user_id`, `created_at`, `expires_at`. | `V15` |
| `email_verification_token` | Single-use email confirmation tokens. | `V16` |
| `password_reset_token` | Single-use password reset tokens. | `V17` |
| `email_change_token` | Single-use email change confirmation tokens. | `V20` |

**Token table shape** — all three token tables share one shape: PK `token_hash CHAR(64)` (hex SHA-256 of the raw value), `user_id` FK with `ON DELETE CASCADE`, `created_at`, `expires_at`, `consumed_at` (single-use). The cookie or link carries the **raw** token; only its hash is stored — a read-only DB leak yields nothing usable. CASCADE makes "delete user → sessions gone" free.

**TTLs** (compile-time constants)

| Token | TTL |
|---|---|
| Session | 8 hours |
| Email verification | 24 hours |
| Password reset | 30 minutes |
| Email change | short-lived |

### 5.4 Auth Module Map

```
com/zhaw/backend
├── controller/
│   ├── AuthController          /api/auth/*  (register, verify, login, logout, whoami,
│   │                                         password-reset, verify-email-change)
│   ├── DevAuthController       /api/auth/dev-login  (@Profile("dev"))
│   └── UserController          /api/users/me/{password-change, email-change, name-change, delete-account}
├── security/
│   ├── SecurityConfig          filter chain, CORS, BCrypt(12), HSTS, problem+json 401/403
│   ├── AuthCookieFilter        cookie to SecurityContext per request
│   ├── AuthenticatedUser       principal (userId + username)
│   ├── CurrentUserResolver     read principal from Authentication
│   ├── HttpPermissionService   chain-level authorization (http_permissions table, V19/V21)
│   └── TokenHashing            SHA-256 + CSPRNG token mint
├── service/
│   ├── session/{SessionService, DbSessionServiceImpl}
│   ├── auth/{AuthService(Impl), EmailVerificationTokenService,
│   │          PasswordResetTokenService(Impl), EmailChangeTokenService}
│   └── mail/{MailService, SmtpMailServiceImpl}
├── model/dto/auth/  RegisterRequest, LoginRequest, DevLoginRequest, VerifyEmailRequest,
│                    EmailRequest (resend + reset-request), PasswordResetConfirmRequest,
│                    PasswordChangeRequest, ChangeEmailRequest, ChangeUsernameRequest
└── config/  MailConfig, RootConfig, AppConfig
```

---

## 6. Runtime View - Auth Flows

### 6.1 Registration → Verification → First Login

```mermaid
sequenceDiagram
    participant C as Client
    participant AC as AuthController
    participant AS as AuthService
    participant SS as SessionService
    participant UD as UserDao
    participant VTS as EmailVerificationTokenService
    participant MS as MailService
    participant SMTP as SmtpServer

    C->>AC: POST /register {u,e,p}
    AC->>AS: register(u,e,p)
    AS->>UD: findByUsername
    AS->>UD: findByEmail
    AS->>UD: save(new user)
    AS->>VTS: issue(userId)
    VTS-->>AS: rawToken
    AS->>MS: sendVerificationEmail(email, username, rawToken)
    MS->>SMTP: SMTP send
    AC-->>C: 201 + UserResponseDto

    Note over C,SMTP: user opens email, clicks verify link, frontend POSTs raw token

    C->>AC: POST /verify-email {token}
    AC->>AS: verifyEmail(token)
    AS->>VTS: lookupValid(token)
    alt token valid
        AS->>UD: markEmailVerified(userId)
        AS->>VTS: markConsumed(token)
        AC-->>C: 204
    else token invalid or expired
        AC-->>C: 400 + {message: Invalid or expired token}
    end

    C->>AC: POST /login {u,p}
    AC->>AS: authenticate(u,p)
    Note over AS: findByUsername / passwordEncoder.matches, email_verified != false ✓, AuthResult(userId, username, role)
    AS-->>AC: AuthResult(userId, username, role)
    AC->>SS: createSession(result.userId())
    SS-->>AC: rawToken
    AC-->>C: 200 + Set-Cookie: AUTH_SESSION=rawToken + body {username, role}
```

### 6.2 Failed Login Variants

```mermaid
flowchart TD
    A[authenticate] -->|user not found| B["BadCredentialsException → 401"]
    A -->|wrong password| C["BadCredentialsException → 401"]
    A -->|email_verified=false| D["DisabledException → 403 {message: email_not_verified}"]
```

There is no `LockedException` / 423 path. Brute-force resistance is delegated to BCrypt cost.

### 6.3 Password Reset

```mermaid
sequenceDiagram
    participant C as Client
    participant AC as AuthController
    participant AS as AuthService
    participant UD as UserDao
    participant RTS as PasswordResetTokenService
    participant SS as SessionSvc
    participant MS as MailService

    C->>AC: POST /password-reset/request {email}
    AC->>AS: requestPasswordReset(email)
    AS->>UD: findByEmail
    Note over AS: user verified ✓
    AS->>RTS: invalidateAllForUser(userId)
    AS->>RTS: issue(userId) → rawToken
    AS->>MS: sendPasswordResetEmail(email, username, rawToken)
    AC-->>C: 204

    C->>AC: POST /password-reset/confirm {token, newPassword}
    AC->>AS: confirmPasswordReset(token, newPassword)
    AS->>RTS: lookupValid(token)
    alt token valid
        AS->>UD: setPasswordHash(userId, bcryptHash)
        AS->>RTS: markConsumed(token)
        AS->>SS: invalidateAllForUser(userId)
        Note over SS: every cookie now invalid
        AC-->>C: 204
    else token invalid or expired
        AC-->>C: 400 + {message: Invalid or expired token}
    end
```

Idempotent / silent on unknown email - the response is always `204` regardless of whether the email belongs to a real account, to prevent enumeration.

### 6.4 Per-Request Authentication

```mermaid
sequenceDiagram
    participant H as HTTP Request
    participant F as AuthCookieFilter
    participant SS as SessionService

    H->>F: GET /api/users/42 (Cookie: AUTH_SESSION=raw)
    Note over F: token != null && getAuthentication() == null ✓
    F->>SS: validate(raw)
    Note over SS: sha256(raw) lookup, expiresAt.isBefore(now) → delete+empty, load User → role
    SS-->>F: Optional[SessionRecord]
    Note over F: if present → AuthenticatedUser → SecurityContext
    F->>H: filterChain.doFilter(...)
    Note over H: controller proceeds with @PreAuthorize + principal.userId
```

`AuthCookieFilter` runs unconditionally; for unauthenticated requests it simply leaves the security context empty and Spring's authorization rules answer 401/403 downstream.

### 6.5 Resend Verification Email

```mermaid
sequenceDiagram
    participant C as Client
    participant AC as AuthController
    participant AS as AuthService
    participant UD as UserDao
    participant VTS as EmailVerificationTokenService
    participant MS as MailService

    C->>AC: POST /api/auth/resend-verification {email}
    AC->>AS: resendVerification(email)
    AS->>UD: findByEmail
    Note over AS: silent no-op if not found or already verified
    AS->>VTS: invalidateAllForUser(userId)
    AS->>VTS: issue(userId)
    VTS-->>AS: rawToken
    AS->>MS: sendVerificationEmail(email, username, rawToken)
    AC-->>C: 204
```

Always returns `204` regardless of whether the email is known, to prevent enumeration.

### 6.6 In-App Password Change

```mermaid
sequenceDiagram
    participant C as Client
    participant UC as UserController
    participant AS as AuthService
    participant UD as UserDao
    participant SS as SessionService

    C->>UC: POST /api/users/me/password-change {currentPassword, newPassword} (Cookie: AUTH_SESSION=raw)
    Note over UC: currentUserResolver.userIdOf(authentication) — 401 if null
    UC->>AS: changePassword(userId, currentPassword, newPassword)
    AS->>UD: findById(userId)
    AS->>AS: passwordEncoder.matches(currentPassword, hash)
    alt current password correct
        AS->>UD: setPasswordHash(userId, newHash)
        AS->>SS: invalidateAllForUser(userId)
        Note over SS: all sessions including caller's revoked — client must log in again
        UC-->>C: 204
    else wrong current password
        UC-->>C: 400 + {message: wrong_current_password}
    end
```

---

## 7. Crosscutting Concepts (Auth-Relevant)

### 7.1 HTTP Authentication Posture

| Concern | Decision | Where enforced |
|---|---|---|
| Cookie attributes | `HttpOnly`, `Secure` (when `request.isSecure()`), `SameSite=Lax`, `Path=/`, `Max-Age=8h` | `AuthController.sessionCookie(...)` |
| CSRF | Disabled. JSON-only API; SameSite=Lax cookie blocks cross-site form posts. | `SecurityConfig.securityFilterChain` (with class-level rationale) |
| CORS | Origin allowlist from `app.cors.allowed-origins` (CSV). `AllowCredentials=true`. No wildcard. | `SecurityConfig.corsConfigurationSource` |
| HSTS | `max-age=31536000` | `SecurityConfig.headers().httpStrictTransportSecurity(...)` |
| Password storage | BCrypt strength 12 (≈ 250 ms / hash) | `SecurityConfig.passwordEncoder()` |
| Token storage | Random 32-byte hex; sha256-hashed at rest | `TokenHashing` util used by all three token services |
| Session model | Stateless Spring Security policy + custom cookie filter; sessions held in DB, not `HttpSession` | `SessionCreationPolicy.STATELESS` + `AuthCookieFilter` |
| Authorization | Two layers: URL patterns in `SecurityConfig`, plus `@PreAuthorize` SpEL using `authentication.principal.userId` for ownership checks | `SecurityConfig` + `UserController.@PreAuthorize` |

### 7.2 Configuration Surface

All auth-related configuration is read from environment variables (or `backend/.env` for IDE runs) via `@Value` placeholders. Defaults are tuned for local Mailpit so the app boots with no secrets.

| Property | Default | Used by |
|---|---|---|
| `spring.mail.host` | `localhost` | `MailConfig` |
| `spring.mail.port` | `1025` | `MailConfig` |
| `spring.mail.username` | (empty) | `MailConfig` |
| `spring.mail.password` | (empty) | `MailConfig` |
| `spring.mail.properties.mail.smtp.auth` | derived (false if username blank, true otherwise) | `MailConfig` |
| `spring.mail.properties.mail.smtp.starttls.enable` | `false` | `MailConfig` |
| `app.mail.from` | `no-reply@zurimpact.local` | `SmtpMailService` |
| `app.base-url` | `http://localhost:8080` | `SmtpMailService` (verify / reset link prefix) |
| `app.cors.allowed-origins` | `http://localhost:5173,http://localhost:3000` | `SecurityConfig` |
| `spring.profiles.active` | (none) | gates `DevAuthController`, must be `dev` to expose `/api/auth/dev-login` |

TTLs and thresholds are compile-time constants (`SESSION_TTL_SECONDS = 8h`, verify TTL = 24 h, reset TTL = 30 min) - no need to surface them as runtime properties for this scope.

### 7.3 Local Mail Setup (Mailpit)

Local development uses [Mailpit](https://mailpit.axllent.org/) as a no-account SMTP catcher. It is wired into `local-env/docker-compose.yaml` and reachable at `http://localhost:8025` for the captured-mail UI. Backend defaults (`spring.mail.host=localhost`, `port=1025`, no auth) target it directly.

### 7.4 Auth Test Coverage

| Test class | What it covers |
|---|---|
| `AuthServiceTest` | All service paths |
| `AuthControllerTest` | register / verify / login / logout / whoami / reset / verify-email-change, incl. 409 + problem+json |
| `UserControllerTest` | All `/me/*` plus getUser / getUserActions |
| `DevAuthControllerTest` | dev-login 200 + 404 |
| `SessionServiceTest` | Token hashing, validate, expiry, invalidate |
| `AuthCookieFilterTest` | Cookie to principal, happy path + negatives |
| `{EmailVerification,PasswordReset}TokenServiceTest` | issue, lookupValid, markConsumed |
| `SecurityConfigTest` | CORS allowlist, BCrypt cost 12 |
| `GlobalExceptionHandlerTest` | problem+json wire format |

Full HTTP/Flyway integration is Testcontainers-gated by Docker.

### 7.5 Known Limitations

- **Mail-on-register is in-transaction.** SMTP outage rolls back register. Acceptable for scope; production would use a post-commit outbox.
- **No rate limiting / account lockout** (ADR-013). Mitigated by BCrypt cost 12 + edge throttling.
- **Sessions are single-DB.** No cross-region replication; fine for one cluster.

### 7.6 Forward-Compatibility Boundary for OAuth

The single domain entry point that produces an authenticated principal is `AuthService.authenticate(...) → SessionService.createSession(...)`. Adding OAuth later means:
1. A new `OAuthLoginController` that calls a future `authService.linkOrCreateFromExternal(provider, externalId, claims)`.
2. A new table `user_external_identity(provider, external_id, user_id)`.
3. The same `SessionService.createSession(...)` is reused - the cookie format does not change.

`User` stays provider-agnostic; `password_hash` may become nullable when OAuth lands. `AuthCookieFilter` does not care how a session was created.

---

## 8. Auth API Reference

JSON in/out. Cookies are `HttpOnly` + `Secure` + `SameSite=Lax`. `@Valid` bodies return **400** `validation-error` with a field-level `errors[]`. All error bodies are `application/problem+json`.

### Public Endpoints

| Method, path | Success | Errors (`detail`) |
|---|---|---|
| `POST /auth/register` | 201 `{username,email}` | 409 `username_taken` / `email_taken` |
| `POST /auth/verify-email` | 204 | 400 `Invalid or expired token` |
| `POST /auth/resend-verification` | 204 (always) | none (silent) |
| `POST /auth/login` | 200 `{username,role}` + cookie | 401 `Invalid username or password`; 403 `email_not_verified` |
| `POST /auth/password-reset/request` | 204 (always) | none (silent) |
| `POST /auth/password-reset/confirm` | 204 | 400 `Invalid or expired token` |
| `POST /auth/verify-email-change` | 204 | 400 `Invalid or expired token` |

Register constraints (`RegisterRequest`): username 3–50 chars, valid email up to 255, password 8–100.

### Authenticated Endpoints

| Method, path | Success | Errors (`detail`) | Authz |
|---|---|---|---|
| `POST /auth/logout` | 204 + clears cookie | 401 | session |
| `GET /auth/whoami` | 200 `{id,username,roles,emailVerified}` | 401 | session |
| `POST /users/me/password-change` | 204 (all sessions revoked) | 400 `wrong_current_password`; 401 | self |
| `POST /users/me/email-change` | 202 `{message:verification_sent}` | 409 `email_in_use`; 404; 401 | self |
| `POST /users/me/delete-account` | 200 | 401 | self |
| `GET /users/{id}` | 200 `UserResponseDto` | 403; 404 | self or ADMIN |
| `GET /users/me/actions?active=` | 200 list | 401 | self |
| `GET /users/{id}/actions?active=` | 200 list | 403 | ADMIN only |

### Dev-Only (`spring.profiles.active=dev`)

`POST /auth/dev-login {username}` — 200 + cookie with no password check, or 404 if user unknown. Not registered outside the `dev` profile (returns 404 from dispatcher in production).

---

## 9. Architecture Decision Records

### ADR-001 - Monolithic Architecture

`Status`: Accepted

**Context**

We need to decide on an overall backend architecture. Given a 9-person student team and a 3-month development timeline, we must balance future scalability with development speed and operational simplicity. Microservices would require separate deployments, inter-service communication, and distributed debugging - significant overhead for an MVP.

**Decision**

We build a modular monolith rather than a microservices architecture. Clear module boundaries are enforced from the start to allow future service extraction if needed.

**Considered Alternatives**

* `Microservices`: Each domain (users, actions, vouchers) deployed as an independent service.
* `Unstructured Monolith`: Single deployable without enforced module boundaries.

**Consequences**

Positive:
* Faster development and debugging within a single codebase.
* Single deployment reduces DevOps complexity significantly.
* Easier initial development for a part-time student team.

Negative:
* All services share the same deployment lifecycle; one failing component can affect the whole application.
* Horizontal scaling requires replicating the entire application.
* Requires disciplined module boundaries to prevent tight coupling that would block future extraction.

### ADR-002 - PostgreSQL as Primary Database

`Status`: Accepted

**Context**

We need to select a primary database for all persistent data. The platform handles credit transactions (requiring strong consistency) and GPS-based action verification (requiring geospatial query support). The choice must also account for team familiarity given the 3-month timeline.

**Decision**

We use PostgreSQL 16 for all persistent data storage.

**Considered Alternatives**

* `MySQL`: Similar relational database but weaker native geospatial support.
* `MongoDB`: Flexible document schema but lacks ACID transaction guarantees needed for credit operations.

**Consequences**

Positive:
* ACID guarantees ensure credit transaction integrity.
* Native geospatial support via PostGIS for GPS action verification features.
* Team familiarity reduces onboarding and learning curve.

Negative:
* Requires a careful indexing strategy for performance at scale.
* Single point of failure without replication - accepted risk for MVP scope.

### ADR-003 - Separated Frontend Deployment

`Status`: Accepted

**Context**

We need to decide how to host the React frontend. Options range from serving it directly from the Java backend to deploying it as an independent static application. The choice affects deployment complexity, CORS configuration, and the separation between API and UI concerns.

**Decision**

The React SPA is hosted separately from the backend as static files. The backend is a pure REST API with no responsibility for serving frontend assets.

**Considered Alternatives**

* `Co-located Deployment`: Serve the frontend as static resources from the same Java server (e.g., via Spring's static resource handler).
* `Server-Side Rendering`: Render pages server-side using a framework such as Next.js.

**Consequences**

Positive:
* Backend simplified to a pure REST API with no UI concerns.
* Frontend and backend can be scaled and deployed independently.
* Clean separation of concerns between UI and API teams.

Negative:
* Requires explicit CORS configuration on the backend.
* Two separate deployment pipelines must be maintained.

### ADR-004 - Jackson @JsonTypeInfo for SubTask Polymorphism

`Status`: Accepted

**Context**

The `SubTask` domain supports multiple types (e.g., GPS check-in, QR scan) that share a common base but carry type-specific fields and validation constraints. We must choose a deserialization strategy for `SubTaskDto` at the REST API boundary: a polymorphic type hierarchy or a flat DTO with optional fields for every subtype.

**Decision**

We retain Jackson `@JsonTypeInfo` / `@JsonSubTypes` on `SubTaskDto` for polymorphic deserialization. We do not refactor to a flat DTO with optional fields.

**Considered Alternatives**

* `Flat DTO with optional fields`: A single `SubTaskDto` with nullable fields covering every subtype; type detected via a discriminator field at the service layer.

**Consequences**

Positive:
* Type safety at API boundary - missing or unknown `type` discriminator fails fast with HTTP 400 rather than silently producing incomplete data.
* Each subtype carries only its own fields and validation constraints; no accumulation of unrelated nullable fields as new subtypes are added.
* Service-layer `instanceof` dispatch pairs naturally with actual subclasses.

Negative:
* Every new SubTask type requires a new entity class, a new DTO class, a new `@JsonSubTypes.Type` entry on `SubTaskDto`, and a new `instanceof` branch in `ActionServiceImpl`.
* API consumers must include the `"type"` discriminator in each subTask payload.
* Lombok `@SuperBuilder` must be used on both parent and subtype DTOs for builder inheritance to work correctly.

### ADR-005 - GitOps with ArgoCD as Deployment Strategy

`Status`: Accepted

**Context**

We need to decide how to deploy our Kubernetes manifests reliably, transparently, and consistently to the ZHAW clusters (Staging and Prod). Traditional push-based deployments from a CI pipeline (where GitHub Actions executes kubectl apply) carry the risk of configuration drift, as manual changes made directly in the cluster are not overwritten or tracked in version control.

**Decision**

We decided to adopt a pull-based GitOps approach using ArgoCD.

* `Single Source of Truth`: The entire state of the infrastructure is continuously versioned in Git.
* `Drift Correction`: ArgoCD automatically detects and overwrites manual cluster modifications (e.g., via kubectl edit) with the desired state from Git (autosync).
* `Enhanced Security`: The CI pipeline does not require extensive administrative access (Kubeconfig) to the cluster, as the cluster (ArgoCD) pulls the changes itself.

**Considered Alternatives**

* `Push-based Deployment (CI/CD)`: GitHub Actions pushes directly to the K8s cluster.
* `Manual Deployment`: Executing kubectl apply from a local machine.

**Consequences**

Positive:
* High transparency and trivial rollbacks to previous versions.
* Automated synchronization for Staging and controlled synchronization (requiring manual PR approval) for Production.

Negative:
* Steeper initial learning curve for the team to understand ArgoCD concepts.
* Requires strict team discipline: "Git is the only way."

### ADR-006 - Separation of Application and Infrastructure Repositories

`Status`: Accepted

**Context**

Where should we store our Kubernetes manifests? Keeping infrastructure files in the same repository as the application code (Frontend/Backend) means that every minor change to a K8s manifest triggers a full application build (including tests and SonarQube scans). It also blurs the lines between Continuous Integration (building) and Continuous Deployment (delivering).

**Decision**

We manage all Kubernetes configurations in a dedicated repository (`ZurImpact/Infrastructure`).

* `Separation of Concerns`: CI (building & testing code) occurs in the App-Repo, while CD (updating infrastructure state) occurs in the Infra-Repo.
* `Specific Validation`: We can run specialized pre-commit checks (yamllint, kubeconform, checkov) in the Infra-Repo without slowing down the developers' code pipeline.
* `Security & Stability`: Prevents accidental infrastructure deployments triggered by pure application code changes.

**Considered Alternatives**

* `Monorepo`: Infrastructure code resides in the same repository as the Backend and Frontend code.

**Consequences**

Positive:
* Clean repositories and fast, purpose-built CI pipelines.

Negative:
* Developers must work across two repositories (e.g., the CI job must create an automated PR in the Infra-Repo when a new image is built).

### ADR-007 - Tiered Deployment Strategy (Helm, Kustomize, Plain YAML)

`Status`: Accepted

**Context**

Our infrastructure encompasses diverse workloads: external stateful services (PostgreSQL), our own frequently updated applications deployed across multiple environments (Frontend, Backend), and simple single-environment tools. What tooling should we use for template management to keep things efficient?

**Decision**

We use a three-tiered strategy orchestrated via ArgoCD:
1. **Helm:** Exclusively for complex, external third-party services (PostgreSQL). We do not store the full charts; we only reference the upstream chart and manage our environment-specific `values.yaml` files.
2. **Kustomize:** For our internal applications that run in both environments using the `base` and `overlays` concept.
3. **Plain YAML:** For static and single-environment deployments.

We apply the right tool for the job to avoid over-engineering. Kustomize elegantly solves the DRY (Don't Repeat Yourself) principle for our own apps, while we rely on the robustness of official community Helm charts for PostgreSQL. Plain YAML is sufficient for single-environment tools where templating would just add unnecessary complexity.

**Considered Alternatives**

* `Helm exclusively`: Causes massive administrative overhead (over-engineering) for our simple, internal apps.
* `Kustomize exclusively`: Managing complex stateful services (like databases) manually via Kustomize is error-prone and hard to keep updated.
* `Plain YAML exclusively`: Leads to severe code duplication between Staging and Production for the Frontend and Backend.

**Consequences**

Positive:
* Maximum maintenance efficiency. Database upgrades are trivial, while application overlays remain readable.

Negative:
* Developers need to understand the concepts of three different deployment methodologies.

### ADR-008 - Manual Secret Management in Kubernetes

`Status`: Accepted

**Context**

GitOps dictates that the entire infrastructure state must reside in Git. Simultaneously, security best practices strictly prohibit storing sensitive data (database passwords, API keys) in plaintext within version control.

**Decision**

We create all secrets manually within the respective Kubernetes namespaces and only reference them by name in our GitOps manifests.

This is a pragmatic compromise based on infrastructural constraints. The provided ZHAW infrastructure currently does not offer a native GitOps-ready solution for encrypted secrets. Setting up and maintaining a custom key management operator would exceed the scope and time limits of this student project. Manual creation is the safest fallback to keep credentials out of Git.

**Considered Alternatives**
* `Sealed Secrets / External Secrets Operator`: Automated encryption in Git, decrypted inside the cluster.
* `SOPS (Secrets OPerationS)`: Encrypting YAML files prior to committing.

**Consequences**

Positive:
* No compromised credentials leak into version control.
* Zero additional infrastructure overhead for maintaining encryption operators.

Negative:
* Partially breaks the pure GitOps philosophy: In the event of a complete namespace loss (Disaster Recovery), secrets must be manually recreated before ArgoCD can successfully sync the applications.

### ADR-009 - Zero-Trust Network Policies (Default Deny)

`Status`: Accepted

**Context**

How do we secure communication within our Kubernetes namespaces to prevent lateral movement? If a pod is compromised (e.g., via a vulnerability in the Frontend), the attacker should not have unrestricted access to the entire internal network, especially the database.

**Decision**

We implement a `Default Deny All` policy per namespace, combined with explicit, component-specific allow-lists (Micro-Segmentation).

This aligns with the Zero-Trust approach and modern security best practices. Every component (Frontend, Backend, DB) has a dedicated NetworkPolicy defining exactly which incoming and outgoing connections are permitted (e.g., the Frontend can reach the Backend, but only the Backend is allowed to communicate with the database).

**Considered Alternatives**

* `Default Allow`: No NetworkPolicies (the default Kubernetes behavior).
* `Namespace Isolation`: Only blocking traffic originating from outside the cluster or from other namespaces.

**Consequences**

Positive:
* Drastically minimizes the attack surface and limits the blast radius of potential security incidents.

Negative:
* Higher initial configuration effort.
* Adding new services or changing ports requires immediate updates to the NetworkPolicies; otherwise, connections will silently fail, which can complicate debugging.

### ADR-010 - Cookie-Based Opaque Sessions over JWT

`Status`: Accepted

**Context**

We need to choose between stateless JWTs and server-side opaque sessions for authentication.

**Decision**

Server-side session table with an opaque cookie token (`AUTH_SESSION`), not stateless JWTs.

**Considered Alternatives**

* `Stateless JWTs`: Bearer tokens signed by the server, validated client-side without a DB lookup.

**Consequences**

Positive:
* Revocation is trivially implemented → delete the row.
* A row in `auth_session` is the source of truth for "who is logged in" (forensics).
* Cookie attributes (`HttpOnly`, `Secure`, `SameSite=Lax`) protect against XSS/CSRF cookie inclusion.
* Cleanly extensible to OAuth later: external IdP issues its token - backend exchanges for the same opaque cookie session.

Negative:
* One indexed PK lookup per authenticated request → negligible at this scale.
* JWT revocation requires a denylist anyway, which negates the statelessness advantage for this use case.

### ADR-011 - Hashed-at-Rest Session and Email/Reset Tokens

`Status`: Accepted

**Context**

Session and reset tokens stored in plaintext in the database represent a risk: a read-only DB leak (SQL injection on a different table, accidental dump) would yield valid credentials.

**Decision**

The cookie carries a 32-byte hex random token; the database stores `sha256(token)` as the primary key. The same `TokenHashing` utility is reused for session, verification, and reset tokens.

**Considered Alternatives**

* `Plaintext storage`: Store the raw token directly as the PK.

**Consequences**

Positive:
* A read-only DB leak does not yield valid session cookies or reset tokens.
* Negligible code cost - one shared `TokenHashing` utility covers all three token types.

Negative:
* Tokens cannot be reconstructed server-side after issue (intentional).
* Session lookup uses `sha256(cookieValue)` as the PK - callers must always hash before querying.

### ADR-012 - Block Login Until Email Verified

`Status`: Accepted

**Context**

Without email verification, a registrant can use any email address → including one they don't own → to accumulate reward credits before the real owner notices. The API also needs a clear distinction between "wrong password" and "email not yet verified".

**Decision**

A registered account cannot log in until it consumes an email-verification token.

**Considered Alternatives**

* `Optimistic login`: Allow login immediately, prompt for verification later.

**Consequences**

Positive:
* Prevents spammers from creating accounts under others' email addresses.
* Confirms address ownership before any reward credits grow.

Negative:
* Login responses must return `403 email_not_verified` distinct from `401 invalid credentials`.
* Local development requires a working SMTP path (Mailpit recommended - see §7.3).

### ADR-013 - Auth Scope Boundary

`Status`: Accepted

**Context**

Rate limiting, account lockout, and audit logging are commonly bundled with authentication. We need to decide whether the auth subsystem owns these concerns or delegates them.

**Decision**

The auth subsystem does **not** ship rate limiting, account lockout, or an `auth_event` audit table.

**Considered Alternatives**

* `In-application rate limiting`: Track failed attempts per IP/user in memory or Redis.
* `Dedicated audit table`: Log all authentication events to `auth_event`.

**Consequences**

Positive:
* In-memory rate limiting resets on restart and gives near-zero protection against distributed attackers - that job belongs at the edge (Nginx, Cloudflare).
* BCrypt strength 12 already throttles brute force to a few guesses per second per worker.
* SLF4J / Logback already capture authentication-related warnings - a dedicated audit table adds DB load with no consumer.

Negative:
* Five wrong logins return `401`, not `423`. Documented as intentional.
* Audit trail or distributed throttling must be implemented at the edge or in a separate observability stack.

### ADR-014 - Client-Side State Management

`Status`: Accepted

**Context**

The application requires a state management strategy for its React frontend. State includes both local UI state and server-derived data fetched via REST APIs. We need to decide whether to use React's built-in Context API or adopt Redux Toolkit as the central state management solution.

**Decision**

The frontend uses **Redux Toolkit (RTK)** as its primary state management layer. React Context is reserved exclusively for narrow, static concerns such as theme and locale.

**Considered Alternatives**

* `React Context + useReducer`: Manage global state through one or more context providers, pair with `useReducer` for complex transitions, and handle API calls manually via `useEffect` or a custom hook.

**Consequences**

Positive:

* `createSlice` enforces immutable updates via Immer and co-locates reducers with action creators, reducing the surface area for state bugs.
* Redux DevTools give full action history, state diff inspection, and time-travel debugging.
* Middleware support (`redux-thunk`, custom middleware) provides a well-defined layer for side effects, logging, and analytics that Context does not accommodate.

Negative:

* Adds library to the bundle.
* Developers unfamiliar with Redux must learn slices, selectors and the dispatch/action mental model.
* For trivially small apps the ceremony of a store, slices, and provider wiring would be disproportionate

### ADR-015 - Package Manager Selection

`Status`: Accepted

**Context**

The project needs a consistent package manager for dependency installation, script execution, and CI/CD pipelines. Install and build times directly affect developer feedback loops and pipeline costs. We need to decide between npm and Yarn..

**Decision**

The project standardises on **Yarn 4** with **Plug'n'Play (PnP)** enabled as the sole package manager. The `node_modules` directory is eliminated in favour of Yarn's compressed dependency cache.

**Considered Alternatives**

* `npm`: Use the default Node.js package manager with `package-lock.json` and a conventional `node_modules` tree.
* `Yarn 4 with PnP`: Use Yarn Berry's zero-install architecture where dependencies are stored as compressed archives and resolved at runtime through a `.pnp.cjs` loader.

**Consequences**

Positive:

* PnP removes the `node_modules` extraction step entirely, installs complete in seconds rather than minutes, directly reducing CI pipeline duration and developer wait time.
* Strict dependency resolution catches phantom dependencies (packages used but not declared in `package.json`) at development time instead of failing silently in production.

Negative:

* Some third-party packages assume a `node_modules` layout and break under PnP.
* IDE tooling (TypeScript language server, ESLint) needs the `@yarnpkg/sdks` integration step to resolve imports correctly, an extra onboarding requirement for every developer.
* Developers accustomed to npm must learn Yarn-specific commands, configuration files (`.yarnrc.yml`), and the PnP debugging workflow.

### ADR-016 - Environment-Specific Mailing Architecture (Mailpit vs. Resend)

`Status`: Accepted

**Context**

The platform requires transactional email capabilities for critical user flows like account verification and password resets (as established in ADR-011 and ADR-012). We need a strategy that guarantees safe, observable testing in the staging environment without spamming real addresses, while ensuring reliable, high-deliverability email routing in production without the operational overhead of managing a custom mail server.

**Decision**

We implement a split mailing infrastructure based on the environment:

* Staging: We deploy Mailpit internally within the Kubernetes cluster (zi-staging namespace) using an external Helm chart with custom values. All staging emails are routed to this service and caught internally.

* Production: We use Resend (Free Tier) as an external SaaS mailing service to deliver actual emails to end users.

**Considered Alternatives**

* Self-hosted SMTP (e.g., Postfix) in Production: Requires managing domain reputation, DKIM/SPF/DMARC records, and IP blocklists. High operational risk and overhead for a 3-month student project.

* Resend in both Staging and Production: Consumes the free tier quota during testing and risks accidentally delivering test emails to real user addresses.

* Mailpit in Production: Mailpit is strictly an email testing tool and sinkhole; it does not act as an MTA (Mail Transfer Agent) to route emails to external providers like Gmail or Outlook.

**Consequences**

Positive:

* Zero cost: Resend's free tier limits are more than sufficient for the MVP's production scope, and Mailpit is open-source.

* Safe testing: Mailpit completely eliminates the risk of accidental spam in staging while providing a robust Web UI for developers to inspect HTML rendering, links, and headers.

* High Deliverability: Delegating production emails to Resend bypasses the complex reputation management and spam-filtering hurdles required for self-hosted mail servers.

Negative:

* External Dependency: Production registration and login flows (which block on email verification) are entirely dependent on Resend's uptime.

### ADR-017 - API Error Handling Format (RFC 9457 Problem Details)

`Status`: Accepted

**Context**

The backend exposes a JSON REST API consumed by the React frontend. Error responses were inconsistent: some endpoints returned a bare status code with no body, others ad-hoc `{"message": "..."}` maps, and one returned a raw string. The frontend had to guess the shape per call (reading `data.message`, `data.error`, or a plain string depending on the slice), error handling was scattered across components and slices, and some 5xx responses risked leaking stack traces. We need one machine-readable error contract for the whole API, and a single place that produces it.

**Decision**

All API errors use RFC 9457 (Problem Details for HTTP APIs), served as `application/problem+json` with the fields `type`, `title`, `status`, `detail`, `instance`, plus extension members (`errors` for field-level validation, `incidentId` on 5xx).

* Backend: services throw typed exceptions (an `ApiException` hierarchy carrying status, type slug, and title); controllers stay pass-throughs; a single `@RestControllerAdvice` (`GlobalExceptionHandler`, extending Spring's `ResponseEntityExceptionHandler`) renders the body.

* Security: filter-chain denials (401/403) are rendered by a custom `AuthenticationEntryPoint` and `AccessDeniedHandler`, because they never reach the dispatcher and so cannot use the controller advice.

* Frontend: a single helper module (`problemDetail.ts`) parses the body into a typed model and derives the user-facing message.

**Considered Alternatives**

* Ad-hoc per-endpoint bodies (status quo): keep `{"message": ...}` maps and bare statuses, documented informally. Rejected because every client must special-case each endpoint and there is no enforceable "never leak internals" guarantee.

* A custom in-house error envelope: define a proprietary shape such as `{code, message, fields}` with a global handler. Rejected because it reinvents an existing standard with no tooling or documentation benefit.

* Spring Boot's `spring.mvc.problemdetails.enabled` flag: not applicable. This is plain Spring MVC (WAR on external Tomcat), not Spring Boot, so the flag does not exist; the equivalent is wired manually through the controller advice.

**Consequences**

Positive:

* One contract across every endpoint. The frontend parses errors in one place instead of guessing per call.

* `type` slugs give stable, machine-readable error categories that are independent of the human-readable `detail`.

* RFC 9457 is a published standard, so it is self-documenting and tooling-friendly for clients, API docs, and monitoring.

* The `errors` extension carries field-level validation, and `incidentId` correlates a client-visible 5xx to a server log line without leaking internals.

* Centralised rendering removes try/catch-to-status boilerplate from controllers and makes "never return a stack trace" enforceable in a single method.

Negative:

* Requires a typed exception hierarchy and discipline (services throw, controllers do not translate), which is a learning curve for contributors used to returning `ResponseEntity` error bodies.

* The advice must be hidden from springdoc (`@Hidden`), because springdoc cannot introspect `ResponseEntityExceptionHandler`'s inherited handlers, and excluded from the root component scan to avoid a duplicate bean. These are non-obvious wiring details.

* The security 401/403 path cannot reuse the controller advice, so the Problem Detail format is produced in two places.

* The backend `detail` text is English; surfaces that display it raw are not localized (a deliberate trade-off documented in the frontend error-handling guide).


---


## 10. Quality Requirements

| Quality Goal | Strategy | Implementation |
| ------------ | -------- | -------------- |
| **Security** | Defense in depth | Cookie-based session auth, HTTPS only, input validation, SQL injection prevention, OWASP guidelines |
| **Performance** | Caching and optimization | DB query optimization, lazy loading in UI, CDN for assets |
| **Usability** | User-centered design | Mobile-first responsive design, user testing sessions, intuitive navigation |
| **Reliability** | Error handling and monitoring | Try-catch blocks, graceful degradation, health checks, logging and monitoring |
| **Maintainability** | Clean code practices | Modular architecture, code reviews, comprehensive documentation, automated testing |
