---
name: ui-design-brief
description: Load when briefing a UI polish, redesign, or motion preview lane, or when Fel asks for bold visual/animation changes or multiple UI variants. Pairs with frontend-design so bots write concrete, library-grade briefs and lanes never ship subtle tweaks when bold work was asked.
---

# UI design brief (boldness tiers, motion vocabulary, lane guardrails)

Use this alongside `frontend-design` whenever a bot briefs a UI cloud lane or builds a visual preview.

## 1. Pick one boldness tier (never average them)

| Tier | When to use | What changes |
| --- | --- | --- |
| `polish` | Small tactile upgrade, layout stays | Elevation, micro-interactions, spacing rhythm, crisp focus/hover states |
| `redesign` | Fel asks for a fresh look or "too subtle" | New visual hierarchy, asymmetric bento or editorial framing, distinct type scale/contrast, clear focal hero |
| `showcase` | Fel asks for "bold", "major change", or flagship preview | Editorial hero staging, high typographic contrast, 1–2 unmistakable signature motion moments, full-bleed or layered depth |

When Fel asks for multiple variants (`V1 / V2 / Major A / Major B`), each variant must commit to a **genuinely different layout architecture and mood**, not the same page with swapped colors or padding.

## 2. Translate plain requests into concrete library vocabulary

Name exact, well-defined patterns so the coding lane executes decisively instead of guessing:

- **Layout & hierarchy (Mobbin / Refero / Godly):** editorial hero, asymmetric bento grid (varied spans, never a uniform 3-card row), full-bleed stage, split sticky showcase, layered elevation with hairline borders.
- **Scroll & path motion (GSAP ScrollTrigger + MotionPath, Motion.dev, Codrops):** scroll-scrubbed SVG motion path (`offset-path` or scroll-linked `transform`), squash-and-stretch bounce with dynamic ground-shadow scaling, pinned scroll stage (scrollytelling), parallax depth layers, staggered choreography.
- **Interactive components (React Bits, Magic UI, Aceternity UI, Emil Kowalski `animations.dev`, Rauno Craft):** spring physics, tactile press recoil (`<300ms`), magnetic CTA, 3D tilt / spotlight hover card, infinite marquee, shared-element layout transition.

## 3. Anti-slop negative constraints

Explicitly ban generic defaults unless the brief asks for them:
- No uniform symmetrical 3-card grids with identical borders/shadows.
- No generic purple/indigo hero glow blurs or centered-badge + 2-button clichés.
- No tracked-out ALL-CAPS eyebrows above every heading or decorative `01 / 02 / 03` markers on non-sequential content.
- Use shadcn/Nuxt UI primitives for accessibility and behavior, never as unstyled layout templates.

## 4. Standard lane guardrails (include in every UI preview brief)

- **Draft PR only** (`--light`), zero backend/API/schema changes.
- **Locked unless told otherwise:** copy, product names, prices, and brand palette tokens (`@theme` / CSS variables).
- **Motion discipline:** pure CSS / lightweight transforms (`transform`, `opacity`, `offset-path`) with `prefers-reduced-motion: reduce` fallback; spend boldness on 1–2 signature moments rather than animating every element.
- **Self-critique:** inspect rendered layout/screenshots if available, verify mobile + desktop responsiveness, and cut one unnecessary decoration before finishing.
