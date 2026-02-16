---
name: tanstack-query
description: TanStack Query (React Query) patterns for data fetching, caching, mutations, and server state management. Use when fetching API data, implementing CRUD operations, handling cache invalidation, or optimistic updates.
---

# TanStack Query Patterns

> 伺服器狀態管理與資料取得的最佳實踐

## Quick Reference

| 任務             | 參考                                 |
| ---------------- | ------------------------------------ |
| QueryClient 設定 | [本文件](#專案設定)                  |
| Query Hooks      | [本文件](#query-patterns)            |
| Mutations        | [本文件](#mutation-patterns)         |
| 樂觀更新         | [本文件](#樂觀更新-optimistic-update)|
| 無限滾動         | [本文件](#無限滾動)                  |
| 反模式           | [本文件](#反模式)                    |

---

## 核心概念

1. **Server State vs Client State** - 伺服器資料用 TanStack Query，UI 狀態用 Zustand
2. **Stale-While-Revalidate** - 先顯示快取資料，背景重新取得
3. **Query Keys** - 唯一識別每個查詢，用於快取和失效
4. **Mutations** - 處理資料建立、更新、刪除

### 狀態說明 (v5)

| 狀態 | 說明 |
|------|------|
| `isPending` | Query 尚未有資料（首次載入或 disabled） |
| `isFetching` | Query 正在執行中（包含背景重新取得） |
| `isLoading` | `isPending && isFetching`（首次載入中） |
| `isError` | Query 執行失敗 |
| `isSuccess` | Query 成功且有資料 |

```tsx
const { isPending, isFetching, isLoading, isError, isSuccess } = useQuery(options);

// isPending: 沒有快取資料
// isFetching: 正在取得資料（首次或背景更新）
// isLoading: 首次載入中（沒快取且正在取得）
```

## 專案設定

### QueryClient 配置

```tsx
// src/lib/queryClient.ts
import { QueryClient } from '@tanstack/react-query';

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5, // 5 分鐘
      gcTime: 1000 * 60 * 30, // 30 分鐘 (舊版叫 cacheTime)
      retry: 1,
      refetchOnWindowFocus: false,
    },
    mutations: {
      retry: 0,
    },
  },
});
```

### Provider 設定

```tsx
// src/main.tsx
import { QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';
import { queryClient } from './lib/queryClient';

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <RouterProvider router={router} />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  );
}
```

## API Client 設定

### Fetch Wrapper

```tsx
// src/api/client.ts
const API_BASE_URL = import.meta.env.VITE_API_URL;

interface RequestOptions extends RequestInit {
  params?: Record<string, string>;
}

async function apiClient<T>(
  endpoint: string,
  options: RequestOptions = {}
): Promise<T> {
  const { params, ...fetchOptions } = options;

  const url = new URL(`${API_BASE_URL}${endpoint}`);
  if (params) {
    Object.entries(params).forEach(([key, value]) => {
      url.searchParams.append(key, value);
    });
  }

  const response = await fetch(url.toString(), {
    ...fetchOptions,
    headers: {
      'Content-Type': 'application/json',
      ...fetchOptions.headers,
    },
  });

  if (!response.ok) {
    const error = await response.json().catch(() => ({}));
    throw new ApiError(response.status, error.message || 'Request failed');
  }

  return response.json();
}

class ApiError extends Error {
  constructor(
    public status: number,
    message: string
  ) {
    super(message);
    this.name = 'ApiError';
  }
}

export { apiClient, ApiError };
```

## Query Patterns

### Query Key Factory

```tsx
// src/api/queryKeys.ts
export const userKeys = {
  all: ['users'] as const,
  lists: () => [...userKeys.all, 'list'] as const,
  list: (filters: UserFilters) => [...userKeys.lists(), filters] as const,
  details: () => [...userKeys.all, 'detail'] as const,
  detail: (id: string) => [...userKeys.details(), id] as const,
};

export const postKeys = {
  all: ['posts'] as const,
  lists: () => [...postKeys.all, 'list'] as const,
  list: (filters: PostFilters) => [...postKeys.lists(), filters] as const,
  details: () => [...postKeys.all, 'detail'] as const,
  detail: (id: string) => [...postKeys.details(), id] as const,
  byUser: (userId: string) => [...postKeys.all, 'user', userId] as const,
};
```

### queryOptions Helper (推薦)

`queryOptions` 是 v5 新增的 helper，提供更好的類型安全和重用性：

```tsx
// src/api/endpoints/users.ts
import { queryOptions, useQuery, useQueryClient } from '@tanstack/react-query';
import { apiClient } from '../client';
import { userKeys } from '../queryKeys';

// Types
interface User {
  id: string;
  name: string;
  email: string;
}

// 使用 queryOptions 定義查詢配置
export const usersOptions = () =>
  queryOptions({
    queryKey: userKeys.lists(),
    queryFn: () => apiClient<User[]>('/api/users'),
  });

export const userOptions = (id: string) =>
  queryOptions({
    queryKey: userKeys.detail(id),
    queryFn: () => apiClient<User>(`/api/users/${id}`),
    enabled: !!id,
    staleTime: 1000 * 60 * 5,
  });

// 在元件中使用
export function useUsers() {
  return useQuery(usersOptions());
}

export function useUser(id: string) {
  return useQuery(userOptions(id));
}

// queryOptions 的優勢：可在多處重用
function UserListItem({ userId }: { userId: string }) {
  const queryClient = useQueryClient();

  // 預取
  const prefetch = () => queryClient.prefetchQuery(userOptions(userId));

  // 手動設定快取
  const updateCache = (newData: User) =>
    queryClient.setQueryData(userOptions(userId).queryKey, newData);

  return <div onMouseEnter={prefetch}>...</div>;
}
```

### 基本 Query Hook

```tsx
// 簡化版本（不使用 queryOptions）
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { apiClient } from '../client';
import { userKeys } from '../queryKeys';

interface CreateUserInput {
  name: string;
  email: string;
}

export function useUsers() {
  return useQuery({
    queryKey: userKeys.lists(),
    queryFn: () => apiClient<User[]>('/api/users'),
  });
}

export function useUser(id: string) {
  return useQuery({
    queryKey: userKeys.detail(id),
    queryFn: () => apiClient<User>(`/api/users/${id}`),
    enabled: !!id,
  });
}
```

### 帶參數的 Query

```tsx
interface UserFilters {
  search?: string;
  role?: string;
  page?: number;
}

export function useUsersWithFilters(filters: UserFilters) {
  return useQuery({
    queryKey: userKeys.list(filters),
    queryFn: () =>
      apiClient<User[]>('/api/users', {
        params: {
          ...(filters.search && { search: filters.search }),
          ...(filters.role && { role: filters.role }),
          ...(filters.page && { page: String(filters.page) }),
        },
      }),
    // v5: 使用 placeholderData 取代 keepPreviousData
    placeholderData: (previousData) => previousData,
  });
}

// 或使用內建 helper
import { keepPreviousData } from '@tanstack/react-query';

export function useUsersWithFiltersAlt(filters: UserFilters) {
  return useQuery({
    queryKey: userKeys.list(filters),
    queryFn: () => apiClient<User[]>('/api/users', { params: filters }),
    placeholderData: keepPreviousData, // 更簡潔的寫法
  });
}
```

## Mutation Patterns

### mutationOptions Helper (推薦)

與 `queryOptions` 類似，`mutationOptions` 提供類型安全的 mutation 配置：

```tsx
import { mutationOptions, useMutation, useQueryClient } from '@tanstack/react-query';
import { apiClient } from '../client';
import { userKeys } from '../queryKeys';

interface CreateUserInput {
  name: string;
  email: string;
}

// 定義 mutation 配置
export const createUserMutation = mutationOptions({
  mutationFn: (input: CreateUserInput) =>
    apiClient<User>('/api/users', {
      method: 'POST',
      body: JSON.stringify(input),
    }),
});

export const deleteUserMutation = mutationOptions({
  mutationFn: (id: string) =>
    apiClient<void>(`/api/users/${id}`, { method: 'DELETE' }),
});

// 在元件中使用，搭配 onSuccess 處理快取
export function useCreateUser() {
  const queryClient = useQueryClient();

  return useMutation({
    ...createUserMutation,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: userKeys.lists() });
    },
  });
}
```

### 基本 Mutation

```tsx
export function useCreateUser() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (input: CreateUserInput) =>
      apiClient<User>('/api/users', {
        method: 'POST',
        body: JSON.stringify(input),
      }),
    onSuccess: () => {
      // 成功後重新取得列表
      queryClient.invalidateQueries({ queryKey: userKeys.lists() });
    },
  });
}

export function useUpdateUser() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: ({ id, ...input }: UpdateUserInput & { id: string }) =>
      apiClient<User>(`/api/users/${id}`, {
        method: 'PUT',
        body: JSON.stringify(input),
      }),
    onSuccess: (data, variables) => {
      // 更新快取中的單一項目
      queryClient.setQueryData(userKeys.detail(variables.id), data);
      // 重新取得列表
      queryClient.invalidateQueries({ queryKey: userKeys.lists() });
    },
  });
}

export function useDeleteUser() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (id: string) =>
      apiClient<void>(`/api/users/${id}`, { method: 'DELETE' }),
    onSuccess: (_, id) => {
      // 從快取移除
      queryClient.removeQueries({ queryKey: userKeys.detail(id) });
      // 重新取得列表
      queryClient.invalidateQueries({ queryKey: userKeys.lists() });
    },
  });
}
```

### 樂觀更新 (Optimistic Update)

```tsx
export function useToggleFavorite() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (postId: string) =>
      apiClient<void>(`/api/posts/${postId}/favorite`, { method: 'POST' }),

    // 樂觀更新
    onMutate: async (postId) => {
      // 取消進行中的 queries
      await queryClient.cancelQueries({ queryKey: postKeys.detail(postId) });

      // 保存舊值
      const previousPost = queryClient.getQueryData<Post>(
        postKeys.detail(postId)
      );

      // 樂觀更新
      queryClient.setQueryData<Post>(postKeys.detail(postId), (old) =>
        old ? { ...old, isFavorite: !old.isFavorite } : old
      );

      return { previousPost };
    },

    // 錯誤時回滾
    onError: (err, postId, context) => {
      if (context?.previousPost) {
        queryClient.setQueryData(postKeys.detail(postId), context.previousPost);
      }
    },

    // 完成後重新取得確保一致性
    onSettled: (_, __, postId) => {
      queryClient.invalidateQueries({ queryKey: postKeys.detail(postId) });
    },
  });
}
```

## 元件中使用

### 完整範例

```tsx
import { useUsers, useCreateUser, useDeleteUser } from '@/api/endpoints/users';
import { toast } from 'sonner';

function UserManagement() {
  const { data: users, isLoading, error, refetch } = useUsers();

  const createUser = useCreateUser();
  const deleteUser = useDeleteUser();

  const handleCreate = async (input: CreateUserInput) => {
    try {
      await createUser.mutateAsync(input);
      toast.success('User created');
    } catch (error) {
      toast.error('Failed to create user');
    }
  };

  const handleDelete = async (id: string) => {
    try {
      await deleteUser.mutateAsync(id);
      toast.success('User deleted');
    } catch (error) {
      toast.error('Failed to delete user');
    }
  };

  // UI 狀態處理
  if (error) {
    return <ErrorState error={error} onRetry={refetch} />;
  }

  if (isLoading && !users) {
    return <LoadingState />;
  }

  if (!users?.length) {
    return <EmptyState message="No users yet" />;
  }

  return (
    <div>
      {users.map((user) => (
        <UserCard
          key={user.id}
          user={user}
          onDelete={() => handleDelete(user.id)}
          isDeleting={deleteUser.isPending}
        />
      ))}
    </div>
  );
}
```

## 進階模式

### 無限滾動

```tsx
import { useInfiniteQuery } from '@tanstack/react-query';

interface PaginatedResponse<T> {
  items: T[];
  nextCursor?: string;
}

export function useInfiniteUsers() {
  return useInfiniteQuery({
    queryKey: ['users', 'infinite'],
    queryFn: ({ pageParam }) =>
      apiClient<PaginatedResponse<User>>('/api/users', {
        params: pageParam ? { cursor: pageParam } : {},
      }),
    initialPageParam: undefined as string | undefined,
    getNextPageParam: (lastPage) => lastPage.nextCursor,
  });
}

// 使用
function UserList() {
  const { data, fetchNextPage, hasNextPage, isFetchingNextPage } =
    useInfiniteUsers();

  const users = data?.pages.flatMap((page) => page.items) ?? [];

  return (
    <div>
      {users.map((user) => (
        <UserCard key={user.id} user={user} />
      ))}
      {hasNextPage && (
        <Button onClick={() => fetchNextPage()} disabled={isFetchingNextPage}>
          {isFetchingNextPage ? 'Loading...' : 'Load More'}
        </Button>
      )}
    </div>
  );
}
```

### 預取資料

```tsx
// 在列表中預取詳情
function UserListItem({ user }: { user: User }) {
  const queryClient = useQueryClient();

  const prefetchUser = () => {
    queryClient.prefetchQuery({
      queryKey: userKeys.detail(user.id),
      queryFn: () => apiClient<User>(`/api/users/${user.id}`),
    });
  };

  return (
    <Link to={`/users/${user.id}`} onMouseEnter={prefetchUser}>
      {user.name}
    </Link>
  );
}
```

## 反模式

```tsx
// ❌ 在 queryKey 中使用不穩定的物件
useQuery({
  queryKey: ['users', { page, sort }], // 每次 render 新物件
});

// ✅ 使用 query key factory
useQuery({
  queryKey: userKeys.list({ page, sort }),
});

// ❌ 在元件中直接呼叫 API
useEffect(() => {
  fetch('/api/users').then(setUsers);
}, []);

// ✅ 使用 useQuery
const { data: users } = useUsers();

// ❌ 忘記處理 mutation 錯誤
createUser.mutate(input);

// ✅ 處理錯誤
createUser.mutate(input, {
  onError: (error) => toast.error(error.message),
});
```

## 檢查清單

- [ ] 使用 Query Key Factory 管理 keys
- [ ] 每個 mutation 都有 `onError` 處理
- [ ] 成功後正確 invalidate 相關 queries
- [ ] 使用 `enabled` 控制 query 執行條件
- [ ] 需要時實作樂觀更新
- [ ] UI 處理 loading/error/empty 狀態

## 相關技能

- [building-react-components](../building-react-components/SKILL.md) - 元件結構與狀態
- [shadcn-ui](../shadcn-ui/SKILL.md) - Toast 通知與 UI 元件
- [testing-frontend](../testing-frontend/SKILL.md) - 測試 queries 和 mutations
