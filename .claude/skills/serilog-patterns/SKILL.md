---
name: serilog-patterns
description: Serilog structured logging patterns for ASP.NET Core applications. Use when configuring logging, writing log statements, or implementing correlation IDs and request logging.
---

# Serilog Patterns

> ASP.NET Core 結構化日誌最佳實踐

## Quick Reference

| 任務              | 參考                            |
| ----------------- | ------------------------------- |
| 專案設定          | [本文件](#專案設定)             |
| 基本用法          | [本文件](#基本用法)             |
| 結構化日誌        | [本文件](#結構化日誌)           |
| Request Logging   | [本文件](#request-logging)      |
| Enrichers         | [本文件](#enrichers)            |
| Sinks 配置        | [本文件](#sinks-配置)           |

---

## 核心原則

1. **結構化日誌** - 使用 `{PropertyName}` 而非字串內插
2. **禁止敏感資料** - 密碼、Token、個資不可記錄
3. **適當等級** - 根據情境選擇正確的日誌等級
4. **Correlation** - 跨請求追蹤使用 TraceId

---

## 專案設定

### 安裝套件

```bash
dotnet add package Serilog.AspNetCore
dotnet add package Serilog.Enrichers.Environment
dotnet add package Serilog.Enrichers.Thread
dotnet add package Serilog.Settings.Configuration
```

### Program.cs 配置

```csharp
using Serilog;

var builder = WebApplication.CreateBuilder(args);

// Serilog 配置
builder.Host.UseSerilog((context, services, configuration) =>
{
    configuration
        .ReadFrom.Configuration(context.Configuration)
        .ReadFrom.Services(services)
        .Enrich.FromLogContext()
        .Enrich.WithMachineName()
        .Enrich.WithEnvironmentName()
        .Enrich.WithThreadId()
        .WriteTo.Console(
            outputTemplate: "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj} {Properties:j}{NewLine}{Exception}");
});

var app = builder.Build();

// Request Logging (在所有 middleware 最前面)
app.UseSerilogRequestLogging(options =>
{
    options.MessageTemplate = "HTTP {RequestMethod} {RequestPath} responded {StatusCode} in {Elapsed:0.0000} ms";
    options.EnrichDiagnosticContext = (diagnosticContext, httpContext) =>
    {
        diagnosticContext.Set("RequestHost", httpContext.Request.Host.Value);
        diagnosticContext.Set("UserAgent", httpContext.Request.Headers.UserAgent);
    };
});

app.Run();
```

### appsettings.json

```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "Microsoft.Hosting.Lifetime": "Information",
        "Microsoft.EntityFrameworkCore": "Warning",
        "System": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "Console"
      },
      {
        "Name": "File",
        "Args": {
          "path": "logs/log-.txt",
          "rollingInterval": "Day",
          "retainedFileCountLimit": 30
        }
      }
    ],
    "Enrich": ["FromLogContext", "WithMachineName", "WithEnvironmentName"]
  }
}
```

---

## 基本用法

### 注入 ILogger

```csharp
public class UsersController(
    IUserService userService,
    ILogger<UsersController> logger) : ControllerBase
{
    [HttpGet("{id:guid}")]
    public async Task<IActionResult> GetByIdAsync(Guid id, CancellationToken ct)
    {
        logger.LogInformation("Fetching user {UserId}", id);

        var result = await userService.GetByIdAsync(id, ct);

        return result.Match<IActionResult>(
            user => Ok(user),
            error =>
            {
                logger.LogWarning("User {UserId} not found", id);
                return NotFound();
            }
        );
    }
}
```

### 日誌等級指南

| 等級 | 使用時機 | 範例 |
|------|----------|------|
| `Verbose` | 極詳細的除錯資訊 | 迴圈迭代、方法進入/離開 |
| `Debug` | 開發階段除錯 | 變數值、執行路徑 |
| `Information` | 業務流程追蹤 | 使用者登入、訂單建立 |
| `Warning` | 預期內的問題 | 找不到資源、驗證失敗 |
| `Error` | 非預期錯誤 | 例外、操作失敗 |
| `Fatal` | 系統崩潰 | 無法啟動、關鍵服務失效 |

```csharp
// Debug - 開發除錯
logger.LogDebug("Processing item {ItemId} with options {@Options}", itemId, options);

// Information - 業務事件
logger.LogInformation("User {UserId} logged in", userId);
logger.LogInformation("Order {OrderId} created with {ItemCount} items", orderId, items.Count);

// Warning - 預期問題
logger.LogWarning("User {UserId} not found", userId);
logger.LogWarning("Rate limit exceeded for IP {IpAddress}", ip);

// Error - 非預期錯誤 (搭配 Exception)
logger.LogError(ex, "Failed to process order {OrderId}", orderId);

// Fatal - 系統崩潰
logger.LogCritical(ex, "Application startup failed");
```

---

## 結構化日誌

### 正確的結構化格式

```csharp
// ✅ 結構化日誌 - 可被索引和查詢
logger.LogInformation("User {UserId} logged in from {IpAddress}", userId, ipAddress);

// ❌ 字串內插 - 無法結構化查詢
logger.LogInformation($"User {userId} logged in from {ipAddress}");

// ✅ 物件解構 - 使用 @ 前綴
logger.LogInformation("Order created: {@Order}", order);

// ✅ 集合解構
logger.LogInformation("Processing items: {@Items}", items);
```

### 物件解構控制

```csharp
// 使用 @ 解構整個物件
logger.LogInformation("User details: {@User}", user);
// 輸出: User details: {"Id":"...", "Name":"John", "Email":"..."}

// 使用 $ 只輸出 ToString()
logger.LogInformation("User: {$User}", user);
// 輸出: User: User { Id = ..., Name = John }

// 自訂 Destructuring Policy
public class UserDestructuringPolicy : IDestructuringPolicy
{
    public bool TryDestructure(object value, ILogEventPropertyValueFactory factory,
        out LogEventPropertyValue? result)
    {
        if (value is User user)
        {
            result = factory.CreatePropertyValue(new
            {
                user.Id,
                user.Name
                // 排除敏感欄位 (Email, PasswordHash)
            }, destructureObjects: true);
            return true;
        }
        result = null;
        return false;
    }
}
```

---

## 禁止記錄敏感資料

### 敏感資料清單

- 密碼 (Password, PasswordHash)
- Token (AccessToken, RefreshToken, ApiKey)
- 個人識別資訊 (身分證號、信用卡號)
- 機密設定 (Connection String、Secret Key)

### 安全實踐

```csharp
// ❌ 禁止 - 記錄敏感資料
logger.LogInformation("Login attempt with password {Password}", password);
logger.LogDebug("Token: {Token}", accessToken);

// ✅ 正確 - 只記錄必要資訊
logger.LogInformation("Login attempt for {Email}", email);
logger.LogDebug("Token generated for user {UserId}", userId);

// ❌ 禁止 - 記錄完整物件可能包含敏感資料
logger.LogInformation("Request: {@Request}", loginRequest);

// ✅ 正確 - 只記錄安全欄位
logger.LogInformation("Login request from {Email}", loginRequest.Email);
```

### Destructuring 排除敏感欄位

```csharp
// 配置 Serilog 排除敏感欄位
builder.Host.UseSerilog((context, configuration) =>
{
    configuration
        .Destructure.ByTransforming<LoginRequest>(r => new { r.Email })
        .Destructure.ByTransforming<User>(u => new { u.Id, u.Name, u.Email });
});
```

---

## Request Logging

### 基本配置

```csharp
app.UseSerilogRequestLogging(options =>
{
    // 自訂訊息模板
    options.MessageTemplate =
        "HTTP {RequestMethod} {RequestPath} responded {StatusCode} in {Elapsed:0.0000} ms";

    // 排除健康檢查端點
    options.GetLevel = (httpContext, elapsed, ex) =>
    {
        if (httpContext.Request.Path.StartsWithSegments("/health"))
            return LogEventLevel.Verbose;

        if (ex != null || httpContext.Response.StatusCode >= 500)
            return LogEventLevel.Error;

        return LogEventLevel.Information;
    };
});
```

### 擴充診斷資訊

```csharp
options.EnrichDiagnosticContext = (diagnosticContext, httpContext) =>
{
    diagnosticContext.Set("RequestHost", httpContext.Request.Host.Value);
    diagnosticContext.Set("UserAgent", httpContext.Request.Headers.UserAgent);
    diagnosticContext.Set("ClientIp", httpContext.Connection.RemoteIpAddress);

    // 使用者資訊 (如已驗證)
    if (httpContext.User.Identity?.IsAuthenticated == true)
    {
        diagnosticContext.Set("UserId", httpContext.User.FindFirst(ClaimTypes.NameIdentifier)?.Value);
    }
};
```

---

## Enrichers

### 內建 Enrichers

```csharp
configuration
    .Enrich.FromLogContext()           // LogContext.PushProperty
    .Enrich.WithMachineName()          // 機器名稱
    .Enrich.WithEnvironmentName()      // 環境名稱
    .Enrich.WithThreadId()             // 執行緒 ID
    .Enrich.WithProcessId()            // 程序 ID
    .Enrich.WithCorrelationId();       // 關聯 ID
```

### LogContext 動態屬性

```csharp
// 在 Middleware 中設定
public class CorrelationIdMiddleware(RequestDelegate next)
{
    public async Task InvokeAsync(HttpContext context)
    {
        var correlationId = context.Request.Headers["X-Correlation-Id"].FirstOrDefault()
            ?? Guid.NewGuid().ToString();

        context.Response.Headers.Append("X-Correlation-Id", correlationId);

        using (LogContext.PushProperty("CorrelationId", correlationId))
        {
            await next(context);
        }
    }
}

// 使用
logger.LogInformation("Processing request");
// 輸出會包含 CorrelationId 屬性
```

### 自訂 Enricher

```csharp
public class TenantEnricher : ILogEventEnricher
{
    private readonly IHttpContextAccessor _httpContextAccessor;

    public TenantEnricher(IHttpContextAccessor httpContextAccessor)
    {
        _httpContextAccessor = httpContextAccessor;
    }

    public void Enrich(LogEvent logEvent, ILogEventPropertyFactory propertyFactory)
    {
        var tenantId = _httpContextAccessor.HttpContext?.Request.Headers["X-Tenant-Id"].FirstOrDefault();

        if (!string.IsNullOrEmpty(tenantId))
        {
            logEvent.AddPropertyIfAbsent(propertyFactory.CreateProperty("TenantId", tenantId));
        }
    }
}
```

---

## Sinks 配置

### 常用 Sinks

```csharp
// Console
.WriteTo.Console(outputTemplate: "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj}{NewLine}{Exception}")

// File (每日滾動)
.WriteTo.File(
    path: "logs/log-.txt",
    rollingInterval: RollingInterval.Day,
    retainedFileCountLimit: 30,
    outputTemplate: "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj}{NewLine}{Exception}")

// Seq (結構化日誌平台)
.WriteTo.Seq("http://localhost:5341")

// Application Insights
.WriteTo.ApplicationInsights(
    connectionString: configuration["ApplicationInsights:ConnectionString"],
    TelemetryConverter.Traces)
```

### 條件式 Sink

```csharp
// 只在 Production 寫入檔案
.WriteTo.Conditional(
    condition: _ => context.HostingEnvironment.IsProduction(),
    configureSink: sink => sink.File("logs/production-.txt", rollingInterval: RollingInterval.Day))

// 只記錄 Error 以上到特定 Sink
.WriteTo.Logger(lc => lc
    .Filter.ByIncludingOnly(e => e.Level >= LogEventLevel.Error)
    .WriteTo.File("logs/errors-.txt", rollingInterval: RollingInterval.Day))
```

---

## 反模式

```csharp
// ❌ 字串內插
logger.LogInformation($"User {userId} logged in");

// ✅ 結構化參數
logger.LogInformation("User {UserId} logged in", userId);

// ❌ 記錄敏感資料
logger.LogDebug("Token: {Token}", token);

// ✅ 只記錄必要資訊
logger.LogDebug("Token generated for user {UserId}", userId);

// ❌ 錯誤的等級
logger.LogError("User not found"); // 這是預期情況

// ✅ 正確的等級
logger.LogWarning("User {UserId} not found", userId);

// ❌ 忽略例外資訊
catch (Exception ex)
{
    logger.LogError("Something went wrong");
}

// ✅ 包含例外
catch (Exception ex)
{
    logger.LogError(ex, "Failed to process order {OrderId}", orderId);
}
```

---

## 檢查清單

- [ ] 使用結構化日誌 `{PropertyName}` 格式
- [ ] 不記錄敏感資料
- [ ] 選擇適當的日誌等級
- [ ] Error 日誌包含 Exception 參數
- [ ] 配置 Request Logging
- [ ] 設定 Correlation ID
- [ ] 排除健康檢查端點的日誌
- [ ] 生產環境配置適當的 Sink

---

## 相關技能

- [building-aspnet-apis](../building-aspnet-apis/SKILL.md) - Controller 日誌整合
- [designing-clean-architecture](../designing-clean-architecture/SKILL.md) - 日誌配置放置位置
- [testing-backend-code](../testing-backend-code/SKILL.md) - 測試中的日誌處理
