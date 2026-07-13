# cinematic-3d

## Trigger

`/cinematic-3d`

## Description

Use when generating or restyling a component or section whose procedural React Three Fiber scene must follow this material, macro-camera, mechanical-motion, and restrained post-processing language.

## Instructions

### Materials

- [ ] Use physically based materials and ACES-style tone mapping; take blue, cyan, or warm color in neutral metals from the reflection environment rather than strongly tinted albedo.
- [ ] Use `chrome`: color `#D8DEE2`, metalness `1`, roughness `0.04–0.10`, anisotropy `0–0.08`; reflect sharp white bands across large near-black fields and keep micro-normal noise at zero.
- [ ] Use `smoked-chrome`: color `#303941`, metalness `1`, roughness `0.08–0.16`, anisotropy `0–0.12`; let faces merge into black while selective cool rims reveal convex peaks and bevels.
- [ ] Use `machined-steel`: color `#A3A9AC`, metalness `0.95–1`, roughness `0.18–0.32`, anisotropy `0.05–0.20`; retain a mid-gray body, broad gradients, and sharper glints only on cut edges.
- [ ] Use `brushed-steel`: color `#91989C`, metalness `0.92–1`, roughness `0.32–0.48`, anisotropy `0.65–0.95`; align tangents to the tool path and stretch the specular lobe consistently across every face.
- [ ] Give `brushed-steel` procedural grain with normal strength `0.03–0.08`, roughness variation `±0.05`, and hundreds of fine lines across the main UV span; never use coarse scratches or random per-face direction.
- [ ] Use `satin-steel`: color `#858D92`, metalness `0.90–0.98`, roughness `0.48–0.65`, anisotropy `0.15–0.35`; replace discrete reflections with wide silver gradients and fine isotropic micro-roughness.
- [ ] Use `aged-metal`: exposed areas metalness `0.85–1` and roughness `0.30–0.50`; oxide areas metalness `0.15–0.55` and roughness `0.65–0.90`; cluster procedural wear in recesses and polish raised edges.
- [ ] Use `glass`: color `#EEF4F5`, metalness `0`, transmission `0.96–1`, IOR `1.48–1.56`, thickness `0.25–0.60` per normalized unit, roughness `0.04–0.10`, attenuation color `#E8F2F4`, attenuation distance `2–6`, dispersion `0.02–0.06`, opacity `1`.
- [ ] For `frosted-glass`, use transmission `0.90–0.98`, IOR `1.48–1.53`, roughness `0.18–0.32`, dispersion `0–0.02`; blur transmitted contents while keeping the rim bright and clean.
- [ ] For `crystal`, use transmission `0.98–1`, IOR `1.56–1.62`, roughness `0.015–0.05`, thickness `0.40–0.90`, dispersion `0.05–0.10`; confine chromatic separation to thick bevels, prisms, and grazing highlights.
- [ ] Model glass as closed volume, not alpha transparency: use vessel walls `1.5–4%` of diameter, rims at least wall thickness, bases `2–3×` wall thickness, and solid-glass bevels `2–5%` of local thickness.
- [ ] Cause strong glass distortion with procedural ribs, curvature, bevels, and accumulated thickness; keep flat-face refraction slight and never fake lensing with random normal noise or extreme IOR.
- [ ] Light metals and glass with a mostly black procedural environment plus one broad neutral card, one narrow white/cool strip, and at most one low-intensity blue or warm accent; do not use uniform ambient fill.
- [ ] Let polished metal and glass faces go near-black; retain selective reflected rims, bright bevels, and at least one highlight that reveals concave wall thickness, never a continuous emissive/Fresnel outline.
- [ ] Bevel manufactured metal edges by `1–3%` of local thickness and use smooth continuous normals on organic chrome; reject pinched curvature, faceted silhouettes, and mathematically sharp product edges.

### Framing & Camera

- [ ] Use a PerspectiveCamera with default vertical FOV `24°`, allowed range `18–30°`; use `15–22°` only for extreme texture macro and never exceed `35°`.
- [ ] Let `S` be the largest visible subject dimension; start camera distance at `3S`, keep it within `2.5–4S`, and calculate exact distance as `visibleSize / (2 * tan(FOV / 2) * frameFill)`.
- [ ] Create compression by moving the camera back and narrowing FOV; never simulate macro framing by pushing a wide-angle camera against the object.
- [ ] Use elevation `20–35°` and azimuth `25–45°` for product views; use a lower grazing angle only when the material surface is the subject.
- [ ] Fill `70–95%` of the frame for product views and `105–140%` for extreme details; deliberately crop through one or two object edges instead of automatically showing the whole object.
- [ ] Reserve `15–30%` negative space in one side or corner, not as an even border; keep one low-detail field available for real HTML copy or controls.
- [ ] Place the focal feature near a third intersection or `8–18%` off geometric center and run a dominant object edge diagonally at approximately `25–50°`.
- [ ] Target the chosen bevel, control, ridge, joint, or material transition rather than the bounding-box origin; keep camera roll at `0°` by default.
- [ ] Keep `15–25%` of visible object depth acceptably sharp for product macro and `5–12%` for extreme macro; let both foreground and background fall away from one intentional focus plane.
- [ ] Use an `f/2.8–f/4` equivalent with neutral circular bokeh; start desktop bokeh scale at `2–3`, allow `3–4` for extreme macro, and reject hard blur boundaries or stylized polygonal bokeh.
- [ ] Recompose camera target and distance for each aspect ratio; do not shrink the desktop camera setup into mobile and accept accidental crops.

### Motion & Timing

- [ ] On load: a slow dolly-in, 1.2–1.6s, heavy damped easing (cubic-bezier(0.16, 1, 0.3, 1)). The scene arrives, it doesn't pop.
- [ ] Cursor: the camera follows the cursor slowly, with a small delay and heavy damping, like a camera operator, not a mouse. Max a few degrees of movement.
- [ ] Idle: the object never fully stops. A barely-visible float or slow rotation, a fully still scene feels dead.
- [ ] Element entrances: one thing moves at a time. Parts settle with a damped, mechanical ease, like a component seating into place. Never bounce, never elastic, never overshoot more than a few percent.
- [ ] Durations: 0.8–1.6s for anything significant. Nothing snappy.
- [ ] Scroll-driven camera paths: scrub the camera along the path with heavy damping, lagging the scroll position rather than mapping it 1:1; ease into each defined stop with a weighted settle so the camera decelerates and comes to rest like a dolly, never stopping linearly mid-motion.
- [ ] Grabbable objects: on drag, rotate the object with damped inertia so it feels weighted, like turning a real object; on release, let the velocity decay smoothly (no snap, no spring), then blend back into the idle motion over 1–2s. Clamp drag sensitivity so a fast flick cannot spin the object wildly, and never let the drag handler capture pointer events over HTML UI.

### Finishing Layer (post)

- [ ] Render in linear HDR, apply optical effects and bloom before ACES tone mapping, apply vignette after tone mapping, and apply grain last.
- [ ] Apply monochrome, zero-mean screen-space grain at opacity `0.025–0.045` and size `0.75–1.25 CSS px`; never exceed opacity `0.06` or size `1.5 CSS px`.
- [ ] Make grain most visible in shadows and midtones, suppress it in absolute black and clipped highlights, and keep independent chromatic noise below `10%`.
- [ ] Refresh the grain seed only `1–2fps`, vary intensity by no more than `±10%`, and optionally crossfade seeds over `80–150ms`; never regenerate grain every render frame.
- [ ] Apply a broad aspect-correct vignette that reduces corner luminance by `6–12%`, begins in the outer `20–25%`, and feathers across at least `30–40%` of frame radius.
- [ ] Reduce or disable vignette when lighting already creates strong edge falloff; reject crushed corners, a visible dark border, or a circular spotlight.
- [ ] Keep bloom off unless real HDR highlights require it; then use threshold `1.05–1.25`, intensity `0.08–0.18`, radius `0.25–0.40`, and half-resolution rendering.
- [ ] Restrict bloom to the hottest glass edges, emissive elements, or clipped metal reflections; never bloom ordinary white surfaces or soften the hard core of a highlight.
- [ ] Toggle post off during review: composition, lighting, and materials must still work; if grain, vignette, or bloom is noticed before form, halve that effect.

### Scene Hygiene

- [ ] Build every 3D object procedurally with Three.js and React Three Fiber; do not load, download, trace, or embed external 3D models.
- [ ] Generate ridges, bevels, vessels, shells, wear masks, and material grain from geometry, curves, instancing, shader noise, or generated data; do not substitute a model asset for a difficult form.
- [ ] Render complex products stylized and precise, never photoreal: build from clean primitives — cylinders, rings, torus, extruded profiles — and suggest fine detail through material response and light, not geometric complexity.
- [ ] Keep dials, panels, and faces as flat discs or shallow reliefs with printed or emissive markers; never model miniature numerals, engravings, text, or internal mechanisms as geometry.
- [ ] Build organic debris (rocks, fragments, shards) as instanced low-poly primitives displaced with noise — icosahedrons or boxes with 1–2 octaves of vertex displacement, flat or faceted shading welcome; never spheres with bump maps.
- [ ] Keep secondary elements subordinate to the hero object: smaller, darker, lower roughness contrast, drifting slowly with gentle parallax; they frame the composition from its edges and corners and never overlap or outshine the hero.
- [ ] Keep all text, buttons, links, forms, and controls as semantic HTML outside the WebGL canvas; never bake UI into textures, sprites, geometry, or the post-processing stack.
- [ ] Keep HTML readable, selectable, keyboard accessible, and clickable above the canvas; prevent camera controls and pointer handlers from intercepting UI interaction.
- [ ] Lazy-initialize the Canvas, renderer, heavy geometry, environment, and post stack only when the section approaches the viewport; pause rendering when it is offscreen or the document is hidden and dispose resources on unmount.
- [ ] Target `60fps`; cap DPR at `1–1.5` on desktop and `1–1.25` on mobile, measure frame time, and lower quality when sustained rendering exceeds `16.7ms` per frame.
- [ ] On mobile, reduce geometry segments and instance counts by `30–50%`, disable dispersion and bloom first, render DOF/transmission buffers at half resolution, and avoid nested transmissive layers.
- [ ] Limit high-quality transmission, dynamic shadows, and expensive post effects to hero objects; use one controlled light rig and reuse geometries and materials through instancing or memoization.
- [ ] Preserve silhouette, framing, material contrast, HTML interaction, and camera compression through every quality tier; never trade usability for an effect.

### Reduced Motion fallback

- [ ] Respect prefers-reduced-motion: replace all movement with soft fades.
- [ ] Disable the load dolly, cursor camera follow, idle float/rotation, element transforms, overshoot, and grain flicker when `prefers-reduced-motion: reduce` matches.
- [ ] Reveal each scene and element with opacity only over `0.6–0.9s` using `cubic-bezier(0.16, 1, 0.3, 1)`; keep camera and objects at their final resting transforms.
- [ ] Freeze grain to one static seed and preserve all HTML functionality, focus behavior, and click targets without motion-dependent timing.
