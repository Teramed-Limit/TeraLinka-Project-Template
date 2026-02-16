# Security Review Command

Invoke the **security-reviewer** agent to perform comprehensive security analysis.

## What This Command Does

1. **Initial Scan** - Run automated security checks
2. **OWASP Analysis** - Check for OWASP Top 10 vulnerabilities
3. **Project-Specific Checks** - React + ASP.NET Core security patterns
4. **Report** - Provide detailed findings with severity levels

## When to Use

Use `/security` when:
- Before committing authentication/authorization code
- After implementing user input handling
- Before deploying to production
- After adding new API endpoints
- When handling sensitive data (PII, payments)
- After dependency updates

## Security Checks Performed

### 1. Secrets Detection
- Search for hardcoded API keys, tokens, passwords, connection strings
- Check `.env.local` is in `.gitignore`
- Verify secrets are in environment variables or User Secrets

### 2. Input Validation
**Frontend**:
- Zod schemas for all forms
- Validation before API calls

**Backend**:
- FluentValidation for all DTOs
- No trusting client input

### 3. Injection Prevention
**Frontend**:
- No `dangerouslySetInnerHTML` without DOMPurify

**Backend**:
- All queries use EF Core LINQ (parameterized)
- No `FromSqlRaw` with string concatenation
- Use `FromSqlInterpolated` if raw SQL needed

### 4. Authentication & Authorization
**Frontend**:
- Tokens in httpOnly cookies (not localStorage)

**Backend**:
- `[Authorize]` on all protected endpoints
- Role/policy-based authorization
- JWT validation (signature, expiry, issuer)

### 5. XSS Prevention
**Frontend**:
- React auto-escaping used
- CSP headers configured

**Backend**:
- HTML encoding in responses

### 6. CSRF Protection
**Backend**:
- Anti-forgery tokens on state-changing operations

### 7. Rate Limiting
**Backend**:
- Rate limiting middleware on all endpoints

### 8. Dependency Security
**Frontend**:
- `yarn audit` clean or issues documented

**Backend**:
- `dotnet list package --vulnerable` clean

### 9. Logging Safety
**Backend**:
- No passwords, tokens, or secrets in logs
- Serilog redaction configured
- Correlation IDs for request tracking

### 10. Error Handling
**Frontend**:
- Generic error messages to users

**Backend**:
- ProblemDetails for errors
- No stack traces exposed

## Output Format

```
SECURITY REVIEW REPORT
======================

CRITICAL Issues: [X]
  - Issue 1: Description (file:line)
  - Mitigation: Fix suggestion

HIGH Issues: [X]
  - Issue 1: Description (file:line)
  - Mitigation: Fix suggestion

MEDIUM Issues: [X]
LOW Issues: [X]

Overall Status: [PASS/FAIL]
```

## Integration with Other Commands

- Run `/security` before `/verify`
- Run `/security` after implementing auth features
- Run `/security` before creating PR
- Use `/build-fix` if security fixes break build

## Related Skills

This command invokes the `security-reviewer` agent and references the `security-review` skill.
