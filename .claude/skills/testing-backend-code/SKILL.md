---
name: testing-backend-code
description: Backend testing patterns with xUnit, Moq, and FluentAssertions for ASP.NET Core. Use when writing unit tests, integration tests, testing repositories, or testing API endpoints.
---

# Backend Testing Patterns

## 核心原則

1. **TDD 流程** - 先寫失敗測試，再實作
2. **Arrange-Act-Assert** - 清晰的測試結構
3. **Factory Pattern** - 統一建立測試資料
4. **隔離測試** - 每個測試獨立執行

## 專案結構

```
backend/tests/
├── UnitTests/
│   ├── Core/
│   │   └── Entities/
│   ├── Application/
│   │   └── Services/
│   └── Factories/
│       └── UserFactory.cs
├── IntegrationTests/
│   ├── Api/
│   │   └── Controllers/
│   ├── Infrastructure/
│   │   └── Repositories/
│   └── Fixtures/
│       └── IntegrationTestFixture.cs
└── Common/
    └── TestBase.cs
```

## xUnit 基本結構

```csharp
namespace UnitTests.Application.Services;

public class UserServiceTests
{
    private readonly Mock<IUserRepository> _userRepositoryMock;
    private readonly Mock<IPasswordHasher> _passwordHasherMock;
    private readonly UserService _sut; // System Under Test

    public UserServiceTests()
    {
        _userRepositoryMock = new Mock<IUserRepository>();
        _passwordHasherMock = new Mock<IPasswordHasher>();
        _sut = new UserService(
            _userRepositoryMock.Object,
            _passwordHasherMock.Object);
    }

    [Fact]
    public async Task GetByIdAsync_WhenUserExists_ShouldReturnUser()
    {
        // Arrange
        var userId = Guid.NewGuid();
        var user = UserFactory.Create(id: userId);
        _userRepositoryMock
            .Setup(x => x.GetByIdAsync(userId, It.IsAny<CancellationToken>()))
            .ReturnsAsync(user);

        // Act
        var result = await _sut.GetByIdAsync(userId);

        // Assert
        result.IsSuccess.Should().BeTrue();
        result.Value.Should().NotBeNull();
        result.Value!.Id.Should().Be(userId);
    }

    [Fact]
    public async Task GetByIdAsync_WhenUserNotExists_ShouldReturnNotFound()
    {
        // Arrange
        var userId = Guid.NewGuid();
        _userRepositoryMock
            .Setup(x => x.GetByIdAsync(userId, It.IsAny<CancellationToken>()))
            .ReturnsAsync((User?)null);

        // Act
        var result = await _sut.GetByIdAsync(userId);

        // Assert
        result.IsFailure.Should().BeTrue();
        result.Error!.Type.Should().Be(ErrorType.NotFound);
    }
}
```

## Factory Pattern

```csharp
// tests/UnitTests/Factories/UserFactory.cs
namespace UnitTests.Factories;

public static class UserFactory
{
    public static User Create(
        Guid? id = null,
        string? name = null,
        string? email = null,
        string? role = null)
    {
        return new User
        {
            Id = id ?? Guid.NewGuid(),
            Name = name ?? "Test User",
            Email = email ?? $"test-{Guid.NewGuid():N}@example.com",
            PasswordHash = "hashed-password",
            Role = role ?? "User",
            CreatedAt = DateTime.UtcNow
        };
    }

    public static List<User> CreateMany(int count)
    {
        return Enumerable.Range(1, count)
            .Select(i => Create(name: $"User {i}"))
            .ToList();
    }

    public static CreateUserRequest CreateRequest(
        string? name = null,
        string? email = null,
        string? password = null)
    {
        return new CreateUserRequest(
            Name: name ?? "Test User",
            Email: email ?? $"test-{Guid.NewGuid():N}@example.com",
            Password: password ?? "Password123!"
        );
    }
}
```

## Moq 使用模式

### 基本 Mock

```csharp
// Setup 回傳值
_repositoryMock
    .Setup(x => x.GetByIdAsync(It.IsAny<Guid>(), It.IsAny<CancellationToken>()))
    .ReturnsAsync(UserFactory.Create());

// Setup 回傳 null
_repositoryMock
    .Setup(x => x.GetByIdAsync(It.IsAny<Guid>(), It.IsAny<CancellationToken>()))
    .ReturnsAsync((User?)null);

// Setup 拋出例外
_repositoryMock
    .Setup(x => x.GetByIdAsync(It.IsAny<Guid>(), It.IsAny<CancellationToken>()))
    .ThrowsAsync(new Exception("Database error"));

// Verify 呼叫
_repositoryMock.Verify(
    x => x.AddAsync(It.IsAny<User>(), It.IsAny<CancellationToken>()),
    Times.Once);

// Verify 未呼叫
_repositoryMock.Verify(
    x => x.DeleteAsync(It.IsAny<User>(), It.IsAny<CancellationToken>()),
    Times.Never);
```

### 驗證參數

```csharp
[Fact]
public async Task CreateAsync_ShouldHashPassword()
{
    // Arrange
    var request = UserFactory.CreateRequest(password: "MyPassword123");

    _passwordHasherMock
        .Setup(x => x.Hash(It.IsAny<string>()))
        .Returns("hashed");

    _userRepositoryMock
        .Setup(x => x.ExistsAsync(It.IsAny<string>(), It.IsAny<CancellationToken>()))
        .ReturnsAsync(false);

    // Act
    await _sut.CreateAsync(request);

    // Assert
    _passwordHasherMock.Verify(
        x => x.Hash("MyPassword123"),
        Times.Once);
}
```

## FluentAssertions

```csharp
// 基本斷言
result.Should().NotBeNull();
result.Should().Be(expected);
result.Should().BeEquivalentTo(expected);

// 集合
users.Should().HaveCount(5);
users.Should().Contain(u => u.Name == "Admin");
users.Should().BeInAscendingOrder(u => u.Name);

// Result Pattern
result.IsSuccess.Should().BeTrue();
result.Value.Should().NotBeNull();
result.Error!.Type.Should().Be(ErrorType.NotFound);

// 例外
await action.Should().ThrowAsync<NotFoundException>();
```

## Integration Tests

### Test Fixture

```csharp
// tests/IntegrationTests/Fixtures/IntegrationTestFixture.cs
namespace IntegrationTests.Fixtures;

public class IntegrationTestFixture : IAsyncLifetime
{
    public HttpClient Client { get; private set; } = null!;
    public AppDbContext DbContext { get; private set; } = null!;

    private WebApplicationFactory<Program> _factory = null!;
    private IServiceScope _scope = null!;

    public async Task InitializeAsync()
    {
        _factory = new WebApplicationFactory<Program>()
            .WithWebHostBuilder(builder =>
            {
                builder.ConfigureServices(services =>
                {
                    // 移除原本的 DbContext
                    var descriptor = services.SingleOrDefault(
                        d => d.ServiceType == typeof(DbContextOptions<AppDbContext>));
                    if (descriptor != null)
                        services.Remove(descriptor);

                    // 使用 In-Memory Database
                    services.AddDbContext<AppDbContext>(options =>
                        options.UseInMemoryDatabase($"TestDb_{Guid.NewGuid()}"));
                });
            });

        Client = _factory.CreateClient();
        _scope = _factory.Services.CreateScope();
        DbContext = _scope.ServiceProvider.GetRequiredService<AppDbContext>();

        await DbContext.Database.EnsureCreatedAsync();
    }

    public async Task DisposeAsync()
    {
        await DbContext.Database.EnsureDeletedAsync();
        _scope.Dispose();
        await _factory.DisposeAsync();
    }

    public async Task ResetDatabaseAsync()
    {
        DbContext.Users.RemoveRange(DbContext.Users);
        await DbContext.SaveChangesAsync();
    }
}

[CollectionDefinition("Integration")]
public class IntegrationTestCollection : ICollectionFixture<IntegrationTestFixture> { }
```

### Controller Integration Test

```csharp
[Collection("Integration")]
public class UsersControllerTests : IAsyncLifetime
{
    private readonly IntegrationTestFixture _fixture;

    public UsersControllerTests(IntegrationTestFixture fixture)
    {
        _fixture = fixture;
    }

    public Task InitializeAsync() => _fixture.ResetDatabaseAsync();
    public Task DisposeAsync() => Task.CompletedTask;

    [Fact]
    public async Task GetAll_ShouldReturnUsers_WhenUsersExist()
    {
        // Arrange
        var user = UserFactory.Create(name: "Test User");
        _fixture.DbContext.Users.Add(user);
        await _fixture.DbContext.SaveChangesAsync();

        // Act
        var response = await _fixture.Client.GetAsync("/api/users");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);

        var users = await response.Content.ReadFromJsonAsync<List<UserDto>>();
        users.Should().HaveCount(1);
        users![0].Name.Should().Be("Test User");
    }

    [Fact]
    public async Task Create_ShouldCreateUser_WhenValidRequest()
    {
        // Arrange
        var request = new CreateUserRequest("New User", "new@example.com", "Password123!");

        // Act
        var response = await _fixture.Client.PostAsJsonAsync("/api/users", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Created);

        var user = await response.Content.ReadFromJsonAsync<UserDto>();
        user!.Name.Should().Be("New User");
    }
}
```

## 執行測試

```bash
# 執行所有測試
dotnet test

# 執行特定專案
dotnet test tests/UnitTests

# 顯示詳細輸出
dotnet test --logger "console;verbosity=detailed"

# 產生覆蓋率報告
dotnet test --collect:"XPlat Code Coverage"
```

## 檢查清單

- [ ] 每個測試只測一個行為
- [ ] 使用 Factory 建立測試資料
- [ ] 測試命名描述行為
- [ ] Arrange-Act-Assert 結構清晰
- [ ] Integration Test 每次重置資料庫
- [ ] 使用 FluentAssertions

## 相關技能

- [designing-clean-architecture](../designing-clean-architecture/SKILL.md) - 各層測試策略
- [building-aspnet-apis](../building-aspnet-apis/SKILL.md) - Controller 測試
- [using-efcore-patterns](../using-efcore-patterns/SKILL.md) - Repository 測試
