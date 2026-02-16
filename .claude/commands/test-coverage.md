# Test Coverage

Analyze test coverage, identify gaps, and generate missing tests to reach 80%+ coverage.

## Step 1: Detect Test Framework

### Frontend
- **Framework**: Vitest
- **Coverage Command**: `cd frontend && yarn test --coverage`

### Backend
- **Framework**: xUnit
- **Coverage Command**: `cd backend && dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=cobertura`

## Step 2: Analyze Coverage Report

1. Run the coverage commands
2. Parse the output (JSON summary or terminal output)
3. List files **below 80% coverage**, sorted worst-first
4. For each under-covered file, identify:
   - Untested functions or methods
   - Missing branch coverage (if/else, switch, error paths)
   - Dead code that inflates the denominator

## Step 3: Generate Missing Tests

For each under-covered file, generate tests following this priority:

1. **Happy path** — Core functionality with valid inputs
2. **Error handling** — Invalid inputs, missing data, exceptions
3. **Edge cases** — Empty arrays, null/undefined, boundary values (0, -1, MAX_INT)
4. **Branch coverage** — Each if/else, switch case, ternary

### Test Generation Rules

**Frontend (Vitest + RTL)**:
- Place tests adjacent to source: `Button.tsx` → `Button.test.tsx`
- Use React Testing Library for component tests
- Mock API calls with `vi.mock()`
- Test user interactions, not implementation details

**Backend (xUnit + Moq)**:
- Place tests in `backend/tests/` with matching namespace
- Use Moq for mocking dependencies
- Use FluentAssertions for readable assertions
- Test service layer and API endpoints

### Test Patterns

**Frontend Component Test**:
```tsx
import { render, screen, fireEvent } from '@testing-library/react'
import { Button } from './Button'

describe('Button', () => {
  it('renders with text', () => {
    render(<Button>Click me</Button>)
    expect(screen.getByText('Click me')).toBeInTheDocument()
  })

  it('calls onClick when clicked', () => {
    const onClick = vi.fn()
    render(<Button onClick={onClick}>Click</Button>)

    fireEvent.click(screen.getByRole('button'))

    expect(onClick).toHaveBeenCalledTimes(1)
  })
})
```

**Backend Service Test**:
```csharp
public class UserServiceTests
{
    [Fact]
    public async Task GetUserAsync_WithValidId_ReturnsUser()
    {
        // Arrange
        var repository = new Mock<IUserRepository>();
        repository.Setup(r => r.GetByIdAsync(1, It.IsAny<CancellationToken>()))
            .ReturnsAsync(new User { Id = 1, Name = "Test" });
        var service = new UserService(repository.Object);

        // Act
        var result = await service.GetUserAsync(1, CancellationToken.None);

        // Assert
        result.IsSuccess.Should().BeTrue();
        result.Value.Name.Should().Be("Test");
    }
}
```

## Step 4: Verify

1. Run the full test suite — all tests must pass
2. Re-run coverage — verify improvement
3. If still below 80%, repeat Step 3 for remaining gaps

## Step 5: Report

Show before/after comparison:

```
Coverage Report
──────────────────────────────
File                          Before  After
frontend/src/components/
  Button.tsx                  45%     88%
  Form.tsx                    32%     82%

backend/src/Application/
  Services/UserService.cs     60%     85%

──────────────────────────────
Overall:                      67%     84%  ✅
```

## Focus Areas

- Functions with complex branching (high cyclomatic complexity)
- Error handlers and catch blocks
- Utility functions used across the codebase
- API endpoint handlers (request → response flow)
- Edge cases: null, undefined, empty string, empty array, zero, negative numbers

## Coverage Thresholds

- **80% minimum** for all code
- **100% required** for:
  - Financial calculations
  - Authentication logic
  - Security-critical code
  - Core business logic
