# Testing Requirements

## Minimum Test Coverage: 80%

Test Types (ALL required):
1. **Unit Tests** - Individual functions, utilities, components, services
2. **Integration Tests** - API endpoints, database operations, user flows

## Test-Driven Development

MANDATORY workflow for new features:
1. Write test first (RED)
2. Run test - it should FAIL
3. Write minimal implementation (GREEN)
4. Run test - it should PASS
5. Refactor (IMPROVE)
6. Verify coverage (80%+)

## Test Frameworks

- **Frontend**: Vitest + React Testing Library (RTL)
- **Backend**: xUnit + Moq + FluentAssertions

## Troubleshooting Test Failures

1. Check test isolation (each test independent)
2. Verify mocks are correct
3. Fix implementation, not tests (unless tests are wrong)
4. Use `/tdd` command for TDD workflow

## Agent Support

- Use `/tdd` command PROACTIVELY for new features
- Use `/test-coverage` to analyze coverage gaps
- Use `/verify` before creating PRs

## Test Organization

### Frontend
```
src/components/Button/
├── Button.tsx
└── Button.test.tsx

src/hooks/
├── useUser.ts
└── useUser.test.ts
```

### Backend
```
backend/tests/
├── Unit/
│   ├── Services/
│   │   └── UserServiceTests.cs
│   └── Validators/
│       └── CreateUserDtoValidatorTests.cs
└── Integration/
    └── Controllers/
        └── UserControllerTests.cs
```
