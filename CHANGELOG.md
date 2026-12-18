# Changelog - Claude Code for Beginners

This free course is actively maintained as Claude Code evolves. Newest first.

## 2026-12 (December)
- 📝 **Module 12** - CLAUDE.md lesson rewritten for current models: keep only what Claude can't
  see from the code, give every rule a reason, drop IMPORTANT and capitals, and move unbreakable
  rules into deny rules, hooks or CI. `/doctor prompt-audit` to clean up an old file.
- 🛡️ **Module 12** - settings precedence corrected (lists merge across files), **deny rules for
  what you can't undo**, cleaning out old allow rules, and a tested **`Stop` hook** that keeps
  Claude working while tests fail.
- ✅ **Module 8** - **tests that are hard to fool** (end-to-end, property, before/after),
  protecting acceptance tests with a deny rule, and **`/verify`**.
- 🔍 **Module 10** - **`/code-review`** in fresh context, a short **`REVIEW.md`**, and **`/ship`** /
  `/steward`.
- ☁️ **Module 6** - new lesson on **cloud sessions** with `claude --cloud`.
- 🐛 Fixed across the course: rule files use **`paths:`**. The old `globs:` was ignored without an
  error.
- ⌨️ Quick reference - `/verify`, `/ship`, `/steward`, `/permissions`, `/sandbox`,
  `/auto-mode-setup`, `claude --cloud`.

## 2026-11 (November)
- 🎯 **Module 6** - new lesson on **`/goal`**: setting a finish line, what the checker can and can't
  see, and how to write a condition it can verify. Plus a short "parallel or in order?" test.
- ✅ **Module 8** - new section: **why "write the check first" matters even more with AI**.
- 🧹 **Module 10** - **idle compaction**, `/goal` and `/tasks` in the commands table, `Up` to
  recover a cleared draft, and a corrected `Ctrl+O` (it opens the transcript viewer).
- 🔌 **Module 11** - **skills from MCP servers** (beta), and how to block a server's skills.
- 🪝 **Module 12** - hook events list refreshed (30+ now), `http` hooks, **`onFailure: "block"`**,
  and a look at a large real-world skills library.
- 🌐 **Module 15** - artifacts can now pull **live data through connectors** and offer **file
  downloads**; editors on Team/Enterprise.
- ⌨️ Quick reference - `/goal`, `/code-review`, `/simplify`, `/artifacts`; `/schedule` now makes
  "cloud scheduled tasks"; loops run up to 30 days.
- 📦 Advanced Modules → **15** (new Module 29: Loops, Graphs and Gates; Module 30: Mods).

## 2026-09 (late September)
- 🧩 **Module 12** - new lesson on **plugins & marketplaces**: installing by `name@marketplace`,
  scopes, adding and pinning marketplaces, context cost, and a pre-install security checklist.
- 🛡️ **Permission modes refreshed** - auto mode is now the starting default; the modes table,
  Module 3, and the `Shift+Tab` cycle all updated.
- ⚡ **Module 6** - new lesson on **dynamic workflows** (`/deep-research`, "use a workflow",
  `/effort ultracode`, `/workflows`) and how to keep their cost in check.
- 🌐 **Module 15** - new lesson on **artifacts**: publishing live pages without deploying,
  plus `/slides` and `/design`.
- 🤝 **Module 14** - new lesson on using **other models beside Claude** (decision models like Jev).
- ⌨️ New commands added to Module 10 and the quick reference: `/plan`, `/export`, `/skills`,
  `/doctor prompt-audit`, `/recap`, `/workflows`, `/schedule`, `/reload-plugins`.
- 🧭 Quick reference version-proofed (model tiers instead of model names).
- 📦 Advanced Modules → **13** (new Module 28: Claude Code + Other Models).

## 2026-09 (September)
- 📚 Deepened **Module 10** with real coverage of **checkpoints & rewind** (`/rewind`,
  `Esc Esc` - the session-wide undo/safety net) and **cost & usage** (`/cost`, `/usage`,
  and the habits that keep spend low).
- 📦 The paid companions grew too: Advanced Modules → **12** (new "What's New: 2026
  Advancements") and the Real Projects Pack → **14** (new Multi-Agent Background Pipeline build).

## 2026-07 (July)
- 🎁 Added the free **Resource Pack** - 2-page cheat sheet, 5 CLAUDE.md templates, and
  10 daily prompts (grab it at [thedevfounder.com/claude-code](https://thedevfounder.com/claude-code)).
- 🧭 **Made all model guidance version-proof.** The course now teaches model selection by
  **tier** (fast / balanced / most-capable) instead of naming specific models - with a legend
  in Module 6 showing how to map tiers to whatever models `/model` lists for you. New model
  releases will never date the course again.
- ✅ Verified against the current Claude Code release.

## 2026-04 (April)
- ⭐ Passed 300 GitHub stars.
- 🔬 Added the **Claude Code Internals** direction (covered in depth in the paid Advanced Modules).

## 2026-03 (March)
- 🔧 Major quality pass - 900+ fixes across all 15 modules.
- 🪟 Full Windows support (PowerShell install + commands in every module).
- 🔑 Claude Pro/Max subscription login (not just API keys).

## 2026-01 (January)
- 🚀 Initial public release - 15 modules, 9+ hours, install → production.

---

*Spotted something outdated? Open an issue or email inbox@thedevfounder.com - this course
gets updated, and reader reports are the fastest way things get fixed.*
