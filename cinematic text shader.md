# Cinematic Text Shader Skill
Use when the user asks to render text with a cinematic shader material (Trail, Cinema, or Glass). Produces a full-screen dark canvas showing only the styled text with its shader applied — no controls UI, no sliders, no lab interface. The user specifies the material name and the text they want rendered. Always uses serif typeface (Cormorant Garamond).

## Overview
Render a single piece of text — provided by the user — on a full-screen dark canvas with one of three cinematic shader materials applied. **No controls panel. No sliders. No lab UI.** The output is a pure visual: the text, the shader, the stage. Nothing else.

The user specifies:
1. The **text** to display (any word, phrase, or title)
2. The **material** to apply: Trail, Cinema, or Glass

---

## Typography — Always Serif
- Typeface: `"Cormorant Garamond", Georgia, serif`
- Weight: 500 (regular) for Cinema/Glass; 600 (semibold) for Trail
- Letter spacing: −5 to −8 (tight, editorial)
- Font size: dynamically fitted to fill the stage comfortably
  - Formula: `Math.min(240, Math.max(62, 790 / Math.max(text.length * 0.52, 1)))`
- Text is always centered: `x: 500`, `y: 286`, `textAnchor: "middle"`, `dominantBaseline: "middle"`
- **No sans-serif. No Grotesk. Always Cormorant Garamond.**

---

## Three Material Presets

### 01 — Trail (`id: 'motion'`)
- **Colors:** Primary `#24121f`, Edge `#ff2d82`
- **Shader:**
  - Multiple echo/ghost SVG `<text>` layers rendered beneath the main text, each progressively offset in Y by `motion * offset_factor`, decreasing opacity
  - SVG displacement filter: `feTurbulence` type `fractalNoise`, baseFrequency `0.022`, numOctaves `2`, seed `12` → `feDisplacementMap` scale `intensity * 2.4`
  - Trail blur filter: `feGaussianBlur` stdDeviation `${softness * 0.08} ${3 + trail * 0.1}`
  - Stroke outline text layer on top in Edge color `#ff2d82` at 65% opacity, stroke-width `0.5`
  - Animated: ghost layers subtly oscillate in Y over time using a CSS keyframe or requestAnimationFrame loop
- **Film grain overlay:** `<rect>` full-stage, `feTurbulence` noise fill at opacity `0.20`

### 02 — Cinema (`id: 'cinematic'`)
- **Colors:** Primary `#ffffff`, Edge `#777777`
- **Shader:**
  - Bloom layer: duplicate `<text>` with `feGaussianBlur` stdDeviation `18` at 30% opacity, primary color fill
  - Main text fill: SVG `linearGradient` left-to-right — white → `#ffffff` → `#777777`
  - Cinema filter: `feTurbulence` fractalNoise baseFrequency `0.018` numOctaves `3` → `feDisplacementMap` scale `intensity * 1.8` → `feGaussianBlur` stdDeviation `softness * 0.05`
  - Hairline stroke text overlay: white, stroke-width `0.3`, opacity `38%`
  - Subtle flicker animation on the bloom layer opacity (0.25–0.35)
- **Film grain overlay:** opacity `0.18`

### 03 — Glass (`id: 'glossy'`)
- **Colors:** Primary `#f6fbff`, Edge `#8dc8ff`
- **Shader:**
  - Bloom layer: `<text>` in Edge color `#8dc8ff` with `feGaussianBlur` stdDeviation `22` at 38% opacity
  - Main text fill: SVG `linearGradient` vertical — `#0d0d12` → `#0a1628` → `#050508` → `#8dc8ff` → `#0d0d12`
  - Glass filter: `feSpecularLighting` on alpha surface — `feDistantLight` azimuth `225`, elevation `48`; `feComposite` with original text alpha
  - Hairline stroke overlay: white, stroke-width `0.4`, opacity `50%`, offset −1px Y
  - Slow shimmer animation on the specular layer intensity
- **Film grain overlay:** opacity `0.15`

---

## Stage — Full Screen, No Controls
- **Background:** `#0a0a0c` (near-black), full viewport
- **SVG canvas:** fills the entire viewport, `viewBox="0 0 1000 560"`, `preserveAspectRatio="xMidYMid meet"`
- Text is the **only visible element** — centered, large, cinematic
- A very subtle vignette gradient (radial, transparent center → `rgba(0,0,0,0.55)` edge) overlays the stage
- Film grain noise rect covers the full stage
- **No header. No sidebar. No controls. No preset cards. No sliders. No labels.**
- Optionally: a faint material label in the bottom-right corner — tiny, mono, muted opacity (e.g. `01 — Trail`) — purely decorative

---

## Animation
- Always running — no toggle, no play button
- Trail: ghost layers oscillate in Y, ±4px, 3s ease-in-out infinite alternate
- Cinema: bloom opacity flickers 0.25–0.35, 1.8s ease-in-out infinite alternate
- Glass: specular shimmer drifts, 4s ease-in-out infinite alternate
- All animations run via CSS keyframes or `requestAnimationFrame`

---

## How to Use This Skill
When the user provides:
- A **text** (e.g. "Welcome", "Oblivion", "Into the dark")
- A **material** (Trail, Cinema, or Glass)

→ Build the component with that text rendered through that material's shader. No other UI. Just the text on the dark stage.

If the user does not specify a material, default to **Glass**.
If the user does not specify text, use **"Untitled"**.

---

## Validation Checklist
- [ ] Text is rendered in Cormorant Garamond serif — no other typeface
- [ ] The correct material shader (Trail / Cinema / Glass) is applied with its exact colors
- [ ] No controls panel, no sliders, no typeface picker, no preset cards visible
- [ ] Animation is always running
- [ ] Stage fills the full viewport, pure dark background
- [ ] Film grain overlay present
- [ ] SVG filter defs correctly defined in `<defs>`