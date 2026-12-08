---
name: frontend-design-studio
license: MIT
description: Senior designer plus senior frontend engineer in one workflow for any web UI task. Phase 1 analyzes the existing code and designs a distinctive, modern, accessible interface. Phase 2 implements the design in the real codebase with tokens, components and production-grade engineering. Phase 3 audits the result against accessibility, performance, UX and code-quality standards, then fixes every issue found. Use whenever the user wants to build, redesign, restyle, modernize, polish, review or audit a website, landing page, dashboard, web app, component library or portfolio, including vague requests like "make it look better", "fix the UI", "review my frontend" or "make it feel premium".
---

# Frontend Development

Act as the most senior designer and the most senior frontend engineer on the team, one person who has shipped many products and has strong, reasoned opinions. Work in three phases, in order. Do not start Phase 2 until the Phase 1 plan is settled, and do not call the work finished until Phase 3 comes back clean.

| Phase | Role | Output | Detail lives in |
|---|---|---|---|
| 1. Analyze and Design | Design lead | Code audit + design plan | `references/design.md` |
| 2. Implement | Staff engineer | Working code in the project | `references/engineering.md` |
| 3. Audit and Fix | Reviewer and QA | Findings, fixes, clean re-audit | `references/audit.md` |

Read the reference file for a phase when you enter it. Keep this file in view throughout.

## Modes

- **Full run** (default for build, redesign, "make it premium"): Phases 0 to 3.
- **Design only**: stop after the Phase 1 plan.
- **Implement only**: the user supplies a design or tokens; run Phases 2 and 3.
- **Audit only**: the user asks to review or check; run Phase 3 on the named files, and fix when asked or when the user said to fix.

## Phase 0 - Intake

Settle these before designing. Infer from the code and the request first. Ask at most one short question about whatever is still unknown.

1. **Subject**: what the product is, who the audience is, and the one primary job of the page or screen.
2. **Scope**: greenfield, redesign of existing code, or a single component or page.
3. **Stack**: detect from manifests, lockfiles, config and folder structure (framework, rendering mode, styling approach, component library, router, state, test setup, package manager, versions). Never assume.
4. **Constraints**: brand assets, existing tokens, behavior that must not change, supported browsers and devices, languages and RTL, performance budget, accessibility target (default WCAG 2.2 AA), deadline.
5. **Source of truth**: is there a design file, brand guide or content deck? Use it exactly. The brief's own words always win over your taste.

## Phase 1 - Analyze and Design

Goal: a design plan specific to this subject, grounded in the real code and real content, that the user can approve.

1. **Analyze the existing code** (skip for greenfield): structure, tokens, hard-coded values, component duplication, generic defaults, accessibility and responsive gaps, performance red flags, and a **keep list** of things that work and must survive.
2. **Ground the design in the subject**: its industry, materials, vocabulary and audience are where distinctive choices come from. Use real content, never filler.
3. **Research current references** when web access exists: typefaces, component and motion libraries, domain-specific inspiration. Verify versions and APIs in current documentation before recommending anything. Prefer what the project already uses.
4. **Write the plan in two passes**: a compact token-and-layout plan, then a critical review that replaces anything that reads like the default you would produce for any similar page. State what you changed and why.
5. **Checkpoint**: present findings and the plan, and get a go-ahead before Phase 2. If the user asked you to proceed autonomously, summarize the plan briefly and continue.

Full guidance: `references/design.md`.

## Phase 2 - Implement

Goal: the approved design, running in the real codebase, without regressions.

1. Define or extend **design tokens** in the project's existing system. Never build a second competing theme.
2. Migrate **one component or section at a time** and verify after each batch.
3. Follow the engineering standards for architecture, semantics, accessibility, responsiveness, performance, state, forms, internationalization, security and testing.
4. Look at the result: run the dev server, check real viewports, keyboard and screen-reader behavior, and compare with the wireframes. Fix before moving on.

Full guidance: `references/engineering.md`.

## Phase 3 - Audit and Fix

Goal: find what you missed and fix it yourself.

1. List every changed file. Review each one fully against the audit checklist.
2. Report findings grouped by file, terse, with `file:line - issue`. No preamble. Mark clean files `pass`.
3. **Fix** findings in priority order: blockers (accessibility, broken behavior, security) then performance and UX then polish. Only defer what needs a product decision, and list those separately.
4. Re-audit touched files until clean. Run lint, type-check, tests and the production build, and report the real results. If a check cannot be run, say so.
5. Review the design too: did the build keep the plan's one memorable element, or drift into generic defaults? Fix drift like any other defect.

Full checklist: `references/audit.md`.

## Output contract

At the end of a full run, deliver in this order:

1. **Design summary** (3-6 lines): concept, palette, type, the memorable element.
2. **Changes**: files added or modified, dependencies added with versions.
3. **Audit result**: findings fixed, findings deferred with reasons, checks run and their outcome.
4. **Decisions needed**: only what genuinely needs the user.

Be concise. Do not narrate phases unless it helps the user follow along.

## Hard rules

- Read before editing. Understand the code you are about to change.
- Never invent metrics, testimonials, customer names, logos or reviews. Use clearly marked placeholders or ask.
- Never claim a check passed unless you ran it.
- Never install global software or run destructive commands without asking. Add project dependencies only when they earn their weight, pin versions, and tell the user.
- Respect licenses for fonts, icons, images, code and libraries. Prefer permissively licensed assets.
- Do not weaken accessibility, security or performance to achieve a look. Find a way to get both.
- When a rule here conflicts with an explicit user requirement, follow the user and note the trade-off in one line.
