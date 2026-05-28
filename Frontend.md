# Frontend

## Tech Stack

- **React 19** with TypeScript
- **Vite 7** as build tool and dev server
- **Tailwind CSS 4** (via `@tailwindcss/vite` plugin) for styling
- **React Router 7** for client-side routing
- **Redux Toolkit** for state management
- **Axios** as HTTP client
- **i18next** + **react-i18next** for multilingual support (DE/EN)
- **Radix UI** + **Class Variance Authority (CVA)** for UI components
- **lucide-react** for icons
- **Yarn 4** (with PnP) as package manager

## Folder Structure

```
frontend/
├── src/
│   ├── api/              # Axios client (apiClient.ts)
│   ├── components/
│   │   ├── App/          # Root component, LanguageSwitcher
│   │   ├── RootLayout/   # Layout with navigation + Outlet
│   │   ├── ActionDashboard/  # Dashboard + ActionCard
│   │   └── ui/           # Reusable UI primitives (Button, Card, Badge, ...)
│   ├── store/
│   │   ├── store.ts      # Redux store setup with typed hooks
│   │   └── slices/       # Redux slices (e.g. ActionSlice with async thunks)
│   ├── styles/           # Tailwind & theme CSS
│   ├── test/             # Test setup & renderWithProviders helper
│   ├── utility/
│   │   └── i18n.ts       # i18next configuration
│   ├── routes.ts         # Central route constants
│   └── main.tsx          # Entry point (Redux Provider + i18n)
├── public/
│   └── locales/          # Translation files (de/common.json, en/common.json)
├── e2e/                  # Playwright E2E tests
├── mock-server/          # Express mock server for local development
├── vite.config.ts
├── vitest.config.ts
├── playwright.config.ts
└── package.json
```

## Routing

React Router v7 is used for client-side routing. Routes are defined in `components/App/App.tsx`, paths are centralized in `src/routes.ts`.

```typescript
export const ROUTES = {
  root: '/',
  dashboard: '/dashboard',
};
```

Layout pattern: `RootLayout` renders navigation + `<Outlet />` for child routes.

## State Management

Redux Toolkit with typed hooks (`useAppDispatch`, `useAppSelector`):

- **Slices** are located under `src/store/slices/`
- **Async thunks** for API calls (e.g. `fetchActions`, `startAction`, `completeAction`)
- **Loading and error states** are managed in the Redux store
- Tests use `renderWithProviders()` with optionally preloaded state

## API Client

Axios instance under `src/api/apiClient.ts`. Calls are made via async thunks in the Redux store.

> ⚠️ **TODO:** The `baseURL` is currently hardcoded to a local path and still needs to be made configurable via a Vite environment variable (`VITE_API_BASE_URL`) so that the deployed version works.

## Internationalization (i18n)

- Libraries: `i18next` + `react-i18next` + `i18next-http-backend` + `i18next-browser-languagedetector`
- Configuration in `src/utility/i18n.ts`
- Translation files under `public/locales/{lang}/common.json`
- Supported languages: **German (de)** and **English (en)**
- Language detection: `localStorage` → `navigator` → `htmlTag`
- Language is persisted in `localStorage`

## UI Components

Custom UI components under `src/components/ui/` are based on:

- **Radix UI primitives** (Dialog, Label, Select, Slot)
- **Class Variance Authority (CVA)** for variants (e.g. button variants: default, destructive, outline, secondary, ghost, link)
- **`cn()` helper** (clsx + tailwind-merge) for combining class names

Available components: `Button`, `Card`, `Badge`, `ImageWithFallback`

## Authentication

Currently **not implemented** in the frontend. In the MVP, the backend uses a cookie-based session with hardcoded users. Firebase Authentication is planned for the future.

## Running Locally

```bash
cd frontend
yarn install            # Install dependencies
yarn dev                # Vite dev server (http://localhost:5173)
yarn dev:mock           # Dev server + mock server (port 4000) in parallel
yarn build              # Type check (tsc -b) + production build
yarn lint               # ESLint
yarn prettify           # Prettier --write
```

App runs at `http://localhost:5173`

### Mock Server

For local development without a running backend, there is an Express-based mock server under `mock-server/`:

```bash
yarn dev:mock           # Starts Vite + mock server in parallel
```

The mock server provides CRUD endpoints for actions on port 4000.

---

## Testing

### Test Frameworks

- **Vitest** with jsdom environment for unit/component tests
- **React Testing Library** for DOM-based component tests
- **Playwright** for end-to-end tests (Chromium)
- **@vitest/coverage-v8** for coverage reports

### Test Commands

```bash
yarn test               # Run all unit/integration tests once
yarn test:coverage      # Tests with v8 coverage report
yarn e2e                # Playwright E2E tests
```

### Test Structure

Tests are located **next to** the code under test (`*.test.ts` / `*.test.tsx`):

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
    ├── setup.ts          # Jest-DOM matchers for Vitest
    └── test.utils.tsx    # renderWithProviders() helper
```

### Test Helper: `renderWithProviders`

Instead of using `render()` directly from React Testing Library, we use the helper `renderWithProviders` from `src/test/test.utils.tsx`. It wraps components in a Redux Provider with optionally preloaded state:

```typescript
import {renderWithProviders} from '../../test/test.utils';

renderWithProviders(<ActionDashboard />, {
  preloadedState: {
    actions: {actions: mockActions, loading: false, error: null, userActions: []},
  },
});
```

### Mocking i18next in Tests

`react-i18next` is mocked in tests so that the `t()` function call simply returns the translation key. This way we test against stable keys instead of translation texts:

```typescript
vi.mock('react-i18next', () => ({
  useTranslation: () => ({
    t: (key: string) => key,
    i18n: {changeLanguage: vi.fn()},
  }),
}));

// In the test:
expect(screen.getByText('actionDashboard.header')).toBeInTheDocument();
```

### Mocking API Calls

The `apiClient` (Axios) is replaced via `vi.mock` so that tests are deterministic:

```typescript
const mockGet = vi.fn();

vi.mock('../../api/apiClient', () => ({
  default: {
    get: (...args: unknown[]) => mockGet(...args),
    post: vi.fn(),
  },
}));

// In the test:
mockGet.mockResolvedValue({data: mockActions});
```

### Current Coverage

| Metric | Value |
|--------|------|
| Statements | **94.72%** |
| Branches | **90.8%** |
| Functions | **88.88%** |
| Lines | **94.72%** |

**80 tests** in **13 test files**.

### E2E Tests (Playwright)

Playwright tests are located under `e2e/`. Configuration in `playwright.config.ts`:

- Browser: Chromium
- Base URL: `http://localhost:5173`
- Auto-start of the Vite dev server
- Reporter: HTML
- Trace: on first retry

```bash
yarn e2e                                # All E2E tests
yarn playwright test --ui               # Playwright UI mode
yarn playwright test --debug            # Debug mode
```

> 📝 E2E tests currently exist only as a skeleton. They will be expanded once the UI is stabilized and real auth flows exist.

### CI Integration

In the GitHub Actions CI workflow (`ci.yml`), the following run:

1. **ESLint** (`yarn lint`)
2. **Prettier check** (`yarn prettier --check .`)
3. **Vitest with coverage** (`yarn test:coverage`)
4. **Production build** (`yarn build`)
5. **Coverage report as PR comment** (via `davelosert/vitest-coverage-report-action`)

See [[Deployment]] for details on the CI/CD pipeline.
