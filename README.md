# Frontend Design Studio

Senior design and frontend engineering, packaged as one agent skill.

Copyright (c) 2026 Mohammad Adil Nisar. Open source under the [MIT License](LICENSE).

The skill name is `frontend-design-studio`, the same as this repository. Cursor, Codex, and Claude load it when you invoke that name, or when a request is to build, redesign, restyle, polish, review, or audit a website, landing page, dashboard, web app, component library, or portfolio.

## What the agent does

On a full run it works in order:

1. **Intake.** Identifies the subject, audience, job of the screen, scope, stack, and constraints.
2. **Design.** Audits the existing interface and writes a plan specific to this product.
3. **Implement.** Builds that plan in the project's own stack, tokens, and components.
4. **Audit.** Reviews the result, fixes what it finds, and reports the checks it actually ran.

Stop earlier by naming the mode: design only, implement only, or audit only.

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

| File | Role |
|---|---|
| `SKILL.md` | Workflow, modes, and the output contract. This is what the agent loads first. |
| `references/design.md` | Phase 1. Analysis, art direction, tokens, and the plan template. |
| `references/engineering.md` | Phase 2. Implementation standards for the codebase in front of the agent. |
| `references/audit.md` | Phase 3. Checklist, severity, fix loop, and report format. |

`SKILL.md` points at the three guides and opens each one only at its phase. Install the folder whole. The guides are part of the skill.

The installed directory must be named `frontend-design-studio`. That is the `name` in `SKILL.md`. Claude rejects an upload when the folder name and that field differ.

## Install

Use your clone path in place of `/path/to/frontend-design-studio`.

### Every tool, one copy

Cursor and Codex read `~/.agents/skills`. Claude Code reads `~/.claude/skills`. The link below points Claude Code at the same folder.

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

## Use

| Client | Invoke | Also loads when |
|---|---|---|
| Cursor | `/frontend-design-studio` in Agent chat | The request matches the skill description |
| Codex CLI and IDE | `$frontend-design-studio`, or `/skills` to confirm it is installed | The request matches the skill description |
| ChatGPT Codex | `@`, then select the skill | The request matches the skill description |
| Claude Code | `/frontend-design-studio` | The request matches the skill description |
| Claude.ai, Desktop, Cowork | Name `frontend-design-studio` in the message | The skill is enabled for the account |

Open a new chat after installing so the client refreshes its skill list.

### Prompts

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

In Codex, use `$frontend-design-studio` where the examples show a slash command. In Claude.ai, send the same request and name the skill.

## Update

Replace `~/.agents/skills/frontend-design-studio` with this repository, still under that folder name. The Claude Code link follows the replacement. For claude.ai, zip the folder again and upload it.

## License

This project is open source under the MIT License. Copyright (c) 2026 Mohammad Adil Nisar.

You may use, copy, modify, merge, publish, and distribute this skill, including in commercial work. Keep the copyright notice and the MIT permission notice with every copy. The full text is in [LICENSE](LICENSE).

Source: [github.com/adilnisar272/frontend-design-studio](https://github.com/adilnisar272/frontend-design-studio).
