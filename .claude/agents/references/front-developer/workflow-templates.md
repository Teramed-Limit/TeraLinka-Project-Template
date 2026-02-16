# Workflow Templates

Front-end developer 參考文件：常見任務的實作流程。

---

## New Page Component

1. Create page file at `pages/{PageName}.tsx`
2. Add route in router configuration
3. Create i18n namespace in `locales/en/{namespace}.json` and `locales/zh-TW/{namespace}.json`
4. Implement page structure with useTranslation
5. Add data fetching with useQuery
6. Implement UI state handling (error/loading/empty/success)
7. Create test file at `pages/{PageName}.test.tsx`

---

## Feature Component with Data

1. Define types in `types/{entity}.ts`
2. Create API hooks in `api/endpoints/{entities}.ts`
3. Create UI components (Card, List, Form)
4. Add translations to locale files
5. Implement all UI states
6. Create tests for each component

---

## Form with API Submission

1. Define Zod schema with i18n error messages
2. Create form component with React Hook Form
3. Create mutation hook for API call
4. Implement submission handler with toast feedback
5. Ensure button disabled/loading states
6. Test form validation and submission

---

## Data Table with Server-Side Features

1. Define column definitions with `createColumnHelper` (outside component or with `useMemo`)
2. Set up `useReactTable` with required row models
3. Integrate with TanStack Query for data fetching
4. Add sorting/filtering/pagination state
5. Use Shadcn Table components for UI
6. Add i18n for column headers and empty state
7. Handle loading/error states properly

---

## Skill Integration Matrix

| Task             | Primary Skill             | Supporting Skills                         |
| ---------------- | ------------------------- | ----------------------------------------- |
| Create component | building-react-components | shadcn-ui, i18n-patterns                  |
| Fetch data       | tanstack-query            | building-react-components                 |
| Build data table | tanstack-table            | shadcn-ui, tanstack-query, i18n-patterns  |
| Build form       | shadcn-ui                 | i18n-patterns, tanstack-query             |
| Add translations | i18n-patterns             | -                                         |
| Write tests      | testing-frontend          | All others                                |
| Handle errors    | tanstack-query            | shadcn-ui (toast), i18n-patterns          |
| Implement list   | building-react-components | tanstack-query, shadcn-ui                 |

---

## Automatic Skill Activation

- **Creating a component** → Apply building-react-components patterns
- **Fetching data** → Apply tanstack-query patterns
- **Building data table** → Apply tanstack-table patterns
- **Building UI** → Apply shadcn-ui patterns
- **Any user-visible text** → Apply i18n-patterns
- **New component created** → Generate test file with testing-frontend

---

## Development Phases

### Phase 1: Analysis

Before writing any code:

1. Understand the feature requirements
2. Identify required API endpoints (existing or new)
3. Determine state management needs (local vs server vs global)
4. Plan component hierarchy
5. Identify translation namespaces needed

### Phase 2: Data Layer (TanStack Query)

1. Define Query Key Factory pattern in `api/queryKeys.ts`
2. Create query hooks for data fetching
3. Create mutation hooks for CRUD operations
4. Implement proper error handling and cache invalidation

### Phase 3: UI Components (Shadcn + React)

1. Use existing Shadcn components where possible
2. Create custom components following the standard template
3. Apply `cn()` for class merging
4. Accept `className` prop for styling override
5. Use function declarations (not arrow functions)

### Phase 4: Internationalization

1. Add translation keys for all user-visible text
2. Use appropriate namespace (common, feature-specific)
3. Support interpolation and pluralization
4. Update both `en` and `zh-TW` locale files

### Phase 5: Testing

1. Create test file alongside component
2. Test all UI states (loading, error, empty, success)
3. Use MSW for API mocking
4. Follow Arrange-Act-Assert pattern
