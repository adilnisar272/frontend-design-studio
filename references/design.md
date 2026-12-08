# Design Guide (Phase 1)

Contents: 1 Analysis · 2 Subject grounding · 3 Research · 4 Generic defaults to avoid · 5 Art direction · 6 Typography · 7 Color · 8 Layout and space · 9 Components and states · 10 Motion · 11 Imagery and iconography · 12 Content and copy · 13 Responsive and adaptive design · 14 Dark mode and theming · 15 Design systems and tokens · 16 The plan template

---

## 1. Analyze the existing code

Read before judging. Inspect routes and layouts, shared components, global styles, theme and token files, fonts, assets, and any screenshots or live URL.

Produce a short audit with these headings:

- **Structure**: component hierarchy, duplication, where styling lives, naming consistency.
- **Tokens**: what is tokenized (color, type, spacing, radius, shadow, motion) versus hard-coded.
- **Generic defaults present**: see section 4.
- **Quality-floor gaps**: responsiveness, focus visibility, contrast, reduced motion, empty, loading and error states, keyboard paths.
- **Performance flags**: oversized images, render-blocking fonts or scripts, layout shift sources, heavy dependencies.
- **Keep list**: behavior, brand elements and components that already work and must not break.

## 2. Ground the design in the subject

A design for a children's toy and a design for a financial analyst's dashboard should be visibly different species. Before choosing anything, write one concrete sentence each for:

- **Subject**: what it is.
- **Audience**: who uses it, on what devices, in what mood and context (rushed, relaxed, expert, first-time).
- **Primary job**: the single action or understanding the page exists to produce.

Mine the subject's own world for visual vocabulary: materials, tools, signage, packaging, typography conventions, color associations, textures, diagrams. Use the product's real content, real numbers and real screens throughout. Filler text makes every design look the same.

## 3. Research current references

When web access is available:

- Find 3-5 current, high-quality examples in the same domain and 2-3 from adjacent domains. Note what they do well and what is cliché. Adapt principles; never copy layouts, assets or code.
- Shortlist typefaces from reputable open-licensed foundries and font services. Confirm the license permits web embedding.
- Shortlist libraries only if the project needs them (components, motion, charts, icons). Check current documentation, maintenance status, bundle cost and accessibility support. Prefer what is already installed.
- Record each choice with a one-line reason.

## 4. Generic defaults to avoid

Common patterns appear on thousands of pages regardless of subject. Each is acceptable when chosen for a reason; none is acceptable as a reflex.

- A warm cream background with a high-contrast serif display face and a single terracotta accent.
- A near-black background with one acid-green or vermilion accent.
- A broadsheet look: hairline rules everywhere, zero radius, dense newspaper columns.
- Content chopped into identical rounded cards with the same radius, same soft grey shadow and decorative gradient washes.
- Template chrome: a tracked-out all-caps eyebrow above every heading, middle-dot meta strings, labels in the form `WORD - fragment`, tinted near-black used as black, monospace for small labels, an arrow appended to every link.
- One word in a headline set in italic, bold or accent color.
- Numbered markers (01, 02, 03) on content that is not a sequence.
- Purple-to-pink gradients, glows, sparkle icons, glassmorphism with no purpose.
- Big-number-plus-label-plus-gradient hero stats, especially with unverifiable numbers.
- Fade-and-slide-up entrance on every section; hover lift on every card.
- Vague buzzword copy ("supercharge your workflow", "seamless experience").

Test: write the plan, then imagine the plan an average designer would write for a similar brief. Anything that matches it needs a better reason or a replacement.

## 5. Art direction

- **One idea.** State the concept in one sentence and make every choice serve it.
- **Spend boldness in one place.** One memorable element (a hero treatment, a type moment, an interactive demo, an unusual layout). Everything around it is quiet and disciplined.
- **Hero**: open with the most characteristic thing in the subject's world, in the most appropriate form: headline, image, product in use, live demo, interactive moment. Decide deliberately.
- **Structure is information.** Borders, dividers, labels, numbering and badges must encode something real about the content.
- **Subtract.** Before finishing, remove one decorative element. Then ask whether another can go.

## 6. Typography

- Use one family or two. With two, make them clearly different (for example a serif and a sans, or a grotesk and a mono), each with a defined role.
- Choose deliberately for the subject, not from the families you reach for on every project.
- Build a modular scale (ratio between 1.125 and 1.333 for UI, up to 1.5 for editorial) with fluid sizing via `clamp()` for display sizes.
- Body text 16-20 px equivalent, line-height 1.5-1.7 (serif slightly more), line length 45-80 characters (`max-width: 65ch` is a good default), headings line-height 1.05-1.25.
- Limit weights to what you use; prefer variable fonts; subset and self-host where licensing allows; `font-display: swap` or `optional`; use size-adjusted fallbacks to avoid layout shift.
- Use real typographic characters: curly quotes, ellipsis, en and em dashes, proper minus, non-breaking spaces before units. Tabular numerals in tables and prices.
- Control wrapping: `text-wrap: balance` for headings, `pretty` for paragraphs. Never rely on it for correctness.
- Avoid all caps for long text and avoid tracking-out lowercase. Reserve small caps and caps for genuinely short labels, with letter-spacing.
- Treat type as a design material in headlines: scale, weight, width, spacing and alignment can carry the personality without decoration.
- Support the scripts the audience uses (Arabic, Devanagari, CJK, and so on) with appropriate fonts, line-heights and direction.

## 7. Color

- Define 4-6 named base colors, plus semantic roles: background, surface, surface-raised, foreground, muted-foreground, border, primary, primary-foreground, accent, success, warning, danger, info, focus ring.
- Prefer a perceptual color space (OKLCH) to build ramps with even lightness steps; check results on real screens.
- Contrast: text 4.5:1 (3:1 for large text), meaningful UI components and focus indicators 3:1, against every background they appear on, in every theme.
- Never encode meaning with color alone; pair with text, icon, shape or pattern.
- Limit saturated color to what must draw attention. A restrained palette plus one confident accent beats a rainbow.
- Check colors under common color-vision deficiencies and in grayscale.
- Tint neutrals toward the brand hue lightly for cohesion. Avoid pure #000 on pure #fff for long reading when a softer pairing is more comfortable, but keep contrast compliant.

## 8. Layout and space

- Pick a layout concept in one sentence and sketch it as an ASCII wireframe for each key view and breakpoint.
- Use a spacing scale (for example 4/8/12/16/24/32/48/64/96) and stick to it. Vary density deliberately: tight within groups, generous between groups.
- Alignment is a decision: state left, centered or justified per section, and be consistent.
- Use grid for page structure and flex for component internals. Use container queries for components that live in different contexts.
- Establish a clear visual hierarchy: one primary focal point per view, then secondary, then tertiary. Squint test: the hierarchy should survive a blur.
- Use whitespace and proximity before borders and boxes. Do not wrap everything in cards.
- Define max content widths, gutters and breakpoints from the content, not from device lists. Common starting points: 375, 768, 1024, 1280, 1536 px.
- Plan for long, short and missing content in every slot.

## 9. Components and states

Design every component in every state, not just the happy path:

- Default, hover, active/pressed, focus-visible, disabled, selected, loading, error, success, empty, read-only.
- Skeleton or progressive loading that matches final layout.
- Empty states that explain what belongs here and offer the next action.
- Error states that say what happened and how to fix it, near the cause.
- Touch targets at least 44x44 px (24x24 CSS px is the hard minimum in WCAG 2.2) with adequate spacing.
- Destructive actions: confirmation or undo, with the safest option as the default.
- Forms: visible labels, helper text, inline validation on blur or submit, preserved input on error, clear required and optional marking, logical tab order.
- Tables and data: sortable, filterable, responsive strategy (scroll, stack, or prioritize columns), numeric alignment, sticky headers where useful.
- Navigation: clear current location, predictable placement, keyboard operable, works at every breakpoint, deep-linkable state.

## 10. Motion

- Motion must explain or guide: show what changed, where something came from, what is loading, or draw attention to the one important thing.
- Prefer one orchestrated moment (a single load sequence or reveal) over scattered effects. Do not animate everything on scroll.
- Motion that responds to a user action (open, expand, confirm, drag) is welcome and should feel immediate.
- Durations: 100-200 ms for small feedback, 200-400 ms for transitions, longer only for storytelling. Use easing with intent (ease-out for entering, ease-in for leaving, spring for physical feel).
- Animate `transform` and `opacity`; avoid animating layout properties. Never `transition: all`.
- Respect `prefers-reduced-motion`: replace large motion with fades or nothing. Provide pause or stop for any autoplay motion over five seconds.
- View transitions, scroll-driven animations and similar newer APIs: use as progressive enhancement, with a graceful fallback.

## 11. Imagery and iconography

- Use real photography, product screenshots or purpose-made illustration. Avoid stock clichés. If assets are missing, use clearly marked placeholders with the correct aspect ratio.
- Choose one icon family and one stroke weight; use SVG; label icon-only controls; do not use emoji as UI icons.
- Prepare responsive images: modern formats (AVIF, WebP) with fallbacks, `srcset` and `sizes`, explicit dimensions, art direction via `<picture>` when crops differ.
- Treat illustrations and data visualizations as part of the system: shared palette, stroke, corner and texture rules.
- Charts: pick the form for the question, label directly, avoid chartjunk, make them accessible with text summaries and data tables.

## 12. Content and copy

Words are interface. Bring the same care to copy as to spacing.

- Write from the user's perspective in plain language. Name things by what users understand ("notifications"), not by system internals ("webhook config").
- Use active voice. Buttons state the outcome: "Save changes", "Send invoice", not "Submit" or "Continue".
- Keep names consistent across the flow: if the button says "Publish", the confirmation says "Published".
- Treat errors and emptiness as direction, not mood: say what went wrong and how to fix it; do not apologize or blame.
- Sentence case by default; consistent punctuation; numerals for counts; specific over clever.
- Each element has one job: heading names, body explains, button acts.
- Never invent statistics, testimonials or logos. Use realistic placeholders labeled as such.

## 13. Responsive and adaptive design

- Design mobile-first, then enhance. Test at 320, 375, 768, 1024, 1440 and wide screens.
- Support portrait and landscape, browser zoom to 400 percent, text-only zoom, and user spacing overrides without loss of content or function.
- Account for input modes: touch, mouse, keyboard, stylus, voice control. Hover is never the only way to reveal something.
- Respect user preferences: `prefers-color-scheme`, `prefers-reduced-motion`, `prefers-contrast`, `forced-colors`, `prefers-reduced-data` where supported.
- Handle safe areas, dynamic viewport units (`dvh`, `svh`), virtual keyboards and foldables.
- Plan print styles for documents, receipts and articles.

## 14. Dark mode and theming

- Design dark as its own palette, not an inversion: lower contrast extremes, elevated surfaces lighter, desaturated accents, tested contrast.
- Implement with CSS custom properties; set `color-scheme`; follow the system preference by default with a user override that persists; avoid a flash of the wrong theme on load.
- Support brand theming through token overrides, not forked stylesheets.

## 15. Design systems and tokens

- Layers: primitive tokens (raw values) → semantic tokens (roles such as `--color-surface`) → component tokens (`--button-bg`). Components consume semantic or component tokens only.
- Name by role, not by value (`--color-danger`, not `--color-red-500` in components).
- Document each component: purpose, anatomy, variants, states, accessibility notes, do and don't.
- Keep variants few. If a component needs many props to look right, it is probably two components.
- Export tokens in the format the stack consumes (CSS variables, a Tailwind theme, a typed object, or a design-token JSON).

## 16. The plan template

Pass 1 (compact):

```
Concept: <one sentence>
Subject / audience / primary job: <three short lines>

Color: <4-6 named hex values> + semantic roles
Type: <families, roles, scale, weights>
Layout: <concept sentence + alignment guidance>
  ASCII wireframe (desktop):   ASCII wireframe (mobile):
Components and states to build: <list>
Motion: <the one orchestrated moment + interaction feedback>
Imagery and icons: <sources, treatment>
Principles: <2-3 lines on what makes this one unique>
Libraries: <only what is needed, with reasons>
Keep list: <existing things preserved>
```

Pass 2 (critique): list each part that resembles a generic default, say what replaced it and why. Only then present the plan.
