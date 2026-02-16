---
name: using-efcore-patterns
description: Entity Framework Core 8.0 patterns for data access including DbContext configuration, entity design, repository implementation, migrations, and query optimization. Use when working with database operations, writing queries, or managing migrations.
---

# Entity Framework Core Patterns

## 核心原則

1. **Repository Pattern** - 封裝資料存取邏輯
2. **Unit of Work** - DbContext 即 Unit of Work
3. **非同步優先** - 所有 I/O 使用 async/await
4. **查詢最佳化** - 避免 N+1，使用投影

## DbContext 配置

### AppDbContext

```csharp
namespace Infrastructure.Data;

public class AppDbContext(DbContextOptions<AppDbContext> options) : DbContext(options)
{
    public DbSet<User> Users => Set<User>();
    public DbSet<Post> Posts => Set<Post>();
    public DbSet<Comment> Comments => Set<Comment>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // 套用所有 IEntityTypeConfiguration
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);

        // 全域查詢篩選 (Soft Delete)
        modelBuilder.Entity<User>().HasQueryFilter(u => !u.IsDeleted);
    }

    public override async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        // 自動設定 Audit 欄位
        foreach (var entry in ChangeTracker.Entries<BaseEntity>())
        {
            switch (entry.State)
            {
                case EntityState.Added:
                    entry.Entity.CreatedAt = DateTime.UtcNow;
                    break;
                case EntityState.Modified:
                    entry.Entity.UpdatedAt = DateTime.UtcNow;
                    break;
            }
        }

        return await base.SaveChangesAsync(cancellationToken);
    }
}
```

### Entity Configuration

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

        // 關聯
        builder.HasMany(u => u.Posts)
            .WithOne(p => p.Author)
            .HasForeignKey(p => p.AuthorId)
            .OnDelete(DeleteBehavior.Cascade);
    }
}
```

## Entity 設計

### Base Entity

```csharp
namespace Core.Entities;

public abstract class BaseEntity
{
    public Guid Id { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
}

public abstract class SoftDeleteEntity : BaseEntity
{
    public bool IsDeleted { get; set; }
    public DateTime? DeletedAt { get; set; }
}
```

### Entity 範例

```csharp
namespace Core.Entities;

public class User : SoftDeleteEntity
{
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string PasswordHash { get; set; } = string.Empty;
    public string Role { get; set; } = "User";

    // Navigation Properties
    public ICollection<Post> Posts { get; set; } = [];
}

public class Post : BaseEntity
{
    public string Title { get; set; } = string.Empty;
    public string Content { get; set; } = string.Empty;
    public bool IsPublished { get; set; }

    // Foreign Key
    public Guid AuthorId { get; set; }

    // Navigation Properties
    public User Author { get; set; } = null!;
    public ICollection<Comment> Comments { get; set; } = [];
}
```

## Repository Pattern

### Repository Interface

```csharp
namespace Core.Interfaces;

public interface IRepository<T> where T : BaseEntity
{
    Task<T?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default);
    Task<List<T>> GetAllAsync(CancellationToken cancellationToken = default);
    Task<T> AddAsync(T entity, CancellationToken cancellationToken = default);
    Task UpdateAsync(T entity, CancellationToken cancellationToken = default);
    Task DeleteAsync(T entity, CancellationToken cancellationToken = default);
}

public interface IUserRepository : IRepository<User>
{
    Task<User?> GetByEmailAsync(string email, CancellationToken cancellationToken = default);
    Task<bool> ExistsAsync(string email, CancellationToken cancellationToken = default);
    Task<PagedResult<User>> GetPagedAsync(
        string? search,
        int page,
        int pageSize,
        CancellationToken cancellationToken = default);
}
```

### Repository 實作

```csharp
namespace Infrastructure.Data.Repositories;

public class Repository<T>(AppDbContext context) : IRepository<T> where T : BaseEntity
{
    protected readonly AppDbContext _context = context;
    protected readonly DbSet<T> _dbSet = context.Set<T>();

    public virtual async Task<T?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default)
    {
        return await _dbSet.FindAsync([id], cancellationToken);
    }

    public virtual async Task<List<T>> GetAllAsync(CancellationToken cancellationToken = default)
    {
        return await _dbSet.ToListAsync(cancellationToken);
    }

    public virtual async Task<T> AddAsync(T entity, CancellationToken cancellationToken = default)
    {
        await _dbSet.AddAsync(entity, cancellationToken);
        await _context.SaveChangesAsync(cancellationToken);
        return entity;
    }

    public virtual async Task UpdateAsync(T entity, CancellationToken cancellationToken = default)
    {
        _dbSet.Update(entity);
        await _context.SaveChangesAsync(cancellationToken);
    }

    public virtual async Task DeleteAsync(T entity, CancellationToken cancellationToken = default)
    {
        _dbSet.Remove(entity);
        await _context.SaveChangesAsync(cancellationToken);
    }
}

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

## 查詢模式

### 避免 N+1

```csharp
// ❌ N+1 問題
var posts = await _context.Posts.ToListAsync();
foreach (var post in posts)
{
    // 每次迴圈都執行查詢
    var author = post.Author.Name;
}

// ✅ Include 預先載入
var posts = await _context.Posts
    .Include(p => p.Author)
    .ToListAsync();

// ✅ 投影只取需要的欄位
var posts = await _context.Posts
    .Select(p => new PostDto
    {
        Id = p.Id,
        Title = p.Title,
        AuthorName = p.Author.Name
    })
    .ToListAsync();
```

### 分頁查詢

```csharp
public async Task<PagedResult<PostDto>> GetPagedPostsAsync(
    int page,
    int pageSize,
    CancellationToken cancellationToken = default)
{
    var query = _context.Posts
        .Where(p => p.IsPublished)
        .OrderByDescending(p => p.CreatedAt);

    var totalCount = await query.CountAsync(cancellationToken);

    var items = await query
        .Skip((page - 1) * pageSize)
        .Take(pageSize)
        .Select(p => new PostDto
        {
            Id = p.Id,
            Title = p.Title,
            AuthorName = p.Author.Name,
            CreatedAt = p.CreatedAt
        })
        .ToListAsync(cancellationToken);

    return new PagedResult<PostDto>(items, totalCount, page, pageSize);
}
```

### AsNoTracking

```csharp
// 唯讀查詢使用 AsNoTracking 提升效能
var users = await _context.Users
    .AsNoTracking()
    .Where(u => u.Role == "Admin")
    .ToListAsync(cancellationToken);
```

### 複雜查詢

```csharp
public async Task<List<UserStatisticsDto>> GetUserStatisticsAsync(CancellationToken cancellationToken)
{
    return await _context.Users
        .AsNoTracking()
        .Select(u => new UserStatisticsDto
        {
            UserId = u.Id,
            UserName = u.Name,
            PostCount = u.Posts.Count,
            CommentCount = u.Posts.SelectMany(p => p.Comments).Count(),
            LastPostDate = u.Posts
                .OrderByDescending(p => p.CreatedAt)
                .Select(p => (DateTime?)p.CreatedAt)
                .FirstOrDefault()
        })
        .ToListAsync(cancellationToken);
}
```

## Migration 流程

### 建立 Migration

```bash
# 在 backend 目錄執行
cd backend

# 建立 Migration
dotnet ef migrations add AddUserTable --project src/Infrastructure --startup-project src/Api

# 套用 Migration
dotnet ef database update --project src/Infrastructure --startup-project src/Api

# 回滾
dotnet ef database update PreviousMigrationName --project src/Infrastructure --startup-project src/Api

# 移除最後一個 Migration (未套用)
dotnet ef migrations remove --project src/Infrastructure --startup-project src/Api

# 產生 SQL Script
dotnet ef migrations script --project src/Infrastructure --startup-project src/Api -o migration.sql
```

### Seed Data

```csharp
// Infrastructure/Data/Seed/DataSeeder.cs
public static class DataSeeder
{
    public static async Task SeedAsync(AppDbContext context)
    {
        if (!await context.Users.AnyAsync())
        {
            var admin = new User
            {
                Id = Guid.NewGuid(),
                Name = "Admin",
                Email = "admin@example.com",
                PasswordHash = BCrypt.Net.BCrypt.HashPassword("Admin@123"),
                Role = "Admin"
            };

            context.Users.Add(admin);
            await context.SaveChangesAsync();
        }
    }
}

// Program.cs
using (var scope = app.Services.CreateScope())
{
    var context = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    await context.Database.MigrateAsync();
    await DataSeeder.SeedAsync(context);
}
```

## DI 註冊

```csharp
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
        services.AddScoped<IPostRepository, PostRepository>();

        return services;
    }
}
```

## 反模式

```csharp
// ❌ 在 Controller 直接用 DbContext
public class UsersController(AppDbContext context)

// ✅ 透過 Repository
public class UsersController(IUserRepository userRepository)

// ❌ 忘記 CancellationToken
await _context.Users.ToListAsync();

// ✅ 傳遞 CancellationToken
await _context.Users.ToListAsync(cancellationToken);

// ❌ 同步方法
var user = _context.Users.Find(id);

// ✅ 非同步方法
var user = await _context.Users.FindAsync([id], cancellationToken);

// ❌ 取全部再篩選
var users = await _context.Users.ToListAsync();
var admins = users.Where(u => u.Role == "Admin");

// ✅ 在資料庫篩選
var admins = await _context.Users
    .Where(u => u.Role == "Admin")
    .ToListAsync();

// ❌ 不使用投影取大量欄位
var users = await _context.Users.ToListAsync();

// ✅ 使用 Select 投影
var users = await _context.Users
    .Select(u => new UserListDto { Id = u.Id, Name = u.Name })
    .ToListAsync();
```

## 檢查清單

- [ ] Entity 繼承 BaseEntity
- [ ] 使用 IEntityTypeConfiguration 配置
- [ ] Repository 封裝資料存取
- [ ] 所有查詢使用 async/await
- [ ] 傳遞 CancellationToken
- [ ] 唯讀查詢使用 AsNoTracking
- [ ] 使用 Include 避免 N+1
- [ ] 分頁查詢先 Count 再 Take

## 相關技能

- [designing-clean-architecture](../designing-clean-architecture/SKILL.md) - Repository 放在 Infrastructure 層
- [building-aspnet-apis](../building-aspnet-apis/SKILL.md) - Controller 注入 Repository
- [testing-backend-code](../testing-backend-code/SKILL.md) - 使用 In-Memory Database 測試
