---
name: tdd-workflow
description: Use this skill when writing new features, fixing bugs, or refactoring code. Enforces test-driven development with 80%+ coverage including unit and integration tests for React + ASP.NET Core.
---

# Test-Driven Development Workflow

This skill ensures all code development follows TDD principles with comprehensive test coverage for both frontend and backend.

## When to Activate

- Writing new features or functionality
- Fixing bugs or issues
- Refactoring existing code
- Adding API endpoints
- Creating new components

## Core Principles

### 1. Tests BEFORE Code
ALWAYS write tests first, then implement code to make tests pass.

### 2. Coverage Requirements
- Minimum 80% coverage (unit + integration)
- All edge cases covered
- Error scenarios tested
- Boundary conditions verified

### 3. Test Types

#### Frontend (Vitest + React Testing Library)
- **Unit Tests**: Individual components, hooks, utilities
- **Integration Tests**: User flows with multiple components, API integration

#### Backend (xUnit + Moq + FluentAssertions)
- **Unit Tests**: Services, validators, utilities
- **Integration Tests**: API endpoints, database operations

## TDD Workflow Steps

### Step 1: Write User Journeys
```
As a [role], I want to [action], so that [benefit]

Example:
As a user, I want to submit a form with validation,
so that I can save my data correctly.
```

### Step 2: Generate Test Cases

#### Frontend Example (Vitest + RTL)
```typescript
import { render, screen, fireEvent } from '@testing-library/react'
import { Button } from './Button'

describe('Button', () => {
  it('renders with correct text', () => {
    render(<Button>Click me</Button>)
    expect(screen.getByText('Click me')).toBeInTheDocument()
  })

  it('calls onClick when clicked', () => {
    const handleClick = vi.fn()
    render(<Button onClick={handleClick}>Click</Button>)

    fireEvent.click(screen.getByRole('button'))

    expect(handleClick).toHaveBeenCalledTimes(1)
  })

  it('is disabled when disabled prop is true', () => {
    render(<Button disabled>Click</Button>)
    expect(screen.getByRole('button')).toBeDisabled()
  })
})
```

#### Backend Example (xUnit + Moq)
```csharp
public class UserServiceTests
{
    [Fact]
    public async Task CreateUserAsync_WithValidData_ReturnsSuccess()
    {
        // Arrange
        var repository = new Mock<IUserRepository>();
        var validator = new Mock<IValidator<CreateUserDto>>();
        validator.Setup(v => v.ValidateAsync(It.IsAny<CreateUserDto>(), default))
            .ReturnsAsync(new ValidationResult());

        var service = new UserService(repository.Object, validator.Object);
        var dto = new CreateUserDto { Name = "Test User", Email = "test@example.com" };

        // Act
        var result = await service.CreateUserAsync(dto, CancellationToken.None);

        // Assert
        result.IsSuccess.Should().BeTrue();
        result.Value.Name.Should().Be("Test User");
    }

    [Fact]
    public async Task CreateUserAsync_WithInvalidData_ReturnsFailure()
    {
        // Arrange
        var repository = new Mock<IUserRepository>();
        var validator = new Mock<IValidator<CreateUserDto>>();
        validator.Setup(v => v.ValidateAsync(It.IsAny<CreateUserDto>(), default))
            .ReturnsAsync(new ValidationResult(new[] {
                new ValidationFailure("Email", "Email is required")
            }));

        var service = new UserService(repository.Object, validator.Object);
        var dto = new CreateUserDto { Name = "Test" };

        // Act
        var result = await service.CreateUserAsync(dto, CancellationToken.None);

        // Assert
        result.IsFailure.Should().BeTrue();
        result.Error.Should().Contain("Email");
    }
}
```

### Step 3: Run Tests (They Should Fail)
```bash
# Frontend
cd frontend && yarn test

# Backend
cd backend && dotnet test
```

### Step 4: Implement Code
Write minimal code to make tests pass.

### Step 5: Run Tests Again
```bash
# Tests should now pass
```

### Step 6: Refactor
Improve code quality while keeping tests green:
- Remove duplication
- Improve naming
- Optimize performance
- Enhance readability

### Step 7: Verify Coverage
```bash
# Frontend
cd frontend && yarn test --coverage

# Backend
cd backend && dotnet test /p:CollectCoverage=true
```

## Testing Patterns

### Frontend Hook Test Pattern
```tsx
import { renderHook, waitFor } from '@testing-library/react'
import { useUser } from './useUser'

describe('useUser', () => {
  it('fetches user data successfully', async () => {
    const { result } = renderHook(() => useUser('123'))

    await waitFor(() => expect(result.current.isSuccess).toBe(true))

    expect(result.current.data).toEqual({
      id: '123',
      name: 'Test User'
    })
  })

  it('handles fetch error', async () => {
    const { result } = renderHook(() => useUser('invalid'))

    await waitFor(() => expect(result.current.isError).toBe(true))
  })
})
```

### Backend API Integration Test Pattern
```csharp
public class UserControllerTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public UserControllerTests(WebApplicationFactory<Program> factory)
    {
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task GetUsers_ReturnsOkWithUsers()
    {
        // Act
        var response = await _client.GetAsync("/api/users");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);
        var users = await response.Content.ReadFromJsonAsync<List<UserDto>>();
        users.Should().NotBeNull();
    }

    [Fact]
    public async Task CreateUser_WithValidData_ReturnsCreated()
    {
        // Arrange
        var dto = new CreateUserDto { Name = "Test", Email = "test@example.com" };

        // Act
        var response = await _client.PostAsJsonAsync("/api/users", dto);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Created);
        var user = await response.Content.ReadFromJsonAsync<UserDto>();
        user.Name.Should().Be("Test");
    }
}
```

## Test File Organization

```
frontend/src/
├── components/
│   ├── Button/
│   │   ├── Button.tsx
│   │   └── Button.test.tsx
│   └── Form/
│       ├── Form.tsx
│       └── Form.test.tsx
└── hooks/
    ├── useUser.ts
    └── useUser.test.ts

backend/tests/
├── Unit/
│   ├── Services/
│   │   └── UserServiceTests.cs
│   └── Validators/
│       └── CreateUserDtoValidatorTests.cs
└── Integration/
    ├── Controllers/
    │   └── UserControllerTests.cs
    └── Repositories/
        └── UserRepositoryTests.cs
```

## Mocking Patterns

### Frontend (Vitest)
```typescript
// Mock API client
vi.mock('@/api/client', () => ({
  api: {
    users: {
      getAll: vi.fn(() => Promise.resolve([{ id: 1, name: 'Test' }])),
      create: vi.fn((data) => Promise.resolve(data))
    }
  }
}))
```

### Backend (Moq)
```csharp
// Mock repository
var repository = new Mock<IUserRepository>();
repository.Setup(r => r.GetAllAsync(It.IsAny<CancellationToken>()))
    .ReturnsAsync(new List<User> { new User { Id = 1, Name = "Test" } });

// Mock validator
var validator = new Mock<IValidator<CreateUserDto>>();
validator.Setup(v => v.ValidateAsync(It.IsAny<CreateUserDto>(), default))
    .ReturnsAsync(new ValidationResult());
```

## Test Coverage Verification

### Frontend
```bash
cd frontend && yarn test --coverage

# Should show:
# Statements   : 80%+
# Branches     : 80%+
# Functions    : 80%+
# Lines        : 80%+
```

### Backend
```bash
cd backend && dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=cobertura

# Check coverage report
```

## Common Testing Mistakes to Avoid

### ❌ WRONG: Testing Implementation Details
```tsx
// Don't test internal state
expect(component.state.count).toBe(5)
```

### ✅ CORRECT: Test User-Visible Behavior
```tsx
// Test what users see
expect(screen.getByText('Count: 5')).toBeInTheDocument()
```

### ❌ WRONG: No Test Isolation
```csharp
// Tests depend on each other
[Fact]
public async Task Test1_Creates() { /* ... */ }

[Fact]
public async Task Test2_UsesDataFromTest1() { /* BAD */ }
```

### ✅ CORRECT: Independent Tests
```csharp
// Each test sets up its own data
[Fact]
public async Task Test1_Creates()
{
    var user = CreateTestUser();
    // Test logic
}

[Fact]
public async Task Test2_Updates()
{
    var user = CreateTestUser();
    // Update logic
}
```

## Best Practices

1. **Write Tests First** - Always TDD
2. **One Assert Per Test** - Focus on single behavior
3. **Descriptive Test Names** - Explain what's tested
4. **Arrange-Act-Assert** - Clear test structure
5. **Mock External Dependencies** - Isolate unit tests
6. **Test Edge Cases** - Null, undefined, empty, large
7. **Test Error Paths** - Not just happy paths
8. **Keep Tests Fast** - Unit tests < 50ms each
9. **Clean Up After Tests** - No side effects
10. **Review Coverage Reports** - Identify gaps

## Success Metrics

- 80%+ code coverage achieved
- All tests passing (green)
- No skipped or disabled tests
- Fast test execution (< 30s for unit tests)
- Tests catch bugs before production

---

**Remember**: Tests are not optional. They are the safety net that enables confident refactoring, rapid development, and production reliability.
