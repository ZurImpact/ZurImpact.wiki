# Frontend

## Tech Stack

- **React 19** mit TypeScript
- **Vite 7** als Build-Tool und Dev Server
- **Tailwind CSS 4** (via `@tailwindcss/vite` Plugin) für Styling
- **React Router 7** für clientseitiges Routing
- **Redux Toolkit** für State Management
- **Axios** als HTTP-Client
- **i18next** + **react-i18next** für Mehrsprachigkeit (DE/EN)
- **Radix UI** + **Class Variance Authority (CVA)** für UI-Komponenten
- **lucide-react** für Icons
- **Yarn 4** (mit PnP) als Package Manager

## Ordnerstruktur

```
frontend/
├── src/
│   ├── api/              # Axios Client (apiClient.ts)
│   ├── components/
│   │   ├── App/          # Root-Komponente, LanguageSwitcher
│   │   ├── RootLayout/   # Layout mit Navigation + Outlet
│   │   ├── ActionDashboard/  # Dashboard + ActionCard
│   │   └── ui/           # Wiederverwendbare UI-Primitives (Button, Card, Badge, ...)
│   ├── store/
│   │   ├── store.ts      # Redux Store Setup mit typisierten Hooks
│   │   └── slices/       # Redux Slices (z.B. ActionSlice mit Async Thunks)
│   ├── styles/           # Tailwind & Theme CSS
│   ├── test/             # Test Setup & renderWithProviders Helper
│   ├── utility/
│   │   └── i18n.ts       # i18next Konfiguration
│   ├── routes.ts         # Zentrale Route-Konstanten
│   └── main.tsx          # Entry Point (Redux Provider + i18n)
├── public/
│   └── locales/          # Übersetzungsdateien (de/common.json, en/common.json)
├── e2e/                  # Playwright E2E Tests
├── mock-server/          # Express Mock Server für lokale Entwicklung
├── vite.config.ts
├── vitest.config.ts
├── playwright.config.ts
└── package.json
```

## Routing

React Router v7 wird für clientseitiges Routing verwendet. Routen sind in `components/App/App.tsx` definiert, Pfade sind in `src/routes.ts` zentralisiert.

```typescript
export const ROUTES = {
  root: '/',
  dashboard: '/dashboard',
};
```

Layout-Pattern: `RootLayout` rendert Navigation + `<Outlet />` für Child Routes.

## State Management

Redux Toolkit mit typisierten Hooks (`useAppDispatch`, `useAppSelector`):

- **Slices** liegen unter `src/store/slices/`
- **Async Thunks** für API-Aufrufe (z.B. `fetchActions`, `startAction`, `completeAction`)
- **Loading- und Error-States** werden im Redux Store verwaltet
- Tests verwenden `renderWithProviders()` mit optional vorbelegtem State

## API Client

Axios Instance unter `src/api/apiClient.ts`. Calls erfolgen über Async Thunks im Redux Store.

> ⚠️ **TODO:** Die `baseURL` ist aktuell hardcodiert auf einen lokalen Pfad und muss noch über eine Vite-Environment-Variable (`VITE_API_BASE_URL`) konfigurierbar gemacht werden, damit die deployte Version funktioniert.

## Internationalisierung (i18n)

- Libraries: `i18next` + `react-i18next` + `i18next-http-backend` + `i18next-browser-languagedetector`
- Konfiguration in `src/utility/i18n.ts`
- Übersetzungsdateien unter `public/locales/{lang}/common.json`
- Unterstützte Sprachen: **Deutsch (de)** und **Englisch (en)**
- Spracherkennung: `localStorage` → `navigator` → `htmlTag`
- Sprache wird im `localStorage` persistiert

## UI-Komponenten

Custom UI-Komponenten unter `src/components/ui/` basieren auf:

- **Radix UI Primitives** (Dialog, Label, Select, Slot)
- **Class Variance Authority (CVA)** für Varianten (z.B. Button-Varianten: default, destructive, outline, secondary, ghost, link)
- **`cn()` Helper** (clsx + tailwind-merge) für Klassennamen-Kombinierung

Verfügbare Komponenten: `Button`, `Card`, `Badge`, `ImageWithFallback`

## Authentifizierung

Aktuell **nicht implementiert** im Frontend. Das Backend nutzt im MVP eine cookie-basierte Session mit hardcodierten Usern. Firebase Authentication ist für die Zukunft geplant.

## Lokaler Start

```bash
cd frontend
yarn install            # Dependencies installieren
yarn dev                # Vite Dev Server (http://localhost:5173)
yarn dev:mock           # Dev Server + Mock Server (Port 4000) parallel
yarn build              # Type-Check (tsc -b) + Production Build
yarn lint               # ESLint
yarn prettify           # Prettier --write
```

App läuft auf `http://localhost:5173`

### Mock Server

Für lokale Entwicklung ohne laufendes Backend gibt es einen Express-basierten Mock Server unter `mock-server/`:

```bash
yarn dev:mock           # Startet Vite + Mock Server parallel
```

Der Mock Server stellt CRUD-Endpoints für Actions auf Port 4000 bereit.

---

## Testing

### Test Frameworks

- **Vitest** mit jsdom Environment für Unit/Component Tests
- **React Testing Library** für DOM-basierte Komponententests
- **Playwright** für End-to-End Tests (Chromium)
- **@vitest/coverage-v8** für Coverage Reports

### Test-Befehle

```bash
yarn test               # Alle Unit/Integration Tests einmalig ausführen
yarn test:coverage      # Tests mit v8 Coverage-Report
yarn e2e                # Playwright E2E Tests
```

### Test-Struktur

Tests liegen **neben** dem getesteten Code (`*.test.ts` / `*.test.tsx`):

```
src/
├── api/
│   ├── apiClient.ts
│   └── apiClient.test.ts
├── components/
│   ├── ActionDashboard/
│   │   ├── ActionDashboard.tsx
│   │   ├── ActionDashboard.test.tsx
│   │   └── ActionCard/
│   │       ├── ActionCard.tsx
│   │       └── ActionCard.test.tsx
│   ├── App/
│   │   ├── App.test.tsx
│   │   └── LanguageSwitcher.test.tsx
│   ├── RootLayout/
│   │   └── RootLayout.test.tsx
│   └── ui/
│       ├── Button.test.tsx
│       ├── Card.test.tsx
│       ├── Badge.test.tsx
│       ├── ImageWithFallback.test.tsx
│       └── utils.test.ts
├── store/slices/
│   └── ActionSlice.test.ts
├── routes.test.ts
└── test/
    ├── setup.ts          # Jest-DOM Matchers für Vitest
    └── test.utils.tsx    # renderWithProviders() Helper
```

### Test Helper: `renderWithProviders`

Statt `render()` direkt aus React Testing Library zu nutzen, verwenden wir den Helper `renderWithProviders` aus `src/test/test.utils.tsx`. Er wrappt Komponenten in einen Redux Provider mit optional vorbelegtem State:

```typescript
import {renderWithProviders} from '../../test/test.utils';

renderWithProviders(<ActionDashboard />, {
  preloadedState: {
    actions: {actions: mockActions, loading: false, error: null, userActions: []},
  },
});
```

### i18next in Tests mocken

`react-i18next` wird in Tests gemockt, sodass der `t()` Funktionsaufruf einfach den Translation-Key zurückgibt. So testen wir gegen stabile Keys statt gegen Übersetzungstexte:

```typescript
vi.mock('react-i18next', () => ({
  useTranslation: () => ({
    t: (key: string) => key,
    i18n: {changeLanguage: vi.fn()},
  }),
}));

// Im Test:
expect(screen.getByText('actionDashboard.header')).toBeInTheDocument();
```

### API Calls mocken

Der `apiClient` (Axios) wird via `vi.mock` ersetzt, sodass Tests deterministisch sind:

```typescript
const mockGet = vi.fn();

vi.mock('../../api/apiClient', () => ({
  default: {
    get: (...args: unknown[]) => mockGet(...args),
    post: vi.fn(),
  },
}));

// Im Test:
mockGet.mockResolvedValue({data: mockActions});
```

### Aktuelle Coverage

| Metrik | Wert |
|--------|------|
| Statements | **94.72%** |
| Branches | **90.8%** |
| Functions | **88.88%** |
| Lines | **94.72%** |

**80 Tests** in **13 Testdateien**.

### E2E Tests (Playwright)

Playwright-Tests liegen unter `e2e/`. Konfiguration in `playwright.config.ts`:

- Browser: Chromium
- Base URL: `http://localhost:5173`
- Auto-Start des Vite Dev Servers
- Reporter: HTML
- Trace: bei erstem Retry

```bash
yarn e2e                                # Alle E2E Tests
yarn playwright test --ui               # Playwright UI Mode
yarn playwright test --debug            # Debug Mode
```

> 📝 E2E Tests sind aktuell nur als Skeleton vorhanden. Sie werden ausgebaut, sobald die UI stabilisiert ist und echte Auth-Flows existieren.

### CI Integration

Im GitHub Actions CI Workflow (`ci.yml`) laufen:

1. **ESLint** (`yarn lint`)
2. **Prettier Check** (`yarn prettier --check .`)
3. **Vitest mit Coverage** (`yarn test:coverage`)
4. **Production Build** (`yarn build`)
5. **Coverage-Report als PR-Kommentar** (via `davelosert/vitest-coverage-report-action`)

Siehe [[Deployment]] für Details zur CI/CD Pipeline.
