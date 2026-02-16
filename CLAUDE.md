# React + ASP.NET Core 8.0 Monorepo

> 全端專案模板：React 前端 + ASP.NET Core 8.0 後端 API

## 技術棧

### Frontend (`/frontend`)

- **框架**: React 18+ (Vite)
- **語言**: TypeScript (Strict mode)
- **UI**: Shadcn UI + Tailwind CSS
- **圖示**: Lucide React
- **狀態管理**: Zustand (全域) + TanStack Query (伺服器狀態)
- **路由**: React Router v6
- **表單**: React Hook Form + Zod
- **多語系**: react-i18next
- **表格**: TanStack-Table
- **E2E 測試**: Playwright

### Backend (`/backend`)

- **框架**: .NET 8.0 (LTS)
- **架構**: Clean Architecture
- **ORM**: Entity Framework Core 8.0
- **資料庫**: SQL Server
- **驗證**: JWT + Role-based Authorization
- **文件**: Swagger / OpenAPI
- **測試**: xUnit + Moq + FluentAssertions
- **日誌**: Serilog (結構化日誌)
- **對映**: Mapster (Entity ↔ DTO 轉換)

---

## 關鍵目錄

### Frontend

- `frontend/src/components/` - React 元件
- `frontend/src/components/ui/` - Shadcn UI 元件
- `frontend/src/hooks/` - 自訂 Hooks
- `frontend/src/api/` - API Client 與端點
- `frontend/src/pages/` - 頁面元件
- `frontend/src/stores/` - Zustand Stores
- `frontend/src/locales/` - i18n 翻譯檔
- `frontend/src/utils/` - 工具函數
- `frontend/src/types/` - TypeScript 型別
- `frontend/e2e/` - E2E 測試 (Playwright)

### Backend (Clean Architecture)

- `backend/src/Core/` - 領域層 (Entity, Interface, ValueObject)
- `backend/src/Application/` - 應用層 (DTO, Service, Validator)
- `backend/src/Infrastructure/` - 基礎設施層 (Repository, DbContext)
- `backend/src/Api/` - API 層 (Controller, Middleware, Filter)
- `backend/tests/` - 測試專案

---

## 程式碼風格

### TypeScript (Frontend)

- 啟用嚴格模式 (`strict: true`)
- 使用 `interface` 定義物件型別（除非需要 union/intersection）
- 禁止 `any`，使用 `unknown` 替代
- 使用 early return，避免巢狀條件
- 元件使用 function declaration，非 arrow function

### C# (Backend)

- 使用 File-scoped namespace
- 使用 Primary Constructor (C# 12)
- 使用 `readonly` 標記不可變欄位
- 非同步方法一律加 `Async` 後綴
- 使用 `Result<T>` pattern 處理業務錯誤
- 使用 `ILogger<T>` 注入日誌（Serilog 實作）
- 使用 `entity.Adapt<TDto>()` 進行物件對映（Mapster）

---

## Git 規範

### Branch 命名

```
{initials}/{type}/{description}
例如: rh/feat/user-login
```

### Commit 格式 (Conventional Commits)

```
<type>(<scope>): <description>

feat(frontend): 新增登入頁面
fix(backend): 修正 JWT 過期判斷
docs: 更新 API 文件
```

**Type**: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

---

## 關鍵規則

### 錯誤處理

- **絕對禁止**靜默吞掉錯誤
- 前端: 使用 toast 顯示錯誤訊息
- 後端: 統一使用 ProblemDetails 回傳錯誤
- 所有 Mutation 必須有 `onError` 處理

### UI 狀態 (Frontend)

必須處理四種狀態，順序如下：

```tsx
if (error) return <ErrorState error={error} onRetry={refetch} />;
if (isLoading && !data) return <LoadingState />;
if (!data?.items.length) return <EmptyState />;
return <ItemList items={data.items} />;
```

**重點**:

- Loading 只在「沒有資料時」顯示
- 每個列表都要有 Empty State
- 錯誤狀態要提供重試按鈕

### Mutation UI (Frontend)

```tsx
<Button
  onClick={handleSubmit}
  disabled={!isValid || isPending}
  loading={isPending}
>
  儲存
</Button>
```

**重點**:

- 非同步操作時停用按鈕
- 顯示 loading 狀態
- 必須有 onError 並顯示 toast

### Clean Architecture (Backend)

```
依賴方向: Api → Application → Core ← Infrastructure
```

- Core 層**不依賴**任何其他層
- Application 只依賴 Core
- Infrastructure 實作 Core 的介面
- Api 層組裝所有依賴

---

## 常用指令

### Frontend

```bash
cd frontend
yarn run dev                  # 啟動開發伺服器
yarn run build                # 建置生產版本
yarn run test                 # 執行單元測試
yarn run lint                 # ESLint 檢查
yarn run typecheck            # TypeScript 型別檢查
npx playwright test           # 執行 E2E 測試
npx playwright test --headed  # 執行 E2E 測試（顯示瀏覽器）
npx playwright show-report    # 檢視測試報告
```

### Backend

```bash
cd backend
dotnet run --project src/Api           # 啟動 API
dotnet build                           # 建置
dotnet test                            # 執行測試
dotnet ef migrations add <Name>        # 新增 Migration
dotnet ef database update              # 套用 Migration
```

### Git

```bash
git checkout -b rh/feat/feature-name   # 建立分支
gh pr create                           # 建立 PR
```

---

## Skill 觸發對照

| 任務類型       | 觸發 Skill                     |
| -------------- | ------------------------------ |
| React 元件開發 | `building-react-components`    |
| React 效能優化 | `react-best-practices`         |
| API 資料取得   | `tanstack-query`               |
| UI 元件使用    | `shadcn-ui`                    |
| UI 設計審查    | `web-design-guidelines`        |
| 表格           | `tanstack-table`               |
| 多語系         | `i18n-patterns`                |
| 前端單元測試   | `testing-frontend`             |
| **E2E 測試**   | **使用 `/e2e` command**        |
| API 端點開發   | `building-aspnet-apis`         |
| 資料庫操作     | `using-efcore-patterns`        |
| 架構問題       | `designing-clean-architecture` |
| 後端測試       | `testing-backend-code`         |
| 輸入驗證       | `fluentvalidation-patterns`    |
| 日誌記錄       | `serilog-patterns`             |
| **TDD 開發**   | **`tdd-workflow`**             |
| **安全審查**   | **`security-review`**          |
| **品質驗證**   | **`verification-loop`**        |
| **上下文管理** | **`strategic-compact`**        |

---

## Agent 說明

| Agent                   | 用途                                                  | 模型 |
| ----------------------- | ----------------------------------------------------- | ---- |
| `front-developer`       | 前端開發：自動處理元件、資料取得、i18n、測試         | sonnet |
| `backend-developer`     | 後端開發：自動處理 API、資料存取、驗證、日誌、測試   | sonnet |
| `code-reviewer`         | 程式碼審查：檢查品質、安全性、最佳實踐               | sonnet |
| **`planner`**           | **計畫制定：複雜功能的分階段實作計畫（唯讀）**       | **opus** |
| **`architect`**         | **架構設計：系統設計決策與技術選型（唯讀）**         | **opus** |
| **`tdd-guide`**         | **TDD 工作流：測試先行開發，確保 80%+ 覆蓋率**       | **sonnet** |
| **`security-reviewer`** | **安全審查：OWASP Top 10 漏洞檢測**                  | **sonnet** |
| **`build-error-resolver`** | **建置修復：快速修復 TypeScript 與 C# 建置錯誤**  | **sonnet** |
| **`e2e-runner`**        | **E2E 測試：Playwright 瀏覽器自動化測試**            | **sonnet** |

Agent 會根據任務自動載入相關 Skills，無需手動指定。

### 新增 Commands

#### 開發工作流

| Command | 用途 |
|---------|------|
| `/plan` | 制定實作計畫（呼叫 planner agent） |
| `/tdd` | TDD 工作流（測試優先開發） |
| **`/orchestrate`** | **多 Agent 自動化工作流（feature/bugfix/refactor/security）** |
| `/verify` | 全面品質驗證（build + types + lint + tests + security） |
| `/build-fix` | 修復建置錯誤 |
| `/security` | 安全審查（呼叫 security-reviewer agent） |
| **`/e2e`** | **E2E 測試生成與執行（呼叫 e2e-runner agent）** |
| `/test-coverage` | 測試覆蓋率分析 |
| `/refactor-clean` | 安全移除死程式碼 |

#### 知識管理

| Command | 用途 |
|---------|------|
| **`/skill-create`** | **從 git history 自動提取團隊慣例並生成 SKILL** |
| `/learn` | 從當前 session 手動提取可重用模式 |

#### Session 管理

| Command | 用途 |
|---------|------|
| `/sessions` | Session 管理（list/load/alias/info） |
| `/checkpoint` | 工作進度檢查點 |

#### 文件自動化

| Command | 用途 |
|---------|------|
| `/update-docs` | 同步 package.json/.csproj 到 README |
| `/update-codemaps` | 生成架構文件（token-lean） |
| `/checkpoint` | 建立/驗證工作檢查點 |

---

## 專案特定事項

<!-- 在此新增專案特定的設定、API 端點、環境變數等 -->
