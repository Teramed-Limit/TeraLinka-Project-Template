# Security Guidelines

## Mandatory Security Checks

Before ANY commit:
- [ ] No hardcoded secrets (API keys, passwords, tokens, connection strings)
- [ ] All user inputs validated (Zod on frontend, FluentValidation on backend)
- [ ] SQL injection prevention (EF Core parameterized queries, no raw SQL concatenation)
- [ ] XSS prevention (React auto-escaping, sanitize dangerouslySetInnerHTML)
- [ ] CSRF protection (ASP.NET Core Anti-forgery tokens)
- [ ] Authentication/authorization verified on all endpoints
- [ ] Rate limiting on public endpoints
- [ ] Error messages don't leak sensitive data (use ProblemDetails)

## Secret Management

- NEVER hardcode secrets in source code
- ALWAYS use environment variables or Secret Manager
- Use `appsettings.json` for non-sensitive config, User Secrets / env vars for sensitive
- Validate that required secrets are present at startup
- Rotate any secrets that may have been exposed

## Security Response Protocol

If security issue found:
1. STOP immediately
2. Use **security-reviewer** agent
3. Fix CRITICAL issues before continuing
4. Rotate any exposed secrets
5. Review entire codebase for similar issues
