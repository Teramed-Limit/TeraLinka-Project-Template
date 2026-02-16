---
description: Restate requirements, assess risks, and create step-by-step implementation plan. WAIT for user CONFIRM before touching any code.
---

# Plan Command

This command invokes the **planner** agent to create a comprehensive implementation plan before writing any code.

## What This Command Does

1. **Restate Requirements** - Clarify what needs to be built
2. **Identify Risks** - Surface potential issues and blockers
3. **Create Step Plan** - Break down implementation into phases
4. **Wait for Confirmation** - MUST receive user approval before proceeding

## When to Use

Use `/plan` when:
- Starting a new feature
- Making significant architectural changes
- Working on complex refactoring
- Multiple files/components will be affected
- Requirements are unclear or ambiguous
- Need to coordinate backend + frontend changes

## How It Works

The planner agent will:

1. **Analyze the request** and restate requirements in clear terms
2. **Break down into phases** with specific, actionable steps
3. **Identify dependencies** between backend and frontend components
4. **Assess risks** and potential blockers
5. **Estimate complexity** (High/Medium/Low)
6. **Present the plan** and WAIT for your explicit confirmation

## Plan Structure

The plan will follow this format:

```markdown
# Implementation Plan: [Feature Name]

## Overview
Brief summary of the feature

## Requirements
- Functional requirements
- Non-functional requirements

## Architecture Changes
### Backend (Clean Architecture)
- Core layer changes
- Application layer changes
- Infrastructure layer changes
- Api layer changes

### Frontend (React)
- Component changes
- Hook changes
- State changes
- API client changes

## Implementation Steps
### Phase 1: Backend - Data Layer
1. Step 1 (file path, action, dependencies, risk)
2. Step 2

### Phase 2: Backend - API Layer
...

### Phase 3: Frontend - Data Fetching
...

### Phase 4: Frontend - UI Components
...

## Testing Strategy
- Backend tests
- Frontend tests
- Integration tests

## Risks & Mitigations
- Risk 1: Description → Mitigation
- Risk 2: Description → Mitigation

## Success Criteria
- [ ] Criterion 1
- [ ] Criterion 2
```

## Important Notes

**CRITICAL**: The planner agent will **NOT** write any code until you explicitly confirm the plan with "yes" or "proceed" or similar affirmative response.

If you want changes, respond with:
- "modify: [your changes]"
- "different approach: [alternative]"
- "skip phase 2 and do phase 3 first"

## Integration with Other Commands

After planning:
- Use `/tdd` to implement with test-driven development
- Use `/build-fix` if build errors occur
- Use `/code-review` to review completed implementation
- Use `/security` for security review
- Use `/verify` for comprehensive verification

## Related Agents

This command invokes the `planner` agent located at:
`.claude/agents/planner.md`
