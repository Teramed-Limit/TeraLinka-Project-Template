---
name: strategic-compact
description: Suggests manual context compaction at logical intervals to preserve context through task phases rather than arbitrary auto-compaction.
---

# Strategic Compact Skill

Suggests manual `/compact` at strategic points in your workflow rather than relying on arbitrary auto-compaction.

## When to Activate

- Running long sessions that approach context limits (200K+ tokens)
- Working on multi-phase tasks (research → plan → implement → test)
- Switching between unrelated tasks within the same session
- After completing a major milestone and starting new work
- When responses slow down or become less coherent (context pressure)

## Why Strategic Compaction?

Auto-compaction triggers at arbitrary points:
- Often mid-task, losing important context
- No awareness of logical task boundaries
- Can interrupt complex multi-step operations

Strategic compaction at logical boundaries:
- **After exploration, before execution** — Compact research context, keep implementation plan
- **After completing a milestone** — Fresh start for next phase
- **Before major context shifts** — Clear exploration context before different task

## When to Compact

Use this table to decide when to compact:

| Phase Transition | Compact? | Why |
|-----------------|----------|-----|
| Research → Planning | Yes | Research context is bulky; plan is the distilled output |
| Planning → Implementation | Yes | Plan is in file/TodoWrite; free up context for code |
| Backend Done → Frontend Start | Maybe | Keep if frontend needs backend context; compact if independent |
| Implementation → Testing | Maybe | Keep if tests reference recent code; compact if switching focus |
| Debugging → Next feature | Yes | Debug traces pollute context for unrelated work |
| Mid-implementation | No | Losing variable names, file paths, and partial state is costly |
| After a failed approach | Yes | Clear the dead-end reasoning before trying a new approach |

## What Survives Compaction

Understanding what persists helps you compact with confidence:

| Persists | Lost |
|----------|------|
| CLAUDE.md instructions | Intermediate reasoning and analysis |
| `.claude/rules/` files | File contents you previously read |
| TodoWrite task list (if exists) | Multi-step conversation context |
| Git state (commits, branches) | Tool call history and counts |
| Files on disk | Nuanced user preferences stated verbally |
| `.claude/state/pre-compact-summary.md` (via PreCompact hook) | Exploration research not saved to files |

## Best Practices

1. **Compact after planning** — Once plan is finalized, compact to start fresh
2. **Compact after debugging** — Clear error-resolution context before continuing
3. **Don't compact mid-implementation** — Preserve context for related changes
4. **Use PreCompact hook** — Automatically saves state before compaction (already configured in this project)
5. **Write before compacting** — Save important context to files before compacting
6. **Use `/compact` with a summary** — Add a custom message: `/compact "Focus on implementing auth middleware next"`

## Compaction Decision Examples

### Example 1: After Research
```
User: "Research how to implement JWT authentication in ASP.NET Core"
Claude: [Researches for 30 messages, reads docs, explores patterns]
Claude: [Writes research summary to .claude/jwt-research.md]

👍 GOOD TIME TO COMPACT
Reasoning: Research is saved, ready to implement
```

### Example 2: During Implementation
```
User: "Implement user registration API endpoint"
Claude: [Creates controller, service, validator - 15 messages]
User: "Now add the login endpoint"

👎 BAD TIME TO COMPACT
Reasoning: Login endpoint likely references registration patterns
```

### Example 3: After Failed Approach
```
User: "Try using Redis for caching"
Claude: [Tries for 20 messages, doesn't work well]
User: "Let's use in-memory caching instead"

👍 GOOD TIME TO COMPACT
Reasoning: Failed approach context not needed for new approach
```

## Integration with PreCompact Hook

This project already has a PreCompact hook configured in `.claude/settings.json` that saves state to `.claude/state/pre-compact-summary.md` before compaction.

The hook saves:
- Current branch
- Modified files
- Staged files

This ensures important git state is preserved even after compaction.

## How to Compact

```bash
# Simple compact
/compact

# Compact with context message
/compact "Finished backend, starting frontend implementation"

# Compact with detailed summary
/compact "Auth endpoints complete (JWT working), now moving to frontend auth UI"
```

## Signs You Need to Compact

- Responses become slower or less coherent
- Claude seems to "forget" earlier context
- Session has >100 tool calls
- Switching to unrelated task
- Completed major milestone

## Alternative: Split Work into Multiple Sessions

Instead of compacting mid-session, you can:
1. Finish current phase
2. Create a checkpoint (commit or `/checkpoint create`)
3. Start new session for next phase
4. Previous session context naturally excluded

---

**Remember**: Compaction is a trade-off. You gain fresh context space but lose conversational history. Time it strategically for maximum benefit.
