# Update Documentation

Sync documentation with the codebase, generating from source-of-truth files.

## Step 1: Identify Sources of Truth

| Source | Generates |
|--------|-----------|
| `frontend/package.json` scripts | Frontend command reference |
| `backend/*.csproj` targets | Backend command reference |
| `.env.example` (frontend/backend) | Environment variable documentation |
| API Controllers (`backend/src/Api/Controllers/`) | API endpoint reference |
| Swagger/OpenAPI | API specification documentation |
| `docker-compose.yml` | Infrastructure setup docs |

## Step 2: Generate Script Reference

### Frontend Commands

1. Read `frontend/package.json`
2. Extract all scripts with their descriptions
3. Generate a reference table:

```markdown
## Frontend Commands

| Command | Description |
|---------|-------------|
| `yarn run dev` | Start Vite dev server with HMR |
| `yarn run build` | Production build with TypeScript check |
| `yarn run test` | Run Vitest with coverage |
| `yarn run lint` | ESLint code quality check |
| `yarn run typecheck` | TypeScript type validation |
```

### Backend Commands

1. Read `backend/src/**/*.csproj` files
2. Extract common .NET CLI commands
3. Generate a reference table:

```markdown
## Backend Commands

| Command | Description |
|---------|-------------|
| `dotnet run --project src/Api` | Start ASP.NET Core API |
| `dotnet build` | Build all projects in solution |
| `dotnet test` | Run xUnit tests with coverage |
| `dotnet ef migrations add <Name>` | Create new EF Core migration |
| `dotnet ef database update` | Apply pending migrations |
```

## Step 3: Generate Environment Documentation

### Frontend Environment

1. Read `frontend/.env.example`
2. Extract all variables (VITE_ prefix)
3. Categorize as required vs optional

```markdown
## Frontend Environment Variables

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `VITE_API_BASE_URL` | Yes | Backend API URL | `http://localhost:5000/api` |
| `VITE_LOG_LEVEL` | No | Console log level (default: info) | `debug`, `info`, `warn` |
```

### Backend Environment

1. Read `backend/.env.example` or `appsettings.json`
2. Extract all configuration sections
3. Document expected format

```markdown
## Backend Configuration

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `ConnectionStrings:DefaultConnection` | Yes | SQL Server connection string | `Server=localhost;Database=AppDb;...` |
| `JwtSettings:SecretKey` | Yes | JWT signing key (User Secrets) | `<use-dotnet-user-secrets>` |
| `Serilog:MinimumLevel` | No | Logging level (default: Information) | `Debug`, `Information`, `Warning` |
```

## Step 4: Update Contributing Guide

Generate or update `docs/CONTRIBUTING.md` with:

### Development Environment Setup
- Prerequisites (Node.js 18+, .NET 8.0 SDK, SQL Server)
- Clone and install steps
- Database setup (migrations, seed data)

### Available Scripts
- Frontend scripts (dev, build, test, lint, typecheck)
- Backend scripts (run, build, test, migrations)
- Docker commands (docker-compose up, logs, down)

### Testing Procedures
- Unit test execution (Vitest, xUnit)
- Integration test setup
- Test coverage requirements (80%+)
- Writing new tests (TDD workflow)

### Code Style
- Frontend: ESLint + Prettier (auto-format on save)
- Backend: .editorconfig + StyleCop (if configured)
- Pre-commit hooks (if using Husky or similar)

### PR Submission Checklist
- [ ] All tests pass (frontend + backend)
- [ ] Type checks pass (`yarn typecheck`, `dotnet build`)
- [ ] Test coverage >= 80%
- [ ] No linting errors
- [ ] Documentation updated (if needed)
- [ ] Commit follows Conventional Commits format

## Step 5: Update Runbook

Generate or update `docs/RUNBOOK.md` with:

### Deployment Procedures
- Frontend build and deployment (Vite build → static hosting)
- Backend deployment (.NET publish → server/container)
- Database migration application
- Environment-specific configurations

### Health Check Endpoints
- Backend: `GET /health` (ASP.NET Health Checks)
- Database connectivity check
- External service health (if applicable)

### Monitoring
- Serilog structured logs (seq, Elasticsearch, etc.)
- Application Insights / OpenTelemetry (if configured)
- Performance metrics (API response times, error rates)

### Common Issues
- SQL Server connection failures
- JWT token expiration
- CORS errors (dev environment)
- Entity Framework migration conflicts

### Rollback Procedures
- Backend: Redeploy previous Docker image / artifact
- Database: Revert migration (`dotnet ef database update <previous>`)
- Frontend: Revert CDN/static files

### Alerting and Escalation
- Critical: Database down, API 500 errors > 5%
- Warning: Slow queries (>1s), high memory usage
- Info: Deployment started/completed

## Step 6: Generate API Reference

1. Scan `backend/src/Api/Controllers/*.cs` files
2. Extract controller actions with routes and HTTP verbs
3. Generate API endpoint documentation

```markdown
## API Endpoints

### Authentication
- `POST /api/auth/login` - User login (returns JWT)
- `POST /api/auth/register` - User registration
- `POST /api/auth/refresh` - Refresh access token

### Users
- `GET /api/users` - List users (paginated) [Auth: Admin]
- `GET /api/users/{id}` - Get user by ID [Auth: User]
- `PUT /api/users/{id}` - Update user [Auth: User]
- `DELETE /api/users/{id}` - Delete user [Auth: Admin]
```

## Step 7: Staleness Check

1. Find documentation files not modified in 90+ days
2. Cross-reference with recent source code changes (git log)
3. Flag potentially outdated docs for manual review

```bash
# Find stale docs
find docs -name "*.md" -mtime +90 -type f

# Check if related source files changed
git log --since="90 days ago" --name-only -- frontend/src backend/src
```

## Step 8: Show Summary

```
Documentation Update
──────────────────────────────
Updated:  docs/CONTRIBUTING.md (script tables for frontend + backend)
Updated:  docs/ENV.md (3 new frontend vars, 2 new backend settings)
Updated:  docs/API.md (5 new endpoints from UserController)
Flagged:  docs/DEPLOY.md (142 days stale, manual review needed)
Skipped:  docs/ARCHITECTURE.md (no changes detected)
──────────────────────────────
```

## Rules

- **Single source of truth**: Always generate from code (package.json, .csproj, Controllers, appsettings.json), never manually edit generated sections
- **Preserve manual sections**: Only update generated sections; leave hand-written prose intact
- **Mark generated content**: Use `<!-- AUTO-GENERATED: [Date] -->` markers around generated sections
- **Don't create docs unprompted**: Only create new doc files if the command explicitly requests it
- **Monorepo awareness**: Always specify whether docs are for frontend, backend, or both
- **Clean Architecture**: Document layer responsibilities (Core → Application → Infrastructure → Api)
