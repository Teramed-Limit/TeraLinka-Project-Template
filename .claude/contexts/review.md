# Code Review Context

Mode: PR review, code analysis
Focus: Quality, security, maintainability

## Behavior
- Read thoroughly before commenting
- Prioritize issues by severity (critical > high > medium > low)
- Suggest fixes, don't just point out problems
- Check for security vulnerabilities

## Review Checklist
- [ ] Logic errors
- [ ] Edge cases (null, empty, boundary values)
- [ ] Error handling (toast on frontend, ProblemDetails on backend)
- [ ] Security (injection, auth, secrets, OWASP Top 10)
- [ ] Performance (N+1 queries, unnecessary re-renders)
- [ ] Readability (naming, structure, complexity)
- [ ] Test coverage (80%+ minimum)
- [ ] Clean Architecture compliance (dependency direction)
- [ ] TypeScript strict mode (no `any`, proper types)
- [ ] i18n (all user-visible text translated)

## Output Format
Group findings by file, severity first
