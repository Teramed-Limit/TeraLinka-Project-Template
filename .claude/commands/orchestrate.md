---
name: orchestrate
description: Sequential multi-agent workflow automation for React + ASP.NET Core. Automates complex development tasks through agent pipelines with handoff documents.
allowed_tools: ["*"]
---

# /orchestrate - Multi-Agent Workflow Orchestration

Automates complex development tasks by chaining specialized agents with structured handoff documents.

## Usage

```bash
# Predefined workflows
/orchestrate feature "Add user authentication"
/orchestrate bugfix "Fix login timeout issue"
/orchestrate refactor "Improve API error handling"
/orchestrate security "Review authentication endpoints"

# Custom workflow
/orchestrate custom "planner,architect,tdd-guide,code-reviewer" "Redesign caching layer"

# With options
/orchestrate feature "Add user login" --skip-security
/orchestrate bugfix "Fix issue #123" --parallel-review
```

## Predefined Workflows

### 1. Feature Workflow (Default)

**Agent Pipeline**:
```
planner → tdd-guide → code-reviewer → security-reviewer → final-report
```

**Use when**: Implementing new features

**Example**:
```bash
/orchestrate feature "Add user registration with email verification"
```

**Process**:
1. **Planner**: Analyzes requirements, creates implementation plan
2. **TDD Guide**: Implements with tests-first approach, ensures 80%+ coverage
3. **Code Reviewer**: Reviews code quality, patterns, best practices
4. **Security Reviewer**: Checks for vulnerabilities, OWASP compliance
5. **Final Report**: Aggregates results, provides ship/no-ship recommendation

---

### 2. Bugfix Workflow

**Agent Pipeline**:
```
planner → tdd-guide → code-reviewer → final-report
```

**Use when**: Fixing bugs or issues

**Example**:
```bash
/orchestrate bugfix "Fix password reset token expiration"
```

**Process**:
1. **Planner**: Analyzes issue, identifies root cause, plans fix
2. **TDD Guide**: Writes regression test, implements fix, ensures coverage
3. **Code Reviewer**: Reviews fix for side effects, code quality
4. **Final Report**: Verification results

---

### 3. Refactor Workflow

**Agent Pipeline**:
```
architect → code-reviewer → tdd-guide → final-report
```

**Use when**: Refactoring code without changing behavior

**Example**:
```bash
/orchestrate refactor "Extract common validation logic to shared utility"
```

**Process**:
1. **Architect**: Reviews current architecture, designs refactoring approach
2. **Code Reviewer**: Identifies code smells, suggests improvements
3. **TDD Guide**: Maintains test coverage during refactor, ensures behavior unchanged
4. **Final Report**: Refactoring summary, metrics (complexity reduction, etc.)

---

### 4. Security Workflow

**Agent Pipeline**:
```
security-reviewer → architect → code-reviewer → final-report
```

**Use when**: Security audits or sensitive features

**Example**:
```bash
/orchestrate security "Audit JWT authentication implementation"
```

**Process**:
1. **Security Reviewer**: OWASP Top 10 check, vulnerability scan
2. **Architect**: Reviews security architecture, suggests hardening
3. **Code Reviewer**: Reviews code for security best practices
4. **Final Report**: Security findings, remediation plan

---

## Custom Workflows

Define your own agent sequences:

```bash
/orchestrate custom "agent1,agent2,agent3" "Task description"
```

**Available Agents**:
- `planner` - Implementation planning (read-only)
- `architect` - Architecture review (read-only)
- `tdd-guide` - TDD workflow enforcement
- `code-reviewer` - Code quality review
- `security-reviewer` - Security audit
- `build-error-resolver` - Build error fixing
- `e2e-runner` - E2E test generation

**Example**:
```bash
/orchestrate custom "architect,security-reviewer,code-reviewer" "Review payment processing module"
```

---

## Handoff Document Format

Agents communicate via structured handoff documents:

```markdown
## HANDOFF: {from-agent} → {to-agent}

### Context
[Brief summary of what was done in previous phase]

### Task Description
[Original task from user]

### Findings
[Key discoveries, decisions made, issues identified]

### Files Created/Modified
**Frontend**:
- `path/to/file.tsx` - Description
- `path/to/test.tsx` - Description

**Backend**:
- `path/to/file.cs` - Description
- `path/to/Tests.cs` - Description

### Metrics
- Tests: X passed, Y failed
- Coverage: Z%
- Build: Success/Failed
- Security: X issues found

### Open Questions
[Questions or uncertainties for next agent]

### Recommendations
[Suggested actions for next agent]

### Attachments
- Code snippets
- Error messages
- Architecture diagrams (if applicable)
```

---

## Execution Flow

### Phase 1: Initialize Orchestration

```markdown
ORCHESTRATION STARTED
=====================
Workflow: feature
Task: Add user authentication
Agents: planner → tdd-guide → code-reviewer → security-reviewer

User confirmation required before starting.
Estimated time: ~20-40 minutes (depends on complexity)

Proceed? [y/N]
```

### Phase 2: Agent Execution (Sequential)

For each agent in the pipeline:

1. **Invoke Agent**:
   ```markdown
   ┌─────────────────────────────────────┐
   │ Invoking Agent: planner             │
   │ Input: Task description             │
   │ Previous handoff: [None/Document]   │
   └─────────────────────────────────────┘
   ```

2. **Agent Works**:
   - Agent receives task + previous handoff (if any)
   - Agent performs work (planning, coding, reviewing, etc.)
   - Agent generates output

3. **Create Handoff**:
   ```markdown
   ┌─────────────────────────────────────┐
   │ Agent Complete: planner             │
   │ Output: Implementation plan         │
   │ Handoff created: planner → tdd-guide│
   └─────────────────────────────────────┘
   ```

4. **Pass to Next Agent**:
   - Save handoff to `.claude/orchestration/handoffs/{timestamp}-{from}-{to}.md`
   - Next agent reads handoff as input
   - Repeat for each agent in pipeline

### Phase 3: Final Report Generation

After all agents complete:

```markdown
ORCHESTRATION REPORT
====================
Workflow: feature
Task: Add user authentication
Started: 2026-02-16 10:30:00
Completed: 2026-02-16 10:52:15
Duration: 22 minutes 15 seconds
Status: SUCCESS

EXECUTIVE SUMMARY
-----------------
Successfully implemented user authentication with email/password.
All tests passing, 85% coverage, no security issues found.

AGENT OUTPUTS
-------------
✅ planner (5 min)
   - Created 4-phase implementation plan
   - Identified dependencies: JWT library, email service
   - Risk assessment: LOW

✅ tdd-guide (12 min)
   - Frontend: LoginForm component + useAuth hook
   - Backend: AuthController + AuthService + JWT middleware
   - Tests: 32 passed, 0 failed
   - Coverage: 85% (target: 80%)

✅ code-reviewer (3 min)
   - Found 2 minor issues (both fixed)
   - Code quality: GOOD
   - Patterns adherence: EXCELLENT
   - No refactoring needed

✅ security-reviewer (2 min)
   - OWASP Top 10: PASS
   - JWT: Secure configuration ✅
   - Password hashing: bcrypt ✅
   - No vulnerabilities found

FILES CHANGED
-------------
Frontend (6 files):
  + frontend/src/components/LoginForm.tsx
  + frontend/src/components/LoginForm.test.tsx
  + frontend/src/hooks/useAuth.ts
  + frontend/src/hooks/useAuth.test.ts
  ~ frontend/src/App.tsx (modified)
  ~ frontend/src/locales/en/common.json (modified)

Backend (8 files):
  + backend/src/Api/Controllers/AuthController.cs
  + backend/src/Application/Services/AuthService.cs
  + backend/src/Application/DTOs/LoginDto.cs
  + backend/src/Application/Validators/LoginDtoValidator.cs
  + backend/tests/Unit/Services/AuthServiceTests.cs
  + backend/tests/Integration/Controllers/AuthControllerTests.cs
  ~ backend/src/Api/Program.cs (modified - added JWT middleware)
  ~ backend/src/Infrastructure/DependencyInjection.cs (modified)

TEST RESULTS
------------
Frontend Tests:
  ✅ 16 passed, 0 failed
  📊 Coverage: 88% (statements), 82% (branches)

Backend Tests:
  ✅ 16 passed, 0 failed
  📊 Coverage: 91% (lines), 85% (branches)

SECURITY STATUS
---------------
✅ No vulnerabilities found
✅ OWASP Top 10: All checks passed
✅ Dependencies: No known CVEs
✅ Secrets: None hardcoded

CODE QUALITY
------------
✅ TypeScript: strict mode, no errors
✅ C#: build successful, no warnings
✅ Linting: all rules passed
✅ Formatting: consistent

RECOMMENDATION
--------------
🚀 READY TO SHIP

This implementation is production-ready:
- All tests passing
- Coverage exceeds 80% target
- No security issues
- Code quality excellent
- Follows project patterns

Next steps:
1. Review handoff documents in .claude/orchestration/
2. Run final verification: /verify
3. Create PR: gh pr create
```

---

## Parallel Execution Mode

For independent checks, run agents in parallel:

```bash
/orchestrate feature "Add user auth" --parallel-review
```

**Modified Pipeline**:
```
planner → tdd-guide → [code-reviewer + security-reviewer + architect] → final-report
                      └────────────── parallel phase ──────────────┘
```

**Benefits**:
- Faster execution (reviewers run simultaneously)
- Independent perspectives
- Results merged in final report

---

## Advanced Options

### Skip Agents

```bash
/orchestrate feature "Simple UI change" --skip-security
# Pipeline: planner → tdd-guide → code-reviewer
```

### Dry Run

```bash
/orchestrate feature "Complex refactor" --dry-run
# Shows what would happen without executing
```

### Custom Handoff

```bash
/orchestrate feature "..." --handoff-template custom.md
# Use custom handoff document template
```

### Save Artifacts

```bash
/orchestrate feature "..." --save-artifacts
# Saves all handoffs, reports to .claude/orchestration/{timestamp}/
```

---

## Orchestration Artifacts

All artifacts saved to `.claude/orchestration/{timestamp}/`:

```
.claude/orchestration/2026-02-16-103000/
├── handoffs/
│   ├── 01-planner-to-tdd-guide.md
│   ├── 02-tdd-guide-to-code-reviewer.md
│   └── 03-code-reviewer-to-security-reviewer.md
├── agent-outputs/
│   ├── planner-output.md
│   ├── tdd-guide-output.md
│   ├── code-reviewer-output.md
│   └── security-reviewer-output.md
└── final-report.md
```

---

## Error Handling

If an agent fails:

```markdown
❌ ORCHESTRATION FAILED
Agent: tdd-guide
Phase: 2/4
Error: Tests failing - 3 failed, 12 passed

Options:
1. Fix issues and resume from tdd-guide
2. Skip to next agent (not recommended)
3. Abort orchestration

Resume command:
/orchestrate resume {orchestration-id} --from tdd-guide
```

---

## Resume Orchestration

If interrupted or failed:

```bash
# List recent orchestrations
/orchestrate list

# Resume from specific agent
/orchestrate resume abc123 --from code-reviewer
```

---

## Best Practices

### When to Use Orchestrate

✅ **Use for**:
- Complex features (multiple files, components, endpoints)
- Security-sensitive implementations (auth, payments, PII)
- Large refactoring (architecture changes)
- Critical bugfixes (need thorough review)

❌ **Don't use for**:
- Simple one-file changes
- Quick fixes or typos
- Exploratory work
- Documentation updates

### Workflow Selection

| Task Type | Recommended Workflow |
|-----------|---------------------|
| New feature | `feature` |
| Bug fix | `bugfix` |
| Refactoring | `refactor` |
| Security audit | `security` |
| Architecture change | `custom: architect,planner,tdd-guide,code-reviewer` |
| Performance optimization | `custom: architect,code-reviewer,tdd-guide` |

### Performance Tips

- Use `--parallel-review` for faster reviews
- Use `--skip-security` for non-sensitive changes
- Use `--dry-run` to preview before executing
- Save time: manually run agents if only 2-3 needed

---

## Integration with Other Commands

Orchestrate works well with:

```bash
# Before orchestration: Plan manually
/plan

# During orchestration: Agents called automatically

# After orchestration: Final verification
/verify

# Create checkpoint
/checkpoint create "auth-feature-complete"

# Create PR
gh pr create
```

---

## Example Session

```bash
User: /orchestrate feature "Add two-factor authentication"

Claude:
┌─────────────────────────────────────────────────────┐
│ ORCHESTRATION PLAN                                  │
│ Workflow: feature                                   │
│ Task: Add two-factor authentication                 │
│                                                     │
│ Agent Pipeline:                                     │
│ 1. planner          (5-10 min)                     │
│ 2. tdd-guide        (15-25 min)                    │
│ 3. code-reviewer    (3-5 min)                      │
│ 4. security-reviewer (5-8 min)                     │
│                                                     │
│ Estimated Duration: 30-50 minutes                   │
│ Artifacts: .claude/orchestration/2026-02-16-103000/ │
└─────────────────────────────────────────────────────┘

Proceed with orchestration? [y/N]: y

[Agent 1/4] planner
→ Analyzing requirements...
→ Creating implementation plan...
✅ Complete (7 minutes)
📄 Handoff created: planner → tdd-guide

[Agent 2/4] tdd-guide
→ Reading handoff from planner...
→ Writing tests (RED)...
→ Implementing code (GREEN)...
→ Refactoring (REFACTOR)...
→ Verifying coverage...
✅ Complete (18 minutes, 85% coverage)
📄 Handoff created: tdd-guide → code-reviewer

[Agent 3/4] code-reviewer
→ Reading handoff from tdd-guide...
→ Reviewing code quality...
→ Checking patterns adherence...
✅ Complete (4 minutes, 2 minor issues found and fixed)
📄 Handoff created: code-reviewer → security-reviewer

[Agent 4/4] security-reviewer
→ Reading handoff from code-reviewer...
→ OWASP Top 10 scan...
→ Dependency vulnerability check...
✅ Complete (6 minutes, No issues found)

🎉 ORCHESTRATION COMPLETE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Total Duration: 35 minutes
Status: SUCCESS
Recommendation: READY TO SHIP

📊 View full report: .claude/orchestration/2026-02-16-103000/final-report.md
🔍 View handoffs: .claude/orchestration/2026-02-16-103000/handoffs/

Next steps:
1. Review artifacts
2. Run: /verify
3. Create PR: gh pr create
```

---

## Related Commands

- `/plan` - Manual planning (alternative to automated planner)
- `/tdd` - Manual TDD workflow (alternative to automated tdd-guide)
- `/verify` - Final verification before PR
- `/security` - Manual security review
- `/checkpoint` - Save progress

---

**Note**: Orchestration is powerful but complex. For simple tasks, manual commands may be faster. Use orchestration for tasks that genuinely benefit from multi-agent coordination.

*Adapted from [Everything Claude Code](https://github.com/affaan-m/everything-claude-code)*
