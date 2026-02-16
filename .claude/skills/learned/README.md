# Learned Skills

This directory contains auto-generated skills extracted from project patterns and session learnings.

## How Skills Are Created

### 1. From Git History (`/skill-create`)

Automatically analyzes git commits to extract:
- Commit conventions
- File organization patterns
- Workflow sequences
- Architecture decisions
- Testing patterns

**Usage**: `/skill-create`

### 2. From Sessions (`/learn`)

Manually extracts patterns from current session:
- Error resolution techniques
- Debugging approaches
- Library workarounds
- Project-specific discoveries

**Usage**: `/learn`

## Skill Format

Each skill follows this structure:

```markdown
---
name: skill-name
description: Brief description
version: 1.0.0
source: git-analysis | session-learning
---

# Skill Title

## Problem
What problem this solves

## Solution
The pattern/technique

## Example
Code example

## When to Use
Trigger conditions
```

## Best Practices

- ✅ **Keep skills focused** - One pattern per file
- ✅ **Update periodically** - Re-run `/skill-create` as project evolves
- ✅ **Review before commit** - Verify auto-generated skills are accurate
- ❌ **Don't extract trivial patterns** - Only valuable, reusable insights
- ❌ **Don't duplicate existing skills** - Check `.claude/skills/` first

## Skill Lifecycle

1. **Generate**: `/skill-create` or `/learn`
2. **Review**: Check accuracy and relevance
3. **Commit**: Add to version control
4. **Share**: Team members get updated skills on pull
5. **Evolve**: Update as patterns change

## Related Commands

- `/skill-create` - Generate from git history
- `/learn` - Extract from current session
- `/update-codemaps` - Generate architecture docs

---

**Note**: These skills are project-specific and should be committed to version control.
