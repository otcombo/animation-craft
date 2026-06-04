# animation-craft

A Claude Code skill that encodes a design engineering philosophy for UI animation — when to animate, how long, with what easing, and how state changes should feel.

---

## What this skill does

Triggers whenever you're building, reviewing, or refining web UI animations, transitions, micro-interactions, or component state — **even when you don't explicitly say "animation."** Claude will reach for it when you ask things like "review this dropdown," "help me build a drawer," or "why does this feel off."

The skill teaches Claude:

- **Four easing curves** to use as the entire palette
- **A 300–600ms duration range** sorted by element size, not by frequency
- **A two-axis decision framework** — spatial anchoring × frequency
- **How to express button states without `scale`** — using semantic visual changes
- **A required Before/After/Why review format** for animation code reviews

---

## Installation

### Claude Code

Clone into your Claude Code skills directory:

```bash
# User-level (available across all projects)
git clone https://github.com/YOUR_USERNAME/animation-craft.git \
  ~/.claude/skills/animation-craft

# Or project-level (only in this project)
git clone https://github.com/YOUR_USERNAME/animation-craft.git \
  .claude/skills/animation-craft
```

Restart Claude Code or start a new session. Ask Claude something animation-related and it will use the skill automatically.

### Quick test

After installing, try:

```
Review this button:
<button style="transition: all 300ms ease-in; transform: scale(0.95)">Click</button>
```

If the skill is loaded, Claude responds with a Before / After / Why table catching multiple issues (`all`, `ease-in`, `scale` on a button).

---

## Core principles at a glance

| Decision | The rule |
| --- | --- |
| **Duration** | 300–600ms range, decided by element size (tooltip ~350ms, modal ~500ms, drawer ~550ms) |
| **Easing** | Four custom curves; built-in CSS easings are too weak |
| **Frequency's role** | Decides *whether* to animate, not how. Same element type → same parameters every time |
| **Button states** | Background / text / icon color shifts. No `scale`, no shadow gimmicks |
| **Where `scale` belongs** | Cards, draggable items, gallery images — things that should feel like physical objects |
| **Entry from `scale`** | Start at 0.95 for small/medium, 0.92 for large. Never `scale(0)` |
| **Popover origin** | `transform-origin` at the trigger, not center (modals exempt — keep centered) |
| **Enter vs exit** | Close to symmetric. Exit 0.7–0.9× of enter, never aggressively compressed |

---

## The four curves

Every animation in the skill uses one of these:

```css
--ease-out:        cubic-bezier(0.2, 0.7, 0.1, 1);       /* default UI */
--ease-in-out:     cubic-bezier(0.6, -0.05, 0.35, 1.05); /* in-screen motion */
--ease-emphasized: cubic-bezier(0.4, 0, 0.1, 1);         /* large surfaces */
--ease-spring:     cubic-bezier(0.34, 1.4, 0.7, 1);      /* delight & emphasis */
```

See the [live demo](./demo.html) for visual comparisons.

---

## Demo

A self-contained `demo.html` file ships with the skill. It demonstrates 13 components and patterns built using the skill's rules:

- Four curves visualizer
- Button states (no scale)
- Card hover (scale done right)
- Dropdown, Modal, Drawer, Toast
- Tooltip with delay-first / instant-after behavior
- Command palette (the keyboard case)
- Staggered list
- Hold-to-delete with `clip-path`
- Image comparison slider
- Reduced motion toggle

Open `demo.html` in any modern browser. No build step.

---

## File structure

```
animation-craft/
├── SKILL.md       # The skill itself (loaded by Claude Code)
├── demo.html      # Interactive reference of every rule
├── README.md      # This file
└── LICENSE        # MIT
```

---

## License

MIT — see [LICENSE](./LICENSE).
