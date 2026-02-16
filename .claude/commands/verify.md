# Verification Command

Run comprehensive verification on current codebase state.

## Instructions

Execute verification in this exact order:

1. **Build Check - Frontend**
   - Run `cd frontend && yarn build`
   - If it fails, report errors and STOP

2. **Build Check - Backend**
   - Run `cd backend && dotnet build`
   - If it fails, report errors and STOP

3. **Type Check - Frontend**
   - Run `cd frontend && npx tsc --noEmit`
   - Report all errors with file:line

4. **Lint Check - Frontend**
   - Run `cd frontend && yarn lint`
   - Report warnings and errors

5. **Test Suite - Frontend**
   - Run `cd frontend && yarn test --coverage`
   - Report pass/fail count
   - Report coverage percentage

6. **Test Suite - Backend**
   - Run `cd backend && dotnet test`
   - Report pass/fail count

7. **Console.log Audit - Frontend**
   - Search for console.log in frontend/src
   - Report locations (exclude test files)

8. **Secret Scan**
   - Search for hardcoded secrets (api_key, secret, password, token)
   - Report locations

9. **Git Status**
   - Show uncommitted changes
   - Show files modified since last commit

## Output

Produce a concise verification report:

```
VERIFICATION: [PASS/FAIL]

Frontend:
  Build:    [OK/FAIL]
  Types:    [OK/X errors]
  Lint:     [OK/X issues]
  Tests:    [X/Y passed, Z% coverage]

Backend:
  Build:    [OK/FAIL]
  Tests:    [X/Y passed]

Security:
  Secrets:  [OK/X found]
  Logs:     [OK/X console.logs]

Git:
  Modified: [X files]

Ready for PR: [YES/NO]
```

If any critical issues, list them with fix suggestions.

## Arguments

$ARGUMENTS can be:
- `quick` - Only build + types (skip tests)
- `full` - All checks (default)
- `pre-commit` - Checks relevant for commits
- `pre-pr` - Full checks plus security scan
