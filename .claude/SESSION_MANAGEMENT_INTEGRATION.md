# Session Management Integration

This document describes the session management functionality integrated into the TeraLinka React + ASP.NET Core project template.

## Overview

Session management provides cross-session continuity by automatically capturing session context (tasks, files modified, tools used) and making it available in subsequent sessions. This helps maintain context across development sessions and enables powerful session tracking and recall.

## Components

### 1. Library Files (`/scripts/lib/`)

#### `utils.js`
Cross-platform utility functions for file operations, git commands, and system interactions:
- **Platform detection**: Windows, macOS, Linux
- **Directory management**: Ensures `.claude/sessions/` exists
- **File operations**: Read, write, append, replace text
- **Git integration**: Repository name, modified files detection
- **Date/time utilities**: Formatted timestamps for session naming

#### `package-manager.js`
Detects and manages Node.js package managers for the frontend:
- **Supported**: npm, pnpm, yarn, bun
- **Detection priority**: Environment variable → project config → package.json → lock file → global preference → default (npm)
- **Monorepo-aware**: Checks `frontend/` directory first for React app
- **Safe command generation**: Prevents shell injection

#### `session-aliases.js`
Manages memorable aliases for sessions:
- **Alias validation**: Alphanumeric, dash, underscore only
- **Atomic writes**: Backup and restore on failure
- **Metadata tracking**: Creation and update timestamps
- **Cleanup support**: Remove aliases for deleted sessions

#### `session-manager.js`
Core session CRUD operations:
- **Session parsing**: Extracts metadata from markdown files
- **List/filter/search**: Pagination, date filtering, ID search
- **Content extraction**: Tasks, files modified, tools used
- **Statistics**: Line count, item counts, file size

### 2. Hook Scripts (`/scripts/hooks/`)

#### `session-start.js`
Runs when a new Claude session starts:
- Loads most recent session summary (last 7 days)
- Reports available learned skills
- Lists session aliases
- Detects and reports package manager configuration
- **Adaptation**: Uses frontend package manager for React + ASP.NET Core monorepo

#### `session-end.js`
Runs when Claude session ends:
- Extracts session transcript (JSONL format)
- Captures user messages, tools used, files modified
- Creates or updates session file with summary
- Preserves session metadata (timestamps, line counts)
- **Adaptation**: Tracks both frontend (React/TypeScript) and backend (C#/ASP.NET Core) files

### 3. Commands (`/commands/`)

#### `sessions.md`
Provides `/sessions` command for managing session history:

**Actions:**
- `list` - Display all sessions with metadata
- `load <id|alias>` - Load session content by ID or alias
- `alias <id> <name>` - Create memorable alias for session
- `alias --remove <name>` - Remove alias
- `info <id|alias>` - Show detailed session statistics
- `aliases` - List all session aliases

**Examples:**
```bash
# List all sessions
/sessions list

# Create alias for today's session
/sessions alias 2026-02-16 react-refactor

# Load session by alias
/sessions load react-refactor

# Show session info
/sessions info react-refactor
```

## Session File Format

Sessions are stored as markdown in `~/.claude/sessions/` with filename format:
```
YYYY-MM-DD-<short-id>-session.tmp
```

Example: `2026-02-16-a1b2c3d4-session.tmp`

**Content structure:**
```markdown
# Session: 2026-02-16
**Date:** 2026-02-16
**Started:** 14:30
**Last Updated:** 16:45

---

## Session Summary

### Tasks
- Integrate session management into TeraLinka template
- Add package manager detection for React frontend

### Files Modified
- /frontend/src/components/Button.tsx
- /backend/src/Api/Controllers/UserController.cs

### Tools Used
Edit, Write, Read, Bash

### Stats
- Total user messages: 15
```

## Configuration

### Package Manager Detection (Frontend)

Priority order:
1. `CLAUDE_PACKAGE_MANAGER` environment variable
2. `.claude/package-manager.json` (project-specific)
3. `package.json` `packageManager` field (checks `frontend/` first)
4. Lock file detection (checks `frontend/` first for `pnpm-lock.yaml`, `yarn.lock`, etc.)
5. `~/.claude/package-manager.json` (global preference)
6. Default to npm

Set project preference:
```json
// .claude/package-manager.json
{
  "packageManager": "pnpm",
  "setAt": "2026-02-16T14:30:00.000Z"
}
```

### Session Aliases

Stored in `~/.claude/session-aliases.json`:
```json
{
  "version": "1.0",
  "aliases": {
    "react-refactor": {
      "sessionPath": "2026-02-16-a1b2c3d4-session.tmp",
      "createdAt": "2026-02-16T14:30:00.000Z",
      "updatedAt": "2026-02-16T14:30:00.000Z",
      "title": "React component refactoring"
    }
  },
  "metadata": {
    "totalCount": 1,
    "lastUpdated": "2026-02-16T14:30:00.000Z"
  }
}
```

## Integration with TeraLinka Template

### Monorepo Structure
```
TeraLinka_Project_Template/
├── frontend/               # React 18 + Vite + TypeScript
│   ├── package.json       # Package manager detection here
│   ├── pnpm-lock.yaml     # Lock file detection
│   └── src/
├── backend/               # ASP.NET Core 8.0
│   ├── src/
│   └── tests/
└── .claude/
    ├── scripts/
    │   ├── hooks/
    │   │   ├── session-start.js   # Load previous session
    │   │   └── session-end.js     # Capture session summary
    │   └── lib/
    │       ├── utils.js
    │       ├── package-manager.js # Frontend package manager
    │       ├── session-aliases.js
    │       └── session-manager.js
    └── commands/
        └── sessions.md    # /sessions command
```

### Tracked Files
Session end hook automatically tracks modifications to:
- **Frontend**: `.tsx`, `.ts`, `.jsx`, `.js`, `.css`, `.scss` in `frontend/src/`
- **Backend**: `.cs`, `.csproj` in `backend/src/`
- **Configs**: `package.json`, `appsettings.json`, `*.config`, `*.yml`
- **Documentation**: `*.md`, `*.txt`

### Detected Tools
The session end hook captures all tool usage:
- **Code modifications**: `Edit`, `Write`
- **Code reading**: `Read`, `Glob`, `Grep`
- **Execution**: `Bash`, `NotebookEdit`
- **Web operations**: `WebFetch`, `WebSearch`
- **Task management**: `TaskCreate`, `TaskUpdate`, `TaskList`
- **Skills**: `Skill` invocations

## Usage Examples

### Continuing Previous Work

When you start a new session, the `session-start` hook automatically loads the most recent session summary (if within 7 days). This provides continuity across sessions.

### Creating Work Aliases

For important work sessions, create memorable aliases:
```bash
# After completing feature work
/sessions alias 2026-02-16 user-auth-feature

# Resume later
/sessions load user-auth-feature
```

### Reviewing Session History

List and search through sessions:
```bash
# List all recent sessions
/sessions list

# Filter by date
/sessions list --date 2026-02-16

# Search by session ID
/sessions list --search a1b2
```

### Session Statistics

View detailed session information:
```bash
/sessions info user-auth-feature

# Output:
# Session Information
# ════════════════════
# ID:          a1b2c3d4
# Filename:    2026-02-16-a1b2c3d4-session.tmp
# Date:        2026-02-16
# Modified:    2026-02-16 16:45:00
#
# Content:
#   Lines:         87
#   Total items:   12
#   Completed:     8
#   In progress:   4
#   Size:          4.2 KB
# Aliases:     user-auth-feature
```

## Best Practices

### Session Naming
- Use descriptive aliases for important sessions: `user-auth`, `payment-integration`, `refactor-clean`
- Keep aliases short but meaningful
- Use kebab-case for consistency

### Session Management
- Review session summaries at the start of each day
- Create aliases for multi-session features
- Clean up old sessions periodically (manually delete from `~/.claude/sessions/`)

### Package Manager
- Set project package manager preference in `.claude/package-manager.json`
- Commit this file to version control for team consistency
- Add package manager specification in `frontend/package.json`:
  ```json
  {
    "packageManager": "pnpm@8.15.4"
  }
  ```

### Cross-Session Context
- Session summaries are automatically injected at session start
- Use `/sessions load <alias>` to manually load specific session context
- The most recent 7 days of sessions are considered "recent"

## Security Considerations

- Session files contain task descriptions and file paths (but NOT file contents)
- Session files are stored in `~/.claude/sessions/` (user-only access on Unix/macOS)
- Alias names are validated (alphanumeric, dash, underscore only)
- Package manager commands are validated to prevent shell injection
- No secrets or credentials are captured in session summaries

## Troubleshooting

### Session Not Found
- Check session ID: `/sessions list` to see all sessions
- Verify alias exists: `/sessions aliases`
- Try full session filename: `/sessions load 2026-02-16-a1b2c3d4-session.tmp`

### Package Manager Not Detected
- Check lock file exists in `frontend/` directory
- Set environment variable: `export CLAUDE_PACKAGE_MANAGER=pnpm`
- Create project config: `.claude/package-manager.json`

### Session Summary Not Loading
- Verify session file exists: `ls ~/.claude/sessions/`
- Check session file is not empty
- Ensure session file doesn't contain only blank template

## Future Enhancements

Potential improvements for session management:
- Session search by content (grep through session files)
- Session tagging (add tags to sessions beyond aliases)
- Session export (export session to markdown for sharing)
- Session templates (custom session file templates)
- Session cleanup command (auto-delete old sessions)
- Session merge (combine related sessions)

## Related Documentation

- **CLAUDE.md**: Main project documentation
- **INTEGRATION_SUMMARY.md**: Overview of all integrated features
- **settings.json**: Claude Code configuration with hooks
- **commands/sessions.md**: Full `/sessions` command reference
