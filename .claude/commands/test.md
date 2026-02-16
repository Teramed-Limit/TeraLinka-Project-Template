---
description: Generate tests for existing code
allowed-tools: Read, Write, Edit, Glob, Grep, Bash(yarn:test*), Bash(dotnet:test*)
---

# Generate Tests

Generate tests for: $ARGUMENTS

## Instructions

### 1. Analyze Target File

Read the file provided by the user and determine:
- File type (frontend component, hook, backend service, controller, etc.)
- Testing framework to use
- Test patterns to apply

### 2. Identify Test Cases

Analyze the code to identify:
- Happy path scenarios
- Edge cases
- Error handling paths
- All public methods/functions
- Component states (loading, error, empty, success)

### 3. Frontend Tests (Vitest + RTL)

For React components and hooks:

**Component Test Template**:

```tsx
import { render, screen, waitFor } from '@/test/utils';
import { userEvent } from '@testing-library/user-event';
import { {ComponentName} } from './{ComponentName}';
import { get{ComponentName}Props } from '@/test/factories/props';

describe('{ComponentName}', () => {
  describe('Rendering', () => {
    it('should render with default props', () => {
      const props = get{ComponentName}Props();
      render(<{ComponentName} {...props} />);

      // Assert rendered elements
    });

    it('should render loading state', () => {
      // Test loading UI
    });

    it('should render error state', () => {
      // Test error UI
    });

    it('should render empty state', () => {
      // Test empty UI
    });
  });

  describe('User Interactions', () => {
    it('should call onClick when button is clicked', async () => {
      const user = userEvent.setup();
      const onClick = vi.fn();
      const props = get{ComponentName}Props({ onClick });

      render(<{ComponentName} {...props} />);

      await user.click(screen.getByRole('button'));

      expect(onClick).toHaveBeenCalled();
    });
  });

  describe('Edge Cases', () => {
    // Edge case tests
  });
});
```

**Hook Test Template**:

```tsx
import { renderHook, act, waitFor } from '@testing-library/react';
import { {hookName} } from './{hookName}';

describe('{hookName}', () => {
  it('should return initial state', () => {
    const { result } = renderHook(() => {hookName}());

    expect(result.current.value).toBe(initialValue);
  });

  it('should update state when action is called', () => {
    const { result } = renderHook(() => {hookName}());

    act(() => {
      result.current.action();
    });

    expect(result.current.value).toBe(expectedValue);
  });
});
```

**API Hook Test Template**:

```tsx
import { renderHook, waitFor } from '@testing-library/react';
import { server } from '@/test/mocks/server';
import { http, HttpResponse } from 'msw';
import { use{Resource} } from './use{Resource}';
import { createWrapper } from '@/test/utils';

describe('use{Resource}', () => {
  it('should fetch data successfully', async () => {
    const { result } = renderHook(() => use{Resource}(), {
      wrapper: createWrapper(),
    });

    await waitFor(() => {
      expect(result.current.isSuccess).toBe(true);
    });

    expect(result.current.data).toBeDefined();
  });

  it('should handle error', async () => {
    server.use(
      http.get('/api/{resource}', () => {
        return HttpResponse.json({ message: 'Error' }, { status: 500 });
      })
    );

    const { result } = renderHook(() => use{Resource}(), {
      wrapper: createWrapper(),
    });

    await waitFor(() => {
      expect(result.current.isError).toBe(true);
    });
  });
});
```

### 4. Backend Tests (xUnit + Moq)

For ASP.NET Core services and controllers:

**Service Test Template**:

```csharp
namespace UnitTests.Application.Services;

public class {ServiceName}Tests
{
    private readonly Mock<I{Repository}Repository> _{repository}RepositoryMock;
    private readonly {ServiceName} _sut;

    public {ServiceName}Tests()
    {
        _{repository}RepositoryMock = new Mock<I{Repository}Repository>();
        _sut = new {ServiceName}(_{repository}RepositoryMock.Object);
    }

    [Fact]
    public async Task {MethodName}_When{Scenario}_Should{ExpectedBehavior}()
    {
        // Arrange
        var input = {Factory}.Create();
        _{repository}RepositoryMock
            .Setup(x => x.{Method}(It.IsAny<{Type}>(), It.IsAny<CancellationToken>()))
            .ReturnsAsync(expected);

        // Act
        var result = await _sut.{MethodName}(input);

        // Assert
        result.IsSuccess.Should().BeTrue();
        result.Value.Should().NotBeNull();
    }

    [Fact]
    public async Task {MethodName}_When{ErrorScenario}_Should{ReturnError}()
    {
        // Arrange
        _{repository}RepositoryMock
            .Setup(x => x.{Method}(It.IsAny<{Type}>(), It.IsAny<CancellationToken>()))
            .ReturnsAsync((Entity?)null);

        // Act
        var result = await _sut.{MethodName}(input);

        // Assert
        result.IsFailure.Should().BeTrue();
        result.Error!.Type.Should().Be(ErrorType.NotFound);
    }
}
```

**Controller Test Template**:

```csharp
namespace IntegrationTests.Api.Controllers;

[Collection("Integration")]
public class {Controller}ControllerTests : IAsyncLifetime
{
    private readonly IntegrationTestFixture _fixture;

    public {Controller}ControllerTests(IntegrationTestFixture fixture)
    {
        _fixture = fixture;
    }

    public Task InitializeAsync() => _fixture.ResetDatabaseAsync();
    public Task DisposeAsync() => Task.CompletedTask;

    [Fact]
    public async Task {Action}_ShouldReturn{StatusCode}_When{Scenario}()
    {
        // Arrange
        var entity = {Factory}.Create();
        _fixture.DbContext.{Entities}.Add(entity);
        await _fixture.DbContext.SaveChangesAsync();

        // Act
        var response = await _fixture.Client.GetAsync("/api/{path}");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);
    }
}
```

### 5. Create Factory (if not exists)

If the target code needs a factory that doesn't exist, create it:

**Frontend Factory**:
```tsx
// test/factories/{entity}.ts
export function getMock{Entity}(overrides?: Partial<{Entity}>): {Entity} {
  return {
    id: crypto.randomUUID(),
    // default values
    ...overrides,
  };
}
```

**Backend Factory**:
```csharp
// tests/UnitTests/Factories/{Entity}Factory.cs
public static class {Entity}Factory
{
    public static {Entity} Create({overrides})
    {
        return new {Entity}
        {
            Id = Guid.NewGuid(),
            // default values
        };
    }
}
```

### 6. Output

After generating tests:
- Show test file path
- List test cases created
- Run the tests
- Report results

## Example

```
User: /test frontend/src/components/UserCard.tsx

Claude:
Analyzing UserCard.tsx...

Component accepts: UserCardProps { user, onEdit, onDelete, className }
Renders: User info with edit and delete buttons

Creating test file: frontend/src/components/UserCard.test.tsx

Test cases:
- should render user name and email
- should render user avatar
- should call onEdit when edit button clicked
- should call onDelete when delete button clicked
- should apply custom className

Running tests...
✓ All 5 tests passed

Test file created at:
frontend/src/components/UserCard.test.tsx
```

```
User: /test backend/src/Application/Services/UserService.cs

Claude:
Analyzing UserService.cs...

Methods found:
- GetByIdAsync
- GetAllAsync
- CreateAsync
- UpdateAsync
- DeleteAsync

Creating test file: backend/tests/UnitTests/Application/Services/UserServiceTests.cs

Test cases:
- GetByIdAsync_WhenUserExists_ShouldReturnUser
- GetByIdAsync_WhenUserNotExists_ShouldReturnNotFound
- CreateAsync_WhenValidRequest_ShouldCreateUser
- CreateAsync_WhenEmailExists_ShouldReturnConflict
- UpdateAsync_WhenUserExists_ShouldUpdateUser
- DeleteAsync_WhenUserExists_ShouldDeleteUser

Running tests...
✓ All 6 tests passed

Test file created at:
backend/tests/UnitTests/Application/Services/UserServiceTests.cs
```
