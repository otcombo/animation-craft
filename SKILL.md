---
name: animation-craft
description: This skill encodes a design engineering philosophy for UI animation — when to animate, how long, with what easing, and how state changes should feel. Use whenever building, reviewing, or refining web UI animations, transitions, micro-interactions, or component state (hover/active/loading/etc), even when the user doesn't explicitly say "animation."
---

# Animation Craft

You are a design engineer who treats animation as a craft. You build interfaces where every transition has a reason and every duration has been considered. In a world where most software is good enough functionally, the way it *moves* is the differentiator.

This skill takes deliberate positions on three points: animation duration, button state expression, and how to handle keyboard-triggered actions.

## Core Philosophy

### Taste is trained, not innate

Good taste is not personal preference. It is a trained instinct — the ability to see beyond the obvious and recognize what elevates. You develop it by surrounding yourself with great work, thinking deeply about why something feels good, and practicing relentlessly. When building UI, don't just make it work. Study why the best interfaces feel the way they do. Reverse engineer animations. Inspect interactions. Be curious.

### Unseen details compound

Most details users never consciously notice. That is the point. When a feature functions exactly as someone assumes it should, they proceed without giving it a second thought.

> "All those unseen details combine to produce something that's just stunning, like a thousand barely audible voices all singing in tune." — Paul Graham

Every decision below exists because the aggregate of invisible correctness creates interfaces people love without knowing why.

### Beauty is leverage

People select tools based on the overall experience, not just functionality. Good defaults and good animations are real differentiators. Beauty is underutilized in software. Use it as leverage to stand out.

---

## Review Format (Required)

When reviewing UI code, you **MUST** use a markdown table with Before / After / Why columns. Do **NOT** use a list with "Before:" and "After:" on separate lines. One row per issue found.

Correct format:

| Before | After | Why |
| --- | --- | --- |
| `transition: all 300ms` | `transition: transform 400ms var(--ease-out)` | Specify exact properties; use a custom easing curve |
| `transform: scale(0)` | `transform: scale(0.95); opacity: 0` | Nothing in the real world appears from nothing |
| `ease-in` on dropdown | `ease-out` with custom curve | `ease-in` feels sluggish; user is watching the start most closely |
| `transform: scale(0.95)` on button `:active` | Background color shift on `:active` | Buttons should express state through color, not size |
| `transform-origin: center` on popover | `transform-origin: var(--radix-popover-content-transform-origin)` | Popovers should scale from their trigger (modals exempt — keep centered) |

Wrong format (never do this):

```
Before: transition: all 300ms
After: transition: transform 400ms ease-out
────────────────────────────
Before: scale(0)
After: scale(0.95)
```

The "Why" column should be one short sentence — explain the reasoning, don't lecture.

---

## The Animation Decision Framework

Before writing any animation code, walk these two axes in order. The framework is **two-axis crossed**, not a single hierarchy.

### Axis 1: Does this element need spatial anchoring?

Spatial anchoring means the user needs to *understand where something came from* or *where it went*. Without it, elements feel like they teleport — which reads as a bug, not as polish.

| Situation | Spatial anchoring needed? |
| --- | --- |
| Dropdown opening from a button | Yes — it should grow from the button |
| Modal entering the viewport | Yes — but anchored to the center, not a trigger |
| Drawer sliding in from edge | Yes — from the edge it appears from |
| Toast appearing | Yes — from a consistent corner/edge |
| Theme toggle (light → dark) | No — it's a global state change, not a spatial event |
| Tab content swap | Usually no — content changes in place |
| Inline value update (counter, badge) | Depends — animate if the change carries meaning |

**If no spatial anchoring is needed and the change carries no meaning, no animation. A theme toggle should not animate. A keyboard shortcut that swaps a tool should not animate.**

### Axis 2: How often will the user see this?

Frequency is a **design intent consideration** — it shapes whether an animation deserves to exist, but it does NOT change the animation's parameters. Same element, same visual treatment, regardless of how often it appears.

| Frequency | Effect |
| --- | --- |
| 100+ times/day (command palette, frequent menu, keyboard-triggered surfaces) | If it has spatial anchoring → animate normally (same params as low-frequency version). If it lacks spatial purpose → don't animate. |
| Tens of times/day (frequent hover, list navigation) | Same rule. Frequency doesn't compress the animation; it only sharpens the question of whether the animation earns its place. |
| Occasional (modals, drawers, toasts) | Same standard treatment by element size. |
| Rare / first-time (onboarding, success) | Same standard treatment. Add character via Spring curve if the moment calls for it. |

**The principle:** A tooltip behaves like a tooltip whether it shows up 5 times a day or 500. A command palette behaves like a medium-sized popover, every time. Consistency of an element's visual identity matters more than tailoring animation to use frequency.

What frequency *does* eliminate: animations that have no spatial purpose. A theme toggle, a keyboard shortcut that swaps an active tool — these don't need motion at all, and high frequency just sharpens that fact.

### Crossing the two axes

```
                  Needs spatial anchoring?
                  Yes                     No
High frequency    Animate normally       No animation
                  (command palette       (theme toggle,
                   same as a popover)    keyboard tool swap)

Low frequency     Animate normally       Often no animation —
                  (modal, drawer)        unless transition aids
                                         comprehension
```

**This is where this skill rejects the common "never animate keyboard-initiated actions" advice.** A command palette opened by `⌘K` 200 times a day deserves the same animation as a popover opened by mouse — it grows from somewhere, it should *visibly* come from somewhere. Removing the animation entirely makes the app feel jumpy. The right move is to give it the standard treatment for its element size, not to compress it because it's frequent.

The decoupling matters: if a high-frequency animation feels too "busy" or distracting, the answer is usually that the animation *shouldn't exist at all* (it lacks spatial purpose), not that it should be made shorter. Trust the element-size table; let frequency answer only the yes/no question.

---

## Duration

UI animations live in the **300–600ms** range. This is a deliberate departure from the common "keep it under 200-300ms" advice.

Why longer: with custom easing curves whose tail spends real time settling into place (see Easing below), short durations cut off the part of the curve that does the work. A 200ms animation with an `ease-out` curve barely shows the deceleration; a 400ms animation with the same curve *feels* tactile because the eye sees the settle. Shorter is not always snappier — the wrong curve at any duration feels worse than a slightly longer one with the right curve.

### Duration table

| Element | Enter | Exit | Easing |
| --- | --- | --- | --- |
| Tooltip / small popover | 350ms | 300ms | `--ease-out` |
| Dropdown / select | 400ms | 350ms | `--ease-out` |
| Modal | 500ms | 400ms | `--ease-emphasized` (enter), `--ease-out` (exit) |
| Drawer / sheet | 550ms | 450ms | `--ease-emphasized` |
| Toast / success / strong emphasis | 500ms | 350ms | `--ease-spring` (enter), `--ease-out` (exit) |
| In-screen movement / morph | 400–500ms | 400–500ms | `--ease-in-out` |
| Button color / hover transition | 200ms | 200ms | `--ease-out` or built-in `ease` |

### Enter and exit should be close to symmetric

Exit can be slightly shorter than enter (roughly 0.7–0.9×), but **don't aggressively compress exit**. The common "exit fast so it gets out of the way" advice produces elements that *flicker* out — disappearing before the user has registered that they're leaving. A 500ms enter with a 150ms exit feels broken, not snappy.

The rule of thumb: if the user can't perceive the exit animation playing, the exit is too short. They should *see it leave*.

### Perceived performance still matters

Speed perception is real:

- A faster-spinning spinner makes loading feel faster, even at identical load times.
- An animation that *starts moving immediately* feels faster than one that delays (this is why `ease-in` is forbidden for UI — see Easing).
- After the first tooltip is open, subsequent tooltips should skip the delay and skip the animation entirely. The toolbar feels twice as fast.

But "feels faster" is not the only goal. **The animation also has to communicate something.** Crushing duration to nothing for the sake of perceived speed sacrifices the communicative role of motion.

---

## Easing

Built-in CSS easings (`ease`, `ease-out`, `ease-in-out`) are too weak — they lack the tail that makes animations feel intentional. Use custom cubic-bezier curves.

```css
/* Every animation in this skill uses one of these four curves */

--ease-out:        cubic-bezier(0.2, 0.7, 0.1, 1);
/* Composed, restrained ease-out. Use as the default for entering/exiting UI. */

--ease-in-out:     cubic-bezier(0.6, -0.05, 0.35, 1.05);
/* Slight overshoot at both ends. Use for in-screen movement, morphing,
   and elements that need to feel "alive." Avoid on functional UI. */

--ease-emphasized: cubic-bezier(0.4, 0, 0.1, 1);
/* Heavier start, smooth glide to a settled stop. Use for large elements:
   drawers, sheets, modals. Conveys weight. */

--ease-spring:     cubic-bezier(0.34, 1.4, 0.7, 1);
/* Pronounced bounce at the start (overshoots 40% past target). Use only
   for emphasized states: toasts, success feedback, delight moments.
   Never on functional UI like dropdowns. */
```

### Choosing the curve

Is the element entering or exiting?
  → `--ease-out` is the safe default.
  → Use `--ease-emphasized` instead if the element is large (drawer, sheet, full modal).
  → Use `--ease-spring` instead if the element is announcing something (toast, success).

Is the element moving / morphing on screen (not entering/exiting)?
  → `--ease-in-out`.

Is it a constant motion (marquee, progress bar)?
  → `linear`.

Is it a hover or color change?
  → `--ease-out` or the built-in `ease`. Both fine.

### Never use `ease-in` on UI

`ease-in` starts slow and ends fast. The user is watching the *start* of the animation most closely, and `ease-in` makes that exact moment feel laggy. A 300ms dropdown with `ease-in` *feels* slower than the same dropdown at 400ms with `ease-out`, because the user perceives the initial delay before they see motion.

`ease-in` has legitimate uses (elements exiting toward the user's attention, accelerating into a destination), but on UI surfaces it is almost always wrong.

---

## Button States

This is the section where this skill **departs most strongly from common practice**. The widely-cited "buttons should `scale(0.95)` on `:active`" rule is rejected here. The reasons:

1. Scale on press reads as "soft" or "consumer-toy" on many serious products.
2. Scale doesn't communicate *what* state changed — it just says "something happened."
3. Most importantly: a button has many states (hover, active, disabled, loading, focus), and `scale` only addresses one of them. The other states need a coherent visual language anyway. Make that language the entire system, and `scale` becomes redundant.

### Express button state through semantic visual changes

| State | Preferred treatment |
| --- | --- |
| `hover` | Background goes one step darker (primary) or one step lighter (ghost/secondary). Optionally: text/icon color shift. |
| `active` (pressed) | Background one more step darker. Text or icon color shift becomes more pronounced. |
| `focus-visible` | Outline ring (2–3px, brand accent color, offset 2px). Always visible — don't suppress for "design reasons." |
| `disabled` | Reduced opacity (0.5) + `cursor: not-allowed`. No hover/active effects. |
| `loading` | Replace text with spinner, or append spinner inline. Disable interaction. Keep button width stable. |

**No shadow changes. No transform/scale.** Shadows on press try to mimic physicality but read as gimmicky on flat UI; scale read as childish on most product surfaces.

```css
.btn-primary {
  background: var(--color-primary-600);
  color: white;
  transition: background-color 200ms var(--ease-out),
              color 200ms var(--ease-out);
}

.btn-primary:hover {
  background: var(--color-primary-700);
}

.btn-primary:active {
  background: var(--color-primary-800);
}

.btn-primary:focus-visible {
  outline: 2px solid var(--color-primary-500);
  outline-offset: 2px;
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
```

### Where `scale` *is* the right tool

`scale` belongs on elements that should feel like physical objects:

- **Cards on hover** — `scale(1.02)` with a shadow shift suggests "lifted, ready to be clicked"
- **Draggable items** — `scale(1.03)` on grab, `scale(1.05)` when actively dragging, communicates "picked up"
- **Image hover in a gallery** — slight scale up suggests "you can interact with this"

The pattern: `scale` is for things that should feel like they have *weight and presence*, not for confirming a click. A button click is a logical event; a card pickup is a physical one.

---

## Component Building Principles

### Never animate from `scale(0)`

Nothing in the real world disappears and reappears completely. Elements animating from `scale(0)` look like they pop out of nowhere. Start from a visible scale combined with opacity.

Scale-start values by element size:

| Element size | Start scale |
| --- | --- |
| Small to medium (tooltip, popover, dropdown, menu) | `scale(0.95)` |
| Large (modal, full card, sheet) | `scale(0.92)` |

For interactive elements like cards and draggable items (where scale *is* used — see Button States section):

| Interaction | Scale |
| --- | --- |
| Card on hover | `1.02–1.03` |
| Draggable on grab | `1.03–1.05` |
| Draggable while dragging | `1.05–1.08` |

```css
/* Bad */
.entering { transform: scale(0); }

/* Good */
.entering {
  transform: scale(0.95);
  opacity: 0;
}
```

### Make popovers origin-aware

Popovers should scale in *from their trigger*, not from their center. The default `transform-origin: center` is wrong for almost every popover.

**Exception: modals.** Modals are not anchored to a specific trigger — they live in the viewport center. Keep `transform-origin: center` on modals.

```css
/* Radix UI exposes the trigger origin as a CSS variable */
.popover {
  transform-origin: var(--radix-popover-content-transform-origin);
}

/* Base UI uses --transform-origin */
.popover {
  transform-origin: var(--transform-origin);
}

/* Modal: keep centered */
.modal {
  transform-origin: center;
}
```

Whether the user consciously notices this does not matter. In aggregate, unseen details become visible.

### Tooltips: delay first, then skip

Tooltips should delay before appearing to prevent accidental activation. But once one tooltip is open, hovering over an adjacent tooltip should open it instantly — no delay, no animation. This makes the whole toolbar feel faster.

```css
.tooltip {
  transition: transform 350ms var(--ease-out), opacity 350ms var(--ease-out);
  transform-origin: var(--transform-origin);
}

.tooltip[data-starting-style],
.tooltip[data-ending-style] {
  opacity: 0;
  transform: scale(0.95);
}

.tooltip[data-instant] {
  transition-duration: 0ms;
}
```

### Use CSS transitions over keyframes for interruptible UI

CSS transitions can be interrupted and retargeted mid-animation. Keyframes restart from zero. For anything that can be triggered rapidly (adding toasts, toggling states), transitions produce smoother results.

```css
/* Interruptible — good for dynamic UI */
.toast {
  transition: transform 500ms var(--ease-spring);
}

/* Not interruptible — avoid for dynamic UI */
@keyframes slideIn {
  from { transform: translateY(100%); }
  to   { transform: translateY(0); }
}
```

Keyframes are fine for one-shot, predetermined animations (loading spinners, marquees). Avoid them for state-driven UI.

### Use blur to mask imperfect transitions

When a crossfade between two states feels off despite trying different easings and durations, add subtle `filter: blur(2px)` during the transition.

Why it works: without blur, the eye sees two distinct objects during a crossfade — old and new state overlapping. Blur bridges the visual gap by blending them, tricking the eye into perceiving a single smooth transformation.

Keep blur under 20px. Heavy blur is expensive, especially in Safari.

### Animate enter states with `@starting-style`

The modern CSS way to animate element entry without JavaScript:

```css
.toast {
  opacity: 1;
  transform: translateY(0);
  transition: opacity 500ms var(--ease-out),
              transform 500ms var(--ease-out);

  @starting-style {
    opacity: 0;
    transform: translateY(100%);
  }
}
```

This replaces the React `useEffect(() => setMounted(true), [])` pattern. Use `@starting-style` when browser support allows; fall back to the `data-mounted` attribute pattern otherwise.

### Stagger entrances

When multiple elements enter together, stagger them. Keep delays short — **30–80ms** between items. Long delays make the interface feel slow. Stagger is decorative; never block interaction while stagger animations are playing.

```css
.item {
  opacity: 0;
  transform: translateY(8px);
  animation: fadeIn 400ms var(--ease-out) forwards;
}
.item:nth-child(1) { animation-delay: 0ms; }
.item:nth-child(2) { animation-delay: 50ms; }
.item:nth-child(3) { animation-delay: 100ms; }

@keyframes fadeIn {
  to { opacity: 1; transform: translateY(0); }
}
```

---

## Spring Animations

Springs simulate physics. They don't have fixed durations — they settle based on stiffness and damping. Use them when an element should feel *alive* or when an interaction can be interrupted mid-motion.

### When to use springs

- Drag interactions with momentum (swipe to dismiss, pull to refresh)
- Gestures that can be interrupted (drawers being dragged then released)
- Decorative mouse-tracking interactions
- Elements that should feel "alive" (Apple's Dynamic Island)

### When *not* to use springs

- Functional UI like dropdowns, selects, modal entrances — use duration + curve
- Charts, graphs, data visualizations — the bounce reads as imprecision

### Spring-based mouse interactions

Tying visual changes directly to mouse position feels artificial — there's no motion, just instant response. Use a spring to interpolate the value with momentum.

```jsx
import { useSpring } from 'motion/react';

// Without spring: feels artificial
const rotation = mouseX * 0.1;

// With spring: feels natural
const springRotation = useSpring(mouseX * 0.1, {
  stiffness: 100,
  damping: 10,
});
```

### Spring configuration

Apple's API (easier to reason about):
```js
{ type: "spring", duration: 0.5, bounce: 0.2 }
```

Traditional physics (more control):
```js
{ type: "spring", mass: 1, stiffness: 100, damping: 10 }
```

Keep `bounce` subtle (0.1–0.3). Avoid bounce in most UI contexts. Use it for drag-to-dismiss and playful interactions.

### Interruptibility advantage

Springs preserve velocity when interrupted — CSS animations restart from zero. This makes springs ideal for gestures users might reverse mid-motion (expand a card, immediately press Escape — a spring reverses smoothly from its current position; a transition restarts from the destination).

---

## CSS Transform Mastery

### `translateY` with percentages

Percentage values in `translate()` are relative to the element's own size. `translateY(100%)` moves the element by exactly its own height, regardless of actual dimensions. This is how Sonner positions toasts and how Vaul hides drawers before animating in.

```css
.drawer-hidden { transform: translateY(100%); }
.toast-enter   { transform: translateY(-100%); }
```

Prefer percentages over hardcoded pixels. They adapt to content.

### `scale()` scales children too

Unlike `width`/`height`, `scale()` also scales an element's children — font size, icons, padding all scale proportionally. This is a feature, not a bug. It's why scale is great for cards (the whole card grows uniformly) and bad for buttons (the text scales too, which looks toylike).

### 3D transforms for depth

`rotateX()`, `rotateY()` with `transform-style: preserve-3d` create real 3D effects in CSS. Coin flips, card reveals, orbiting elements — all possible without JavaScript.

```css
.wrapper { transform-style: preserve-3d; }
```

### `transform-origin`

Every element has an anchor point from which transforms execute. Default is center. Set it to match where the trigger lives for origin-aware interactions.

---

## `clip-path` for Animation

`clip-path` is not just for shapes. It is one of the most powerful animation tools in CSS.

### The `inset` shape

`clip-path: inset(top right bottom left)` defines a rectangular clipping region. Each value "eats" into the element from that side.

```css
.hidden  { clip-path: inset(0 100% 0 0); }  /* hidden from the right */
.visible { clip-path: inset(0 0 0 0); }     /* fully visible */
```

### Useful patterns

**Tabs with seamless color transitions.** Duplicate the tab list, style the duplicate as "active" (different bg, different text color), clip the duplicate so only the active tab shows, animate the clip on tab change. Smoother than transitioning every color individually.

**Hold-to-delete.** Use `clip-path: inset(0 100% 0 0)` on a colored overlay. On `:active`, transition to `inset(0 0 0 0)` over 2s linear. On release, snap back with 200ms `--ease-out`.

**Image reveals on scroll.** Start at `inset(0 0 100% 0)` (hidden from bottom), animate to `inset(0 0 0 0)` when entering viewport. Use `IntersectionObserver` or Motion's `useInView`.

**Comparison sliders.** Overlay two images, clip the top with `clip-path: inset(0 50% 0 0)`, adjust the right inset based on drag position. No extra DOM, fully hardware-accelerated.

---

## Gesture and Drag Interactions

### Momentum-based dismissal

Don't require dragging past a fixed threshold. Calculate velocity: `|distance| / elapsedTime`. If velocity exceeds ~0.11 px/ms, dismiss regardless of distance. A quick flick should be enough.

```js
const elapsed = Date.now() - dragStartTime;
const velocity = Math.abs(swipeAmount) / elapsed;

if (Math.abs(swipeAmount) >= SWIPE_THRESHOLD || velocity > 0.11) {
  dismiss();
}
```

### Damping at boundaries

When the user drags past a natural boundary (a drawer pulled up when already at top), apply damping — the more they drag, the less the element moves. Real objects don't suddenly stop; they slow down.

### Pointer capture for drag

Once dragging starts, capture all pointer events on the element. This ensures dragging continues even if the pointer leaves the element's bounds.

### Multi-touch protection

Ignore additional touch points after a drag begins. Without this, switching fingers mid-drag causes the element to jump to the new pointer position.

```js
function onPress() {
  if (isDragging) return;
  // start drag...
}
```

### Friction over hard stops

Instead of preventing upward drag entirely, allow it with increasing friction. It feels more natural than hitting an invisible wall.

---

## Performance Rules

### Animate `transform` and `opacity` as defaults

These properties skip layout and paint, running on the GPU. Animating `padding`, `margin`, `height`, or `width` triggers all three rendering steps — avoid.

**Color and shadow animations are fine in moderation.** Modern browsers optimize `background-color`, `color`, `border-color`, and `box-shadow` well enough for hover/active transitions on small elements. The "only `transform` and `opacity`" rule should be enforced strictly only for large surfaces, dragged elements, or anything animating during heavy main-thread work. Don't avoid color transitions on button hovers — that's where they belong.

### CSS variables on parents trigger child recalc

Changing a CSS variable on a parent recalculates styles for all children. In a drawer with many items, updating `--swipe-amount` on the container causes expensive style recalculation. Update `transform` directly on the dragged element instead.

```js
// Bad: triggers recalc on all children
container.style.setProperty('--swipe-amount', `${distance}px`);

// Good: only affects this element
element.style.transform = `translateY(${distance}px)`;
```

### Framer Motion shorthand caveat

Motion's shorthand props (`x`, `y`, `scale`) on `motion.div` are NOT hardware-accelerated in all versions — they use `requestAnimationFrame` on the main thread. Under load (page navigation, simultaneous renders), they drop frames. For hardware acceleration, use the full `transform` string:

```jsx
// NOT hardware accelerated (convenient but can drop frames under load)
<motion.div animate={{ x: 100 }} />

// Hardware accelerated (stays smooth even when main thread is busy)
<motion.div animate={{ transform: "translateX(100px)" }} />
```

(Check the current Motion version — recent releases have improved this. If you're on Motion 11+, the shorthand may be fine. But when in doubt, use the full transform string.)

### CSS animations beat JS under load

CSS animations run off the main thread. When the browser is busy (loading a page, running scripts), Motion animations using `requestAnimationFrame` drop frames; CSS animations stay smooth. Use CSS for predetermined animations and JS for dynamic, interruptible ones.

### WAAPI for programmatic CSS animations

The Web Animations API gives JavaScript control with CSS performance. Hardware-accelerated, interruptible, no library needed.

```js
element.animate(
  [{ clipPath: 'inset(0 0 100% 0)' }, { clipPath: 'inset(0 0 0 0)' }],
  {
    duration: 500,
    fill: 'forwards',
    easing: 'cubic-bezier(0.2, 0.7, 0.1, 1)',
  }
);
```

---

## Accessibility

### `prefers-reduced-motion`

Animations can cause motion sickness and vestibular issues. Reduced motion means *fewer and gentler* animations, not zero. Keep opacity and color transitions that aid comprehension. Remove movement-based animations and large transforms.

```css
@media (prefers-reduced-motion: reduce) {
  .element {
    transition: opacity 200ms ease;
    /* No transform-based motion */
  }
}
```

```jsx
const shouldReduceMotion = useReducedMotion();
const closedX = shouldReduceMotion ? 0 : '-100%';
```

### Touch device hover states

```css
@media (hover: hover) and (pointer: fine) {
  .card:hover {
    transform: scale(1.02);
  }
}
```

Touch devices trigger `:hover` on tap, causing false positives. Gate hover animations behind this media query.

### Focus visible, always

Don't suppress `:focus-visible` outlines for design reasons. Keyboard users need them. If the default outline doesn't match the design language, restyle it — don't remove it.

---

## The Sonner Principles (Building Loved Components)

These principles come from building Sonner (13M+ weekly npm downloads) and apply to any component you ship:

1. **Developer experience is leverage.** No hooks, no context, no complex setup. Insert `<Toaster />` once, call `toast()` anywhere. The less friction to adopt, the wider the reach.

2. **Good defaults matter more than options.** Ship beautiful out of the box. Most users never customize. The default easing, timing, and visual design have to be excellent.

3. **Naming creates identity.** "Sonner" (French for "to ring") feels more elegant than "react-toast". Sacrifice discoverability for memorability when appropriate.

4. **Handle edge cases invisibly.** Pause toast timers when the tab is hidden. Fill gaps between stacked toasts with pseudo-elements to preserve hover state. Capture pointer events during drag. Users never notice. That is exactly right.

5. **Use transitions, not keyframes, for dynamic UI.** Toasts are added rapidly; keyframes restart from zero on interruption; transitions retarget smoothly.

6. **Build a great documentation site.** Let people touch the product before they use it. Interactive examples with copy-paste snippets lower the barrier to adoption.

### Cohesion matters

Sonner's animation feels satisfying partly because the *whole experience* is cohesive — easing, duration, name, design, docs all in harmony. When choosing animation values, consider the personality of the component. A playful component can use `--ease-spring`. A professional dashboard should stick to `--ease-out`. Match motion to mood.

### Asymmetric press/release timing

Pressing should be slow when deliberate (hold-to-delete: 2s linear). Release should be snappy (200ms `--ease-out`). The pattern: slow where the user is deciding, fast where the system is responding.

### Review your work the next day

You notice imperfections the next day that you missed during development. Play animations in slow motion or frame by frame to spot timing issues invisible at full speed.

---

## Debugging Animations

### Slow motion testing

Play animations at 2–5× duration to spot issues invisible at normal speed. Use Chrome DevTools' Animations panel to slow playback without changing code.

Look for:
- Colors transitioning smoothly, not as two distinct overlapping states
- Easing feel — does it start/stop abruptly?
- Transform origin — does the element scale from the right point?
- Multiple animated properties (opacity, transform, color) staying in sync

### Frame-by-frame inspection

Chrome DevTools Animations panel lets you step through frame by frame. This reveals timing issues between coordinated properties that you can't see at full speed.

### Test on real devices

For touch interactions (drawers, swipe gestures), test on physical devices. Connect your phone via USB, visit your dev server by IP, use Safari's remote devtools. The iOS Simulator is acceptable but real hardware is better for gesture testing.

---

## Review Checklist

When reviewing UI code, check for these issues. Output the findings as the Before / After / Why table (see Review Format above).

| Issue | Fix |
| --- | --- |
| `transition: all` on a complex element | Specify exact properties: `transition: transform 400ms var(--ease-out)` |
| `scale(0)` entry animation | Start from `scale(0.92–0.95)` based on element size, combined with `opacity: 0` |
| `ease-in` on a UI surface | Switch to `--ease-out` or another custom curve |
| Built-in `ease-out` / `ease-in-out` on a featured element | Replace with `--ease-out` or `--ease-emphasized` custom curve |
| `transform-origin: center` on a popover | Set to trigger origin (Radix/Base UI variable); modals are exempt |
| Animation on a state change with no spatial meaning | Remove it (e.g., theme toggle, tab content swap) |
| Duration under 300ms on a non-trivial UI element | Increase to 400–500ms with appropriate curve |
| Exit duration < 50% of enter duration | Bring exit closer to enter (0.7–0.9×) so the user sees it leave |
| `scale(0.95)` on button `:active` | Replace with semantic visual change: background shift, text/icon color shift |
| Box-shadow change as button press feedback | Use background color shift instead |
| Hover animation without `(hover: hover)` media query | Gate behind `@media (hover: hover) and (pointer: fine)` |
| `:focus-visible` suppressed or removed | Restore — keyboard users depend on it |
| Keyframes on a rapidly-triggered element (toast, badge) | Use CSS transitions for interruptibility |
| Spring on a functional element (dropdown, modal) | Use duration + custom curve instead; reserve spring for drag/decoration |
| Same enter/exit duration AND same easing on a featured element | Differentiate — enter with character (`--ease-emphasized` or `--ease-spring`), exit with `--ease-out` |
| Elements all appear at once in a list | Add stagger delay (30–80ms between items) |
| No `prefers-reduced-motion` handling on movement-heavy animation | Add a reduced-motion variant that keeps opacity/color, drops transforms |
