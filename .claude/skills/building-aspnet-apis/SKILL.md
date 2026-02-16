---
name: building-aspnet-apis
description: ASP.NET Core 8.0 API development patterns including controllers, minimal APIs, middleware, error handling, JWT authentication. Use when building API endpoints, configuring middleware, or handling authentication.
---

# Building ASP.NET Core 8.0 APIs

> API 開發模式與最佳實踐

## Quick Reference

| 任務            | 參考                           |
| --------------- | ------------------------------ |
| Controller 模式 | [本文件](#controller-patterns) |
| Logging         | [本文件](#logging-serilog)     |
| Mapping         | [本文件](#mapping-mapster)     |
| DTOs 與錯誤處理 | [reference.md](reference.md)   |
| 完整程式碼範例  | [examples.md](examples.md)     |

---

## 核心原則

1. **RESTful 設計** - 資源導向、HTTP 動詞語意化
2. **統一錯誤處理** - ProblemDetails 標準格式
3. **DTO 分離** - 不直接暴露 Entity
4. **Async/Await** - 所有 I/O 操作非同步

---

## 專案結構

```
backend/src/Api/
├── Controllers/
│   ├── UsersController.cs
│   └── AuthController.cs
├── Middleware/
│   └── ExceptionMiddleware.cs
├── Filters/
│   └── ValidationFilter.cs
├── Extensions/
│   ├── ServiceCollectionExtensions.cs
│   └── ApplicationBuilderExtensions.cs
├── appsettings.json
├── appsettings.Development.json
└── Program.cs
```

---

## Program.cs Configuration

```csharp
var builder = WebApplication.CreateBuilder(args);

// Services
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

// Application Services (Clean Architecture)
builder.Services.AddApplication();
builder.Services.AddInfrastructure(builder.Configuration);

// CORS
builder.Services.AddCors(options =>
{
    options.AddDefaultPolicy(policy =>
    {
        policy.WithOrigins(builder.Configuration.GetSection("Cors:Origins").Get<string[]>()!)
              .AllowAnyHeader()
              .AllowAnyMethod()
              .AllowCredentials();
    });
});

// Authentication
builder.Services.AddAuthentication()
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidAudience = builder.Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]!))
        };
    });

var app = builder.Build();

// Middleware Pipeline
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseExceptionHandler("/error");
app.UseHttpsRedirection();
app.UseCors();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

---

## Controller Patterns

### 標準 CRUD Controller

```csharp
namespace Api.Controllers;

[ApiController]
[Route("api/[controller]")]
[Produces("application/json")]
public class UsersController(IUserService userService) : ControllerBase
{
    // GET /api/users/{id}
    [HttpGet("{id:guid}")]
    [ProducesResponseType<UserDto>(StatusCodes.Status200OK)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> GetByIdAsync(
        Guid id,
        CancellationToken cancellationToken = default)
    {
        var result = await userService.GetByIdAsync(id, cancellationToken);

        return result.Match<IActionResult>(
            user => Ok(user),
            error => NotFound(CreateProblemDetails(error))
        );
    }

    // POST /api/users
    [HttpPost]
    [ProducesResponseType<UserDto>(StatusCodes.Status201Created)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status400BadRequest)]
    public async Task<IActionResult> CreateAsync(
        [FromBody] CreateUserRequest request,
        CancellationToken cancellationToken = default)
    {
        var result = await userService.CreateAsync(request, cancellationToken);

        return result.Match<IActionResult>(
            user => CreatedAtAction(nameof(GetByIdAsync), new { id = user.Id }, user),
            error => BadRequest(CreateProblemDetails(error))
        );
    }

    private static ProblemDetails CreateProblemDetails(Error error) => new()
    {
        Title = error.Code,
        Detail = error.Message,
        Status = error.Type switch
        {
            ErrorType.NotFound => StatusCodes.Status404NotFound,
            ErrorType.Validation => StatusCodes.Status400BadRequest,
            ErrorType.Conflict => StatusCodes.Status409Conflict,
            _ => StatusCodes.Status500InternalServerError
        }
    };
}
```

> 完整 CRUD 範例請見 [examples.md](examples.md)

---

## Anti-patterns

```csharp
// ❌ 直接回傳 Entity
return Ok(await dbContext.Users.FindAsync(id));

// ✅ 使用 DTO
return Ok(await userService.GetByIdAsync(id));

// ❌ 在 Controller 中寫業務邏輯
dbContext.Users.Add(user);
await dbContext.SaveChangesAsync();

// ✅ 委派給 Service
var result = await userService.CreateAsync(request);

// ❌ 同步 I/O
var users = dbContext.Users.ToList();

// ✅ 非同步
var users = await dbContext.Users.ToListAsync(cancellationToken);
```

---

## Logging (Serilog)

### Serilog 基本用法

```csharp
public class UsersController(
    IUserService userService,
    ILogger<UsersController> logger) : ControllerBase
{
    [HttpGet("{id:guid}")]
    public async Task<IActionResult> GetByIdAsync(Guid id, CancellationToken ct)
    {
        logger.LogInformation("取得使用者 {UserId}", id);

        var result = await userService.GetByIdAsync(id, ct);

        return result.Match<IActionResult>(
            user => Ok(user),
            error =>
            {
                logger.LogWarning("使用者 {UserId} 不存在", id);
                return NotFound(CreateProblemDetails(error));
            }
        );
    }
}
```

### Serilog 規則

- 使用 `ILogger<T>` 注入，T 為當前類別
- **結構化日誌**：使用 `{PropertyName}` 而非字串內插
- **敏感資料禁止記錄**：密碼、Token、個資
- 日誌等級：
  - `LogDebug` - 開發除錯
  - `LogInformation` - 業務流程追蹤
  - `LogWarning` - 預期內的錯誤（如找不到資源）
  - `LogError` - 非預期錯誤（搭配 Exception）

```csharp
// ❌ 字串內插（無法結構化搜尋）
logger.LogInformation($"User {userId} logged in");

// ✅ 結構化日誌
logger.LogInformation("User {UserId} logged in", userId);

// ❌ 記錄敏感資料
logger.LogInformation("Login with password {Password}", password);

// ✅ 只記錄必要資訊
logger.LogInformation("User {Email} login attempt", email);
```

---

## Mapping (Mapster)

### Mapster 基本用法

```csharp
using Mapster;

// Entity → DTO
var userDto = user.Adapt<UserDto>();

// DTO → Entity
var user = request.Adapt<User>();

// 集合轉換
var userDtos = users.Adapt<List<UserDto>>();
```

### Mapping 設定 (Application 層)

```csharp
// Application/Mappings/UserMappingConfig.cs
namespace Application.Mappings;

public class UserMappingConfig : IRegister
{
    public void Register(TypeAdapterConfig config)
    {
        config.NewConfig<User, UserDto>()
            .Map(dest => dest.Role, src => src.Role.ToString());

        config.NewConfig<CreateUserRequest, User>()
            .Ignore(dest => dest.Id)
            .Ignore(dest => dest.PasswordHash)
            .Ignore(dest => dest.CreatedAt);
    }
}
```

### DI 註冊

```csharp
// Application/DependencyInjection.cs
public static IServiceCollection AddApplication(this IServiceCollection services)
{
    // 掃描並註冊所有 IRegister
    TypeAdapterConfig.GlobalSettings.Scan(typeof(DependencyInjection).Assembly);

    services.AddScoped<IUserService, UserService>();
    return services;
}
```

### Mapster 規則

- Mapping 設定放在 `Application/Mappings/`
- 使用 `IRegister` 介面組織設定
- 複雜轉換使用 `AfterMapping()` 處理
- **禁止**在 Core 層使用 Mapster

```csharp
// ❌ 在 Controller 中手動對映
return Ok(new UserDto
{
    Id = user.Id,
    Name = user.Name,
    Email = user.Email
});

// ✅ 使用 Mapster
return Ok(user.Adapt<UserDto>());
```

---

## 檢查清單

- [ ] Controller 只處理 HTTP 相關邏輯
- [ ] 使用 DTO 而非直接暴露 Entity
- [ ] 所有 Action 有 ProducesResponseType 標註
- [ ] 使用 Result pattern 處理業務錯誤
- [ ] 統一使用 ProblemDetails 回傳錯誤
- [ ] 支援 CancellationToken
- [ ] 使用 FluentValidation 驗證輸入
- [ ] 使用結構化日誌，不記錄敏感資料
- [ ] 使用 Mapster 進行 Entity ↔ DTO 轉換

---

## 相關技能

- [designing-clean-architecture](../designing-clean-architecture/SKILL.md) - 分層結構與依賴規則
- [using-efcore-patterns](../using-efcore-patterns/SKILL.md) - 資料存取模式
- [testing-backend-code](../testing-backend-code/SKILL.md) - API 測試模式
