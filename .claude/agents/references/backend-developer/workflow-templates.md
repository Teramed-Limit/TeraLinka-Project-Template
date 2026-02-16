# Workflow Templates

> 常見任務的實作流程

---

## 新增 CRUD API 流程

### 1. 定義 Entity (Core 層)

```
Core/Entities/{EntityName}.cs
```

```csharp
public class Product : BaseEntity
{
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Description { get; set; } = string.Empty;
}
```

### 2. 定義 Repository Interface (Core 層)

```
Core/Interfaces/I{EntityName}Repository.cs
```

```csharp
public interface IProductRepository : IRepository<Product>
{
    Task<PagedResult<Product>> GetPagedAsync(string? search, int page, int pageSize, CancellationToken ct = default);
}
```

### 3. 定義 DTO (Application 層)

```
Application/DTOs/{EntityName}Dto.cs
```

```csharp
public record ProductDto(Guid Id, string Name, decimal Price, string Description, DateTime CreatedAt);
public record CreateProductRequest(string Name, decimal Price, string Description);
public record UpdateProductRequest(string? Name, decimal? Price, string? Description);
```

### 4. 定義 Validator (Application 層)

```
Application/Validators/{EntityName}Validators.cs
```

### 5. 定義 Service Interface 與實作 (Application 層)

```
Application/Interfaces/I{EntityName}Service.cs
Application/Services/{EntityName}Service.cs
```

### 6. 實作 Repository (Infrastructure 層)

```
Infrastructure/Data/Repositories/{EntityName}Repository.cs
Infrastructure/Data/Configurations/{EntityName}Configuration.cs
```

### 7. 加入 DbSet (Infrastructure 層)

```csharp
// AppDbContext.cs
public DbSet<Product> Products => Set<Product>();
```

### 8. 建立 Migration

```bash
dotnet ef migrations add AddProductTable --project src/Infrastructure --startup-project src/Api
```

### 9. 實作 Controller (Api 層)

```
Api/Controllers/{EntityName}sController.cs
```

### 10. 註冊 DI

```csharp
// Application/DependencyInjection.cs
services.AddScoped<IProductService, ProductService>();

// Infrastructure/DependencyInjection.cs
services.AddScoped<IProductRepository, ProductRepository>();
```

### 11. 撰寫測試

```
tests/UnitTests/Application/Services/{EntityName}ServiceTests.cs
tests/IntegrationTests/Api/Controllers/{EntityName}sControllerTests.cs
```

---

## 新增 Entity 流程

### 1. 定義 Entity

```csharp
// Core/Entities/Category.cs
public class Category : BaseEntity
{
    public string Name { get; set; } = string.Empty;
    public ICollection<Product> Products { get; set; } = [];
}
```

### 2. 定義關聯 (如需要)

```csharp
// 在 Product 加入 FK
public Guid CategoryId { get; set; }
public Category Category { get; set; } = null!;
```

### 3. 設定 Entity Configuration

```csharp
// Infrastructure/Data/Configurations/CategoryConfiguration.cs
public class CategoryConfiguration : IEntityTypeConfiguration<Category>
{
    public void Configure(EntityTypeBuilder<Category> builder)
    {
        builder.ToTable("Categories");
        builder.HasKey(c => c.Id);
        builder.Property(c => c.Name).IsRequired().HasMaxLength(100);
        builder.HasIndex(c => c.Name).IsUnique();

        // 一對多關聯
        builder.HasMany(c => c.Products)
            .WithOne(p => p.Category)
            .HasForeignKey(p => p.CategoryId)
            .OnDelete(DeleteBehavior.Restrict);
    }
}
```

### 4. 更新 DbContext

```csharp
public DbSet<Category> Categories => Set<Category>();
```

### 5. 建立 Migration

```bash
dotnet ef migrations add AddCategoryTable --project src/Infrastructure --startup-project src/Api
```

### 6. 套用 Migration

```bash
dotnet ef database update --project src/Infrastructure --startup-project src/Api
```

---

## 新增 Migration 流程

### 1. 確認變更

- Entity 屬性變更
- 新增/移除 Entity
- 關聯變更

### 2. 建立 Migration

```bash
cd backend
dotnet ef migrations add <MigrationName> --project src/Infrastructure --startup-project src/Api
```

**命名規範**:
- `AddUserTable` - 新增資料表
- `AddEmailToUser` - 新增欄位
- `RemovePhoneFromUser` - 移除欄位
- `AddIndexOnUserEmail` - 新增索引

### 3. 檢視生成的 Migration

```
Infrastructure/Data/Migrations/{Timestamp}_{MigrationName}.cs
```

### 4. 套用 Migration

```bash
# 開發環境
dotnet ef database update --project src/Infrastructure --startup-project src/Api

# 產生 SQL Script (Production)
dotnet ef migrations script --project src/Infrastructure --startup-project src/Api -o migration.sql
```

### 5. 回滾 (如需要)

```bash
# 回滾到指定 Migration
dotnet ef database update <PreviousMigrationName> --project src/Infrastructure --startup-project src/Api

# 移除最後一個未套用的 Migration
dotnet ef migrations remove --project src/Infrastructure --startup-project src/Api
```

---

## 實作驗證流程

### 1. 建立 Validator

```csharp
// Application/Validators/CreateProductRequestValidator.cs
public class CreateProductRequestValidator : AbstractValidator<CreateProductRequest>
{
    public CreateProductRequestValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Name is required")
            .MaximumLength(200).WithMessage("Name must not exceed 200 characters");

        RuleFor(x => x.Price)
            .GreaterThan(0).WithMessage("Price must be greater than 0");
    }
}
```

### 2. 加入非同步驗證 (如需要)

```csharp
public class CreateProductRequestValidator : AbstractValidator<CreateProductRequest>
{
    private readonly IProductRepository _productRepository;

    public CreateProductRequestValidator(IProductRepository productRepository)
    {
        _productRepository = productRepository;

        RuleFor(x => x.Name)
            .MustAsync(BeUniqueName).WithMessage("Product name already exists");
    }

    private async Task<bool> BeUniqueName(string name, CancellationToken ct)
    {
        return !await _productRepository.ExistsByNameAsync(name, ct);
    }
}
```

### 3. 確認 DI 註冊

```csharp
// Application/DependencyInjection.cs
services.AddValidatorsFromAssemblyContaining<CreateProductRequestValidator>();
```

### 4. 確認自動驗證啟用

```csharp
// Program.cs
builder.Services.AddFluentValidationAutoValidation();
```

---

## 撰寫測試流程

### Unit Test (Service 層)

```csharp
// tests/UnitTests/Application/Services/ProductServiceTests.cs
public class ProductServiceTests
{
    private readonly Mock<IProductRepository> _repositoryMock;
    private readonly ProductService _sut;

    public ProductServiceTests()
    {
        _repositoryMock = new Mock<IProductRepository>();
        _sut = new ProductService(_repositoryMock.Object, Mock.Of<ILogger<ProductService>>());
    }

    [Fact]
    public async Task GetByIdAsync_WhenProductExists_ShouldReturnProduct()
    {
        // Arrange
        var productId = Guid.NewGuid();
        var product = ProductFactory.Create(id: productId);
        _repositoryMock
            .Setup(x => x.GetByIdAsync(productId, It.IsAny<CancellationToken>()))
            .ReturnsAsync(product);

        // Act
        var result = await _sut.GetByIdAsync(productId);

        // Assert
        result.IsSuccess.Should().BeTrue();
        result.Value!.Id.Should().Be(productId);
    }

    [Fact]
    public async Task GetByIdAsync_WhenProductNotExists_ShouldReturnNotFound()
    {
        // Arrange
        _repositoryMock
            .Setup(x => x.GetByIdAsync(It.IsAny<Guid>(), It.IsAny<CancellationToken>()))
            .ReturnsAsync((Product?)null);

        // Act
        var result = await _sut.GetByIdAsync(Guid.NewGuid());

        // Assert
        result.IsFailure.Should().BeTrue();
        result.Error!.Type.Should().Be(ErrorType.NotFound);
    }
}
```

### Integration Test (Controller 層)

```csharp
// tests/IntegrationTests/Api/Controllers/ProductsControllerTests.cs
[Collection("Integration")]
public class ProductsControllerTests : IAsyncLifetime
{
    private readonly IntegrationTestFixture _fixture;

    public ProductsControllerTests(IntegrationTestFixture fixture)
    {
        _fixture = fixture;
    }

    public Task InitializeAsync() => _fixture.ResetDatabaseAsync();
    public Task DisposeAsync() => Task.CompletedTask;

    [Fact]
    public async Task GetAll_ShouldReturnProducts()
    {
        // Arrange
        var product = ProductFactory.Create();
        _fixture.DbContext.Products.Add(product);
        await _fixture.DbContext.SaveChangesAsync();

        // Act
        var response = await _fixture.Client.GetAsync("/api/products");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);
        var products = await response.Content.ReadFromJsonAsync<PagedResult<ProductDto>>();
        products!.Items.Should().HaveCount(1);
    }
}
```

### 建立 Test Factory

```csharp
// tests/UnitTests/Factories/ProductFactory.cs
public static class ProductFactory
{
    public static Product Create(
        Guid? id = null,
        string? name = null,
        decimal? price = null)
    {
        return new Product
        {
            Id = id ?? Guid.NewGuid(),
            Name = name ?? "Test Product",
            Price = price ?? 99.99m,
            Description = "Test Description",
            CreatedAt = DateTime.UtcNow
        };
    }
}
```

---

## 執行測試

```bash
# 全部測試
dotnet test

# 只執行 Unit Tests
dotnet test tests/UnitTests

# 只執行 Integration Tests
dotnet test tests/IntegrationTests

# 詳細輸出
dotnet test --logger "console;verbosity=detailed"

# 產生覆蓋率報告
dotnet test --collect:"XPlat Code Coverage"
```
