# ASP.NET Core API Examples

> 完整的 Controller 範例程式碼

---

## Complete CRUD Controller

```csharp
namespace Api.Controllers;

[ApiController]
[Route("api/[controller]")]
[Produces("application/json")]
public class UsersController(IUserService userService) : ControllerBase
{
    // GET /api/users
    [HttpGet]
    [ProducesResponseType<List<UserDto>>(StatusCodes.Status200OK)]
    public async Task<IActionResult> GetAllAsync(
        [FromQuery] string? search,
        [FromQuery] int page = 1,
        [FromQuery] int pageSize = 10,
        CancellationToken cancellationToken = default)
    {
        var result = await userService.GetAllAsync(search, page, pageSize, cancellationToken);
        return Ok(result);
    }

    // GET /api/users/{id}
    [HttpGet("{id:guid}")]
    [ProducesResponseType<UserDto>(StatusCodes.Status200OK)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> GetByIdAsync(
        Guid id,
        CancellationToken cancellationToken = default)
    {
        var result = await userService.GetByIdAsync(id, cancellationToken);

        return result.Match<IActionResult>(
            user => Ok(user),
            error => NotFound(CreateProblemDetails(error))
        );
    }

    // POST /api/users
    [HttpPost]
    [ProducesResponseType<UserDto>(StatusCodes.Status201Created)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status400BadRequest)]
    public async Task<IActionResult> CreateAsync(
        [FromBody] CreateUserRequest request,
        CancellationToken cancellationToken = default)
    {
        var result = await userService.CreateAsync(request, cancellationToken);

        return result.Match<IActionResult>(
            user => CreatedAtAction(nameof(GetByIdAsync), new { id = user.Id }, user),
            error => BadRequest(CreateProblemDetails(error))
        );
    }

    // PUT /api/users/{id}
    [HttpPut("{id:guid}")]
    [ProducesResponseType<UserDto>(StatusCodes.Status200OK)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status404NotFound)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status400BadRequest)]
    public async Task<IActionResult> UpdateAsync(
        Guid id,
        [FromBody] UpdateUserRequest request,
        CancellationToken cancellationToken = default)
    {
        var result = await userService.UpdateAsync(id, request, cancellationToken);

        return result.Match<IActionResult>(
            user => Ok(user),
            error => error.Type switch
            {
                ErrorType.NotFound => NotFound(CreateProblemDetails(error)),
                _ => BadRequest(CreateProblemDetails(error))
            }
        );
    }

    // DELETE /api/users/{id}
    [HttpDelete("{id:guid}")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> DeleteAsync(
        Guid id,
        CancellationToken cancellationToken = default)
    {
        var result = await userService.DeleteAsync(id, cancellationToken);

        return result.Match<IActionResult>(
            _ => NoContent(),
            error => NotFound(CreateProblemDetails(error))
        );
    }

    private static ProblemDetails CreateProblemDetails(Error error) => new()
    {
        Title = error.Code,
        Detail = error.Message,
        Status = error.Type switch
        {
            ErrorType.NotFound => StatusCodes.Status404NotFound,
            ErrorType.Validation => StatusCodes.Status400BadRequest,
            ErrorType.Conflict => StatusCodes.Status409Conflict,
            _ => StatusCodes.Status500InternalServerError
        }
    };
}
```

---

## Authentication Controller

```csharp
[ApiController]
[Route("api/[controller]")]
public class AuthController(IAuthService authService) : ControllerBase
{
    [HttpPost("login")]
    [ProducesResponseType<LoginResponse>(StatusCodes.Status200OK)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status401Unauthorized)]
    public async Task<IActionResult> LoginAsync(
        [FromBody] LoginRequest request,
        CancellationToken cancellationToken = default)
    {
        var result = await authService.LoginAsync(request, cancellationToken);

        return result.Match<IActionResult>(
            response => Ok(response),
            error => Unauthorized(new ProblemDetails
            {
                Title = "Authentication Failed",
                Detail = error.Message,
                Status = StatusCodes.Status401Unauthorized
            })
        );
    }

    [HttpPost("refresh")]
    [ProducesResponseType<LoginResponse>(StatusCodes.Status200OK)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status401Unauthorized)]
    public async Task<IActionResult> RefreshAsync(
        [FromBody] RefreshTokenRequest request,
        CancellationToken cancellationToken = default)
    {
        var result = await authService.RefreshTokenAsync(request, cancellationToken);

        return result.Match<IActionResult>(
            response => Ok(response),
            error => Unauthorized()
        );
    }

    [HttpGet("me")]
    [Authorize]
    [ProducesResponseType<UserDto>(StatusCodes.Status200OK)]
    public async Task<IActionResult> GetCurrentUserAsync(CancellationToken cancellationToken)
    {
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
        var result = await authService.GetCurrentUserAsync(Guid.Parse(userId!), cancellationToken);

        return result.Match<IActionResult>(
            user => Ok(user),
            error => NotFound()
        );
    }
}
```

---

## Anti-patterns

```csharp
// ❌ 直接回傳 Entity
return Ok(await dbContext.Users.FindAsync(id));

// ✅ 使用 DTO
return Ok(await userService.GetByIdAsync(id));

// ❌ 在 Controller 中寫業務邏輯
[HttpPost]
public async Task<IActionResult> Create([FromBody] CreateUserRequest request)
{
    var user = new User { Name = request.Name, Email = request.Email };
    dbContext.Users.Add(user);
    await dbContext.SaveChangesAsync();
    return Ok(user);
}

// ✅ 委派給 Service
[HttpPost]
public async Task<IActionResult> Create([FromBody] CreateUserRequest request)
{
    var result = await userService.CreateAsync(request);
    return result.Match(
        user => CreatedAtAction(...),
        error => BadRequest(...)
    );
}

// ❌ 同步 I/O
var users = dbContext.Users.ToList();

// ✅ 非同步
var users = await dbContext.Users.ToListAsync(cancellationToken);
```
