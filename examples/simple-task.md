# Example: Simple Bug Fix

This example demonstrates using `/smart simple` for straightforward tasks.

## Scenario

You have a null pointer exception in `UserService.java` that needs fixing.

## Command

```bash
/smart simple Fix the null pointer exception in UserService.java line 42
```

## Expected Behavior

Since `simple` mode is specified, Smart Skill will:

1. **Skip complexity assessment** - Assumes low complexity
2. **Execute directly** - No task splitting
3. **Fix the issue** - Apply the fix immediately

## Sample Output

```
/smart Project Detection
- Current directory: /home/user/my-project/src/main/java
- Project root: /home/user/my-project
- Detection basis: pom.xml
- Search scope: Entire project

/smart Execution (Simple Mode)
- Task: Fix null pointer exception in UserService.java
- Mode: Simple (no splitting)
- Status: Executing...

Analyzing UserService.java:42...
Found issue: `user.getName()` called without null check

Applying fix:
- Added null check before accessing user properties
- Updated related unit test

/smart Complete
- Files modified: 1 (UserService.java)
- Tests updated: 1 (UserServiceTest.java)
- Status: Success
```

## When to Use Simple Mode

- Single file changes
- Obvious bug fixes
- Small refactoring
- Documentation updates
- Configuration changes

## When NOT to Use Simple Mode

- Changes affecting multiple modules
- New feature implementation
- Complex refactoring
- Tasks with unclear requirements
