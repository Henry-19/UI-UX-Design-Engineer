---
name: ui-ux-design-engineer
description: Guides bespoke, accessible UI/UX with 3-tier tokens, 5 screen states, WCAG AA, and refined motion. Use when designing UIs, landing pages, or design systems.
license: MIT
compatibility: React, Next.js, Vue, Astro, Tailwind CSS, vanilla CSS custom properties
metadata:
  author: Henry
  version: "2.0.0"
  category: frontend-and-ui
allowed-tools: read_file write_file edit_file run_command
---

# UI/UX Design Engineer

## Overview

Transforms product requirements into cohesive, accessible, bespoke digital experiences while eliminating generic "AI slop" (centered SaaS cliches, washed-out gray contrast, uniform card soup, missing error/empty states, and broken dark-mode controls).

Follow `references/shared/git-policy.md` for commits. See [design-token-recipes.md](references/design-token-recipes.md), [anti-slop-guidelines.md](references/anti-slop-guidelines.md), [design-tokens-and-color.md](references/design-tokens-and-color.md), [typography-and-spacing.md](references/typography-and-spacing.md), [interaction-and-states.md](references/interaction-and-states.md), [preflight-design-audit.md](checklists/preflight-design-audit.md), and [eval-cases.md](references/eval-cases.md).

## When to Use

- **Use when:** Designing or implementing any UI/UX surface, `.specs/05_UI_UX_SPEC.md`, landing page, dashboard, or `DESIGN.md` token system.
- **Companion Handoffs:** Pair with `animate-ui` (React/Vue Motion primitives & View Transitions), `corporate-web-architect` (3-portal corporate topology), `accessibility-engineering` (deep WCAG 2.2 AA), and `human-ux-aesthetic-evaluator` (live 5-second buyer critique).

## Core Process

1. **Identity, `DESIGN.md` & Anti-Slop Layout:** Lock brand archetype, 3-tier tokens (`Primitive -> Semantic -> Component`), the **2-3-1-4 discipline** (`2` fonts, `3` colors `60-30-10`, `1` primary button style, `4` macro-blocks), and `4pt/8pt` spacing rhythm in `DESIGN.md` before coding. Prefer editorial split heroes (`1fr 47%`) over centered gradient templates.
   - **Dashboard Rescue (`unslop-dashboard` + Owner Bar):** Eliminate vibecoded card soup and rainbow KPI tiles; keep calm visual hierarchy, resizable wide tables for operational/ERP views, strict print isolation (`@media print`), and **never self-render synthetic visuals** when real/harvested assets exist.
2. **Mandatory 5 Screen States:** Every view MUST implement **Ideal**, **Loading** (geometric skeletons), **Empty** (graphic + explanation + CTA), **Error** (human copy + retry), and **Partial/Degraded** states.
3. **Interaction Physics & GPU Motion:**
   - Never use `linear` easing for spatial movement; stagger sibling entrances by `50–150ms` (`100–250ms ease-out` micro-transitions; `200ms` / `300–800ms cubic-bezier(0.16, 1, 0.3, 1)` transforms/modals, capping utility modals at `300ms`).
   - Animate only GPU-composited `transform` and `opacity` with `IntersectionObserver` (`data-motion-seen`) and `@media (prefers-reduced-motion: reduce)` fallbacks.
4. **Accessibility & Mobile-First Guards:** Enforce `>= 44x44px` touch targets, WCAG AA contrast (`>= 4.5:1` body, `>= 3:1` large), `:focus-visible` rings, `aria-label`/`aria-live`, and `<= 1200px` containers with `aspect-*`/`min-h-*` (never fixed height clipping on `375px`).
5. **Bounded Visual Critique (Max 2–3 Passes):** Run ordered critique passes (`polish`, `bolder`, `critique`, `audit`) across `spacing -> typography/color -> motion/states` and inspect the live post-hydration DOM.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Build only the ideal state; loading/empty/error can wait." | Missing 5-state coverage leaves broken blank screens in real usage. |
| "Use arbitrary hex values inline for speed." | Hardcoded colors break dark mode and theme consistency; use semantic tokens. |

## Red Flags

- Low-contrast body text (`< 4.5:1`), broken dark-mode `<input>`/`<select>` styling, or missing `:focus-visible` rings.
- Horizontal overflow on `375px` mobile or animating layout properties (`width`, `height`, `top`, `left`).

## Verification

- [ ] All 8 items in [preflight-design-audit.md](checklists/preflight-design-audit.md) pass across `375px`, `768px`, and `1280px` with zero console errors (`references/eval-cases.md`).
