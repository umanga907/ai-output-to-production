# AI output → production standard

The same B2B landing page, twice. Same content, same copy, same stack.

**Live:** https://umanga907.github.io/ai-output-to-production/

Toggle between the two with the control at the bottom of the page.

![Before and after](preview.png)

## What this shows

**Before** is what an AI tool typically hands you. It looks fine in a screenshot: purple gradient hero, generic headline, placeholder logos, three feature cards with emoji icons. It works. It is also indistinguishable from a thousand other pages.

**After** is the same content rebuilt. Editorial type pairing, a real type scale, spacing on tokens, restrained colour, a considered layout. Nothing was added to the page. Nothing was removed. Only the craft changed.

## The before is deliberately left broken

This is the part most before/after demos skip.

The "before" section has no skip link, no semantic landmarks, no focus states, no reduced-motion handling, and navigation links that cannot be reached by keyboard. That is not an oversight in this repo. It is an accurate reproduction of what generated markup usually looks like, and it is the part nobody checks because it does not show up in a screenshot.

The "after" section fixes all of it:

- Skip link, `<main>`, `<header>`, `<nav>` landmarks
- Every interactive element reachable by keyboard with a visible focus ring
- The bar chart exposed to assistive tech with a description of what it shows
- Decorative glyphs hidden from screen readers
- `prefers-reduced-motion` respected, animations disabled for anyone who asks
- Toggle buttons using `aria-pressed` rather than a visual-only active state

Only one section is in the DOM at a time, so an automated audit run against the "after" state reflects the "after" state.

## Responsive

Breakpoints at 1024, 860, 640 and 380. Checked at 320, 375, 768, 1024 and 1440. No horizontal overflow at any width. The floating metric card that overlaps the chart on desktop moves inline below 640px rather than bleeding off the edge, which is the kind of thing that survives a desktop review and fails on a phone.

## Stack

Static HTML, CSS and JavaScript. No framework, no build step, no dependencies beyond two Google Fonts. Around 300 lines total. Design tokens are CSS custom properties.

```
index.html    markup, styles and the toggle, single file by design
```

Open `index.html`. That is the whole setup.

---

Built by [Umanga Shrestha](https://umangashrestha.com.np) — design engineer, Kathmandu.
