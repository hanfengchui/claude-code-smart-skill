# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-01-30

### Added
- Universal project root detection supporting multiple project types
- Rollback strategy with Git integration
- Fallback descriptions for when MCP tools are unavailable

### Changed
- Improved encoding and readability
- Restructured documentation to reduce redundancy
- Unified language usage (English for technical terms)

### Fixed
- Project root detection now works correctly in subdirectories
- Complexity tiering logic improved for edge cases

## [1.1.0] - 2026-01-30

### Added
- `--dry-run` preview mode for planning without execution
- `help` command for quick reference
- Timeout mechanism (30 minutes per task)
- Quick reference card in documentation

### Changed
- Improved command parsing logic
- Better error messages for invalid commands

## [1.0.0] - 2026-01-30

### Added
- Initial release
- Complexity assessment across 5 dimensions
- Smart task splitting (2-5 subtasks based on complexity)
- Parallel execution (up to 5 concurrent tasks)
- Result aggregation with conflict detection
- Progress persistence and task resume
- Shared context generation
- Task history management (`list`, `resume`, `clean`)
- Integration with MCP tools (sequential-thinking, shrimp-task-manager)
