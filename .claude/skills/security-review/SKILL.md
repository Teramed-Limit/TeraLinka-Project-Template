---
name: security-review
description: Use this skill when adding authentication, handling user input, working with secrets, creating API endpoints, or implementing sensitive features for React + ASP.NET Core applications.
---

# Security Review Skill

This skill ensures all code follows security best practices and identifies potential vulnerabilities in React + ASP.NET Core applications.

## When to Activate

- Implementing authentication or authorization
- Handling user input or file uploads
- Creating new API endpoints
- Working with secrets or credentials
- Implementing payment features
- Storing or transmitting sensitive data
- Integrating third-party APIs

## Security Checklist

### 1. Secrets Management

#### ❌ NEVER Do This
```typescript
// Frontend
const apiKey = "YOUR_API_KEY"

// Backend (C#)
const string connectionString = "Server=...;Password=secret123;"
```

#### ✅ ALWAYS Do This
```typescript
// Frontend - environment variables
const apiKey = import.meta.env.VITE_API_KEY

if (!apiKey) {
  throw new Error('VITE_API_KEY not configured')
}
```

```csharp
// Backend - configuration
public class AppSettings(IConfiguration config)
{
    public string ConnectionString => config.GetConnectionString("DefaultConnection")
        ?? throw new InvalidOperationException("Connection string not configured");
}
```

#### Verification Steps
- [ ] No hardcoded API keys, tokens, passwords, connection strings
- [ ] All secrets in environment variables or User Secrets
- [ ] `.env.local` in `.gitignore`
- [ ] No secrets in git history
- [ ] Production secrets in hosting platform configuration

### 2. Input Validation

#### Frontend (Zod)
```typescript
import { z } from 'zod'

const CreateUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1).max(100),
  age: z.number().int().min(0).max(150)
})

export function CreateUserForm() {
  const { register, handleSubmit, formState: { errors } } = useForm<CreateUserDto>({
    resolver: zodResolver(CreateUserSchema)
  })

  const mutation = useMutation({
    mutationFn: (data: CreateUserDto) => api.users.create(data),
    onError: (error) => {
      toast.error(error.message)
    }
  })

  return <form onSubmit={handleSubmit((data) => mutation.mutate(data))} />
}
```

#### Backend (FluentValidation)
```csharp
public class CreateUserDtoValidator : AbstractValidator<CreateUserDto>
{
    public CreateUserDtoValidator()
    {
        RuleFor(x => x.Email)
            .NotEmpty()
            .EmailAddress()
            .MaximumLength(255);

        RuleFor(x => x.Name)
            .NotEmpty()
            .MinimumLength(1)
            .MaximumLength(100);
    }
}
```

#### Verification Steps
- [ ] All user inputs validated with schemas
- [ ] File uploads restricted (size, type, extension)
- [ ] No direct use of user input in queries
- [ ] Whitelist validation (not blacklist)
- [ ] Error messages don't leak sensitive info

### 3. SQL Injection Prevention

#### ❌ NEVER Concatenate SQL
```csharp
// DANGEROUS - SQL Injection vulnerability
var query = $"SELECT * FROM Users WHERE Email = '{userEmail}'";
await context.Database.ExecuteSqlRawAsync(query);
```

#### ✅ ALWAYS Use Parameterized Queries
```csharp
// Safe - EF Core LINQ (parameterized)
var user = await context.Users
    .Where(u => u.Email == userEmail)
    .FirstOrDefaultAsync();

// Safe - parameterized raw SQL (if needed)
var users = await context.Users
    .FromSqlInterpolated($"SELECT * FROM Users WHERE Email = {userEmail}")
    .ToListAsync();
```

#### Verification Steps
- [ ] All database queries use EF Core LINQ
- [ ] No `FromSqlRaw` with string concatenation
- [ ] Use `FromSqlInterpolated` if raw SQL needed
- [ ] No dynamic SQL construction

### 4. Authentication & Authorization

#### Frontend (JWT in httpOnly cookies)
```typescript
// ❌ WRONG: localStorage (vulnerable to XSS)
localStorage.setItem('token', token)

// ✅ CORRECT: httpOnly cookies (backend sets it)
// Frontend just makes authenticated requests
const response = await fetch('/api/users', {
  credentials: 'include' // Send cookies
})
```

#### Backend (ASP.NET Core)
```csharp
// JWT Configuration
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = configuration["Jwt:Issuer"],
            ValidAudience = configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(configuration["Jwt:Key"]))
        };
    });

// Controller with authorization
[ApiController]
[Route("api/[controller]")]
[Authorize] // Require authentication
public class UsersController : ControllerBase
{
    [HttpDelete("{id}")]
    [Authorize(Roles = "Admin")] // Require admin role
    public async Task<IActionResult> Delete(int id)
    {
        // Only admins can delete users
    }
}
```

#### Verification Steps
- [ ] Tokens in httpOnly cookies (not localStorage)
- [ ] `[Authorize]` attribute on all protected endpoints
- [ ] Role/policy-based authorization implemented
- [ ] JWT signature and expiry validated
- [ ] Refresh tokens implemented correctly

### 5. XSS Prevention

#### Frontend (React auto-escaping)
```tsx
// ✅ SAFE: React auto-escapes
<div>{userInput}</div>

// ❌ DANGEROUS: dangerouslySetInnerHTML without sanitization
<div dangerouslySetInnerHTML={{ __html: userInput }} />

// ✅ SAFE: Sanitize with DOMPurify
import DOMPurify from 'isomorphic-dompurify'

<div dangerouslySetInnerHTML={{
  __html: DOMPurify.sanitize(userInput, {
    ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'p'],
    ALLOWED_ATTR: []
  })
}} />
```

#### Backend (HTML encoding)
```csharp
// Error responses with ProblemDetails (auto-encoded)
return Problem(
    detail: "Invalid input", // Auto HTML-encoded
    statusCode: 400
);
```

#### Verification Steps
- [ ] React auto-escaping used
- [ ] `dangerouslySetInnerHTML` avoided or sanitized with DOMPurify
- [ ] User input not in `eval()` or `Function()`
- [ ] Content-Type headers set correctly

### 6. CSRF Protection

#### Backend (Anti-forgery tokens)
```csharp
// Configure anti-forgery
builder.Services.AddAntiforgery(options =>
{
    options.HeaderName = "X-CSRF-TOKEN";
    options.Cookie.SameSite = SameSiteMode.Strict;
    options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
});

// Use in endpoints
app.MapPost("/api/users", async (CreateUserDto dto) =>
{
    // Anti-forgery automatically validated
}).RequireAntiforgery();
```

#### Verification Steps
- [ ] Anti-forgery tokens on state-changing operations
- [ ] SameSite=Strict on all cookies
- [ ] CORS properly configured (not `AllowAnyOrigin`)

### 7. Rate Limiting

#### Backend (ASP.NET Core)
```csharp
// Configure rate limiting
builder.Services.AddRateLimiter(options =>
{
    options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(context =>
        RateLimitPartition.GetFixedWindowLimiter(
            partitionKey: context.User.Identity?.Name ?? context.Request.Headers.Host.ToString(),
            factory: partition => new FixedWindowRateLimiterOptions
            {
                AutoReplenishment = true,
                PermitLimit = 100,
                QueueLimit = 0,
                Window = TimeSpan.FromMinutes(1)
            }));
});

app.UseRateLimiter();
```

#### Verification Steps
- [ ] Rate limiting on all API endpoints
- [ ] Stricter limits on expensive operations (search, AI)
- [ ] IP-based or user-based rate limiting

### 8. Sensitive Data Exposure

#### Logging (Serilog with redaction)
```csharp
// Configure Serilog to redact sensitive fields
Log.Logger = new LoggerConfiguration()
    .Destructure.ByTransforming<User>(u => new
    {
        u.Id,
        u.Name,
        Email = "***REDACTED***",
        PasswordHash = "***REDACTED***"
    })
    .WriteTo.Console()
    .CreateLogger();

// ❌ WRONG: Logging sensitive data
_logger.LogInformation("User login: {Email} {Password}", email, password);

// ✅ CORRECT: Log only non-sensitive data
_logger.LogInformation("User login attempt: {UserId}", userId);
```

#### Error Messages
```csharp
// ❌ WRONG: Exposing internal details
catch (Exception ex)
{
    return Problem(
        detail: ex.Message + "\n" + ex.StackTrace, // Leaks internal details
        statusCode: 500
    );
}

// ✅ CORRECT: Generic error messages
catch (Exception ex)
{
    _logger.LogError(ex, "Error processing request");
    return Problem(
        detail: "An error occurred. Please try again.",
        statusCode: 500
    );
}
```

#### Verification Steps
- [ ] No passwords, tokens, or secrets in logs
- [ ] Error messages generic for users
- [ ] Detailed errors only in server logs
- [ ] No stack traces exposed to users

### 9. Dependency Security

#### Frontend
```bash
cd frontend

# Check for vulnerabilities
yarn audit

# Fix automatically fixable issues
yarn audit --fix

# Update dependencies
yarn upgrade-interactive --latest
```

#### Backend
```bash
cd backend

# Check for vulnerable packages
dotnet list package --vulnerable --include-transitive

# Update packages
dotnet outdated
dotnet add package <PackageName> --version <Version>
```

#### Verification Steps
- [ ] Dependencies up to date
- [ ] No known vulnerabilities (audit clean or documented)
- [ ] Lock files committed (`yarn.lock`, `*.csproj` with versions)
- [ ] Dependabot or Renovate enabled

## Security Testing

### Automated Security Tests

```csharp
// Test authentication requirement
[Fact]
public async Task GetUsers_WithoutAuth_Returns401()
{
    var response = await _client.GetAsync("/api/users");

    response.StatusCode.Should().Be(HttpStatusCode.Unauthorized);
}

// Test authorization requirement
[Fact]
public async Task DeleteUser_WithUserRole_Returns403()
{
    var response = await _authenticatedClient.DeleteAsync("/api/users/1");

    response.StatusCode.Should().Be(HttpStatusCode.Forbidden);
}

// Test input validation
[Fact]
public async Task CreateUser_WithInvalidEmail_Returns400()
{
    var dto = new CreateUserDto { Name = "Test", Email = "not-an-email" };

    var response = await _client.PostAsJsonAsync("/api/users", dto);

    response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
}
```

## Pre-Deployment Security Checklist

Before ANY production deployment:

### Frontend
- [ ] No hardcoded secrets
- [ ] Input validated with Zod
- [ ] React auto-escaping used
- [ ] No `dangerouslySetInnerHTML` without sanitization
- [ ] HTTPS enforced
- [ ] Dependencies up to date
- [ ] No console.log with sensitive data

### Backend
- [ ] No hardcoded secrets (connection strings, API keys)
- [ ] Input validated with FluentValidation
- [ ] All queries use EF Core LINQ (no SQL injection)
- [ ] `[Authorize]` on all protected endpoints
- [ ] Role-based authorization implemented
- [ ] Anti-forgery tokens configured
- [ ] Rate limiting enabled
- [ ] Serilog configured with redaction
- [ ] Error handling with ProblemDetails
- [ ] Dependencies up to date
- [ ] HTTPS enforced
- [ ] CORS properly configured

## Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [ASP.NET Core Security](https://learn.microsoft.com/en-us/aspnet/core/security/)
- [React Security Best Practices](https://react.dev/learn/keeping-components-pure#where-you-can-cause-side-effects)

---

**Remember**: Security is not optional. One vulnerability can compromise the entire system. When in doubt, err on the side of caution.
