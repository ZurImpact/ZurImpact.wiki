# Deployment, CI/CD & Testing

## Infrastruktur

Komponente | Technologie
-- | --
Cluster | ZHAW Kubernetes
Cluster-Management | Rancher
CD / GitOps | ArgoCD
CI Pipeline | GitHub Actions
Container Registry | GitHub Container Registry (ghcr.io)
Infrastructure Repo | [ZurImpact/Infrastructure](https://github.com/ZurImpact/Infrastructure)

### App-Zugriffe & URLs
Dienst | Umgebung | URL
--- | --- | --- |
Rancher   | provided by zhaw | [pm4.init-lab.ch](https://pm4.init-lab.ch)
ArgoCD UI | provided by zhaw | [argocd.pm4.init-lab.ch](https://argocd.pm4.init-lab.ch/)
Zurimpact | staging | [zurimpact-staging.pm4.init-lab.ch](https://zurimpact-staging.pm4.init-lab.ch)
Zurimpact | prod | [zurimpact.pm4.init-lab.ch](https://zurimpact.pm4.init-lab.ch)
Zurimpact landing page | prod | [zurimpact-lp.pm4.init-lab.ch/](https://zurimpact-lp.pm4.init-lab.ch/)
pgadmin  | staging/prod   |  [zi-pgadmin.pm4.init-lab.ch](https://zi-pgadmin.pm4.init-lab.ch)
SonarQube | provided by zhaw | [sonarqube.pm4.init-lab.ch](https://sonarqube.pm4.init-lab.ch)

### K8s Setup
Unsere Kubernetes-Infrastruktur folgt dem GitOps-Ansatz. Der gesamte Zustand der Infrastruktur ist im Repository versioniert und wird über ArgoCD auf die Namespaces `zi-staging` und `zi-prod` synchronisiert.

#### Komponenten & Deployment-Strategien
- ZürImpact App: Kustomize-basiertes Deployment mit `base` und umgebungsspezifischen `overlays`.
- PostgreSQL (v16): Deployment via Helm-Chart mit angepassten Values-Dateien.
- ZürImpact Landingpage: Plain YAML-Manifeste.
- pgAdmin: Plain YAML für den Datenbank-Zugriff innerhalb der Cluster.

#### GitOps mit ArgoCD
Alle Änderungen müssen per Pull-Request ins Git-Repo eingesteuert werden. ArgoCD erkennt die Änderung automatisch.
Die Applikationen im ArgoCD sind auf autosync. Änderungen welche direkt auf die K8s Manifest getätigt werden z.b. mit kubectl edit werden wieder überschrieben. 

Credentials fürs ArgoCD UI:

```bash
$ k get secret bamc-zi-student-credentials -n zi-prod -o jsonpath='{.data.username}' | base64 --decode
```
```bash
$ k get secret bamc-zi-student-credentials -n zi-prod -o jsonpath='{.data.password}' | base64 --decode
```

ArgoCD Applications:
* `pgadmin`: verwaltet die Pgadmin Instanz
* `postgres-zi-staging`: staging Postgres Instanz
* `postgres-zi-prod`: Prod Postgres Instanz
* `zurimpact-staging`: Staging Application für Zürimpact
* `zurimpact-prod`: Prod Application für Zürimpact
* `zurimpact-lp`: Landingpage für Zürimpact

#### Security & Networking

Sicherheit und Isolation sind zentrale Bestandteile unserer Cluster-Konfiguration.

NetworkPolicies (Micro-Segmentation):

Um den Datenverkehr abzusichern, verfolgen wir einen Zero-Trust-Ansatz:
- Default Deny All: In jedem Namespace ist eine globale Policy aktiv, die standardmäßig jeglichen ein- und ausgehenden Traffic unterbindet.
- Komponenten-Policies: Jede Komponente (z. B. backend, frontend) besitzt eine eigene NetworkPolicy, die explizit nur die benötigten Verbindungen erlaubt (z. B. Frontend darf mit Backend kommunizieren, Backend mit der Datenbank).
- Um die Networkpolicies zu erstellen wurde der [Cilium Networkpolicy Editor](https://editor.networkpolicy.io/) verwendet.

Pod Security Standards (PSS):

Unsere Deployment-Manifeste sind so konfiguriert, dass sie die Security Best Practices erfüllen:

- [Restricted Compliant](https://kubernetes.io/docs/concepts/security/pod-security-standards/#restricted): Die Workloads erfüllen die Kriterien des "Restricted"-Profils der Kubernetes Pod Security Standards (z. B. kein Root-User, keine Privilege Escalation).
- Obwohl dies von der ZHAW-Infrastruktur aktuell nicht strikt enforced wird, ist unsere Applikation technisch darauf vorbereitet, in hochgradig eingeschränkten Umgebungen zu laufen.

#### Secret Management
Da die ZHAW-Infrastruktur aktuell keine native GitOps-Lösung für verschlüsselte Secrets (wie z. B. Sealed Secrets) anbietet, erfolgt die Verwaltung wie folgt:

- Manuelle Erstellung: Alle Secrets (DB-Passwörter, API-Keys etc.) werden manuell direkt im jeweiligen Namespace erstellt.
- Referenzierung: In den GitOps-Manifesten (Kustomize/Helm) wird lediglich auf die Namen dieser manuell erstellten Secrets referenziert, sodass keine sensitiven Daten im Repository landen.

#### Validierung & Code Quality 
##### Pre-Commit (nur für K8s manifests)

Um sicherzustellen, dass nur fehlerfreie und sichere Manifeste ins Repository gemerged werden, nutzen wir Git Pre-Commit Hooks. Folgende Validierungen werden via GitHub Actions bei jedem PR ausgeführt: 

- yamllint: Prüft die generelle YAML-Syntax und Formatierung auf Fehler.
- kubeconform: Validiert alle K8s-Manifeste gegen die offiziellen Kubernetes OpenAPI-Spezifikationen.
- helm lint: Untersucht die Helm-Charts und Values-Files auf syntaktische Fehler und Best Practices.
- checkov: Ein Static Code Analysis Tool (SCA), das unsere Infrastructure-as-Code auf Sicherheitslücken und Fehlkonfigurationen (Security Policies) scannt

##### SonarQube (Für Frontend & Backend)
Dashboards & Projekte:

Wir haben in der bereitgestellten SonarQube-Instanz jeweils ein separates Projekt für das Frontend und das Backend aufgesetzt:

* Frontend: [Dashboard](https://sonarqube.pm4.init-lab.ch/dashboard?id=z-rimpact-frontend) (Projekt-Key: `z-rimpact-frontend`)
* Backend: [Dashboard](https://sonarqube.pm4.init-lab.ch/dashboard?id=z-rimpact) (Projekt-Key: `z-rimpact`)

CI/CD Integration & Access:

Für die Authentifizierung der GitHub Actions Pipelines sind in den Repository-Settings folgende Secrets hinterlegt:

* `SONAR_HOST_URL`: Die URL der SonarQube-Instanz (Gilt für Frontend & Backend)
* `SONAR_TOKEN`: Der Scan-Token für das Backend
* `SONAR_TOKEN_FRONTEND`: Der Scan-Token für das Frontend

Login:

Die Credentials für die SonarQube Instanz sind in unserem Prod Namespace abgelegt. 
```bash
$ k get secret bamc-zi-student-credentials -n zi-prod -o jsonpath='{.data.username}' | base64 --decode
```
```bash
$ k get secret bamc-zi-student-credentials -n zi-prod -o jsonpath='{.data.password}' | base64 --decode
```

### Datenbank Zugriff (PostgreSQL)
Der Zugriff auf die PostgreSQL-Instanzen (v16) kann auf zwei Arten erfolgen:

**Über pgAdmin (Web-GUI)**

Wir haben pgAdmin als Service im Cluster deployt. Dies ist der einfachste Weg für schnelle Abfragen oder Daten-Inspektionen, ohne lokale Tools installieren zu müssen.
- Zugangsdaten für pgAdmin sind als Secret im staging Namespace hinterlegt.
```bash
k get secret -n zi-prod pgadmin-secret -o jsonpath='{.data.pgadmin-default-email}' | base64 --decode
```
```bash
k get secret -n zi-prod pgadmin-secret -o jsonpath='{.data.pgadmin-default-password}' | base64 --decode
```
**Lokaler Zugriff via Port-Forward**

Falls ein lokales Tool (z. B. DBeaver, DataGrip oder psql) benutzt werden möchte, ist dies via Port-forward möglich:
```bash
k port-forward -n zi-staging svc/postgres-zi-staging localport:5432
```
```bash
k port-forward -n zi-prod svc/postgres-zi-prod localport:5432
```
Login-Daten abrufen
```bash
k get secret -n zi-staging postgres-user-secret -o jsonpath='{.data.POSTGRES_USER}' | base64 --decode
k get secret -n zi-staging postgres-user-secret -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 --decode
```
```bash
k get secret -n zi-prod postgres-user-secret -o jsonpath='{.data.POSTGRES_USER}' | base64 --decode
k get secret -n zi-prod postgres-user-secret -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 --decode
```

---

## CI Pipeline (`ci.yml`)

Die CI Pipeline wird bei **Pull Requests** und **Pushes auf `main`** ausgelöst.

### Ablauf

```
Push / PR auf main
       │
       ├──► Backend Checks (parallel)
       │       ├── JDK 21 + Maven Setup
       │       ├── Build (mvn clean package)
       │       ├── Tests mit JaCoCo Coverage & SonarQube Scan
       │       └── Coverage-Report als PR-Kommentar
       │
       ├──► Frontend Checks (parallel)
       │       ├── Node 20 + Yarn (Corepack)
       │       ├── ESLint
       │       ├── Prettier Check
       │       ├── Vitest mit v8 Coverage
       |       ├── SonarQube Scan
       │       ├── Coverage-Report als PR-Kommentar
       │       └── Production Build (tsc + vite)
       │
       └──► Docker Build Test (nach Backend + Frontend)
               ├── Backend Dockerfile bauen (ohne Push)
               └── Frontend Dockerfile bauen (ohne Push)
```

### Artefakte

Bei jedem Lauf werden folgende Artefakte hochgeladen:

Artefakt | Beschreibung
-- | --
`backend-test-results` | Surefire Test-Reports
`backend-coverage-report` | JaCoCo HTML/XML Coverage
`frontend-coverage-report` | Vitest v8 Coverage (HTML, LCOV, JSON)

### Code Quality, Coverage & SonarQube
In unserer CI-Pipeline stellen wir die Code-Qualität durch automatisierte Tests, Coverage-Reports direkt im Pull Request und detaillierte SonarQube-Scans sicher.

Converage in Pull Requests: 

Bei Pull Requests werden die ermittelten Coverage-Werte automatisch als Kommentar in den PR gepostet:
- **Backend:** JaCoCo via `madrapps/jacoco-report`
- **Frontend:** Vitest via `davelosert/vitest-coverage-report-action`

SonarQube Code Analyse:

Zusätzlich wird der Code von SonarQube auf Bugs, Vulnerabilities und Code Smells geprüft. Damit SonarQube korrekte "Git Blame"-Daten für den neuen Code ermitteln kann, checken wir das Repository vollständig aus (`fetch-depth: 0`).
- **Backend:** Der Scan ist direkt in den Maven-Build integriert und sendet den JaCoCo-Report mit (`mvn verify ... sonar:sonar`).
- **Frontend:** Wir nutzen die offizielle GitHub Action `SonarSource/sonarqube-scan-action`, welche den lcov-Report einliest.

---

## CD Pipeline (`cd.yml`)

Die CD Pipeline wird bei **Pushes auf `main`** und **Release Tags (`v*`)** ausgelöst.

### Ablauf

```
Push auf main                           Release Tag (v1.2.0)
       │                                      │
       ▼                                      ▼
 Build & Push Docker Images             Build & Push Docker Images
 Tag: dev-<sha7>                        Tag: v1.2.0
 Tag: dev-latest                        Tag: prod-latest
       │                                      │
       ▼                                      ▼
 PR in Infrastructure Repo              PR in Infrastructure Repo
 erstellen & auto-mergen                erstellen
       │                                      │
       ▼                                      ▼
 ArgoCD sync → Staging                  Manuelles Approval
                                              │
                                              ▼
                                        ArgoCD sync → Prod
```

### Docker Images

Images werden in die GitHub Container Registry gepusht:

```
ghcr.io/zurimpact/zurimpact-backend:<version>
ghcr.io/zurimpact/zurimpact-frontend:<version>
```

### Auto-Deploy auf Staging

Bei jedem Push auf `main`:
1. Docker Images werden gebaut und gepusht
2. Das [Infrastructure Repo](https://github.com/ZurImpact/Infrastructure) wird ausgecheckt
3. Der Image-Tag in `zurimpact/overlays/staging/kustomization.yaml` wird aktualisiert
4. Ein PR wird erstellt und automatisch gemergt (Squash)
5. ArgoCD erkennt die Änderung und synchronisiert das Staging-Environment

### Production Deployment

Production Deployments werden **ausschliesslich** über Release Tags ausgelöst:
1. Tag erstellen: `git tag v1.2.0 && git push origin v1.2.0`
2. CD Pipeline baut und pusht Images mit dem Tag `v1.2.0` und `prod-latest`
3. PR im Infrastructure Repo muss manuell approved & gemergt werden
4. ArgoCD erkennt die Änderung und synchronisiert das Prod-Environment

---

## Testing-Infrastruktur

### Backend Tests

Tier | Typ | Framework | Voraussetzung | Geschwindigkeit
-- | -- | -- | -- | --
1 | Unit Tests | JUnit 5 + Mockito | Keine | ~1s
2 | Integration Tests | JUnit 5 + Testcontainers | Docker | ~15s

**Unit Tests** (Service Layer):
- Mockito-basiert mit `@ExtendWith(MockitoExtension.class)`
- Mocks der DAOs via `@InjectMocks`
- Verschachtelte Tests mit `@Nested` und `@DisplayName`

**Integration Tests** (DAO + Datenbank):
- Testcontainers startet eine ephemere PostgreSQL 16 Instanz
- `TestDatabaseConfig` konfiguriert DataSource, Flyway, JPA, JdbcTemplate
- `@Transactional` Tests werden nach Ausführung zurückgerollt
- `DockerAvailableCondition` überspringt Tests wenn Docker nicht verfügbar ist

**Befehle:**
```bash
make test                                    # Alle Backend Tests
cd backend && mvn test -Dtest=KlassenName    # Einzelne Testklasse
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

Tier | Typ | Framework | Beschreibung
-- | -- | -- | --
1 | Unit / Component | Vitest + React Testing Library | Komponenten, Redux Slices, Utilities
2 | E2E | Playwright | Browser-basierte Tests (Chromium)

**Unit Tests:**
- Vitest mit jsdom Environment
- `renderWithProviders()` Helper für Tests mit Redux Store
- i18next wird in Tests gemockt
- Coverage: v8 Provider mit HTML/LCOV/JSON Reporters

**Testabdeckung (aktuell):**
- **94.72% Statements** | **90.8% Branches** | **88.88% Functions**
- 80 Tests in 13 Testdateien

**Getestete Bereiche:**
- Redux `ActionSlice` — alle 5 Async Thunks (fulfilled, rejected, Fallback-Fehler), synchrone Reducer, Ladezustand-Übergänge
- `ActionDashboard` — Header, Ladeanzeige, Leerzustand, Aktionskarten, Fehleranzeige
- `ActionCard` — Rendering, Click-Handler, optionale Props
- `LanguageSwitcher` — Sprachauswahl EN/DE
- `RootLayout` — Navigation, Links, Outlet, aktive Route-Hervorhebung
- UI-Komponenten — Button, Card, Badge, ImageWithFallback (Varianten, asChild, data-slot)
- `apiClient` — Konfiguration (baseURL, Timeout, Headers)
- Utilities — `cn()` Klassen-Merging, `ROUTES` Konstanten

**Befehle:**
```bash
cd frontend
yarn test               # Unit Tests ausführen
yarn test:coverage      # Tests mit Coverage-Report
yarn e2e                # Playwright E2E Tests
```

---

## Secrets & Konfiguration

Secrets werden als **Kubernetes Secrets** verwaltet und **nicht** im Repository gespeichert.

Für die GitHub Actions Pipeline werden Secrets unter:
`Repository → Settings → Secrets and variables → Actions` hinterlegt.

Benötigte Secrets:

Secret | Verwendung
-- | --
`GITHUB_TOKEN` | Automatisch bereitgestellt — GHCR Login, PR-Kommentare
`INFRA_PAT` | Personal Access Token für das Infrastructure Repo (CD Auto-Deploy)

---

## Lokale Entwicklung

### Voraussetzungen

Folgende Tools werden benötigt:

* **Docker / Docker Desktop**: Inklusive Docker Account (kostenlos für den persönlichen Gebrauch).
* **make**: Build-Tool zur Steuerung der Umgebung.
* **Node.js / Yarn**: Falls du das Frontend nativ ohne Docker starten möchtest.

### Initiales Setup

Folge diesen Schritten, um die Umgebung zum ersten Mal vorzubereiten:

1.  **Docker starten**: Stelle sicher, dass die Docker Engine läuft.
2.  **Authentifizierung**: Logge dich in der Shell ein:
    ```bash
    docker login
    ```
3.  **Konfiguration**: Erstelle die Umgebungsvariablen.
    ```bash
    make env-setup
    ```
    > ⚠️ **Wichtig**: Öffne die erstellte `.env`-Datei und definiere die Passwörter. Für das lokale Setup müssen die Passwort-Values identisch sein.

### Wichtige Makefile-Befehle

Alle verfügbaren Optionen des Makefiles können via `make help` aufgerufen werden.

| Befehl | Beschreibung |
| :--- | :--- |
| `make env-setup` | `.env`-Datei aus Vorlage erstellen |
| `make db-up` | PostgreSQL Container starten |
| `make backend-up` | PostgreSQL & Backend starten |
| `make up` | **Ganzer Stack** (DB + Backend + Frontend) starten |
| `make down` | Alle Container stoppen |
| `make logs` | Container-Logs anzeigen |

### Frontend (Separat)

Falls du das Frontend für die Entwicklung separat starten möchtest:

```bash
cd frontend

# Vite Dev Server starten (Standard-Port 5173)
yarn dev

# Dev Server + Mock Server parallel starten
yarn dev:mock
```
