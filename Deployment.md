# Deployment, CI/CD & Testing

## Infrastructure

| Component | Technology |
|---|---|
| Cluster | ZHAW Kubernetes |
| Cluster management | Rancher |
| CD / GitOps | ArgoCD |
| CI pipeline | GitHub Actions |
| Container Registry | GitHub Container Registry (ghcr.io) |
| Infrastructure repo | [ZurImpact/Infrastructure](https://github.com/ZurImpact/Infrastructure) |

### App Access & URLs

| Service | Environment | URL |
|---|---|---|
| Rancher | provided by zhaw | [pm4.init-lab.ch](https://pm4.init-lab.ch) |
| ArgoCD UI | provided by zhaw | [argocd.pm4.init-lab.ch](https://argocd.pm4.init-lab.ch/) |
| Zurimpact | staging | [zurimpact-staging.pm4.init-lab.ch](https://zurimpact-staging.pm4.init-lab.ch) |
| Zurimpact | prod | [zurimpact.pm4.init-lab.ch](https://zurimpact.pm4.init-lab.ch) |
| Zurimpact landing page | prod | [zurimpact-lp.pm4.init-lab.ch/](https://zurimpact-lp.pm4.init-lab.ch/) |
| pgadmin | staging/prod | [zi-pgadmin.pm4.init-lab.ch](https://zi-pgadmin.pm4.init-lab.ch) |
| SonarQube | provided by zhaw | [sonarqube.pm4.init-lab.ch](https://sonarqube.pm4.init-lab.ch) |
| mailpit  | stagint  | [mailpit](https://zi-mailpit-staging.pm4.init-lab.ch/) |

### K8s Setup

Our Kubernetes infrastructure follows the GitOps approach. The entire state of the infrastructure is versioned in the repository and synchronized via ArgoCD to the namespaces `zi-staging` and `zi-prod`.

#### Components & Deployment Strategies

- ZürImpact App: Kustomize-based deployment with `base` and environment-specific `overlays`.
- PostgreSQL (v16): Deployment via Helm chart with customized values files.
- ZürImpact landing page: Plain YAML manifests.
- pgAdmin: Plain YAML for database access within the cluster.
- Mailpit: Deployment via Helm chart with customized values files.

#### GitOps with ArgoCD

All changes must be introduced into the Git repo via pull request. ArgoCD detects the change automatically.
The applications in ArgoCD are set to autosync. Changes made directly to the K8s manifests, e.g. with `kubectl edit`, will be overwritten again.

Credentials for the ArgoCD UI:

```bash
$ k get secret bamc-zi-student-credentials -n zi-prod -o jsonpath='{.data.username}' | base64 --decode
```
```bash
$ k get secret bamc-zi-student-credentials -n zi-prod -o jsonpath='{.data.password}' | base64 --decode
```

ArgoCD Applications:
* `pgadmin`: manages the pgAdmin instance
* `postgres-zi-staging`: staging Postgres instance
* `postgres-zi-prod`: prod Postgres instance
* `zurimpact-staging`: staging application for ZürImpact
* `zurimpact-prod`: prod application for ZürImpact
* `zurimpact-lp`: landing page for ZürImpact
* `mailpit-staging`: mailing service for the Zürimpact staging environment

#### Security & Networking

Security and isolation are central components of our cluster configuration.

NetworkPolicies (micro-segmentation):

To secure the traffic, we follow a zero-trust approach:
- Default Deny All: In every namespace, a global policy is active that blocks all inbound and outbound traffic by default.
- Component policies: Each component (e.g. backend, frontend) has its own NetworkPolicy that explicitly allows only the required connections (e.g. frontend may communicate with backend, backend with the database).
- The [Cilium NetworkPolicy Editor](https://editor.networkpolicy.io/) was used to create the NetworkPolicies.

Pod Security Standards (PSS):

Our deployment manifests are configured so that they meet security best practices:

- [Restricted Compliant](https://kubernetes.io/docs/concepts/security/pod-security-standards/#restricted): The workloads meet the criteria of the "Restricted" profile of the Kubernetes Pod Security Standards (e.g. no root user, no privilege escalation).
- Although this is currently not strictly enforced by the ZHAW infrastructure, our application is technically prepared to run in highly restricted environments.

#### Secret Management

Since the ZHAW infrastructure currently does not offer a native GitOps solution for encrypted secrets (such as Sealed Secrets), management is handled as follows:

- Manual creation: All secrets (DB passwords, API keys, etc.) are created manually directly in the respective namespace.
- Referencing: In the GitOps manifests (Kustomize/Helm), only the names of these manually created secrets are referenced, so that no sensitive data ends up in the repository.

#### Validation & Code Quality

##### Pre-Commit (only for K8s manifests)

To ensure that only error-free and secure manifests are merged into the repository, we use Git pre-commit hooks. The following validations are executed via GitHub Actions on every PR:

- yamllint: Checks the general YAML syntax and formatting for errors.
- kubeconform: Validates all K8s manifests against the official Kubernetes OpenAPI specifications.
- helm lint: Inspects the Helm charts and values files for syntactic errors and best practices.
- checkov: A static code analysis tool (SCA) that scans our infrastructure-as-code for security vulnerabilities and misconfigurations (security policies).

##### SonarQube (for frontend & backend)

Dashboards & projects:

In the provided SonarQube instance, we have set up a separate project for the frontend and the backend respectively:

* Frontend: [Dashboard](https://sonarqube.pm4.init-lab.ch/dashboard?id=z-rimpact-frontend) (project key: `z-rimpact-frontend`)
* Backend: [Dashboard](https://sonarqube.pm4.init-lab.ch/dashboard?id=z-rimpact) (project key: `z-rimpact`)

CI/CD integration & access:

For authentication of the GitHub Actions pipelines, the following secrets are stored in the repository settings:

* `SONAR_HOST_URL`: The URL of the SonarQube instance (applies to frontend & backend)
* `SONAR_TOKEN`: The scan token for the backend
* `SONAR_TOKEN_FRONTEND`: The scan token for the frontend

Login:

The credentials for the SonarQube instance are stored in our prod namespace.
```bash
$ k get secret bamc-zi-student-credentials -n zi-prod -o jsonpath='{.data.username}' | base64 --decode
```
```bash
$ k get secret bamc-zi-student-credentials -n zi-prod -o jsonpath='{.data.password}' | base64 --decode
```

### Database Access (PostgreSQL)

Access to the PostgreSQL instances (v16) can be done in two ways:

**Via pgAdmin (web GUI)**

We have deployed pgAdmin as a service in the cluster. This is the easiest way for quick queries or data inspections without having to install local tools.
- Access credentials for pgAdmin are stored as a secret in the staging namespace.
```bash
k get secret -n zi-prod pgadmin-secret -o jsonpath='{.data.pgadmin-default-email}' | base64 --decode
```
```bash
k get secret -n zi-prod pgadmin-secret -o jsonpath='{.data.pgadmin-default-password}' | base64 --decode
```

**Local access via port-forward**

If you want to use a local tool (e.g. DBeaver, DataGrip or psql), this is possible via port-forward:
```bash
k port-forward -n zi-staging svc/postgres-zi-staging localport:5432
```
```bash
k port-forward -n zi-prod svc/postgres-zi-prod localport:5432
```
Retrieve login data
```bash
k get secret -n zi-staging postgres-user-secret -o jsonpath='{.data.POSTGRES_USER}' | base64 --decode
k get secret -n zi-staging postgres-user-secret -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 --decode
```
```bash
k get secret -n zi-prod postgres-user-secret -o jsonpath='{.data.POSTGRES_USER}' | base64 --decode
k get secret -n zi-prod postgres-user-secret -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 --decode
```

### Mailpit Access

```bash
k get secret -n zi-staging mailpit-auth-secret -o jsonpath='{.data.MP_UI_AUTH}' | base64 --decode
```
### Mailing Service (only active in Prod)

For Production we use [Resend](https://resend.com) in the freetier as mailing service.
That way we don't have to host our own mailingserver and for the scope of our project the limits in the freetier are more than sufficient. 

---

## CI Pipeline (`ci.yml`)

The CI pipeline is triggered on **pull requests** and **pushes to `main`**.

### Flow

```
Push / PR to main
       │
       ├──► Backend Checks (parallel)
       │       ├── JDK 21 + Maven setup
       │       ├── Build (mvn clean package)
       │       ├── Tests with JaCoCo coverage & SonarQube scan
       │       └── Coverage report as PR comment
       │
       ├──► Frontend Checks (parallel)
       │       ├── Node 20 + Yarn (Corepack)
       │       ├── ESLint
       │       ├── Prettier check
       │       ├── Vitest with v8 coverage
       |       ├── SonarQube scan
       │       ├── Coverage report as PR comment
       │       └── Production build (tsc + vite)
       │
       └──► Docker Build Test (after Backend + Frontend)
               ├── Build backend Dockerfile (without push)
               └── Build frontend Dockerfile (without push)
```

### Artifacts

On each run, the following artifacts are uploaded:

| Artifact | Description |
|---|---|
| `backend-test-results` | Surefire test reports |
| `backend-coverage-report` | JaCoCo HTML/XML coverage |
| `frontend-coverage-report` | Vitest v8 coverage (HTML, LCOV, JSON) |

### Code Quality, Coverage & SonarQube

In our CI pipeline, we ensure code quality through automated tests, coverage reports directly in the pull request, and detailed SonarQube scans.

Coverage in pull requests:

On pull requests, the determined coverage values are automatically posted as a comment in the PR:
- **Backend:** JaCoCo via `madrapps/jacoco-report`
- **Frontend:** Vitest via `davelosert/vitest-coverage-report-action`

SonarQube code analysis:

Additionally, the code is checked by SonarQube for bugs, vulnerabilities and code smells. So that SonarQube can determine correct "Git blame" data for the new code, we check out the repository in full (`fetch-depth: 0`).
- **Backend:** The scan is integrated directly into the Maven build and sends along the JaCoCo report (`mvn verify ... sonar:sonar`).
- **Frontend:** We use the official GitHub Action `SonarSource/sonarqube-scan-action`, which reads in the lcov report.

---

## CD Pipeline (`cd.yml`)

The CD pipeline is triggered on **pushes to `main`** and **release tags (`v*`)**.

### Flow

```
Push to main                            Release Tag (v1.2.0)
       │                                      │
       ▼                                      ▼
 Build & push Docker images             Build & push Docker images
 Tag: dev-<sha7>                        Tag: v1.2.0
 Tag: dev-latest                        Tag: prod-latest
       │                                      │
       ▼                                      ▼
 Create & auto-merge PR                 Create PR
 in Infrastructure repo                 in Infrastructure repo
       │                                      │
       ▼                                      ▼
 ArgoCD sync → Staging                  Manual approval
                                              │
                                              ▼
                                        ArgoCD sync → Prod
```

### Docker Images

Images are pushed to the GitHub Container Registry:

```
ghcr.io/zurimpact/zurimpact-backend:<version>
ghcr.io/zurimpact/zurimpact-frontend:<version>
```

### Auto-Deploy to Staging

On every push to `main`:
1. Docker images are built and pushed
2. The [Infrastructure repo](https://github.com/ZurImpact/Infrastructure) is checked out
3. The image tag in `zurimpact/overlays/staging/kustomization.yaml` is updated
4. A PR is created and automatically merged (squash)
5. ArgoCD detects the change and synchronizes the staging environment

### Production Deployment

Production deployments are triggered **exclusively** via release tags:
1. Create tag: `git tag v1.2.0 && git push origin v1.2.0`
2. CD pipeline builds and pushes images with the tags `v1.2.0` and `prod-latest`
3. The PR in the Infrastructure repo must be manually approved & merged
4. ArgoCD detects the change and synchronizes the prod environment

---

## Testing Infrastructure

### Backend Tests

| Tier | Type | Framework | Prerequisite | Speed |
|---|---|---|---|---|
| 1 | Unit tests | JUnit 5 + Mockito | None | ~1s |
| 2 | Integration tests | JUnit 5 + Testcontainers | Docker | ~15s |

**Unit Tests** (service layer):
- Mockito-based with `@ExtendWith(MockitoExtension.class)`
- Mocks of the DAOs via `@InjectMocks`
- Nested tests with `@Nested` and `@DisplayName`

**Integration Tests** (DAO + database):
- Testcontainers starts an ephemeral PostgreSQL 16 instance
- `TestDatabaseConfig` configures DataSource, Flyway, JPA, JdbcTemplate
- `@Transactional` tests are rolled back after execution
- `DockerAvailableCondition` skips tests when Docker is not available

**Commands:**
```bash
make test                                    # All backend tests
cd backend && mvn test -Dtest=ClassName      # Single test class
```

#### Test Infrastructure (Shared Configuration)

| File | Purpose |
| ---- | ------- |
| `TestDatabaseConfig.java` | Spring `@Configuration` that starts a Testcontainers PostgreSQL container and provides all persistence beans (DataSource, Flyway, JPA, JdbcTemplate) |
| `DockerAvailableCondition.java` | JUnit 5 `ExecutionCondition` that skips integration tests when Docker is unavailable instead of failing the build |

**Prerequisites:**
- **Java 21** and **Maven** — required for all tests
- **Docker Desktop** (running) — required for Tier 2 integration tests only

#### Expected Output

**With Docker running** (all 30 tests execute):
```
Tests run: 30, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

**Without Docker** (integration tests skipped):
```
Tests run: 30, Failures: 0, Errors: 0, Skipped: 21
BUILD SUCCESS
```

The build succeeds in both cases. The 21 skipped tests are integration tests that require Docker — they run when Docker Desktop is started.

#### Adding Tests for New Code

| What you added | What to write |
| -------------- | ------------- |
| **New DAO** | `*IntegrationTest.java` in `dao/` — use `@ExtendWith(DockerAvailableCondition.class)`, `@SpringJUnitConfig(TestDatabaseConfig.class)`, `@Transactional`. Cover constraint violations and edge cases (non-existent IDs, etc.). |
| **New service** | `*Test.java` in `service/` with `@ExtendWith(MockitoExtension.class)` — mock the DAO. |
| **New Flyway migration** | No new test file needed — `TestDatabaseConfig` runs all migrations from `classpath:db/migration` automatically. |
| **New entity** | Do **not** write unit tests for Lombok-generated accessors or `@PrePersist` hooks. Cover entity behavior through DAO integration tests instead. |

#### Test File Overview

```
src/test/java/com/zhaw/backend/
├── config/
│   ├── DockerAvailableCondition.java         ← JUnit 5 condition (skip if no Docker)
│   ├── PersistenceConfigTest.java            ← Context smoke test
│   └── TestDatabaseConfig.java               ← Testcontainers Spring config
├── controller/
│   ├── ActionControllerTest.java
│   ├── LoginControllerTest.java
│   ├── SettingsControllerTest.java
│   ├── SubTaskControllerTest.java
│   ├── UserActionHistoryControllerTest.java
│   └── VoucherControllerTest.java
├── mappers/
│   ├── ActionFilterMapperTest.java
│   ├── ActionMapperTest.java
│   ├── CompanyMapperTest.java
│   ├── SubTaskMapperTest.java
│   ├── UserActionHistoryMapperTest.java
│   └── VoucherMapperTest.java
├── model/dao/
│   └── UserDaoIntegrationTest.java           ← SQL + constraint integration tests
├── security/
│   ├── AuthCookieFilterTest.java
│   ├── AuthServiceTest.java
│   ├── SecurityConfigTest.java
│   └── SessionServiceTest.java
├── service/
│   ├── ActionServiceImplTest.java
│   ├── SubTaskServiceImplTest.java
│   ├── UserActionHistoryServiceImplTest.java
│   ├── UserServiceImplTest.java              ← Service unit tests (Mockito)
│   └── VoucherServiceImplTest.java
└── validator/
    ├── ActionValidatorTest.java
    └── SubTaskValidatorTest.java
```

### Frontend Tests

| Tier | Type | Framework | Description |
|---|---|---|---|
| 1 | Unit / Component | Vitest + React Testing Library | Components, Redux slices, utilities |
| 2 | E2E | Playwright | Browser-based tests (Chromium) |

**Unit Tests:**
- Vitest with jsdom environment
- `renderWithProviders()` helper for tests with Redux store
- i18next is mocked in tests
- Coverage: v8 provider with HTML/LCOV/JSON reporters

**Test coverage (current):**
- **94.72% Statements** | **90.8% Branches** | **88.88% Functions**
- 80 tests in 13 test files

**Tested areas:**
- Redux `ActionSlice` — all 5 async thunks (fulfilled, rejected, fallback error), synchronous reducers, loading state transitions
- `ActionDashboard` — header, loading indicator, empty state, action cards, error display
- `ActionCard` — rendering, click handler, optional props
- `LanguageSwitcher` — language selection EN/DE
- `RootLayout` — navigation, links, outlet, active route highlighting
- UI components — Button, Card, Badge, ImageWithFallback (variants, asChild, data-slot)
- `apiClient` — configuration (baseURL, timeout, headers)
- Utilities — `cn()` class merging, `ROUTES` constants

**Commands:**
```bash
cd frontend
yarn test               # Run unit tests
yarn test:coverage      # Tests with coverage report
yarn e2e                # Playwright E2E tests
```

---

## Secrets & Configuration

Secrets are managed as **Kubernetes Secrets** and are **not** stored in the repository.

For the GitHub Actions pipeline, secrets are stored under:
`Repository → Settings → Secrets and variables → Actions`.

Required secrets:

| Secret | Usage |
|---|---|
| `GITHUB_TOKEN` | Automatically provided — GHCR login, PR comments |
| `INFRA_PAT` | Personal access token for the Infrastructure repo (CD auto-deploy) |

---

## Local Development

### Prerequisites

The following tools are required:

* **Docker / Docker Desktop**: Including a Docker account (free for personal use).
* **make**: Build tool for controlling the environment.
* **Node.js / Yarn**: If you want to start the frontend natively without Docker.

### Initial Setup

Follow these steps to prepare the environment for the first time:

1.  **Start Docker**: Make sure the Docker Engine is running.
2.  **Authentication**: Log in via the shell:
    ```bash
    docker login
    ```
3.  **Configuration**: Create the environment variables.
    ```bash
    make env-setup
    ```
    > ⚠️ **Important**: Open the created `.env` file and define the passwords. For the local setup, the password values must be identical.

### Key Makefile Commands

All available options of the Makefile can be invoked via `make help`.

| Command | Description |
| :--- | :--- |
| `make env-setup` | Create `.env` file from template |
| `make db-up` | Start PostgreSQL container |
| `make backend-up` | Start PostgreSQL & backend |
| `make up` | Start the **entire stack** (DB + backend + frontend) |
| `make down` | Stop all containers |
| `make logs` | Show container logs |

### Frontend (Separately)

If you want to start the frontend separately for development:

```bash
cd frontend

# Start Vite dev server (default port 5173)
yarn dev

# Start dev server + mock server in parallel
yarn dev:mock
```
