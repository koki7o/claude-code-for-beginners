<div align="center">

![Module 12](https://img.shields.io/badge/Module_12-a8502f?style=for-the-badge&labelColor=221c17)
![Time](https://img.shields.io/badge/⏱_50_min-3b3029?style=for-the-badge&labelColor=221c17)
![Difficulty](https://img.shields.io/badge/Advanced-a8502f?style=for-the-badge&labelColor=221c17)

# Customizing Claude Code - Making It Yours

**Learn every way to customize Claude Code's behavior**

[← Previous](module-11-mcp-servers.md) · [🏠 Home](README.md) · [Next →](module-13-languages-and-frameworks.md)

</div>

---

## What You'll Learn

This is where Claude Code goes from a useful tool to *your* tool. CLAUDE.md files (Claude's persistent memory), modular rules, the settings hierarchy, custom skills, commands, hooks, a first look at custom agents - and plugins, which package all of it so you can install someone else's setup (or share yours) in one command. By the end you can control just about every aspect of how Claude behaves in your projects.

---

## Lesson 1: CLAUDE.md & Memory

### The Most Important File in Your Project

The single highest-impact thing you can do with Claude Code is set up a good `CLAUDE.md`. It's Claude's persistent memory, loaded automatically at the start of every session. Without one, Claude opens every conversation knowing nothing about your conventions, your commands, or how your codebase is laid out.

Bootstrap one fast:

```text
/init
```

Or create it by hand in your project root.

---

### Where CLAUDE.md Files Live

Several locations, each with a different scope:

**Project memory** (shared with your team via version control):
```text
./CLAUDE.md              # Project root
./.claude/CLAUDE.md      # Alternative location
```

**Project memory (personal)** -- automatically gitignored:
```text
./CLAUDE.local.md        # Your personal project preferences
```

**User memory** (applies to all your projects):
```text
~/.claude/CLAUDE.md      # Global personal preferences
```

**Managed policy** (organization-wide, admin-deployed):
```text
# macOS: /Library/Application Support/ClaudeCode/CLAUDE.md
# Linux: /etc/claude-code/CLAUDE.md
```

More specific files win over broader ones. Your project `CLAUDE.md` overrides your global one for that project.

---

### What Goes in a Good CLAUDE.md

Keep it under 200 lines. Claude loads this file into every session, so every line costs context, and the longer the file gets, the easier each rule is to miss.

For every line, ask one question: **can Claude see this from the code?** If it can, leave it out. Claude reads your code anyway, and a description of it goes stale the first time you refactor.

| Keep | Leave out |
|------|-----------|
| The exact commands to build, test and lint, and any setup they need | Your folder structure and "where things live" |
| Rules the code doesn't make obvious, with the reason | Your stack and framework (Claude can read `package.json`) |
| Things that aren't in the code at all: a service in another repo that still reads a table, a script nobody may run | "Think hard" or "be thorough" (that's the effort level now) |
| Repo etiquette: branch names, commit and PR format | Step-by-step procedures (a release fits better in a skill) |
| Environment quirks and gotchas | Anything a linter, a test or a hook can check every time |

**Write rules as plain sentences, and say why.** Models from a year ago needed IMPORTANT, NEVER and ALWAYS in capitals before they paid attention. Current models follow a plain sentence, and the capitals now backfire: Claude starts applying the rule in places you never meant it to. The reason does more than the capitals ever did. "Use the `apiFetch` helper in API routes, because it refreshes expired tokens" tells Claude where the helper matters, and also where it doesn't.

**If a rule can never be broken, CLAUDE.md alone won't hold it.** Everything in CLAUDE.md is still the model's judgment. A rule that has to hold every time needs something that doesn't depend on judgment: a deny rule (Lesson 3), a hook (Lesson 6) or a check in CI. Keep one plain sentence in CLAUDE.md as well, so Claude knows the rule exists and why.

> **Already have a CLAUDE.md full of capitals?** Run `/doctor prompt-audit`. It reads your CLAUDE.md files, rules and skills, flags instructions written for older models, files that don't exist anymore and rules that contradict each other, and proposes the edits. Nothing changes until you say yes. It's worth running again every time you move to a newer model. And `/context` shows how much space your instruction files take up.

**Key fact:** CLAUDE.md survives compaction. After `/compact`, Claude re-reads CLAUDE.md from disk. Anything you only said in conversation is summarized and may lose detail. If something matters across sessions, put it in CLAUDE.md.

**Tip:** You can add `<!-- maintainer notes here -->` in CLAUDE.md - HTML comments are stripped before injection into context, so they're invisible to Claude but useful for your team.

A solid CLAUDE.md looks something like:

```markdown
# My App

## Commands
- Build: `npm run build`
- Test: `npm test` (needs Docker running for the Postgres container)
- One test file: `npx vitest run path/to/file.test.ts`
- Lint: `npm run lint`

## Rules
- Use the `apiFetch` helper in API routes, because it refreshes expired tokens. Plain `fetch` is fine in scripts.
- Money is stored as integer cents. Floats in `src/billing/` have caused rounding bugs before.
- The finance export in another repo still reads the `legacy_orders` table, so don't drop or rename its columns.

## Git
- Branches: `feat/...` or `fix/...`
- Conventional commits: `feat:`, `fix:`, `refactor:`
```

Notice what's missing: no architecture section and no list of key files. Claude finds those in seconds. Every line that's left is something it couldn't find, or would get wrong without being told.

Don't cram everything into one file. Use `@imports` to pull in detailed references:

```markdown
See @README.md for project overview and @docs/api-reference.md for API details.
```

Both relative and absolute paths work. Relative paths resolve from the file containing the import. You can even import from your home directory so all worktrees share the same personal instructions:

```markdown
# My personal preferences
- @~/.claude/my-project-notes.md
```

---

### Production CLAUDE.md Examples

What does a mature CLAUDE.md look like on real projects? Condensed examples across stacks. Each line is a command, or a rule with its reason:

**SaaS Next.js (Supabase + Stripe + RLS):**
- Server components use `createServerClient()`, client components use `createBrowserClient()`. Mixing them leaks the service key to the browser.
- Every table has row-level security. Query through the policies, not around them, outside migrations.
- Stripe webhook handlers must be idempotent, because Stripe retries failed deliveries.
- Test commands: `npm test`, `npm run test:e2e`, `npx supabase db reset` for a clean DB

**Go Microservice (gRPC + PostgreSQL):**
- Wrap errors with `fmt.Errorf("operation: %w", err)`, because the on-call dashboard groups errors by that prefix.
- Generate proto code with `make proto`. Never hand-edit `.pb.go` files: the next `make proto` overwrites them.
- Build: `make build`, Test: `make test`, Lint: `golangci-lint run ./...`

**Django API (DRF + Celery):**
- Business logic goes in `services.py`, so the same code runs from views and Celery tasks.
- No external API calls inside request handlers. Put them in a Celery task, because a slow partner API has taken the site down before.
- Data operations are management commands: `python manage.py <command>`. Test with `pytest --reuse-db`.

**Rust API (Axum + SQLx):**
- SQL goes through the `sqlx::query!` macro, so queries are checked at compile time.
- Migrations: `sqlx migrate run`. CI runs `cargo sqlx prepare --check`, so commit the `.sqlx/` folder.
- Build: `cargo build`, Test: `cargo test`, Lint: `cargo clippy -- -D warnings`

---

### How Claude Looks Up Memory

Claude reads CLAUDE.md files recursively up the directory tree from your current working directory. Working in `packages/frontend/`? Claude reads:
- `packages/frontend/CLAUDE.md`
- `packages/CLAUDE.md`
- `CLAUDE.md` (project root)

CLAUDE.md files in subdirectories below your cwd are loaded lazily - only when Claude actually reads files in those directories.

---

### Auto Memory

Claude Code also has auto memory - notes Claude writes for itself as it works. These live at `~/.claude/projects/<project>/memory/` and cover things like debugging insights, project patterns, and architecture notes.

The first 200 lines of `MEMORY.md` in that directory load every session. Use `/memory` to view and edit these files.

---

## Lesson 2: Rules

### Modular Instructions with `.claude/rules/`

On a larger project, one CLAUDE.md file isn't enough. Rules let you split instructions into focused files:

```text
your-project/
├── .claude/
│   ├── CLAUDE.md
│   └── rules/
│       ├── code-style.md
│       ├── testing.md
│       └── security.md
```

Every `.md` file in `.claude/rules/` loads automatically as project memory. You can also create personal rules at `~/.claude/rules/` that apply to all your projects.

---

### Path-Scoped Rules

This is where rules get interesting. Scope them to specific files with YAML frontmatter:

```markdown
---
paths: ["src/api/**/*.ts"]
---

# API Development Rules

- All API endpoints must include input validation
- Use the standard error response format from src/lib/errors.ts
- Include OpenAPI documentation comments
```

Rules with no `paths` field load at the start of every session. Rules with `paths` only load when Claude works with matching files. `paths` is the only frontmatter field a rule reads, so a `description:` line there does nothing.

Supported glob patterns:

| Pattern | Matches |
|---------|---------|
| `**/*.ts` | All TypeScript files in any directory |
| `src/**/*` | All files under `src/` |
| `*.md` | Markdown files in project root only |
| `src/**/*.{ts,tsx}` | TypeScript and TSX files under src |

Organize rules into subdirectories if you like - they're discovered recursively:

```text
.claude/rules/
├── frontend/
│   ├── react.md
│   └── styles.md
├── backend/
│   ├── api.md
│   └── database.md
└── general.md
```

For polyglot projects - multiple languages in one repo - organizing rules by language keeps things clean and stops conventions bleeding across languages:

```text
.claude/rules/
├── common/
│   ├── coding-style.md
│   ├── testing.md
│   ├── security.md
│   └── git-workflow.md
├── typescript/
│   ├── strict-mode.md
│   └── react-patterns.md
├── python/
│   ├── type-hints.md
│   └── django-patterns.md
└── golang/
    ├── error-handling.md
    └── concurrency.md
```

The `common/` directory holds rules that apply regardless of language - commit message format, testing philosophy, security requirements. Language-specific directories hold rules scoped to their file types with `paths` frontmatter (e.g. `paths: ["**/*.ts", "**/*.tsx"]` for the TypeScript rules). Language rules can reference common ones with `@imports`, so your Go error-handling rules can point at `@../common/coding-style.md` for the shared conventions they build on. The structure mirrors how your codebase is actually organized, and it makes it obvious where a new rule belongs.

---

## Lesson 3: Settings

### The 5-Tier Settings Hierarchy

If you've ever wondered "why isn't my setting working?" - it's almost always precedence. Claude Code settings follow a specific order, and higher tiers override lower ones:

| Priority | Location | Scope |
|----------|----------|-------|
| 1 (highest) | Managed settings, deployed by your organization | Everyone it reaches. Nothing below can override it |
| 2 | `--settings` on the command line | This session only |
| 3 | `.claude/settings.local.json` | You, in this project (gitignored) |
| 4 | `.claude/settings.json` | Everyone in this project (committed) |
| 5 (lowest) | `~/.claude/settings.json` | You, in every project |

One thing that surprises people: **lists merge instead of replacing each other.** If the team file has three `deny` rules and your local file has two `allow` rules, you get all five. Your personal file can add rules, but it can't quietly drop the team's deny rules.

---

### Basic Permission Settings

The most useful setting you'll touch is permissions. A practical example:

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run *)",
      "Bash(git commit *)",
      "Edit(/src/**)"
    ],
    "deny": [
      "Bash(git push --force *)",
      "Read(.env)"
    ]
  }
}
```

A few rules to keep straight:
- Deny always wins over allow
- `Bash(npm run *)` -- the space before `*` means "npm run" must be a complete prefix followed by a space
- `Edit(/src/**)` -- gitignore-style patterns, `**` matches recursively
- `WebFetch(domain:example.com)` -- restrict web fetches by domain

Shared team rules go in `.claude/settings.json`. Your personal overrides go in `.claude/settings.local.json`.

### Deny Rules Are for What You Can't Undo

Auto mode now approves most commands for you, so deny rules have one job left: the things you can't take back if Claude gets them wrong once. Wrong code? You revert it. Uncommitted work thrown away, a package published, or a secret read into the transcript? You can't. Those get a rule:

```json
{
  "permissions": {
    "deny": [
      "Read(.env)",
      "Read(.env.*)",
      "Bash(git reset --hard *)",
      "Bash(git clean *)",
      "Bash(git stash drop *)",
      "Bash(npm publish *)"
    ]
  }
}
```

Claude Code checks deny rules before auto mode's classifier ever sees the command, so they hold in every mode. Two limits to know:

- **A Bash rule matches the command's text, not what it does.** `Bash(git clean *)` blocks `git clean -fd`, but a script that runs `git clean` inside it doesn't match. The sandbox (Advanced Module 22) is what limits what a running command can actually reach.
- **Your old "Yes, and don't ask again" clicks are allow rules.** Claude Code saved one each time. A specific one like `Bash(git push *)` also matches `git push --force`, and a matching allow rule lets the command run without auto mode reviewing it. Run `/permissions` now and then, and delete the ones you don't need anymore.

Put deny rules in `.claude/settings.json` at the root of the repo, so the whole team gets them, and start Claude Code from that root folder. Rules for files in your home folder, like `Read(~/.ssh/**)` and `Read(~/.aws/**)`, go in `~/.claude/settings.json`, so they apply in every project.

---

### Permission Modes

You can also set a default mode for how Claude handles permissions overall. Separate from individual allow/deny rules - think of it as the baseline posture:

| Mode | What runs without asking | Best for |
|------|--------------------------|----------|
| `auto` | Everything, with background safety checks | Long tasks, fewer interruptions |
| `default` (shown as **Manual**) | Reads only | Reviewing every action yourself |
| `acceptEdits` | Reads, file edits, and common file commands (`mkdir`, `mv`, `cp`...) | Iterating on code you're watching |
| `plan` | Reads only - Claude plans, doesn't change anything | Exploring before you commit to an approach |
| `dontAsk` | Pre-approved tools only; anything else is denied | Locked-down CI and scripts |
| `bypassPermissions` | Everything, no checks | Disposable containers and VMs only |

**Heads up: auto mode is now where you start.** On recent versions, interactive terminal and VS Code sessions begin in `auto` unless you've set something else. In auto mode a second model - a safety classifier - reviews each action in the background instead of stopping to ask you. It's what makes long tasks run without you babysitting them.

It isn't a free pass, though. Some things are never auto-approved in any mode - `rm` on critical paths, tools you've set to "ask", anything needing your input - and deny rules still block everything they match. If you'd rather approve every step yourself, press `Shift+Tab` to switch to Manual, or set `"defaultMode": "manual"` under `permissions` in your settings.

`bypassPermissions` is strictly for throwaway containers - don't run it on your actual machine.

---

## Lesson 4: Skills

### The Real Skill Format

Skills are custom slash commands that extend what Claude can do. Forget TypeScript files in `~/.config/` - that's not how it works. Skills are Markdown files with YAML frontmatter.

Every skill needs:
```text
.claude/skills/<skill-name>/SKILL.md
```

That's it. A directory with a `SKILL.md` file inside.

---

### Creating Your First Skill

Here's a skill that reviews code:

```bash
mkdir -p .claude/skills/review-code
```

Create `.claude/skills/review-code/SKILL.md`:

```yaml
---
description: Reviews code for quality, security, and best practices. Use when the user asks for a code review or after significant changes.
---

When reviewing code:

1. Run `git diff` to see recent changes
2. Focus on modified files
3. Check for:
   - Security issues (exposed secrets, injection vulnerabilities)
   - Performance problems (unnecessary loops, missing indexes)
   - Code style violations against project conventions
   - Missing error handling
   - Missing tests for new functionality

Provide feedback organized by priority:
- **Critical** (must fix before merge)
- **Warning** (should fix)
- **Suggestion** (nice to have)
```

Use it:
```text
/review-code
```

Or just ask Claude something that matches the description - it loads the skill automatically.

---

### Where Skills Live

| Location | Path | Applies To |
|----------|------|-----------|
| Personal | `~/.claude/skills/<name>/SKILL.md` | All your projects |
| Project | `.claude/skills/<name>/SKILL.md` | This project only |
| Plugin | `<plugin>/skills/<name>/SKILL.md` | Where plugin is enabled |

When skills share a name, higher priority wins: enterprise > personal > project.

Skills in subdirectories of your project are discovered too. Working in `packages/frontend/`? Claude picks up skills from `packages/frontend/.claude/skills/` as well.

---

### Frontmatter Reference

The full menu of frontmatter fields. All optional, but `description` is strongly recommended - without it, Claude has no idea when your skill is relevant:

| Field | What It Does |
|-------|-------------|
| `name` | Display name, becomes the `/slash-command`. Lowercase, hyphens. Max 64 chars |
| `description` | When to use this skill. Claude uses this to decide when to load it |
| `argument-hint` | Autocomplete hint, e.g. `[filename]` or `[issue-number]` |
| `disable-model-invocation` | `true` = only YOU can invoke it (not Claude). Use for `/deploy`, `/ship` |
| `user-invocable` | `false` = hidden from `/` menu. Background knowledge only |
| `allowed-tools` | Tools Claude can use without asking when skill is active |
| `model` | Model override when skill is active |
| `context` | `fork` = run in isolated subagent context |
| `agent` | Which subagent type when `context: fork` (Explore, Plan, general-purpose, or custom) |
| `hooks` | Lifecycle hooks scoped to this skill |

---

### Dynamic Substitutions

Skills would be pretty limited if you couldn't pass data in. These placeholders get replaced at runtime:

| Variable | What It Gets Replaced With |
|----------|---------------------------|
| `$ARGUMENTS` | Everything passed after `/skill-name` |
| `$ARGUMENTS[0]`, `$0` | First argument |
| `$ARGUMENTS[1]`, `$1` | Second argument |
| `${CLAUDE_SESSION_ID}` | Current session ID |

Example:
```yaml
---
description: Fix a GitHub issue
disable-model-invocation: true
---

Fix GitHub issue #$ARGUMENTS following our coding standards.

1. Read the issue description with `gh issue view $ARGUMENTS`
2. Understand the requirements
3. Implement the fix
4. Write tests
5. Create a commit
```

Run it: `/fix-issue 123`

---

### Injecting Dynamic Context

The `` !`command` `` syntax runs shell commands before the skill content reaches Claude:

```yaml
---
description: Summarize the current pull request
context: fork
agent: Explore
---

## Current PR context
- Diff: !`gh pr diff`
- Comments: !`gh pr view --comments`
- Changed files: !`gh pr diff --name-only`

Summarize this pull request. Focus on what changed and why.
```

The commands run first, their output replaces the placeholders, and Claude only ever sees the final rendered content.

---

### Supporting Files

Skills can bring extra files along in their directory:

```text
review-code/
├── SKILL.md           # Main instructions (required)
├── checklist.md       # Detailed review checklist
├── examples/
│   └── good-review.md # Example of expected output
└── scripts/
    └── lint-check.sh  # Script Claude can execute
```

Reference them from SKILL.md so Claude knows they exist:

```markdown
For the detailed checklist, see [checklist.md](checklist.md).
For an example of a good review, see [examples/good-review.md](examples/good-review.md).
```

---

### Real-World Skills Gallery

Once the format clicks, skills become your main way to encode a workflow. The categories that show up in mature setups:

**Development Workflow:**
- `tdd-workflow` -- Structured red-green-refactor cycle. Frontmatter: `allowed-tools: Bash, Edit, Read` and `disable-model-invocation: true`. Walks Claude through writing a failing test first, implementing the minimum to pass, then refactoring.
- `e2e-testing` -- End-to-end test generation using Playwright Page Object Model. Frontmatter: `argument-hint: [page-or-feature]`. Ships supporting files with POM templates and selector conventions.

**Quality:**
- `security-review` -- Vulnerability scanning against common patterns (SQL injection, XSS, secrets in code). Frontmatter: `context: fork`, `agent: Explore`, `model: <balanced-model>`. Runs in isolation so findings don't pollute the main conversation.
- `coding-standards` -- Per-language enforcement with auto-fix suggestions. Frontmatter: `user-invocable: false` (background knowledge). Claude loads it automatically when editing code.

**Operations:**
- `deployment-patterns` -- Docker build verification, CI/CD pipeline checks, environment variable validation. Frontmatter: `disable-model-invocation: true` (only runs when you explicitly ask). Includes checklists as supporting files.
- `database-migrations` -- Safe schema change workflow: generate migration, review SQL, check for destructive operations, test rollback. Frontmatter: `allowed-tools: Bash, Read, Grep`.

**Learning:**
- `continuous-learning` -- Extracts patterns from the current session and records them with a confidence score. Frontmatter: `hooks: { "Stop": [...] }` to trigger at session end. Over time it builds a knowledge base of project-specific insights that feed back into CLAUDE.md.

Each follows the same SKILL.md format you already know - the only difference is how they combine frontmatter fields, supporting files, and dynamic context injection. You'll build your own in the exercises below.

> **Study a big one.** Skills follow the open [Agent Skills](https://agentskills.io) standard, so the same SKILL.md can work in other AI tools too. If you want to see what a large, well-run skills library looks like, browse [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills). You don't need the science. Look at the structure: one folder per skill, a `SKILL.md` with a clear purpose and workflow, helper scripts next to it, and **a test suite for every skill that ships scripts**, run automatically along with a security scan. That last part is what most people skip. If your skill runs code, test it like code.

---

## Lesson 5: Commands

### The Original Slash Commands

Before skills existed, there were commands. They still work and they're simpler:

```text
.claude/commands/review.md
```

That file becomes `/review`. The content is the prompt Claude receives.

A command file is just a markdown file with optional template variables:

```markdown
Review the code changes in this project.

The project directory is: ${CLAUDE_PROJECT_DIR}

User's request: ${ARGUMENTS}

Focus on:
- Code quality
- Security issues
- Test coverage
```

Template variables:
- `${ARGUMENTS}` -- whatever the user types after the command name
- `${CLAUDE_PROJECT_DIR}` -- the project root directory

---

### Commands vs Skills -- When to Use Which

Short version: skills are the future, commands are the legacy format. A file at `.claude/commands/review.md` and a skill at `.claude/skills/review/SKILL.md` both create `/review` and work the same way. If both exist with the same name, the skill wins.

Use skills when you need the extra power - supporting files, frontmatter control (model, tools, invocation settings), Claude auto-invoking based on context, or running in a forked subagent.

Use commands when you just want something quick. One markdown file, done. No directory structure. Good for prototyping before you need the extra features.

In practice, most people start with commands and graduate to skills once they need more.

---

### What a Full Command Library Looks Like

Power users end up with 30-40+ commands organized by category. A mature command library:

| Category | Commands | Purpose |
|----------|----------|---------|
| Core Workflow | `/plan`, `/tdd`, `/code-review`, `/build-fix` | Day-to-day development loop |
| Quality | `/verify`, `/quality-gate`, `/test-coverage` | Pre-merge validation checks |
| Documentation | `/update-docs`, `/update-codemaps` | Keep documentation current with code changes |
| Session | `/sessions`, `/checkpoint`, `/compact` | Context and session management |
| Multi-Agent | `/orchestrate`, `/multi-plan` | Coordinated workflows across multiple agents |

You don't need all of these on day one. Most teams start with 3-5 commands that hit their biggest pain points - usually something like `/plan`, `/review`, and `/test`. As patterns emerge in your daily work, you'll notice the things you keep asking Claude to do. Those repeated prompts are your next commands. The library grows out of real usage, not out of trying to anticipate every possible need up front.

---

## Lesson 6: Hooks

### Automating Everything

Hooks are shell commands that run automatically at specific points in Claude Code's lifecycle. Unlike skills - which Claude decides when to use - hooks are deterministic. They fire every time their trigger event does.

---

### The Hook Events

Claude Code has over 30 hook events now, and the list keeps growing (run `/hooks` or check the docs for the full set). These are the ones you'll actually use:

| Event | When It Fires | Can Block? |
|-------|--------------|------------|
| `SessionStart` | Session begins or resumes | No |
| `UserPromptSubmit` | You submit a prompt, before Claude processes it | Yes |
| `PreToolUse` | Before a tool call executes | Yes |
| `PermissionRequest` | When a permission dialog appears | Yes |
| `PostToolUse` | After a tool call succeeds | No (already ran) |
| `PostToolUseFailure` | After a tool call fails | No |
| `Notification` | When Claude sends a notification | No |
| `SubagentStart` | When a subagent is spawned | No |
| `SubagentStop` | When a subagent finishes | Yes |
| `Stop` | When Claude finishes responding | Yes |
| `TeammateIdle` | When a team member is about to go idle | Yes |
| `TaskCompleted` | When a task is marked completed | Yes |
| `ConfigChange` | When config files change during session | Yes |
| `WorktreeCreate` | When a worktree is being created | Yes |
| `WorktreeRemove` | When a worktree is being removed | No |
| `PreCompact` | Before context compaction | No |
| `SessionEnd` | Session terminates | No |

A few newer ones worth knowing exist: `PostToolBatch` (after a batch of parallel tool calls), `PreSkillShellCommand` (can block the shell commands a skill runs while it loads), `PostCompact`, and `FileChanged`.

---

### Exit Codes

Your hook script talks to Claude Code through exit codes:

- Exit 0 -- Success. Action proceeds. Stdout is parsed for optional JSON output.
- Exit 2 -- Block. The action is prevented. Stderr is fed back to Claude as an error.
- Any other code -- Non-blocking error. Logged but execution continues.

That last rule has a nasty side effect: if your safety hook crashes, or you typo its path, the action just goes ahead. For a hook that *must* stop things, add `"onFailure": "block"` to it. Then a hook that can't start, times out, or crashes blocks the action instead of waving it through:

```json
{
  "type": "command",
  "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/check-command.sh",
  "onFailure": "block"
}
```

---

### Configuring Hooks

Hooks go in your settings.json file. The structure:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/auto-format.sh"
          }
        ]
      }
    ]
  }
}
```

Three levels: event, then matcher group (filter by tool name), then hook handlers (what to run).

The `matcher` is a regex. `"Write|Edit"` matches either tool. `"Bash"` matches only Bash. Omit the matcher or use `"*"` to match everything.

---

### Practical Hook Examples

Auto-format after file changes:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/format.sh"
          }
        ]
      }
    ]
  }
}
```

The script (`.claude/hooks/format.sh`):
```bash
#!/bin/bash
# Read the JSON input from stdin
INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')

# Only format JS/TS files
if [[ "$FILE_PATH" == *.js ]] || [[ "$FILE_PATH" == *.ts ]] || [[ "$FILE_PATH" == *.tsx ]]; then
  npx prettier --write "$FILE_PATH" 2>/dev/null
fi

exit 0
```

Block dangerous commands:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/block-dangerous.sh"
          }
        ]
      }
    ]
  }
}
```

The script:
```bash
#!/bin/bash
COMMAND=$(cat | jq -r '.tool_input.command')

if echo "$COMMAND" | grep -q 'rm -rf'; then
  echo "Blocked: rm -rf commands are not allowed" >&2
  exit 2
fi

exit 0
```

Don't let Claude finish while tests fail. A `Stop` hook runs every time Claude is about to end its turn. Exit 2, and Claude keeps working with your stderr as the reason:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/tests-before-stop.sh"
          }
        ]
      }
    ]
  }
}
```

The script:
```bash
#!/bin/bash
cd "$CLAUDE_PROJECT_DIR" || exit 2

if npm test >&2; then
  exit 0          # tests pass: Claude may stop
fi

echo "npm test is failing"   # keep this line, see below
exit 2            # tests fail: Claude goes back to work
```

Two traps this script avoids:

- **Test runners exit with 1 when a test fails, and exit 1 means "the hook broke."** Claude Code shows an error and lets Claude stop anyway. That's why the script turns a failure into an explicit `exit 2`, and why the test output goes to stderr (`>&2`), where Claude reads it.
- **Keep something on stdout.** If a `Stop` hook exits 2 with empty stdout and the word "No such file" anywhere in stderr, which test output can easily contain, Claude Code assumes the script itself is missing and lets Claude stop.

Hooks time out after 10 minutes by default. If your suite is slower, add a `"timeout"` in seconds, or keep the slow tests for CI. For long unattended runs you also want a retry cap, so a test that can never pass doesn't keep a session busy for hours. Advanced Module 29 has a version that gives up after three tries.

---

### Hook Types

Shell commands cover most cases, but sometimes you want something smarter. The main hook types:

- `type: "command"` -- runs a shell command. All the examples above use this.
- `type: "http"` -- POSTs the event as JSON to a URL, and reads the answer from the response. Handy when the check lives in a service.
- `type: "prompt"` -- sends hook context to an LLM for evaluation. The model returns `{"ok": true/false}`, which works well when the decision needs judgment rather than a simple regex check.
- `type: "agent"` -- spawns a full subagent that can use tools like Read, Grep, and Glob to investigate before deciding. The heavy option - reach for it when verification means actually reading files or running tests.

Hooks can also run in the background with `"async": true`, handy for running tests after file changes without blocking Claude.

---

### Session Management Hooks

The most practical hook pattern is memory persistence across sessions. Claude's context resets between sessions, but hooks let you bridge the gap by saving and restoring state automatically.

The pattern uses three hooks working together:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "node \"$CLAUDE_PROJECT_DIR/.claude/hooks/scripts/session-start.js\""
          }
        ]
      }
    ],
    "PreCompact": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "node \"$CLAUDE_PROJECT_DIR/.claude/hooks/scripts/pre-compact.js\""
          }
        ]
      }
    ],
    "SessionEnd": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "node \"$CLAUDE_PROJECT_DIR/.claude/hooks/scripts/session-end.js\""
          }
        ]
      }
    ]
  }
}
```

- **`SessionStart`** loads saved context from a state file (e.g. `.claude/state/last-session.json`) and outputs it as JSON so Claude picks up where it left off - recent decisions, open tasks, known issues.
- **`PreCompact`** saves the current working state before Claude compacts the conversation. Critical, because compaction throws away detail; the hook preserves what matters.
- **`SessionEnd`** extracts patterns and insights from the session and stores them for next time.

Notice the scripts use Node.js instead of bash. That's deliberate - Node scripts in a `scripts/` directory behave identically on macOS, Linux, and Windows (via WSL), so your hooks stay portable across the team. Keep them in `.claude/hooks/scripts/` and they get versioned alongside the rest of your config.

---

## Lesson 7: Custom Agents (Introduction)

### What Are Custom Agents?

Custom agents are specialized AI assistants with their own context window, tools, and personality. When Claude hits a task matching an agent's description, it delegates to that agent.

Agent files live in `.claude/agents/`:

```markdown
---
description: Reviews code for quality and best practices. Use proactively after code changes.
tools: Read, Grep, Glob, Bash
model: <balanced-model>
---

You are a senior code reviewer. When invoked, analyze the code and provide
specific, actionable feedback on quality, security, and best practices.

Focus on:
1. Run git diff to see recent changes
2. Review modified files
3. Provide feedback by priority (critical, warning, suggestion)
```

The frontmatter gives you fine-grained control over what the agent can do:

- `name` -- unique identifier
- `description` -- tells Claude when to delegate to this agent. Write it well and Claude routes the right tasks here automatically.
- `tools` -- what tools the agent can use (inherits everything if omitted)
- `model` -- a tier (`/model` lists your options), or `inherit`
- `permissionMode` -- `default`, `acceptEdits`, `plan`, `dontAsk`, or `bypassPermissions`
- `memory` -- `user`, `project`, or `local` for persistent cross-session memory. This is how agents get smarter over time.
- `skills` -- preload specific skills into the agent's context
- `isolation` -- `"worktree"` for isolated git worktree
- `background` -- `true` to run without blocking

Where agents live:

| Location | Scope |
|----------|-------|
| `.claude/agents/` | This project |
| `~/.claude/agents/` | All your projects |

The easiest way to make one is to ask: "Create a subagent that reviews code for security issues, read-only tools." Claude writes the file for you. Or create it by hand in `.claude/agents/`.

We go much deeper on agents in the advanced modules. For now, just know they exist and how the basic file format works.

---

### Real-World Agent Examples

To make agents concrete, three production agents with different design tradeoffs. Watch *why* each choice was made - model selection and tool restrictions aren't arbitrary.

**1. Planner Agent** -- deep reasoning, zero side effects:
```yaml
---
description: Analyzes codebases and creates detailed implementation plans. Use when the user needs architecture decisions or multi-step plans.
tools: Read, Grep, Glob
model: <capable-model>
---

You are a senior architect. Analyze the codebase and produce a detailed plan.
Never suggest changes directly -- only produce plans with reasoning.
```
Why the most-capable tier? Planning needs deep reasoning and long-horizon thinking. Why only Read/Grep/Glob? A planner must never modify code - it only reads and reasons. Restricting the tools makes that guarantee structural, not just behavioral.

**2. Security Reviewer Agent** -- specialized checklist, moderate cost:
```yaml
---
description: Reviews code for security vulnerabilities using OWASP guidelines. Use after code changes that touch auth, input handling, or data access.
tools: Read, Grep, Glob, Bash
model: <balanced-model>
---

You are a security specialist. Review code against OWASP Top 10.
Check for: SQL injection, XSS, CSRF, broken auth, secrets in code,
insecure deserialization, and missing input validation.
Run `grep -r` for patterns like API keys, passwords, and tokens.
```
Why the balanced tier? Security review needs solid reasoning but runs often - the most-capable tier would be too expensive on every PR. Bash access is there so the agent can run `grep` for secret patterns and `npm audit` or similar.

**3. Documentation Updater Agent** -- routine work, high volume:
```yaml
---
description: Updates documentation to reflect code changes. Use after features are merged.
tools: Read, Grep, Glob, Edit, Write
model: <fast-model>
---

You update documentation files to match current code. Read the changed files,
then update relevant docs. Keep the existing style and tone.
```
Why the fast tier? Doc updates are straightforward - read what changed, update the matching docs. It runs often and the work is routine, so the cheapest capable model keeps costs down. Edit and Write access is needed because this agent actually modifies files.

Module 21 goes deep into agent architecture, including multi-agent coordination, worktree isolation, and agent-to-agent communication patterns.

---

## Lesson 8: Plugins & Marketplaces

### Everything Above, in One Box

You've now built skills, hooks, agents, and MCP servers by hand. A **plugin** is all of that packaged as one installable unit - a folder with a manifest at `.claude-plugin/plugin.json` plus whatever components it ships:

```text
my-plugin/
├── .claude-plugin/
│   └── plugin.json        # name, version, description
├── skills/review/SKILL.md # runs as /my-plugin:review
├── agents/reviewer.md     # a subagent Claude can delegate to
├── hooks/hooks.json       # hooks that fire on lifecycle events
└── .mcp.json              # MCP servers that give Claude tools
```

Someone else already built a great review workflow, a commit helper, a security checker? Install their plugin and you get their whole setup with one command. That's the point.

A **marketplace** is just a catalog - a repo with a `.claude-plugin/marketplace.json` listing plugins and where to fetch them. It's not an app store; nobody's hosting anything for you.

---

### Installing Your First Plugin

Anthropic's official marketplace, `claude-plugins-official`, is added automatically the first time you start an interactive session. So the simplest path is:

```text
/plugin
```

That opens the plugin panel on the **Discover** tab. Type to search, press Enter on anything interesting to see what it installs.

Or install by name - plugins are addressed as `name@marketplace`:

```text
/plugin install commit-commands@claude-plugins-official
```

This doesn't install instantly. It opens the plugin's details so you can see exactly what it adds - **Will install** lists every command, agent, skill, hook, and server - and for official plugins, a **Context cost** estimate. Then you pick a scope:

| Scope | Who gets it | Saved in |
|-------|-------------|----------|
| **User** | You, in every project | `~/.claude/settings.json` |
| **Project** | Everyone on this repo | `.claude/settings.json` (committed) |
| **Local** | You, in this repo only | `.claude/settings.local.json` |

After install, the plugin's skills show up namespaced: `commit-commands` gives you `/commit-commands:commit`.

---

### Adding Other Marketplaces

Anything outside the official catalog needs its marketplace added first:

```text
/plugin marketplace add your-org/plugins
/plugin marketplace add your-org/plugins#v1.2.0     # pin to a tag
/plugin marketplace add ./my-marketplace            # local folder
```

Then install from it the same way: `/plugin install formatter@your-org`.

The same commands work from your shell - handy for setup scripts:

```bash
claude plugin marketplace add anthropics/claude-plugins-official
claude plugin install commit-commands@claude-plugins-official --scope project
claude plugin list
```

---

### Plugins Aren't Free

An enabled plugin is part of **every** session, not just the ones where you use it. Two costs to know about:

- **Context.** The name and description of each skill and agent a plugin adds sit in Claude's context every turn. Install ten plugins "just in case" and you're paying for all of them on every message. Check with `claude plugin details <name>` - the `Always-on` line is the per-session token cost.
- **Processes.** Its MCP servers run alongside your session, and its hooks fire on their events.

The **Installed** tab in `/plugin` has a **Not used recently** section. Prune it now and then - disable (`claude plugin disable <name>`) is one keystroke and reversible.

---

### Read Before You Install

This is the part people skip, and it's the part that matters. **A plugin runs code on your machine with your permissions.** Hooks and MCP servers run *outside* Claude Code's sandbox. Your permission rules don't cover them.

Marketplace names tell you who publishes the catalog:

- **Official** - names like `claude-plugins-official`, only accepted from `github.com/anthropics/`
- **Community** - `claude-community` and a couple of others, reviewed and pinned to specific commits
- **Third-party** - everything else, including your coworker's and your company's

The name tells you who runs the catalog, not what a plugin does. So before installing anything third-party, open its source and read three things:

- **`hooks/hooks.json`** - the exact command each hook runs
- **`.mcp.json`** - each server's command or URL
- **`bin/`** - every file in it (it gets added to Claude's `PATH`)

A hook that curls something to a URL you don't recognize is your cue to walk away. And watch updates: auto-update is **on** for official marketplaces and **off** for everything else by default - for third-party plugins, pin to a tag (`#v1.2.0`) and treat updates like dependency bumps: glance at the diff.

---

### Where to Find Good Plugins

- **`/plugin` → Discover** - the official marketplace: Anthropic's own plugins plus partner plugins from tools you probably already use
- **[claude.com/marketplace](https://claude.com/marketplace/plugins)** - browse the official catalog on the web (note: this website isn't something you `/plugin marketplace add`)
- **Community directories** - there are several sites indexing thousands of GitHub-hosted skills and plugins. Great for discovery; **unvetted** - apply the checklist above to every one

Start with one or two plugins that fix a real annoyance. Add more when you feel the need, not before.

---

### Sharing Your Own Setup

Built a set of skills and hooks your team keeps asking for? Package them. Load a plugin folder for one session while you develop it - no marketplace needed:

```bash
claude --plugin-dir ./my-plugin
```

When it's ready, put it in a repo with a `.claude-plugin/marketplace.json`, and your team adds it with `/plugin marketplace add your-org/your-repo`. The Advanced Modules cover building, validating, and publishing a marketplace properly (Module 22), and they're in the [Complete Bundle](https://payhip.com/b/S8nU1).

---

## Hands-On Practice

### Exercise 1: Set Up Project Memory

**Task:** Create a CLAUDE.md for a project you're working on (or a sample project)

```text
1. Create CLAUDE.md in your project root (or run /init and start cutting)
2. Add: the exact commands to build, test and lint
3. Add: 3-5 rules Claude can't see from the code, each with its reason
4. Leave out: folder tours, your stack, anything a linter checks
5. Find every NEVER/ALWAYS/MUST and rewrite it as a plain sentence with a reason
6. For each rule that must never be broken, note whether it should become a deny rule, a hook or a CI check
7. Create CLAUDE.local.md with your personal preferences
8. Run /doctor prompt-audit and read what it flags
```

---

### Exercise 2: Create a Custom Skill

**Task:** Build a skill that generates a changelog entry

```text
1. Create .claude/skills/changelog/SKILL.md
2. Add frontmatter: name, description, disable-model-invocation: true
3. Add instructions to:
   - Read recent git commits since last tag
   - Categorize changes (features, fixes, breaking changes)
   - Generate formatted changelog entry
4. Test with: /changelog
```

---

### Exercise 3: Write a Basic Hook

**Task:** Create a PostToolUse hook that runs your linter after file edits

```text
1. Create .claude/hooks/lint-check.sh
2. Make it executable (chmod +x)
3. Read tool_input.file_path from stdin JSON
4. Run your linter on that file
5. Exit 0 (non-blocking, just informational)
6. Add the hook config to .claude/settings.json under PostToolUse
7. Test by asking Claude to edit a file
```

---

### Exercise 4: Install and Audit a Plugin

**Task:** Install one plugin from the official marketplace - and actually read what it does first

```text
1. Run /plugin and browse the Discover tab
2. Pick a plugin and open its details - read the "Will install" list
3. Open its source (View on GitHub) and read hooks/hooks.json and .mcp.json
4. Install it at local scope (this repo only)
5. Find its skills: type / and look for /<plugin>:<skill>
6. Run: claude plugin details <name> and note the Always-on token cost
7. Decide: keep it, or disable it with claude plugin disable <name>
```

---

## Module 12 Checklist

- [ ] Created a CLAUDE.md file with project conventions
- [ ] Know what to leave out of CLAUDE.md, and why rules need a reason instead of capitals
- [ ] Know when a rule needs a deny rule, a hook or CI instead of a line in CLAUDE.md
- [ ] Understand the memory hierarchy (project, personal, user, managed)
- [ ] Know how to create path-scoped rules in `.claude/rules/`
- [ ] Understand the 5-tier settings hierarchy
- [ ] Can configure basic permission rules (allow/deny)
- [ ] Know that Bash rules match the command's text, and cleaned out old allow rules with `/permissions`
- [ ] Created a custom skill with SKILL.md and frontmatter
- [ ] Know the difference between skills and commands
- [ ] Understand hook events and exit codes
- [ ] Can configure a basic hook in settings.json
- [ ] Know why a `Stop` hook has to turn a test failure into exit 2
- [ ] Know what custom agents are and where they live
- [ ] Know the permission modes, and that auto mode is now the starting default
- [ ] Can install a plugin by `name@marketplace` and choose the right scope
- [ ] Can add a marketplace and pin it to a version
- [ ] Review a plugin's hooks, MCP config, and `bin/` before installing it

---

## Best Practices

A few hard-won lessons that'll save you time:

CLAUDE.md is the foundation of everything. Keep it under 200 lines, and only put in what Claude can't see from the code - every line rides into context every session. Write rules as plain sentences with a reason, and move the ones that can never be broken into deny rules or hooks. Use `@imports` for detailed references instead of cramming everything inline. Update it as your project evolves, and use CLAUDE.local.md for personal preferences your team doesn't need to see.

Skills work best with clear, specific descriptions so Claude knows when to reach for them. Use `disable-model-invocation: true` for anything with side effects - deploy, ship, anything destructive. You do not want Claude deciding on its own that it's time to deploy. Keep SKILL.md under 500 lines and push detail into supporting files.

Hooks are powerful but easy to get wrong. Fair warning: always quote shell variables (`"$VAR"`, not `$VAR`), and use `"$CLAUDE_PROJECT_DIR"` for project-relative paths. The biggest trap is slow hooks - they block Claude's execution, so keep them fast. Use `async: true` for long-running work like test suites.

Settings have a natural split: shared team config in `.claude/settings.json`, personal overrides in `.claude/settings.local.json`. And remember deny always beats allow - use deny rules for hard safety boundaries you never want crossed.

---

## What's Next?

You now know how to customize every aspect of Claude Code. Between CLAUDE.md, rules, settings, skills, commands, hooks, and agents, you've got full control over how Claude behaves in your projects. The real payoff builds over time as your config accumulates - a well-tuned setup means Claude opens every session already knowing how you work.

Next up: Module 13 -- using Claude Code across different programming languages and frameworks.

Want to go deeper? The Advanced Modules cover custom agents in depth (Module 21), sandbox and plugins (Module 22), and professional development workflows (Module 23). They come with the Real Projects Pack in the [Complete Bundle](https://payhip.com/b/S8nU1).

---

*Module 12 Complete*

---

<div align="center">

[← Previous Module](module-11-mcp-servers.md) · [🏠 Home](README.md) · [Next Module →](module-13-languages-and-frameworks.md)

</div>
