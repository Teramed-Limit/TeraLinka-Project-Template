---
name: verification-loop
description: "Comprehensive verification system for React + ASP.NET Core sessions. Use after feature completion, before PRs, or after refactoring."
---

# Verification Loop Skill

A comprehensive verification system for React + ASP.NET Core applications.

## When to Use

Invoke this skill:
- After completing a feature or significant code change
- Before creating a PR
- When you want to ensure quality gates pass
- After refactoring

## Verification Phases

### Phase 1: Build Verification

#### Frontend
```bash
cd frontend && yarn build 2>&1 | tail -20
```

#### Backend
```bash
cd backend && dotnet build 2>&1 | tail -20
```

If build fails, STOP and fix before continuing.

### Phase 2: Type Check

#### Frontend (TypeScript)
```bash
cd frontend && npx tsc --noEmit 2>&1 | head -30
```

#### Backend (C# implicit type check during build)
Already verified in Phase 1.

Report all type errors. Fix critical ones before continuing.

### Phase 3: Lint Check

#### Frontend
```bash
cd frontend && yarn lint 2>&1 | head -30
```

#### Backend
```bash
cd backend && dotnet format --verify-no-changes 2>&1 | head -30
```

### Phase 4: Test Suite

#### Frontend
```bash
cd frontend && yarn test --coverage 2>&1 | tail -50

# Check coverage threshold: 80% minimum
```

#### Backend
```bash
cd backend && dotnet test 2>&1 | tail -50

# Optional: with coverage
cd backend && dotnet test /p:CollectCoverage=true
```

Report:
- Total tests: X
- Passed: X
- Failed: X
- Coverage: X%

### Phase 5: Security Scan

#### Check for hardcoded secrets
```bash
# API keys, tokens, passwords
grep -rn "api_key\|apikey\|secret\|password\|token" \
  --include="*.cs" --include="*.ts" --include="*.tsx" \
  backend/src frontend/src 2>/dev/null | \
  grep -v "\.test\." | head -10
```

#### Check for console.log (frontend)
```bash
grep -rn "console\.log" \
  --include="*.ts" --include="*.tsx" \
  frontend/src 2>/dev/null | \
  grep -v "\.test\." | head -10
```

### Phase 6: Diff Review

```bash
# Show what changed
git diff --stat
git diff HEAD --name-only
```

Review each changed file for:
- Unintended changes
- Missing error handling
- Potential edge cases
- Breaking changes

## Output Format

After running all phases, produce a verification report:

```
VERIFICATION REPORT
==================

Frontend:
  Build:     [PASS/FAIL]
  Types:     [PASS/FAIL] (X errors)
  Lint:      [PASS/FAIL] (X warnings)
  Tests:     [PASS/FAIL] (X/Y passed, Z% coverage)

Backend:
  Build:     [PASS/FAIL]
  Format:    [PASS/FAIL]
  Tests:     [PASS/FAIL] (X/Y passed)

Security:
  Secrets:   [PASS/FAIL] (X issues)
  Logs:      [PASS/FAIL] (X console.logs)

Git:
  Modified:  [X files]

Overall:   [READY/NOT READY] for PR

Issues to Fix:
1. [Issue description with file:line]
2. [Issue description with file:line]
```

## Quick Verification Mode

For rapid checks during development:

```bash
# Frontend only
cd frontend && yarn build && npx tsc --noEmit && yarn lint

# Backend only
cd backend && dotnet build && dotnet test
```

## Continuous Mode

For long sessions, run verification every 15 minutes or after major changes:

```markdown
Set a mental checkpoint:
- After completing each function
- After finishing a component
- Before moving to next task

Run: /verify
```

## Integration with Hooks

This skill complements PostToolUse hooks but provides deeper verification.

**Hooks** catch issues immediately after each file edit.
**This skill** provides comprehensive review across all changes.

## Pre-PR Verification

Before creating a PR, run full verification:

1. Run all 6 phases
2. Fix all FAIL items
3. Ensure coverage ≥ 80%
4. Verify no secrets in code
5. Verify no console.log statements
6. Review git diff

## Common Issues and Fixes

| Issue | Fix |
|-------|-----|
| Build fails | Use `/build-fix` command |
| Type errors | Add type annotations, fix imports |
| Lint errors | Run `yarn lint --fix` or `dotnet format` |
| Tests failing | Debug tests, fix implementation |
| Coverage < 80% | Use `/test-coverage` command |
| Secrets found | Move to environment variables |
| console.log found | Remove or replace with proper logging |

---

**Remember**: Verification is your safety net. Run it before every PR to catch issues early.
