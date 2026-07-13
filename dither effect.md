# Dither Effect Skill
Apply a halftone dither effect to any image or image-containing component. Triggered when the user asks to dither an image, add a halftone effect, make an image look pixelated/stippled, or apply a dot-matrix / newspaper print style to a photo or background image. The reference aesthetic is a classic black-and-white ordered dither: circular dot grid overlay, high contrast, grainy stippled texture reminiscent of old newspaper photos or retro screen printing.

## What this skill does
Applies a classic halftone/ordered-dither visual treatment to any image or component that contains a background image. The result mimics a dot-matrix or newspaper-print look: a circular dot grid rendered over the image in high contrast black and white (or tinted), creating a retro stippled aesthetic.

## Reference aesthetic
- Ordered halftone dot grid (not random noise)
- Black dots on white (or white dots on dark), variable dot size based on local luminance
- High contrast — shadows become dense dots, highlights become sparse or empty
- No colour unless the user explicitly asks for a tinted version
- Texture should feel like old newspaper photos, silk-screen printing, or early CRT screen output

## Implementation approach

Use a pure CSS + React approach — no canvas, no WebGL required:

### Option A — CSS approach (preferred for static images)
1. Place the image as `<img>` or `background-image` inside a `position: relative` container.
2. Overlay a `::after` pseudo-element (or an absolute `<div>`) with:
   - `background-image: radial-gradient(circle, black 1px, transparent 1px)`
   - `background-size: 4px 4px` (adjust dot pitch to taste; 3–6 px is typical)
   - `mix-blend-mode: multiply` (or `screen` for inverted look)
   - `opacity: 0.85`
3. Convert the base image to grayscale with `filter: grayscale(1) contrast(1.4)` on the `<img>` itself to punch up contrast before the dot overlay lands.

### Option B — SVG filter approach (for richer control)
Use an SVG `<filter>` with:
- `<feColorMatrix>` to desaturate
- `<feComponentTransfer>` to boost contrast
- `<feTurbulence>` + `<feDisplacementMap>` (optional, for slight organic warp)
- Then a halftone dot grid as a pattern overlay via `<feMorphology>` or a CSS radial-gradient pattern

### Option C — Canvas / shader (only if user asks for animated or interactive dither)
Render the image to a `<canvas>` and apply Floyd-Steinberg or ordered Bayer dithering in a `useEffect`. Export the result as a data URL displayed in an `<img>`.

## Component structure
```
<div className="dither-container">
  <img src={...} className="dither-image" />
  <div className="dither-overlay" aria-hidden="true" />
</div>
```

```css
.dither-container { position: relative; display: inline-block; overflow: hidden; }
.dither-image     { display: block; width: 100%; filter: grayscale(1) contrast(1.5); }
.dither-overlay   {
  position: absolute; inset: 0;
  background-image: radial-gradient(circle, #000 1.2px, transparent 1.2px);
  background-size: 4px 4px;
  mix-blend-mode: multiply;
  opacity: 0.8;
  pointer-events: none;
}
```

## Variations to offer (if the user asks)
- **Dot pitch**: 2 px (fine grain) → 8 px (coarse newsprint)
- **Tinted**: Replace black dots with a brand colour
- **Inverted**: White dots on dark background (`mix-blend-mode: screen`, white dot colour)
- **Animated**: Dots pulse or shimmer via CSS keyframe animation on `background-size`
- **Colour dither**: Keep image in colour but overlay CMYK-offset dot layers at 15°/45°/75°/105° rotation

## When editing an existing component
- Wrap the existing image element in the `.dither-container` div
- Add the `.dither-overlay` div immediately after the `<img>`
- Apply `filter: grayscale(1) contrast(1.5)` to the image
- Do NOT change layout, spacing, text, navigation, or any non-image elements

## Quality checks
- Dots should be clearly visible but not overwhelming
- Image content should still be recognisable through the dot grid
- No hard-coded pixel sizes — use relative units or Tailwind spacing where possible
- Ensure `pointer-events: none` on the overlay so clicks pass through