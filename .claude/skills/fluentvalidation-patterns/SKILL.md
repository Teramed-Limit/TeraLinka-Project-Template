---
name: fluentvalidation-patterns
description: FluentValidation patterns for ASP.NET Core input validation. Use when creating validators, implementing custom validation rules, or handling validation errors.
---

# FluentValidation Patterns

> ASP.NET Core 輸入驗證最佳實踐

## Quick Reference

| 任務              | 參考                          |
| ----------------- | ----------------------------- |
| 基本 Validator    | [本文件](#基本-validator)     |
| 自訂規則          | [本文件](#自訂驗證規則)       |
| 條件驗證          | [本文件](#條件驗證)           |
| 集合驗證          | [本文件](#集合驗證)           |
| 錯誤訊息 i18n     | [本文件](#錯誤訊息國際化)     |
| 與 ASP.NET 整合   | [本文件](#aspnet-core-整合)   |

---

## 核心原則

1. **單一職責** - 每個 Validator 只驗證一個 DTO
2. **可讀性** - 驗證規則要清楚表達意圖
3. **可測試** - Validator 應可單獨測試
4. **錯誤訊息** - 提供有意義的錯誤訊息

---

## 專案設定

### 安裝套件

```bash
dotnet add package FluentValidation
dotnet add package FluentValidation.AspNetCore
```

### DI 註冊

```csharp
// Application/DependencyInjection.cs
public static IServiceCollection AddApplication(this IServiceCollection services)
{
    services.AddValidatorsFromAssemblyContaining<CreateUserRequestValidator>();
    return services;
}

// Program.cs
builder.Services.AddFluentValidationAutoValidation();
```

---

## 基本 Validator

### 標準模板

```csharp
// Application/Validators/CreateUserRequestValidator.cs
namespace Application.Validators;

public class CreateUserRequestValidator : AbstractValidator<CreateUserRequest>
{
    public CreateUserRequestValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Name is required")
            .MaximumLength(100).WithMessage("Name must not exceed 100 characters");

        RuleFor(x => x.Email)
            .NotEmpty().WithMessage("Email is required")
            .EmailAddress().WithMessage("Invalid email format")
            .MaximumLength(255).WithMessage("Email must not exceed 255 characters");

        RuleFor(x => x.Password)
            .NotEmpty().WithMessage("Password is required")
            .MinimumLength(8).WithMessage("Password must be at least 8 characters")
            .Matches("[A-Z]").WithMessage("Password must contain at least one uppercase letter")
            .Matches("[a-z]").WithMessage("Password must contain at least one lowercase letter")
            .Matches("[0-9]").WithMessage("Password must contain at least one number");
    }
}
```

### 常用內建規則

```csharp
// 必填
RuleFor(x => x.Field).NotEmpty();
RuleFor(x => x.Field).NotNull();

// 長度
RuleFor(x => x.Field).Length(min, max);
RuleFor(x => x.Field).MinimumLength(min);
RuleFor(x => x.Field).MaximumLength(max);

// 格式
RuleFor(x => x.Email).EmailAddress();
RuleFor(x => x.Field).Matches(@"regex-pattern");

// 數值範圍
RuleFor(x => x.Age).InclusiveBetween(0, 120);
RuleFor(x => x.Price).GreaterThan(0);
RuleFor(x => x.Quantity).LessThanOrEqualTo(100);

// 比較
RuleFor(x => x.ConfirmPassword).Equal(x => x.Password);
RuleFor(x => x.EndDate).GreaterThan(x => x.StartDate);

// 列舉
RuleFor(x => x.Status).IsInEnum();
```

---

## 自訂驗證規則

### Must 方法

```csharp
RuleFor(x => x.BirthDate)
    .Must(BeAValidAge).WithMessage("Age must be between 0 and 120");

private static bool BeAValidAge(DateTime birthDate)
{
    var age = DateTime.Today.Year - birthDate.Year;
    return age >= 0 && age <= 120;
}
```

### MustAsync (非同步驗證)

```csharp
public class CreateUserRequestValidator : AbstractValidator<CreateUserRequest>
{
    private readonly IUserRepository _userRepository;

    public CreateUserRequestValidator(IUserRepository userRepository)
    {
        _userRepository = userRepository;

        RuleFor(x => x.Email)
            .MustAsync(BeUniqueEmail).WithMessage("Email already exists");
    }

    private async Task<bool> BeUniqueEmail(string email, CancellationToken cancellationToken)
    {
        return !await _userRepository.ExistsAsync(email, cancellationToken);
    }
}
```

### 自訂 Validator Extension

```csharp
// Application/Validators/Extensions/ValidatorExtensions.cs
public static class ValidatorExtensions
{
    public static IRuleBuilderOptions<T, string> ValidPhoneNumber<T>(
        this IRuleBuilder<T, string> ruleBuilder)
    {
        return ruleBuilder
            .Matches(@"^(\+886|0)[0-9]{9}$")
            .WithMessage("Invalid phone number format");
    }

    public static IRuleBuilderOptions<T, string> ValidTaiwanId<T>(
        this IRuleBuilder<T, string> ruleBuilder)
    {
        return ruleBuilder
            .Must(BeValidTaiwanId)
            .WithMessage("Invalid Taiwan ID format");
    }

    private static bool BeValidTaiwanId(string id)
    {
        // 實作台灣身分證驗證邏輯
        if (string.IsNullOrEmpty(id) || id.Length != 10)
            return false;
        // ... 驗證邏輯
        return true;
    }
}

// 使用
RuleFor(x => x.Phone).ValidPhoneNumber();
RuleFor(x => x.IdNumber).ValidTaiwanId();
```

---

## 條件驗證

### When / Unless

```csharp
// 條件滿足時才驗證
RuleFor(x => x.CompanyName)
    .NotEmpty()
    .When(x => x.IsBusinessAccount);

// 條件不滿足時才驗證
RuleFor(x => x.ParentName)
    .NotEmpty()
    .Unless(x => x.Age >= 18);

// 套用到多個規則
When(x => x.IsBusinessAccount, () =>
{
    RuleFor(x => x.CompanyName).NotEmpty();
    RuleFor(x => x.TaxId).NotEmpty();
    RuleFor(x => x.CompanyAddress).NotEmpty();
});
```

### Otherwise

```csharp
When(x => x.IsBusinessAccount, () =>
{
    RuleFor(x => x.CompanyName).NotEmpty();
})
.Otherwise(() =>
{
    RuleFor(x => x.FirstName).NotEmpty();
    RuleFor(x => x.LastName).NotEmpty();
});
```

---

## 集合驗證

### RuleForEach

```csharp
public class CreateOrderRequestValidator : AbstractValidator<CreateOrderRequest>
{
    public CreateOrderRequestValidator()
    {
        RuleFor(x => x.Items)
            .NotEmpty().WithMessage("Order must have at least one item");

        RuleForEach(x => x.Items).ChildRules(item =>
        {
            item.RuleFor(x => x.ProductId).NotEmpty();
            item.RuleFor(x => x.Quantity).GreaterThan(0);
            item.RuleFor(x => x.UnitPrice).GreaterThan(0);
        });
    }
}
```

### SetValidator (巢狀物件)

```csharp
public class AddressValidator : AbstractValidator<Address>
{
    public AddressValidator()
    {
        RuleFor(x => x.Street).NotEmpty();
        RuleFor(x => x.City).NotEmpty();
        RuleFor(x => x.PostalCode).NotEmpty().Matches(@"^\d{3,5}$");
    }
}

public class CreateUserRequestValidator : AbstractValidator<CreateUserRequest>
{
    public CreateUserRequestValidator()
    {
        RuleFor(x => x.Address).SetValidator(new AddressValidator());
    }
}
```

---

## 錯誤訊息國際化

### 使用資源檔

```csharp
// 建立資源檔: ValidationMessages.resx, ValidationMessages.zh-TW.resx

public class CreateUserRequestValidator : AbstractValidator<CreateUserRequest>
{
    public CreateUserRequestValidator(IStringLocalizer<ValidationMessages> localizer)
    {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage(localizer["NameRequired"])
            .MaximumLength(100).WithMessage(localizer["NameTooLong"]);
    }
}
```

### 使用佔位符

```csharp
RuleFor(x => x.Name)
    .MaximumLength(100)
    .WithMessage("{PropertyName} must not exceed {MaxLength} characters");

// 輸出: "Name must not exceed 100 characters"

// 自訂屬性名稱
RuleFor(x => x.Name)
    .NotEmpty()
    .WithName("User Name");
```

---

## ASP.NET Core 整合

### 自動驗證 (推薦)

```csharp
// Program.cs
builder.Services.AddFluentValidationAutoValidation();
```

驗證失敗自動回傳 400 Bad Request，搭配 ProblemDetails 格式。

### 手動驗證

```csharp
public class UsersController(IValidator<CreateUserRequest> validator) : ControllerBase
{
    [HttpPost]
    public async Task<IActionResult> CreateAsync(
        [FromBody] CreateUserRequest request,
        CancellationToken cancellationToken)
    {
        var validationResult = await validator.ValidateAsync(request, cancellationToken);

        if (!validationResult.IsValid)
        {
            return BadRequest(new ValidationProblemDetails(
                validationResult.ToDictionary()));
        }

        // 繼續處理...
    }
}
```

### 自訂驗證失敗回應

```csharp
// Program.cs
builder.Services.AddFluentValidationAutoValidation(config =>
{
    config.DisableDataAnnotationsValidation = true;
});

builder.Services.Configure<ApiBehaviorOptions>(options =>
{
    options.InvalidModelStateResponseFactory = context =>
    {
        var problemDetails = new ValidationProblemDetails(context.ModelState)
        {
            Type = "https://tools.ietf.org/html/rfc7231#section-6.5.1",
            Title = "Validation Error",
            Status = StatusCodes.Status400BadRequest,
            Instance = context.HttpContext.Request.Path
        };

        return new BadRequestObjectResult(problemDetails);
    };
});
```

---

## 反模式

```csharp
// ❌ 在 Controller 寫驗證邏輯
if (string.IsNullOrEmpty(request.Name))
    return BadRequest("Name is required");

// ✅ 使用 FluentValidation
RuleFor(x => x.Name).NotEmpty();

// ❌ 硬編碼錯誤訊息
.WithMessage("名稱是必填的");

// ✅ 使用資源檔或佔位符
.WithMessage(localizer["NameRequired"]);
.WithMessage("{PropertyName} is required");

// ❌ 在 Validator 中做資料庫查詢邏輯
RuleFor(x => x.Email).Must(email =>
    _dbContext.Users.Any(u => u.Email == email));

// ✅ 透過 Repository 介面注入
RuleFor(x => x.Email)
    .MustAsync(BeUniqueEmail);

// ❌ 一個 Validator 驗證多個 DTO
// ✅ 每個 DTO 有對應的 Validator
```

---

## 檢查清單

- [ ] 每個 Request DTO 都有對應的 Validator
- [ ] 使用 WithMessage 提供有意義的錯誤訊息
- [ ] 非同步驗證使用 MustAsync
- [ ] 資料庫查詢透過 Repository 注入
- [ ] 複雜物件使用 SetValidator
- [ ] 集合使用 RuleForEach
- [ ] 條件驗證使用 When/Unless

---

## 相關技能

- [building-aspnet-apis](../building-aspnet-apis/SKILL.md) - Controller 整合驗證
- [designing-clean-architecture](../designing-clean-architecture/SKILL.md) - Validator 放置位置 (Application 層)
- [testing-backend-code](../testing-backend-code/SKILL.md) - Validator 單元測試
