---
description: Intelligent task executor - Auto-assess complexity, split tasks, parallel execution, aggregate results; reduce cognitive load from long context.
---

# /smart - Intelligent Task Executor

Reduce understanding bias caused by long context through task splitting and parallel execution. Each subtask has independent context, avoiding information pollution.
To ensure instruction precision: key terms/commands/parameters/tool names are kept in English, with Chinese explanations on first occurrence.

## Quick Reference

| Command | Description |
|---------|-------------|
| `/smart <task>` | Auto-assess complexity and execute |
| `/smart --dry-run <task>` | Plan only, no execution (preview) |
| `/smart simple <task>` | Force simple mode (no splitting) |
| `/smart complex <task>` | Force complex mode (must split) |
| `/smart list` | View task history |
| `/smart resume <name>` | Resume interrupted task |
| `/smart clean` | Clean tasks older than 30 days |
| `/smart help` | Show help |

## Usage

```bash
# Auto-assess complexity (recommended)
/smart Help me implement the order reminder feature

# Specify task name
/smart --name "Order Reminder" Implement personal and business reminder features

# Plan only, no execution (preview mode)
/smart --dry-run Refactor authentication module

# Force simple mode (skip splitting)
/smart simple Fix this bug

# Force complex mode (must split)
/smart complex Refactor the entire authentication module

# View task history
/smart list

# Resume interrupted task
/smart resume Order Reminder

# Clean expired tasks
/smart clean

# Show help
/smart help
```

## Core Process Overview

1) Phase 0: Complexity Assessment
2) Phase 1: Deep Planning (medium/high complexity only)
3) Phase 2: Parallel Execution (medium/high complexity only)
4) Phase 3: Result Aggregation

## Tool Dependencies and Fallback Strategy

- When `mcp__sequential-thinking__sequentialthinking` unavailable: Use manual analysis template, output "Scope/Dependencies/Risks/Testing" four elements.
- When `mcp__shrimp-task-manager__*` unavailable: Output task split list directly in response, maintain progress manually (no persistence).
- When parallel tools unavailable: Switch to serial execution, still retain task splitting and shared context.

## Execution Steps

### Step 0: Detect Project Root Directory (Critical)

**Before executing any operation, must first detect and confirm project root directory.**
This prevents search scope from being limited when executing in subdirectories, causing missed files.

#### Detection Method

Search upward from current directory, match any marker by priority to identify project root:

| Priority | Marker | Description |
|----------|--------|-------------|
| 1 | `.git` directory | Git repository root |
| 2 | `CLAUDE.md` file | Claude Code project marker |
| 3 | `README.*` / `LICENSE` / `.editorconfig` / `.gitignore` | Common project markers |
| 4 | `pyproject.toml` / `requirements.txt` | Python project root |
| 5 | `package.json` | Node.js project root |
| 6 | `pom.xml` / `build.gradle` | JVM project root |
| 7 | `Cargo.toml` / `go.mod` / `go.work` | Rust / Go project root |
| 8 | `.project` / `.idea` | IDE project root |

#### Multi-module Handling

If multiple submodules detected (e.g., multiple subdirectories containing `package.json`/`pom.xml`/`pyproject.toml`):
1) List module inventory (relative paths)
2) Mark which module current directory is in
3) Ask user to select target module or confirm using global root

#### Output Template

```
/smart Project Detection
- Current directory: /path/to/current/subdir
- Project root: /path/to/project
- Detection basis: .git directory
- Search scope: Entire project
```

#### Key Rules

1) **All search operations must use absolute path of project root**
```
# Correct: specify path parameter as project root
Glob(pattern: "**/*.java", path: "/path/to/project")
Grep(pattern: "className", path: "/path/to/project")

# Wrong: no path specified, uses current working directory
Glob(pattern: "**/*.java")
```

2) **If project root not found**
- Use current directory as search root
- Output warning and confirm search scope with user

### Step 1: Parse Command Arguments

Parse user input, extract:
- `--name`: Task name (optional, auto-generate if not specified)
- `--dry-run`: Plan only, no execution (preview mode)
- `simple`: Force simple mode
- `complex`: Force complex mode
- `list`: View task history
- `resume <name>`: Resume task
- `clean`: Clean expired tasks
- `help`: Show help
- Remaining parts treated as task description

### Step 2: Handle Special Commands

#### `help`
- Output command format and examples

#### `list`
- Read `.claude/smart-tasks/` directory and list task history

Example:
```
Task History
| Status | Task Name | Created | Progress |
|--------|-----------|---------|----------|
| ✅ | Order Reminder | 2026-01-28 | 5/5 Complete |
| ⏸ | Auth Refactor | 2026-01-29 | 2/4 Interrupted |
| 🔄 | Report Optimization | 2026-01-30 | 3/5 In Progress |
```

#### `resume <name>`
- Read `progress.json`, restore shared context and execution progress
- Continue from interruption point (Phase 2)

#### `clean`
- Scan `.claude/smart-tasks/`
- Delete tasks created more than 30 days ago
- Output cleanup results and confirm

### Step 3: Phase 0 - Complexity Assessment

Use **objective dimensions + tier judgment** to reduce subjective bias.

#### Assessment Dimensions (Low/Medium/High each)
- **Change Scope**: Number of files/modules
- **Dependency Impact**: Upstream/downstream/third-party/cross-service impact
- **Uncertainty Level**: Requirement or technical uncertainty
- **Testing Impact**: Whether new tests or test refactoring needed
- **Risk Level**: Failure impact scope, rollback cost

#### Complexity Determination
- **Low**: High-level items ≤ 1
- **Medium**: High-level items 2-3
- **High**: High-level items ≥ 4

#### Handling Strategy
- **Low**: Execute directly, no splitting
- **Medium**: Split into 2-3 subtasks
- **High**: Split into 4-5 subtasks

#### Output Template
```
/smart Complexity Assessment
- Task: [Task summary]
- Complexity: Medium
- Assessment points:
  - Change Scope: Medium (3-5 files)
  - Dependency Impact: Medium (affects 1 module)
  - Uncertainty Level: Low
  - Testing Impact: Medium
  - Risk Level: Low
```

### Step 4: Phase 1 - Deep Planning (Medium/High Complexity Only)

#### 4.1 Task Planning
Prefer calling `mcp__shrimp-task-manager__plan_task`; use manual template if unavailable.

#### 4.2 Task Analysis and Splitting
Prefer calling `mcp__shrimp-task-manager__analyze_task` and `mcp__shrimp-task-manager__split_tasks`; output structured task list directly if unavailable.

**Splitting Principles**
- Each subtask should be completable in 1-2 working days
- Single subtask should not span too many technical domains
- Maximum 5 subtasks
- Clearly mark dependencies

#### 4.3 Generate Shared Context (shared-context.md)

```markdown
# Shared Context

## Objective
[Clear task objective description]

## Terminology
| Term | Definition |
|------|------------|
| ... | ... |

## Interface Contracts (Optional)
[Unified interface definitions: function names, parameters, return values]

## Code Standards (Optional)
- Naming: [specific conventions]
- File organization: [specific conventions]
- Error handling: [specific conventions]

## Database Standards (Optional)
- Naming: [convention]
- Charset: [utf8mb4 / other]
- Migration: [tooling / process]

## Dependency Graph
Task 1 -> Task 3
Task 2 -> Task 3
Task 3 -> Task 4
```

#### 4.4 Pre-execution Confirmation and Minimum Reversible Actions
Output before actual modifications:
- List of directories to be modified (minimum reversible boundary)
- Estimated number of files to create/modify
- Whether to use Git (suggest creating branch or stash point if available)

Proceed to execution phase after user confirmation.

### Step 5: Phase 2 - Parallel Execution (Medium/High Complexity Only)

#### 5.1 Dependency Scheduling
- Schedule by dependency graph, max 5 parallel subtasks
- Each task carries shared context
- Single task timeout: 30 minutes without response considered timeout

#### 5.2 Agent Prompt Template

```
You are executing a subtask of /smart command.

## Shared Context
[Content of shared-context.md]

## Current Subtask
- Task Name: [name]
- Description: [description]
- Acceptance Criteria: [criteria]
- Related Files: [files]

## Requirements
1. Follow standards in shared context
2. Output clear result summary
3. Mark undecidable issues as "NEEDS_USER_CONFIRMATION"
4. Do not modify unrelated files
```

#### 5.3 Failure Handling and Rollback Hints
- Auto-retry max 2 times
- Still failing: Pause and ask user
- Rollback strategy (by priority):
  1) Has Git: Use branch/stash point to revert
  2) No Git: Rollback to pre-execution backup (only after user confirmation)
  3) Prompt manual rollback steps

#### 5.4 Result Saving
Save to `tasks/task-{n}.md` after each task completes, including:
- Status and duration
- Execution summary
- Modified file list
- Key decisions
- Issues pending confirmation

### Step 6: Phase 3 - Result Aggregation

#### 6.1 Aggregation
- Collect all subtask results
- Merge output summary

#### 6.2 Conflict Detection
- Same file modified by multiple tasks
- Inconsistent interface definitions
- Naming conflicts

Ask user to choose or manually merge when conflicts occur.

#### 6.3 Generate Final Report
`summary.md` includes:
- Task overview
- Subtask results table
- Artifacts and change list
- Key decisions
- Recommendations and risk alerts

## User Confirmation Timing

| Timing | Confirm? | Description |
|--------|----------|-------------|
| After planning complete | Yes | Ensure understanding alignment, correct direction |
| After each task completes | No | Auto-continue, no interruption |
| Encounter undecidable issue | Yes | Prevent direction deviation |
| After 2 retry failures | Yes | Need manual decision |
| Conflict found during aggregation | Yes | Need manual selection |
| Final completion | No | Output results directly |

## Persistence Directory Structure

```
.claude/smart-tasks/
└─ {YYYY-MM-DD}_{task_name}/
   ├─ plan.md              # Planning document
   ├─ shared-context.md    # Shared context (used by all tasks)
   ├─ progress.json        # Progress state (for resume)
   ├─ tasks/
   │  ├─ task-1.md
   │  ├─ task-2.md
   │  └─ ...
   └─ summary.md           # Final summary report
```

## Cleanup Strategy

- Completed tasks retained for 30 days
- Use `/smart clean` for manual cleanup
- Output list of tasks to delete and request confirmation before cleanup

## Related Commands

| Scenario | Recommended Command |
|----------|---------------------|
| Complex feature development | `/smart` |
| Simple bug fix | `/smart simple` |
| Code review | `code-reviewer` agent |
| Build error fix | `build-error-resolver` agent |
| Test-driven development | `tdd-guide` agent |

## FAQ

### Q: Why can't I find files?
Common cause is executing in subdirectory, limiting search scope. `/smart` auto-detects project root and expands search scope. If auto-detection fails, manually switch to project root before executing.

### Q: How to confirm current search scope?
`/smart` outputs project detection info at start, including current directory, project root, and detection basis.

### Q: What project types are supported?
Git, Node.js, Maven, Gradle, Rust, Go, Python, and common IDE projects (`.idea`/`.project`).

### Q: What if task is interrupted?
Use `/smart list` to view task history, then `/smart resume <task name>` to resume.

### Q: How to only see plan without execution?
Use `/smart --dry-run <task description>`.

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.2 | 2026-01-30 | Fix encoding and readability, structure deduplication, universal project root detection, complexity tiering, rollback strategy and fallback description, language unification |
| 1.1 | 2026-01-30 | Add `--dry-run` preview mode, `help` command, timeout mechanism, quick reference card |
| 1.0 | 2026-01-30 | Initial version, support complexity assessment, task splitting, parallel execution, result aggregation |
