
# Dreamy Watercolor Effect Skill
Applies a dreamy, watercolor-inspired visual treatment to any component that contains or references an image. Triggered when the user asks to make an image or section look dreamy, watercolor, painterly, ethereal, soft, or film-like. The reference aesthetic comes from soft double-exposure floral photography: pastel pink, white, yellow, and sky-blue tones; heavy gaussian blur and motion blur on edges; translucent layered overlays; soft light bleed; no hard lines.

## Purpose
Transform any image-containing component into a dreamy, watercolor-painted aesthetic using pure CSS and React. No canvas, no WebGL — only filters, overlays, and blend modes.

## Visual Reference Aesthetic
Derived from two reference images:
- **Image 1:** Double-exposure hollyhock flowers against a pale blue sky. Soft motion blur, translucent petal layers bleeding into each other, pastel pink (#F5B8C4), cream white (#FFF5E0), sky blue (#B8D9E8), sage green (#A8C5A0). Ethereal and luminous — like a watercolor wash.
- **Image 2:** Extreme macro bokeh of pink daisies and yellow flowers. Colors dissolve into each other with no sharp edges. Warm pink (#F0A0B0), buttercup yellow (#F5D060), soft white (#FAF5F0), sage green (#8FAF88). Feels like pigment dropped in water.

## Effect Layers to Apply (stack in order)

### 1. Base image CSS filter
```css
filter: blur(0.5px) saturate(1.15) brightness(1.08) contrast(0.92);
```

### 2. Watercolor overlay (::before pseudo or absolutely positioned div)
- Background: radial gradient mixing translucent pastels
  ```css
  background: radial-gradient(ellipse at 30% 40%, rgba(245,184,196,0.35) 0%, transparent 60%),
              radial-gradient(ellipse at 70% 60%, rgba(245,208,96,0.25) 0%, transparent 55%),
              radial-gradient(ellipse at 50% 20%, rgba(184,217,232,0.3) 0%, transparent 50%);
  ```
- `mix-blend-mode: screen` or `soft-light`
- `pointer-events: none`

### 3. Soft vignette (::after pseudo or absolutely positioned div)
```css
background: radial-gradient(ellipse at center, transparent 40%, rgba(255,240,245,0.45) 100%);
mix-blend-mode: multiply;
pointer-events: none;
```

### 4. Frosted glass / milky bloom
- Add a translucent white layer at ~10–15% opacity with `backdrop-filter: blur(2px)` if the image is inside a container that supports it.

### 5. CSS animation (optional, add when user asks for motion)
```css
@keyframes dreamFloat {
  0%, 100% { filter: blur(0.5px) saturate(1.15) brightness(1.08) contrast(0.92); }
  50% { filter: blur(1px) saturate(1.25) brightness(1.12) contrast(0.88); }
}
animation: dreamFloat 6s ease-in-out infinite;
```

## Color Palette
| Name | Hex |
|------|-----|
| Petal Pink | #F5B8C4 |
| Cream | #FFF5E0 |
| Sky Mist | #B8D9E8 |
| Buttercup | #F5D060 |
| Sage | #A8C5A0 |
| Blush White | #FAF5F0 |

## Typography (if text is present)
- Use a delicate serif: `Cormorant Garamond`, `Playfair Display`, or `EB Garamond`
- Font weight: 300 or 400 — never bold
- Letter spacing: 0.05–0.12em
- Color: white or `rgba(255,255,255,0.85)` on image backgrounds
- Text shadow: `0 1px 12px rgba(255,220,230,0.6)`

## Component Layout Rules
- The image must fill its container: `object-fit: cover; width: 100%; height: 100%;`
- The container must be `position: relative; overflow: hidden;`
- Stack overlays with `position: absolute; inset: 0;`
- Never show hard borders or box shadows — keep edges soft

## When the user provides an image reference
- Preserve the image as the background/fill
- Apply the layer stack on top
- Match the color temperature of the image (warm vs cool) when choosing overlay gradients

## Workflow
1. Inspect the target component or image context
2. Identify the image container element
3. Apply the filter + overlay layer stack
4. If text exists, restyle with the delicate serif palette
5. Optionally add the dreamFloat animation if the user wants motion
6. Preview result — ensure no hard edges, no oversaturation, no dark shadows

## Do NOT
- Use canvas or WebGL
- Add any UI controls, sliders, or lab interfaces
- Add harsh drop shadows or box borders
- Use high-contrast colors or dark backgrounds unless the source image is dark
- Change the image source — only apply CSS treatment on top