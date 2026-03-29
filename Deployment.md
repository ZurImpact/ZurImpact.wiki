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
       │       ├── Tests mit JaCoCo Coverage
       │       └── Coverage-Report als PR-Kommentar
       │
       ├──► Frontend Checks (parallel)
       │       ├── Node 20 + Yarn (Corepack)
       │       ├── ESLint
       │       ├── Prettier Check
       │       ├── Vitest mit v8 Coverage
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

### Coverage in PRs

Bei Pull Requests werden Coverage-Reports automatisch als Kommentar gepostet:
- **Backend:** JaCoCo via `madrapps/jacoco-report`
- **Frontend:** Vitest via `davelosert/vitest-coverage-report-action`

---

## CD Pipeline (`cd.yml`)

Die CD Pipeline wird bei **Pushes auf `main`** und **Release Tags (`v*`)** ausgelöst.

### Ablauf

```
Push auf main                          Release Tag (v1.2.0)
       │                                      │
       ▼                                      ▼
  Build & Push Docker Images             Build & Push Docker Images
  Tag: dev-<sha7>                        Tag: v1.2.0
  Tag: dev-latest                        Tag: prod-latest
       │                                      │
       ▼                                      ▼
  PR in Infrastructure Repo              Manuelles Update des
  erstellen & auto-mergen                Prod-Overlays nötig
       │
       ▼
  ArgoCD sync → Staging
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
3. Production-Overlay im Infrastructure Repo manuell aktualisieren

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

```bash
make env-setup         # .env Datei erstellen
make db-up             # PostgreSQL Container starten
make up                # Gesamtes Stack (DB + Backend) starten
make down              # Alle Container stoppen
make logs              # Container-Logs anzeigen
```

Frontend separat:
```bash
cd frontend
yarn dev               # Vite Dev Server (Port 5173)
yarn dev:mock          # Dev Server + Mock Server parallel
```
