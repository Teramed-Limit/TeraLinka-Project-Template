# Agent Orchestration

## Available Agents

| Agent | Purpose | When to Use |
|-------|---------|-------------|
| **front-developer** | React 18+ component development | Modifying `frontend/src/` files |
| **backend-developer** | ASP.NET Core API development | Modifying `backend/src/` files |
| **code-reviewer** | Code quality and pattern review | After writing/modifying code |
| **planner** | Implementation planning (read-only) | Complex features, refactoring |
| **architect** | System design (read-only) | Architectural decisions |
| **tdd-guide** | TDD workflow enforcement | Test-driven development, ensuring 80%+ coverage |
| **security-reviewer** | Security vulnerability detection | Before commits, auth/input code |
| **build-error-resolver** | Build/type error fixing | When build fails |
| **e2e-runner** | E2E testing with Playwright | Testing user journeys, integration flows |
| **e2e-runner** | E2E testing with Playwright | Testing user journeys, integration flows |

## Immediate Agent Usage

No user prompt needed — use PROACTIVELY:
1. **Complex feature requests** → Use **planner** agent first, or `/orchestrate feature`
2. **Code written/modified** → Use **code-reviewer** agent
3. **New feature with tests** → Use `/tdd` command or **tdd-guide** agent
4. **Architectural decision** → Use **architect** agent
5. **Build fails** → Use **build-error-resolver** agent
6. **Security-sensitive code** → Use **security-reviewer** agent
7. **User journey testing** → Use **e2e-runner** agent or `/e2e` command
8. **Multi-phase complex tasks** → Use `/orchestrate` for automated agent pipelines
7. **User journey testing** → Use **e2e-runner** agent or `/e2e` command

## Parallel Task Execution

ALWAYS use parallel execution for independent operations:

```
GOOD: Launch 3 agents in parallel
1. Agent 1: Security analysis of auth module
2. Agent 2: Code review of new component
3. Agent 3: Type checking of utilities

BAD: Sequential when unnecessary
First agent 1, then agent 2, then agent 3
```

## Multi-Perspective Analysis

For complex problems, use split role sub-agents:
- Senior engineer perspective
- Security expert perspective
- Performance reviewer perspective
