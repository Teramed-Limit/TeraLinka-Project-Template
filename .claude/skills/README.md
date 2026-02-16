# Skills 技能庫

本目錄包含 Claude Code 的領域技能文件，用於提供特定技術領域的最佳實踐和程式碼模式。

## 相關 Agents

| Agent | 說明 |
| ----- | ---- |
| [front-developer](../agents/front-developer.md) | 整合 8 個前端技能的 Senior React 開發者 Agent |
| [code-reviewer](../agents/code-reviewer.md) | 程式碼審查 Agent |

## 技能列表

### Frontend (React)

| 技能 | 說明 |
| --- | --- |
| [building-react-components](./building-react-components/SKILL.md) | React 18+ 元件模式、Hooks、狀態管理、進階組合模式 |
| [react-best-practices](./react-best-practices/SKILL.md) | React 效能優化最佳實踐（Vercel Engineering） |
| [tanstack-query](./tanstack-query/SKILL.md) | TanStack Query (React Query) 資料取得模式 |
| [tanstack-table](./tanstack-table/SKILL.md) | TanStack Table 資料表格模式 |
| [shadcn-ui](./shadcn-ui/SKILL.md) | Shadcn UI 元件與 Tailwind CSS 使用 |
| [i18n-patterns](./i18n-patterns/SKILL.md) | react-i18next 多語系實作 |
| [testing-frontend](./testing-frontend/SKILL.md) | Vitest + React Testing Library 測試模式 |
| [web-design-guidelines](./web-design-guidelines/SKILL.md) | Web UI 設計準則審查 |

### Backend (ASP.NET Core)

| 技能 | 說明 |
| --- | --- |
| [aspnet-core](./aspnet-core/SKILL.md) | ASP.NET Core 8.0 API 開發模式 |
| [efcore-patterns](./efcore-patterns/SKILL.md) | Entity Framework Core 資料存取模式 |
| [clean-architecture](./clean-architecture/SKILL.md) | Clean Architecture 分層架構指南 |
| [testing-backend](./testing-backend/SKILL.md) | xUnit + Moq 後端測試模式 |

## 常見任務的技能組合

### 建立新功能 (Full Stack)

1. **clean-architecture** - 確定分層結構
2. **efcore-patterns** - 建立 Entity 和 Repository
3. **aspnet-core** - 建立 API 端點
4. **tanstack-query** - 前端 API 呼叫
5. **react-patterns** - 元件開發
6. **shadcn-ui** - UI 實作
7. **react-best-practices** - 效能優化檢查

### 效能優化

1. **react-best-practices** - 識別效能問題與最佳實踐
2. **building-react-components** - 元件組合模式優化
3. **web-design-guidelines** - UI 設計準則審查

### 建立表單

1. **react-patterns** - 表單元件結構 (React Hook Form + Zod)
2. **tanstack-query** - Mutation 處理
3. **shadcn-ui** - Form 元件
4. **i18n-patterns** - 表單標籤與錯誤訊息多語系

### 除錯問題

1. 先確定問題在前端還是後端
2. **testing-frontend** 或 **testing-backend** - 寫失敗的測試
3. 追蹤根本原因後修復

### 建立資料表格

1. **tanstack-table** - 表格邏輯與狀態
2. **tanstack-query** - 伺服器端資料取得
3. **shadcn-ui** - Table UI 元件
4. **i18n-patterns** - 欄位標題與空狀態文字

## 技能運作方式

技能會在 Claude 識別到相關上下文時自動觸發。每個技能提供：

- **核心模式** - 最佳實踐和範例
- **反模式** - 應避免的做法
- **檢查清單** - 完成前的確認項目
- **相關技能** - 其他相關技能

## 新增技能

1. 建立目錄: `.claude/skills/skill-name/`
2. 新增 `SKILL.md` (區分大小寫) 包含 YAML frontmatter:

   ```yaml
   ---
   name: skill-name              # 小寫、連字號、最多 64 字元
   description: 說明與觸發關鍵字  # 最多 1024 字元
   ---
   ```

3. 包含標準章節: 核心原則、程式碼範例、反模式、檢查清單
4. 更新此 README

**重要:** `description` 欄位很關鍵，Claude 會用它來判斷何時應用技能。請包含使用者可能提到的關鍵字。

## 維護

- 當模式改變時更新技能
- 移除過時資訊
- 新增發現的新模式
- 保持範例與程式碼庫同步
