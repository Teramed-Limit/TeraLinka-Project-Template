# Common Patterns

## Clean Architecture

Dependency direction: `Api → Application → Core ← Infrastructure`

- **Core**: Entities, Interfaces, Value Objects (zero framework dependencies)
- **Application**: DTOs, Services, Validators (depends only on Core)
- **Infrastructure**: Repositories, DbContext (implements Core interfaces)
- **Api**: Controllers, Middleware, Filters (assembles all dependencies)

## Repository Pattern

Encapsulate data access behind consistent interfaces:
- Define in Core: `IRepository<T>` with standard operations (GetAll, GetById, Create, Update, Delete)
- Implement in Infrastructure with Entity Framework Core
- Business logic depends on the abstract interface, not DbContext directly
- Enables easy testing with mocks

## Service Layer Pattern

Business logic in Application layer services:
- Services depend on repository interfaces (from Core)
- Use `Result<T>` pattern for business error handling
- All I/O operations are async with `CancellationToken`
- DTOs required — never expose entities to Api layer

## API Response Format

Use consistent response envelopes:
- Success: Data payload with metadata (pagination)
- Error: ProblemDetails format (RFC 7807)
- All endpoints return proper HTTP status codes

## Frontend Patterns

### Component Composition
- Build complex UI from simple, focused components
- Use Shadcn UI as base, compose into feature components
- All components accept `className` prop, use `cn()` for merging

### Query Key Factory
- Centralize query keys per domain
- Use factory functions for parameterized keys
- Enable targeted cache invalidation

### State Management
- **Server state**: TanStack Query (fetching, caching, mutations)
- **Global UI state**: Zustand stores
- **Form state**: React Hook Form + Zod
- **URL state**: React Router v6
