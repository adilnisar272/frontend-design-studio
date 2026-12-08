# Frontend Design Studio

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Skill](https://img.shields.io/badge/skill-frontend--design--studio-111111)](https://github.com/adilnisar272/frontend-design-studio)
[![GitHub stars](https://img.shields.io/github/stars/adilnisar272/frontend-design-studio?style=social)](https://github.com/adilnisar272/frontend-design-studio/stargazers)

An open-source agent skill that makes Cursor, Codex, and Claude work as one senior designer and one senior frontend engineer.

Copyright (c) 2026 [Mohammad Adil Nisar](https://github.com/adilnisar272). Source: [github.com/adilnisar272/frontend-design-studio](https://github.com/adilnisar272/frontend-design-studio).

The skill name is `frontend-design-studio`, the same as this repository. Invoke it by that name, or describe the UI work in plain language. It covers websites, landing pages, dashboards, web apps, component libraries, and portfolios, including requests like "make it look better", "fix the UI", "review my frontend", and "make it feel premium".

## How it works

```
┌─────────────────────────────────────────────────────────────────┐
│  1. YOU ASK                                                     │
│     "Redesign the billing page" / "Audit the homepage"          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  2. INTAKE                                                      │
│     Subject, audience, job of the screen, scope, stack          │
│     Constraints inferred from the code. At most one question.   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. DESIGN                          references/design.md        │
│     Audit the current UI. Write a plan for this product.        │
│     Palette, type, layout, one memorable element.               │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  4. IMPLEMENT                       references/engineering.md   │
│     Tokens, semantics, accessibility, performance.              │
│     One section at a time, in the stack already installed.      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  5. AUDIT AND FIX                   references/audit.md         │
│     file:line findings. Fixes. Re-audit.                        │
│     Lint, types, tests, and the production build when present.  │
└─────────────────────────────────────────────────────────────────┘
```

Phase 2 does not start until the design plan is settled. The work is not finished until the audit comes back clean.

## Modes

| Mode | When | What runs |
|---|---|---|
| Full run | Build, redesign, "make it premium" | Intake, design, implement, audit |
| Design only | You want a direction before any code | Stops after the design plan |
| Implement only | You already supplied a design or tokens | Implement, then audit |
| Audit only | Review or check named files | Audit those files, and fix when you ask |

## What you get back

A finished full run reports, in this order:

1. **Design summary.** Concept, palette, type, and the one memorable element.
2. **Changes.** Files added or modified, and any dependency with its version.
3. **Audit result.** Findings fixed, findings deferred and why, and the checks that were actually run.
4. **Decisions needed.** Only what still needs you.

The design plan follows this shape:

```
Concept: one sentence for this product
Subject / audience / primary job

Color: 4–6 named values + semantic roles
Type: families, roles, scale, weights
Layout: concept + alignment
  desktop wireframe          mobile wireframe
Motion: one orchestrated moment
Keep list: existing behavior that must survive
```

## Guides

`SKILL.md` is the workflow. Each guide is read only when that phase starts.

| Guide | Phase | Covers |
|---|---|---|
| [`references/design.md`](references/design.md) | Design | Code audit, subject, art direction, type, color, layout, states, motion, content, responsive design, theming, tokens |
| [`references/engineering.md`](references/engineering.md) | Implement | Tokens, architecture, semantics, WCAG 2.2 AA, CSS, performance, forms, i18n, security, SEO, framework notes, verification |
| [`references/audit.md`](references/audit.md) | Audit | Severity, checklist, anti-patterns, design drift, fix loop, `file:line` report |

Install the folder whole. A lone `SKILL.md` is not the skill. The installed directory must be named `frontend-design-studio`, because that is the `name` in `SKILL.md`. Claude rejects an upload when the folder name and that field differ.

## Installation

Use your clone path in place of `/path/to/frontend-design-studio`.

### Every tool, one copy

Cursor and Codex read `~/.agents/skills`. Claude Code reads `~/.claude/skills`. The link points Claude Code at the same folder.

macOS and Linux:

```bash
mkdir -p ~/.agents/skills ~/.claude/skills
rm -rf ~/.agents/skills/frontend-design-studio
cp -R /path/to/frontend-design-studio ~/.agents/skills/frontend-design-studio
ln -sfn ~/.agents/skills/frontend-design-studio ~/.claude/skills/frontend-design-studio
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.agents\skills", "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse -Force \path\to\frontend-design-studio "$env:USERPROFILE\.agents\skills\frontend-design-studio"
cmd /c mklink /J "$env:USERPROFILE\.claude\skills\frontend-design-studio" "$env:USERPROFILE\.agents\skills\frontend-design-studio"
```

Cursor also scans `~/.claude/skills`, so the skill can appear twice in the Cursor menu. Both entries are this package. Restart the client if the skill is missing. Codex usually sees a new skill on the next turn.

### One repository

From the root of the project that should carry the skill:

```bash
mkdir -p .agents/skills .claude/skills
rm -rf .agents/skills/frontend-design-studio
cp -R /path/to/frontend-design-studio .agents/skills/frontend-design-studio
ln -sfn ../../.agents/skills/frontend-design-studio .claude/skills/frontend-design-studio
```

Commit `.agents/skills/frontend-design-studio` to share it with the team. Codex and Cursor read `.agents/skills`. The link is for Claude Code.

### Claude.ai, Claude Desktop, and Cowork

These clients use skills enabled on the claude.ai account. They do not read `~/.claude/skills`.

1. In Settings → Capabilities, enable code execution and file creation. On Team and Enterprise, an owner enables Skills under Organization settings → Plugins & skills.
2. From the parent directory of this clone, zip the repository folder itself:

   ```bash
   zip -r frontend-design-studio.zip frontend-design-studio
   ```

   The archive must contain `frontend-design-studio/SKILL.md`. A zip with `SKILL.md` at the root is rejected. Keep the folder name `frontend-design-studio`.
3. Open Customize → Skills, choose +, then Create skill → Upload a skill.
4. Turn the skill on.

Cowork loads enabled account skills when a session starts.

## Usage

### Skill mode

Supported: Cursor, Codex CLI, Codex IDE, ChatGPT, Claude Code, Claude.ai, Claude Desktop, Cowork.

The skill activates when the request matches its description. You can also call it directly.

| Client | Invoke |
|---|---|
| Cursor | `/frontend-design-studio` in Agent chat |
| Codex CLI and IDE | `$frontend-design-studio`, or `/skills` to confirm it is installed |
| ChatGPT Codex | `@`, then select `frontend-design-studio` |
| Claude Code | `/frontend-design-studio` |
| Claude.ai, Desktop, Cowork | Name `frontend-design-studio` in the message |

Open a new chat after installing so the client refreshes its skill list. In Codex, use `$frontend-design-studio` where the examples show a slash command. In Claude.ai, send the same request and name the skill.

### Example prompts

Full run:

```text
/frontend-design-studio Redesign the marketing homepage. Keep the current signup flow. Show the plan, then implement and audit.
```

Design only:

```text
/frontend-design-studio Design only. Propose a direction for the billing dashboard. Do not edit code.
```

Implement only:

```text
/frontend-design-studio Implement the approved tokens on the settings screen, then audit and fix.
```

Audit only:

```text
/frontend-design-studio Audit only these files: src/components/Nav.tsx and src/app/page.tsx. Fix what you find.
```

More ways to start:

```text
Build a landing page for this product. Use the existing stack.
Make the settings screen feel specific to this product, then audit it.
Review the dashboard for accessibility, responsive layout, and performance. Fix what you find.
Restyle the marketing site. Keep the signup flow and the current copy.
```

## Package

```
frontend-design-studio/
├── LICENSE
├── README.md
├── SKILL.md
└── references/
    ├── design.md
    ├── engineering.md
    └── audit.md
```

## Update

Replace `~/.agents/skills/frontend-design-studio` with this repository, still under that folder name. The Claude Code link follows the replacement. For claude.ai, zip the folder again and upload it.

## License

This project is open source under the [MIT License](LICENSE). Copyright (c) 2026 Mohammad Adil Nisar.

You may use, copy, modify, merge, publish, and distribute this skill, including in commercial work. Keep the copyright notice and the MIT permission notice with every copy.

## Compatible agents

| Agent | Where it loads the skill |
|---|---|
| Cursor | `~/.agents/skills/` or `.agents/skills/` |
| Codex | `~/.agents/skills/` or `.agents/skills/` |
| Claude Code | `~/.claude/skills/` or `.claude/skills/` |
| Claude.ai, Claude Desktop, Cowork | Skill uploaded and enabled on the claude.ai account |
