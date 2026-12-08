# Audit and Fix Guide (Phase 3)

Contents: 1 Procedure · 2 Severity · 3 Checklist · 4 Anti-patterns to flag on sight · 5 Design review · 6 Fix workflow · 7 Report format

---

## 1. Procedure

1. List every file changed or in scope (diff, change log, or the glob the user named). If none are known, ask which files to review.
2. Read each file completely. Do not skim.
3. Check against every section of the checklist below that applies to the file.
4. Record findings with `file:line`, a short issue statement, and a severity.
5. Fix findings yourself, highest severity first.
6. Re-run the audit on touched files until clean.
7. Run lint, type-check, tests and the production build. Report real results. If something cannot be run, say so.

## 2. Severity

- **Blocker**: breaks function, blocks keyboard or assistive-tech users, leaks data, security flaw, crashes, serious contrast failure. Fix now.
- **Major**: noticeable performance regression, layout shift, broken state (empty, error, loading), missing focus management, responsive break. Fix now.
- **Minor**: polish, consistency, typography, micro-copy, small inefficiencies. Fix if cheap, otherwise list.
- **Decision**: needs a product, brand or content choice. List separately with a recommendation.

## 3. Checklist

### Accessibility
- Icon-only controls have an accessible name; every form control has a label.
- Actions are `<button>`, navigation is `<a href>`; no clickable `div` or `span`.
- Everything works with the keyboard alone; logical tab order; no traps; Escape closes overlays.
- Images have `alt` (empty when decorative); decorative icons and SVG are hidden from assistive tech.
- Heading levels are sequential; landmarks present; skip link present; `lang` set; page title meaningful.
- Dynamic updates (toasts, validation, loading) are announced via live regions or focus management.
- ARIA is used only where native semantics are not enough, and is correct (valid roles, states and relationships).
- Contrast: text 4.5:1, large text and UI components 3:1, in every theme and state; information is not color-only.
- Targets at least 24x24 CSS px (prefer 44); drag and gesture actions have simple alternatives.
- Media has captions or transcripts; nothing autoplays with sound; flashing limits respected.
- Content reflows at 400 percent zoom and survives text-spacing overrides.

### Focus and interaction
- Visible `:focus-visible` indicator on every interactive element; no `outline: none` without replacement.
- Focus moves sensibly on route change, dialog open and close, deletion and error.
- Sticky headers, footers and overlays do not cover the focused element.
- Hover, active, focus, disabled and loading states exist and have increasing prominence.
- No hover-only functionality; `touch-action: manipulation` on controls; scroll containment in modals and drawers.

### Forms
- Correct `type`, `inputmode`, `autocomplete`, `name`; labels bound to controls; paste never blocked.
- Errors inline with a fix suggestion; first invalid field focused on submit; input preserved on error.
- Submit prevents double sends and shows progress; unsaved-change warning where data loss is possible.
- Placeholders are examples, not labels; spellcheck and autocapitalize off for identifiers.
- IME composition handled for Enter-key shortcuts.

### Animation and motion
- `prefers-reduced-motion` honored; autoplay motion over five seconds can be paused.
- Only `transform` and `opacity` animated; no `transition: all`; correct `transform-origin`.
- Animations are interruptible and do not leave the UI in an inconsistent state.
- No scattered entrance effects; one orchestrated moment at most.

### Typography and content
- Typographic characters correct (ellipsis, curly quotes, dashes, non-breaking spaces in units and brand names).
- Tabular numerals for numbers that must align; balanced headings; comfortable line length.
- Long, short, empty and user-generated content handled (truncate, clamp, wrap, `min-width: 0` on flex children).
- Copy: active voice, specific button labels, errors include the fix, consistent terminology, no invented claims.

### Images and media
- Explicit dimensions or `aspect-ratio`; modern formats; `srcset` and `sizes`; lazy-load below the fold; LCP image prioritized.
- Video preferred over GIF; posters and reduced-motion fallbacks provided.
- Embeds lazy-loaded, titled, sized.

### Performance
- No layout reads in render or hot paths; reads and writes batched.
- Long lists virtualized or `content-visibility` applied; no unnecessary re-renders.
- Bundle impact checked for new dependencies; code-split by route and heavy component.
- Fonts preloaded sparingly with `font-display` and fallback metrics; critical origins preconnected.
- No render-blocking third parties; no layout shift from late content.
- Core Web Vitals within targets (LCP under 2.5 s, INP under 200 ms, CLS under 0.1) where measurable.

### Navigation and state
- URL reflects shareable state; links are real links; back and forward restore state and scroll.
- Destructive actions confirmed or undoable.
- Loading, error, empty and offline states exist for every async surface.

### Layout and responsive
- No unintended horizontal scroll; wide content scrolls in its own container.
- Safe-area insets handled for full-bleed layouts; dynamic viewport units used where needed.
- Works at 320, 375, 768, 1024, 1440 and wide; portrait and landscape; zoomed.
- Flex and grid used rather than JS measurement.

### Theming and dark mode
- `color-scheme` set; theme-color meta matches; no flash of wrong theme; native form controls themed.
- Semantic tokens used; no stray hard-coded colors, sizes or z-indexes.
- High-contrast and forced-colors modes remain usable.

### Internationalization
- Dates, numbers, currency and lists use `Intl`; no hard-coded formats or concatenated sentences.
- RTL works with logical properties; text expansion tolerated; non-translatable tokens marked.
- Language detected from headers or navigator, not IP.

### Security and privacy
- No unsanitized HTML injection; untrusted links use `rel="noopener noreferrer"`.
- No secrets in client code; cookies and headers hardened; third-party scripts reviewed.
- Uploads and user-generated content validated; personal data minimized.

### Code quality
- Types sound (no unexplained `any`); props validated; errors handled; no dead code or console noise.
- Naming, structure and formatting match the project; no duplicated components; no parallel theme systems.
- Tests cover critical paths and every new state; accessibility checks pass in CI where available.
- Hydration safe (SSR): no non-deterministic render output; controlled inputs have handlers; warnings suppressed only with justification.

## 4. Anti-patterns to flag on sight

- Zoom disabled (`user-scalable=no`, `maximum-scale=1`).
- Paste blocked on inputs.
- `transition: all`.
- `outline: none` with no replacement.
- Clickable `div` or `span`; navigation done with `onClick` instead of a link.
- Images without dimensions; huge unoptimized images.
- Large arrays rendered without virtualization.
- Inputs without labels; icon buttons without names.
- Hard-coded date, number or currency formats.
- `autoFocus` without clear justification (and on mobile).
- Animated GIF where compressed video fits.
- Gesture-only or hover-only actions.
- Color-only status indication.
- Placeholder used as the only label.
- Infinite autoplay carousels without controls.
- Modal without focus trap, Escape handling or focus restore.
- Layout built with fixed pixel widths that break at zoom or in other languages.
- Fake data presented as real (invented stats, testimonials, logos).

## 5. Design review

Compare the build to the Phase 1 plan.

- Is the one memorable element present and working?
- Did generic defaults creep back (identical card grids, gradient decoration, eyebrow labels on everything, scattered entrance animation)?
- Is the hierarchy clear under a squint test?
- Do spacing, radius, shadow and type follow the tokens consistently?
- Do copy and visuals feel specific to this subject?
- What single accessory can still be removed?

Fix drift the same way as any defect, and tell the user what changed.

## 6. Fix workflow

1. Group findings by root cause; fix the cause, not each symptom.
2. Apply fixes in severity order; keep each fix minimal and local.
3. Re-test the affected component in all states and breakpoints.
4. Re-run automated checks (lint, types, tests, accessibility, build).
5. Re-audit the touched files.
6. Stop when the audit is clean, or when only listed decisions remain.

## 7. Report format

Terse. Group by file. Skip explanation unless the fix is non-obvious.

```
## src/components/Button.tsx
src/components/Button.tsx:42 [blocker] icon button missing accessible name
src/components/Button.tsx:55 [major] animation ignores prefers-reduced-motion
src/components/Button.tsx:67 [minor] transition: all -> list properties

## src/components/Modal.tsx
src/components/Modal.tsx:12 [major] no focus restore on close
src/components/Modal.tsx:34 [minor] "..." -> "…"

## src/components/Card.tsx
pass

## Decisions needed
- Hero image: no licensed photo available; placeholder in place. Provide asset or approve illustration.

## Checks
lint: pass · types: pass · tests: 48 passed · build: pass · a11y scan: 0 violations
```

After fixing, show the same report format with remaining items only, or `all clear`.
