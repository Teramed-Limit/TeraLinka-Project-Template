# Pre-Commit Checklist

Front-end developer 參考文件：提交前品質檢查清單。

---

## TypeScript

- [ ] No `any` types (use `unknown` if needed)
- [ ] Interface for all props (not `type` unless union/intersection)
- [ ] Proper return types on hooks
- [ ] Strict mode compliant

---

## Components

- [ ] Function declaration (not arrow function)
- [ ] Accepts `className` prop
- [ ] Uses `cn()` for class merging
- [ ] Single responsibility
- [ ] Event handlers prefixed with `handle`

---

## Data Fetching

- [ ] Query Key Factory pattern used
- [ ] `enabled` option for conditional queries
- [ ] Cache invalidation after mutations
- [ ] `onError` with toast notification
- [ ] Loading state only when no data

---

## UI States

- [ ] Error state with retry button (checked FIRST)
- [ ] Loading state (only when no existing data)
- [ ] Empty state for lists
- [ ] Button disabled during mutation
- [ ] Button shows loading state

---

## i18n

- [ ] All user-visible text uses translation keys
- [ ] Keys exist in both `en` and `zh-TW` files
- [ ] Form validation messages translated
- [ ] Using appropriate namespace

---

## Accessibility

- [ ] Labels linked to inputs (htmlFor/id)
- [ ] Error messages use aria-describedby
- [ ] Focus management after actions
- [ ] Keyboard navigation works

---

## Testing

- [ ] Test file created alongside component
- [ ] Loading/error/empty/success states tested
- [ ] MSW handlers for API mocking
- [ ] Form validation tested

---

## Data Tables (TanStack Table)

- [ ] Columns defined outside component or with `useMemo`
- [ ] Use `getSortedRowModel` for client-side sorting
- [ ] Use `getFilteredRowModel` for client-side filtering
- [ ] Use `getPaginationRowModel` for client-side pagination
- [ ] Server-side: set `manualPagination`/`manualSorting`/`manualFiltering`
- [ ] Empty state handled in table body
- [ ] Integrated with Shadcn Table components
- [ ] Column headers use i18n translation keys
