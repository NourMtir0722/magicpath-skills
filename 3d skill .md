# cinematic-3d

## Trigger command

`/cinematic-3d`

## Short description

Apply to any MagicPath component or section that contains cinematic 3D. Generate every 3D object procedurally with Three.js and art-direct it as a dark, restrained, precision-made object study: controlled metal and glass, deliberate negative space, a progressive camera focus-pull, one continuous traveling light, and slow mechanical motion with no bounce.

## Instructions

### Establish the scene

- [ ] Read the target component and its surrounding layout before changing it; preserve its content, interactions, callbacks, responsive behavior, and design-system constraints.
- [ ] Use React 18, Three.js, GSAP, and ScrollTrigger for the scene and choreography. Use Lenis only when the component belongs to a longer smooth-scroll page.
- [ ] Build every 3D object procedurally from Three.js primitives, curves, rings, cylinders, torus forms, extrusions, and instanced repeated geometry. Never download, embed, trace, or depend on an external 3D model.
- [ ] Make the object stylized, precise, and slightly blueprint-like rather than photorealistic. Favor clean silhouettes, engineered proportions, readable layers, and deliberate bevels over surface noise.
- [ ] Keep semantic text, buttons, controls, forms, and navigation as accessible HTML above the WebGL canvas. Never bake interface content into the 3D scene.
- [ ] Treat emptiness as part of the composition. Add only the object, light, haze, copy, and controls the section genuinely needs.

### Use the visual system

- [ ] Use these canonical colors: black `#0A0A0A`, ink `#1A1A1A`, steel `#A8A9AD`, chrome `#C0C0C0`, oxblood `#5A1418`, grey-10 `#4A4A4A`, grey-08 `#6B6B6B`, and volumetric steel-blue `#9FB3C8`.
- [ ] Hold the page-wide color ratio near black 70%, steel 20%, chrome 5%, oxblood 3%, and grey 2%.
- [ ] Use black or ink as the field, steel for primary type and interface lines, and grey for secondary information.
- [ ] Use chrome only for controlled highlights, rims, glints, monograms, or a single refined gradient. Never make the entire scene uniformly shiny.
- [ ] Use oxblood as a scalpel, never a wash or background fill. Reserve it for rare authored moments such as a section number, final CTA, wax seal, or one active configurator accent.
- [ ] Use a high-contrast display serif only for emotional headlines. Use monospace for labels, specifications, dimensions, metadata, captions, prices, and controls. Never mix those roles.

### Model materials and reusable objects

- [ ] Build material contrast through a matte-black primary body, controlled machined-steel surfaces, selective chrome edges, and clear crystal or glass only where the object requires it.
- [ ] Let metal reveal itself through moving reflections and edge catches. Keep broad faces dark and restrained; avoid blanket brightness, colored-metal gimmicks, and noisy scratches.
- [ ] Give chrome the sharpest reflections, steel a softer controlled response, matte black a low diffuse response, and crystal enough transmission and rim definition to read without overpowering the object.
- [ ] Use environment reflections, bevels, and grazing light to describe form. Do not fake every edge with emissive or Fresnel outlines.
- [ ] When the same hero object appears in more than one section or state, create one shared Three.js factory or class that returns a `THREE.Group`. Never remodel it per section.
- [ ] Name any part that must move, assemble, swap material, or receive a light cue. Expose public methods such as `getGroup()`, `setAssembly(t)`, `setRotation(speed)`, `setMaterials(...)`, and `setFocus(blur)` instead of letting sections manipulate internal meshes.
- [ ] If the object assembles, keep its pieces separable and seat them in a meaningful mechanical order. Group related small pieces into a single beat when that improves clarity.

### Frame with the camera

- [ ] Compose the scene as a premium object portrait in a dark void. Keep the hero object centered or deliberately offset, with generous negative space for HTML copy and metadata.
- [ ] Use a restrained perspective and avoid wide-angle distortion. The object should feel observed through a precision lens, not pushed toward the viewer.
- [ ] Choose one purposeful view that reveals silhouette, depth, edge treatment, and the material transition the section is about.
- [ ] Let the light be the first visual event and the object the second. The object should emerge because light finds it, not because the scene is evenly illuminated.
- [ ] Recompose the camera, target, object scale, and crop for each aspect ratio. Do not merely shrink the desktop camera setup on mobile.
- [ ] Keep camera drift, dolly, parallax, and rotation extremely small. Movement must clarify form or support a transition, never behave like a demo orbit.

### Apply the focus-pull metaphor

- [ ] Treat “brought into focus” as the governing visual rule: content enters with heavy blur, haze, low opacity, and a slight scale lift, then resolves deliberately into focus.
- [ ] For a multi-section experience, create one global scroll value from 0 to 1 and map `--focus-blur` from approximately `12px` to `0px` across the complete page.
- [ ] Let early sections remain visibly defocused, middle sections sharpen progressively, and reserve true `0px` sharpness for the final resolved section.
- [ ] Add a local focus-pull as each component enters, but keep it subordinate to the global value so blur never jumps at section boundaries.
- [ ] Reveal every serif headline from blur to focus, staggered by word or letter. Treat this as structure, not decorative text animation.
- [ ] Align the Three.js object, HTML copy, haze, and any 2D-to-3D transition to the same apparent focus state.

### Light the scene

- [ ] Use one cool steel-blue traveling light as a recurring character. Implement it as a controlled Three.js light supported by a restrained CSS radial or conic glow when volumetric presence is needed.
- [ ] Begin with a steep diagonal rake from upper-left to lower-right unless the target composition clearly requires the mirrored direction.
- [ ] Keep ambient fill low. Use darkness to hide broad faces and let the traveling light reveal rims, bevels, crystal thickness, gear teeth, and selected details.
- [ ] Add faint haze or dust only inside the beam, with very slow independent drift. Keep particle count and opacity restrained.
- [ ] Register a light position, target, intensity, and character for each section or choreography beat, then interpolate continuously between them. Never teleport or reset the light at a boundary.
- [ ] When a 2D technical drawing becomes 3D, let the light begin as the drawing’s soft frontal glow and then move into a raking angle as the object gains volume.
- [ ] When parts assemble, move a controlled glint to each part as it locks into place.
- [ ] At the resolved ending, bring the light to rest in one quiet pool on the final object, seal, or authored focal detail.

### Choreograph motion

- [ ] Use `cubic-bezier(0.16, 1, 0.3, 1)` for reveals and `cubic-bezier(0.83, 0, 0.17, 1)` for heavy transitions.
- [ ] Keep meaningful motion between `0.8s` and `1.6s`. Use roughly `1.2s` for the first light fade or room-opening transition.
- [ ] Make all motion mechanical, damped, weighted, and precise, like an escapement or a component seating into place.
- [ ] Use zero bounce and zero elastic easing. Avoid playful spring motion, dramatic overshoot, fast spins, and camera whipping.
- [ ] Allow only barely visible idle rotation or float. The object may breathe, but it must never look like a turntable demo.
- [ ] Drive scroll-specific choreography with scrubbed ScrollTrigger timelines. Pin only when the scene needs time to draw, morph, or assemble.
- [ ] Reveal one meaningful thing at a time. Synchronize each arriving object part with one short specification, credential, or authored line when the content calls for it.
- [ ] Keep technical credentials in monospace with thin steel line icons and gentle parallax. Keep engineering scenes free of decorative serif copy unless an emotional headline is explicitly required.

### Use cinematic scene patterns only when relevant

- [ ] For a blueprint scene, draw crisp SVG strokes in this order: primary case/form, surrounding marks or numerals, secondary extensions, then annotations and leader lines.
- [ ] Animate blueprint paths with `stroke-dashoffset`, tie the draw-on to scroll, and use a restrained chrome-white glow on black.
- [ ] Morph a blueprint into 3D by aligning the SVG and Three.js object to the exact same center and apparent scale, then crossfading while the traveling light shifts from frontal glow to dimensional rake. Make the drawing visibly become the object rather than performing a generic dissolve.
- [ ] For an assembly scene, begin with named parts fully exploded and map scroll progress directly to `setAssembly(t)` from 0 to 1.
- [ ] Seat parts in clear mechanical beats. Use a tiny damped settle, a synchronized light catch, and no bounce.
- [ ] For a configurator, allow damped user rotation with inertia, transition materials over `0.4–0.6s`, lazy-initialize the scene when opened, and dispose renderer, controls, geometries, materials, textures, and listeners when closed.
- [ ] Keep commerce interaction minimal and visually continuous with the cinematic world; do not let a 3D configurator become a separate bright application style.

### Finish with restraint

- [ ] Add a fixed monochrome film-grain layer at about 4% opacity, update it only 1–2 times per second, and set `pointer-events: none`.
- [ ] Keep bloom, glow, and post-processing subtle. Chrome and crystal highlights may catch, but the entire image must not become soft or neon.
- [ ] Check the scene without post-processing. Composition, modeling, materials, and lighting must still read clearly.
- [ ] Keep any custom cursor optional and restrained: a thin steel aperture ring that contracts over interactive elements without blocking native focus or pointer behavior.
- [ ] Add no new colors, motion vocabulary, decorative overlays, navigation, or copy merely to make the scene feel busier.

### Make it responsive, accessible, and performant

- [ ] Lazy-initialize heavy Three.js scenes as they approach the viewport and pause or reduce rendering while offscreen or when the document is hidden.
- [ ] Target 60fps. Reuse geometry and materials, instance repeated parts such as teeth or particles, cap particle counts, and use one shared render loop when practical.
- [ ] On mobile, simplify the camera, reduce geometry and particles, lower pixel ratio, and reduce expensive lighting or post effects while preserving the object silhouette, focus story, light continuity, and all essential content beats.
- [ ] Dispose every Three.js resource and event listener on unmount or overlay close.
- [ ] Use real headings, visible focus states, readable contrast, keyboard-operable controls, and a focus trap plus Escape-to-close behavior for overlays.
- [ ] Prevent canvas pointer handling from intercepting HTML links, buttons, forms, or controls.
- [ ] Respect `prefers-reduced-motion`: remove blur animation, draw-on, assembly travel, parallax, camera drift, idle rotation, wipes, seal presses, and particle motion.
- [ ] In reduced-motion mode, show the final object state and use soft opacity reveals only; keep all content and interactions available without motion-dependent timing.

### Review before completion

- [ ] Confirm that all 3D geometry is procedural Three.js and that no external model slipped in.
- [ ] Confirm that the scene reads as stylized precision, not photorealism, sci-fi neon, or a generic 3D demo.
- [ ] Confirm that black dominates, steel supports, chrome highlights, and oxblood appears only in the explicitly allowed rare moments.
- [ ] Confirm that serif carries emotion and monospace carries engineering information with no role mixing.
- [ ] Confirm that camera movement is restrained, the focus progression is intentional, and the light feels like one continuous character.
- [ ] Confirm that every transition is slow, damped, and bounce-free.
- [ ] Confirm that desktop, mobile, keyboard, reduced-motion, and scene-disposal behavior all work before considering the component complete.
