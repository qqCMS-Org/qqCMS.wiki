# Testing Guide

This guide describes the testing suites available in the qqCMS monorepo and provides instructions on how to run them locally and in CI environments.

---

## Available Test Suites

The project features a multi-tiered testing strategy spanning E2E, HTTP integration, and component/unit tests.

### 1. End-to-End (E2E) Playwright Tests
* **Location**: `tests/e2e/`
* **Description**: Simulates real browser interactions in headless Chrome/Chromium. Tests cross-application user flows including admin login, session validation, content collection management, localization, language switching, and public website routing.
* **Orchestration**: Automatically spawns and tears down all three monorepo services (`apps/api`, `apps/admin`, and `apps/web`) using Playwright's `webServer` orchestration.

### 2. Backend API Integration & Service Tests (`apps/api`)
* **Location**: `apps/api/src/`
* **Description**:
  - **Service Layer Unit Tests** (`*.service.test.ts`): Module mocks verifying service logic (auth, collections, pages, media, navigation, languages, and settings) in isolation.
  - **Elysia HTTP Integration Tests** (`src/api.integration.test.ts`): Bypasses network overhead via Elysia's `app.handle()` interface to test request validation, routing, error handling, rate-limiting, and CORS configurations.
* **Database**: Runs on a high-performance in-memory isolated PGlite instance during testing (`process.env.NODE_ENV === "test"`), preventing parallel lockups and database state contamination.

### 3. Admin Web App Component Tests (`apps/admin`)
* **Location**: `apps/admin/src/` (e.g. `LoginForm.test.tsx`, `LanguagesTable.test.tsx`)
* **Description**: Vitest unit/component tests in virtual browser environment (`happy-dom`) using `@testing-library/preact`. Validates preact state, form inputs, validation signals, interactive elements, and UI rendering.

### 4. Shared UI Package Component Tests (`packages/ui`)
* **Location**: `packages/ui/src/` (e.g. `components.test.tsx`)
* **Description**: Component tests for shared design system islands (`Button`, `Input`, `Card`, `Toggle`, `Logo`, and `ThemeSwitcher`) confirming visual state rendering, accessibility attributes (`aria`), and reactivity.

---

## How to Run the Tests

Make sure you have installed all monorepo dependencies first using `bun install`.

### Run End-to-End (E2E) Tests
Runs the full Playwright suite, automatically spinning up local development servers:
```bash
bunx playwright test
```

### Run Backend API Tests
Runs all backend service and Elysia HTTP integration tests:
```bash
# In the root workspace or in apps/api:
cd apps/api
bun test
```
*Note: Service tests mock repository layers, while integration tests run on an isolated in-memory PGlite database instance.*

### Run Admin Panel Component Tests
Runs Vitest for the Astro admin preact elements:
```bash
# In apps/admin:
cd apps/admin
bun run test
```

### Run Shared UI Component Tests
Runs Vitest for the Preact design system elements:
```bash
# In packages/ui:
cd packages/ui
bun run test
```

---

## Workspace Integrity Checks

Before pushing commits or creating pull requests, ensure that the workspace builds, compiles, and formats successfully:

### Linting (Biome)
Checks and automatically formats code across all applications:
```bash
bun run lint
```

### Typechecking
Ensures TypeScript compiles with no errors:
```bash
bun run typecheck
```
