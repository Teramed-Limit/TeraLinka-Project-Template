---
description: Generate a React component with types, tests, and i18n
allowed-tools: Read, Write, Edit, Glob, Grep
---

# Create Component

Generate a React component: $ARGUMENTS

## Instructions

### 1. Parse Component Request

The user will provide:
- Component name (required)
- Component type (optional): `page`, `feature`, `ui`, or `common`

Examples:
- `/component UserCard` - Creates a common component
- `/component UserCard ui` - Creates a UI component
- `/component UserListPage page` - Creates a page component

### 2. Determine File Location

Based on component type:

| Type | Location | Purpose |
|------|----------|---------|
| `page` | `pages/{ComponentName}.tsx` | Route page components |
| `feature` | `components/features/{name}/` | Feature-specific components |
| `ui` | `components/ui/{name}.tsx` | Shadcn-style reusable UI |
| `common` (default) | `components/common/{ComponentName}.tsx` | Shared components |

### 3. Generate Component File

**Standard Component Template**:

```tsx
import { cn } from '@/lib/utils';

interface {ComponentName}Props {
  className?: string;
  // Add props based on component purpose
}

function {ComponentName}({ className }: {ComponentName}Props) {
  return (
    <div className={cn('', className)}>
      {/* Component content */}
    </div>
  );
}

export { {ComponentName} };
export type { {ComponentName}Props };
```

**Page Component Template**:

```tsx
import { useTranslation } from 'react-i18next';

function {ComponentName}() {
  const { t } = useTranslation('{namespace}');

  return (
    <div className="container py-6">
      <h1 className="text-2xl font-bold">{t('title')}</h1>
      {/* Page content */}
    </div>
  );
}

export { {ComponentName} };
```

### 4. Generate Test File

Create test file alongside component:

```tsx
// {ComponentName}.test.tsx
import { render, screen } from '@/test/utils';
import { {ComponentName} } from './{ComponentName}';

describe('{ComponentName}', () => {
  it('should render successfully', () => {
    render(<{ComponentName} />);
    // Add assertions
  });
});
```

### 5. Add i18n Keys (for pages)

If creating a page component, add translation keys:

**`locales/en/{namespace}.json`**:
```json
{
  "title": "{Component Title}",
  "description": "..."
}
```

**`locales/zh-TW/{namespace}.json`**:
```json
{
  "title": "{元件標題}",
  "description": "..."
}
```

### 6. Component Patterns

Follow these patterns based on component type:

**UI Components**:
- Accept `className` prop for styling override
- Use `cn()` for merging classes
- Keep minimal, focused on presentation
- Export both component and types

**Page Components**:
- Use `useTranslation` for text
- Handle loading/error/empty states
- Use layout components

**Feature Components**:
- Can include hooks and state
- May fetch data
- Compose UI components

### 7. Output

After generation, provide:
- Created file paths
- Usage example
- Suggested next steps

## Example

```
User: /component UserCard

Claude:
Creating UserCard component...

Files created:
- frontend/src/components/common/UserCard.tsx
- frontend/src/components/common/UserCard.test.tsx

Component created:

interface UserCardProps {
  user: User;
  onEdit?: (user: User) => void;
  onDelete?: (id: string) => void;
  className?: string;
}

Usage:
import { UserCard } from '@/components/common/UserCard';

<UserCard
  user={user}
  onEdit={handleEdit}
  onDelete={handleDelete}
/>

Next steps:
1. Update props interface as needed
2. Add component logic
3. Write additional tests
```

```
User: /component DashboardPage page

Claude:
Creating DashboardPage page component...

Files created:
- frontend/src/pages/DashboardPage.tsx
- frontend/src/pages/DashboardPage.test.tsx
- frontend/src/locales/en/dashboard.json
- frontend/src/locales/zh-TW/dashboard.json

Don't forget to add route in App.tsx:
<Route path="/dashboard" element={<DashboardPage />} />
```
