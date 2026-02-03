# Configuration Guide

Smart Skill works out of the box with sensible defaults. This guide covers optional customization options.

## Task Storage Location

By default, task data is stored in `.claude/smart-tasks/` within your project directory.

### Directory Structure

```
your-project/
└── .claude/
    └── smart-tasks/
        └── 2026-01-30_task-name/
            ├── plan.md
            ├── shared-context.md
            ├── progress.json
            ├── tasks/
            │   ├── task-1.md
            │   └── ...
            └── summary.md
```

### Gitignore Recommendation

Add to your `.gitignore` to avoid committing task data:

```gitignore
# Claude Code Smart Skill task data
.claude/smart-tasks/
```

## Complexity Thresholds

Current thresholds are fixed:

| Complexity | High-level Items | Subtasks |
|------------|------------------|----------|
| Low | ≤ 1 | 0 (direct execution) |
| Medium | 2-3 | 2-3 |
| High | ≥ 4 | 4-5 |

## Timeout Settings

- **Task timeout**: 30 minutes per subtask
- **Retry attempts**: 2 times before asking user

## Project Root Detection

Smart Skill auto-detects project root by searching for these markers (in priority order):

1. `.git` directory
2. `CLAUDE.md` file
3. `README.*`, `LICENSE`, `.editorconfig`, `.gitignore`
4. `pyproject.toml`, `requirements.txt` (Python)
5. `package.json` (Node.js)
6. `pom.xml`, `build.gradle` (JVM)
7. `Cargo.toml`, `go.mod`, `go.work` (Rust/Go)
8. `.project`, `.idea` (IDE)

### Override Detection

If auto-detection fails, navigate to your project root before running `/smart`:

```bash
cd /path/to/your/project
/smart your task description
```

## MCP Tool Integration

Smart Skill integrates with optional MCP tools for enhanced functionality:

### Sequential Thinking

Used for structured analysis during planning phase.

**When available:**
- Provides step-by-step reasoning
- Better task decomposition

**Fallback behavior:**
- Uses manual analysis template
- Outputs "Scope/Dependencies/Risks/Testing" analysis

### Shrimp Task Manager

Used for task persistence and management.

**When available:**
- Full task persistence
- Progress tracking across sessions
- Task history management

**Fallback behavior:**
- In-memory task tracking
- No persistence between sessions
- Basic progress display

## Parallel Execution

### Concurrency Limit

Maximum 5 subtasks run in parallel. This balances:
- Execution speed
- Resource usage
- Context management

### Dependency Scheduling

Tasks are scheduled based on their dependency graph:

```
Independent tasks (batch 1) → Dependent tasks (batch 2) → Final tasks (batch 3)
```

Example:
```
Task 1 (no deps)    ─┐
Task 2 (no deps)    ─┼─→ Task 3 (deps: 1,2) ─→ Task 4 (deps: 3)
```

## Cleanup Policy

- Completed tasks retained for **30 days**
- Use `/smart clean` for manual cleanup
- Cleanup requires confirmation before deletion

### Automatic Cleanup

Currently not supported. Use `/smart clean` periodically.

## Best Practices

### 1. Use Descriptive Task Names

```bash
# Good
/smart --name "user-auth-oauth2" Implement OAuth2 authentication

# Less ideal
/smart Implement auth
```

### 2. Preview Before Complex Tasks

```bash
# Always preview high-risk changes
/smart --dry-run Refactor the entire database layer
```

### 3. Keep Tasks Focused

```bash
# Good - focused scope
/smart Implement email notification service

# Too broad - consider splitting manually
/smart Implement entire notification system with email, SMS, push, webhooks
```

### 4. Use Simple Mode for Quick Fixes

```bash
# Don't over-engineer simple tasks
/smart simple Fix typo in error message
```

### 5. Review Shared Context

After planning phase, review the generated `shared-context.md` to ensure:
- Terminology is correct
- Interface contracts match your codebase
- Code standards align with your project

## Troubleshooting

### Tasks Not Persisting

1. Check write permissions in project directory
2. Ensure `.claude/` directory is writable
3. Verify disk space availability

### Slow Execution

1. Check network connectivity (for MCP tools)
2. Consider using `simple` mode for straightforward tasks
3. Review task complexity - may need manual splitting

### Conflicts During Aggregation

When multiple subtasks modify the same file:
1. Smart Skill will pause and ask for resolution
2. Review the conflicting changes
3. Choose which version to keep or merge manually

### Resume Not Working

1. Check if `progress.json` exists in task directory
2. Verify task name matches exactly
3. Use `/smart list` to see available tasks
