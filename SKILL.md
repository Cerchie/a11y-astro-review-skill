---
name: a11y-astro
description: >
  Accessibility review skill for Astro sites with MDX content. Use this skill
  whenever the user asks to audit, check, review, or improve the accessibility
  of their Astro project — including .astro layout files, MDX articles, CSS, and
  any custom components. Also trigger when the user mentions WCAG, a11y, screen
  readers, contrast, skip links, focus, ARIA, or asks "is my site accessible?"
  even if the full context isn't clear yet. This skill covers both static
  analysis of source files and concrete fix recommendations grounded in WCAG 2.2
  AA and the A11Y Project checklist.
---

# Accessibility Review — Astro + MDX

Your job is to audit an Astro project for accessibility issues and give the user
clear, prioritised, actionable fixes. Ground every finding in WCAG 2.2 AA (or
the A11Y Project checklist) and always say *why* it matters to a real user, not
just which criterion number it violates.

## What to audit

Work through every layer of the project:

### 1. Layouts and shell (`.astro` files in `src/layouts/` and `src/pages/`)

- `<html>` has a `lang` attribute (e.g. `lang="en"`)
- Every page has a unique, descriptive `<title>`
- A visible **skip link** exists (`<a href="#main-content">Skip to main content</a>`) and the target `id` exists on the `<main>` element
- Landmark structure: one `<main>`, one `<header>` at body level, one `<footer>` at body level; `<nav>` elements have `aria-label` when there are multiple
- `<nav>` active links use `aria-current="page"`
- No positive `tabindex` values anywhere
- `autofocus` is not used
- Focus styles are never set to `outline: none` without an equivalent custom replacement

### 2. MDX content files (`src/content/**/*.mdx`)

- **Heading hierarchy**: one `# H1` per document; levels never skip downward (e.g. `##` straight to `####`)
- **Link text**: every `[link text](url)` describes the destination — no "click here", "read more", or bare URLs as the entire link text
- **Images**: every `![alt](src)` has meaningful alt text; decorative images use `![]()` (empty alt)
- **Complex images** (charts, diagrams): have a caption or adjacent description in the surrounding MDX text
- **Tables**: used only for tabular data, never for layout; header row present
- **Lists**: actual list syntax (`- ` or `1. `), not manual formatting
- **New-tab links**: if a link opens in a new tab, the link text or an adjacent note says so
- **Language**: no justified text (flagged via CSS); plain language preferred over jargon

### 3. CSS (`public/style.css` or scoped `<style>` blocks)

- Color contrast: normal text ≥ 4.5:1, large text ≥ 3:1, UI components ≥ 3:1
  (flag hardcoded color pairs you can evaluate; note ones that need a contrast checker tool)
- `prefers-reduced-motion` media query used for any animations or transitions
- No `outline: none` / `outline: 0` without a custom focus style nearby
- Text resizes to 200% without horizontal overflow
- No `user-scalable=no` in the viewport meta tag
- `text-transform: uppercase` on body text is flagged (readability issue for dyslexic users)

### 4. Interactive components and ARIA

- Buttons use `<button>`, not `<div>` or `<a>` without `href`
- Decorative inline SVG icons have `aria-hidden="true"`
- Meaningful SVGs have `role="img"` and `aria-label` or `<title>` + `aria-labelledby`
- `aria-current`, `aria-expanded`, `aria-label`, `aria-describedby` used correctly where present
- No duplicate `id` attributes across the page
- Status messages use `role="status"` or `role="alert"` so they're announced without moving focus

### 5. Images and media

- All `<img>` have `alt` attributes (even `alt=""` for decorative)
- Hero images that are purely decorative have `alt=""`  and `aria-hidden="true"`
- No `autoplay` on audio or video
- If video is present: captions for prerecorded content

---

## How to run the audit

1. **Read the files** — start with layouts (`Base.astro`, `ArticlePage.astro`), then the global CSS, then a representative sample of MDX content files (2–3 articles).
2. **Check each layer** against the criteria above.
3. **Triage** — sort findings into three buckets:
   - 🔴 **Critical** — blocks access for screen reader or keyboard users (missing skip link, keyboard trap, missing alt on informative image, no `lang`, no page title)
   - 🟡 **Important** — degrades experience significantly (contrast failure, missing focus style, non-descriptive links, heading skip)
   - 🟢 **Enhancement** — improves quality of life (adding `prefers-reduced-motion`, improving alt text quality, adding `aria-current`)
4. **For each finding**, provide:
   - What the issue is and which file/line it's in
   - Why it matters (the real-user impact)
   - The exact fix (show the corrected code)
5. After listing findings, **offer to apply the fixes** — ask the user whether they want you to fix everything, just the critical issues, or specific items.

---

## Common Astro-specific patterns to watch for

- **Layouts passing `title` as a prop**: make sure every page actually passes a unique, descriptive title, not just the site name
- **`heroImage` with `alt=""` and `aria-hidden="true"`**: appropriate only if the image is decorative — if the image conveys meaning the reader needs, it needs real alt text
- **`aria-hidden="true"` on section labels**: fine for decorative repetition, but verify the same information is conveyed by a heading or other means
- **`set:html`** used for hero credits or other injected HTML: check that injected `<a>` tags have descriptive text
- **Poetry/article slug pages**: each slug page is a distinct document and needs its own descriptive `<title>` and a logical `<h1>`
- **MDX `# Heading` inside articles**: the `<h1>` in MDX may conflict with an `<h1>` rendered by the layout — check that only one `<h1>` appears in the final HTML

---

## Quick reference: top 10 issues by frequency

1. Insufficient color contrast (most common; check text on `var(--fog)`, `var(--faint)`, `var(--slate)`)
2. Missing or empty alt text on informative images
3. Non-descriptive link text ("read more", "click here")
4. Missing `lang` on `<html>`
5. Missing or duplicate page `<title>`
6. No skip link
7. Focus indicator removed or invisible
8. Heading levels skipped
9. No `aria-current="page"` on active nav link
10. `prefers-reduced-motion` not respected for transitions/animations
