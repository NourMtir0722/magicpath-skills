# Trigger command

`/lightening`

# Short description

Give any selected Three.js or React Three Fiber component a cinematic, high-contrast lighting treatment with stronger presence—without redesigning the component itself.

# Instructions

- [ ] Target the selected or explicitly named 3D component. If there is no identifiable Three.js component, ask the user which component to light before editing.
- [ ] Treat this as a non-destructive lighting grade, like a Lightroom preset for a 3D scene. Preserve the component's concept, geometry, models, textures, labels, composition, camera framing, animation, controls, interactions, layout, and responsive behavior.
- [ ] Do not add, remove, reshape, reposition, or rescale subject objects. Do not replace materials merely to make the lights work. Limit edits to the renderer's color pipeline, scene or canvas background, lights, shadows, atmospheric lighting, and restrained post-processing.
- [ ] Read the component and its local dependencies before editing. Identify whether it uses vanilla Three.js or React Three Fiber, then locate the renderer/canvas, scene, camera, existing lights, environment map, materials, shadow settings, and post-processing stack.
- [ ] Capture the existing visual baseline. Note the subject's silhouette, dominant material colors, brightest surface, darkest surface, background value, and current frame-rate or obvious performance constraints.
- [ ] Reuse the component's current Three.js abstraction and installed packages. Do not migrate frameworks or introduce a new lighting library when the existing stack can produce the result.
- [ ] Build one coherent cinematic rig from this reference vocabulary: hard architectural sunlight, deep negative space, warm red/orange horizon glow, cool blue overhead shafts, cyan edge separation, glossy white specular glints, and long intentional shadows.
- [ ] Use the references as a visual system, not as a demand to apply every effect at full strength. Establish a clear hierarchy with one dominant lighting idea and let the other cues support it.
- [ ] Default to a balanced hybrid look when the user gives no mood: a deep navy-black background, a warm shaped key from above or the side, a subtle ember-red back glow near the horizon or floor, a cool blue rim or overhead haze, and one controlled white highlight on the subject.
- [ ] Adapt the balance to the subject. Favor warm cream and terracotta light for pale, natural, matte, or architectural scenes; favor ember red with blue-white edge light for dark, metallic, glass, glossy, or product-like subjects.
- [ ] Change the background first to create contrast. Prefer near-black navy, oxblood, charcoal, or a restrained cinematic gradient over flat pure black. Keep the region behind the subject's silhouette different enough in hue or value that every important edge remains readable.
- [ ] Keep the background subordinate. A halo or gradient may frame the subject, but the visual peak must remain on the subject unless a visible light source is intentionally part of the scene.
- [ ] Configure a correct color pipeline before raising intensities. Use sRGB output and ACES filmic tone mapping when compatible with the installed Three.js version; preserve any already-correct project-wide color management.
- [ ] Begin exposure near neutral and tune it only after the lights are placed. As a starting range, try `toneMappingExposure` around `0.9–1.25`; choose the final value by visual inspection, not by blindly keeping the number.
- [ ] Add or refine one hero key light. Use a directional light for broad sun-like cuts or a spotlight for a controlled pool. Place it above and 30–60 degrees off-axis so it reveals form, produces an intentional shadow, and avoids flat front lighting.
- [ ] Shape the key instead of washing the whole scene. Use angle, penumbra, distance, decay, shadow framing, or an existing light texture/gobo to create a diagonal beam, window-like slice, or focused pool when appropriate.
- [ ] Add a low-intensity fill only when essential surface information disappears. Keep it neutral or slightly cool and clearly weaker than the key. Never solve darkness with a strong white ambient light.
- [ ] Add one backlight or rim light on the side opposite the key. Use warm red/orange for ember depth or cool cyan/blue for nocturnal separation. Aim it so it traces selected contours rather than outlining the entire object uniformly.
- [ ] Preserve black and dark materials as black while revealing their form with edge light, narrow highlights, and background contrast. Do not turn them gray by increasing ambient brightness.
- [ ] Preserve pale materials and bright textures without clipping. Let them carry warm sunlight and soft shadow gradients while retaining visible surface detail.
- [ ] For glass, crystal, polished metal, or glossy surfaces, place narrow lights that generate deliberate specular streaks along important edges. Keep the highlight small enough that the object retains its color and structure.
- [ ] For matte or rough surfaces, use a broader source and grazing light to reveal texture. Avoid excessive bloom, which makes rough materials look plastic.
- [ ] Enable `castShadow` and `receiveShadow` only where they improve grounding and depth. Use one primary shadow-casting light by default; add another only when the result clearly justifies the rendering cost.
- [ ] Tune shadow bias or normal bias to remove acne and peter-panning. Use soft but legible edges: harder for architectural sun, softer for product lighting. Start around 1024 px shadow maps on constrained/mobile scenes and 2048 px for a desktop hero when performance allows.
- [ ] If the subject floats unintentionally, reuse the existing floor or add only an invisible/neutral shadow receiver such as `ShadowMaterial`. Do not introduce a visible pedestal, set, or prop that redesigns the composition.
- [ ] Add volumetric depth only when it strengthens the scene. Use a subtle overhead shaft, spotlight cone, fog, or lightweight shader that follows an actual light direction; keep the subject clearer than the atmosphere.
- [ ] Use cool blue volumetrics in dark scenes and warm cream rays in daylight scenes. Keep density low enough that the effect reads as suspended light, not opaque smoke.
- [ ] Add bloom only to genuinely bright highlights, emissive accents, or the core of a beam. Prefer a high threshold and modest strength so ordinary surfaces and text remain crisp; a useful starting point is threshold `0.8–1.0`, strength `0.15–0.45`, then tune visually.
- [ ] Add a star-like lens glint only when a tiny, intense specular highlight or visible light source motivates it. Use at most one hero glint, keep its streaks thin, and remove it if it feels pasted onto the screen.
- [ ] If color grading or vignette already exists, refine it rather than stacking duplicate passes. Keep vignette and grain barely perceptible; never use them to hide weak lighting.
- [ ] Avoid broad ambient wash, multiple equal-strength lights, rainbow palettes, neon on every edge, heavy fog, crushed blacks, clipped whites, excessive saturation, global blur, or bloom covering the subject.
- [ ] Avoid lighting that follows the camera unless the component already uses that behavior. The rig should feel anchored in the scene so object motion reveals changing form and reflections.
- [ ] Keep labels, UI, and accessibility unaffected. Post-processing must not blur text, reduce interface contrast, block pointer events, or alter keyboard behavior.
- [ ] Keep the implementation responsive. Re-evaluate light positions, shadow camera bounds, volumetric scale, background gradients, and effect resolution at the component's supported viewport sizes.
- [ ] Protect performance. Cap pixel ratio appropriately, minimize shadow-casting lights, reuse geometries/materials, dispose new Three.js resources, and avoid per-frame allocations. Prefer a simpler rig that holds frame-rate over a more elaborate effect.
- [ ] Render and inspect the result after each major pass: background and color pipeline, key light, rim/backlight, shadows, then atmosphere/post-processing. Adjust one layer at a time so the source of every improvement or artifact is clear.
- [ ] Verify the final result against this visual checklist: the subject has an immediate silhouette; the background creates strong separation; one light clearly leads; warm and cool colors feel intentional; dark areas retain selected detail; highlights are controlled; shadows add depth; volumetrics remain subtle; and the original design is unchanged.
- [ ] Compare before and after. If the lighting changes the perceived shape, hides essential content, alters the intended material identity, or competes with the component's motion, reduce the effect until it reads as presence—not redesign.
- [ ] Finish by summarizing only the lighting-layer changes: background, key/fill/rim arrangement, color pipeline, shadows, atmospheric effects, post-processing, and any performance safeguards. Explicitly confirm that geometry, camera composition, materials, animation, and interaction were preserved.
