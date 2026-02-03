# Installation Guide

## Prerequisites

- [Claude Code CLI](https://claude.ai/code) installed and configured
- Terminal access (bash, zsh, PowerShell, or cmd)

## Installation Methods

### Method 1: Quick Install (Recommended)

**macOS / Linux:**

```bash
# Create commands directory if it doesn't exist
mkdir -p ~/.claude/commands

# Download smart.md directly
curl -o ~/.claude/commands/smart.md \
  https://raw.githubusercontent.com/YOUR_USERNAME/claude-code-smart-skill/main/smart.md

# Verify installation
ls -la ~/.claude/commands/smart.md
```

**Windows (PowerShell):**

```powershell
# Create commands directory if it doesn't exist
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\commands"

# Download smart.md directly
Invoke-WebRequest `
  -Uri "https://raw.githubusercontent.com/YOUR_USERNAME/claude-code-smart-skill/main/smart.md" `
  -OutFile "$env:USERPROFILE\.claude\commands\smart.md"

# Verify installation
Get-Item "$env:USERPROFILE\.claude\commands\smart.md"
```

**Windows (Command Prompt):**

```cmd
:: Create commands directory if it doesn't exist
mkdir "%USERPROFILE%\.claude\commands" 2>nul

:: Download using curl (Windows 10+)
curl -o "%USERPROFILE%\.claude\commands\smart.md" ^
  https://raw.githubusercontent.com/YOUR_USERNAME/claude-code-smart-skill/main/smart.md

:: Verify installation
dir "%USERPROFILE%\.claude\commands\smart.md"
```

### Method 2: Git Clone

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/claude-code-smart-skill.git

# Copy to commands directory
cp claude-code-smart-skill/smart.md ~/.claude/commands/

# (Optional) Keep repo for updates
cd claude-code-smart-skill
git pull  # Run this periodically to get updates
cp smart.md ~/.claude/commands/
```

### Method 3: Manual Download

1. Go to the [repository](https://github.com/YOUR_USERNAME/claude-code-smart-skill)
2. Click on `smart.md`
3. Click the "Raw" button
4. Save the file (Ctrl+S / Cmd+S)
5. Move to your commands directory:
   - macOS/Linux: `~/.claude/commands/`
   - Windows: `%USERPROFILE%\.claude\commands\`

## Verify Installation

Start a new Claude Code session and run:

```bash
/smart help
```

You should see the help output with available commands.

## Updating

To update to the latest version:

**Quick Update:**

```bash
# macOS/Linux
curl -o ~/.claude/commands/smart.md \
  https://raw.githubusercontent.com/YOUR_USERNAME/claude-code-smart-skill/main/smart.md

# Windows PowerShell
Invoke-WebRequest `
  -Uri "https://raw.githubusercontent.com/YOUR_USERNAME/claude-code-smart-skill/main/smart.md" `
  -OutFile "$env:USERPROFILE\.claude\commands\smart.md"
```

**Git Update:**

```bash
cd claude-code-smart-skill
git pull
cp smart.md ~/.claude/commands/
```

## Uninstallation

Simply remove the file:

```bash
# macOS/Linux
rm ~/.claude/commands/smart.md

# Windows PowerShell
Remove-Item "$env:USERPROFILE\.claude\commands\smart.md"

# Windows Command Prompt
del "%USERPROFILE%\.claude\commands\smart.md"
```

## Troubleshooting

### Command not found

If `/smart` doesn't work after installation:

1. **Check file location**: Ensure `smart.md` is in the correct directory
2. **Restart Claude Code**: Start a new session
3. **Check file permissions**: Ensure the file is readable

```bash
# macOS/Linux - Check and fix permissions
chmod 644 ~/.claude/commands/smart.md
```

### Permission denied

On macOS/Linux, you may need to create the directory with proper permissions:

```bash
mkdir -p ~/.claude/commands
chmod 755 ~/.claude/commands
```

### File encoding issues

Ensure the file is saved with UTF-8 encoding. If you see garbled characters:

1. Open `smart.md` in a text editor
2. Save as UTF-8 (without BOM)
3. Restart Claude Code

## Optional: Enhanced Features

For enhanced functionality, consider installing these MCP tools:

### Sequential Thinking

Provides structured analysis capabilities.

```bash
# Installation varies by MCP server setup
# Refer to sequential-thinking documentation
```

### Shrimp Task Manager

Provides persistent task management.

```bash
# Installation varies by MCP server setup
# Refer to shrimp-task-manager documentation
```

Smart Skill works without these tools but will use fallback methods with reduced functionality.
