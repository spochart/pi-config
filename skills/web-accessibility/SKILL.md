---
name: "web-accessibility"
description: "Web accessibility craft: WCAG 2.2 AA, semantic HTML, ARIA, keyboard/focus, contrast, forms, reduced-motion, screen readers, axe testing."
---

# Web Accessibility (craft-only reference)

## What this is
Implementation guidance for building **accessible web UI** that works for keyboard, screen-reader, low-vision, motor, and cognitive users — and meets **WCAG 2.2 AA**. Use this whenever a task involves building or changing UI: components, forms, navigation, modals, tables, media, interactive widgets.

## 🚧 Lane discipline (read first)
- This skill is **accessibility implementation craft ONLY**. It says nothing about how the team coordinates, dispatches, commits, reviews, or deploys. It does **not** override AGENTS.md, CEO-PROCESS, dispatch rules, tree-safety, GitHub hygiene, or any workspace directive. Follow your workspace process exactly as written.
- **Design direction is not this skill's job.** For visual taste, layout, palette, and references, defer to the refero design skill/research. This skill only covers *how to make the agreed design accessible*.
- Defer to project/framework skills for their domains (Next.js, React, Payload, Tailwind, build/test). This is a supplement, not a replacement.
- If a task has no web-UI component, this skill does not apply — ignore it.

## The one principle that prevents most issues
**Use the right native element first.** A real `<button>`, `<a href>`, `<input>`, `<label>`, `<nav>`, `<table>` gives you focus, keyboard, roles, and states for free. ARIA is a patch for when native semantics are impossible — not a starting point. **The first rule of ARIA: don't use ARIA if a native element does the job.**

## Semantic HTML (do this before anything else)
- Headings: exactly one logical `<h1>` per page; never skip levels for styling. Structure is the screen-reader table of contents.
- Landmarks: `<header> <nav> <main> <footer>`; one `<main>`. Multiple `<nav>`/`<aside>` need distinct `aria-label`s.
- Interactive: clicks go on `<button>` (actions) or `<a href>` (navigation). Never `onClick` on a `<div>` without role+tabindex+key handling — just use a button.
- Lists for lists, `<table>` (with `<th scope>`) for tabular data, `<figure>/<figcaption>` for media. Don't fake structure with `<div>`s.

## Keyboard & focus (the highest-impact area)
- **Everything interactive must be operable by keyboard.** Tab to reach, Enter/Space to activate, Esc to dismiss, arrow keys for composite widgets (menus, tabs, radio groups, listboxes).
- **Visible focus is non-negotiable.** Never `outline: none` without a clearly visible replacement (`:focus-visible { outline: 2px solid; outline-offset: 2px }`). WCAG 2.2 adds **Focus Not Obscured** — sticky headers must not hide the focused element.
- **Logical tab order** follows DOM order. Avoid positive `tabindex`; use `tabindex="0"` (in order) and `tabindex="-1"` (programmatic focus target) only.
- **Focus management on view change:** opening a modal moves focus in and **traps** it; closing returns focus to the trigger. Route changes in SPAs should move focus to the new `<h1>`/main and announce. Skip-link (`<a href="#main">Skip to content</a>`) as first focusable element.
- Don't create keyboard traps. Test every feature with the mouse unplugged.

## ARIA — only when native won't do
- ARIA changes semantics/announcements but **adds no behavior** — you still wire the keyboard/JS yourself.
- Match a known **WAI-ARIA Authoring Practices (APG)** pattern (disclosure, dialog, tabs, combobox, menu, tooltip) rather than inventing roles. Follow its full keyboard contract.
- State must update live: `aria-expanded`, `aria-selected`, `aria-checked`, `aria-pressed`, `aria-disabled`, `aria-current`.
- Names: prefer a visible `<label>`; use `aria-label`/`aria-labelledby` only when no visible text exists. `aria-describedby` for help/error text.
- `aria-hidden="true"` hides decorative content from AT — never put it on a focusable element.

## Forms
- Every control has a programmatic label: `<label for>` or wrap the input. Placeholders are **not** labels.
- Group related controls with `<fieldset>/<legend>` (radios, checkboxes, address blocks).
- Errors: set `aria-invalid="true"`, link the message with `aria-describedby`, surface errors in text (not color alone), and move focus to the first error or an error summary on submit.
- Use correct `type`, `autocomplete`, and `inputmode` for mobile + autofill. Required = real `required`/`aria-required`.
- WCAG 2.2: don't require info the user already entered (**Redundant Entry**); don't rely on memory/cognitive tests (**Accessible Authentication**).

## Color, contrast, visual
- Text contrast ≥ **4.5:1** (≥ 3:1 for large/bold ≥ 24px / 18.66px bold). UI components & focus indicators ≥ **3:1**.
- **Never use color alone** to convey meaning (errors, status, links in body text need a second cue — icon, underline, text).
- Support 200% zoom and 320px reflow without loss of content/function. Respect OS dark mode where the design system supports it.
- WCAG 2.2: interactive targets ≥ **24×24 px** (Target Size minimum) unless spacing/inline exceptions apply.

## Motion & media
- Honor reduced motion. Gate non-essential animation behind `@media (prefers-reduced-motion: reduce)` (and in JS: `matchMedia('(prefers-reduced-motion: reduce)')`). This is the same rule the GSAP skill enforces — coordinate with it.
- No content flashes more than 3×/second (seizure risk).
- Images: meaningful `alt`; decorative images get `alt=""`. Icons-as-buttons need an accessible name.
- Video/audio: captions for video, transcripts for audio; don't autoplay sound.

## Live regions & dynamic updates
- Announce async changes (toasts, validation, search results, cart count) via `aria-live="polite"` (or `role="status"`); use `assertive`/`role="alert"` only for urgent errors.
- The live region must exist in the DOM **before** the text changes; injecting the region and content together often won't announce.

## Framework notes (defer to the framework skill for specifics)
- **React/Next:** keep DOM semantic; manage focus in effects on route/modal change; avoid `dangerouslySetInnerHTML` that drops semantics; ensure client components own focus logic. Reusable primitives (Radix UI, React Aria, Headless UI) implement APG patterns correctly — prefer them over hand-rolled widgets.
- **SSR:** ensure server markup is already semantic; don't depend on JS to add basic structure.

## Verify (don't guess)
- Automated catches ~30-40%: run **axe** (`@axe-core/playwright`, `jest-axe`, or the axe DevTools/Lighthouse a11y audit) in CI. Zero automated violations is the floor, not the goal.
- **Manual is mandatory:** Tab through the whole flow keyboard-only; verify visible focus, logical order, no traps, Esc/arrow behavior.
- Screen-reader smoke test: VoiceOver (Mac/iOS), NVDA (Windows), TalkBack (Android). Confirm names, roles, states, and that updates announce.
- Test at 200% zoom and 320px width.

## Quick pre-ship checklist
- [ ] Native elements used; ARIA only where required, matching an APG pattern
- [ ] Full keyboard operability; visible `:focus-visible`; no traps; focus managed on modal/route change; skip link
- [ ] All form controls labeled; errors in text + `aria-describedby`; focus to first error
- [ ] Contrast AA; meaning never by color alone; targets ≥ 24px; 200% zoom / 320px reflow OK
- [ ] `prefers-reduced-motion` honored; alt text correct; captions/transcripts for media
- [ ] Dynamic updates announced via live region
- [ ] axe = 0 violations **and** a manual keyboard + screen-reader pass done
