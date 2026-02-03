# Example: Complex Feature Implementation

This example demonstrates using `/smart` for complex multi-step tasks.

## Scenario

You need to implement an order reminder feature with email and SMS notifications.

## Command

```bash
/smart --name "order-reminder" Implement order reminder feature with email and SMS notifications, including scheduled jobs and user preferences
```

## Expected Behavior

Smart Skill will:

1. **Assess complexity** - Evaluate across 5 dimensions
2. **Create plan** - Generate detailed execution plan
3. **Split tasks** - Break into manageable subtasks
4. **Execute in parallel** - Run independent tasks concurrently
5. **Aggregate results** - Merge and report

## Sample Output

### Phase 0: Complexity Assessment

```
/smart Project Detection
- Current directory: /home/user/order-system
- Project root: /home/user/order-system
- Detection basis: .git directory
- Search scope: Entire project

/smart Complexity Assessment
- Task: Order reminder feature with notifications
- Complexity: High
- Assessment:
  - Change Scope: High (8+ files across multiple packages)
  - Dependency Impact: High (notification service, scheduler, user service)
  - Uncertainty: Medium (notification provider integration)
  - Testing Impact: High (new test suites needed)
  - Risk Level: Medium (affects user communications)
- Decision: Split into 4-5 subtasks
```

### Phase 1: Deep Planning

```
/smart Planning
- Task Name: order-reminder
- Estimated Subtasks: 4

Generating shared context...

## Shared Context Generated

### Objective
Implement order reminder system that sends email/SMS notifications based on user preferences and scheduled triggers.

### Terminology
| Term | Definition |
|------|------------|
| Reminder | A scheduled notification about an order |
| Channel | Notification delivery method (email/SMS) |
| Preference | User's notification settings |

### Interface Contracts
- ReminderService.scheduleReminder(orderId, reminderType, scheduledTime)
- NotificationService.send(userId, channel, message)
- PreferenceService.getUserPreferences(userId)

### Subtasks

1. **Data Model & Repository** (No dependencies)
   - Create Reminder entity
   - Create ReminderRepository
   - Database migration script

2. **User Preferences** (No dependencies)
   - Add notification preferences to User entity
   - Create PreferenceService
   - API endpoints for preference management

3. **Notification Integration** (Depends on: 1, 2)
   - Integrate email provider (SendGrid/SES)
   - Integrate SMS provider (Twilio)
   - Create NotificationService facade

4. **Scheduler & API** (Depends on: 1, 2, 3)
   - Implement ReminderScheduler
   - Create REST API endpoints
   - Add admin management UI

Confirm plan and proceed? [Y/n]
```

### Phase 2: Parallel Execution

```
/smart Execution
- Parallel batch 1: Tasks 1, 2 (no dependencies)
- Parallel batch 2: Task 3 (after 1, 2 complete)
- Parallel batch 3: Task 4 (after 3 completes)

[Task 1] Data Model & Repository
- Status: In Progress
- Creating Reminder.java...
- Creating ReminderRepository.java...
- Creating migration V1__create_reminder_table.sql...
- Status: Complete (45s)

[Task 2] User Preferences
- Status: In Progress
- Updating User.java with preferences...
- Creating PreferenceService.java...
- Creating PreferenceController.java...
- Status: Complete (38s)

[Task 3] Notification Integration
- Status: In Progress
- Creating EmailNotificationProvider.java...
- Creating SmsNotificationProvider.java...
- Creating NotificationService.java...
- Status: Complete (52s)

[Task 4] Scheduler & API
- Status: In Progress
- Creating ReminderScheduler.java...
- Creating ReminderController.java...
- Adding Quartz job configuration...
- Status: Complete (61s)
```

### Phase 3: Result Aggregation

```
/smart Summary
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Task: order-reminder
## Status: Complete
## Total Duration: 3m 16s

### Subtask Results

| # | Task | Status | Duration | Files |
|---|------|--------|----------|-------|
| 1 | Data Model & Repository | ✅ Complete | 45s | 3 |
| 2 | User Preferences | ✅ Complete | 38s | 4 |
| 3 | Notification Integration | ✅ Complete | 52s | 4 |
| 4 | Scheduler & API | ✅ Complete | 61s | 5 |

### Files Modified/Created

**New Files (14):**
- src/main/java/com/example/model/Reminder.java
- src/main/java/com/example/repository/ReminderRepository.java
- src/main/java/com/example/service/ReminderService.java
- src/main/java/com/example/service/PreferenceService.java
- src/main/java/com/example/service/NotificationService.java
- src/main/java/com/example/notification/EmailNotificationProvider.java
- src/main/java/com/example/notification/SmsNotificationProvider.java
- src/main/java/com/example/scheduler/ReminderScheduler.java
- src/main/java/com/example/controller/ReminderController.java
- src/main/java/com/example/controller/PreferenceController.java
- src/main/resources/db/migration/V1__create_reminder_table.sql
- src/test/java/com/example/service/ReminderServiceTest.java
- src/test/java/com/example/service/NotificationServiceTest.java
- src/test/java/com/example/controller/ReminderControllerTest.java

**Modified Files (2):**
- src/main/java/com/example/model/User.java
- src/main/resources/application.yml

### Key Decisions
1. Used Quartz for job scheduling (existing dependency)
2. Created provider abstraction for notifications (easy to swap providers)
3. Added user preferences as embedded object in User entity

### Recommendations
1. Configure SendGrid/Twilio API keys in environment variables
2. Set up monitoring for scheduled job failures
3. Consider adding rate limiting for SMS notifications

### Risks
1. SMS costs may increase with high volume - consider batching
2. Email deliverability depends on domain reputation

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Task data saved to: .claude/smart-tasks/2026-01-30_order-reminder/
```

## Persisted Files

After completion, you can find:

```
.claude/smart-tasks/2026-01-30_order-reminder/
├── plan.md                 # Full planning document
├── shared-context.md       # Context shared across tasks
├── progress.json           # Execution progress (for resume)
├── tasks/
│   ├── task-1.md          # Data Model task details
│   ├── task-2.md          # Preferences task details
│   ├── task-3.md          # Notification task details
│   └── task-4.md          # Scheduler task details
└── summary.md             # Final summary report
```

## Resuming Interrupted Tasks

If the task was interrupted (e.g., network issue, timeout):

```bash
# Check task status
/smart list

# Output:
# | Status | Task Name | Created | Progress |
# |--------|-----------|---------|----------|
# | ⏸ | order-reminder | 2026-01-30 | 2/4 Interrupted |

# Resume from where it stopped
/smart resume order-reminder
```
