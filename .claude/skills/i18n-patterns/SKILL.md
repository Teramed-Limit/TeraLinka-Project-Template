---
name: i18n-patterns
description: Internationalization patterns with react-i18next for multi-language support. Use when adding translations, working with locales, handling date/number formatting, or implementing language switching.
---

# i18n Patterns (react-i18next)

> react-i18next 多語系支援最佳實踐

## Quick Reference

| 任務              | 參考                            |
| ----------------- | ------------------------------- |
| 專案結構          | [本文件](#專案結構)             |
| i18n 設定         | [本文件](#設定)                 |
| 翻譯檔結構        | [本文件](#翻譯檔結構)           |
| useTranslation    | [本文件](#usetranslation-hook)  |
| 表單驗證整合      | [本文件](#表單驗證整合)         |
| 語言切換          | [本文件](#語言切換)             |
| 日期數字格式化    | [本文件](#日期和數字格式化)     |
| 反模式            | [本文件](#反模式)               |

---

## 核心原則

1. **所有使用者可見文字必須翻譯** - 不要硬編碼文字
2. **使用命名空間** - 依功能模組分割翻譯檔
3. **Key 命名有意義** - 使用描述性的 key 名稱
4. **支援插值和複數** - 使用 i18next 的進階功能

## 專案結構

```
frontend/src/
├── locales/
│   ├── en/
│   │   ├── common.json      # 共用翻譯
│   │   ├── auth.json        # 驗證相關
│   │   ├── users.json       # 使用者模組
│   │   └── validation.json  # 驗證訊息
│   └── zh-TW/
│       ├── common.json
│       ├── auth.json
│       ├── users.json
│       └── validation.json
├── lib/
│   └── i18n.ts             # i18n 設定
```

## 設定

### i18n 初始化

```tsx
// src/lib/i18n.ts
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import LanguageDetector from 'i18next-browser-languagedetector';
import Backend from 'i18next-http-backend';

i18n
  .use(Backend)
  .use(LanguageDetector)
  .use(initReactI18next)
  .init({
    fallbackLng: 'en',
    supportedLngs: ['en', 'zh-TW'],
    defaultNS: 'common',
    ns: ['common', 'auth', 'users', 'validation'],

    interpolation: {
      escapeValue: false, // React 已經處理 XSS
    },

    detection: {
      order: ['localStorage', 'navigator'],
      caches: ['localStorage'],
    },

    backend: {
      loadPath: '/locales/{{lng}}/{{ns}}.json',
    },
  });

export default i18n;
```

### 在 App 中使用

```tsx
// src/main.tsx
import './lib/i18n';
import { Suspense } from 'react';

function App() {
  return (
    <Suspense fallback={<LoadingScreen />}>
      <RouterProvider router={router} />
    </Suspense>
  );
}
```

## 翻譯檔結構

### common.json

```json
{
  "actions": {
    "save": "Save",
    "cancel": "Cancel",
    "delete": "Delete",
    "edit": "Edit",
    "create": "Create",
    "search": "Search",
    "submit": "Submit",
    "confirm": "Confirm",
    "back": "Back",
    "next": "Next"
  },
  "status": {
    "loading": "Loading...",
    "saving": "Saving...",
    "success": "Success",
    "error": "Error"
  },
  "messages": {
    "confirmDelete": "Are you sure you want to delete this item?",
    "noData": "No data available",
    "errorOccurred": "An error occurred. Please try again."
  },
  "navigation": {
    "home": "Home",
    "settings": "Settings",
    "profile": "Profile"
  }
}
```

### users.json

```json
{
  "title": "Users",
  "description": "Manage your users",
  "table": {
    "name": "Name",
    "email": "Email",
    "role": "Role",
    "createdAt": "Created At",
    "actions": "Actions"
  },
  "form": {
    "name": "Name",
    "namePlaceholder": "Enter user name",
    "email": "Email",
    "emailPlaceholder": "Enter email address",
    "role": "Role",
    "selectRole": "Select a role"
  },
  "roles": {
    "admin": "Administrator",
    "user": "User",
    "guest": "Guest"
  },
  "messages": {
    "created": "User created successfully",
    "updated": "User updated successfully",
    "deleted": "User deleted successfully",
    "notFound": "User not found"
  },
  "empty": {
    "title": "No users yet",
    "description": "Get started by creating your first user"
  }
}
```

### validation.json

```json
{
  "required": "{{field}} is required",
  "email": "Please enter a valid email address",
  "minLength": "{{field}} must be at least {{min}} characters",
  "maxLength": "{{field}} must be at most {{max}} characters",
  "passwordMismatch": "Passwords do not match",
  "invalidFormat": "Invalid format"
}
```

## 使用方式

### useTranslation Hook

```tsx
import { useTranslation } from 'react-i18next';

function UserList() {
  // 使用預設命名空間 (common)
  const { t } = useTranslation();

  // 使用特定命名空間
  const { t: tUsers } = useTranslation('users');

  // 使用多個命名空間
  const { t } = useTranslation(['users', 'common']);

  return (
    <div>
      <h1>{tUsers('title')}</h1>
      <Button>{t('actions.create')}</Button>
    </div>
  );
}
```

### Trans 元件 (含 HTML)

```tsx
import { Trans } from 'react-i18next';

// 翻譯檔
// "welcome": "Welcome, <strong>{{name}}</strong>!"

function Welcome({ name }: { name: string }) {
  return (
    <Trans i18nKey="welcome" values={{ name }}>
      Welcome, <strong>{{ name }}</strong>!
    </Trans>
  );
}
```

### 插值

```tsx
// 翻譯檔
// "greeting": "Hello, {{name}}!"
// "itemCount": "You have {{count}} items"

function Greeting({ name, count }: { name: string; count: number }) {
  const { t } = useTranslation();

  return (
    <div>
      <p>{t('greeting', { name })}</p>
      <p>{t('itemCount', { count })}</p>
    </div>
  );
}
```

### 複數形式

```json
{
  "items_zero": "No items",
  "items_one": "{{count}} item",
  "items_other": "{{count}} items"
}
```

```tsx
function ItemCount({ count }: { count: number }) {
  const { t } = useTranslation();

  return <p>{t('items', { count })}</p>;
  // count=0: "No items"
  // count=1: "1 item"
  // count=5: "5 items"
}
```

### 巢狀 Keys

```json
{
  "user": {
    "profile": {
      "title": "Profile",
      "settings": "Settings"
    }
  }
}
```

```tsx
t('user.profile.title'); // "Profile"
```

## 表單驗證整合

### Zod + i18n

```tsx
import { z } from 'zod';
import i18n from '@/lib/i18n';

const t = (key: string, options?: Record<string, unknown>) =>
  i18n.t(key, { ns: 'validation', ...options });

const userSchema = z.object({
  name: z
    .string()
    .min(1, t('required', { field: t('users:form.name', { ns: 'users' }) }))
    .min(2, t('minLength', { field: 'Name', min: 2 })),
  email: z
    .string()
    .min(1, t('required', { field: 'Email' }))
    .email(t('email')),
});
```

### React Hook Form 整合

```tsx
function UserForm() {
  const { t } = useTranslation(['users', 'validation']);

  const form = useForm<UserFormData>({
    resolver: zodResolver(userSchema),
  });

  return (
    <Form {...form}>
      <FormField
        control={form.control}
        name="name"
        render={({ field }) => (
          <FormItem>
            <FormLabel>{t('users:form.name')}</FormLabel>
            <FormControl>
              <Input
                placeholder={t('users:form.namePlaceholder')}
                {...field}
              />
            </FormControl>
            <FormMessage />
          </FormItem>
        )}
      />
    </Form>
  );
}
```

## 語言切換

```tsx
import { useTranslation } from 'react-i18next';
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from '@/components/ui/select';

const languages = [
  { code: 'en', label: 'English' },
  { code: 'zh-TW', label: '繁體中文' },
];

function LanguageSwitcher() {
  const { i18n } = useTranslation();

  return (
    <Select value={i18n.language} onValueChange={i18n.changeLanguage}>
      <SelectTrigger className="w-[140px]">
        <SelectValue />
      </SelectTrigger>
      <SelectContent>
        {languages.map((lang) => (
          <SelectItem key={lang.code} value={lang.code}>
            {lang.label}
          </SelectItem>
        ))}
      </SelectContent>
    </Select>
  );
}
```

## 日期和數字格式化

### 日期格式化

```tsx
import { useTranslation } from 'react-i18next';

function FormattedDate({ date }: { date: Date }) {
  const { i18n } = useTranslation();

  const formatted = new Intl.DateTimeFormat(i18n.language, {
    year: 'numeric',
    month: 'long',
    day: 'numeric',
  }).format(date);

  return <span>{formatted}</span>;
}

// 或建立 Hook
function useFormatDate() {
  const { i18n } = useTranslation();

  return (date: Date, options?: Intl.DateTimeFormatOptions) =>
    new Intl.DateTimeFormat(i18n.language, options).format(date);
}
```

### 數字格式化

```tsx
function useFormatNumber() {
  const { i18n } = useTranslation();

  return (value: number, options?: Intl.NumberFormatOptions) =>
    new Intl.NumberFormat(i18n.language, options).format(value);
}

// 使用
const formatNumber = useFormatNumber();
formatNumber(1234.56); // en: "1,234.56", zh-TW: "1,234.56"

// 貨幣
formatNumber(1234.56, { style: 'currency', currency: 'TWD' });
// zh-TW: "NT$1,234.56"
```

## Key 命名慣例

```
{namespace}:{section}.{item}

範例:
- common:actions.save
- users:form.namePlaceholder
- validation:required
- users:messages.created
```

## 反模式

```tsx
// ❌ 硬編碼文字
<Button>Save</Button>

// ✅ 使用翻譯
<Button>{t('actions.save')}</Button>

// ❌ 串接翻譯
const text = t('hello') + ' ' + name;

// ✅ 使用插值
const text = t('greeting', { name });

// ❌ 在翻譯檔中放 HTML
"message": "<strong>Bold</strong> text"

// ✅ 使用 Trans 元件
<Trans i18nKey="message">
  <strong>Bold</strong> text
</Trans>

// ❌ 動態 key
t(`status.${status}`); // 無法追蹤

// ✅ 明確對應
const statusMap = {
  active: t('status.active'),
  inactive: t('status.inactive'),
};
statusMap[status];
```

## 檢查清單

- [ ] 所有使用者可見文字都有翻譯 key
- [ ] 使用命名空間組織翻譯檔
- [ ] Key 名稱有描述性且一致
- [ ] 表單驗證訊息有翻譯
- [ ] 日期/數字使用 Intl 格式化
- [ ] 有語言切換功能
- [ ] Suspense 處理載入狀態

## 相關技能

- [building-react-components](../building-react-components/SKILL.md) - 元件中使用 useTranslation
- [shadcn-ui](../shadcn-ui/SKILL.md) - 表單元件的標籤翻譯
- [testing-frontend](../testing-frontend/SKILL.md) - 測試多語系元件
