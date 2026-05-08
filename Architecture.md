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
| **Leaflet / React-Leaflet** | JavaScript library | — | Geolocation display, map rendering |
| **PostgreSQL** | Database driver | TCP/SSL | Persistent data storage |

**Data formats:** JSON over HTTPS (client–server) · SQL (database) · environment variables (configuration)

---

## 4. Solution Strategy

### Technology Decisions

**Frontend:**
- **React 19** with TypeScript — component-based, strong typing, team familiarity
- **Tailwind CSS** — rapid responsive design, mobile-first
- **React Router** — client-side routing
- **i18next** — internationalization framework

**Backend:**
- **Java 21** — team familiarity
- **PostgreSQL 16** — team familiarity

**Infrastructure:**
- **ZHAW Kubernetes cluster** — container orchestration and hosting
- **Rancher** — Kubernetes management interface
- **ArgoCD** — GitOps continuous deployment
- **GitHub Actions** — CI/CD pipeline

**Development Tools:**
- **GitHub** — version control, project management
- **Figma** — design collaboration
- **Atlassian Jira** — issue tracking and sprint management

### Organizational Decisions

**Development Process:**
- **Methodology:** Kanban Agile — Caretaker model with 2-week sprints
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

---

## 9. Architecture Decision Records

### ADR-001 — Monolithic Architecture

`Status`: Accepted

**Context**

We need to decide on an overall backend architecture. Given a 9-person student team and a 3-month development timeline, we must balance future scalability with development speed and operational simplicity. Microservices would require separate deployments, inter-service communication, and distributed debugging — significant overhead for an MVP.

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

### ADR-002 — PostgreSQL as Primary Database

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
* Single point of failure without replication — accepted risk for MVP scope.

### ADR-003 — Separated Frontend Deployment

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

### ADR-004 — Jackson @JsonTypeInfo for SubTask Polymorphism

`Status`: Accepted

**Context**

The `SubTask` domain supports multiple types (e.g., GPS check-in, QR scan) that share a common base but carry type-specific fields and validation constraints. We must choose a deserialization strategy for `SubTaskDto` at the REST API boundary: a polymorphic type hierarchy or a flat DTO with optional fields for every subtype.

**Decision**

We retain Jackson `@JsonTypeInfo` / `@JsonSubTypes` on `SubTaskDto` for polymorphic deserialization. We do not refactor to a flat DTO with optional fields.

**Considered Alternatives**

* `Flat DTO with optional fields`: A single `SubTaskDto` with nullable fields covering every subtype; type detected via a discriminator field at the service layer.

**Consequences**

Positive:
* Type safety at API boundary — missing or unknown `type` discriminator fails fast with HTTP 400 rather than silently producing incomplete data.
* Each subtype carries only its own fields and validation constraints; no accumulation of unrelated nullable fields as new subtypes are added.
* Service-layer `instanceof` dispatch pairs naturally with actual subclasses.

Negative:
* Every new SubTask type requires a new entity class, a new DTO class, a new `@JsonSubTypes.Type` entry on `SubTaskDto`, and a new `instanceof` branch in `ActionServiceImpl`.
* API consumers must include the `"type"` discriminator in each subTask payload.
* Lombok `@SuperBuilder` must be used on both parent and subtype DTOs for builder inheritance to work correctly.

### ADR-005 — GitOps with ArgoCD as Deployment Strategy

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

### ADR-006 — Separation of Application and Infrastructure Repositories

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

### ADR-007 — Tiered Deployment Strategy (Helm, Kustomize, Plain YAML)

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

### ADR-008 — Manual Secret Management in Kubernetes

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

### ADR-009 — Zero-Trust Network Policies (Default Deny)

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

---

## 10. Quality Requirements

| Quality Goal | Strategy | Implementation |
| ------------ | -------- | -------------- |
| **Security** | Defense in depth | Cookie-based session auth, HTTPS only, input validation, SQL injection prevention, OWASP guidelines |
| **Performance** | Caching and optimization | DB query optimization, lazy loading in UI, CDN for assets |
| **Usability** | User-centered design | Mobile-first responsive design, user testing sessions, intuitive navigation |
| **Reliability** | Error handling and monitoring | Try-catch blocks, graceful degradation, health checks, logging and monitoring |
| **Maintainability** | Clean code practices | Modular architecture, code reviews, comprehensive documentation, automated testing |
