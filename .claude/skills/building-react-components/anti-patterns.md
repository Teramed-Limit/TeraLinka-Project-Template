# React Patterns - Anti-Patterns

> 常見錯誤與正確修正方式

## Hook 使用錯誤

### 在條件式中使用 Hook

```tsx
// ❌ 錯誤：違反 Hook 規則
function UserProfile({ userId }: { userId?: string }) {
  if (!userId) {
    return <div>No user selected</div>;
  }

  const { data } = useUser(userId); // Hook 在條件式之後！
  return <div>{data?.name}</div>;
}

// ✅ 正確：Hook 在頂層，條件式在後面
function UserProfile({ userId }: { userId?: string }) {
  const { data } = useUser(userId ?? '');

  if (!userId) {
    return <div>No user selected</div>;
  }

  return <div>{data?.name}</div>;
}
```

### 遺漏 useEffect 相依陣列

```tsx
// ❌ 錯誤：每次 render 都執行
useEffect(() => {
  fetchData();
}); // 沒有相依陣列！

// ❌ 錯誤：遺漏相依項
useEffect(() => {
  fetchData(userId);
}, []); // userId 改變時不會重新執行

// ✅ 正確：完整的相依陣列
useEffect(() => {
  fetchData(userId);
}, [userId]);
```

---

## State 更新錯誤

### 直接修改 State

```tsx
// ❌ 錯誤：直接修改陣列
const handleAdd = () => {
  items.push(newItem);
  setItems(items); // 同一個參考，不會觸發重渲染
};

// ✅ 正確：不可變更新
const handleAdd = () => {
  setItems([...items, newItem]);
};

// ❌ 錯誤：直接修改物件
const handleUpdate = () => {
  user.name = 'New Name';
  setUser(user);
};

// ✅ 正確：建立新物件
const handleUpdate = () => {
  setUser({ ...user, name: 'New Name' });
};
```

### 過度使用 useEffect

```tsx
// ❌ 錯誤：用 useEffect 計算衍生值
const [firstName, setFirstName] = useState('');
const [lastName, setLastName] = useState('');
const [fullName, setFullName] = useState('');

useEffect(() => {
  setFullName(`${firstName} ${lastName}`);
}, [firstName, lastName]);

// ✅ 正確：直接計算
const [firstName, setFirstName] = useState('');
const [lastName, setLastName] = useState('');
const fullName = `${firstName} ${lastName}`;

// 如果計算成本高，使用 useMemo
const fullName = useMemo(
  () => `${firstName} ${lastName}`,
  [firstName, lastName]
);
```

---

## 元件設計錯誤

### Props Drilling

```tsx
// ❌ 錯誤：層層傳遞 props
function App() {
  const [user, setUser] = useState<User | null>(null);
  return <Layout user={user} setUser={setUser} />;
}

function Layout({ user, setUser }) {
  return <Header user={user} setUser={setUser} />;
}

function Header({ user, setUser }) {
  return <UserMenu user={user} setUser={setUser} />;
}

// ✅ 正確：使用 Zustand 或 Context
// stores/useUserStore.ts
const useUserStore = create<UserState>()((set) => ({
  user: null,
  setUser: (user) => set({ user }),
}));

// 元件直接使用
function UserMenu() {
  const { user, setUser } = useUserStore();
  // ...
}
```

### 過大的元件

```tsx
// ❌ 錯誤：一個元件做太多事
function UserDashboard() {
  // 數百行的程式碼...
  // 用戶資料、統計圖表、設定表單、通知列表全部混在一起
}

// ✅ 正確：拆分為多個單一職責元件
function UserDashboard() {
  return (
    <div className="grid gap-6">
      <UserStats />
      <UserActivity />
      <UserSettings />
      <UserNotifications />
    </div>
  );
}
```

---

## 效能問題

### 不必要的重渲染

```tsx
// ❌ 錯誤：每次 render 建立新的物件/函數
function Parent() {
  return (
    <Child
      style={{ padding: 20 }} // 每次都是新物件
      onClick={() => console.log('click')} // 每次都是新函數
    />
  );
}

// ✅ 正確：使用 useMemo/useCallback 或提升到元件外
const childStyle = { padding: 20 }; // 移到元件外

function Parent() {
  const handleClick = useCallback(() => {
    console.log('click');
  }, []);

  return <Child style={childStyle} onClick={handleClick} />;
}
```

### 過度使用 useMemo/useCallback

```tsx
// ❌ 錯誤：對簡單計算使用 useMemo
const formattedName = useMemo(() => name.toUpperCase(), [name]);

// ✅ 正確：簡單計算直接寫
const formattedName = name.toUpperCase();

// ✅ 正確：只對複雜計算使用 useMemo
const sortedItems = useMemo(
  () => items.sort((a, b) => a.date - b.date),
  [items]
);
```

---

## UI 狀態處理錯誤

### 錯誤的狀態順序

```tsx
// ❌ 錯誤：Loading 優先，但資料存在時不該顯示
if (isLoading) return <LoadingState />;
if (error) return <ErrorState error={error} />;
if (!data?.length) return <EmptyState />;

// ✅ 正確：Error 優先，Loading 只在沒資料時
if (error) return <ErrorState error={error} onRetry={refetch} />;
if (isLoading && !data) return <LoadingState />;
if (!data?.length) return <EmptyState />;
```

### 遺漏 Empty State

```tsx
// ❌ 錯誤：沒有處理空資料
function UserList() {
  const { data } = useUsers();
  return (
    <ul>
      {data?.map((user) => <li key={user.id}>{user.name}</li>)}
    </ul>
  ); // 空陣列時什麼都不顯示
}

// ✅ 正確：提供 Empty State
function UserList() {
  const { data } = useUsers();

  if (!data?.length) {
    return <EmptyState message="No users found" />;
  }

  return (
    <ul>
      {data.map((user) => <li key={user.id}>{user.name}</li>)}
    </ul>
  );
}
```

---

## Mutation 錯誤

### 遺漏錯誤處理

```tsx
// ❌ 錯誤：沒有 onError
const { mutate } = useMutation({
  mutationFn: createUser,
  onSuccess: () => toast.success('Created'),
});

// ✅ 正確：完整的錯誤處理
const { mutate, isPending } = useMutation({
  mutationFn: createUser,
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['users'] });
    toast.success('User created');
  },
  onError: (error) => {
    toast.error(error.message || 'Failed to create user');
  },
});
```

### 按鈕沒有 disabled 狀態

```tsx
// ❌ 錯誤：可以重複點擊
<Button onClick={() => mutate(data)}>Submit</Button>

// ✅ 正確：提交中禁用按鈕
<Button onClick={() => mutate(data)} disabled={isPending}>
  {isPending ? 'Submitting...' : 'Submit'}
</Button>
```

---

## 快速檢查表

| 問題 | 修正方式 |
| --- | --- |
| Hook 在條件式中 | 移到元件頂層 |
| 直接修改 state | 使用不可變更新 |
| useEffect 做計算 | 直接計算或 useMemo |
| Props drilling | 使用 Zustand |
| 每次 render 新函數 | useCallback |
| Loading 優先於 Error | Error → Loading → Empty → Success |
| Mutation 無錯誤處理 | 加 onError + toast |
