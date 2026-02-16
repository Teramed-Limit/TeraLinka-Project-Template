# UI State Patterns Reference

Front-end developer 參考文件：UI 狀態處理與元件模式。

---

## UI State Handling (Mandatory Order)

**必須按此順序處理狀態：**

```tsx
function UserList() {
  const { data, isLoading, error, refetch } = useUsers();

  // 1. Error state FIRST
  if (error) {
    return <ErrorState error={error} onRetry={refetch} />;
  }

  // 2. Loading ONLY when no data
  if (isLoading && !data) {
    return <LoadingState />;
  }

  // 3. Empty state for lists
  if (!data?.length) {
    return <EmptyState message={t("users:empty.title")} />;
  }

  // 4. Success - render content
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

## Mutation Button Pattern

```tsx
const createUser = useCreateUser();

const handleSubmit = async (data: CreateUserInput) => {
  try {
    await createUser.mutateAsync(data);
    toast.success(t("users:messages.created"));
  } catch (error) {
    toast.error(t("common:messages.errorOccurred"));
  }
};

<Button
  onClick={form.handleSubmit(handleSubmit)}
  disabled={!form.formState.isValid || createUser.isPending}
  loading={createUser.isPending}
>
  {t("common:actions.save")}
</Button>;
```

---

## Component Template (Standard)

```tsx
import { cn } from "@/lib/utils";
import { useTranslation } from "react-i18next";

interface UserCardProps {
  user: User;
  onEdit?: (user: User) => void;
  className?: string;
}

function UserCard({ user, onEdit, className }: UserCardProps) {
  const { t } = useTranslation("users");

  const handleEdit = () => {
    onEdit?.(user);
  };

  return (
    <div className={cn("rounded-lg border p-4", className)}>
      <h3 className="font-medium">{user.name}</h3>
      <p className="text-muted-foreground">{user.email}</p>
      <Button variant="outline" size="sm" onClick={handleEdit}>
        {t("common:actions.edit")}
      </Button>
    </div>
  );
}

export { UserCard };
export type { UserCardProps };
```

---

## Form with Validation

```tsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const userSchema = z.object({
  name: z
    .string()
    .min(1, t("validation:required", { field: t("users:form.name") })),
  email: z.string().email(t("validation:email")),
});

type UserFormData = z.infer<typeof userSchema>;

function UserForm({ onSubmit }: { onSubmit: (data: UserFormData) => void }) {
  const { t } = useTranslation(["users", "validation"]);

  const form = useForm<UserFormData>({
    resolver: zodResolver(userSchema),
    defaultValues: { name: "", email: "" },
  });

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-4">
        <FormField
          control={form.control}
          name="name"
          render={({ field }) => (
            <FormItem>
              <FormLabel>{t("users:form.name")}</FormLabel>
              <FormControl>
                <Input
                  placeholder={t("users:form.namePlaceholder")}
                  {...field}
                />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />
        {/* ... more fields */}
      </form>
    </Form>
  );
}
```

---

## Query Key Factory Pattern

```tsx
// api/queryKeys.ts
export const userKeys = {
  all: ["users"] as const,
  lists: () => [...userKeys.all, "list"] as const,
  list: (filters: UserFilters) => [...userKeys.lists(), filters] as const,
  details: () => [...userKeys.all, "detail"] as const,
  detail: (id: string) => [...userKeys.details(), id] as const,
};

// Query Hook
export function useUsers() {
  return useQuery({
    queryKey: userKeys.lists(),
    queryFn: () => apiClient<User[]>("/api/users"),
  });
}

// Mutation Hook
export function useCreateUser() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (input: CreateUserInput) =>
      apiClient<User>("/api/users", {
        method: "POST",
        body: JSON.stringify(input),
      }),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: userKeys.lists() });
    },
  });
}
```

---

## Error Boundary

```tsx
import { ErrorBoundary, FallbackProps } from "react-error-boundary";

function ErrorFallback({ error, resetErrorBoundary }: FallbackProps) {
  const { t } = useTranslation();

  return (
    <div className="flex flex-col items-center justify-center p-8">
      <h2 className="text-lg font-semibold">
        {t("common:messages.errorOccurred")}
      </h2>
      <p className="text-muted-foreground">{error.message}</p>
      <Button onClick={resetErrorBoundary} className="mt-4">
        {t("common:actions.retry")}
      </Button>
    </div>
  );
}

// Usage - wrap risky components
function App() {
  return (
    <ErrorBoundary FallbackComponent={ErrorFallback}>
      <RouterProvider router={router} />
    </ErrorBoundary>
  );
}
```

---

## React Router Integration

```tsx
import {
  Navigate,
  useParams,
  useLocation,
  useNavigate,
} from "react-router-dom";

// Protected Route
function ProtectedRoute({ children }: { children: React.ReactNode }) {
  const { user } = useAuthStore();
  const location = useLocation();

  if (!user) {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  return children;
}

// URL Parameters with Type Safety
function UserDetailPage() {
  const { userId } = useParams<{ userId: string }>();
  const navigate = useNavigate();

  const { data: user, isLoading, error, refetch } = useUser(userId!);

  if (error) return <ErrorState error={error} onRetry={refetch} />;
  if (isLoading && !user) return <LoadingState />;
  if (!user) return <NotFoundState />;

  return <UserDetail user={user} onBack={() => navigate(-1)} />;
}
```

---

## Performance Guidelines

```tsx
// Use React.memo for expensive renders with stable props
const UserCard = memo(function UserCard({ user, onEdit }: UserCardProps) {
  // ...
});

// Use useMemo for expensive computations
const sortedUsers = useMemo(
  () => users.slice().sort((a, b) => a.name.localeCompare(b.name)),
  [users]
);

// Use useCallback for callbacks passed to memoized children
const handleEdit = useCallback((user: User) => {
  setSelectedUser(user);
  setDialogOpen(true);
}, []);

// Avoid premature optimization
// DON'T memo everything - only when you see performance issues
// DON'T use useCallback for callbacks not passed to children
```

---

## Accessibility Patterns

```tsx
// Labels linked to inputs
<label htmlFor="email">Email</label>
<input id="email" type="email" aria-describedby="email-error" />
{error && <p id="email-error" role="alert">{error}</p>}

// Keyboard navigation
<button
  onClick={handleClick}
  onKeyDown={(e) => e.key === 'Enter' && handleClick()}
>
  Submit
</button>

// Focus management after actions
const inputRef = useRef<HTMLInputElement>(null);
useEffect(() => {
  if (isOpen) {
    inputRef.current?.focus();
  }
}, [isOpen]);

// ARIA attributes for dynamic content
<div aria-live="polite" aria-busy={isLoading}>
  {isLoading ? 'Loading...' : content}
</div>

// Screen reader only text
<span className="sr-only">Close dialog</span>
```

---

## Server-Side Paginated Table

```tsx
function UsersTable() {
  const { t } = useTranslation("users");
  const [pagination, setPagination] = useState<PaginationState>({
    pageIndex: 0,
    pageSize: 10,
  });

  const { data, isLoading, error, refetch } = useQuery({
    queryKey: userKeys.list({ page: pagination.pageIndex, size: pagination.pageSize }),
    queryFn: () => fetchUsers(pagination),
  });

  const columns = useMemo<ColumnDef<User>[]>(
    () => [
      { accessorKey: "name", header: t("table.name") },
      { accessorKey: "email", header: t("table.email") },
      {
        id: "actions",
        header: t("table.actions"),
        cell: ({ row }) => <ActionButtons user={row.original} />,
      },
    ],
    [t]
  );

  const table = useReactTable({
    data: data?.items ?? [],
    columns,
    pageCount: data?.totalPages ?? -1,
    state: { pagination },
    onPaginationChange: setPagination,
    getCoreRowModel: getCoreRowModel(),
    manualPagination: true,
  });

  if (error) return <ErrorState error={error} onRetry={refetch} />;
  if (isLoading && !data) return <LoadingState />;

  return <DataTable table={table} />;
}
```
