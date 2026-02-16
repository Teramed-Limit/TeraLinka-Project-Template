---
description: Generate and run end-to-end tests with Playwright for React + ASP.NET Core applications. Creates test journeys, runs tests, captures screenshots/videos/traces, and uploads artifacts.
---

# E2E Command

This command invokes the **e2e-runner** agent to generate, maintain, and execute end-to-end tests using Playwright for the React + ASP.NET Core monorepo.

## What This Command Does

1. **Generate Test Journeys** - Create Playwright tests for user flows spanning frontend and backend
2. **Run E2E Tests** - Execute tests across browsers
3. **Capture Artifacts** - Screenshots, videos, traces on failures
4. **Upload Results** - HTML reports and JUnit XML
5. **Identify Flaky Tests** - Quarantine unstable tests

## When to Use

Use `/e2e` when:
- Testing critical user journeys (login, CRUD operations, workflows)
- Verifying multi-step flows work end-to-end
- Testing UI interactions and navigation
- Validating integration between React frontend and ASP.NET Core backend
- Preparing for production deployment
- Ensuring API responses correctly update UI

## How It Works

The e2e-runner agent will:

1. **Analyze user flow** and identify test scenarios
2. **Generate Playwright test** using Page Object Model pattern
3. **Run tests** across multiple browsers (Chrome, Firefox, Safari)
4. **Capture failures** with screenshots, videos, and traces
5. **Generate report** with results and artifacts
6. **Identify flaky tests** and recommend fixes

## Example Usage

```
User: /e2e Test the user registration and login flow

Agent (e2e-runner):
# E2E Test Generation: User Registration and Login Flow

## Test Scenario Identified

**User Journey:** Register Account → Verify Email → Login → View Dashboard

**Test Coverage:**
1. Navigate to registration page
2. Fill registration form with valid data
3. Submit and verify success message
4. Login with new credentials
5. Verify dashboard loads with user data
6. Check API integration (JWT token stored)

## Generated Test Code

```typescript
// frontend/e2e/specs/auth/registration-login.spec.ts
import { test, expect } from '@playwright/test'
import { RegistrationPage } from '../../pages/RegistrationPage'
import { LoginPage } from '../../pages/LoginPage'
import { DashboardPage } from '../../pages/DashboardPage'

test.describe('User Registration and Login Flow', () => {
  const testEmail = `test-${Date.now()}@example.com`
  const testPassword = 'Test123!@#'
  const testName = 'Test User'

  test('complete registration and login flow', async ({ page }) => {
    // 1. Navigate to registration page
    const registrationPage = new RegistrationPage(page)
    await registrationPage.goto()

    // Verify page loaded
    await expect(page).toHaveTitle(/Register/)
    await expect(page.locator('h1')).toContainText('Create Account')

    // 2. Fill registration form
    await registrationPage.nameInput.fill(testName)
    await registrationPage.emailInput.fill(testEmail)
    await registrationPage.passwordInput.fill(testPassword)
    await registrationPage.confirmPasswordInput.fill(testPassword)

    // 3. Submit and wait for API response
    const registerResponse = page.waitForResponse(
      resp => resp.url().includes('/api/auth/register') && resp.status() === 201
    )

    await registrationPage.submitButton.click()
    const response = await registerResponse

    // Verify API response
    const responseBody = await response.json()
    expect(responseBody).toHaveProperty('userId')
    expect(responseBody).toHaveProperty('email', testEmail)

    // Verify success message
    const successMessage = page.locator('[data-testid="success-message"]')
    await expect(successMessage).toBeVisible()
    await expect(successMessage).toContainText(/successfully registered/i)

    // Take screenshot
    await page.screenshot({ path: 'artifacts/registration-success.png' })

    // 4. Navigate to login
    const loginPage = new LoginPage(page)
    await loginPage.goto()

    // 5. Login with new credentials
    const loginResponse = page.waitForResponse(
      resp => resp.url().includes('/api/auth/login') && resp.status() === 200
    )

    await loginPage.login(testEmail, testPassword)
    const loginResponseData = await (await loginResponse).json()

    // Verify JWT token received
    expect(loginResponseData).toHaveProperty('token')
    expect(loginResponseData).toHaveProperty('refreshToken')

    // Verify token stored in localStorage
    const token = await page.evaluate(() => localStorage.getItem('auth-token'))
    expect(token).toBeTruthy()

    // 6. Verify dashboard loads
    await expect(page).toHaveURL(/\/dashboard/)

    const dashboard = new DashboardPage(page)
    await expect(dashboard.welcomeMessage).toBeVisible()
    await expect(dashboard.welcomeMessage).toContainText(testName)

    // Verify user data loaded via API
    const userDataResponse = page.waitForResponse(
      resp => resp.url().includes('/api/users/me') && resp.status() === 200
    )
    await page.reload()
    const userData = await (await userDataResponse).json()

    expect(userData.email).toBe(testEmail)
    expect(userData.name).toBe(testName)

    // Take final screenshot
    await page.screenshot({ path: 'artifacts/dashboard-logged-in.png' })
  })

  test('registration with existing email shows error', async ({ page }) => {
    const registrationPage = new RegistrationPage(page)
    await registrationPage.goto()

    // Try to register with existing email
    await registrationPage.nameInput.fill('Another User')
    await registrationPage.emailInput.fill('existing@example.com')
    await registrationPage.passwordInput.fill(testPassword)
    await registrationPage.confirmPasswordInput.fill(testPassword)

    // Wait for error response
    const errorResponse = page.waitForResponse(
      resp => resp.url().includes('/api/auth/register') && resp.status() === 409
    )

    await registrationPage.submitButton.click()
    await errorResponse

    // Verify error message
    const errorMessage = page.locator('[data-testid="error-message"]')
    await expect(errorMessage).toBeVisible()
    await expect(errorMessage).toContainText(/email.*already.*exists/i)
  })

  test('validates password strength', async ({ page }) => {
    const registrationPage = new RegistrationPage(page)
    await registrationPage.goto()

    // Try weak password
    await registrationPage.passwordInput.fill('weak')
    await registrationPage.confirmPasswordInput.fill('weak')

    // Should show validation error (frontend validation)
    const validationError = page.locator('[data-testid="password-validation-error"]')
    await expect(validationError).toBeVisible()
    await expect(validationError).toContainText(/at least 8 characters/i)

    // Submit button should be disabled
    await expect(registrationPage.submitButton).toBeDisabled()
  })

  test('validates password confirmation match', async ({ page }) => {
    const registrationPage = new RegistrationPage(page)
    await registrationPage.goto()

    await registrationPage.passwordInput.fill(testPassword)
    await registrationPage.confirmPasswordInput.fill('DifferentPassword123!')

    // Should show validation error
    const validationError = page.locator('[data-testid="password-match-error"]')
    await expect(validationError).toBeVisible()
    await expect(validationError).toContainText(/passwords.*not.*match/i)
  })
})
```

## Page Object Models

```typescript
// frontend/e2e/pages/RegistrationPage.ts
import { Page, Locator } from '@playwright/test'

export class RegistrationPage {
  readonly page: Page
  readonly nameInput: Locator
  readonly emailInput: Locator
  readonly passwordInput: Locator
  readonly confirmPasswordInput: Locator
  readonly submitButton: Locator

  constructor(page: Page) {
    this.page = page
    this.nameInput = page.locator('[data-testid="name-input"]')
    this.emailInput = page.locator('[data-testid="email-input"]')
    this.passwordInput = page.locator('[data-testid="password-input"]')
    this.confirmPasswordInput = page.locator('[data-testid="confirm-password-input"]')
    this.submitButton = page.locator('[data-testid="register-submit"]')
  }

  async goto() {
    await this.page.goto('/register')
  }
}
```

## Running Tests

```bash
cd frontend
npx playwright test e2e/specs/auth/registration-login.spec.ts

Running 4 tests using 3 workers

  ✓  [chromium] › registration-login.spec.ts:9:3 › complete registration and login flow (5.8s)
  ✓  [chromium] › registration-login.spec.ts:72:3 › registration with existing email shows error (2.1s)
  ✓  [chromium] › registration-login.spec.ts:91:3 › validates password strength (1.3s)
  ✓  [chromium] › registration-login.spec.ts:106:3 › validates password confirmation match (1.2s)

  4 passed (10.5s)

Artifacts generated:
- artifacts/registration-success.png
- artifacts/dashboard-logged-in.png
- playwright-report/index.html
```

## Test Report

```
╔══════════════════════════════════════════════════════════════╗
║                    E2E Test Results                          ║
╠══════════════════════════════════════════════════════════════╣
║ Status:     ✅ ALL TESTS PASSED                              ║
║ Total:      4 tests                                          ║
║ Passed:     4 (100%)                                         ║
║ Failed:     0                                                ║
║ Flaky:      0                                                ║
║ Duration:   10.5s                                            ║
╚══════════════════════════════════════════════════════════════╝

Artifacts:
📸 Screenshots: 2 files
📹 Videos: 0 files (only on failure)
🔍 Traces: 0 files (only on failure)
📊 HTML Report: playwright-report/index.html

View report: npx playwright show-report
```

✅ E2E test suite ready for CI/CD integration!
```

## Test Artifacts

When tests run, the following artifacts are captured:

**On All Tests:**
- HTML Report with timeline and results
- JUnit XML for CI integration

**On Failure Only:**
- Screenshot of the failing state
- Video recording of the test
- Trace file for debugging (step-by-step replay)
- Network logs
- Console logs

## Viewing Artifacts

```bash
# View HTML report in browser
cd frontend
npx playwright show-report

# View specific trace file
npx playwright show-trace artifacts/trace-abc123.zip

# Screenshots are saved in artifacts/ directory
open artifacts/registration-success.png
```

## Flaky Test Detection

If a test fails intermittently:

```
⚠️  FLAKY TEST DETECTED: e2e/specs/users/update-profile.spec.ts

Test passed 8/10 runs (80% pass rate)

Common failure:
"Timeout waiting for response '/api/users/me'"

Recommended fixes:
1. Increase timeout: await page.waitForResponse(..., { timeout: 10000 })
2. Add explicit wait: await page.waitForLoadState('networkidle')
3. Check backend performance: API may be slow under test load
4. Verify database state: Ensure test data is properly seeded

Quarantine recommendation: Mark as test.fixme() until fixed
```

## Browser Configuration

Tests run on multiple browsers by default:
- ✅ Chromium (Desktop Chrome)
- ✅ Firefox (Desktop)
- ✅ WebKit (Desktop Safari)
- ✅ Mobile Chrome (optional)

Configure in `frontend/playwright.config.ts` to adjust browsers.

## CI/CD Integration

Add to your CI pipeline:

```yaml
# .github/workflows/e2e.yml
name: E2E Tests

on: [pull_request]

jobs:
  e2e:
    runs-on: ubuntu-latest
    services:
      sqlserver:
        image: mcr.microsoft.com/mssql/server:2022-latest
        env:
          ACCEPT_EULA: Y
          SA_PASSWORD: YourStrong@Passw0rd
        ports:
          - 1433:1433

    steps:
      - uses: actions/checkout@v3

      - name: Setup .NET
        uses: actions/setup-dotnet@v3
        with:
          dotnet-version: '8.0.x'

      - name: Restore backend dependencies
        run: |
          cd backend
          dotnet restore

      - name: Start backend API
        run: |
          cd backend
          dotnet run --project src/Api &
          sleep 10

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Install frontend dependencies
        run: |
          cd frontend
          npm ci

      - name: Install Playwright browsers
        run: |
          cd frontend
          npx playwright install --with-deps

      - name: Run E2E tests
        run: |
          cd frontend
          npx playwright test

      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: playwright-report
          path: frontend/playwright-report/
          retention-days: 30

      - name: Upload test videos
        if: failure()
        uses: actions/upload-artifact@v3
        with:
          name: test-videos
          path: frontend/test-results/
          retention-days: 7
```

## Critical Flows to Test

For React + ASP.NET Core applications, prioritize these E2E tests:

**🔴 CRITICAL (Must Always Pass):**
1. User registration and email verification
2. User login and JWT authentication
3. Protected route access (with and without auth)
4. CRUD operations (Create, Read, Update, Delete)
5. Form validation (frontend and backend)
6. Error handling and user feedback
7. Logout and session cleanup

**🟡 IMPORTANT:**
1. Search and filtering
2. Pagination
3. Sorting
4. Multi-language support (i18n)
5. File upload/download
6. Real-time updates (SignalR if used)
7. Mobile responsive layout
8. Accessibility features

## Best Practices

**DO:**
- ✅ Use Page Object Model for maintainability
- ✅ Use `data-testid` attributes for selectors
- ✅ Wait for API responses, not arbitrary timeouts
- ✅ Test critical user journeys end-to-end
- ✅ Run tests before merging to main
- ✅ Review artifacts when tests fail
- ✅ Test frontend-backend integration
- ✅ Verify API responses update UI correctly
- ✅ Clean up test data after tests

**DON'T:**
- ❌ Use brittle selectors (CSS classes can change)
- ❌ Test implementation details
- ❌ Run tests against production
- ❌ Ignore flaky tests
- ❌ Skip artifact review on failures
- ❌ Test every edge case with E2E (use unit tests)
- ❌ Hardcode test data (use fixtures)

## Important Notes

**CRITICAL:**
- E2E tests should run against test/staging environment
- Never run E2E tests against production API
- Use test database that can be reset between test runs
- Ensure backend API is running before frontend tests
- Configure proper CORS settings for test environment

## Integration with Other Commands

- Use `/plan` to identify critical journeys to test
- Use `/tdd` for unit tests (faster, more granular)
- Use `/e2e` for integration and user journey tests
- Use `/code-review` to verify test quality
- Use `/verify` before creating PRs

## Related Agents

This command invokes the `e2e-runner` agent located at:
`~/.claude/agents/e2e-runner.md`

## Quick Commands

```bash
# Run all E2E tests
cd frontend
npx playwright test

# Run specific test file
npx playwright test e2e/specs/auth/login.spec.ts

# Run in headed mode (see browser)
npx playwright test --headed

# Debug test
npx playwright test --debug

# Run tests for specific browser
npx playwright test --project=chromium

# Generate test code from recording
npx playwright codegen http://localhost:5173

# View HTML report
npx playwright show-report

# View trace file
npx playwright show-trace path/to/trace.zip
```

## Project Structure Reference

```
frontend/
├── e2e/
│   ├── fixtures/          # Test data and helpers
│   │   └── api-helpers.ts
│   ├── pages/             # Page Object Models
│   │   ├── LoginPage.ts
│   │   ├── DashboardPage.ts
│   │   └── RegistrationPage.ts
│   └── specs/             # Test specifications
│       ├── auth/
│       │   ├── login.spec.ts
│       │   └── registration.spec.ts
│       └── features/
│           └── user-profile.spec.ts
├── playwright.config.ts   # Playwright configuration
└── playwright-report/     # Generated test reports
```
