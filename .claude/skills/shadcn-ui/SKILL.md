---
name: shadcn-ui
description: Shadcn UI component patterns with Tailwind CSS and Radix UI. Use when building React UI components (.tsx), using cn() utility, working with Button, Dialog, Form, Select, Card, Table, Toast/Sonner, or any Shadcn components. Has MCP server for live component lookup.
---

# Shadcn UI Patterns

Shadcn UI 是 copy-paste 架構的元件庫，元件放在 `src/components/ui/`，可自由修改。

## Quick Start

```tsx
import { Button } from "@/components/ui/button";
import { cn } from "@/lib/utils";

function MyButton({ className, isLoading }: Props) {
  return (
    <Button
      className={cn("w-full", className)}
      disabled={isLoading}
    >
      {isLoading ? "Loading..." : "Submit"}
    </Button>
  );
}
```

## Instructions

### 1. 查詢元件資訊

**優先使用 MCP server** 取得最新元件程式碼：

- `mcp__shadcn__search_items_in_registries` - 搜尋元件
- `mcp__shadcn__view_items_in_registries` - 查看元件原始碼
- `mcp__shadcn__get_item_examples_from_registries` - 取得使用範例

### 2. 安裝新元件

```bash
yarn shadcn@latest add button dialog form
```

### 3. 使用 cn() 合併 className

```tsx
import { cn } from "@/lib/utils";

<div className={cn("base-class", condition && "conditional", className)} />
```

### 4. 表單搭配 React Hook Form

```tsx
<FormField
  control={form.control}
  name="fieldName"
  render={({ field }) => (
    <FormItem>
      <FormLabel>Label</FormLabel>
      <FormControl>
        <Input {...field} />
      </FormControl>
      <FormMessage />
    </FormItem>
  )}
/>
```

### 5. 處理 Loading 狀態

```tsx
<Button disabled={isPending}>
  {isPending && <Loader2 className="mr-2 h-4 w-4 animate-spin" />}
  {isPending ? "Saving..." : "Save"}
</Button>
```

## 核心原則

1. **Copy-Paste 架構** - 元件在 `src/components/ui/`，可自由修改
2. **Tailwind CSS** - 使用 Tailwind 類別，不用 CSS-in-JS
3. **Radix UI 基礎** - 無障礙功能內建
4. **組合優先** - 小元件組合成大元件

## 專案結構

```
frontend/src/
├── components/
│   ├── ui/           # Shadcn UI 元件 (CLI 安裝)
│   └── common/       # 專案自訂元件
├── lib/
│   └── utils.ts      # cn() 工具函數
```

## 常用元件

| 元件           | 用途         | 關鍵 Props                    |
| -------------- | ------------ | ----------------------------- |
| `Button`       | 按鈕         | `variant`, `size`, `disabled` |
| `Input`        | 文字輸入     | `type`, `placeholder`         |
| `Form`         | 表單         | `control`, `name`             |
| `Dialog`       | 對話框       | `open`, `onOpenChange`        |
| `Select`       | 下拉選單     | `value`, `onValueChange`      |
| `Table`        | 表格         | -                             |
| `Card`         | 卡片容器     | -                             |
| `Toast/Sonner` | 通知訊息     | `toast.success()`, `error()`  |

## 反模式

```tsx
// ❌ 內聯樣式
<Button style={{ marginTop: '10px' }}>

// ✅ 使用 Tailwind
<Button className="mt-2">

// ❌ 硬編碼顏色
<div className="bg-[#3b82f6]">

// ✅ 使用設計 token
<div className="bg-primary">

// ❌ 不用 cn() 合併類別
<Button className={`base ${condition ? 'active' : ''}`}>

// ✅ 使用 cn()
<Button className={cn('base', condition && 'active', className)}>
```

## 檢查清單

- [ ] 使用 `cn()` 合併 className
- [ ] 允許 `className` prop 供外部覆蓋
- [ ] 使用 Tailwind 而非內聯樣式
- [ ] 使用設計 token (bg-primary, text-muted-foreground)
- [ ] 圖示使用 Lucide React
- [ ] 響應式設計使用移動優先
- [ ] 支援暗色模式 (dark:)

## When NOT to use

- 純邏輯元件（無 UI）→ 用 `building-react-components`
- 資料取得邏輯 → 用 `tanstack-query`
- 複雜表格功能 → 用 `tanstack-table`

## 額外資源

- 程式碼範例：[examples.md](examples.md)
- 安裝設定：[setup.md](setup.md)
- MCP server 可即時查詢最新元件

## 相關 Skills

- [building-react-components](../building-react-components/SKILL.md) - 元件結構與狀態
- [tanstack-query](../tanstack-query/SKILL.md) - 資料載入狀態
- [i18n-patterns](../i18n-patterns/SKILL.md) - 多語系文字
