# Cross-application 3D technique catalog

Select methods by need. The presence of a technique in this catalog does not mean the active application supports it natively.

## Procedural geometry and scene construction

- Procedural instancing / GPU instancing: repeated objects with shared geometry/material where supported.
- Geometry nodes / node-based procedural modeling: parameterized, reusable geometry systems.
- Scatter systems: vegetation, rocks, debris, crowds and surface distribution; control density, slope, scale, rotation and collision.
- Procedural terrain, erosion, splines, roads, cables, pipes, parametric architecture and rule-based assemblies.
- Vertex displacement, tessellation or subdivision where target renderer and budgets justify it.
- LOD, impostors, mesh simplification, frustum/occlusion culling and texture streaming for real-time scenes.

## Modeling, sculpting and topology

- Hard-surface modeling: clean primary forms, supporting loops, bevels, booleans with cleanup, weighted normals and meaningful thickness.
- Organic sculpting: primary/secondary/tertiary forms, anatomy, deformation zones and silhouette checks.
- Retopology, subdivision strategy, UV unwrap, texel-density planning, normal/tangent validation and mesh cleanup.
- Use non-destructive modifiers/feature history where practical. Keep parametric controls named and understandable.

## PBR materials and texture workflows

- Base color/albedo, metallic, roughness, normal, height/displacement, ambient occlusion and opacity/transmission maps.
- Correct color-space handling: color textures are generally color-managed; normal, roughness, metallic and other data maps must not be treated as display color.
- Layered materials, masks, decals, triplanar mapping, procedural noise at real-world scale, parallax and subsurface scattering.
- Verify UV seams, texture repetition, texel density, bake cages, normal convention, channel packing and export/import round trips.
- Model actual coating/substrate layering. Avoid random noise and uniform grunge as substitutes for material logic.

## Lighting, gobo and atmosphere

- Key/fill/rim and practical lights; area-light size controls shadow softness.
- Gobo / cookie projection: windows, foliage, blinds, architectural breakup and motivated patterns. Align projection with light direction, surface geometry and narrative motivation.
- HDRI/environment lighting, global illumination, bounce, contact shadows, light linking and IES photometric profiles when supported.
- Volumetric lighting, god rays, fog and atmospheric scattering require plausible medium density, scale and light interaction. Avoid visible beams without a medium.
- Caustics and physically based shadow/refraction methods only where the renderer supports them and the shot benefits.

## Reflections and optical effects

- Planar reflections are useful for mirrors, floors and water planes but may require extra render passes, clipping, recursion control and performance budget.
- Screen-space reflections are view-dependent and can miss off-screen or occluded information; use probes/environment maps or ray tracing where suitable.
- Ray-traced reflections, reflection probes/cubemaps, Fresnel response, refraction, transmission and physically plausible IOR.
- Depth of field, motion blur, lens distortion, chromatic aberration and anamorphic artifacts should be lens-motivated and restrained.

## Emission and post-processing

- Emissive surfaces provide radiance; bloom/glare is a separate post-process and should respond to highlight thresholds.
- Tone mapping and color management precede creative grading. ACES is one possible pipeline, not a universal default; match the renderer/view transform and delivery color space.
- LUTs, curves, exposure, contrast, white balance, saturation, film grain, halation, vignette and lens flare.
- Use temporal effects carefully in animation: flicker, ghosting, denoising instability and frame-to-frame color shifts must be checked.

## Animation and simulation

- Rigging, IK/FK, skinning, blend shapes, mocap cleanup and deformation validation.
- Rigid/soft body, cloth, fluids, particles, hair/fur, wind, crowds and destruction.
- Procedural animation, secondary motion, constraints, dynamics and camera motion. Motion needs believable mass, inertia, collision, timing and easing.
- Cache simulations where appropriate; verify determinism, cache range, scale and render consistency.

## Rendering architecture

- Rasterization, forward/deferred rendering, path tracing, ray tracing and hybrid approaches.
- Sampling, denoising, temporal anti-aliasing, shadow maps/cascades, GI, render passes/AOVs and compositing.
- Choose based on required fidelity, interactivity, target hardware, iteration time and delivery. No single renderer is best for every scene.
