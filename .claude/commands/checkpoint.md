# Checkpoint Command

Create or verify a checkpoint in your workflow.

## Usage

`/checkpoint [create|verify|list] [name]`

## Create Checkpoint

When creating a checkpoint:

1. Run verification checks to ensure current state is clean:
   - Frontend: `cd frontend && yarn build && npx tsc --noEmit`
   - Backend: `cd backend && dotnet build`

2. Create a git stash or commit with checkpoint name:
   ```bash
   git add -A
   git stash push -m "checkpoint: $CHECKPOINT_NAME"
   # OR
   git commit -m "checkpoint: $CHECKPOINT_NAME"
   ```

3. Log checkpoint to `.claude/checkpoints.log`:
   ```bash
   mkdir -p .claude
   echo "$(date +%Y-%m-%d-%H:%M) | $CHECKPOINT_NAME | $(git rev-parse --short HEAD)" >> .claude/checkpoints.log
   ```

4. Report checkpoint created

## Verify Checkpoint

When verifying against a checkpoint:

1. Read checkpoint from log
2. Compare current state to checkpoint:
   - Files added since checkpoint
   - Files modified since checkpoint
   - Test pass rate now vs then
   - Coverage now vs then

3. Report:
```
CHECKPOINT COMPARISON: $NAME
============================
Files changed: X
Frontend:
  Tests: [X/Y passed]
  Coverage: X%
Backend:
  Tests: [X/Y passed]
Build: [PASS/FAIL]
```

## List Checkpoints

Show all checkpoints with:
- Name
- Timestamp
- Git SHA
- Status (current, behind, ahead)

## Workflow

Typical checkpoint flow:

```
[Start] --> /checkpoint create "feature-start"
   |
[Implement Backend] --> /checkpoint create "backend-done"
   |
[Implement Frontend] --> /checkpoint create "frontend-done"
   |
[Test] --> /checkpoint verify "backend-done"
   |
[Refactor] --> /checkpoint create "refactor-done"
   |
[PR] --> /checkpoint verify "feature-start"
```

## Arguments

$ARGUMENTS:
- `create <name>` - Create named checkpoint
- `verify <name>` - Verify against named checkpoint
- `list` - Show all checkpoints
- `clear` - Remove old checkpoints (keeps last 5)

## Integration with Other Commands

- Create checkpoint after `/verify` passes
- Verify checkpoint before `/security` review
- Create checkpoint after each major phase
