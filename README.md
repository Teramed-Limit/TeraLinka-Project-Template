# React + ASP.NET Core 8.0 Claude Code 專案範本

> 為 React 前端 + ASP.NET Core 8.0 後端全端開發量身打造的 Claude Code 配置範本

這套配置讓 Claude Code 成為你的**超級隊友**——它了解你的程式碼規範、自動套用最佳實踐、並在你開發時提供精準的技能建議。

---

## 核心價值

| 功能                 | 效果                                                |
| -------------------- | --------------------------------------------------- |
| **14 個專屬 Skills** | Claude 產出的程式碼直接符合專案規範                 |
| **3 個智慧 Agents**  | 前端/後端開發、程式碼審查自動化                     |
| **4 個快捷命令**     | `/component`、`/api-endpoint`、`/scaffold`、`/test` |
| **智慧技能建議**     | 根據你的提示自動推薦相關技能                        |
| **自動品質保證**     | 格式化、測試、型別檢查一步到位                      |

---

## 目錄

- [快速開始](#快速開始)
- [目錄結構](#目錄結構)
- [技術棧](#技術棧)
- [Skills 技能庫](#skills-技能庫)
- [Agents 智慧代理](#agents-智慧代理)
- [Commands 快捷命令](#commands-快捷命令)
- [Hooks 自動化](#hooks-自動化)
- [設定檔說明](#設定檔說明)
- [自訂指南](#自訂指南)
- [GitHub Actions](#github-actions)
- [最佳實踐](#最佳實踐)

---

## 快速開始

### 1. 複製配置到你的專案

```bash
# 複製整個 .claude 目錄
cp -r .claude/ your-project/.claude/

# 複製 CLAUDE.md
cp CLAUDE.md your-project/

# 複製 MCP 配置 (如需要)
cp .mcp.json your-project/
```

### 2. 依據你的專案調整

1. 修改 `CLAUDE.md` 中的專案資訊
2. 調整 `.claude/hooks/skill-rules.json` 的目錄映射
3. 更新 `.claude/settings.json` 的環境變數

### 3. 開始使用

```bash
# 進入專案目錄
cd your-project

# 啟動 Claude Code
claude
```

---

## 目錄結構

```
your-project/
├── CLAUDE.md                      # 專案記憶 (技術棧、規範、關鍵目錄)
├── .mcp.json                      # MCP Server 配置
├── .claude/
│   ├── settings.json              # Hooks、環境變數、權限
│   ├── settings.local.json        # 個人設定 (gitignored)
│   ├── settings.md                # 設定說明文件
│   │
│   ├── agents/                    # 智慧代理
│   │   ├── front-developer.md     # 前端開發 Agent
│   │   ├── backend-developer.md   # 後端開發 Agent
│   │   ├── code-reviewer.md       # 程式碼審查 Agent
│   │   └── references/            # Agent 參考文件
│   │
│   ├── commands/                  # 快捷命令 (/command-name)
│   │   ├── component.md           # 生成 React 元件
│   │   ├── api-endpoint.md        # 生成 API 端點
│   │   ├── scaffold.md            # 全棧 CRUD 生成
│   │   └── test.md                # 生成測試檔案
│   │
│   ├── hooks/                     # Hook 腳本
│   │   ├── skill-rules.json       # 技能觸發規則
│   │   ├── skill-eval.sh          # 技能評估腳本
│   │   └── skill-eval.js          # 技能匹配引擎
│   │
│   └── skills/                    # 技能庫
│       ├── README.md              # 技能導覽
│       ├── building-react-components/
│       ├── tanstack-query/
│       ├── building-aspnet-apis/
│       ├── designing-clean-architecture/
│       └── ...
│
├── frontend/                      # React 前端
│   └── src/
│       ├── components/
│       ├── hooks/
│       ├── api/
│       └── ...
│
└── backend/                       # ASP.NET Core 後端
    ├── src/
    │   ├── Core/                  # 領域層
    │   ├── Application/           # 應用層
    │   ├── Infrastructure/        # 基礎設施層
    │   └── Api/                   # API 層
    └── tests/
```

---

## 技術棧

### Frontend (`/frontend`)

| 類別     | 技術                                     |
| -------- | ---------------------------------------- |
| 框架     | React 18+ (Vite)                         |
| 語言     | TypeScript (Strict mode)                 |
| UI       | Shadcn UI + Tailwind CSS                 |
| 狀態管理 | Zustand (全域) + TanStack Query (伺服器) |
| 路由     | React Router v6                          |
| 表單     | React Hook Form + Zod                    |
| 多語系   | react-i18next                            |
| 表格     | TanStack Table                           |
| 測試     | Vitest + React Testing Library           |

### Backend (`/backend`)

| 類別 | 技術                           |
| ---- | ------------------------------ |
| 框架 | .NET 8.0 (LTS)                 |
| 架構 | Clean Architecture             |
| ORM  | Entity Framework Core 8.0      |
| 驗證 | FluentValidation               |
| 日誌 | Serilog (結構化日誌)           |
| 驗證 | JWT + Role-based Authorization |
| 文件 | Swagger / OpenAPI              |
| 測試 | xUnit + Moq + FluentAssertions |

---

## Skills 技能庫

Skills 是教導 Claude 專案特定模式的知識文件。當你的提示符合條件時，Claude 會自動載入相關技能。

### 前端 Skills (6 個)

| Skill                                                                          | 說明                               | 觸發時機            |
| ------------------------------------------------------------------------------ | ---------------------------------- | ------------------- |
| [building-react-components](.claude/skills/building-react-components/SKILL.md) | React 18+ 元件模式、Hooks、Zustand | 建立元件、自訂 Hook |
| [tanstack-query](.claude/skills/tanstack-query/SKILL.md)                       | 資料取得、快取、Mutation           | API 呼叫、資料同步  |
| [tanstack-table](.claude/skills/tanstack-table/SKILL.md)                       | 資料表格、排序、篩選、分頁         | 建立表格元件        |
| [shadcn-ui](.claude/skills/shadcn-ui/SKILL.md)                                 | UI 元件、Tailwind CSS、cn()        | 使用 UI 元件        |
| [i18n-patterns](.claude/skills/i18n-patterns/SKILL.md)                         | 多語系、翻譯管理                   | 加入翻譯文字        |
| [testing-frontend](.claude/skills/testing-frontend/SKILL.md)                   | Vitest、RTL、MSW                   | 撰寫前端測試        |

### 後端 Skills (6 個)

| Skill                                                                                | 說明                              | 觸發時機      |
| ------------------------------------------------------------------------------------ | --------------------------------- | ------------- |
| [building-aspnet-apis](.claude/skills/building-aspnet-apis/SKILL.md)                 | Controller、DTO、錯誤處理         | 建立 API 端點 |
| [using-efcore-patterns](.claude/skills/using-efcore-patterns/SKILL.md)               | Repository、Migration、查詢最佳化 | 資料庫操作    |
| [designing-clean-architecture](.claude/skills/designing-clean-architecture/SKILL.md) | 分層架構、依賴方向                | 架構設計問題  |
| [testing-backend-code](.claude/skills/testing-backend-code/SKILL.md)                 | xUnit、Moq、FluentAssertions      | 撰寫後端測試  |
| [fluentvalidation-patterns](.claude/skills/fluentvalidation-patterns/SKILL.md)       | 輸入驗證、自訂規則                | 新增驗證邏輯  |
| [serilog-patterns](.claude/skills/serilog-patterns/SKILL.md)                         | 結構化日誌、Enricher              | 配置日誌      |

### 通用 Skills (2 個)

| Skill                                                    | 說明                          |
| -------------------------------------------------------- | ----------------------------- |
| [agent-builder](.claude/skills/agent-builder/SKILL.md)   | 建立 Claude Code Agent 的框架 |
| [skills-creator](.claude/skills/skills-creator/SKILL.md) | 建立新 Skill 的指南           |

### 技能觸發機制

技能透過 `skill-rules.json` 配置，根據以下條件自動觸發：

| 觸發類型   | 分數 | 範例                                                          |
| ---------- | ---- | ------------------------------------------------------------- |
| 目錄匹配   | 5    | 編輯 `frontend/src/components/` → `building-react-components` |
| 路徑模式   | 4    | 編輯 `*.test.tsx` → `testing-frontend`                        |
| 意圖模式   | 4    | "建立一個表格" → `tanstack-table`                             |
| 關鍵字模式 | 3    | "useQuery" → `tanstack-query`                                 |
| 關鍵字     | 2    | "component" → `building-react-components`                     |

累積分數 ≥ 3 時，技能會被建議載入。

---

## Agents 智慧代理

Agents 是具有專門任務的 AI 助手，會根據情境自動載入相關 Skills。

### front-developer

**用途**: 前端開發自動化

**觸發**: 在 `frontend/src/` 目錄下作業

**能力**:

| 能力                    | 觸發條件           | 產出                     |
| ----------------------- | ------------------ | ------------------------ |
| create-component        | 建立 UI 元素       | `.tsx` + `.test.tsx`     |
| implement-data-fetching | 需要 API 資料      | Query/Mutation hooks     |
| build-data-table        | 顯示表格資料       | TanStack Table 實作      |
| add-translations        | 任何使用者可見文字 | `en.json` + `zh-TW.json` |
| write-tests             | 元件/Hook 完成     | Vitest + RTL 測試        |

**📄 檔案**: [front-developer.md](.claude/agents/front-developer.md)

---

### backend-developer

**用途**: 後端開發自動化

**觸發**: 在 `backend/src/` 目錄下作業

**能力**:

| 能力                 | 觸發條件        | 產出                              |
| -------------------- | --------------- | --------------------------------- |
| create-endpoint      | 需要新 API 端點 | Controller + Service + DTO        |
| implement-repository | 需要資料存取    | Repository + Entity Configuration |
| add-validation       | 需要輸入驗證    | FluentValidation Validator        |
| write-tests          | 功能完成        | xUnit + Moq 測試                  |
| add-migration        | Entity 變更     | Migration 指令建議                |

**📄 檔案**: [backend-developer.md](.claude/agents/backend-developer.md)

---

### code-reviewer

**用途**: 程式碼審查

**觸發**: 完成程式碼修改後

**檢查項目**:

- TypeScript 嚴格模式
- UI 狀態處理 (Error → Loading → Empty → Success)
- Clean Architecture 依賴方向
- 安全性問題
- 反模式檢測

**📄 檔案**: [code-reviewer.md](.claude/agents/code-reviewer.md)

---

## Commands 快捷命令

在 Claude Code 中使用 `/command-name` 執行快捷命令。

### /component

生成 React 元件，包含 TypeScript 型別、測試檔、i18n 翻譯。

```
/component UserProfile page
```

**參數**: `<name>` `<type: page|feature|ui|common>`

**📄 檔案**: [component.md](.claude/commands/component.md)

---

### /api-endpoint

生成 API 端點：後端 Controller Action + 前端 Query/Mutation Hook。

```
/api-endpoint GET /api/users/{id}
```

**參數**: `<method>` `<path>`

**📄 檔案**: [api-endpoint.md](.claude/commands/api-endpoint.md)

---

### /scaffold

全棧 CRUD 生成：後端完整分層 + 前端列表/表單/API 整合。

```
/scaffold Product
```

**參數**: `<entity-name>`

**📄 檔案**: [scaffold.md](.claude/commands/scaffold.md)

---

### /test

為現有程式碼生成測試檔案。

```
/test frontend/src/components/UserList.tsx
```

**參數**: `<file-path>`

**📄 檔案**: [test.md](.claude/commands/test.md)

---

## Hooks 自動化

Hooks 在特定事件發生時自動執行，確保程式碼品質。

### Hook 事件

| 事件               | 觸發時機       | 用途                       |
| ------------------ | -------------- | -------------------------- |
| `UserPromptSubmit` | 使用者提交提示 | 技能智慧建議               |
| `PreToolUse`       | 工具執行前     | 阻擋 main 分支編輯         |
| `PostToolUse`      | 工具執行後     | 自動格式化、測試、型別檢查 |

### 配置的自動化

| 自動化          | 觸發條件          | 動作                      |
| --------------- | ----------------- | ------------------------- |
| 技能建議        | 每次提示          | 分析提示，建議相關 Skills |
| 分支保護        | 編輯檔案          | 禁止在 main 分支直接編輯  |
| 前端格式化      | 編輯 JS/TS        | 執行 Prettier             |
| 後端格式化      | 編輯 C#           | 執行 dotnet format        |
| 依賴安裝        | 修改 package.json | 執行 yarn install         |
| 前端測試        | 修改測試檔        | 執行 Vitest               |
| 後端測試        | 修改測試檔        | 執行 dotnet test          |
| TypeScript 檢查 | 編輯 TS           | 執行 tsc --noEmit         |
| C# 編譯         | 編輯 C#           | 執行 dotnet build         |

**📄 設定檔**: [settings.json](.claude/settings.json) | [說明文件](.claude/settings.md)

---

## 設定檔說明

### CLAUDE.md

專案記憶檔，包含：

- 技術棧概覽
- 關鍵目錄說明
- 程式碼風格規範
- 常用指令
- Skill/Agent 觸發對照

**📄 範例**: [CLAUDE.md](CLAUDE.md)

---

### settings.json

主要設定檔，配置：

- Hooks (自動化腳本)
- 環境變數
- 權限設定

**📄 範例**: [settings.json](.claude/settings.json)

---

### skill-rules.json

技能觸發規則，定義：

- 關鍵字匹配
- 路徑模式
- 意圖模式
- 目錄映射
- 評分權重

**📄 範例**: [skill-rules.json](.claude/hooks/skill-rules.json)

---

## 自訂指南

### 新增 Skill

1. 建立目錄和檔案：

   ```bash
   mkdir -p .claude/skills/my-skill
   touch .claude/skills/my-skill/SKILL.md
   ```

2. 編寫 SKILL.md：

   ```markdown
   ---
   name: my-skill
   description: 技能說明。包含觸發關鍵字。
   ---

   # 技能標題

   ## 核心原則

   ...

   ## 程式碼範例

   ...
   ```

3. 在 `skill-rules.json` 加入觸發規則

**📄 參考**: [skills-creator](.claude/skills/skills-creator/SKILL.md)

---

### 新增 Agent

1. 建立 Agent 檔案：

   ```bash
   touch .claude/agents/my-agent.md
   ```

2. 編寫 Agent：

   ```markdown
   ---
   name: my-agent
   description: Agent 說明和觸發條件。
   model: opus
   ---

   # Agent 標題

   ## Capabilities

   ...

   ## Constraints

   ...

   ## Related Skills

   ...
   ```

**📄 參考**: [agent-builder](.claude/skills/agent-builder/SKILL.md)

---

### 新增 Command

1. 建立 Command 檔案：

   ```bash
   touch .claude/commands/my-command.md
   ```

2. 編寫 Command：

   ```markdown
   ---
   description: 命令說明
   ---

   # 任務說明

   你的任務是: $ARGUMENTS

   ## 步驟

   1. ...
   2. ...
   ```

---

### 修改 Hook

編輯 `.claude/settings.json`，在對應事件下新增或修改 hook：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "your-command",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

**📄 參考**: [settings.md](.claude/settings.md)

---

## GitHub Actions

### PR 自動審查

每個 PR 自動執行程式碼審查。

**📄 範例**: [pr-claude-code-review.yml](.github/workflows/pr-claude-code-review.yml)

### 排程品質檢查

- **週間品質掃描**: 隨機目錄審查，自動修復問題
- **雙週依賴審計**: 安全的依賴更新

**📄 範例**:

- [scheduled-claude-code-quality.yml](.github/workflows/scheduled-claude-code-quality.yml)
- [scheduled-claude-code-dependency-audit.yml](.github/workflows/scheduled-claude-code-dependency-audit.yml)

### 設定步驟

1. 在 Repository Settings 加入 Secret：

   - `ANTHROPIC_API_KEY`: 你的 Anthropic API Key

2. 啟用 GitHub Actions

---

## 最佳實踐

### 1. 從 CLAUDE.md 開始

確保 `CLAUDE.md` 包含：

- 專案技術棧
- 關鍵目錄結構
- 程式碼規範
- 常用指令

### 2. 漸進式增加 Skills

- 從最常用的模式開始
- 遇到問題時再新增 Skill
- 保持每個 Skill 專注單一領域

### 3. 善用 Hooks 自動化

讓 Hooks 處理重複性工作：

- 程式碼格式化
- 測試執行
- 型別檢查
- 分支保護

### 4. 使用 Commands 加速開發

- `/component` 生成元件
- `/api-endpoint` 生成 API
- `/scaffold` 全棧生成
- `/test` 生成測試

### 5. 版本控制配置

**應提交**:

- `.claude/` 目錄 (除了 local 檔案)
- `CLAUDE.md`
- `.mcp.json`

**不應提交** (加入 `.gitignore`):

- `.claude/settings.local.json`
- `.claude/CLAUDE.local.md`
- 個人憑證

---

## 授權

MIT - 歡迎使用此範本作為你專案的起點。
