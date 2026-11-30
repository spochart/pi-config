---
name: "motion-web-animation"
description: "Motion (motion.dev) craft: React/vanilla springs, gestures, layout transitions, AnimatePresence, scroll; pairs with GSAP, engines never share a transform. Motion+ LICENSED (motion-plus private registry, AI Kit/MCP, MotionScore audits) — see 'Motion+ — LICENSED' section."
---

# Motion (motion.dev) Web Animation

Craft reference for **Motion** — the animation library at motion.dev (formerly Framer Motion) — for React, vanilla JS, and Vue. This skill is the **paired second engine** alongside GSAP (`gsap-web-animation`). Design direction and ambition level come from the `award-winning-motion` doctrine and the project's own brand; this skill is implementation craft only.

## When Motion vs GSAP (the division of labor)

**Motion owns:**
- React/Vue **component-state animation** — declarative `animate`/`initial`/`exit` props tied to render state
- **Gestures** — `whileHover`, `whileTap`, `whileFocus`, `whileDrag`, `whileInView`
- **Layout + shared-element transitions** — `layout`, `layoutId` magic-move between components, `LayoutGroup`
- **Enter/exit lifecycles** — `AnimatePresence` (modals, lists, route transitions)
- **Spring physics on UI state** — `useSpring`, spring transitions (`stiffness`/`damping`/`visualDuration`/`bounce`)
- Micro-interactions living inside component trees (buttons, cards, toggles, tabs, accordions)

**GSAP owns:**
- **Timelines** and multi-step choreography (`gsap.timeline()` sequencing)
- **Scroll-driven storytelling** — ScrollTrigger scrub/pin/snap, ScrollSmoother
- **SVG** — DrawSVG, MorphSVG, MotionPath
- **Text choreography at scale** — SplitText kinetic type (Motion has `splitText` for simple staggers; GSAP for cinematic)
- Canvas/WebGL/Pixi hooks, Flip-plugin view transitions, anything frame-budget-critical at scale

**Grey zones — default rule:** if it's driven by *component state*, Motion. If it's driven by a *timeline or scroll position*, GSAP. In-view reveals can be either — pick per project and stay consistent within a codebase.

## 🚨 THE HARD RULE: one engine per transform, per element

Two engines must NEVER animate the same property on the same element. Both write to `style.transform`/`opacity`; double-driving = jank, fights, corrupted state.

- Partition by **element ownership**: an element is a "Motion element" or a "GSAP element" for transforms — never both.
- Hand-offs are fine: GSAP scroll-pins a section while Motion animates buttons *inside* it — different elements, no conflict.
- If both must touch one element, split axes/properties explicitly and document it (e.g. GSAP drives `y` via scroll, Motion drives `scale` on hover) — and prefer restructuring the DOM (wrapper element) over sharing.
- In React, never wrap a GSAP-tweened node in a `motion.*` component that animates the same properties.

## Install + entry points

```bash
npm install motion
```

- React: `import { motion, AnimatePresence } from "motion/react"`
- Vanilla: `import { animate, scroll, stagger, spring } from "motion"`
- Bundle-critical vanilla: `import { animate } from "motion/mini"` (WAAPI-based, ~2.5kb)
- Vue: `motion-v` package

## React essentials

```jsx
// Declarative state animation
<motion.div initial={{ opacity: 0, y: 12 }} animate={{ opacity: 1, y: 0 }} />

// Gestures
<motion.button whileHover={{ scale: 1.05 }} whileTap={{ scale: 0.97 }} />

// Drag
<motion.div drag dragConstraints={ref} whileDrag={{ scale: 1.1 }} />

// Exit animations — component must be inside AnimatePresence
<AnimatePresence>
  {isOpen && <motion.div key="panel" exit={{ opacity: 0, y: 8 }} />}
</AnimatePresence>

// Shared-element magic-move (active tab underline, gallery→detail)
{isSelected && <motion.div layoutId="underline" />}

// Layout animation — element animates to its new layout automatically
<motion.li layout />
```

**Variants** orchestrate parent→children with `staggerChildren`/`delayChildren`; prefer variants over manual delays for list/menu choreography.

**Springs:** `transition={{ type: "spring", stiffness: 400, damping: 30 }}` — or perceptual `visualDuration` + `bounce` for design-friendly tuning. Springs > duration curves for anything interactive (gestures, drag release, toggles).

**Motion values:** `useMotionValue` + `useTransform` + `useSpring` compose reactive value chains without re-renders (cursor followers, parallax, progress-linked styles).

**Scroll:** `useScroll` → `scrollYProgress` + `useTransform` for scroll-linked component styles; vanilla `scroll(animate(...))` for simple scrubs. Anything needing pin/snap/scrub-timeline complexity → that's GSAP ScrollTrigger territory.

## Bundle discipline

- Full `motion` React entry is featureful but heavier; for size-critical routes use `LazyMotion` + `m` components with `domAnimation` (or `domMax` for layout/drag) — loads features async.
- Vanilla `motion/mini` `animate` is ~2.5kb (WAAPI); the full `animate` adds independent transforms/sequencing.

## Accessibility (non-negotiable, same bar as GSAP skill)

- App-level: `<MotionConfig reducedMotion="user">` — auto-disables transform/layout animations for reduced-motion users while preserving opacity/color.
- Per-component: `useReducedMotion()` → swap translations for opacity, kill parallax, keep focus/hover feedback subtle.
- Every drag/gesture interaction needs a keyboard-reachable equivalent (this skill defers to `web-accessibility` for the full checklist).
- Exit animations must not trap focus; return focus on `AnimatePresence` unmounts (dialogs).

## Performance craft

- Animate `transform` + `opacity` first; Motion hardware-accelerates these (WAAPI/compositor) — avoid layout-triggering properties (`width`, `top`, `margin`) except via `layout` prop, which FLIPs them into transforms.
- `layout` animations: add `layoutScroll` on scroll containers; use `LayoutGroup` when siblings need coordinated layout animation.
- Don't spring low-stiffness on long lists — stagger + shorter springs; virtualize before animating hundreds of nodes.
- Measure with DevTools Performance panel before/after, same as GSAP work.

## Playbook: adding Motion to a GSAP project (or vice versa)

1. Declare engine ownership zones in the component/README before writing code (e.g. "hero + scroll story = GSAP; nav, cards, modals = Motion").
2. Grep for double-driving before shipping: any element matched by both a GSAP tween/ScrollTrigger selector AND rendered as `motion.*` with animated transforms = violation.
3. Route transitions: pick ONE owner (usually Motion `AnimatePresence` in React apps; GSAP Flip in vanilla) — never both.
4. Shared easing language: match the brand's motion voice across engines (springs in Motion ≈ custom eases in GSAP; tune until they feel like one system).

## Deference

- **Design direction, ambition bar, brand-distinct doctrine** → `award-winning-motion` skill.
- **GSAP implementation craft** → `gsap-web-animation` skill.
- **Accessibility depth** → `web-accessibility` skill.
- **Current API details** → pull live docs via Context7 (`/websites/motion_dev`) rather than trusting memory; Motion's API moves fast.
- Framework/project skills own their domains; this skill never overrides project process or lane rules.

## Motion+ — LICENSED (since 2026-11-09)

We hold a **Motion+ Solo licence** (owner: michael@thatsyourwhat.com). It unlocks the private `motion-plus` package (Motion UI: Carousel, Gallery, Ticker, Cursor, AnimateNumber, ScrambleText, Typewriter, Curtains, AnimateActivity/AnimateSuspense early access), the **450+ examples vault with source**, **MotionScore performance audits**, CSS spring generation, and the **transition editor**. Treat it as part of this skill's toolkit — but the doctrine in `award-winning-motion` and the brand/register rules in `impeccable` still govern: a Motion UI component ships only after it is restyled to the project's tokens, never as a demo look.

### Installing `motion-plus` in a project (official form)
```
# .npmrc (project root — safe to commit; references an env var, not the token)
@motionplus:registry=https://api.motion.dev/npm/
//api.motion.dev/npm/:_authToken=${MOTION_TOKEN}
```
```json
"dependencies": { "motion-plus": "npm:@motionplus/core@^4.3.0" }
```
Imports work as documented: `import { Ticker } from "motion-plus/react"`, `import { curtains } from "motion-plus/curtains"`. Latest on the private registry was **4.3.0** on 2026-11-09 (the docs' `^2.12.0` example is stale — check `npm view @motionplus/core version`).

**Rules**
- The token is a secret. It never goes in `package.json`, lockfiles, URLs, chat, Linear or commits. If it is ever committed → regenerate it at motion.dev (account → tokens) and tell MC.
- Only add the `.npmrc` lines to a repo that actually depends on `motion-plus`; once present, every `npm` command in that repo fails with "Failed to replace env in config" unless `MOTION_TOKEN` is set — so every environment that runs `npm` there must have it (see below).
- Do not copy vault/example source into shared repos or skills; adapt it inside the project that uses it (licence is per developer seat).

### Where `MOTION_TOKEN` already exists (MC maintains)
| Environment | Form |
|---|---|
| G's PC (GMan) | User env var `MOTION_TOKEN` + resolved token in `~/.npmrc` |
| Lane host (runner / Codex, i-0bd152e2c7ec34f7d) | `/home/lane/.agent-linear.env` (sourced by run-poll.sh) + `/home/lane/.npmrc`; persisted in SSM `/lane/secrets/runner-env` (v2) and `/lane/secrets/motion-plus-token` (SecureString) |
| AWS Amplify — maj-management app d3k9lq3c2jiv3g | app env var `MOTION_TOKEN` (build-time) |
| GitHub Actions — ThatsYourWhat org | org secret `MOTION_TOKEN` (all repos): `env: MOTION_TOKEN: ${{ secrets.MOTION_TOKEN }}` on the install step |
| Source of truth | `C:\Users\gmano\.openclaw\tokens\Motion.txt` (line `token: …`) |
New build environments (Vercel, Netlify, another Amplify app, a new runner host) need the variable added before the first install.

### Motion AI Kit (free, MIT) + Motion+ MCP
`npx motion-ai` installs the `/motion` skill (best practices, docs/examples/Motion UI search, CSS spring generation, MotionScore audit, transition preview) and configures Motion's **hosted** MCP servers — no API key:
- `motion` → `https://mcp.motion.dev` (docs + example metadata search, free)
- `motion-plus` → `https://mcp.motion.dev/plus` (vault source, Motion UI source, MotionScore audits, transition editor) — **unlock by signing in to the motion-plus server from the agent's MCP menu** with michael@thatsyourwhat.com (a human step; the agent hands you a link, nothing is pasted into chat).
Installed 2026-11-09: G's PC (Codex global `~/.agents/skills/motion` + `~/.codex/config.toml`; copy in `~/.motion-ai-kit/skills/motion`), fleet copy in `shared-skills/motion-ai-kit/`, lane host Codex (`/home/lane/.agents/skills/motion` + config.toml). Re-run `npx motion-ai@latest` (`--plus`) to upgrade.

### How the lane uses it
- **Contracts:** when a front-end contract calls for motion, name the pattern or component ("Ticker from motion-plus, restyled to DESIGN.md tokens; reduced-motion = static list") instead of "add a tasteful animation".
- **Acceptance:** run the MotionScore audit (`/motion audit <path>` or runtime audit of the preview URL) — target **A or better**; attach the grade to the Linear issue as evidence. D/F tiers block.
- **Pattern layer (planned):** `shared-skills/motion-patterns/` — the 10–15 motions we actually ship (hero reveal, nav collapse, card hover, scroll-linked gallery, count-up, page curtain, form feedback), each a tested snippet with brand tokens parameterised, reduced-motion fallback, "use when / never when", and the Motion+ example it was adapted from (by id, not copied).
