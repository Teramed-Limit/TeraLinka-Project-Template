# Documentation Automation Commands Integration

**Date:** 2026-02-16
**Source:** `/Users/apple/SourceCode/everything-claude-code/commands/`
**Target:** `/Users/apple/SourceCode/TeraLinka_Project_Template-master/.claude/commands/`

## Overview

Integrated three documentation automation commands from the `everything-claude-code` repository, adapted for the React + ASP.NET Core Clean Architecture monorepo structure.

## Commands Integrated

### 1. `/update-docs` Command

**File:** `.claude/commands/update-docs.md` (6.9K)

**Purpose:** Sync documentation with codebase by generating from source-of-truth files

**Adaptations for Monorepo:**
- **Frontend sources:** `frontend/package.json` scripts → command reference
- **Backend sources:** `backend/*.csproj` + .NET CLI → command reference
- **Environment docs:** Separate frontend (VITE_ vars) and backend (appsettings.json) configs
- **API reference:** Auto-generate from `backend/src/Api/Controllers/*.cs` files
- **Monorepo-aware:** Distinguishes frontend vs backend documentation sections

**Key Features:**
- Generates script reference tables for both frontend (yarn commands) and backend (dotnet commands)
- Documents environment variables for React (VITE_ prefix) and ASP.NET Core (appsettings.json)
- Auto-generates API endpoint documentation from Controllers
- Updates CONTRIBUTING.md with development setup (Node.js 18+, .NET 8.0 SDK, SQL Server)
- Updates RUNBOOK.md with deployment, health checks, monitoring (Serilog), rollback procedures
- Staleness detection (flags docs not updated in 90+ days)
- Preserves manual sections (only updates `<!-- AUTO-GENERATED -->` blocks)

**Usage:**
```bash
/update-docs
```

---

### 2. `/update-codemaps` Command

**File:** `.claude/commands/update-codemaps.md` (12K)

**Purpose:** Generate token-lean architecture documentation optimized for AI context consumption

**Adaptations for Clean Architecture:**
- **Monorepo structure:** Separate frontend (`React 18 + Vite`) and backend (`ASP.NET Core 8.0`)
- **Clean Architecture layers:** Core → Application → Infrastructure ← Api
- **Layer dependency mapping:** Documents dependency direction (Api → Application → Core ← Infrastructure)
- **Frontend state:** Zustand (global UI) + TanStack Query (server state) + React Hook Form (form state)
- **Backend patterns:** Controller → Service → Repository → DbContext → SQL Server

**Generated Codemaps:**

| Codemap | Contents | Token Estimate |
|---------|----------|----------------|
| `docs/codemaps/architecture.md` | Monorepo diagram, Clean Architecture layers, data flow, authentication | ~900 tokens |
| `docs/codemaps/backend.md` | API routes, layer dependencies, service → repository mapping, key files | ~800 tokens |
| `docs/codemaps/frontend.md` | Page tree (React Router), component hierarchy, state management (Zustand + TanStack Query) | ~750 tokens |
| `docs/codemaps/data.md` | EF Core entities, DbContext, relationships, migrations, indexes | ~600 tokens |
| `docs/codemaps/dependencies.md` | npm packages (frontend), NuGet packages (backend), external services | ~500 tokens |

**Key Features:**
- Token-lean format (< 1000 tokens per codemap) for efficient AI context loading
- ASCII diagrams for data flow and architecture
- File paths + function signatures (no full code blocks)
- Diff detection (>30% changes → request approval before overwriting)
- Metadata headers with generation date, files scanned, token estimate
- Analysis report (`docs/codemaps/LAST_UPDATE.md`) with files added/removed/modified, new dependencies, staleness warnings

**Usage:**
```bash
/update-codemaps
```

---

### 3. `/learn` Command

**File:** `.claude/commands/learn.md` (1.6K)

**Purpose:** Extract reusable patterns from the current session and save as skills

**Adaptations:**
- **Generic (no tech-stack changes):** Kept as-is from source
- **Project-specific:** Changed save location from `~/.claude/skills/learned/` to `.claude/skills/learned/` (project-local)

**What to Extract:**
1. **Error Resolution Patterns** - Non-trivial errors, root causes, fixes
2. **Debugging Techniques** - Tool combinations, diagnostic patterns
3. **Workarounds** - Library quirks, API limitations, version-specific fixes
4. **Project-Specific Patterns** - Codebase conventions, architecture decisions, integration patterns

**Output Format:**
```markdown
# [Descriptive Pattern Name]

**Extracted:** [Date]
**Context:** [Brief description of when this applies]

## Problem
[What problem this solves - be specific]

## Solution
[The pattern/technique/workaround]

## Example
[Code example if applicable]

## When to Use
[Trigger conditions - what should activate this skill]
```

**Key Features:**
- Run proactively after solving non-trivial problems
- Saves to `.claude/skills/learned/` for project-local reuse
- Asks user to confirm before saving
- Ignores trivial fixes (typos, simple syntax errors)
- Focus on time-saving patterns for future sessions
- Tags with categories (frontend, backend, testing, etc.)

**Usage:**
```bash
/learn
```

---

## Integration Rationale

### Why These Commands?

1. **`/update-docs`**: Automates documentation sync with codebase, preventing staleness and reducing manual maintenance burden. Critical for monorepos where docs can easily drift.

2. **`/update-codemaps`**: Generates AI-optimized architecture maps that help Claude understand the codebase structure quickly. Essential for Clean Architecture projects with multiple layers.

3. **`/learn`**: Captures tribal knowledge and solutions discovered during development, building a project-specific skill library over time.

### Monorepo-Specific Adaptations

All three commands were adapted to handle:
- **Dual package managers:** `yarn` (frontend) + `dotnet` CLI (backend)
- **Dual config formats:** `package.json` + `.csproj` files
- **Dual environment systems:** `.env` (VITE_ vars) + `appsettings.json`
- **Clean Architecture:** Layer dependencies (Core → Application → Infrastructure → Api)
- **Dual testing frameworks:** Vitest + RTL (frontend) + xUnit + Moq (backend)

---

## File Locations

```
.claude/
├── commands/
│   ├── update-docs.md       (NEW - 6.9K)
│   ├── update-codemaps.md   (NEW - 12K)
│   └── learn.md             (NEW - 1.6K)
└── skills/
    └── learned/             (directory for /learn output)
```

---

## Usage Examples

### Example 1: Sync Documentation After Feature Addition

```bash
# After adding new API endpoints and frontend pages
/update-docs

# Claude will:
# 1. Scan frontend/package.json and backend/*.csproj
# 2. Extract new API endpoints from Controllers
# 3. Update docs/CONTRIBUTING.md with new scripts
# 4. Update docs/API.md with new endpoints
# 5. Flag stale docs for manual review
```

### Example 2: Update Architecture Maps After Refactoring

```bash
# After refactoring services or adding new Clean Architecture layers
/update-codemaps

# Claude will:
# 1. Scan backend/src/ for layer changes
# 2. Detect new services, repositories, controllers
# 3. Generate/update docs/codemaps/*.md files
# 4. Create diff report in docs/codemaps/LAST_UPDATE.md
# 5. Request approval if changes > 30%
```

### Example 3: Extract Pattern After Solving Bug

```bash
# After fixing a tricky EF Core lazy loading issue
/learn

# Claude will:
# 1. Review session for extractable patterns
# 2. Identify the EF Core N+1 query fix
# 3. Draft skill file with problem/solution/example
# 4. Ask for confirmation
# 5. Save to .claude/skills/learned/ef-core-n-plus-one-fix.md
```

---

## Next Steps

1. **Test the commands:**
   - Run `/update-docs` to generate initial documentation
   - Run `/update-codemaps` to create architecture maps
   - Use `/learn` after solving next non-trivial problem

2. **Create initial codemaps directory:**
   ```bash
   mkdir -p docs/codemaps
   ```

3. **Add to CLAUDE.md reference:**
   - Update "Common Commands" section with new documentation commands
   - Add usage examples for each command

4. **Configure CI validation:**
   - Add pre-PR check: "Run /update-docs and commit generated sections"
   - Add staleness check: "Flag docs not updated in 90+ days"

---

## Benefits

1. **Reduced Documentation Drift:** Auto-sync from source-of-truth files
2. **AI-Optimized Context:** Token-lean codemaps for efficient AI loading
3. **Knowledge Retention:** Captured patterns prevent solving same problem twice
4. **Onboarding Acceleration:** Clear architecture maps and up-to-date docs
5. **PR Quality:** Pre-commit doc updates ensure consistency

---

## Related Files

- Source repository: `/Users/apple/SourceCode/everything-claude-code/commands/`
- Integration guide: `SESSION_MANAGEMENT_INTEGRATION.md`
- Agent orchestration: `.claude/rules/agents.md`
- Project instructions: `CLAUDE.md`
