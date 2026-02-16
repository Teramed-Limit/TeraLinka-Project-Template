---
description: Generate full-stack CRUD for an entity (backend + frontend)
allowed-tools: Read, Write, Edit, Glob, Grep, Bash(dotnet:*), Bash(yarn:*)
---

# Scaffold CRUD

Generate complete CRUD functionality for: $ARGUMENTS

## Instructions

### 1. Parse Entity Definition

The user will provide an entity name and optionally field definitions.

Examples:
- `/scaffold Product` - Basic entity with default fields (Id, Name, CreatedAt)
- `/scaffold Product name:string price:decimal category:string isActive:bool`

### 2. Backend Generation (ASP.NET Core)

Generate the following files in `backend/src/`:

#### Core Layer

**Entity** (`Core/Entities/{Entity}.cs`):
```csharp
namespace Core.Entities;

public class {Entity} : BaseEntity
{
    // Properties from definition
}
```

**Repository Interface** (`Core/Interfaces/I{Entity}Repository.cs`):
```csharp
namespace Core.Interfaces;

public interface I{Entity}Repository : IRepository<{Entity}>
{
    // Custom query methods
}
```

#### Application Layer

**DTOs** (`Application/DTOs/{Entity}Dto.cs`):
- `{Entity}Dto` - Response DTO
- `Create{Entity}Request` - Create request
- `Update{Entity}Request` - Update request

**Service Interface** (`Application/Interfaces/I{Entity}Service.cs`)

**Service** (`Application/Services/{Entity}Service.cs`):
- GetByIdAsync
- GetAllAsync (with pagination)
- CreateAsync
- UpdateAsync
- DeleteAsync

**Validator** (`Application/Validators/Create{Entity}RequestValidator.cs`)

**Mapping** (`Application/Mappings/{Entity}Mappings.cs`)

#### Infrastructure Layer

**Repository** (`Infrastructure/Data/Repositories/{Entity}Repository.cs`)

**EF Configuration** (`Infrastructure/Data/Configurations/{Entity}Configuration.cs`)

#### Api Layer

**Controller** (`Api/Controllers/{Entity}sController.cs`):
- GET /api/{entities}
- GET /api/{entities}/{id}
- POST /api/{entities}
- PUT /api/{entities}/{id}
- DELETE /api/{entities}/{id}

### 3. Frontend Generation (React)

Generate the following files in `frontend/src/`:

**API Endpoints** (`api/endpoints/{entities}.ts`):
- Query hooks: `use{Entity}`, `use{Entities}`
- Mutation hooks: `useCreate{Entity}`, `useUpdate{Entity}`, `useDelete{Entity}`

**Query Keys** (add to `api/queryKeys.ts`):
```typescript
export const {entity}Keys = {
  all: ['{entities}'] as const,
  lists: () => [...{entity}Keys.all, 'list'] as const,
  list: (filters: {Entity}Filters) => [...{entity}Keys.lists(), filters] as const,
  details: () => [...{entity}Keys.all, 'detail'] as const,
  detail: (id: string) => [...{entity}Keys.details(), id] as const,
};
```

**Types** (`types/{entity}.ts`)

**Pages** (`pages/{entities}/`):
- `{Entity}ListPage.tsx` - List with pagination, search
- `{Entity}DetailPage.tsx` - View single item
- `{Entity}FormPage.tsx` - Create/Edit form

**Components** (`components/{entities}/`):
- `{Entity}Card.tsx` - Card component
- `{Entity}Form.tsx` - Form component
- `{Entity}Table.tsx` - Table component (optional)

**i18n** (add keys to `locales/en/{entities}.json` and `locales/zh-TW/{entities}.json`)

### 4. Database Migration

After generating files:
```bash
cd backend
dotnet ef migrations add Add{Entity}Table --project src/Infrastructure --startup-project src/Api
```

### 5. Register Dependencies

Update DI registration:
- Add repository to `Infrastructure/DependencyInjection.cs`
- Add service to `Application/DependencyInjection.cs`

### 6. Output Summary

After generation, provide:
- List of created files
- Migration command to run
- Routes added
- Next steps (run migration, test endpoints)

## Example

```
User: /scaffold Product name:string price:decimal categoryId:guid isActive:bool

Claude:
Creating CRUD for Product entity...

Backend files created:
- backend/src/Core/Entities/Product.cs
- backend/src/Core/Interfaces/IProductRepository.cs
- backend/src/Application/DTOs/ProductDto.cs
- backend/src/Application/Services/ProductService.cs
- backend/src/Application/Validators/CreateProductRequestValidator.cs
- backend/src/Infrastructure/Data/Repositories/ProductRepository.cs
- backend/src/Infrastructure/Data/Configurations/ProductConfiguration.cs
- backend/src/Api/Controllers/ProductsController.cs

Frontend files created:
- frontend/src/api/endpoints/products.ts
- frontend/src/types/product.ts
- frontend/src/pages/products/ProductListPage.tsx
- frontend/src/pages/products/ProductFormPage.tsx
- frontend/src/components/products/ProductCard.tsx
- frontend/src/components/products/ProductForm.tsx

Next steps:
1. Run migration: dotnet ef migrations add AddProductTable ...
2. Update database: dotnet ef database update
3. Register routes in App.tsx
4. Test API endpoints with Swagger
```
