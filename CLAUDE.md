# CLAUDE.md

Rules for AI agents working in this repo.

- Stack: Playwright + TypeScript. Page Objects in `src/pages`, fixtures in `src/fixtures/test.ts`. Import `test` and `expect` from the fixtures, not from `@playwright/test`.
- Use `getByRole` / `getByLabel` / `getByTestId` locators. No CSS chains, no XPath.
- Never use `waitForTimeout` or `force: true` (ESLint fails on both). Wait for a locator or a network response.
- Each test gets its own `workspace` and creates its own data through the API (`buildShipment` in `src/data`). No shared state between tests.
- Do not change existing assertions to make a test pass. If the app behaves differently from the test, report it as a possible bug instead.
- Don't invent API fields or gRPC messages: check `src/api/schemas.ts` and `proto/` first.
- The `db` project is read-only: check rows, never write to the database from tests.
- Before you finish: `npm run lint`, `npm run typecheck`, and run only the project you touched (`npm run test:api`, `test:ui`, ...).
