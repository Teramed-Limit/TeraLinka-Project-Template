# Update Codemaps

Analyze the codebase structure and generate token-lean architecture documentation.

## Step 1: Scan Project Structure

1. Identify monorepo layout (frontend + backend)
2. Map frontend structure:
   - Entry point: `frontend/src/main.tsx`
   - Routes: `frontend/src/pages/`
   - Components: `frontend/src/components/`
   - State: `frontend/src/stores/` (Zustand), API calls (TanStack Query)
3. Map backend structure (Clean Architecture):
   - Core layer: `backend/src/Core/` (Entities, Interfaces, Value Objects)
   - Application layer: `backend/src/Application/` (DTOs, Services, Validators)
   - Infrastructure layer: `backend/src/Infrastructure/` (Repositories, DbContext)
   - Api layer: `backend/src/Api/` (Controllers, Middleware, Filters)

## Step 2: Generate Codemaps

Create or update codemaps in `docs/codemaps/`:

| File | Contents |
|------|----------|
| `architecture.md` | High-level monorepo diagram, layer dependencies (Clean Architecture) |
| `backend.md` | API routes, Clean Architecture layers, service → repository mapping |
| `frontend.md` | Page tree, component hierarchy, state management (Zustand + TanStack Query) |
| `data.md` | EF Core entities, DbContext, relationships, migration history |
| `dependencies.md` | External services, NuGet packages, npm packages, shared patterns |

### Codemap Format

Each codemap should be token-lean — optimized for AI context consumption.

#### `docs/codemaps/architecture.md`

```markdown
# System Architecture

<!-- Generated: 2026-02-16 | Files scanned: 247 | Token estimate: ~900 -->

## Monorepo Structure
frontend/ (React 18 + Vite + TypeScript)
backend/ (ASP.NET Core 8.0 + Clean Architecture)

## Clean Architecture Layers (Backend)
Api → Application → Core ← Infrastructure

Dependencies flow inward (Core has zero external dependencies)

## Data Flow
User → React Router → Page Component → TanStack Query → API Controller →
Service (Application) → Repository (Infrastructure) → DbContext → SQL Server

## Authentication
JWT tokens issued by /api/auth/login → stored in localStorage →
sent via Authorization header → validated by JWT middleware →
User claims available in controllers

## Key Technologies
- Frontend: React 18, TypeScript, Shadcn UI, Tailwind, Zustand, TanStack Query
- Backend: .NET 8, EF Core 8, SQL Server, Serilog, Mapster
- Testing: Vitest + RTL (frontend), xUnit + Moq (backend)
```

#### `docs/codemaps/backend.md`

```markdown
# Backend Architecture (Clean Architecture)

<!-- Generated: 2026-02-16 | Files scanned: 142 | Token estimate: ~800 -->

## Layer Dependencies
```
Api (Controllers, Middleware)
  ↓ depends on
Application (Services, DTOs, Validators)
  ↓ depends on
Core (Entities, Interfaces, Value Objects)
  ↑ implemented by
Infrastructure (Repositories, DbContext, External Services)
```

## API Routes

### Authentication
POST /api/auth/login → AuthController.Login → AuthService.Authenticate → UserRepo.FindByEmail
POST /api/auth/register → AuthController.Register → AuthService.Register → UserRepo.Insert

### Users
GET  /api/users → UserController.GetAll → UserService.GetAll → UserRepo.GetAll
GET  /api/users/{id} → UserController.GetById → UserService.FindById → UserRepo.FindById
POST /api/users → UserController.Create → UserService.Create → UserRepo.Insert
PUT  /api/users/{id} → UserController.Update → UserService.Update → UserRepo.Update
DELETE /api/users/{id} → UserController.Delete → UserService.Delete → UserRepo.Delete

## Key Files

### Core Layer (Domain)
backend/src/Core/Entities/User.cs (domain entity, 45 lines)
backend/src/Core/Interfaces/IUserRepository.cs (repository contract, 12 lines)
backend/src/Core/ValueObjects/Email.cs (email value object, 30 lines)

### Application Layer (Business Logic)
backend/src/Application/Services/UserService.cs (user business logic, 180 lines)
backend/src/Application/DTOs/UserDto.cs (data transfer objects, 25 lines)
backend/src/Application/Validators/CreateUserValidator.cs (FluentValidation, 40 lines)

### Infrastructure Layer (Data Access)
backend/src/Infrastructure/Persistence/AppDbContext.cs (EF Core DbContext, 90 lines)
backend/src/Infrastructure/Repositories/UserRepository.cs (data access, 120 lines)

### Api Layer (Controllers)
backend/src/Api/Controllers/UserController.cs (HTTP endpoints, 150 lines)
backend/src/Api/Middleware/ExceptionHandlingMiddleware.cs (global error handler, 60 lines)

## Dependencies
- SQL Server (primary data store)
- Serilog (structured logging → console, file, Seq)
- Mapster (Entity ↔ DTO mapping)
- FluentValidation (input validation)
- JWT Bearer (authentication)
```

#### `docs/codemaps/frontend.md`

```markdown
# Frontend Architecture

<!-- Generated: 2026-02-16 | Files scanned: 105 | Token estimate: ~750 -->

## Page Tree (React Router v6)
```
/ (HomePage)
/login (LoginPage)
/register (RegisterPage)
/dashboard (DashboardPage) [Auth required]
  /dashboard/users (UserListPage) [Admin only]
  /dashboard/users/:id (UserDetailPage)
  /dashboard/profile (ProfilePage)
```

## Component Hierarchy

### Layouts
frontend/src/components/Layout/MainLayout.tsx (header, sidebar, content, 80 lines)
frontend/src/components/Layout/AuthLayout.tsx (login/register pages, 40 lines)

### Feature Components
frontend/src/components/Users/UserList.tsx (table with TanStack Table, 150 lines)
frontend/src/components/Users/UserForm.tsx (React Hook Form + Zod, 120 lines)
frontend/src/components/Users/UserCard.tsx (user display card, 60 lines)

### UI Components (Shadcn)
frontend/src/components/ui/button.tsx (reusable button with variants)
frontend/src/components/ui/input.tsx (form input with validation)
frontend/src/components/ui/dialog.tsx (modal dialog)
frontend/src/components/ui/toast.tsx (notification toasts)

## State Management

### Server State (TanStack Query)
frontend/src/api/users.ts (API client: getUsers, getUser, createUser, updateUser, deleteUser)
frontend/src/hooks/useUsers.ts (query hooks: useUsers, useUser, useCreateUser, etc.)

Query keys:
- `['users']` → all users
- `['users', id]` → single user
- `['users', 'search', query]` → search results

### Global UI State (Zustand)
frontend/src/stores/authStore.ts (user session, login, logout, 60 lines)
frontend/src/stores/themeStore.ts (dark mode toggle, 30 lines)
frontend/src/stores/sidebarStore.ts (sidebar open/closed, 25 lines)

### Form State (React Hook Form)
frontend/src/components/Users/UserForm.tsx (form validation with Zod schema)

## Data Flow Example (User List)
UserListPage → useUsers() hook → TanStack Query →
GET /api/users → cache → render UserList component →
TanStack Table → display rows

## Key Patterns
- All API calls via TanStack Query (no manual fetch in components)
- Form validation via Zod schemas
- Error handling via toast notifications
- Loading states via Suspense / query isLoading
- Empty states for all lists
```

#### `docs/codemaps/data.md`

```markdown
# Data Architecture (Entity Framework Core)

<!-- Generated: 2026-02-16 | Files scanned: 38 | Token estimate: ~600 -->

## DbContext
backend/src/Infrastructure/Persistence/AppDbContext.cs
- DbSet<User>
- DbSet<Role>
- DbSet<RefreshToken>

## Entity Relationships

```
User (1) -----> (*) RefreshToken
User (*) <-----> (*) Role (many-to-many via UserRoles)
```

## Entities

### User
- Id (Guid, PK)
- Email (string, unique, required)
- PasswordHash (string, required)
- FirstName (string, required)
- LastName (string, required)
- CreatedAt (DateTime)
- UpdatedAt (DateTime)
- Roles (navigation: many-to-many)
- RefreshTokens (navigation: one-to-many)

### Role
- Id (int, PK)
- Name (string, unique, required) ["Admin", "User"]
- Users (navigation: many-to-many)

### RefreshToken
- Id (Guid, PK)
- Token (string, unique, required)
- UserId (Guid, FK)
- ExpiresAt (DateTime, required)
- CreatedAt (DateTime)
- User (navigation)

## Migrations (Recent)
1. 20260115_InitialCreate - Initial schema (User, Role, UserRoles)
2. 20260120_AddRefreshTokens - Add RefreshToken table
3. 20260201_AddUserTimestamps - Add CreatedAt/UpdatedAt to User

## Indexes
- User.Email (unique)
- RefreshToken.Token (unique)
- RefreshToken.UserId (foreign key index)

## Seed Data
- Admin user (admin@example.com)
- Roles: Admin, User
```

#### `docs/codemaps/dependencies.md`

```markdown
# External Dependencies

<!-- Generated: 2026-02-16 | Token estimate: ~500 -->

## Frontend (npm packages)

### Core
- react ^18.2.0
- react-router-dom ^6.20.0
- typescript ^5.3.0

### UI
- @radix-ui/* (Shadcn UI primitives)
- tailwindcss ^3.4.0
- lucide-react ^0.300.0 (icons)

### State & Data
- zustand ^4.4.0 (global state)
- @tanstack/react-query ^5.17.0 (server state)
- react-hook-form ^7.49.0 (forms)
- zod ^3.22.0 (validation)

### Utils
- react-i18next ^14.0.0 (i18n)
- date-fns ^3.0.0 (date formatting)

## Backend (NuGet packages)

### Core
- Microsoft.AspNetCore.App (8.0.0, framework)
- Microsoft.EntityFrameworkCore (8.0.0)
- Microsoft.EntityFrameworkCore.SqlServer (8.0.0)

### Auth
- Microsoft.AspNetCore.Authentication.JwtBearer (8.0.0)

### Validation & Mapping
- FluentValidation.AspNetCore (11.3.0)
- Mapster (7.4.0)

### Logging
- Serilog.AspNetCore (8.0.0)
- Serilog.Sinks.Console (5.0.1)
- Serilog.Sinks.File (5.0.0)

### Testing
- xUnit (2.6.4)
- Moq (4.20.70)
- FluentAssertions (6.12.0)

## External Services
- SQL Server (local dev: docker-compose, prod: Azure SQL / on-prem)
- (Future) Redis (caching, session store)
- (Future) Seq (log aggregation)
```

## Step 3: Diff Detection

1. If previous codemaps exist, calculate the diff percentage:
   ```bash
   # Compare file counts, line counts, key sections
   # If changes > 30%, show diff and request approval
   ```
2. If changes > 30%, show the diff and request user approval before overwriting
3. If changes <= 30%, update in place

## Step 4: Add Metadata

Add a freshness header to each codemap:

```markdown
<!-- Generated: 2026-02-16 | Files scanned: 142 | Token estimate: ~800 -->
```

## Step 5: Save Analysis Report

Write a summary to `docs/codemaps/LAST_UPDATE.md`:

```markdown
# Codemap Update Report

**Generated:** 2026-02-16
**Command:** `/update-codemaps`

## Changes Since Last Scan

### Files Added
- backend/src/Application/Services/ProductService.cs
- frontend/src/components/Products/ProductList.tsx

### Files Removed
- backend/src/Api/Controllers/LegacyController.cs (deprecated)

### Files Modified (>50 lines)
- backend/src/Infrastructure/Persistence/AppDbContext.cs (+80 lines, new DbSet<Product>)
- frontend/src/api/client.ts (+30 lines, retry logic)

### New Dependencies
- Backend: AutoMapper (replaced Mapster) ⚠️ BREAKING CHANGE
- Frontend: @tanstack/react-table ^8.11.0 (upgraded from v7)

### Architecture Changes
- New Clean Architecture layer: Core/Specifications/ (Repository pattern enhancement)
- New frontend pattern: Server-side pagination via TanStack Table

## Staleness Warnings
- docs/API.md (last updated 120 days ago, ProductController not documented)
- docs/DEPLOY.md (last updated 95 days ago, Docker Compose changes not reflected)

## Recommendations
1. Update API.md with new ProductController endpoints
2. Review DEPLOY.md for Docker Compose service changes
3. Update CONTRIBUTING.md with AutoMapper migration guide
```

## Tips

- Focus on **high-level structure**, not implementation details
- Prefer **file paths and function signatures** over full code blocks
- Keep each codemap under **1000 tokens** for efficient context loading
- Use ASCII diagrams for data flow instead of verbose descriptions
- Run after major feature additions or refactoring sessions
- **Clean Architecture awareness**: Always document layer dependencies clearly
- **Monorepo awareness**: Separate frontend and backend codemaps, link in architecture.md
