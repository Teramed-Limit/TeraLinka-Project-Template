---
name: designing-clean-architecture
description: Clean Architecture layer responsibilities and dependency rules for ASP.NET Core projects. Use when designing application structure, placing code in correct layers, or understanding dependency direction.
---

# Clean Architecture 分層架構

## 核心原則

1. **依賴規則** - 依賴只能向內指向
2. **關注點分離** - 每層有明確職責
3. **依賴反轉** - 高層定義介面，低層實作
4. **可測試性** - 業務邏輯獨立於框架

## 分層結構

```
依賴方向: Api → Application → Core ← Infrastructure

backend/src/
├── Core/                    # 領域層 (最內層，無依賴)
│   ├── Entities/
│   ├── Interfaces/
│   ├── ValueObjects/
│   └── Common/
├── Application/             # 應用層 (依賴 Core)
│   ├── DTOs/
│   ├── Services/
│   ├── Interfaces/
│   ├── Validators/
│   └── Mappings/
├── Infrastructure/          # 基礎設施層 (實作 Core 介面)
│   ├── Data/
│   │   ├── AppDbContext.cs
│   │   ├── Configurations/
│   │   └── Repositories/
│   ├── Services/
│   └── DependencyInjection.cs
└── Api/                     # 表現層 (最外層)
    ├── Controllers/
    ├── Middleware/
    ├── Filters/
    └── Program.cs
```

## Core 層 (Domain)

**職責**: 定義企業業務規則，是應用的核心

**包含**:

- Entities (實體)
- Value Objects (值物件)
- Interfaces (介面定義)
- Domain Events
- Exceptions

**規則**:

- **不依賴任何其他層**
- 不使用任何框架 (EF Core, ASP.NET 等)
- 純 C# 程式碼

### Entity

```csharp
// Core/Entities/User.cs
namespace Core.Entities;

public class User : BaseEntity
{
    public string Name { get; private set; } = string.Empty;
    public string Email { get; private set; } = string.Empty;
    public string PasswordHash { get; private set; } = string.Empty;
    public UserRole Role { get; private set; } = UserRole.User;

    private User() { }

    public static User Create(string name, string email, string passwordHash)
    {
        return new User
        {
            Id = Guid.NewGuid(),
            Name = name,
            Email = email,
            PasswordHash = passwordHash,
            Role = UserRole.User,
            CreatedAt = DateTime.UtcNow
        };
    }

    public void UpdateProfile(string name, string email)
    {
        Name = name;
        Email = email;
        UpdatedAt = DateTime.UtcNow;
    }
}
```

### Interface

```csharp
// Core/Interfaces/IUserRepository.cs
namespace Core.Interfaces;

public interface IUserRepository : IRepository<User>
{
    Task<User?> GetByEmailAsync(string email, CancellationToken cancellationToken = default);
    Task<bool> ExistsAsync(string email, CancellationToken cancellationToken = default);
}

// Core/Interfaces/IPasswordHasher.cs
public interface IPasswordHasher
{
    string Hash(string password);
    bool Verify(string password, string hash);
}
```

### Result Pattern

```csharp
// Core/Common/Result.cs
namespace Core.Common;

public class Result<T>
{
    public T? Value { get; }
    public Error? Error { get; }
    public bool IsSuccess => Error is null;

    private Result(T value) => Value = value;
    private Result(Error error) => Error = error;

    public static Result<T> Success(T value) => new(value);
    public static Result<T> Failure(Error error) => new(error);

    public TResult Match<TResult>(
        Func<T, TResult> onSuccess,
        Func<Error, TResult> onFailure) =>
        IsSuccess ? onSuccess(Value!) : onFailure(Error!);
}

public record Error(string Code, string Message, ErrorType Type = ErrorType.Failure);

public enum ErrorType { Failure, NotFound, Validation, Conflict, Unauthorized }
```

## Application 層

**職責**: 實作應用程式的使用案例

**包含**:

- DTOs (資料傳輸物件)
- Services (應用服務)
- Validators (驗證邏輯)
- Mappings (物件對應)

**規則**:

- 只依賴 Core 層
- 協調領域物件完成使用案例
- 不包含業務規則 (放 Core)
- 不包含實作細節 (放 Infrastructure)

### DTO

```csharp
// Application/DTOs/UserDto.cs
namespace Application.DTOs;

public record UserDto(
    Guid Id,
    string Name,
    string Email,
    string Role,
    DateTime CreatedAt
);

public record CreateUserRequest(string Name, string Email, string Password);
public record UpdateUserRequest(string? Name, string? Email);
```

### Service

```csharp
// Application/Services/UserService.cs
namespace Application.Services;

public class UserService(
    IUserRepository userRepository,
    IPasswordHasher passwordHasher) : IUserService
{
    public async Task<Result<UserDto>> CreateAsync(
        CreateUserRequest request,
        CancellationToken cancellationToken = default)
    {
        if (await userRepository.ExistsAsync(request.Email, cancellationToken))
            return Errors.User.EmailAlreadyExists(request.Email);

        var passwordHash = passwordHasher.Hash(request.Password);
        var user = User.Create(request.Name, request.Email, passwordHash);

        await userRepository.AddAsync(user, cancellationToken);

        return user.ToDto();
    }
}
```

### DI 註冊

```csharp
// Application/DependencyInjection.cs
namespace Application;

public static class DependencyInjection
{
    public static IServiceCollection AddApplication(this IServiceCollection services)
    {
        services.AddScoped<IUserService, UserService>();
        services.AddValidatorsFromAssemblyContaining<CreateUserRequestValidator>();
        return services;
    }
}
```

## Infrastructure 層

**職責**: 實作技術細節，如資料庫、外部服務

**包含**:

- Repository 實作
- DbContext
- 外部服務實作

**規則**:

- 實作 Core 層定義的介面
- 可使用框架和外部套件

```csharp
// Infrastructure/DependencyInjection.cs
namespace Infrastructure;

public static class DependencyInjection
{
    public static IServiceCollection AddInfrastructure(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        services.AddDbContext<AppDbContext>(options =>
            options.UseSqlServer(configuration.GetConnectionString("DefaultConnection")));

        services.AddScoped<IUserRepository, UserRepository>();
        services.AddScoped<IPasswordHasher, BCryptPasswordHasher>();

        return services;
    }
}
```

## Api 層

**職責**: 處理 HTTP 請求，組裝依賴

**規則**:

- 只處理 HTTP 相關邏輯
- 委派業務邏輯給 Application 層

---

## Cross-Cutting Concerns（橫切關注點）

跨層的基礎設施配置，不屬於任何單一層的業務邏輯。

### Serilog 配置 (Infrastructure 層)

```csharp
// Infrastructure/Logging/SerilogExtensions.cs
namespace Infrastructure.Logging;

public static class SerilogExtensions
{
    public static IHostBuilder UseSerilogLogging(this IHostBuilder hostBuilder)
    {
        return hostBuilder.UseSerilog((context, services, configuration) =>
        {
            configuration
                .ReadFrom.Configuration(context.Configuration)
                .ReadFrom.Services(services)
                .Enrich.FromLogContext()
                .Enrich.WithMachineName()
                .Enrich.WithEnvironmentName()
                .WriteTo.Console(
                    outputTemplate: "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj} {Properties:j}{NewLine}{Exception}")
                .WriteTo.File(
                    path: "logs/log-.txt",
                    rollingInterval: RollingInterval.Day,
                    retainedFileCountLimit: 30);
        });
    }
}
```

### appsettings.json 配置

```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "Microsoft.Hosting.Lifetime": "Information",
        "Microsoft.EntityFrameworkCore": "Warning"
      }
    }
  }
}
```

### Program.cs 整合

```csharp
// Api/Program.cs
using Serilog;

var builder = WebApplication.CreateBuilder(args);

// Serilog 配置 (在最前面)
builder.Host.UseSerilogLogging();

// ... 其他服務註冊

var app = builder.Build();

// 全域錯誤處理 Middleware (在最前面)
app.UseMiddleware<GlobalExceptionMiddleware>();

// Serilog Request Logging
app.UseSerilogRequestLogging(options =>
{
    options.MessageTemplate = "HTTP {RequestMethod} {RequestPath} responded {StatusCode} in {Elapsed:0.0000} ms";
});

// ... 其他 middleware

app.Run();
```

---

## 全域錯誤處理 (Api 層)

### GlobalExceptionMiddleware

```csharp
// Api/Middleware/GlobalExceptionMiddleware.cs
namespace Api.Middleware;

public class GlobalExceptionMiddleware(
    RequestDelegate next,
    ILogger<GlobalExceptionMiddleware> logger,
    IHostEnvironment environment)
{
    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await next(context);
        }
        catch (Exception ex)
        {
            await HandleExceptionAsync(context, ex);
        }
    }

    private async Task HandleExceptionAsync(HttpContext context, Exception exception)
    {
        // 結構化日誌記錄
        logger.LogError(
            exception,
            "Unhandled exception occurred. TraceId: {TraceId}, Path: {Path}",
            context.TraceIdentifier,
            context.Request.Path);

        var problemDetails = CreateProblemDetails(context, exception);

        context.Response.StatusCode = problemDetails.Status ?? 500;
        context.Response.ContentType = "application/problem+json";

        await context.Response.WriteAsJsonAsync(problemDetails);
    }

    private ProblemDetails CreateProblemDetails(HttpContext context, Exception exception)
    {
        var (statusCode, title) = exception switch
        {
            ValidationException => (StatusCodes.Status400BadRequest, "Validation Error"),
            NotFoundException => (StatusCodes.Status404NotFound, "Not Found"),
            UnauthorizedAccessException => (StatusCodes.Status401Unauthorized, "Unauthorized"),
            _ => (StatusCodes.Status500InternalServerError, "Internal Server Error")
        };

        return new ProblemDetails
        {
            Status = statusCode,
            Title = title,
            Detail = environment.IsDevelopment() ? exception.Message : "An error occurred",
            Instance = context.Request.Path,
            Extensions =
            {
                ["traceId"] = context.TraceIdentifier
            }
        };
    }
}
```

### 自訂例外類別 (Core 層)

```csharp
// Core/Exceptions/DomainException.cs
namespace Core.Exceptions;

public abstract class DomainException : Exception
{
    protected DomainException(string message) : base(message) { }
}

public class NotFoundException : DomainException
{
    public NotFoundException(string entity, object key)
        : base($"{entity} with key '{key}' was not found.") { }
}

public class ValidationException : DomainException
{
    public IReadOnlyDictionary<string, string[]> Errors { get; }

    public ValidationException(IDictionary<string, string[]> errors)
        : base("One or more validation errors occurred.")
    {
        Errors = new Dictionary<string, string[]>(errors);
    }
}

public class ConflictException : DomainException
{
    public ConflictException(string message) : base(message) { }
}
```

### 放置位置決策

```
錯誤處理相關程式碼放哪裡?

自訂例外類別 (NotFoundException, ValidationException)
  → Core/Exceptions/

例外處理 Middleware
  → Api/Middleware/

Serilog 配置擴充方法
  → Infrastructure/Logging/

appsettings.json 日誌設定
  → Api/appsettings.json
```

---

## 程式碼放置決策樹

```
這段程式碼是...

業務規則 / Entity 行為?
  → Core/Entities/

介面定義?
  → Core/Interfaces/

介面實作?
  → Infrastructure/

協調業務邏輯?
  → Application/Services/

資料傳輸物件?
  → Application/DTOs/

HTTP 請求處理?
  → Api/Controllers/
```

## 反模式

```csharp
// ❌ Core 依賴 EF Core
using Microsoft.EntityFrameworkCore;

// ❌ Controller 直接用 DbContext
public class UsersController(AppDbContext context)

// ❌ 業務邏輯在 Controller
[HttpPost]
public async Task<IActionResult> Create(CreateUserRequest request)
{
    if (await _context.Users.AnyAsync(u => u.Email == request.Email))
        return BadRequest("Email exists");
}

// ❌ Application 直接用 EF Core
public class UserService(AppDbContext context)
```

## 檢查清單

- [ ] Core 層無外部依賴
- [ ] Entity 封裝業務規則
- [ ] 介面定義在 Core 層
- [ ] 實作放在 Infrastructure 層
- [ ] Application 協調使用案例
- [ ] Controller 只處理 HTTP
- [ ] 自訂例外類別定義在 Core/Exceptions
- [ ] GlobalExceptionMiddleware 統一處理例外
- [ ] 使用 Serilog 結構化日誌
- [ ] 錯誤回應使用 ProblemDetails 格式

## 相關技能

- [building-aspnet-apis](../building-aspnet-apis/SKILL.md) - API 層實作
- [using-efcore-patterns](../using-efcore-patterns/SKILL.md) - Infrastructure 層資料存取
- [testing-backend-code](../testing-backend-code/SKILL.md) - 各層的測試策略
