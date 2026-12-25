# Design Token & Motion Recipes (UI/UX Design Engineer)

## 1. Spacing & Typography Mathematical Ratios

- **4pt / 8pt Grid:** `4px` (xxs tight icon-label), `8px` (xs button padding), `16px` (sm card padding/input gap), `24px` (md sub-groups), `32px` (lg modal/container margins), `48px–64px` (xl/2xl section separation).
- **Scale Ratios:**
  - *Major Second (`1.125`):* High-density dashboards and data tables.
  - *Minor Third (`1.200`):* Balanced web apps and productivity tools.
  - *Major Third (`1.250`):* Marketing pages and editorial showcase sites.
- **Line Height & Weights:** Limit to 2–3 weights (`400`, `500`, `700`); line-height `1.1–1.25` (display), `1.5–1.6` (body), `1.3–1.4` (compact UI labels).

## 2. Editorial Split Hero & Dark-Mode Control Hygiene

- **Asymmetric Split Grid:** Prefer a 2-column split (e.g., `1fr 47%`) pairing a deep, high-contrast brand canvas (`radial-gradient` ambient glow + eyebrow pill + `clamp()` tight-tracked display headline `letter-spacing: -0.04em` + `<em>` accent highlight) against rich domain photography or live interactive previews.
- **Tactile Pill Actions:** Place secondary/upload actions inline as pill buttons rather than fragile `absolute -bottom-*` micro-links that clip on `375px` mobile.
- **Dark-Mode Controls:** Every `<input>`, `<select>`, and `<textarea>` MUST declare explicit dark-surface, border, and text tokens when dark mode is supported.

## 3. Motion Reverse-Engineering & Curated Reference Stack

### Capture -> Spec -> Rebuild -> Diff Loop (from `NiazMorshed2007/reanimate`)
1. **Dissect:** Tabulate `trigger`, `start_ms`, `duration_ms`, `from -> to`, `easing`, and `stagger_ms`.
2. **Rebuild:** Implement in the project's native motion stack (CSS, Motion, `animate-ui`, GSAP) without adding redundant libraries.
3. **Verify (Max 2–3 Rounds):** Lock viewport/framerate; default to motion-faithful parity (`~80ms` timing window), escalating to pixel-faithful (`<= 2%` diff) only when requested.

### Curated Reference Ecosystems
- **Design Systems:** `meta/astryx`, `shadcn/ui`, `nextlevelbuilder/ui-ux-pro-max-skill`.
- **Bespoke Motion & Components:** `animate-ui`, `21st.dev`, `Motion Primitives`, `Aceternity UI`, `Magic UI`, `Anime.js v4`.
- **Post-Hydration Inspection:** Capture layout grids and computed tokens from the live post-hydration DOM; reconstruct with original copy/media and geometric SVG brand marks (`kaankiziltug/logo-design-skill`).
