# Build and Fix

Incrementally fix build and type errors with minimal, safe changes.

## Step 1: Detect Build System

Identify the project's build tools and run builds:

| System | Build Command |
|--------|---------------|
| Frontend (Vite + TypeScript) | `cd frontend && npx tsc --noEmit && yarn build` |
| Backend (ASP.NET Core) | `cd backend && dotnet build` |

## Step 2: Parse and Group Errors

1. Run the build commands and capture output
2. Group errors by file path
3. Sort by dependency order (fix types/imports before logic errors)
4. Count total errors for progress tracking

## Step 3: Fix Loop (One Error at a Time)

For each error:

1. **Read the file** — Use Read tool to see error context (10 lines around the error)
2. **Diagnose** — Identify root cause (missing import, wrong type, syntax error)
3. **Fix minimally** — Use Edit tool for the smallest change that resolves the error
4. **Re-run build** — Verify the error is gone and no new errors introduced
5. **Move to next** — Continue with remaining errors

## Step 4: Guardrails

Stop and ask the user if:
- A fix introduces **more errors than it resolves**
- The **same error persists after 3 attempts** (likely a deeper issue)
- The fix requires **architectural changes** (not just a build fix)
- Build errors stem from **missing dependencies** (need `yarn install`, `dotnet restore`)

## Step 5: Summary

Show results:
- Errors fixed (with file paths)
- Errors remaining (if any)
- New errors introduced (should be zero)
- Suggested next steps for unresolved issues

## Recovery Strategies

| Situation | Action |
|-----------|--------|
| Missing module/import | Check if package is installed; suggest install command |
| Type mismatch (TS) | Read both type definitions; fix the narrower type |
| Missing reference (C#) | Add `using` statement or install NuGet package |
| Circular dependency | Identify cycle with import graph; suggest extraction |
| Version conflict | Check `package.json` / `.csproj` for version constraints |
| Build tool misconfiguration | Read config file; compare with working defaults |

## Technology-Specific Fixes

### Frontend (TypeScript)
- Add type annotations for `any` types
- Use optional chaining `?.` for nullable objects
- Fix import paths (check `tsconfig.json` paths)
- Add missing dependencies to `package.json`

### Backend (C#)
- Add `using` statements for missing namespaces
- Use `?.` for null safety
- Add `!` null-forgiving operator (sparingly)
- Install missing NuGet packages
- Fix EF Core configuration errors

Fix one error at a time for safety. Prefer minimal diffs over refactoring.
