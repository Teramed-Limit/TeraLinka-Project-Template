# Pre-Commit Checklist

> 提交前品質檢查清單

---

## Clean Architecture 檢查

- [ ] **依賴方向正確**: Api → Application → Core ← Infrastructure
- [ ] **Core 層無框架依賴**: 沒有 `using Microsoft.EntityFrameworkCore` 或 `using Microsoft.AspNetCore`
- [ ] **介面定義在 Core**: Repository/Service interfaces 定義在 `Core/Interfaces/`
- [ ] **實作在 Infrastructure**: Repository 實作在 `Infrastructure/Data/Repositories/`
- [ ] **DTO 在 Application**: 所有 DTO 定義在 `Application/DTOs/`

---

## Controller 檢查

- [ ] **使用 Primary Constructor**: `public class UsersController(IUserService userService) : ControllerBase`
- [ ] **標註 ApiController**: `[ApiController]`
- [ ] **標註 Route**: `[Route("api/[controller]")]`
- [ ] **標註 Produces**: `[Produces("application/json")]`
- [ ] **標註 ProducesResponseType**: 每個 Action 都有完整的回應類型標註
- [ ] **使用 CancellationToken**: 所有 async Action 都接受 `CancellationToken`
- [ ] **不直接回傳 Entity**: 使用 DTO 或 Result pattern
- [ ] **使用 Result.Match**: 處理成功/失敗分支

---

## Service 檢查

- [ ] **使用 Result Pattern**: 業務錯誤回傳 `Result<T>.Failure()`，不拋例外
- [ ] **注入 ILogger**: `ILogger<ServiceName> logger`
- [ ] **方法名稱 Async 後綴**: `GetByIdAsync`, `CreateAsync`
- [ ] **傳遞 CancellationToken**: 傳給所有 Repository 呼叫
- [ ] **日誌記錄業務事件**: 使用適當的日誌等級

---

## Repository 檢查

- [ ] **繼承基礎 Repository**: `Repository<T>(context)`
- [ ] **使用 AsNoTracking**: 唯讀查詢加上 `AsNoTracking()`
- [ ] **避免 N+1**: 使用 `Include()` 或投影
- [ ] **分頁查詢**: 先 `Count()` 再 `Skip().Take()`
- [ ] **傳遞 CancellationToken**: 所有 EF Core 呼叫都傳遞

---

## Async/Await 檢查

- [ ] **方法名稱 Async 後綴**: 所有 async 方法加 `Async`
- [ ] **CancellationToken 參數**: 作為最後一個參數，有預設值 `= default`
- [ ] **傳遞 CancellationToken**: 傳給所有下游 async 呼叫
- [ ] **使用 async 方法**: `ToListAsync()`, `FirstOrDefaultAsync()`, `AnyAsync()`
- [ ] **避免 .Result 或 .Wait()**: 不阻塞執行緒

---

## Logging 檢查

- [ ] **結構化格式**: 使用 `{PropertyName}` 而非字串內插
- [ ] **適當等級**:
  - `Debug`: 開發除錯
  - `Information`: 業務事件
  - `Warning`: 預期問題 (找不到資源)
  - `Error`: 非預期錯誤 (搭配 Exception)
- [ ] **包含 Exception**: `logger.LogError(ex, "Message {Param}", param)`
- [ ] **無敏感資料**: 不記錄密碼、Token、個資

```csharp
// ✅ 正確
logger.LogInformation("User {UserId} logged in", userId);
logger.LogError(ex, "Failed to process order {OrderId}", orderId);

// ❌ 錯誤
logger.LogInformation($"User {userId} logged in");
logger.LogDebug("Token: {Token}", accessToken);
```

---

## Validation 檢查

- [ ] **每個 Request DTO 有 Validator**: `CreateUserRequestValidator`
- [ ] **使用 WithMessage**: 提供有意義的錯誤訊息
- [ ] **非同步驗證用 MustAsync**: 資料庫查詢使用 `MustAsync`
- [ ] **透過 DI 注入**: 需要 Repository 時透過建構子注入

---

## Entity 檢查

- [ ] **繼承 BaseEntity**: `public class User : BaseEntity`
- [ ] **使用 IEntityTypeConfiguration**: `UserConfiguration : IEntityTypeConfiguration<User>`
- [ ] **設定適當長度**: `HasMaxLength(100)`
- [ ] **設定索引**: 常用查詢欄位加索引
- [ ] **設定 Soft Delete Filter**: `HasQueryFilter(u => !u.IsDeleted)`

---

## 測試檢查

- [ ] **測試檔案存在**: 新功能有對應測試
- [ ] **測試名稱描述行為**: `GetByIdAsync_WhenUserExists_ShouldReturnUser`
- [ ] **使用 Factory**: `UserFactory.Create()` 建立測試資料
- [ ] **Mock 設定正確**: Setup 對應的 Repository 方法
- [ ] **使用 FluentAssertions**: `result.Should().NotBeNull()`

---

## 最終檢查

```bash
# 建置
dotnet build

# 測試
dotnet test

# 確認無警告
dotnet build --warnaserror
```

- [ ] 建置成功
- [ ] 測試通過
- [ ] 無編譯警告
