---
name: testing-frontend
description: Frontend testing patterns with Vitest and React Testing Library. Use when writing unit tests, component tests, testing hooks, mocking APIs with MSW, or following TDD workflow.
---

# Frontend Testing Patterns

> Vitest + React Testing Library + MSW 前端測試最佳實踐

## Quick Reference

| 任務           | 參考                              |
| -------------- | --------------------------------- |
| 專案設定       | [本文件](#專案設定)               |
| Custom Render  | [本文件](#custom-render)          |
| Factory 模式   | [本文件](#factory-pattern)        |
| MSW Mock API   | [本文件](#msw-mock-service-worker)|
| 元件測試       | [本文件](#元件測試)               |
| Hook 測試      | [本文件](#hook-測試)              |
| 表單測試       | [本文件](#表單測試)               |
| 反模式         | [本文件](#反模式)                 |

---

## 核心原則

1. **TDD 流程** - 先寫失敗的測試，再實作
2. **測試行為而非實作** - 使用者如何與元件互動
3. **Factory Pattern** - 使用工廠函數建立測試資料
4. **避免過度 Mock** - 儘量使用真實實作

## 專案設定

### Vitest 配置

```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
    include: ['src/**/*.{test,spec}.{js,ts,jsx,tsx}'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      exclude: ['node_modules/', 'src/test/'],
    },
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
});
```

### 測試設定檔

```ts
// src/test/setup.ts
import '@testing-library/jest-dom/vitest';
import { cleanup } from '@testing-library/react';
import { afterEach, beforeAll, afterAll } from 'vitest';
import { server } from './mocks/server';

// 每個測試後清理
afterEach(() => {
  cleanup();
});

// MSW 設定
beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

## 測試工具

### Custom Render

```tsx
// src/test/utils.tsx
import { render, RenderOptions } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { BrowserRouter } from 'react-router-dom';
import { ReactElement } from 'react';

function createTestQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: {
        retry: false,
        gcTime: 0,
      },
    },
  });
}

interface CustomRenderOptions extends Omit<RenderOptions, 'wrapper'> {
  route?: string;
}

function customRender(ui: ReactElement, options: CustomRenderOptions = {}) {
  const { route = '/', ...renderOptions } = options;

  window.history.pushState({}, 'Test page', route);

  const queryClient = createTestQueryClient();

  function Wrapper({ children }: { children: React.ReactNode }) {
    return (
      <QueryClientProvider client={queryClient}>
        <BrowserRouter>{children}</BrowserRouter>
      </QueryClientProvider>
    );
  }

  return {
    ...render(ui, { wrapper: Wrapper, ...renderOptions }),
    queryClient,
  };
}

export * from '@testing-library/react';
export { customRender as render };
```

## Factory Pattern

### Props Factory

```ts
// src/test/factories/props.ts
import { ComponentProps } from 'react';
import { UserCard } from '@/components/UserCard';

export function getUserCardProps(
  overrides?: Partial<ComponentProps<typeof UserCard>>
): ComponentProps<typeof UserCard> {
  return {
    user: getMockUser(),
    onEdit: vi.fn(),
    onDelete: vi.fn(),
    ...overrides,
  };
}
```

### Data Factory

```ts
// src/test/factories/data.ts
interface User {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'user';
  createdAt: string;
}

export function getMockUser(overrides?: Partial<User>): User {
  return {
    id: crypto.randomUUID(),
    name: 'John Doe',
    email: 'john@example.com',
    role: 'user',
    createdAt: new Date().toISOString(),
    ...overrides,
  };
}

export function getMockUsers(count: number, overrides?: Partial<User>): User[] {
  return Array.from({ length: count }, (_, i) =>
    getMockUser({ id: `user-${i}`, name: `User ${i}`, ...overrides })
  );
}
```

## MSW (Mock Service Worker)

### Handler 設定

```ts
// src/test/mocks/handlers.ts
import { http, HttpResponse } from 'msw';
import { getMockUser, getMockUsers } from '../factories/data';

export const handlers = [
  // GET /api/users
  http.get('/api/users', () => {
    return HttpResponse.json(getMockUsers(5));
  }),

  // GET /api/users/:id
  http.get('/api/users/:id', ({ params }) => {
    return HttpResponse.json(getMockUser({ id: params.id as string }));
  }),

  // POST /api/users
  http.post('/api/users', async ({ request }) => {
    const body = await request.json();
    return HttpResponse.json(getMockUser(body as Partial<User>), {
      status: 201,
    });
  }),

  // DELETE /api/users/:id
  http.delete('/api/users/:id', () => {
    return new HttpResponse(null, { status: 204 });
  }),
];
```

### Server 設定

```ts
// src/test/mocks/server.ts
import { setupServer } from 'msw/node';
import { handlers } from './handlers';

export const server = setupServer(...handlers);
```

### 在測試中覆寫 Handler

```ts
import { http, HttpResponse } from 'msw';
import { server } from '@/test/mocks/server';

it('should show error when API fails', async () => {
  // 覆寫為錯誤回應
  server.use(
    http.get('/api/users', () => {
      return HttpResponse.json(
        { message: 'Internal Server Error' },
        { status: 500 }
      );
    })
  );

  render(<UserList />);

  await waitFor(() => {
    expect(screen.getByText(/something went wrong/i)).toBeInTheDocument();
  });
});
```

## 元件測試

### 基本結構

```tsx
// src/components/UserCard.test.tsx
import { render, screen } from '@/test/utils';
import { userEvent } from '@testing-library/user-event';
import { UserCard } from './UserCard';
import { getUserCardProps } from '@/test/factories/props';

describe('UserCard', () => {
  it('should render user information', () => {
    const props = getUserCardProps({
      user: { id: '1', name: 'Alice', email: 'alice@example.com', role: 'admin' },
    });

    render(<UserCard {...props} />);

    expect(screen.getByText('Alice')).toBeInTheDocument();
    expect(screen.getByText('alice@example.com')).toBeInTheDocument();
  });

  it('should call onEdit when edit button is clicked', async () => {
    const user = userEvent.setup();
    const props = getUserCardProps();

    render(<UserCard {...props} />);

    await user.click(screen.getByRole('button', { name: /edit/i }));

    expect(props.onEdit).toHaveBeenCalledWith(props.user);
  });

  it('should call onDelete when delete button is clicked', async () => {
    const user = userEvent.setup();
    const props = getUserCardProps();

    render(<UserCard {...props} />);

    await user.click(screen.getByRole('button', { name: /delete/i }));

    expect(props.onDelete).toHaveBeenCalledWith(props.user.id);
  });
});
```

### 測試 UI 狀態

```tsx
describe('UserList', () => {
  it('should show loading state', () => {
    render(<UserList />);

    expect(screen.getByText(/loading/i)).toBeInTheDocument();
  });

  it('should show users when loaded', async () => {
    render(<UserList />);

    await waitFor(() => {
      expect(screen.getByText('User 0')).toBeInTheDocument();
    });

    expect(screen.getAllByRole('listitem')).toHaveLength(5);
  });

  it('should show empty state when no users', async () => {
    server.use(
      http.get('/api/users', () => {
        return HttpResponse.json([]);
      })
    );

    render(<UserList />);

    await waitFor(() => {
      expect(screen.getByText(/no users/i)).toBeInTheDocument();
    });
  });

  it('should show error state when request fails', async () => {
    server.use(
      http.get('/api/users', () => {
        return HttpResponse.json({ message: 'Error' }, { status: 500 });
      })
    );

    render(<UserList />);

    await waitFor(() => {
      expect(screen.getByText(/error/i)).toBeInTheDocument();
    });

    expect(screen.getByRole('button', { name: /retry/i })).toBeInTheDocument();
  });
});
```

## Hook 測試

```tsx
// src/hooks/useToggle.test.ts
import { renderHook, act } from '@testing-library/react';
import { useToggle } from './useToggle';

describe('useToggle', () => {
  it('should initialize with false by default', () => {
    const { result } = renderHook(() => useToggle());

    expect(result.current.value).toBe(false);
  });

  it('should initialize with provided value', () => {
    const { result } = renderHook(() => useToggle(true));

    expect(result.current.value).toBe(true);
  });

  it('should toggle value', () => {
    const { result } = renderHook(() => useToggle());

    act(() => {
      result.current.toggle();
    });

    expect(result.current.value).toBe(true);

    act(() => {
      result.current.toggle();
    });

    expect(result.current.value).toBe(false);
  });

  it('should set true', () => {
    const { result } = renderHook(() => useToggle(false));

    act(() => {
      result.current.setTrue();
    });

    expect(result.current.value).toBe(true);
  });
});
```

## 表單測試

```tsx
describe('LoginForm', () => {
  it('should show validation errors', async () => {
    const user = userEvent.setup();

    render(<LoginForm onSubmit={vi.fn()} />);

    await user.click(screen.getByRole('button', { name: /submit/i }));

    expect(screen.getByText(/email is required/i)).toBeInTheDocument();
    expect(screen.getByText(/password is required/i)).toBeInTheDocument();
  });

  it('should submit form with valid data', async () => {
    const user = userEvent.setup();
    const onSubmit = vi.fn();

    render(<LoginForm onSubmit={onSubmit} />);

    await user.type(screen.getByLabelText(/email/i), 'test@example.com');
    await user.type(screen.getByLabelText(/password/i), 'password123');
    await user.click(screen.getByRole('button', { name: /submit/i }));

    await waitFor(() => {
      expect(onSubmit).toHaveBeenCalledWith({
        email: 'test@example.com',
        password: 'password123',
      });
    });
  });

  it('should disable button while submitting', async () => {
    const user = userEvent.setup();
    const onSubmit = vi.fn(() => new Promise((r) => setTimeout(r, 100)));

    render(<LoginForm onSubmit={onSubmit} />);

    await user.type(screen.getByLabelText(/email/i), 'test@example.com');
    await user.type(screen.getByLabelText(/password/i), 'password123');
    await user.click(screen.getByRole('button', { name: /submit/i }));

    expect(screen.getByRole('button', { name: /submit/i })).toBeDisabled();
  });
});
```

## Query 選擇器優先順序

```
1. getByRole       - 最接近使用者互動方式
2. getByLabelText  - 表單元素
3. getByPlaceholderText
4. getByText       - 非互動元素
5. getByTestId     - 最後手段
```

```tsx
// ✅ 優先使用 role
screen.getByRole('button', { name: /submit/i });
screen.getByRole('textbox', { name: /email/i });
screen.getByRole('heading', { level: 1 });

// ✅ 表單使用 label
screen.getByLabelText(/password/i);

// ⚠️ 盡量避免
screen.getByTestId('submit-button');
```

## 反模式

```tsx
// ❌ 測試實作細節
expect(component.state.isLoading).toBe(true);

// ✅ 測試使用者看到的
expect(screen.getByText(/loading/i)).toBeInTheDocument();

// ❌ 使用 container.querySelector
const button = container.querySelector('.btn-primary');

// ✅ 使用 Testing Library queries
const button = screen.getByRole('button', { name: /submit/i });

// ❌ 不等待非同步操作
render(<AsyncComponent />);
expect(screen.getByText('Data')).toBeInTheDocument(); // 可能失敗

// ✅ 使用 waitFor
render(<AsyncComponent />);
await waitFor(() => {
  expect(screen.getByText('Data')).toBeInTheDocument();
});

// ❌ 每個測試重複 mock 設定
beforeEach(() => {
  vi.mock('./api', () => ({ ... })); // 不會生效
});

// ✅ 使用 MSW 在測試中覆寫
server.use(http.get('/api/data', () => HttpResponse.json([])));
```

## 檢查清單

- [ ] 使用 Factory 建立測試資料
- [ ] 使用 MSW mock API
- [ ] 測試 Loading / Error / Empty / Success 狀態
- [ ] 使用 userEvent 而非 fireEvent
- [ ] 使用適當的 query 選擇器 (優先 role)
- [ ] 非同步操作使用 waitFor
- [ ] 每個測試獨立，不依賴順序

## 執行測試

```bash
# 執行所有測試
yarn test

# Watch 模式
yarn test -- --watch

# 覆蓋率報告
yarn test -- --coverage

# 執行特定檔案
yarn test -- UserCard.test.tsx

# UI 模式
yarn test -- --ui
```

## 相關技能

- [building-react-components](../building-react-components/SKILL.md) - 元件結構影響測試方式
- [tanstack-query](../tanstack-query/SKILL.md) - 測試 Query 和 Mutation
- [testing-backend-code](../testing-backend-code/SKILL.md) - 前後端測試策略一致性
