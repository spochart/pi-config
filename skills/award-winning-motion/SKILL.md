---
name: "award-winning-motion"
description: "Brand-distinct award-winning web motion doctrine: brand-derived taste (refero = input only) + GSAP and Motion (motion.dev) paired as the motion pillar."
---

# Award-Winning Motion — Brand-Distinct Design & Motion Doctrine

_Craft + doctrine reference. Applies to web/UI/marketing builds with any visual or motion component. Not a process document._

## Why this exists
Teams were drifting toward a single "safe" look — over-leaning on one taste source (Refero) as if it were the design authority, and quietly cloning the first polished build (a house style) across unrelated brands. The result was competent but generic: brochure pages with fade-ups instead of bespoke, memorable, award-tier work. This doctrine corrects that.

## The three principles (non-negotiable)

1. **Refero is ONE research input for taste — not the design authority.** Use it (and any reference source) to study several strong directions, then **synthesize a NEW brand-specific direction**. Never copy one reference. Never average references into a safe middle. Refero must not homogenize every build toward the same centroid. It informs taste; it does not decide the design.

2. **Brand-distinct or it doesn't ship.** Every build's visual AND motion language must trace to **its own brand identity** — the product, audience, story, and feeling of *that* brand. No cross-project cloning. The first polished build in the fleet is NOT a template for the next. If two different brands' sites feel interchangeable, the work has failed.

3. **Award-winning motion is a first-class pillar — not a finishing pass.** Motion/animation is one of the biggest levers that separates a site from the generic flock. Treat it as a core creative pillar from the direction phase, scaled in ambition to the project and brand. Ambitious by default; always reduced-motion-safe and performant.

## Precedence (no contradictions — read this)
**This doctrine is the GOVERNING design pillar.** Brand identity + creative motion (the paired GSAP + Motion toolset) lead every design decision. **Refero is a SECONDARY research input** — a reference library for taste and concrete UI/layout patterns, used *in service of* the brand-led, motion-first direction. Refero informs; it never decides, never takes precedence, and never homogenizes the work toward a house style. If any guidance (including the refero-design skill) implies refero is the primary design authority, THIS doctrine wins: brand + motion is the main pillar, refero is support.

## The paired motion engines: GSAP + Motion (motion.dev)

The fleet's motion pillar is **two engines, hand in hand** — not one, not interchangeable:

- **GSAP** (`gsap-web-animation` skill) owns **choreography**: timelines, scroll-driven storytelling (ScrollTrigger scrub/pin/snap, ScrollSmoother), SVG (DrawSVG/MorphSVG/MotionPath), cinematic text (SplitText), Flip view transitions, canvas/WebGL bridges.
- **Motion** (motion.dev, `motion-web-animation` skill) owns **component-state motion**: declarative React/Vue animation tied to render state, gestures (hover/tap/drag/in-view), springs, layout + shared-element transitions (`layoutId`), enter/exit lifecycles (`AnimatePresence`).
- **Default split:** driven by a *timeline or scroll position* → GSAP. Driven by *component state or a gesture* → Motion.
- **🚨 HARD RULE: two engines never drive the same transform on the same element.** Partition by element ownership; hand off, don't fight. Both engines write `style.transform`/`opacity` — double-driving is the classic jank source. If one element genuinely needs both, split properties explicitly and document it; prefer a wrapper element instead.
- Both engines are ambitious-by-default AND reduced-motion-safe: GSAP via `gsap.matchMedia()`, Motion via `MotionConfig reducedMotion="user"` / `useReducedMotion()`.

## Lane discipline (read first)
- This is **doctrine + craft catalog ONLY.** It says nothing about how a team coordinates, dispatches, commits, reviews, or deploys. It does **not** override AGENTS.md, CEO-PROCESS, dispatch rules, tree-safety, GitHub hygiene, or any workspace directive. Follow your workspace process exactly.
- **Complements, does not replace:** defer to the **refero-design** skill for research methodology and visual references (used as *input*, per Principle 1), to **gsap-web-animation** for GSAP implementation craft, and to **motion-web-animation** for Motion (motion.dev) implementation craft. Defer to project/framework skills (Next.js, React, Payload, Tailwind, build/test) for their domains.
- If a task has no design/motion component, this skill does not apply — ignore it.

## Method: how to hit brand-distinct + award-winning

1. **Start from the brand, not a reference.** Write a one-paragraph brief: what this brand *is*, who it's for, the feeling, the one idea users must remember, the objection to overcome. Motion and visual choices must serve *that*.
2. **Research widely, synthesize narrowly.** Pull several strong references (Refero + real award sites: Awwwards, FWA, Godly, Httpster). Extract distinct traits. Choose ONE dominant direction; borrow only narrow details from others. Produce a reference lock + decision ledger (see refero-design skill). Reject anything that collapses toward a safe average or another project's look.
3. **Design the motion pillar up front.** Before build, map a **section-by-section motion plan**: for each section, name the specific tool/technique doing the work, **which engine owns it (GSAP or Motion)**, and the signature move. Motion is planned, not sprinkled on at the end.
4. **Prototype the signature moves early.** Build 2–3 hero interactions as a live, clickable prototype and judge the caliber before committing to a full build. If the prototype feels generic, iterate before scaling.
5. **At least one memorable move per major section.** A site people remember has signature moments — a kinetic hero, a photo that morphs across the viewport, a scrubbed reveal, a reactive cursor. Aim for "how did they do that," not "nice fade."
6. **Guardrails always on** (see bottom): reduced-motion, performance, cleanup, keyboard/scroll usability, license banners.

---

## The Motion Toolset — full catalog (be ambitious; reach past the obvious)

Motion craft is much bigger than fade-ups. Below is the arsenal. Pull **exact current API via Context7 / gsap.com/docs / motion.dev docs** — do not guess plugin or prop signatures. As of the Webflow acquisition, **all GSAP plugins are free**, including every former Club/bonus plugin. Register plugins once before use.

### GSAP core
- **gsap.to / from / fromTo** — single tweens (transforms + opacity; GPU-friendly).
- **gsap.timeline()** — sequence/choreograph with position params (`"<"`, `"+=0.2"`, labels). The backbone of complex motion.
- **stagger** — cascade across many elements (lists, grids, letters).
- **gsap.matchMedia()** — responsive + reduced-motion-aware animation in one place.
- **gsap.context() / @gsap/react useGSAP()** — scoping + auto-cleanup (essential in React/Next).

### Scroll (the workhorses)
- **ScrollTrigger** — tie animation to scroll: `scrub` (progress follows scroll), `pin` (hold a section), `snap`, start/end, callbacks, `batch()` for performant reveal-on-enter. The core of scroll storytelling.
- **ScrollSmoother** — buttery momentum/inertia scrolling + built-in parallax via `data-speed`/`data-lag`. Use sparingly; test keyboard, anchors, reduced-motion.
- **ScrollToPlugin** — animated scroll-to (anchors, "back to top", section jumps).
- **Observer** — normalized wheel/touch/pointer input for scroll-jacked full-screen panel swaps, swipe gestures, custom direction logic (without binding to scroll position).

### Layout & image motion
- **Flip** — THE plugin for "photos/elements flowing in and out." Record a state, change the DOM (position, size, grid, parent), and Flip animates the transition seamlessly. Thumbnail→full-bleed hero, grid reshuffles, shared-element transitions, expanding cards.
- **clip-path / mask tweens** (core GSAP on CSS) — image wipe reveals, directional unmasks, shape-cut entrances/exits.

### Typography
- **SplitText** — split headlines into chars/words/lines for kinetic type: per-letter stagger, vertical letter-stacks, line mask-reveals, scramble-in. The signature "wow" for hero copy.
- **ScrambleTextPlugin** — text scrambles/decodes into place (hacker/decode effect) — great on hover or reveal.
- **TextPlugin** — typewriter / live text replacement.

### SVG & path
- **DrawSVGPlugin** — animate stroke drawing (signatures, underlines, progress rings, line-art reveals) — pairs perfectly with neon/glow accents.
- **MorphSVGPlugin** — morph one shape into another (logo morphs, icon transitions, organic blobs).
- **MotionPathPlugin** — move elements along an SVG/coordinate path with auto-rotate (orbiting elements, guided flourishes). **MotionPathHelper** to author paths.

### Physics, drag & easing
- **Draggable** — drag/spin/throw: sliders, carousels, reorderable cards, rotary knobs, interactive galleries.
- **InertiaPlugin** — momentum/throw physics for Draggable and flick interactions.
- **Physics2DPlugin** — velocity/gravity/friction motion (confetti, particles, playful bursts on click).
- **PhysicsPropsPlugin** — physics on individual properties.
- **CustomEase** — draw any easing curve (bespoke feel beyond the presets). **CustomBounce** / **CustomWiggle** — expressive bounce/wiggle eases. **EasePack** (Rough, SlowMo, ExpoScaleEase).

### Rendering bridges & dev
- **PixiPlugin** — animate PixiJS (WebGL) objects: shader-driven image distortion, displacement transitions, particle fields.
- **EaselPlugin** — animate EaselJS/canvas.
- **GSDevTools** — visual timeline scrubber for building/debugging (dev only; remove before commit).
- **CSSRulePlugin** — animate stylesheet rules / pseudo-elements.

### Motion (motion.dev) — the component-state engine
- **`motion.*` components** — declarative `initial`/`animate`/`exit` tied to render state; variants with `staggerChildren` for parent→child orchestration.
- **Gestures** — `whileHover` / `whileTap` / `whileFocus` / `whileDrag` / `whileInView` — interaction states without event plumbing.
- **`layout` + `layoutId`** — FLIP-powered layout animation and shared-element "magic move" between components (tab underlines, gallery→detail, reflowing grids).
- **`AnimatePresence`** — exit animations for unmounting components (modals, list items, route transitions).
- **Springs + motion values** — `useSpring`, `useMotionValue`, `useTransform`, `useScroll` — physics-feel interactive values without re-renders (cursor followers, parallax, progress-linked styles).
- **`LazyMotion` / `motion/mini`** — bundle discipline for size-critical routes (~2.5kb vanilla animate).
- Full craft + the GSAP hand-off playbook: **`motion-web-animation` skill**.

### The WebGL/3D render layer — see the `webgl-3d-motion` skill
For WebGL/WebGPU scenes, TSL shaders, GPU particles, shader media effects, and real physics (Rapier), use the dedicated **`webgl-3d-motion`** craft skill: Three.js / React Three Fiber + drei, TSL/WebGPU, Rapier physics, three.quarks/GPU particles, postprocessing, poster-first performance, capability tiering, fallbacks.
- **🚨 ONE-CONDUCTOR RULE (extends the engine-separation hard rule):** GSAP/Motion drive SCALAR values (scroll progress, cursor, springs) → the WebGL layer consumes them as uniforms/camera/emitter inputs. One requestAnimationFrame loop per page. DOM transforms belong to GSAP/Motion; canvas internals belong to the WebGL layer; the bridge is scalars only.
- Signature combos: camera-path scroll scenes, shader reveals, distortion/fluid hover, x-ray hover, particle explosion → parallax gallery, reactive field backgrounds, procedural TSL.

### Page-transition ownership (pick ONE owner per app — never mixed)
Section/page transitions have exactly one owner per app: **Barba.js + GSAP** (framework-agnostic, incl. Astro) OR the native **View Transitions API** OR **Motion `AnimatePresence`/`layoutId`** OR **GSAP Flip** (vanilla shared-element). Mixing transition owners produces double-fired lifecycles and broken continuity — same spirit as the engine-separation rule.

### Companion tools that pair well (reach for these when the brand calls for more)
- **Lenis** — popular smooth-scroll lib; common ScrollTrigger companion (alternative to ScrollSmoother).
- **Three.js / React Three Fiber** — 3D scenes, WebGL heroes, product/space flythroughs; drive with GSAP timelines (full craft: `webgl-3d-motion` skill).
- **Barba.js** — page-to-page transition lifecycle for non-React stacks; pairs with GSAP wipes/masks.
- **View Transitions API** — native, zero-dependency page/element transitions; progressive enhancement.
- **Threepipe** — batteries-included three.js pipeline for interactive product/device showcases.
- **OGL / curtains.js / custom GLSL shaders** — lightweight WebGL for image displacement/distortion hover + transition effects.
- **Lottie (lottie-web / dotLottie)** — After Effects vector animations; scrub/segment with GSAP.
- **Rive** — interactive, state-machine vector animation (great for reactive UI/mascots).
- **Matter.js** — 2D rigid-body physics playground interactions.
- **Splitting.js** — alternative text/grid splitting for CSS-var-driven effects.
- **Canvas image-sequence scrubbing** — Apple-style frame-by-frame scroll (pre-rendered frames drawn to canvas, scrubbed by ScrollTrigger).
- **Custom cursor systems** — reactive/trailing/magnetic cursors, cursor image-trails, hover-distortion (often GSAP quickTo + WebGL).

---

## Signature-move idea bank (buttons, scroll, cursor, hero — steal the *idea*, make it the brand's)

**Buttons & micro-interactions** — small details that scream craft:
- Magnetic buttons (button eases toward the cursor within proximity; label offsets on a parallax).
- Hover fill-morph (background wipes via clip-path, label swaps with a masked slide, border draws in via DrawSVG).
- Click "pop" / ripple / squash-stretch (scale + CustomBounce, or a Motion spring), or a Physics2D confetti burst on primary CTA.
- Motion spring-driven toggles/cards/tabs with `layoutId` shared-element indicators.
- Text-scramble label on hover (ScrambleText), or letter-by-letter reorder.
- Animated icon on hover (MorphSVG arrow → line, play→pause).

**Scroll**:
- Kinetic oversized type reveals (SplitText line-mask + char stagger).
- Photo "flow in/out" and shared-element morphs (Flip), image wipe reveals (clip-path).
- Elastic/lag grid scroll (ScrollSmoother `data-lag` per column — grid items trail at different speeds).
- Infinite parallax loop galleries (seamless wrap + Lenis/ScrollSmoother momentum).
- 3D image rotations / stacked-card motion on scroll (perspective + rotateX/Y scrub — pure CSS transforms, no WebGL needed).
- Scroll-driven SVG storytelling (DrawSVG map/path routes, clip-path text reveals scrubbed by ScrollTrigger).
- Draggable product grids (Draggable + InertiaPlugin — throwable 2D gallery planes).
- Gravity/physics cursor trails (quickTo chains or Physics2D bursts following the pointer).
- Pinned + scrubbed narrative beats; horizontal scroll sections (pin + x translate); scroll-snap panels (Observer).
- True multi-layer parallax depth (ScrollSmoother data-speed or ScrollTrigger).
- Marquee strips (infinite loop), speed-reactive to scroll velocity.
- Scrubbed canvas image-sequence or scrubbed video hero.
- Numbers/stats counting up on enter; progress rings drawing (DrawSVG).

**Cursor & page**:
- Reactive/trailing/magnetic custom cursor; cursor image-trail on galleries; hover distortion on media (WebGL displacement).
- Cinematic intro loader (counter/percentage, mask-reveal into hero).
- Page/route transitions (masked wipes, shared-element continuity via Flip in vanilla or Motion `AnimatePresence`/`layoutId` in React — pick ONE owner per app).

**Rule:** never ship a generic version of these. Anchor each to the brand's story and visual language so it reads as bespoke, not a template effect.

---

## Guardrails (always on)
- **Reduced motion:** honor `prefers-reduced-motion` — GSAP via `gsap.matchMedia()`, Motion via `MotionConfig reducedMotion="user"` + `useReducedMotion()`. Full motion for `no-preference`, minimal/instant end-states for `reduce`. No parallax/auto-motion/scroll-jack for reduce.
- **Performance:** animate transforms/opacity; avoid layout-thrashing props (width/height/top/left/margin — use xPercent/scale/Flip, or Motion's `layout` prop which FLIPs them into transforms). Batch reveals with `ScrollTrigger.batch()`; limit simultaneous heavy tweens; lazy-load heavy plugins/WebGL; use `LazyMotion` on size-critical routes.
- **Engine separation:** two engines never drive the same transform on the same element — partition ownership, document any property split.
- **Accessibility:** never trap focus or block scroll in a pin a keyboard user can't escape; ensure content is present/usable without JS (no FOUC, nothing hidden-forever); motion must not make essential content unreadable; return focus on `AnimatePresence` unmounts.
- **Cleanup:** revert on unmount (`useGSAP({scope})` / `gsap.context().revert()`); kill ScrollTriggers when removing their DOM; call `ScrollTrigger.refresh()` after layout/content changes/route transitions.
- **Dev hygiene:** no leftover `markers:true` or GSDevTools in committed code. Keep the GSAP license banner intact.
- **Get the API right:** pull exact, version-specific API via Context7 (GSAP docs + `/websites/motion_dev`). Do not hallucinate option or prop names.

## Quality gate (before shipping)
- [ ] Does the visual + motion language trace to THIS brand (not a reference copy, not another project's look, not a safe average)?
- [ ] Is there a section-by-section motion plan naming specific tools AND which engine (GSAP or Motion) owns each?
- [ ] At least one memorable signature move per major section?
- [ ] Did we reach past fade-ups into the real toolset (Flip / ScrollTrigger scrub+pin / SplitText / Observer / SVG / WebGL / Motion layoutId + springs where fitting)?
- [ ] No element double-driven by both engines?
- [ ] Type scale bold and confident (not timid)?
- [ ] Reduced-motion, performance, accessibility, cleanup, license — all satisfied?
- [ ] Would this hold up as an Awwwards/FWA submission for this brand — or does it feel like a template?

If any answer is no, refine before delivering.

> **Tooling note (2026-11-09):** Motion+ is licensed for the fleet (owner michael@thatsyourwhat.com). Premium Motion UI components, the examples vault, MotionScore audits and the transition editor are available through `motion-web-animation` → "Motion+ — LICENSED". Doctrine unchanged: brand-derived motion first; a premium component ships only restyled to the project's tokens, and every motion-bearing contract carries a MotionScore grade (A or better) as acceptance evidence.
