# Claude Code 使用決策指南

> 什麼情境該用什麼？完整的 Commands、Agents 和 Workflows 選擇指南

**最後更新**: 2026-02-16

---

## 📋 目錄

1. [快速決策樹](#快速決策樹)
2. [按開發階段選擇](#按開發階段選擇)
3. [按任務類型選擇](#按任務類型選擇)
4. [按複雜度選擇](#按複雜度選擇)
5. [Commands 完整對照](#commands-完整對照)
6. [Agents 完整對照](#agents-完整對照)
7. [實戰範例](#實戰範例)
8. [常見問題](#常見問題)

---

## 快速決策樹

```
你的任務是？
│
├─ 新功能開發
│  ├─ 簡單（1-2 檔案）→ 直接寫 code
│  ├─ 中等（3-5 檔案）→ /plan → /tdd → /verify
│  └─ 複雜（5+ 檔案）→ /orchestrate feature
│
├─ Bug 修復
│  ├─ 已知原因 → 直接修 → /verify
│  ├─ 需要調查 → /plan → /tdd → /verify
│  └─ 複雜 Bug → /orchestrate bugfix
│
├─ 重構
│  ├─ 小範圍 → 直接重構 → 確保測試通過
│  ├─ 架構調整 → architect agent → /plan → /tdd
│  └─ 大規模重構 → /orchestrate refactor
│
├─ 安全審查
│  ├─ 特定檔案 → /security
│  ├─ 整個模組 → security-reviewer agent
│  └─ 全面審查 → /orchestrate security
│
├─ 建置失敗
│  └─ /build-fix （自動修復 TypeScript/C# 錯誤）
│
├─ 測試
│  ├─ 單元測試 → /tdd
│  ├─ E2E 測試 → /e2e
│  └─ 覆蓋率分析 → /test-coverage
│
└─ 知識管理
   ├─ 提取當前 session 模式 → /learn
   ├─ 從 git history 學習 → /skill-create
   └─ 更新文件 → /update-docs, /update-codemaps
```

---

## 按開發階段選擇

### 1. 計畫階段（Planning）

| 情境 | 使用工具 | 何時用 |
|------|---------|--------|
| 快速功能 | 直接開始寫 | 1-2 檔案，需求清楚 |
| 中等功能 | `/plan` | 3-5 檔案，需要規劃步驟 |
| 複雜功能 | `planner` agent | 涉及多個模組、需深度分析 |
| 架構決策 | `architect` agent | 技術選型、模式選擇、架構設計 |
| 自動規劃 + 實作 | `/orchestrate feature` | 複雜功能，希望全自動化 |

**決策要點**:
- **檔案數 ≤2** → 直接開始
- **檔案數 3-5** → `/plan`
- **檔案數 >5 或涉及架構** → `planner` agent 或 `/orchestrate`

### 2. 實作階段（Implementation）

| 情境 | 使用工具 | 何時用 |
|------|---------|--------|
| 一般開發 | 直接寫 code | 簡單實作、無需 TDD |
| 測試驅動開發 | `/tdd` | 需要嚴格 TDD、80%+ 覆蓋率 |
| 前端元件 | `/component` | React 元件 + 測試 + i18n |
| API 端點 | `/api-endpoint` | 後端 Controller + 前端 Hook |
| 全端 CRUD | `/scaffold` | Entity 的完整 CRUD（前 + 後端） |
| 自動實作 | `tdd-guide` agent | 配合 `/orchestrate` 使用 |

**決策要點**:
- **新功能** → 優先使用 `/tdd`（強制測試）
- **快速原型** → 直接寫（後補測試）
- **標準化元件** → 用 generators（`/component`, `/api-endpoint`, `/scaffold`）

### 3. 測試階段（Testing）

| 情境 | 使用工具 | 何時用 |
|------|---------|--------|
| TDD 工作流 | `/tdd` | 測試先行開發 |
| 為現有 code 補測試 | `/test` | 已有實作，需要測試 |
| E2E 測試 | `/e2e` | 使用者旅程、整合流程 |
| 覆蓋率分析 | `/test-coverage` | 檢查哪裡缺少測試 |
| 執行 E2E | `e2e-runner` agent | 配合 `/orchestrate` |

**決策要點**:
- **新功能** → `/tdd`（測試先行）
- **舊 code** → `/test`（補測試）
- **整合測試** → `/e2e`
- **覆蓋率不足** → `/test-coverage` 找出缺口

### 4. 審查階段（Review）

| 情境 | 使用工具 | 何時用 |
|------|---------|--------|
| 程式碼審查 | `code-reviewer` agent | 檢查品質、模式、最佳實踐 |
| 安全審查 | `/security` 或 `security-reviewer` | 認證、授權、敏感資料、輸入驗證 |
| 架構審查 | `architect` agent | 設計決策、模式選擇 |
| 全面驗證 | `/verify` | 提交前完整檢查（build+types+lint+tests+security） |

**決策要點**:
- **提交前必做** → `/verify`
- **安全敏感** → `/security`
- **程式碼品質** → `code-reviewer` agent

### 5. 除錯階段（Debugging）

| 情境 | 使用工具 | 何時用 |
|------|---------|--------|
| 建置錯誤 | `/build-fix` | TypeScript 或 C# 編譯失敗 |
| 測試失敗 | `/tdd` | 修復失敗測試 |
| 複雜 Bug | `/orchestrate bugfix` | 需要規劃、實作、測試、審查 |
| 一般 Bug | 直接修復 → `/verify` | 簡單問題 |

**決策要點**:
- **編譯錯誤** → `/build-fix`（快速自動修復）
- **簡單 Bug** → 直接修
- **複雜 Bug** → `/orchestrate bugfix`（完整流程）

---

## 按任務類型選擇

### ✨ 新功能開發

#### 簡單功能（1-2 檔案）
```bash
# 直接寫 code，完成後驗證
code... → /verify → commit
```

#### 中等功能（3-5 檔案）
```bash
/plan                  # 規劃步驟
/tdd                   # TDD 實作
/verify                # 全面驗證
/security              # 安全檢查（如涉及敏感功能）
commit
```

#### 複雜功能（5+ 檔案，涉及多模組）
```bash
/orchestrate feature "功能描述"
# 自動執行: planner → tdd-guide → code-reviewer → security-reviewer
# 結果: .claude/orchestration/{timestamp}/final-report.md
```

**何時用 `/orchestrate feature`**:
- ✅ 涉及前後端多個檔案
- ✅ 需要嚴格 TDD 和測試覆蓋率
- ✅ 安全敏感功能（認證、支付、PII）
- ✅ 希望完整的審查流程
- ❌ 簡單 UI 調整
- ❌ 單一檔案修改

---

### 🐛 Bug 修復

#### 簡單 Bug（已知原因）
```bash
# 直接修復
fix code...
/verify
commit
```

#### 需要調查的 Bug
```bash
/plan                  # 分析問題、確定修復方案
/tdd                   # 寫 regression test → 修復
/verify
commit
```

#### 複雜 Bug（影響多個模組）
```bash
/orchestrate bugfix "Bug 描述"
# 自動執行: planner → tdd-guide → code-reviewer
```

**何時用 `/orchestrate bugfix`**:
- ✅ Bug 影響範圍大
- ✅ 需要防止 regression
- ✅ 需要詳細記錄修復過程
- ❌ 簡單 typo 或小修正

---

### 🔧 重構

#### 小範圍重構（單一檔案）
```bash
# 確保測試存在
/test-coverage         # 確認覆蓋率足夠
# 重構
refactor code...
# 確保測試仍通過
yarn test (frontend) / dotnet test (backend)
/verify
commit
```

#### 中等重構（多檔案，不改架構）
```bash
/plan                  # 規劃重構步驟
# 執行重構，保持測試綠燈
/verify                # 確認無 regression
commit
```

#### 大規模重構（架構調整）
```bash
/orchestrate refactor "重構描述"
# 自動執行: architect → code-reviewer → tdd-guide
# architect 先設計方案 → code-reviewer 識別問題 → tdd-guide 確保測試覆蓋
```

**何時用 `/orchestrate refactor`**:
- ✅ 改變架構模式
- ✅ 提取共用邏輯到新模組
- ✅ 大範圍檔案移動或重命名
- ❌ 簡單的變數重命名
- ❌ 格式化調整

---

### 🔒 安全審查

#### 特定檔案安全檢查
```bash
/security              # 快速安全掃描
```

#### 模組級安全審查
```bash
# 使用 security-reviewer agent
Task tool → security-reviewer agent → "Review authentication module"
```

#### 全面安全審查
```bash
/orchestrate security "審查範圍描述"
# 自動執行: security-reviewer → architect → code-reviewer
# 三個視角：漏洞掃描 → 架構安全 → 程式碼安全
```

**何時用 `/orchestrate security`**:
- ✅ 認證/授權系統
- ✅ 支付處理
- ✅ 個人資料（PII）處理
- ✅ API 安全性
- ✅ 提交前的安全驗證

---

### 📦 E2E 測試

#### 生成新的 E2E 測試
```bash
/e2e                   # 描述使用者旅程
# 生成: Page Objects + 測試檔案 + Playwright 配置
```

#### 執行 E2E 測試
```bash
cd frontend
yarn test:e2e          # Headless 模式
yarn test:e2e --headed # 顯示瀏覽器
yarn test:e2e --ui     # Playwright UI 模式
```

#### 搭配 orchestrate
```bash
/orchestrate feature "Add checkout flow"
# tdd-guide 會包含 E2E 測試（如果涉及使用者旅程）
```

---

### 📚 知識管理

#### 從當前 Session 學習
```bash
# 完成一個困難任務後
/learn
# 提取可重用模式 → 保存到 .claude/skills/learned/
```

#### 從 Git History 學習
```bash
/skill-create          # 分析最近 200 commits
/skill-create --commits 100 --frontend  # 只分析前端
/skill-create --backend                 # 只分析後端

# 定期執行（建議每月一次）
/skill-create          # 更新團隊慣例
```

#### 更新文件
```bash
/update-docs           # 同步 package.json/.csproj → README
/update-codemaps       # 生成架構概覽（token-lean）
```

**最佳實踐**:
- 完成困難任務後立即 `/learn`
- 每月執行一次 `/skill-create`
- 重大架構變更後 `/update-codemaps`

---

## 按複雜度選擇

### 🟢 簡單任務（< 1 小時）

**特徵**:
- 1-2 個檔案
- 需求清楚
- 無架構變更

**工作流**:
```bash
# 直接實作
code...
/verify
commit
```

**適用場景**:
- UI 文字修改
- CSS 調整
- 簡單 Bug 修復
- 新增單一 utility function

---

### 🟡 中等任務（1-4 小時）

**特徵**:
- 3-5 個檔案
- 需要規劃
- 涉及測試

**工作流**:
```bash
/plan                  # 5-10 分鐘規劃
/tdd                   # 30-120 分鐘實作
/verify                # 5 分鐘驗證
commit
```

**適用場景**:
- 新增 API endpoint
- 新增 React component（含測試）
- 中等 Bug 修復
- 資料模型調整

---

### 🔴 複雜任務（4+ 小時）

**特徵**:
- 5+ 個檔案
- 涉及多個模組
- 架構決策
- 安全敏感

**工作流**:
```bash
/orchestrate feature "任務描述"
# 或
/orchestrate bugfix "任務描述"
# 或
/orchestrate refactor "任務描述"

# 全自動: 規劃 → 實作 → 審查 → 安全檢查
```

**適用場景**:
- 新增認證系統
- 重構資料存取層
- 多頁面功能（前後端）
- 支付整合
- 複雜的業務邏輯

---

## Commands 完整對照

### 開發工作流 Commands

| Command | 用途 | 執行時間 | 輸出 | 何時用 |
|---------|------|---------|------|--------|
| `/plan` | 制定實作計畫 | 5-10 分鐘 | 分階段計畫文件 | 中等複雜度、需要規劃 |
| `/tdd` | TDD 工作流 | 30-120 分鐘 | 測試 + 實作（80%+ 覆蓋率） | 新功能、需要測試 |
| `/orchestrate` | 多 Agent 自動化 | 30-120 分鐘 | 完整報告 + handoffs | 複雜任務、全自動化 |
| `/verify` | 全面驗證 | 2-5 分鐘 | 驗證報告（6 階段） | **提交前必做** |
| `/build-fix` | 修復建置錯誤 | 1-5 分鐘 | 修復後的程式碼 | 編譯失敗 |
| `/security` | 安全審查 | 5-10 分鐘 | 安全報告 | 安全敏感功能 |
| `/e2e` | E2E 測試生成 | 10-20 分鐘 | POM + 測試檔案 | 使用者旅程測試 |
| `/test-coverage` | 覆蓋率分析 | 2-5 分鐘 | 覆蓋率報告 | 檢查測試缺口 |
| `/refactor-clean` | 清理死程式碼 | 5-10 分鐘 | 清理後的程式碼 | 重構後清理 |

### 知識管理 Commands

| Command | 用途 | 執行時間 | 輸出 | 何時用 |
|---------|------|---------|------|--------|
| `/skill-create` | Git history 模式提取 | 5-10 分鐘 | SKILL.md | 每月一次 |
| `/learn` | Session 模式提取 | 5-10 分鐘 | SKILL.md | 完成困難任務後 |
| `/update-docs` | 同步文件 | 1-2 分鐘 | 更新的 README | 依賴變更後 |
| `/update-codemaps` | 生成架構圖 | 2-5 分鐘 | Architecture overview | 架構變更後 |

### Session 管理 Commands

| Command | 用途 | 執行時間 | 輸出 | 何時用 |
|---------|------|---------|------|--------|
| `/sessions` | Session 管理 | 即時 | Session 列表 | 查看/載入先前工作 |
| `/checkpoint` | 工作檢查點 | 即時 | Checkpoint 確認 | 保存進度 |

### 產生器 Commands

| Command | 用途 | 執行時間 | 輸出 | 何時用 |
|---------|------|---------|------|--------|
| `/component` | React 元件生成 | 5-10 分鐘 | Component + Test + i18n | 標準化元件 |
| `/api-endpoint` | API 端點生成 | 10-15 分鐘 | Controller + Hook | 標準化 API |
| `/scaffold` | 全端 CRUD 生成 | 20-30 分鐘 | 完整 CRUD（前 + 後） | Entity CRUD |
| `/test` | 測試生成 | 5-10 分鐘 | 測試檔案 | 為現有 code 補測試 |

---

## Agents 完整對照

### 專業開發 Agents

| Agent | 模型 | 工具 | 用途 | 何時用 |
|-------|------|------|------|--------|
| `front-developer` | sonnet | 完整 | React 18+ 開發 | 修改 `frontend/src/` |
| `backend-developer` | sonnet | 完整 | ASP.NET Core 開發 | 修改 `backend/src/` |
| `code-reviewer` | sonnet | 完整 | 程式碼審查 | **寫完 code 後必用** |

### 規劃與設計 Agents

| Agent | 模型 | 工具 | 用途 | 何時用 |
|-------|------|------|------|--------|
| `planner` | opus | 唯讀 | 實作規劃 | 複雜功能、需要詳細計畫 |
| `architect` | opus | 唯讀 | 架構設計 | 技術選型、模式選擇 |

### 品質保證 Agents

| Agent | 模型 | 工具 | 用途 | 何時用 |
|-------|------|------|------|--------|
| `tdd-guide` | sonnet | 完整 | TDD 執行 | 配合 `/orchestrate` |
| `security-reviewer` | sonnet | 完整 | 安全審查 | 安全敏感功能 |
| `build-error-resolver` | sonnet | 完整 | 建置錯誤修復 | 編譯失敗 |
| `e2e-runner` | sonnet | 完整 | E2E 測試 | 使用者旅程測試 |

**何時直接使用 Agent（非 command）**:
- 需要 Agent 的推理能力（非固定流程）
- 需要 Agent 探索並做決策
- Command 不適用的特殊場景

---

## 實戰範例

### 範例 1: 新增使用者登入功能

**情境**: 需要前後端的完整登入流程（JWT 認證）

**複雜度**: 🔴 複雜（涉及多檔案、安全敏感）

**推薦工作流**:
```bash
/orchestrate feature "Add user login with JWT authentication"
```

**執行過程**:
1. **planner** (7 分鐘): 分析需求、規劃 4 階段實作
2. **tdd-guide** (25 分鐘):
   - 前端: LoginForm + useAuth hook + tests
   - 後端: AuthController + AuthService + JWT middleware + tests
   - 覆蓋率: 87%
3. **code-reviewer** (5 分鐘): 審查程式碼品質
4. **security-reviewer** (8 分鐘):
   - JWT 設定檢查
   - Password hashing 驗證
   - OWASP Top 10 掃描

**產出**:
- `.claude/orchestration/{timestamp}/final-report.md` - 完整報告
- 8 個新檔案（4 前端 + 4 後端）
- 32 個測試通過
- 安全審查: PASS

**總時間**: ~45 分鐘（vs 手動 2-3 小時）

---

### 範例 2: 修復「登入後 Session 過期」Bug

**情境**: 使用者反應登入後很快就被登出

**複雜度**: 🟡 中等（需要調查 + 修復）

**推薦工作流**:
```bash
/plan
# Claude 分析: Token 過期時間設定錯誤

/tdd
# 1. 寫 regression test（驗證 token 有效期）
# 2. 修復設定（appsettings.json 中的 TokenExpirationMinutes）
# 3. 測試通過

/verify
# 確認無其他問題

commit
```

**總時間**: ~30 分鐘

**替代方案**（如果很簡單）:
```bash
# 直接修復
fix appsettings.json
/verify
commit
```

**總時間**: ~5 分鐘

---

### 範例 3: 重構 API 錯誤處理

**情境**: 統一所有 Controller 的錯誤處理格式

**複雜度**: 🔴 複雜（影響多個檔案、架構調整）

**推薦工作流**:
```bash
/orchestrate refactor "Standardize API error handling using ProblemDetails"
```

**執行過程**:
1. **architect** (10 分鐘): 設計統一錯誤處理方案（Global Exception Filter）
2. **code-reviewer** (5 分鐘): 識別所有需要修改的 Controllers
3. **tdd-guide** (20 分鐘):
   - 建立 GlobalExceptionFilter
   - 更新所有 Controllers
   - 確保測試覆蓋錯誤情境

**產出**:
- 1 個新 Filter
- 修改 8 個 Controllers
- 16 個新測試
- 測試通過率: 100%

**總時間**: ~35 分鐘

---

### 範例 4: 提取團隊編碼慣例

**情境**: 新成員加入，想了解團隊的編碼規範

**推薦工作流**:
```bash
/skill-create
```

**產出**:
`.claude/skills/learned/teralinka-patterns.md` 包含:
- Commit 規範（feat:, fix:, chore:）
- 檔案組織模式
- 命名慣例
- 測試模式
- 前後端工作流

**使用方式**:
- 新成員閱讀此 skill
- Claude 自動遵循這些模式
- 定期更新（每月執行一次）

---

### 範例 5: 每日開發流程

**早上開始**:
```bash
# 1. 檢視昨天的進度
/sessions list

# 2. 載入昨天的 session（如有需要）
/sessions load {session-id}

# 3. 檢視今天的任務
cat TODO.md
```

**開發中**:
```bash
# 簡單任務: 直接寫
code...

# 中等任務: 用 TDD
/tdd

# 複雜任務: 用 orchestrate
/orchestrate feature "..."
```

**提交前**:
```bash
# 必做: 全面驗證
/verify

# 如果是安全敏感功能
/security

# 通過後提交
commit

# 創建檢查點
/checkpoint create "feature-x-complete"
```

**下班前**:
```bash
# Session 會自動保存（SessionEnd hook）
# 或手動創建檢查點
/checkpoint create "end-of-day"
```

---

## 常見問題

### Q1: 什麼時候用 Command，什麼時候直接用 Agent？

**使用 Command 當**:
- ✅ 有標準化流程（如 `/tdd`, `/verify`）
- ✅ 需要多步驟自動化（如 `/orchestrate`）
- ✅ 新手使用（Command 更簡單）

**直接用 Agent 當**:
- ✅ 需要 Agent 探索並推理
- ✅ 非標準流程
- ✅ 需要特定 Agent 的專業能力

**範例**:
```bash
# 使用 Command（標準流程）
/security

# 直接用 Agent（特殊需求）
Task tool → security-reviewer → "Review this custom authentication implementation"
```

---

### Q2: `/orchestrate` vs 手動執行 Commands，怎麼選？

**使用 `/orchestrate` 當**:
- ✅ 複雜任務（5+ 檔案）
- ✅ 需要完整記錄（handoff documents）
- ✅ 希望全自動化
- ✅ 安全敏感功能

**手動執行 Commands 當**:
- ✅ 簡單或中等任務
- ✅ 需要在每個階段檢查
- ✅ 想要更多控制
- ✅ 學習階段（理解每個步驟）

**經驗法則**:
- 新功能 < 5 檔案 → 手動 (`/plan` → `/tdd` → `/verify`)
- 新功能 ≥ 5 檔案 → `/orchestrate feature`

---

### Q3: 每次都要跑 `/verify` 嗎？

**必須跑 `/verify` 的情況**:
- ✅ 提交前（PR 前）
- ✅ 修改了多個檔案
- ✅ 重構後
- ✅ 修復建置錯誤後

**可以跳過的情況**:
- ❌ 簡單文字修改（README、註解）
- ❌ CSS 微調
- ❌ 開發中（尚未完成）

**最佳實踐**: 養成習慣，提交前一律跑 `/verify`

---

### Q4: 如何選擇 orchestrate 的工作流類型？

| 工作流 | 何時選 | Agent Pipeline |
|--------|--------|----------------|
| `feature` | 新功能（預設） | planner → tdd-guide → code-reviewer → security-reviewer |
| `bugfix` | Bug 修復 | planner → tdd-guide → code-reviewer |
| `refactor` | 重構（不改行為） | architect → code-reviewer → tdd-guide |
| `security` | 安全審查 | security-reviewer → architect → code-reviewer |
| `custom` | 特殊需求 | 自訂 agent 序列 |

**決策樹**:
```
是新功能嗎？ → Yes → feature
              → No ↓
是 Bug 嗎？   → Yes → bugfix
              → No ↓
是重構嗎？    → Yes → refactor
              → No ↓
是安全審查？  → Yes → security
              → No → custom（自己定義）
```

---

### Q5: `/skill-create` 多久執行一次？

**建議頻率**:
- 📅 **每月一次**（定期更新團隊慣例）
- 🎯 **重大架構變更後**（立即更新）
- 👥 **新成員加入前**（提供最新慣例）

**執行時機**:
```bash
# 每月第一個工作日
/skill-create

# 或在特定條件
- Commits > 100（自上次執行）
- 架構重構完成
- 新的 coding standard 建立
```

---

### Q6: 建置失敗了，該用 `/build-fix` 還是手動修？

**使用 `/build-fix` 當**:
- ✅ TypeScript 類型錯誤（多個檔案）
- ✅ C# 編譯錯誤（多個錯誤）
- ✅ 不確定如何修復
- ✅ 錯誤超過 3 個

**手動修復當**:
- ✅ 明顯的錯誤（typo、import 缺失）
- ✅ 單一錯誤
- ✅ 熟悉的錯誤類型

**範例**:
```bash
# TypeScript 報 15 個類型錯誤
/build-fix
# → 自動修復所有錯誤

# 單一 import 缺失
# → 手動加 import（更快）
```

---

### Q7: 什麼情況下該創建 checkpoint？

**建議創建 checkpoint 的時機**:
- ✅ 完成一個 milestone
- ✅ 下班前（保存進度）
- ✅ 開始重構前（可回復）
- ✅ 實驗性修改前（可回滾）

**範例**:
```bash
# 完成功能
/checkpoint create "auth-feature-complete"

# 下班前
/checkpoint create "end-of-day-2026-02-16"

# 開始重構前
/checkpoint create "before-refactor-user-service"
```

---

### Q8: 如何在團隊中推廣這些工具？

**階段 1: 個人使用（1-2 週）**
- 從簡單 commands 開始（`/verify`, `/tdd`）
- 熟悉 agents 的能力
- 記錄節省的時間

**階段 2: 團隊分享（第 3-4 週）**
- 分享成功案例
- Demo `/orchestrate` 的效果
- 提交 learned skills 到 git

**階段 3: 團隊標準化（第 2 個月）**
- 將 `/verify` 加入 PR checklist
- 複雜功能強制使用 `/orchestrate`
- 定期執行 `/skill-create`

**團隊規範範例**:
```markdown
# 團隊開發規範

## 必須遵守
- [ ] 提交前執行 `/verify`
- [ ] 新功能使用 `/tdd`
- [ ] 安全功能使用 `/security`

## 強烈建議
- [ ] 複雜功能用 `/orchestrate feature`
- [ ] 定期執行 `/skill-create`（每月）
- [ ] 困難問題解決後 `/learn`
```

---

## 總結：黃金法則

### 🥇 核心原則

1. **簡單任務直接做**
   - < 2 檔案 → 直接寫

2. **中等任務用 Commands**
   - 3-5 檔案 → `/plan` → `/tdd` → `/verify`

3. **複雜任務用 Orchestrate**
   - 5+ 檔案 → `/orchestrate`

4. **提交前必驗證**
   - 永遠執行 `/verify`

5. **安全必審查**
   - 認證、授權、支付 → `/security`

6. **知識要累積**
   - 完成困難任務 → `/learn`
   - 每月 → `/skill-create`

---

### 📊 決策矩陣（快速查表）

| 任務特徵 | 推薦工具 |
|---------|---------|
| **1-2 檔案** | 直接寫 |
| **3-5 檔案** | `/plan` + `/tdd` |
| **5+ 檔案** | `/orchestrate` |
| **建置失敗** | `/build-fix` |
| **需要測試** | `/tdd` 或 `/test` |
| **安全敏感** | `/security` |
| **E2E 測試** | `/e2e` |
| **提交前** | `/verify`（必做） |
| **重構** | `/orchestrate refactor` |
| **Bug 修復** | `/orchestrate bugfix`（複雜）或手動 |
| **學習慣例** | `/skill-create` |
| **提取模式** | `/learn` |

---

**記住**: 這些是建議，不是硬性規定。根據實際情況靈活調整。隨著使用經驗增加，你會找到最適合自己的工作流。

**最重要的**: 持續使用、持續學習、持續改進！🚀
