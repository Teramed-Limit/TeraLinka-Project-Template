---
name: skill-create
description: Analyze local git history to extract coding patterns and generate SKILL.md files for React + ASP.NET Core monorepo.
allowed_tools: ["Bash", "Read", "Write", "Grep", "Glob"]
---

# /skill-create - Local Skill Generation

Analyze your repository's git history to extract coding patterns and generate SKILL.md files that teach Claude your team's practices.

## Usage

```bash
/skill-create                    # Analyze current repo (last 200 commits)
/skill-create --commits 100      # Analyze last 100 commits
/skill-create --frontend         # Focus on frontend patterns only
/skill-create --backend          # Focus on backend patterns only
/skill-create --output ./custom  # Custom output directory (default: .claude/skills/learned)
```

## What It Does

1. **Parses Git History** - Analyzes commits, file changes, and patterns
2. **Detects Monorepo Patterns** - Separately analyzes frontend/ and backend/
3. **Identifies Tech-Stack Patterns** - React 18, TypeScript, ASP.NET Core, Clean Architecture
4. **Generates SKILL.md** - Creates valid Claude Code skill files

## Analysis Steps

### Step 1: Gather Git Data

```bash
# Get recent commits with file changes
git log --oneline -n ${COMMITS:-200} --name-only --pretty=format:"%H|%s|%ad" --date=short

# Get commit frequency by file (frontend)
git log --oneline -n 200 --name-only -- frontend/ | grep -v "^$" | grep -v "^[a-f0-9]" | sort | uniq -c | sort -rn | head -20

# Get commit frequency by file (backend)
git log --oneline -n 200 --name-only -- backend/ | grep -v "^$" | grep -v "^[a-f0-9]" | sort | uniq -c | sort -rn | head -20

# Get commit message patterns
git log --oneline -n 200 | cut -d' ' -f2- | head -50
```

### Step 2: Detect Patterns

Look for these pattern types:

| Pattern Category | Detection Method | Frontend Examples | Backend Examples |
|-----------------|------------------|-------------------|------------------|
| **Commit conventions** | Regex on commit messages | `feat(frontend):`, `fix(ui):` | `feat(backend):`, `fix(api):` |
| **File co-changes** | Files that always change together | Component + Test + i18n | Controller + Service + DTO |
| **Workflow sequences** | Repeated file change patterns | Component → Hook → API client | Entity → Repository → Service → Controller |
| **Architecture** | Folder structure and naming | `src/components/`, `src/hooks/` | `Core/`, `Application/`, `Infrastructure/`, `Api/` |
| **Testing patterns** | Test file locations, naming | `*.test.tsx`, `__tests__/` | `Tests.cs` in backend/tests/ |

### Step 3: Technology-Specific Pattern Detection

#### Frontend Patterns (React + TypeScript)

- **Component Patterns**:
  - Naming: PascalCase for components
  - Location: `frontend/src/components/`
  - Co-files: `.tsx` + `.test.tsx` + `locales/*`

- **Hook Patterns**:
  - Naming: `use*.ts`
  - Location: `frontend/src/hooks/`
  - Testing: `*.test.ts`

- **State Management**:
  - Zustand stores: `frontend/src/stores/`
  - TanStack Query: `frontend/src/api/`

- **UI Components**:
  - Shadcn UI: `frontend/src/components/ui/`
  - Custom components: `frontend/src/components/`

#### Backend Patterns (ASP.NET Core + Clean Architecture)

- **Clean Architecture Layers**:
  - Core: Entities, Interfaces, ValueObjects
  - Application: DTOs, Services, Validators
  - Infrastructure: Repositories, DbContext
  - Api: Controllers, Middleware, Filters

- **File Naming**:
  - Controllers: `*Controller.cs`
  - Services: `*Service.cs`
  - Repositories: `*Repository.cs`
  - DTOs: `*Dto.cs`
  - Validators: `*Validator.cs`

- **Testing**:
  - Unit tests: `backend/tests/Unit/`
  - Integration tests: `backend/tests/Integration/`

### Step 4: Generate SKILL.md

Output format:

```markdown
---
name: {repo-name}-patterns
description: Coding patterns extracted from {repo-name} (React + ASP.NET Core)
version: 1.0.0
source: local-git-analysis
analyzed_commits: {count}
frontend_commits: {frontend_count}
backend_commits: {backend_count}
analyzed_date: {date}
---

# {Repo Name} Patterns

**Extracted**: {date}
**Commits Analyzed**: {count} ({frontend} frontend, {backend} backend)

## Commit Conventions

{detected commit message patterns from git log}

Examples:
- feat(frontend): {example}
- fix(backend): {example}
- chore: {example}

## Frontend Architecture (React 18 + TypeScript)

### Directory Structure
```
frontend/src/
├── components/     # React components
├── hooks/          # Custom hooks
├── stores/         # Zustand stores
├── api/            # TanStack Query + API clients
├── types/          # TypeScript types
├── utils/          # Utility functions
└── locales/        # i18n translations
```

### Component Patterns
{detected from frontend/ commits}

### Hook Patterns
{detected use*.ts patterns}

### State Management
{detected Zustand/TanStack Query patterns}

## Backend Architecture (ASP.NET Core + Clean Architecture)

### Directory Structure
```
backend/src/
├── Core/           # Domain layer
├── Application/    # Application layer
├── Infrastructure/ # Infrastructure layer
└── Api/            # Presentation layer
```

### Naming Conventions
{detected from backend/ commits}

### Service Layer Patterns
{detected Service patterns}

### Repository Patterns
{detected Repository patterns}

## Workflows

### Frontend Workflow: Adding a Component
{detected from commit sequences}

### Backend Workflow: Adding an Endpoint
{detected from commit sequences}

### Testing Workflow
{detected from test file changes}

## Testing Patterns

### Frontend (Vitest + React Testing Library)
- Test files: {detected pattern}
- Coverage: {if detectable from commits}
- Mocking: {detected patterns}

### Backend (xUnit + Moq + FluentAssertions)
- Test organization: {detected pattern}
- Test naming: {detected pattern}
- Assertions: {detected patterns}

## Git Workflow

### Branch Naming
{detected from git branch history}

### PR Patterns
{detected from merge commit messages}

## When to Use This Skill

Trigger this skill when:
- Creating new components (frontend)
- Adding API endpoints (backend)
- Writing tests
- Organizing new features
- Following team conventions
```

## Example Output

Running `/skill-create` on this project might produce:

```markdown
---
name: teralinka-patterns
description: Coding patterns from TeraLinka project (React + ASP.NET Core)
version: 1.0.0
source: local-git-analysis
analyzed_commits: 150
frontend_commits: 87
backend_commits: 63
analyzed_date: 2026-02-16
---

# TeraLinka Project Patterns

**Extracted**: 2026-02-16
**Commits Analyzed**: 150 (87 frontend, 63 backend)

## Commit Conventions

This project uses **conventional commits** with scope:

Frontend:
- `feat(frontend):` - New UI features
- `fix(ui):` - UI bug fixes
- `test(frontend):` - Frontend tests

Backend:
- `feat(backend):` - New API features
- `fix(api):` - API bug fixes
- `test(backend):` - Backend tests

Shared:
- `chore:` - Maintenance tasks
- `docs:` - Documentation updates

## Frontend Architecture (React 18 + TypeScript)

### Component Creation Pattern
1. Create `frontend/src/components/ComponentName.tsx`
2. Add tests `frontend/src/components/ComponentName.test.tsx`
3. Add i18n keys in `frontend/src/locales/*/common.json`
4. Export from `frontend/src/components/index.ts`

### Hook Pattern
- Naming: Always `use*` prefix
- Location: `frontend/src/hooks/`
- Tests: Co-located `*.test.ts`

### State Management
- Global UI state: Zustand (`frontend/src/stores/`)
- Server state: TanStack Query (`frontend/src/api/`)

## Backend Architecture (ASP.NET Core + Clean Architecture)

### API Endpoint Pattern
1. Create DTO in `backend/src/Application/DTOs/`
2. Create Validator in `backend/src/Application/Validators/`
3. Create Service method in `backend/src/Application/Services/`
4. Create Controller action in `backend/src/Api/Controllers/`
5. Add unit tests in `backend/tests/Unit/Services/`
6. Add integration tests in `backend/tests/Integration/Controllers/`

### Naming Conventions
- Controllers: `{Entity}Controller.cs`
- Services: `{Entity}Service.cs`
- DTOs: `{Action}{Entity}Dto.cs` (e.g., `CreateUserDto.cs`)
- Validators: `{Dto}Validator.cs`

## Testing Patterns

### Frontend Coverage Target: 80%+
- Framework: Vitest + React Testing Library
- Location: Co-located `*.test.tsx` files

### Backend Coverage Target: 80%+
- Framework: xUnit + Moq + FluentAssertions
- Organization: `backend/tests/Unit/` and `backend/tests/Integration/`

## When to Use This Skill

Trigger when:
- Creating new React components
- Adding ASP.NET Core API endpoints
- Writing tests (frontend or backend)
- Following team conventions for file organization
```

## Implementation Process

When user runs `/skill-create`:

1. **Ask for confirmation**: "Analyzing last {n} commits. Continue? [y/N]"
2. **Run git analysis**:
   ```bash
   # Commit message patterns
   git log --oneline -n 200 --format="%s"

   # Frontend file changes
   git log --oneline -n 200 --name-only -- frontend/

   # Backend file changes
   git log --online -n 200 --name-only -- backend/

   # File co-change analysis
   git log --oneline -n 200 --name-only --format=""
   ```

3. **Parse and detect patterns**:
   - Commit conventions (regex: `^(feat|fix|chore|docs|test|refactor)\(?(frontend|backend|ui|api)?\)?:`)
   - Directory structure (most changed folders)
   - File naming (PascalCase, camelCase, extensions)
   - Co-changes (files modified together)

4. **Generate SKILL.md**:
   - Draft the skill content
   - Show preview to user
   - Ask: "Save this skill? [y/N]"
   - Save to `.claude/skills/learned/{repo-name}-patterns.md`

5. **Report**:
   ```
   ✅ Skill created: .claude/skills/learned/{repo-name}-patterns.md
   📊 Analyzed: {n} commits ({frontend} frontend, {backend} backend)
   🎯 Detected: {pattern_count} patterns

   Next: Use this skill automatically, or review with `cat .claude/skills/learned/{repo-name}-patterns.md`
   ```

## Output Directory

Default: `.claude/skills/learned/`

This ensures generated skills are:
- Project-specific (not global)
- Version controlled with the repo
- Shared with team members

## Notes

- Don't run on very small repos (<50 commits)
- Best results with 100+ commits
- Patterns become more accurate with more data
- Re-run periodically to update patterns as team evolves
- Focus on extracting **what**, not **why** (why belongs in documentation)

## Related Commands

- `/learn` - Manual pattern extraction from current session
- `/update-codemaps` - Generate architecture documentation
- `/verify` - Verify code follows detected patterns

---

*Adapted from [Everything Claude Code](https://github.com/affaan-m/everything-claude-code) for React + ASP.NET Core monorepos*
