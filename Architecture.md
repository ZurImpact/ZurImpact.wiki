# Architecture

ZürImpact is a web-based platform that rewards sustainable actions in Zürich with credits redeemable at local partners. Users (tourists and residents) earn credits through eco-friendly behaviors and exchange them for experiences and services.

---

## System Context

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

**Data formats:** JSON over HTTPS (client–server) · SQL (database) · environment variables (configuration)

---

## Top-Level Decomposition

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

| Module                        | Responsibility                            | Key Components                                        |
| ----------------------------- | ----------------------------------------- | ----------------------------------------------------- |
| **User Service**              | Authentication, profile management        | User entity, LoginController, AuthCookieFilter        |
| **Action Service**            | Action definition, filtering, completion  | Action entity, ActionController, GPS/QR validation    |
| **SubTask Service**           | Sub-task tracking within actions          | SubTask entity, SubTaskController, SubTaskValidator   |
| **Voucher Service**           | Voucher and partner offer management      | Voucher entity, VoucherController, VoucherCode entity |
| **UserActionHistory Service** | User progress and action history tracking | UserActionHistory entity, UserActionHistoryController |

---

## Architecture Decision Records

### ADR-001 — Monolithic Architecture

- **Decision:** Start with a modular monolith, not microservices
- **Rationale:** Simpler for a 9-person student team; faster development and debugging; single deployment reduces DevOps complexity; clear module boundaries allow future extraction
- **Consequences:** All services share the same deployment lifecycle; requires disciplined module boundaries; easier initial development, harder to scale horizontally

### ADR-002 — PostgreSQL as Primary Database

- **Decision:** Use PostgreSQL for all persistent data
- **Rationale:** Team familiarity; ACID guarantees critical for credit transactions; supports geospatial queries (PostGIS) for GPS features
- **Consequences:** Requires careful indexing strategy; single point of failure without replication (acceptable for MVP)

### ADR-003 — Separated Frontend Deployment

- **Decision:** React SPA hosted separately from the backend (static hosting)
- **Rationale:** Simplifies backend to a pure API; enables independent scaling of frontend and backend
- **Consequences:** Requires CORS configuration; two deployment pipelines; better separation of concerns

### ADR-004 — Jackson @JsonTypeInfo for SubTask Polymorphism
- **Decision:** Retain Jackson `@JsonTypeInfo` / `@JsonSubTypes` on `SubTaskDto` for polymorphic deserialization; do not refactor to a flat DTO with optional fields
- **Rationale:**
  - Type safety at API boundary — missing or unknown `type` discriminator fails fast with a 400 rather than silently producing incomplete data
  - Each subtype carries only its own fields and validation constraints; a flat DTO accumulates unrelated nullable fields for every future subtype
  - Service-layer `instanceof` dispatch pairs naturally with actual subclasses
- **Consequences:**
  - Every new SubTask type requires a new entity class, a new DTO class, a new `@JsonSubTypes.Type` entry on `SubTaskDto`, and a new `instanceof` branch in `ActionServiceImpl`
  - API consumers must include the `"type"` discriminator in each subTask payload
  - Lombok `@SuperBuilder` must be used on both parent and subtype DTOs for builder inheritance to work correctly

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
* Developers need to understand the concepts of three different deployment methodologies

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

How do we secure communication within our Kubernetes namespaces to prevent lateral movement? If a pod is compromised (e.g., via a vulnerability in the Frontend), the attacker should not have unrestricted access to the entire internal network, especially the database

**Decision**

We implement a `Default Deny All` policy per namespace, combined with explicit, component-specific allow-lists (Micro-Segmentation).

This aligns with the Zero-Trust approach and modern security best practices. Every component (Frontend, Backend, DB) has a dedicated NetworkPolicy defining exactly which incoming and outgoing connections are permitted (e.g., the Frontend can reach the Backend, but only the Backend is allowed to communicate with the database)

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

## Quality Goals

| Quality Goal        | Strategy                      | Implementation                                                                                     |
| ------------------- | ----------------------------- | -------------------------------------------------------------------------------------------------- |
| **Security**        | Defense in depth              | Cookie-based session auth, HTTPS only, input validation, SQL injection prevention, OWASP guidelines |
| **Performance**     | Caching and optimization      | DB query optimization, lazy loading in UI, CDN for assets                                          |
| **Usability**       | User-centered design          | Mobile-first responsive design, intuitive navigation                                               |
| **Reliability**     | Error handling and monitoring | Graceful degradation, health checks, structured logging                                            |
| **Maintainability** | Clean code practices          | Modular architecture, code reviews, automated testing, arc42 documentation                         |

---

## Constraints

| Constraint                | Description                                                   |
| ------------------------- | ------------------------------------------------------------- |
| **Web-Only Platform**     | No native apps; responsive web design, camera/GPS via browser |
| **Swiss Data Privacy**    | GDPR compliance, Swiss data residency preferred               |
| **Multi-Language**        | German and English minimum (i18next from day one)             |
| **Browser Compatibility** | Chrome, Safari, Firefox, Edge                                 |
| **ZHAW Infrastructure**   | Must deploy on ZHAW Kubernetes cluster via Rancher/ArgoCD     |