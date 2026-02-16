# Performance Optimization

## Model Selection Strategy

**Haiku** (lightweight, fast, cost-effective):
- Simple search/exploration tasks
- Lightweight agents with frequent invocation
- Worker agents in multi-agent workflows

**Sonnet** (best coding model):
- Main development work
- Code generation and editing
- Build error resolution

**Opus** (deepest reasoning):
- Complex architectural decisions
- Planning and analysis
- Security reviews requiring deep reasoning

## Context Window Management

Avoid last 20% of context window for:
- Large-scale refactoring
- Feature implementation spanning multiple files
- Debugging complex interactions

Lower context sensitivity tasks:
- Single-file edits
- Independent utility creation
- Documentation updates
- Simple bug fixes

## Strategic Compaction

Use `/compact` at logical boundaries:
- After research/exploration, before implementation
- After completing a milestone, before next phase
- After debugging, before continuing development
- NEVER mid-implementation (preserves context)

See `strategic-compact` skill for detailed guidance.

## Build Troubleshooting

If build fails:
1. Use `/build-fix` command or **build-error-resolver** agent
2. Analyze error messages carefully
3. Fix incrementally (one error at a time)
4. Verify after each fix
