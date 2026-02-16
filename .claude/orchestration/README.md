# Orchestration Artifacts

This directory stores artifacts from multi-agent orchestration workflows executed via `/orchestrate`.

## Directory Structure

Each orchestration run creates a timestamped directory:

```
.claude/orchestration/
├── 2026-02-16-103000/          # Orchestration run timestamp
│   ├── handoffs/               # Agent-to-agent handoff documents
│   │   ├── 01-planner-to-tdd-guide.md
│   │   ├── 02-tdd-guide-to-code-reviewer.md
│   │   └── 03-code-reviewer-to-security-reviewer.md
│   ├── agent-outputs/          # Individual agent outputs
│   │   ├── planner-output.md
│   │   ├── tdd-guide-output.md
│   │   ├── code-reviewer-output.md
│   │   └── security-reviewer-output.md
│   └── final-report.md         # Aggregated orchestration report
└── README.md                   # This file
```

## Handoff Documents

Handoff documents are structured communications between agents in the pipeline.

**Format**:
```markdown
## HANDOFF: {source-agent} → {target-agent}

### Context
Brief summary of what was done

### Task Description
Original task from user

### Findings
Key discoveries or decisions

### Files Created/Modified
List of changed files with descriptions

### Metrics
- Tests: X passed, Y failed
- Coverage: Z%
- Build status
- etc.

### Open Questions
Questions for next agent

### Recommendations
Suggested next steps
```

## Final Report

The final report aggregates all agent outputs into a comprehensive summary.

**Sections**:
- Executive Summary
- Agent Outputs (per agent)
- Files Changed
- Test Results
- Security Status
- Code Quality
- Recommendation (SHIP / NEEDS WORK / BLOCKED)

## Workflow Types

### Feature Workflow
```
planner → tdd-guide → code-reviewer → security-reviewer
```

### Bugfix Workflow
```
planner → tdd-guide → code-reviewer
```

### Refactor Workflow
```
architect → code-reviewer → tdd-guide
```

### Security Workflow
```
security-reviewer → architect → code-reviewer
```

## Usage

**Run orchestration**:
```bash
/orchestrate feature "Add user authentication"
```

**Resume failed orchestration**:
```bash
/orchestrate list
/orchestrate resume abc123 --from tdd-guide
```

**View artifacts**:
```bash
# List recent orchestrations
ls -la .claude/orchestration/

# View specific handoff
cat .claude/orchestration/2026-02-16-103000/handoffs/01-planner-to-tdd-guide.md

# View final report
cat .claude/orchestration/2026-02-16-103000/final-report.md
```

## Retention Policy

**Recommendation**:
- Keep orchestration artifacts for completed features (valuable documentation)
- Delete failed/abandoned orchestrations after 30 days
- Commit successful orchestration reports to version control (optional)

**Cleanup**:
```bash
# Remove orchestrations older than 30 days
find .claude/orchestration/ -type d -mtime +30 -exec rm -rf {} +

# Remove all artifacts (start fresh)
rm -rf .claude/orchestration/*
```

## Git Integration

**Add to .gitignore** (if you don't want to commit artifacts):
```
.claude/orchestration/
!.claude/orchestration/README.md
```

**Or commit selectively** (recommended for important features):
```bash
# Commit final reports only
git add .claude/orchestration/*/final-report.md
```

## Best Practices

1. **Review handoffs** - Understand agent reasoning and decisions
2. **Save important orchestrations** - Valuable project documentation
3. **Use final report for PRs** - Comprehensive change summary
4. **Clean up regularly** - Prevent directory bloat
5. **Learn from failures** - Failed orchestrations show what went wrong

## Related Commands

- `/orchestrate` - Run multi-agent workflow
- `/orchestrate list` - List recent orchestrations
- `/orchestrate resume` - Resume failed orchestration
- `/checkpoint` - Save manual checkpoints (different from orchestration)

---

**Note**: Orchestration artifacts are local and not shared by default. Commit to version control if you want team visibility.
