# Claude Code Smart Skill

> Intelligent task executor for Claude Code - Auto-assess complexity, split tasks, parallel execution, and aggregate results.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Compatible-blue.svg)](https://claude.ai/code)

[中文文档](README_CN.md)

## Why Smart Skill?

When working with complex tasks in Claude Code, long context can lead to:
- **Understanding bias** - Important details get lost in lengthy conversations
- **Information pollution** - Unrelated context affects decision making
- **Cognitive overload** - Too much information to process at once

Smart Skill solves these problems by:
- **Splitting tasks** into independent subtasks with clean context
- **Parallel execution** for better efficiency
- **Structured planning** to ensure nothing is missed

## Features

- **Automatic Complexity Assessment** - Evaluates task complexity across 5 dimensions (scope, dependencies, uncertainty, testing, risk)
- **Smart Task Splitting** - Breaks complex tasks into 2-5 manageable subtasks
- **Parallel Execution** - Runs independent subtasks concurrently (up to 5)
- **Progress Persistence** - Resume interrupted tasks anytime with `/smart resume`
- **Shared Context** - Maintains consistency across all subtasks
- **Conflict Detection** - Identifies and resolves conflicts during aggregation
- **Dry-run Mode** - Preview plans without execution

## Installation

### Quick Install

Copy `smart.md` to your Claude Code commands directory:

**macOS / Linux:**
```bash
mkdir -p ~/.claude/commands
curl -o ~/.claude/commands/smart.md https://raw.githubusercontent.com/hanfengchui/claude-code-smart-skill/main/smart.md
```

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\commands"
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/hanfengchui/claude-code-smart-skill/main/smart.md" -OutFile "$env:USERPROFILE\.claude\commands\smart.md"
```

### Manual Install

1. Download `smart.md` from this repository
2. Copy to `~/.claude/commands/` (macOS/Linux) or `%USERPROFILE%\.claude\commands\` (Windows)
3. Restart Claude Code or start a new session

## Quick Start

```bash
# Auto-assess complexity and execute (recommended)
/smart Implement user authentication with JWT

# Preview plan without execution
/smart --dry-run Refactor the payment module

# Force simple mode for small tasks
/smart simple Fix the typo in README

# Force complex mode for large refactoring
/smart complex Rebuild the entire API layer

# View task history
/smart list

# Resume an interrupted task
/smart resume "user-auth"

# Clean old tasks (>30 days)
/smart clean
```

## Command Reference

| Command | Description |
|---------|-------------|
| `/smart <task>` | Auto-assess complexity and execute |
| `/smart --dry-run <task>` | Plan only, no execution |
| `/smart --name "name" <task>` | Execute with custom task name |
| `/smart simple <task>` | Force simple mode (no splitting) |
| `/smart complex <task>` | Force complex mode (must split) |
| `/smart list` | View task history |
| `/smart resume <name>` | Resume interrupted task |
| `/smart clean` | Clean tasks older than 30 days |
| `/smart help` | Show help |

## How It Works

### Phase 0: Complexity Assessment

Evaluates 5 dimensions to determine task complexity:

| Dimension | Low | Medium | High |
|-----------|-----|--------|------|
| Change Scope | 1-2 files | 3-5 files | 6+ files |
| Dependency Impact | None | 1 module | Multiple modules |
| Uncertainty | Clear requirements | Some unknowns | Many unknowns |
| Testing Impact | No changes | Some updates | Major changes |
| Risk Level | Minimal | Moderate | Significant |

**Complexity Determination:**
- **Low** (≤1 high): Execute directly
- **Medium** (2-3 high): Split into 2-3 subtasks
- **High** (≥4 high): Split into 4-5 subtasks

### Phase 1: Deep Planning

For medium/high complexity tasks:
1. Creates detailed execution plan
2. Generates shared context document
3. Splits into independent subtasks
4. Maps dependencies between tasks

### Phase 2: Parallel Execution

- Schedules tasks based on dependency graph
- Runs up to 5 subtasks in parallel
- Each subtask receives shared context
- Auto-retry on failure (max 2 times)
- 30-minute timeout per task

### Phase 3: Result Aggregation

- Collects all subtask results
- Detects conflicts (same file modified, interface inconsistencies)
- Generates comprehensive summary report
- Prompts for user decision on conflicts

## Directory Structure

Task data is persisted in `.claude/smart-tasks/`:

```
.claude/smart-tasks/
└─ 2026-01-30_user-auth/
   ├─ plan.md              # Planning document
   ├─ shared-context.md    # Shared context for all tasks
   ├─ progress.json        # Progress state (for resume)
   ├─ tasks/
   │  ├─ task-1.md         # Subtask 1 result
   │  ├─ task-2.md         # Subtask 2 result
   │  └─ ...
   └─ summary.md           # Final summary report
```

## Optional Dependencies

Smart Skill works standalone but integrates with these MCP tools for enhanced functionality:

| Tool | Purpose | Fallback |
|------|---------|----------|
| `sequential-thinking` | Structured analysis | Manual analysis template |
| `shrimp-task-manager` | Task persistence | In-memory tracking |

## Examples

### Example 1: Simple Bug Fix

```bash
/smart simple Fix the null pointer exception in UserService.java
```

Output:
```
/smart Complexity Assessment
- Task: Fix null pointer exception
- Complexity: Low
- Executing directly without splitting...

[Fixes the bug directly]
```

### Example 2: Feature Implementation

```bash
/smart Implement order reminder feature with email and SMS notifications
```

Output:
```
/smart Complexity Assessment
- Task: Order reminder feature
- Complexity: Medium
- Assessment:
  - Change Scope: Medium (4 files)
  - Dependency Impact: Medium (notification module)
  - Uncertainty: Low
  - Testing Impact: Medium
  - Risk Level: Low

/smart Planning
- Subtask 1: Create reminder data model and repository
- Subtask 2: Implement notification service integration
- Subtask 3: Add API endpoints and scheduling

[Executes subtasks in parallel]

/smart Summary
- Status: Complete
- Files modified: 4
- Tests added: 8
- Duration: ~3 minutes
```

### Example 3: Dry Run Preview

```bash
/smart --dry-run Refactor authentication to use OAuth2
```

Output:
```
/smart Complexity Assessment
- Task: OAuth2 authentication refactor
- Complexity: High

/smart Plan Preview (dry-run)
- Subtask 1: Add OAuth2 dependencies and configuration
- Subtask 2: Implement OAuth2 provider integration
- Subtask 3: Migrate existing auth endpoints
- Subtask 4: Update frontend auth flow
- Subtask 5: Add integration tests

[No execution - preview only]
```

## FAQ

### Q: Why can't Smart Skill find my files?

Smart Skill auto-detects project root by looking for markers like `.git`, `package.json`, `pom.xml`, etc. If detection fails:
1. Check the project detection output at start
2. Navigate to project root before running `/smart`

### Q: Can I customize the complexity thresholds?

Currently thresholds are fixed. Custom thresholds may be added in future versions.

### Q: How do I cancel a running task?

Press `Ctrl+C` to interrupt. Use `/smart list` and `/smart resume` to continue later.

### Q: What happens if a subtask fails?

Smart Skill auto-retries up to 2 times. If still failing, it pauses and asks for your decision.

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Built for [Claude Code](https://claude.ai/code) by Anthropic
- Inspired by task management best practices and parallel execution patterns

## Related Projects

- [Claude Code](https://claude.ai/code) - The AI coding assistant
- [shrimp-task-manager](https://github.com/shrimp-cloud/shrimp-task-manager) - MCP task management tool
