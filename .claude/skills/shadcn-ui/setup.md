# Shadcn UI 安裝設定

> 一次性設定指南，適用於 Vite + Yarn 專案。

## 前置需求

- Node.js 18+
- React 18+ 專案
- TypeScript

## 安裝步驟

### 1. 安裝 Tailwind CSS

```bash
yarn add tailwindcss @tailwindcss/vite
```

### 2. 初始化 Shadcn UI

```bash
yarn shadcn@latest init
```

依照互動提示選擇：
- Style: Default / New York
- Base color: Slate / Zinc / etc.
- CSS variables: Yes (推薦)

### 3. 設定 CSS

更新 `src/index.css`：

```css
@import "tailwindcss";
```

### 4. 設定 TypeScript 路徑別名

在 `tsconfig.json` 和 `tsconfig.app.json` 加入：

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": { "@/*": ["./src/*"] }
  }
}
```

### 5. 設定 Vite

安裝 `@types/node`：

```bash
yarn add -D @types/node
```

更新 `vite.config.ts`：

```ts
import path from "path";
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
});
```

### 6. 建立 cn() 工具函數

確認 `src/lib/utils.ts` 存在：

```ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

## 安裝元件

```bash
# 單一元件
yarn shadcn@latest add button

# 多個元件
yarn shadcn@latest add button input form dialog

# 查看所有可用元件
yarn shadcn@latest add
```

## 驗證安裝

1. 確認 `src/components/ui/` 目錄存在
2. 確認 `src/lib/utils.ts` 存在
3. 測試 import：

```tsx
import { Button } from "@/components/ui/button";
import { cn } from "@/lib/utils";

// 應該可以正常編譯
<Button className={cn("test")}>Test</Button>
```

## 常見問題

### 路徑別名無效

確認 `tsconfig.json` 的 `baseUrl` 和 `paths` 設定正確，並重啟 IDE。

### Tailwind 樣式不生效

1. 確認 `@import "tailwindcss"` 在 CSS 檔案中
2. 確認 Vite plugin 有加入 `tailwindcss()`
3. 重啟開發伺服器

### 元件 import 失敗

確認元件已安裝：
```bash
yarn shadcn@latest add <component-name>
```
