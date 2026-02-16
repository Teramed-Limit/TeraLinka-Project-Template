# Code Patterns

> ASP.NET Core 8.0 程式碼範例參考

---

## Controller CRUD 範例

```csharp
namespace Api.Controllers;

[ApiController]
[Route("api/[controller]")]
[Produces("application/json")]
public class UsersController(IUserService userService, ILogger<UsersController> logger) : ControllerBase
{
    [HttpGet]
    [ProducesResponseType<PagedResult<UserDto>>(StatusCodes.Status200OK)]
    public async Task<IActionResult> GetAllAsync(
        [FromQuery] string? search,
        [FromQuery] int page = 1,
        [FromQuery] int pageSize = 10,
        CancellationToken cancellationToken = default)
    {
        logger.LogInformation("Fetching users with search {Search}, page {Page}", search, page);
        var result = await userService.GetAllAsync(search, page, pageSize, cancellationToken);
        return Ok(result);
    }

    [HttpGet("{id:guid}")]
    [ProducesResponseType<UserDto>(StatusCodes.Status200OK)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> GetByIdAsync(Guid id, CancellationToken cancellationToken)
    {
        logger.LogInformation("Fetching user {UserId}", id);
        var result = await userService.GetByIdAsync(id, cancellationToken);

        return result.Match<IActionResult>(
            user => Ok(user),
            error => Problem(
                statusCode: StatusCodes.Status404NotFound,
                title: error.Message));
    }

    [HttpPost]
    [ProducesResponseType<UserDto>(StatusCodes.Status201Created)]
    [ProducesResponseType<ValidationProblemDetails>(StatusCodes.Status400BadRequest)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status409Conflict)]
    public async Task<IActionResult> CreateAsync(
        [FromBody] CreateUserRequest request,
        CancellationToken cancellationToken)
    {
        logger.LogInformation("Creating user with email {Email}", request.Email);
        var result = await userService.CreateAsync(request, cancellationToken);

        return result.Match<IActionResult>(
            user => CreatedAtAction(nameof(GetByIdAsync), new { id = user.Id }, user),
            error => error.Type switch
            {
                ErrorType.Conflict => Conflict(new ProblemDetails
                {
                    Status = StatusCodes.Status409Conflict,
                    Title = error.Message
                }),
                _ => BadRequest(new ProblemDetails { Title = error.Message })
            });
    }

    [HttpPut("{id:guid}")]
    [ProducesResponseType<UserDto>(StatusCodes.Status200OK)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> UpdateAsync(
        Guid id,
        [FromBody] UpdateUserRequest request,
        CancellationToken cancellationToken)
    {
        logger.LogInformation("Updating user {UserId}", id);
        var result = await userService.UpdateAsync(id, request, cancellationToken);

        return result.Match<IActionResult>(
            user => Ok(user),
            error => NotFound(new ProblemDetails { Title = error.Message }));
    }

    [HttpDelete("{id:guid}")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> DeleteAsync(Guid id, CancellationToken cancellationToken)
    {
        logger.LogInformation("Deleting user {UserId}", id);
        var result = await userService.DeleteAsync(id, cancellationToken);

        return result.Match<IActionResult>(
            _ => NoContent(),
            error => NotFound(new ProblemDetails { Title = error.Message }));
    }
}
```

---

## Service 實作範例 (Result Pattern)

```csharp
namespace Application.Services;

public class UserService(
    IUserRepository userRepository,
    IPasswordHasher passwordHasher,
    ILogger<UserService> logger) : IUserService
{
    public async Task<Result<UserDto>> GetByIdAsync(Guid id, CancellationToken cancellationToken = default)
    {
        var user = await userRepository.GetByIdAsync(id, cancellationToken);

        if (user is null)
        {
            logger.LogWarning("User {UserId} not found", id);
            return Result<UserDto>.Failure(Errors.User.NotFound(id));
        }

        return Result<UserDto>.Success(user.ToDto());
    }

    public async Task<Result<UserDto>> CreateAsync(CreateUserRequest request, CancellationToken cancellationToken = default)
    {
        if (await userRepository.ExistsAsync(request.Email, cancellationToken))
        {
            logger.LogWarning("Email {Email} already exists", request.Email);
            return Result<UserDto>.Failure(Errors.User.EmailAlreadyExists(request.Email));
        }

        var passwordHash = passwordHasher.Hash(request.Password);
        var user = User.Create(request.Name, request.Email, passwordHash);

        await userRepository.AddAsync(user, cancellationToken);
        logger.LogInformation("User {UserId} created with email {Email}", user.Id, user.Email);

        return Result<UserDto>.Success(user.ToDto());
    }

    public async Task<Result<UserDto>> UpdateAsync(Guid id, UpdateUserRequest request, CancellationToken cancellationToken = default)
    {
        var user = await userRepository.GetByIdAsync(id, cancellationToken);

        if (user is null)
        {
            return Result<UserDto>.Failure(Errors.User.NotFound(id));
        }

        user.UpdateProfile(request.Name ?? user.Name, request.Email ?? user.Email);
        await userRepository.UpdateAsync(user, cancellationToken);

        logger.LogInformation("User {UserId} updated", id);
        return Result<UserDto>.Success(user.ToDto());
    }

    public async Task<Result<bool>> DeleteAsync(Guid id, CancellationToken cancellationToken = default)
    {
        var user = await userRepository.GetByIdAsync(id, cancellationToken);

        if (user is null)
        {
            return Result<bool>.Failure(Errors.User.NotFound(id));
        }

        await userRepository.DeleteAsync(user, cancellationToken);
        logger.LogInformation("User {UserId} deleted", id);

        return Result<bool>.Success(true);
    }
}
```

---

## Repository 實作範例

```csharp
namespace Infrastructure.Data.Repositories;

public class UserRepository(AppDbContext context) : Repository<User>(context), IUserRepository
{
    public async Task<User?> GetByEmailAsync(string email, CancellationToken cancellationToken = default)
    {
        return await _dbSet
            .FirstOrDefaultAsync(u => u.Email == email, cancellationToken);
    }

    public async Task<bool> ExistsAsync(string email, CancellationToken cancellationToken = default)
    {
        return await _dbSet.AnyAsync(u => u.Email == email, cancellationToken);
    }

    public async Task<PagedResult<User>> GetPagedAsync(
        string? search,
        int page,
        int pageSize,
        CancellationToken cancellationToken = default)
    {
        var query = _dbSet.AsQueryable();

        if (!string.IsNullOrWhiteSpace(search))
        {
            query = query.Where(u =>
                u.Name.Contains(search) ||
                u.Email.Contains(search));
        }

        var totalCount = await query.CountAsync(cancellationToken);

        var items = await query
            .OrderBy(u => u.Name)
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync(cancellationToken);

        return new PagedResult<User>(items, totalCount, page, pageSize);
    }
}
```

---

## FluentValidation 範例

```csharp
namespace Application.Validators;

public class CreateUserRequestValidator : AbstractValidator<CreateUserRequest>
{
    public CreateUserRequestValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Name is required")
            .MaximumLength(100).WithMessage("Name must not exceed 100 characters");

        RuleFor(x => x.Email)
            .NotEmpty().WithMessage("Email is required")
            .EmailAddress().WithMessage("Invalid email format")
            .MaximumLength(255).WithMessage("Email must not exceed 255 characters");

        RuleFor(x => x.Password)
            .NotEmpty().WithMessage("Password is required")
            .MinimumLength(8).WithMessage("Password must be at least 8 characters")
            .Matches("[A-Z]").WithMessage("Password must contain at least one uppercase letter")
            .Matches("[a-z]").WithMessage("Password must contain at least one lowercase letter")
            .Matches("[0-9]").WithMessage("Password must contain at least one number");
    }
}

// 非同步驗證 (唯一性檢查)
public class CreateUserRequestValidator : AbstractValidator<CreateUserRequest>
{
    private readonly IUserRepository _userRepository;

    public CreateUserRequestValidator(IUserRepository userRepository)
    {
        _userRepository = userRepository;

        RuleFor(x => x.Email)
            .NotEmpty()
            .EmailAddress()
            .MustAsync(BeUniqueEmail).WithMessage("Email already exists");
    }

    private async Task<bool> BeUniqueEmail(string email, CancellationToken cancellationToken)
    {
        return !await _userRepository.ExistsAsync(email, cancellationToken);
    }
}
```

---

## DTO 與 Mapping 範例

```csharp
// Application/DTOs/UserDto.cs
namespace Application.DTOs;

public record UserDto(
    Guid Id,
    string Name,
    string Email,
    string Role,
    DateTime CreatedAt
);

public record CreateUserRequest(string Name, string Email, string Password);
public record UpdateUserRequest(string? Name, string? Email);

// Application/Mappings/UserMappings.cs
namespace Application.Mappings;

public static class UserMappings
{
    public static UserDto ToDto(this User user) => new(
        user.Id,
        user.Name,
        user.Email,
        user.Role,
        user.CreatedAt
    );

    public static List<UserDto> ToDtoList(this IEnumerable<User> users) =>
        users.Select(u => u.ToDto()).ToList();
}
```

---

## Entity Configuration 範例

```csharp
namespace Infrastructure.Data.Configurations;

public class UserConfiguration : IEntityTypeConfiguration<User>
{
    public void Configure(EntityTypeBuilder<User> builder)
    {
        builder.ToTable("Users");

        builder.HasKey(u => u.Id);

        builder.Property(u => u.Name)
            .IsRequired()
            .HasMaxLength(100);

        builder.Property(u => u.Email)
            .IsRequired()
            .HasMaxLength(255);

        builder.HasIndex(u => u.Email)
            .IsUnique();

        builder.Property(u => u.PasswordHash)
            .IsRequired()
            .HasMaxLength(255);

        builder.Property(u => u.Role)
            .IsRequired()
            .HasMaxLength(50)
            .HasDefaultValue("User");

        // Soft Delete Query Filter
        builder.HasQueryFilter(u => !u.IsDeleted);
    }
}
```

---

## Error 定義範例

```csharp
// Application/Common/Errors.cs
namespace Application.Common;

public static class Errors
{
    public static class User
    {
        public static Error NotFound(Guid id) => new(
            "User.NotFound",
            $"User with ID '{id}' was not found.",
            ErrorType.NotFound);

        public static Error EmailAlreadyExists(string email) => new(
            "User.EmailAlreadyExists",
            $"Email '{email}' is already in use.",
            ErrorType.Conflict);
    }
}
```

---

## DI 註冊範例

```csharp
// Application/DependencyInjection.cs
namespace Application;

public static class DependencyInjection
{
    public static IServiceCollection AddApplication(this IServiceCollection services)
    {
        services.AddScoped<IUserService, UserService>();
        services.AddValidatorsFromAssemblyContaining<CreateUserRequestValidator>();
        return services;
    }
}

// Infrastructure/DependencyInjection.cs
namespace Infrastructure;

public static class DependencyInjection
{
    public static IServiceCollection AddInfrastructure(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        services.AddDbContext<AppDbContext>(options =>
            options.UseSqlServer(
                configuration.GetConnectionString("DefaultConnection"),
                b => b.MigrationsAssembly(typeof(AppDbContext).Assembly.FullName)));

        services.AddScoped<IUserRepository, UserRepository>();
        services.AddScoped<IPasswordHasher, BCryptPasswordHasher>();

        return services;
    }
}
```
