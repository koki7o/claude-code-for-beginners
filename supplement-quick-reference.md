# Quick Reference Guide

**The stuff you'll actually look up mid-session.**

---

## Starting and Stopping

### Start Claude Code
```bash
claude
```

### Start in a specific directory
```bash
cd /path/to/project
claude
```

### Start a long task in the cloud (keeps running with your laptop closed)
```bash
claude --cloud "Fix the flaky checkout test. Done when npm test passes 5 runs in a row."
```

### Exit Claude Code
```text
/exit
```
Or press `Ctrl+C`

---

## Essential Commands

### Built-in Slash Commands

| Command | Description |
|---------|-------------|
| `/exit` | Exit Claude Code |
| `/help` | Show help information |
| `/clear` | Reset context - start fresh between unrelated tasks |
| `/compact [focus]` | Summarize context with optional focus (e.g., `/compact Focus on API changes`) |
| `/cost` | Show current token usage and costs |
| `/effort low\|high\|max\|auto` | Adjust reasoning depth (low = fast/cheap, max = deepest reasoning) |
| `/effort ultracode` | Let Claude run multi-agent workflows for big tasks (uses more tokens) |
| `/btw` | Side question - answer appears in overlay, never enters history |
| `/rewind` | Open checkpoint menu to restore conversation, code, or both |
| `/context` | Visualize current context usage |
| `/usage` | Session cost, plan limits, and what's eating them |
| `/model` | Switch model mid-session |
| `/plan [task]` | Enter plan mode directly, optionally with a task |
| `/memory` | Edit CLAUDE.md files and auto memory |
| `/init` | Generate CLAUDE.md for current project |
| `/rename` | Rename current session for easy resuming |
| `/recap` | One-line summary of the session so far |
| `/export [file]` | Save the conversation as plain text |
| `/tasks` | Background work in one list: shells, subagents (even finished ones), workflows, loops, the active goal |
| `/agents` | Reminder: ask Claude to create/manage subagents, or edit `.claude/agents/` |
| `/skills` | List skills with token cost (`t` sorts by tokens) |
| `/plugin` | Browse, install, and manage plugins |
| `/reload-plugins` | Apply plugin changes without restarting |
| `/mcp` | Manage MCP servers (`/mcp reconnect <server>`) |
| `/hooks` | Browse configured hooks |
| `/doctor` | Setup checkup; `/doctor prompt-audit` reviews your CLAUDE.md, skills, agents |
| `/batch` | Parallel large-scale changes across many files |
| `/deep-research <q>` | Built-in workflow: cross-checked, cited research report |
| `/workflows` | Watch running and past workflows |
| `/goal <condition>` | Keep working until a finish line is met (`/goal` shows status, `/goal clear` stops it) |
| `/loop` | Run a prompt on a recurring interval (recurring tasks expire after 30 days) |
| `/schedule` | Create cloud scheduled tasks (formerly "routines"; `/routines` still works) |
| `/code-review` | Review your current diff for bugs (`--fix` applies the fixes) |
| `/simplify` | Clean up changed code: reuse, simplification, efficiency |
| `/artifacts` | List your published artifact pages |
| `/verify` | Build and run your app to see a change working, not just tests passing |
| `/ship` | Commit, push, open a PR, review it, then fix failing checks and comments (never merges) |
| `/steward` | Watch an open PR and fix what comes back, without the review first |
| `/permissions` | View and edit allow, ask and deny rules, and see what auto mode blocked recently |
| `/sandbox` | Run shell commands in a sandbox that limits which files and hosts they can reach |
| `/auto-mode-setup` | Draft rules that tell auto mode which repos and hosts you trust |

---

## Common Prompts

### File Operations

**Create a new file:**
```text
Create a file called [filename] that [does what]
```

**Read a file:**
```text
Show me [filename]
What's in [filename]?
```

**Edit a file:**
```text
In [filename], change [X] to [Y]
Add [feature] to [filename]
Fix the [issue] in [filename]
```

**Find files:**
```text
Find all [type] files
Show me all files containing [text]
List all test files
```

---

### Code Operations

**Understand code:**
```text
Explain what [filename/function] does
How does [feature] work in this codebase?
What does this code do?
```

**Write new code:**
```text
Create a [function/class/component] that [does what]
Write a [type] function for [purpose]
```

**Fix issues:**
```text
Fix the bug in [filename]
Debug why [issue] is happening
The app crashes when [scenario], help me fix it
```

**Refactor:**
```text
Refactor [code/file] to [improvement]
Improve the structure of [file]
Make this code more readable
```

---

### Project Operations

**Initialize project:**
```text
Create a new [project type] project
Set up a [framework] application with [features]
Initialize a [language] project with [dependencies]
```

**Install dependencies:**
```text
Install [package name]
Add [library] to this project
Install all dependencies
```

**Run commands:**
```text
Run the application
Start the development server
Execute the tests
Build the project
```

---

### Git Operations

**Status and changes:**
```text
Show me git status
What files have changed?
Show me the diff
```

**Commit:**
```text
Create a commit with these changes
Write a commit message for my changes
```

**Pull Request:**
```text
Create a pull request for these changes
Write a PR description
```

**Branches:**
```text
Create a new branch called [name]
Switch to [branch]
```

---

### Understanding Codebases

**Explore:**
```text
Help me understand this codebase
Explain the project structure
What does this project do?
```

**Find code:**
```text
Where is [feature] implemented?
Find all uses of [function/class]
Show me where [X] is defined
```

**Dependencies:**
```text
What dependencies does this use?
What version of [package] is installed?
```

---

### Testing and Debugging

**Run tests:**
```text
Run all tests
Run tests for [file/feature]
Create tests for [code]
```

**Debug:**
```text
Help me debug [issue]
Why is [error] happening?
This code isn't working: [description]
```

**Errors:**
```text
Explain this error message: [error]
Fix this error: [error]
```

---

### Documentation

**Create docs:**
```text
Write a README for this project
Document this function
Add comments to this code
```

**Generate:**
```text
Create API documentation
Write usage examples
Generate a changelog
```

---

## Tool-Specific Requests

You don't usually need to name tools directly -- Claude Code picks the right one. But if you want to steer it, here's how.

**Read tool:**
```text
Read [filename] and show me [specific part]
```

**Write tool:**
```text
Write a new file [filename] with [content]
```

**Edit tool:**
```text
Edit [filename] to add [feature]
```

**Grep tool:**
```text
Search for [text] in all files
Find all [pattern] occurrences
```

**Glob tool:**
```text
Find all files matching [pattern]
List all *.js files
```

**Bash tool:**
```text
Run [command]
Execute [script]
```

**Task/Agent:**
```text
Explore this codebase thoroughly
Plan the implementation for [feature]
Research and implement [solution]
```

---

## Effective Prompting Patterns

These are reusable shapes for prompts. Fill in the blanks and you're good.

### The Specific Pattern
```text
In [file], add a [feature] that [does X] when [condition]
```

### The Exploratory Pattern
```text
Help me understand [concept/code], then [action]
```

### The Iterative Pattern
```text
Create a basic [thing]
[After reviewing] Now add [enhancement]
[After testing] Fix [issue]
```

### The Context Pattern
```text
I'm building [project]. I need to [goal].
The current structure is [description].
Please [specific request].
```

---

## Authentication

### Option 1: Claude Subscription (Pro/Max/Teams/Enterprise)
```bash
# Just run claude - it opens a browser to log in
claude
```

### Option 2: API Key
```bash
# macOS/Linux
export ANTHROPIC_API_KEY="your-key"

# Windows PowerShell
$env:ANTHROPIC_API_KEY="your-key"
```

### Check auth status
```bash
# Inside Claude Code, type:
/status
```

## Configuration

### Config file location
```text
~/.claude/settings.json
```

### Set config values
```bash
claude config set [key] [value]
```

---

## CLAUDE.md and Rules

### Creating CLAUDE.md
```text
Create a CLAUDE.md for this project with:
- Build/test/lint commands
- Code style preferences
- Architecture patterns to follow
- Common pitfalls to avoid
```

### Rules Directory
```text
.claude/rules/
├── code-style.md        # Formatting conventions
├── error-handling.md    # Error handling standards
├── testing.md           # Testing requirements
└── security.md          # Security rules
```

### Rule File Format
```markdown
---
paths: ["src/**/*.ts"]
---

Your rules here as bullet points
```

### Skills and Hooks

**Create a skill:**
```text
.claude/skills/skill-name/SKILL.md with frontmatter:
---
description: What this skill does
---
```

**Common hooks** (add to `.claude/settings.json`):
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{ "type": "command", "command": "npm run lint --quiet 2>/dev/null || true" }]
      }
    ],
    "Stop": [
      {
        "hooks": [{ "type": "command", "command": "echo 'Session complete'" }]
      }
    ]
  }
}
```

---

## Model Routing

| Task Type | Tier | Why |
|-----------|------|-----|
| Quick scans, formatting | Fast | Quick, cheap |
| Daily coding, reviews | Balanced | Good balance |
| Architecture, complex bugs | Most-capable | Deep reasoning |

Pick by tier, not name - run `/model` to see which models map to each tier (names change as new models ship).

```text
Use a fast-tier agent to scan for unused imports
Use a balanced-tier agent to review the auth module
Use a most-capable-tier agent to plan the database migration
```

---

## Best Practices

### Do's

- Be specific about what you want
- Give context about your project
- Review changes before accepting
- Ask for explanations when you're learning
- Use version control (Git)
- Test changes incrementally
- Break big tasks into steps

### Don'ts

- Don't give vague instructions
- Don't skip testing after changes
- Don't blindly accept all changes
- Don't forget to commit working code
- Don't ask for too many changes at once
- Don't ignore error messages

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Esc` | Stop current generation |
| `Esc + Esc` | Open rewind/checkpoint menu |
| `Shift+Tab` | Cycle permission modes (Manual → Accept edits → Plan → Auto) |
| `Ctrl+G` | Open plan in external editor |
| `Ctrl+O` | Toggle verbose mode (see thinking) |
| `Ctrl+B` | Background current task |
| `Alt+T` | Toggle thinking on/off |
| `Ctrl+C` | Cancel current operation (press again at idle prompt to exit) |
| `Ctrl+D` | Exit Claude Code |
| `Up Arrow` | Previous command |
| `Down Arrow` | Next command |

---

## Common File Patterns

### Glob Patterns

```text
*.js                 # All .js files in current directory
**/*.py              # All .py files recursively
src/**/*.tsx         # All .tsx files in src/
**/test/**           # All files in test directories
**/*test*            # All files with 'test' in name
```

### Grep Patterns (Regex)

```text
function.*login      # Functions containing 'login'
import.*from         # Import statements
TODO|FIXME           # TODO or FIXME comments
class\s+\w+          # Class definitions
```

---

## Token Saving Tips

- **`/clear` between unrelated tasks** - stale context wastes tokens on every message
- **Start on the balanced tier, step up to most-capable only for hard problems** - the balanced tier handles most everyday work at a fraction of the cost
- **`/effort low` for simple lookups** - reduces reasoning tokens significantly
- **Proactive `/compact` at ~50% context** - don't wait for auto-compact at 95%
- **`/btw` for questions that don't need to stay in context** - zero context cost
- **Delegate verbose output to subagents** - test output, logs stay in the subagent's context
- **Keep CLAUDE.md under 200 lines** - move specialized workflows to skills (loaded on-demand)
- **Reference files with `@path`** - `@src/auth.ts` includes the file directly without Claude searching

---

## Troubleshooting Quick Fixes

### Claude Code won't start
```bash
# Check version
claude --version

# Run diagnostics
claude doctor

# Reinstall (macOS/Linux)
curl -fsSL https://claude.ai/install.sh | bash

# Reinstall (Windows PowerShell)
irm https://claude.ai/install.ps1 | iex
```

### Authentication not working
```bash
# If using subscription: log out and log back in
# Inside Claude Code, type: /logout
# Then restart: claude

# If using API key: set it again
export ANTHROPIC_API_KEY="your-key"

# Check current auth status inside Claude Code:
# /status
```

### Changes not applying
```text
Please show me the file to verify the changes
```

### Command failed
```text
Can you explain the error and try a different approach?
```

---

## Project-Specific Templates

### React Component
```text
Create a React functional component called [Name] that:
- Accepts props: [list props]
- Displays [UI elements]
- Handles [events]
```

### API Endpoint
```text
Add a new [HTTP method] endpoint at [path] that:
- Accepts [parameters]
- Returns [data]
- Handles errors
```

### Database Model
```text
Create a [ORM] model for [entity] with fields:
- [field]: [type]
- [field]: [type]
Include validation and relationships.
```

### Test Suite
```text
Create tests for [function/component] that verify:
- [test case 1]
- [test case 2]
- Edge cases and errors
```

---

## Language-Specific Patterns

### Python
```text
Create a Python script that [purpose]
Use [libraries]
Include error handling and logging
```

### JavaScript/Node
```text
Create a Node.js [type] using [framework]
Use ES6+ syntax
Include async/await for async operations
```

### TypeScript
```text
Create a TypeScript [type] with proper types
Use interfaces for [data structures]
Enable strict mode
```

---

## Quick Debugging Checklist

When something's broken, work through this:

1. **Read the error:** `What does this error mean?`
2. **Check the file:** `Show me [filename] around line [X]`
3. **Find similar code:** `Find other places where [X] works`
4. **Check dependencies:** `Are all dependencies installed?`
5. **Test in isolation:** `Create a simple test for [feature]`
6. **Ask for help:** `Help me debug [specific issue]`

---

## Resources

### Official Documentation
- [Claude Code GitHub](https://github.com/anthropics/claude-code)
- [Claude API Docs](https://docs.anthropic.com)

### This Course
- [Main README](README.md) - Course overview
- [Troubleshooting Guide](supplement-troubleshooting.md) - Detailed solutions
- [Challenge Solutions](supplement-challenge-solutions.md) - Practice answers
