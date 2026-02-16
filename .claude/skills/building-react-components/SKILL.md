---
name: building-react-components
description: Guides React 18+ component development with TypeScript, custom hooks, Zustand state management, and TanStack Query. Use when creating React components, writing custom hooks, managing global/server state, handling loading/error/empty states, or working with React Hook Form and Zod validation.
---

# React Patterns

> React 18+ 元件開發模式與最佳實踐

## Quick Reference

| 任務           | 參考                                                   |
| -------------- | ------------------------------------------------------ |
| 元件結構與命名 | [本文件](#元件結構)                                    |
| Custom Hooks   | [本文件](#custom-hooks)                                |
| 狀態管理決策   | [本文件](#狀態管理)                                    |
| UI 狀態處理    | [本文件](#ui-狀態處理)                                 |
| 進階組合模式   | [composition-patterns.md](composition-patterns.md)     |
| 完整程式碼範例 | [examples.md](examples.md)                             |
| 反模式與修正   | [anti-patterns.md](anti-patterns.md)                   |

---

## 核心原則

1. **元件組合優於繼承** - 使用組合模式建構 UI
2. **單一職責** - 每個元件只做一件事
3. **狀態下放** - 狀態放在最靠近使用它的地方
4. **不可變更新** - 永遠不直接修改 state

---

## 元件結構

### 標準模板

```tsx
import { useState } from "react";
import { cn } from "@/lib/utils";

interface UserCardProps {
  user: User;
  onEdit?: (user: User) => void;
  className?: string;
}

function UserCard({ user, onEdit, className }: UserCardProps) {
  const [isEditing, setIsEditing] = useState(false);

  const handleEdit = () => {
    setIsEditing(true);
    onEdit?.(user);
  };

  return (
    <div className={cn("rounded-lg border p-4", className)}>
      <h3>{user.name}</h3>
      <Button onClick={handleEdit}>Edit</Button>
    </div>
  );
}

export { UserCard };
export type { UserCardProps };
```

### 命名慣例

| 類型     | 格式                | 範例                          |
| -------- | ------------------- | ----------------------------- |
| 元件     | PascalCase          | `UserCard`, `LoginForm`       |
| 檔案     | PascalCase          | `UserCard.tsx`                |
| Hooks    | camelCase + `use`   | `useAuth`, `useUsers`         |
| 事件處理 | `handle` prefix     | `handleClick`, `handleSubmit` |
| 布林值   | `is`/`has`/`should` | `isLoading`, `hasError`       |

---

## Custom Hooks

### 標準結構

```tsx
interface UseToggleReturn {
  value: boolean;
  toggle: () => void;
  setTrue: () => void;
  setFalse: () => void;
}

function useToggle(initialValue = false): UseToggleReturn {
  const [value, setValue] = useState(initialValue);

  const toggle = useCallback(() => setValue((v) => !v), []);
  const setTrue = useCallback(() => setValue(true), []);
  const setFalse = useCallback(() => setValue(false), []);

  return { value, toggle, setTrue, setFalse };
}
```

### Hook 規則

1. 只在元件或其他 Hook **頂層**呼叫
2. 不要在條件式或迴圈中呼叫
3. 相依陣列必須完整且正確
4. 使用 `useCallback` 包裝回傳的函數

### useRef 使用情境

`useRef` 不僅用於 DOM 引用，也常用於保存跨 render 的可變值：

```tsx
// 1. DOM 引用
const inputRef = useRef<HTMLInputElement>(null);

// 2. 保存不需觸發重渲染的值
const previousValue = useRef<string>(value);

useEffect(() => {
  previousValue.current = value; // 更新不會觸發重渲染
}, [value]);

// 3. 保存 timer ID
const timerRef = useRef<NodeJS.Timeout>();

useEffect(() => {
  timerRef.current = setInterval(() => {}, 1000);
  return () => clearInterval(timerRef.current);
}, []);
```

---

## forwardRef 與 useImperativeHandle

### forwardRef 基本用法

用於將 ref 轉發給子元件的 DOM 元素：

```tsx
import { forwardRef } from "react";

interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  label?: string;
}

const Input = forwardRef<HTMLInputElement, InputProps>(
  ({ label, className, ...props }, ref) => {
    return (
      <div>
        {label && <label>{label}</label>}
        <input ref={ref} className={cn("border rounded", className)} {...props} />
      </div>
    );
  }
);

Input.displayName = "Input";

export { Input };
```

### useImperativeHandle

用於自訂暴露給父元件的方法：

```tsx
import { forwardRef, useImperativeHandle, useRef } from "react";

interface FormHandle {
  reset: () => void;
  focus: () => void;
  validate: () => boolean;
}

interface FormProps {
  children: React.ReactNode;
}

const Form = forwardRef<FormHandle, FormProps>(({ children }, ref) => {
  const formRef = useRef<HTMLFormElement>(null);

  useImperativeHandle(ref, () => ({
    reset: () => formRef.current?.reset(),
    focus: () => formRef.current?.querySelector("input")?.focus(),
    validate: () => formRef.current?.checkValidity() ?? false,
  }));

  return <form ref={formRef}>{children}</form>;
});

Form.displayName = "Form";

// 使用
function ParentComponent() {
  const formRef = useRef<FormHandle>(null);

  const handleReset = () => formRef.current?.reset();

  return <Form ref={formRef}>{/* ... */}</Form>;
}
```

---

## 狀態管理

### 決策樹

```
狀態需要跨多個元件共享嗎？
├─ 否 → useState (本地狀態)
└─ 是 → 是伺服器資料嗎？
         ├─ 是 → TanStack Query
         └─ 否 → Zustand
```

### Zustand Store 模式

```tsx
// stores/useAppStore.ts
import { create } from "zustand";
import { devtools, persist } from "zustand/middleware";

interface AppState {
  theme: "light" | "dark";
  sidebarOpen: boolean;
  setTheme: (theme: "light" | "dark") => void;
  toggleSidebar: () => void;
}

const useAppStore = create<AppState>()(
  devtools(
    persist(
      (set) => ({
        theme: "light",
        sidebarOpen: true,
        setTheme: (theme) => set({ theme }),
        toggleSidebar: () => set((s) => ({ sidebarOpen: !s.sidebarOpen })),
      }),
      { name: "app-store" }
    )
  )
);
```

---

## UI 狀態處理

### 黃金法則

**Loading 狀態只在沒有資料時顯示**

### 處理順序

```
Error → Loading (無資料) → Empty → Success
```

### 標準模式

```tsx
function UserList() {
  const { data, isLoading, error, refetch } = useUsers();

  // 1. 錯誤優先
  if (error) return <ErrorState error={error} onRetry={refetch} />;

  // 2. Loading 只在沒資料時
  if (isLoading && !data) return <LoadingState />;

  // 3. 空狀態
  if (!data?.length) return <EmptyState message="No users found" />;

  // 4. 正常渲染
  return (
    <ul>
      {data.map((user) => (
        <UserCard key={user.id} user={user} />
      ))}
    </ul>
  );
}
```

---

## 進階組合模式 (Vercel Composition Patterns)

> 來源：Vercel Engineering — 適用於大型元件庫與複雜 UI 架構

當元件出現以下情況時，參考 [composition-patterns.md](composition-patterns.md) 的完整指南：

| 情境 | 適用模式 |
| --- | --- |
| Boolean props 過多 | Compound Components + Explicit Variants |
| 狀態被困在元件內部 | Lift State to Provider |
| 多處需要相同元件但不同資料源 | Context Interface (state/actions/meta) |
| render props 難以維護 | Children Composition |

### 核心原則

1. **組合優於配置** — 讓使用者組合元件，而非傳入 boolean props
2. **狀態提升到 Provider** — state 不應被困在元件內，Provider 是唯一知道 state 實作的地方
3. **組合內部元件** — 子元件透過 Context 存取共享狀態
4. **顯式變體** — 建立 `ThreadComposer`、`EditComposer`，而非 `Composer` + `isThread`

### 個別規則

詳細規則與程式碼範例位於 `rules/composition/` 目錄：

- `architecture-avoid-boolean-props.md` — 避免 boolean props 造成指數級複雜度
- `architecture-compound-components.md` — 使用 Compound Components 搭配共享 Context
- `state-lift-state.md` — 將狀態提升到 Provider 元件
- `state-context-interface.md` — 定義泛用 Context Interface (state/actions/meta)
- `state-decouple-implementation.md` — UI 與狀態實作解耦
- `patterns-explicit-variants.md` — 建立顯式變體元件
- `patterns-children-over-render-props.md` — 使用 children 取代 render props

> **⚠️ React 19+**: `react19-no-forwardref.md` 規則僅適用於 React 19+。目前專案使用 React 18，暫不適用。

---

## 檢查清單

新增元件前確認：

- [ ] Props 有明確的 TypeScript 型別
- [ ] 使用 function declaration 而非 arrow function
- [ ] 事件處理函數使用 `handle` prefix
- [ ] 適當使用 `useCallback` 和 `useMemo`
- [ ] 狀態放在正確的位置 (local vs store vs query)
- [ ] Loading/Error/Empty 狀態都有處理

---

## 相關技能

- [shadcn-ui](../shadcn-ui/SKILL.md) - UI component library
- [tanstack-query](../tanstack-query/SKILL.md) - 資料載入狀態顯示
- [i18n-patterns](../i18n-patterns/SKILL.md) - 多語系文字
- [testing-frontend](../testing-frontend/SKILL.md) - 元件測試
- [tanstack-table](../tanstack-table/SKILL.md) - 表格元件建立
