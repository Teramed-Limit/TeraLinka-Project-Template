---
description: Generate an API endpoint (backend controller action + frontend hook)
allowed-tools: Read, Write, Edit, Glob, Grep
---

# Create API Endpoint

Generate an API endpoint: $ARGUMENTS

## Instructions

### 1. Parse Endpoint Request

The user will provide:
- HTTP method and path (required)
- Request/Response structure (optional)

Examples:
- `/api-endpoint GET /api/users/{id}/posts`
- `/api-endpoint POST /api/orders`
- `/api-endpoint PUT /api/products/{id}/stock`

### 2. Determine Controller and Action

Parse the path to determine:
- Controller name (from resource)
- Action name (from HTTP method + resource)
- Route parameters

| Method | Action Name Pattern |
|--------|-------------------|
| GET (list) | GetAllAsync |
| GET (single) | GetByIdAsync |
| GET (nested) | Get{Nested}Async |
| POST | CreateAsync |
| PUT | UpdateAsync |
| PATCH | Patch{Field}Async |
| DELETE | DeleteAsync |

### 3. Backend Generation

#### Controller Action

Add to existing controller or create new one:

```csharp
// {Resource}sController.cs

[HttpGet("{id:guid}/posts")]
[ProducesResponseType<List<PostDto>>(StatusCodes.Status200OK)]
[ProducesResponseType<ProblemDetails>(StatusCodes.Status404NotFound)]
public async Task<IActionResult> GetPostsAsync(
    Guid id,
    [FromQuery] int page = 1,
    [FromQuery] int pageSize = 10,
    CancellationToken cancellationToken = default)
{
    var result = await _service.GetPostsByUserIdAsync(id, page, pageSize, cancellationToken);

    return result.Match<IActionResult>(
        posts => Ok(posts),
        error => NotFound(CreateProblemDetails(error))
    );
}
```

#### DTOs (if needed)

Create request/response DTOs in `Application/DTOs/`:

```csharp
public record {Action}Request(
    // Properties
);

public record {Action}Response(
    // Properties
);
```

#### Service Method

Add method to service interface and implementation:

```csharp
// I{Resource}Service.cs
Task<Result<{Response}>> {Action}Async({Parameters}, CancellationToken cancellationToken = default);

// {Resource}Service.cs
public async Task<Result<{Response}>> {Action}Async({Parameters}, CancellationToken cancellationToken = default)
{
    // Implementation
}
```

#### Validator (for POST/PUT)

```csharp
public class {Action}RequestValidator : AbstractValidator<{Action}Request>
{
    public {Action}RequestValidator()
    {
        // Validation rules
    }
}
```

### 4. Frontend Generation

#### API Endpoint Function

Add to `api/endpoints/{resource}.ts`:

```typescript
// For queries (GET)
export function use{Action}({params}: {ParamsType}) {
  return useQuery({
    queryKey: {resource}Keys.{keyMethod}({params}),
    queryFn: () => apiClient<{ResponseType}>(`/api/{resource}/{path}`),
    enabled: !!{requiredParam},
  });
}

// For mutations (POST/PUT/DELETE)
export function use{Action}() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (input: {InputType}) =>
      apiClient<{ResponseType}>('/api/{resource}/{path}', {
        method: '{METHOD}',
        body: JSON.stringify(input),
      }),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: {resource}Keys.lists() });
    },
  });
}
```

#### Types

Add types to `types/{resource}.ts`:

```typescript
export interface {Action}Request {
  // Request properties
}

export interface {Action}Response {
  // Response properties
}
```

### 5. Query Keys

Update `api/queryKeys.ts` if needed:

```typescript
export const {resource}Keys = {
  // ...existing keys
  {newKey}: ({params}) => [...{resource}Keys.all, '{action}', {params}] as const,
};
```

### 6. Output

After generation, provide:
- Backend files created/modified
- Frontend files created/modified
- API endpoint details
- Usage example

## Example

```
User: /api-endpoint GET /api/users/{id}/posts

Claude:
Creating endpoint: GET /api/users/{id}/posts

Backend changes:
- Modified: backend/src/Api/Controllers/UsersController.cs
  - Added: GetPostsAsync action
- Created: backend/src/Application/DTOs/UserPostsDto.cs
- Modified: backend/src/Application/Interfaces/IUserService.cs
  - Added: GetPostsByUserIdAsync method
- Modified: backend/src/Application/Services/UserService.cs
  - Implemented: GetPostsByUserIdAsync

Frontend changes:
- Modified: frontend/src/api/endpoints/users.ts
  - Added: useUserPosts hook
- Modified: frontend/src/api/queryKeys.ts
  - Added: posts key

Endpoint details:
- Method: GET
- Path: /api/users/{id}/posts
- Parameters: id (Guid), page (int), pageSize (int)
- Response: PagedResult<PostDto>

Usage (Frontend):
const { data: posts, isLoading } = useUserPosts(userId);

Usage (curl):
curl -X GET "https://localhost:5001/api/users/{id}/posts?page=1&pageSize=10"
```

```
User: /api-endpoint POST /api/orders

Claude:
Creating endpoint: POST /api/orders

Backend changes:
- Created: backend/src/Api/Controllers/OrdersController.cs
- Created: backend/src/Application/DTOs/CreateOrderRequest.cs
- Created: backend/src/Application/DTOs/OrderDto.cs
- Created: backend/src/Application/Validators/CreateOrderRequestValidator.cs
...

Frontend changes:
- Created: frontend/src/api/endpoints/orders.ts
- Created: frontend/src/types/order.ts
...

Usage (Frontend):
const createOrder = useCreateOrder();
await createOrder.mutateAsync({ items: [...], shippingAddress: {...} });
```
