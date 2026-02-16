---
name: tanstack-table
description: TanStack Table (React Table) patterns for building data tables with sorting, filtering, pagination, and row selection. Use when creating data grids, implementing table features, or working with useReactTable hook.
---

# TanStack Table Patterns

> Headless UI 資料表格的最佳實踐

## Quick Reference

| 任務              | 參考                         |
| ----------------- | ---------------------------- |
| 基本設定          | [本文件](#基本設定)          |
| Column 定義       | [本文件](#column-定義)       |
| 排序功能          | [本文件](#排序-sorting)      |
| 篩選功能          | [本文件](#篩選-filtering)    |
| 分頁功能          | [本文件](#分頁-pagination)   |
| Row Selection     | [本文件](#row-selection)     |
| Column Visibility | [本文件](#column-visibility) |
| Row Expansion     | [本文件](#row-expansion)     |
| 與 Shadcn 整合    | [本文件](#與-shadcn-ui-整合) |
| 反模式            | [本文件](#反模式)            |

---

## 核心概念

1. **Headless UI** - 只提供邏輯，不提供樣式，完全自訂 UI
2. **Column Definitions** - 定義欄位的結構、存取器和渲染方式
3. **Row Models** - 處理排序、篩選、分頁等資料轉換
4. **Controlled State** - 使用 React state 控制表格狀態

## 基本設定

### 安裝

```bash
yarn add @tanstack/react-table
```

### 基本 Table Hook

```tsx
import {
  useReactTable,
  getCoreRowModel,
  flexRender,
  ColumnDef,
} from "@tanstack/react-table";

interface User {
  id: string;
  name: string;
  email: string;
  role: string;
}

const columns: ColumnDef<User>[] = [
  {
    accessorKey: "name",
    header: "Name",
  },
  {
    accessorKey: "email",
    header: "Email",
  },
  {
    accessorKey: "role",
    header: "Role",
  },
];

function UserTable({ data }: { data: User[] }) {
  const table = useReactTable({
    data,
    columns,
    getCoreRowModel: getCoreRowModel(),
  });

  return (
    <table>
      <thead>
        {table.getHeaderGroups().map((headerGroup) => (
          <tr key={headerGroup.id}>
            {headerGroup.headers.map((header) => (
              <th key={header.id}>
                {flexRender(
                  header.column.columnDef.header,
                  header.getContext()
                )}
              </th>
            ))}
          </tr>
        ))}
      </thead>
      <tbody>
        {table.getRowModel().rows.map((row) => (
          <tr key={row.id}>
            {row.getVisibleCells().map((cell) => (
              <td key={cell.id}>
                {flexRender(cell.column.columnDef.cell, cell.getContext())}
              </td>
            ))}
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

## Column 定義

### 基本欄位

```tsx
const columns: ColumnDef<User>[] = [
  // 使用 accessorKey (直接存取屬性)
  {
    accessorKey: "name",
    header: "Name",
    cell: (info) => info.getValue(),
  },

  // 使用 accessorFn (自訂存取邏輯)
  {
    accessorFn: (row) => `${row.firstName} ${row.lastName}`,
    id: "fullName",
    header: "Full Name",
  },

  // 自訂 header 和 cell 渲染
  {
    accessorKey: "status",
    header: () => <span className="font-bold">Status</span>,
    cell: ({ getValue }) => {
      const status = getValue<string>();
      return (
        <Badge variant={status === "active" ? "success" : "secondary"}>
          {status}
        </Badge>
      );
    },
  },

  // Action 欄位 (無資料存取)
  {
    id: "actions",
    header: "Actions",
    cell: ({ row }) => (
      <Button onClick={() => handleEdit(row.original)}>Edit</Button>
    ),
  },
];
```

### Column Helper (推薦)

```tsx
import { createColumnHelper } from "@tanstack/react-table";

const columnHelper = createColumnHelper<User>();

const columns = [
  columnHelper.accessor("name", {
    header: "Name",
    cell: (info) => info.getValue(),
  }),
  columnHelper.accessor("email", {
    header: "Email",
  }),
  columnHelper.accessor((row) => row.role, {
    id: "role",
    header: "Role",
  }),
  columnHelper.display({
    id: "actions",
    header: "Actions",
    cell: ({ row }) => <ActionButtons user={row.original} />,
  }),
];
```

## 排序 (Sorting)

```tsx
import { getSortedRowModel, SortingState } from "@tanstack/react-table";

function SortableTable({ data }: { data: User[] }) {
  const [sorting, setSorting] = useState<SortingState>([]);

  const table = useReactTable({
    data,
    columns,
    state: { sorting },
    onSortingChange: setSorting,
    getCoreRowModel: getCoreRowModel(),
    getSortedRowModel: getSortedRowModel(),
  });

  return (
    <table>
      <thead>
        {table.getHeaderGroups().map((headerGroup) => (
          <tr key={headerGroup.id}>
            {headerGroup.headers.map((header) => (
              <th
                key={header.id}
                onClick={header.column.getToggleSortingHandler()}
                className={header.column.getCanSort() ? "cursor-pointer" : ""}
              >
                {flexRender(
                  header.column.columnDef.header,
                  header.getContext()
                )}
                {{
                  asc: " ↑",
                  desc: " ↓",
                }[header.column.getIsSorted() as string] ?? null}
              </th>
            ))}
          </tr>
        ))}
      </thead>
      {/* tbody... */}
    </table>
  );
}
```

## 篩選 (Filtering)

### 全域篩選

```tsx
import { getFilteredRowModel } from "@tanstack/react-table";

function FilterableTable({ data }: { data: User[] }) {
  const [globalFilter, setGlobalFilter] = useState("");

  const table = useReactTable({
    data,
    columns,
    state: { globalFilter },
    onGlobalFilterChange: setGlobalFilter,
    getCoreRowModel: getCoreRowModel(),
    getFilteredRowModel: getFilteredRowModel(),
  });

  return (
    <div>
      <Input
        value={globalFilter}
        onChange={(e) => setGlobalFilter(e.target.value)}
        placeholder="Search..."
      />
      {/* table... */}
    </div>
  );
}
```

### 欄位篩選

```tsx
import { ColumnFiltersState } from "@tanstack/react-table";

function ColumnFilterTable({ data }: { data: User[] }) {
  const [columnFilters, setColumnFilters] = useState<ColumnFiltersState>([]);

  const table = useReactTable({
    data,
    columns,
    state: { columnFilters },
    onColumnFiltersChange: setColumnFilters,
    getCoreRowModel: getCoreRowModel(),
    getFilteredRowModel: getFilteredRowModel(),
  });

  // 欄位篩選輸入
  const nameColumn = table.getColumn("name");

  return (
    <div>
      <Input
        value={(nameColumn?.getFilterValue() as string) ?? ""}
        onChange={(e) => nameColumn?.setFilterValue(e.target.value)}
        placeholder="Filter by name..."
      />
      {/* table... */}
    </div>
  );
}
```

## 分頁 (Pagination)

```tsx
import { getPaginationRowModel, PaginationState } from "@tanstack/react-table";

function PaginatedTable({ data }: { data: User[] }) {
  const [pagination, setPagination] = useState<PaginationState>({
    pageIndex: 0,
    pageSize: 10,
  });

  const table = useReactTable({
    data,
    columns,
    state: { pagination },
    onPaginationChange: setPagination,
    getCoreRowModel: getCoreRowModel(),
    getPaginationRowModel: getPaginationRowModel(),
  });

  return (
    <div>
      {/* table... */}
      <div className="flex items-center gap-2">
        <Button
          onClick={() => table.firstPage()}
          disabled={!table.getCanPreviousPage()}
        >
          {"<<"}
        </Button>
        <Button
          onClick={() => table.previousPage()}
          disabled={!table.getCanPreviousPage()}
        >
          {"<"}
        </Button>
        <span>
          Page {table.getState().pagination.pageIndex + 1} of{" "}
          {table.getPageCount()}
        </span>
        <Button
          onClick={() => table.nextPage()}
          disabled={!table.getCanNextPage()}
        >
          {">"}
        </Button>
        <Button
          onClick={() => table.lastPage()}
          disabled={!table.getCanNextPage()}
        >
          {">>"}
        </Button>
        <Select
          value={String(pagination.pageSize)}
          onValueChange={(value) => table.setPageSize(Number(value))}
        >
          {[10, 20, 50, 100].map((size) => (
            <SelectItem key={size} value={String(size)}>
              Show {size}
            </SelectItem>
          ))}
        </Select>
      </div>
    </div>
  );
}
```

## Row Selection

```tsx
import { RowSelectionState } from "@tanstack/react-table";

function SelectableTable({ data }: { data: User[] }) {
  const [rowSelection, setRowSelection] = useState<RowSelectionState>({});

  const columns: ColumnDef<User>[] = [
    {
      id: "select",
      header: ({ table }) => (
        <Checkbox
          checked={table.getIsAllRowsSelected()}
          indeterminate={table.getIsSomeRowsSelected()}
          onChange={table.getToggleAllRowsSelectedHandler()}
        />
      ),
      cell: ({ row }) => (
        <Checkbox
          checked={row.getIsSelected()}
          disabled={!row.getCanSelect()}
          onChange={row.getToggleSelectedHandler()}
        />
      ),
    },
    // ...other columns
  ];

  const table = useReactTable({
    data,
    columns,
    state: { rowSelection },
    enableRowSelection: true,
    onRowSelectionChange: setRowSelection,
    getCoreRowModel: getCoreRowModel(),
  });

  // 取得選中的資料
  const selectedRows = table.getFilteredSelectedRowModel().rows;
  const selectedData = selectedRows.map((row) => row.original);

  return (
    <div>
      <p>{Object.keys(rowSelection).length} rows selected</p>
      {/* table... */}
    </div>
  );
}
```

## Column Visibility

```tsx
import { VisibilityState } from "@tanstack/react-table";

function TableWithColumnVisibility({ data }: { data: User[] }) {
  const [columnVisibility, setColumnVisibility] = useState<VisibilityState>({});

  const table = useReactTable({
    data,
    columns,
    state: { columnVisibility },
    onColumnVisibilityChange: setColumnVisibility,
    getCoreRowModel: getCoreRowModel(),
  });

  return (
    <div>
      {/* 欄位顯示/隱藏選擇器 */}
      <DropdownMenu>
        <DropdownMenuTrigger asChild>
          <Button variant="outline">Columns</Button>
        </DropdownMenuTrigger>
        <DropdownMenuContent align="end">
          {table
            .getAllColumns()
            .filter((column) => column.getCanHide())
            .map((column) => (
              <DropdownMenuCheckboxItem
                key={column.id}
                checked={column.getIsVisible()}
                onCheckedChange={(value) => column.toggleVisibility(!!value)}
              >
                {column.id}
              </DropdownMenuCheckboxItem>
            ))}
        </DropdownMenuContent>
      </DropdownMenu>
      {/* table... */}
    </div>
  );
}
```

## Row Expansion

```tsx
import { getExpandedRowModel, ExpandedState } from "@tanstack/react-table";

interface UserWithDetails extends User {
  subRows?: UserWithDetails[];
}

function ExpandableTable({ data }: { data: UserWithDetails[] }) {
  const [expanded, setExpanded] = useState<ExpandedState>({});

  const columns: ColumnDef<UserWithDetails>[] = [
    {
      id: "expander",
      header: () => null,
      cell: ({ row }) =>
        row.getCanExpand() ? (
          <Button
            variant="ghost"
            size="sm"
            onClick={row.getToggleExpandedHandler()}
          >
            {row.getIsExpanded() ? "▼" : "▶"}
          </Button>
        ) : null,
    },
    // ...other columns
  ];

  const table = useReactTable({
    data,
    columns,
    state: { expanded },
    onExpandedChange: setExpanded,
    getCoreRowModel: getCoreRowModel(),
    getExpandedRowModel: getExpandedRowModel(),
    getSubRows: (row) => row.subRows, // 指定子資料的取得方式
  });

  return (
    <div>
      <Button onClick={() => table.toggleAllRowsExpanded()}>
        {table.getIsAllRowsExpanded() ? "Collapse All" : "Expand All"}
      </Button>
      {/* table with indented sub-rows */}
      <Table>
        <TableBody>
          {table.getRowModel().rows.map((row) => (
            <TableRow key={row.id}>
              {row.getVisibleCells().map((cell) => (
                <TableCell
                  key={cell.id}
                  style={{ paddingLeft: `${row.depth * 2}rem` }}
                >
                  {flexRender(cell.column.columnDef.cell, cell.getContext())}
                </TableCell>
              ))}
            </TableRow>
          ))}
        </TableBody>
      </Table>
    </div>
  );
}
```

## 與 Shadcn UI 整合

```tsx
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from "@/components/ui/table";

function ShadcnTable<TData>({
  table,
}: {
  table: ReturnType<typeof useReactTable<TData>>;
}) {
  return (
    <Table>
      <TableHeader>
        {table.getHeaderGroups().map((headerGroup) => (
          <TableRow key={headerGroup.id}>
            {headerGroup.headers.map((header) => (
              <TableHead key={header.id}>
                {header.isPlaceholder
                  ? null
                  : flexRender(
                      header.column.columnDef.header,
                      header.getContext()
                    )}
              </TableHead>
            ))}
          </TableRow>
        ))}
      </TableHeader>
      <TableBody>
        {table.getRowModel().rows.length ? (
          table.getRowModel().rows.map((row) => (
            <TableRow
              key={row.id}
              data-state={row.getIsSelected() && "selected"}
            >
              {row.getVisibleCells().map((cell) => (
                <TableCell key={cell.id}>
                  {flexRender(cell.column.columnDef.cell, cell.getContext())}
                </TableCell>
              ))}
            </TableRow>
          ))
        ) : (
          <TableRow>
            <TableCell
              colSpan={table.getAllColumns().length}
              className="h-24 text-center"
            >
              No results.
            </TableCell>
          </TableRow>
        )}
      </TableBody>
    </Table>
  );
}
```

## 伺服器端分頁

```tsx
function ServerSideTable() {
  const [pagination, setPagination] = useState<PaginationState>({
    pageIndex: 0,
    pageSize: 10,
  });

  const { data, isLoading } = useQuery({
    queryKey: ["users", pagination],
    queryFn: () =>
      fetchUsers({
        page: pagination.pageIndex + 1,
        pageSize: pagination.pageSize,
      }),
  });

  const table = useReactTable({
    data: data?.items ?? [],
    columns,
    pageCount: data?.totalPages ?? -1,
    state: { pagination },
    onPaginationChange: setPagination,
    getCoreRowModel: getCoreRowModel(),
    manualPagination: true, // 重要：啟用手動分頁
  });

  if (isLoading) return <LoadingState />;

  return <ShadcnTable table={table} />;
}
```

## 反模式

```tsx
// ❌ 在 render 中定義 columns
function BadTable({ data }) {
  const columns = [{ accessorKey: 'name' }]; // 每次 render 都重建
  const table = useReactTable({ data, columns, ... });
}

// ✅ 使用 useMemo 或移到元件外
const columns = [...]; // 元件外定義

function GoodTable({ data }) {
  const table = useReactTable({ data, columns, ... });
}

// ❌ 直接修改 data
data.push(newItem);
setData(data);

// ✅ 使用不可變更新
setData([...data, newItem]);

// ❌ 忘記處理空資料
{table.getRowModel().rows.map(row => ...)}

// ✅ 處理空狀態
{table.getRowModel().rows.length ? (
  table.getRowModel().rows.map(row => ...)
) : (
  <EmptyState />
)}
```

## 檢查清單

- [ ] 使用 `useMemo` 包裝 columns 定義
- [ ] 需要排序時加入 `getSortedRowModel`
- [ ] 需要篩選時加入 `getFilteredRowModel`
- [ ] 需要分頁時加入 `getPaginationRowModel`
- [ ] 需要展開時加入 `getExpandedRowModel`
- [ ] 伺服器端處理時設定 `manualPagination` / `manualSorting`
- [ ] 與 Shadcn Table 元件整合
- [ ] 處理空狀態和載入狀態
- [ ] Row selection 使用 controlled state
- [ ] Column visibility 提供欄位選擇器 UI

## 相關技能

- [building-react-components](../building-react-components/SKILL.md) - 元件結構與狀態管理
- [tanstack-query](../tanstack-query/SKILL.md) - 伺服器端資料取得
- [shadcn-ui](../shadcn-ui/SKILL.md) - Table UI 元件
- [testing-frontend](../testing-frontend/SKILL.md) - 表格元件測試
