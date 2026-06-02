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
│   ├── api/              # Axios client (apiClient.ts) + problem+json parser (problemDetail.ts)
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

## Error Handling

Frontend consumes the backend `application/problem+json` contract (see [[Backend]] Error Handling section for the server side).

### Principles

- **One parser, no interceptor.** `src/api/problemDetail.ts` turns an unknown Axios error into a typed `ProblemDetail`; callers opt in explicitly.
- **Show the backend `detail`.** Operational errors surface the server's `detail` string directly — no type→message mapping layer.
- **Auth keeps codes.** Auth/credential flows map to app *codes* (not raw detail) because they drive UI branching and are already translated in en+de.

### The Util — `src/api/problemDetail.ts`

```ts
interface ProblemDetail { type; title; status; detail?; instance?;
                          errors?: {field,message}[]; incidentId?; }

getProblemDetail(err)           // typed body, or null if not problem+json
getErrorMessage(err, fb)        // detail → Error.message (network) → fallback
getHttpStatus(err)              // err.response.status (for branching)
getFieldErrors(err)             // errors[] (validation), or []
applyFieldErrors(err, setError) // bind errors[] onto a react-hook-form
```

Status branches on the **HTTP** status (`getHttpStatus`, always present on an Axios error); message/fields come from the **body**.

### Flow

```mermaid
flowchart TD
    API[apiClient call] -->|rejects| C{caller}
    C -->|"Redux thunk"| T[catch -> rejectWithValue]
    C -->|"component try/catch"| K[catch]

    T -->|"actions / vouchers / user"| M["getErrorMessage(err, fallback)"]
    T -->|"auth: login / changePw / register"| MAP["map → code\n(getHttpStatus + detail)"]
    M --> ST[("slice.error = detail string")]
    MAP --> SC[("slice.error = code")]

    ST --> UI1[toast / banner shows detail]
    SC --> UI2["component maps code → i18n key\n(or field error / redirect)"]

    K --> MK["getErrorMessage(err, t('…generic'))"] --> UI3[toast / inline]
```

### Two Strategies

**Raw detail** — `ActionSlice`, `RewardSlice`, `UserSlice`, `ActionCreatePage`:
`rejectWithValue(getErrorMessage(error, fallback))`. The component shows that string (toast/banner). Business details like "Insufficient points" / "Voucher not found" appear verbatim; generic 500 / network falls back to the localized key.

**Auth codes** — `AuthSlice` (`mapLoginError` / `mapChangePasswordError` / `mapRegisterError`): emit a stable code, not raw detail, because codes drive UI branching and are fully translated:

| Flow                                                 | Code                     | Drives                       |
|------------------------------------------------------|--------------------------|------------------------------|
| login 403 + `detail=email_not_verified`              | `email_not_verified`     | redirect → verify-email page |
| login 401                                            | `invalid_credentials`    | inline alert                 |
| changePassword 400 + `detail=wrong_current_password` | `wrong_current_password` | inline alert                 |
| register 409 + `detail=username_taken`/`email_taken` | same                     | per-field error on the form  |

Any other failure → generic banner (`*.errorGeneric`).

### Validation Errors (`errors[]`)

`applyFieldErrors(err, form.setError)` binds a 400 `validation-error` body onto react-hook-form fields (field name must match the form field). Most forms pre-validate with Zod, so server `errors[]` is an edge case; the helper is the seam for binding them where a form submits a `@Valid` DTO directly.

### Conventions

- Every `catch` / rejected thunk routes through `getErrorMessage(err, fallback)` — no silent failures, no bare "Something went wrong" that ignores the server.
- Browser-origin errors (geolocation) and the external Formspree contact form are not `problem+json` and are handled with their own messages.
- i18n: backend `detail` is English; for raw-detail surfaces German users may see English on backend errors — accepted trade-off (no mapping layer). Auth code→key messages are fully translated.

### Key Files

| File                                                   | Role                              |
|--------------------------------------------------------|-----------------------------------|
| `src/api/problemDetail.ts` (+`.test.ts`)               | Typed model + parser/helpers      |
| `src/store/slices/AuthSlice.ts`                        | Auth code mapping                 |
| `src/store/slices/{Action,Reward,User}Slice.ts`        | Raw-detail via `getErrorMessage`  |
| `src/components/Auth/{LoginPage,RegisterPage}.tsx`     | Code → message / per-field errors |
| `src/components/ActionCreatePage/ActionCreatePage.tsx` | Toast shows `detail`              |
| `public/locales/{en,de}/common.json`                   | Translated auth/error keys        |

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

Frontend Login page handles authentication with a session Token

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

| Metric     | Value      |
|------------|------------|
| Statements | **94.72%** |
| Branches   | **90.8%**  |
| Functions  | **88.88%** |
| Lines      | **94.72%** |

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

### CI Integration

In the GitHub Actions CI workflow (`ci.yml`), the following run:

1. **ESLint** (`yarn lint`)
2. **Prettier check** (`yarn prettier --check .`)
3. **Vitest with coverage** (`yarn test:coverage`)
4. **Production build** (`yarn build`)
5. **Coverage report as PR comment** (via `davelosert/vitest-coverage-report-action`)

See [[Deployment]] for details on the CI/CD pipeline.
