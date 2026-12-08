# Engineering Guide (Phase 2)

Contents: 1 Working method · 2 Tokens and theming · 3 Architecture · 4 HTML and semantics · 5 Accessibility · 6 CSS · 7 Responsive · 8 Performance · 9 Images, fonts, media · 10 JavaScript and state · 11 Forms · 12 Navigation and routing · 13 Internationalization · 14 Security and privacy · 15 SEO and metadata · 16 Framework notes · 17 Testing and tooling · 18 Verification loop

---

## 1. Working method

- Detect the stack first (manifests, lockfile, config, folder layout, rendering mode). Use the versions installed, and consult current documentation for those versions. Do not use APIs from other major versions.
- Follow existing conventions (naming, folder structure, lint rules, formatting). Match the project, not your preferences.
- Work in small batches. After each batch: build, lint, type-check, look at it in the browser.
- Keep behavior and business logic intact. If the design requires behavior change, state it explicitly and get agreement.
- Prefer deleting code to adding code. Reuse existing components. Add a dependency only when it clearly beats writing 50 lines, and pin its version.
- Commit-sized changes with clear messages if the user wants commits.

## 2. Tokens and theming

1. Audit hard-coded colors, font sizes, spacing, radii, shadows, z-indexes, durations and breakpoints.
2. Map them onto the project's existing token system (CSS custom properties, utility-framework theme, theme object). Extend it; never create a parallel one.
3. Layer tokens: primitives → semantic roles → component tokens.
4. Migrate one component at a time; changing token values alone restyles only code that already uses tokens.
5. Provide light and dark values (and high-contrast where appropriate) for every semantic token; set `color-scheme`; avoid theme flash on first paint by setting the theme before first render.
6. Keep z-index in a documented scale; keep breakpoints in one place.

## 3. Architecture

- Components have one responsibility, a small typed API, and sensible defaults. Compose rather than configure.
- Separate presentation from data fetching and business logic.
- Co-locate styles, tests and stories with components; share through a clear public surface.
- Prefer headless, accessible primitives (menus, dialogs, comboboxes, tabs, tooltips) from a maintained library over hand-rolled widgets. Build custom ones only to the full ARIA Authoring Practices pattern.
- Avoid premature abstraction; extract on the third repetition.
- Strict TypeScript where the project uses it: no `any` without a comment, exhaustive unions, validated external data at the boundary.
- Error boundaries and fallbacks around risky subtrees; never show a blank screen.

## 4. HTML and semantics

- Landmarks: one `<header>`, `<nav>`, `<main>`, `<footer>`, with labeled regions where there are several.
- Heading hierarchy is logical (one `h1`, no skipped levels), independent of visual size.
- `<button>` for actions; `<a href>` for navigation; never clickable `div` or `span`.
- Lists for lists, tables for tabular data (with `<caption>`, `<th scope>`), `<figure>`/`<figcaption>`, `<time datetime>`, `<address>`, `<details>`/`<summary>`, `<dialog>`, `<search>` where they fit.
- Use the native element before ARIA. Add ARIA only to fill genuine gaps, and never to contradict native semantics.
- Set `lang` on `<html>` (and on foreign-language passages), a meaningful `<title>`, and the viewport meta without disabling zoom.
- Provide a skip link to main content.

## 5. Accessibility (target WCAG 2.2 AA minimum)

- **Keyboard**: everything operable by keyboard; logical tab order; no keyboard traps; custom widgets implement expected keys (arrows in menus/tabs, Escape to close, Home/End where expected).
- **Focus**: visible `:focus-visible` indicator with 3:1 contrast and adequate size; never remove outlines without replacement; manage focus on route changes, dialogs (trap, restore), disclosures and after deleting the focused element; focused elements must not be hidden behind sticky UI.
- **Names and roles**: every control has an accessible name (visible label preferred; `aria-label` for icon-only); name includes visible text; state exposed via native attributes or ARIA (`aria-expanded`, `aria-pressed`, `aria-current`, `aria-selected`, `aria-invalid`, `aria-describedby`).
- **Images**: meaningful `alt`; `alt=""` for decorative; complex graphics get long descriptions; decorative SVG gets `aria-hidden="true"`.
- **Forms**: labels, instructions, error identification and suggestion, `aria-describedby` for hints and errors, `autocomplete` tokens, no placeholder-as-label.
- **Dynamic content**: `aria-live="polite"` for status messages; `role="alert"` sparingly for urgent errors; announce route changes; do not steal focus without reason.
- **Targets and gestures**: pointer targets at least 24x24 CSS px (aim for 44x44); drag has a non-drag alternative; no path-based or multi-touch gestures as the only method; consistent help and no redundant entry (WCAG 2.2).
- **Color and contrast**: 4.5:1 text, 3:1 large text and UI; do not rely on color alone; support `forced-colors` and `prefers-contrast`.
- **Motion and time**: respect `prefers-reduced-motion`; no flashing over three times per second; pause/stop/hide for auto-moving content; adjustable or extendable timeouts.
- **Media**: captions, transcripts, audio descriptions as applicable; no autoplay with sound; keyboard-operable controls.
- **Zoom and reflow**: usable at 400 percent zoom with no two-dimensional scrolling for text content; honor text-spacing overrides.
- **Authentication**: allow paste and password managers; no cognitive-test-only logins.
- Test with a keyboard, a screen reader (VoiceOver, NVDA or TalkBack), zoom, and automated tools (axe, Lighthouse). Automated tools catch only a fraction; manual passes are mandatory.

## 6. CSS

- Use modern CSS: custom properties, `clamp()`, `min()`/`max()`, logical properties (`margin-inline`, `padding-block`, `inset`), grid, `gap`, `aspect-ratio`, container queries, `:has()`, `:where()`/`:is()` for specificity control, cascade layers (`@layer`), `color-mix()`, `oklch()`, `@property`, subgrid, `text-wrap`, `dvh`/`svh`/`lvh`. Use progressive enhancement and `@supports` where support is partial; check current browser support for the project's targets.
- Keep specificity low and flat. Beware type selectors, class selectors and element selectors cancelling each other (a classic case: section padding overridden by a more specific rule). Use layers or consistent single-class naming.
- Use a sensible reset, `box-sizing: border-box`, and `:root { color-scheme: light dark; }` when both themes exist.
- Prefer layout with flex and grid over JS measurement and absolute positioning.
- Use logical properties and `dir` aware layouts so RTL works.
- Avoid magic numbers; use tokens. Avoid `!important` except for utilities and user-preference overrides.
- Animate `transform` and `opacity`; set `will-change` sparingly and only temporarily; never `transition: all`.
- `overscroll-behavior: contain` for modals, drawers and scroll panels; `scroll-margin-top` for anchored headings; `scroll-padding` with sticky headers; `touch-action: manipulation` on controls.
- Use `@media (hover: hover)` for hover-only affordances; `@media (pointer: coarse)` to enlarge targets.
- Print stylesheet for content pages.
- Utility-first frameworks: keep class lists readable, extract components rather than `@apply` sprawl, configure the theme from tokens, and make sure dynamic class names are discoverable by the compiler.

## 7. Responsive

- Mobile-first media queries and fluid scaling; breakpoints driven by content.
- Test at 320, 375, 768, 1024, 1440 and ultrawide; portrait and landscape; zoomed.
- No horizontal page scroll; wide content (tables, code) scrolls inside its own container.
- Use `env(safe-area-inset-*)` with `viewport-fit=cover` for full-bleed layouts; account for virtual keyboards and dynamic toolbars.
- Images, video and embeds are fluid and keep their aspect ratio.

## 8. Performance (Core Web Vitals and beyond)

Targets at the 75th percentile: LCP under 2.5 s, INP under 200 ms, CLS under 0.1. Measure with real tools (Lighthouse, WebPageTest, the browser performance panel, field data if available), not guesses.

- **Loading**: ship less JavaScript. Code-split by route and heavy component; lazy-load below-the-fold and rarely used UI; defer non-critical scripts; avoid blocking CSS; inline only critical CSS; tree-shake; check bundle size when adding a dependency; avoid duplicate libraries.
- **LCP**: identify the LCP element; give it `fetchpriority="high"`, correct size, modern format and no lazy-loading; preconnect to required origins; preload critical fonts and hero image where appropriate.
- **CLS**: reserve space for images, embeds, ads, banners and late fonts (`width`/`height` or `aspect-ratio`); size-adjusted font fallbacks; avoid inserting content above existing content.
- **INP**: keep main-thread tasks short; break up long tasks; debounce and throttle; avoid layout thrash (batch reads then writes); move heavy work to workers; use `content-visibility: auto` and virtualization for long lists (over roughly 50 items).
- **Rendering**: avoid layout reads during render; memoize only where profiling shows benefit; keep state close to where it is used; avoid unnecessary re-renders and large context values.
- **Network**: HTTP caching with immutable hashed assets, compression (Brotli), HTTP/2 or 3, a CDN, prefetch likely next routes, resource hints used sparingly.
- **Third parties**: audit each; load after interaction or idle; facade heavy embeds (video, maps, chat).
- **Animation**: compositor-friendly properties only; pause offscreen loops; prefer CSS over JS animation where possible.
- Set and enforce a performance budget in CI if the project has CI.

## 9. Images, fonts, media

- Responsive images with `srcset`, `sizes`, AVIF/WebP with fallbacks, explicit `width` and `height`, `loading="lazy"` and `decoding="async"` below the fold.
- SVG for icons and simple illustration; optimize and inline only small ones; ensure accessible names.
- Prefer short muted looping `<video>` to animated GIF; provide `poster` and reduced-motion still.
- Fonts: self-host, subset, WOFF2, variable where it reduces files, preload the one or two critical files, `font-display` chosen deliberately, size-adjusted fallbacks.
- Lazy-load embeds (iframes) and give them dimensions and titles.

## 10. JavaScript and state

- Prefer platform features to libraries. Know what the platform now provides (dialog, popover, `inert`, `IntersectionObserver`, `ResizeObserver`, `URLSearchParams`, Intl, `structuredClone`, `AbortController`, View Transitions).
- State lives in the URL when it is shareable (filters, tabs, pagination, search, selected item), in server state caches for remote data, in local component state for transient UI, and in a global store only when truly global.
- Handle loading, error, empty and stale states for every async operation; cancel stale requests; avoid race conditions; retry with backoff where sensible; make mutations optimistic only when you can roll back.
- Validate and parse external data at boundaries; never trust the client for authorization.
- Event handling: passive listeners for scroll and touch where possible; clean up listeners, timers and observers; avoid memory leaks.
- Avoid layout reads in hot paths. Debounce resize and input handlers.
- Persist user preferences (theme, density, language) deliberately; wrap storage access in try/catch and handle it being unavailable.

## 11. Forms

- Correct `type`, `inputmode`, `autocomplete`, `name`, `enterkeyhint`; labels bound with `for`/`id` or wrapping; never block paste; disable spellcheck for emails, codes and usernames; do not auto-capitalize identifiers.
- Placeholders are examples, not labels; end example placeholders with an ellipsis; use helper text for rules.
- Validation: native constraints first, then custom; validate on blur and submit rather than every keystroke; show errors inline next to the field with a fix suggestion; move focus to the first invalid field on submit; keep user input on error; summarize errors for long forms.
- Submission: disable only after the request starts; show progress; prevent double submits; handle server errors and offline; confirm success clearly; warn before leaving with unsaved changes.
- Large inputs: handle IME composition correctly (Enter shortcuts must not fire during composition); support paste, drag and drop and keyboard alternatives for file upload with progress and size/type limits.
- Multi-step flows: show progress, allow back, preserve data, deep-link steps.

## 12. Navigation and routing

- Real links for navigation (middle-click, Ctrl/Cmd-click, right-click work). Prefetch likely destinations.
- Reflect meaningful state in the URL and restore scroll position and focus on back navigation.
- On client-side route change: update the title, move focus to the new content or heading, announce the change.
- Provide meaningful 404, 500 and offline pages with a path forward.
- Confirm destructive actions or provide undo.

## 13. Internationalization and localization

- Externalize strings; no concatenated sentences; support plurals and gender via ICU message format or the framework's tool.
- Use `Intl.DateTimeFormat`, `Intl.NumberFormat`, `Intl.RelativeTimeFormat`, `Intl.ListFormat`, `Intl.Collator`, never hard-coded formats.
- Detect language from `Accept-Language` or `navigator.languages`, not IP; let users override and persist.
- RTL: set `dir`, use logical CSS properties, mirror directional icons, test with real RTL content.
- Allow 30-40 percent text expansion; avoid fixed-width containers for text; mark non-translatable tokens with `translate="no"`.
- Support appropriate fonts and line-heights for each script; test with long words and no-space scripts.

## 14. Security and privacy

- Escape or sanitize all untrusted content; avoid `dangerouslySetInnerHTML`/`innerHTML` with unsanitized data; prevent XSS and injection in URLs and attributes.
- Add `rel="noopener noreferrer"` to untrusted `target="_blank"` links.
- Set a Content-Security-Policy, secure cookies (`HttpOnly`, `Secure`, `SameSite`), CSRF protection for cookie-authenticated mutations, and sensible CORS.
- Never ship secrets to the client; treat all `NEXT_PUBLIC`-style variables as public.
- Use Subresource Integrity for third-party scripts when possible; pin versions; audit dependencies for known vulnerabilities and licenses.
- Respect privacy: collect only what is needed, honor consent and Do Not Track-style signals where required, avoid fingerprinting, and provide data controls.
- Sanitize and validate file uploads and user-generated content; handle very long or malicious strings.

## 15. SEO and metadata

- Unique `<title>` and meta description per page; canonical URL; Open Graph and social card tags; `theme-color`; manifest and icons.
- Semantic structure and headings; descriptive link text; structured data (JSON-LD) where it adds value.
- Server-render or pre-render content that must be indexed; `robots`, sitemap, and correct status codes and redirects.
- `hreflang` for multi-language sites.

## 16. Framework notes

Check the project's actual framework and version, then apply its current idioms. General guidance:

- **React / Next.js / Remix**: prefer Server Components or server rendering for static content; keep client components small; keep hooks rules; stable keys; avoid effects for derived data; use Suspense and error boundaries; handle hydration safely (no non-deterministic render output, guard date and random values, controlled inputs need handlers or use defaults); optimize images and fonts with the framework's built-ins.
- **Vue / Nuxt**: composition API with typed props and emits; avoid mutating props; use `v-for` keys; lazy hydrate where available.
- **Svelte / SvelteKit**: use stores and runes per the installed major version; avoid unnecessary reactivity; progressive enhancement for forms.
- **Astro**: ship zero JS by default; hydrate islands only when needed.
- **Angular**: standalone components, signals where available, OnPush change detection, typed forms.
- **Plain HTML/CSS/JS**: use native modules, custom properties and progressive enhancement; no build step required for small sites.
- **Tailwind**: tokens in the theme, component extraction, consistent ordering via the official plugin, accessible variants (`focus-visible`, `motion-reduce`, `forced-colors`).
- **Component libraries (shadcn-style, Radix, Headless, Material, Ant, etc.)**: customize through tokens and variants, keep accessibility behavior intact, do not fork internals.

## 17. Testing and tooling

- Lint (ESLint with accessibility rules), format, type-check, unit-test logic, component-test states, end-to-end test critical flows, visual-regression test key screens, run automated accessibility checks in CI.
- Test with real devices or emulation, throttled network and CPU, and slow/offline conditions.
- Run the production build, not just the dev server, before declaring done.
- Document: README updates, component usage notes, token reference, decisions and trade-offs.

## 18. Verification loop

After each batch:

1. Build, lint, type-check, run tests.
2. Open in the browser at 375, 768, 1440; both themes; keyboard only; zoomed to 200 percent.
3. Check each changed component in every state.
4. Look for layout shift, console errors and warnings, failed requests.
5. Fix before continuing. Keep a short note of what changed.
