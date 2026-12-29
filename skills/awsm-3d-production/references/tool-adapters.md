# 3D tool and renderer adapters

This is a discovery map, not a support matrix. Product names and feature labels change. Verify installed versions, official documentation, plugins and live bridge schemas before executing.

| Capability | Common implementations (examples) | Verify before use |
|---|---|---|
| Procedural instancing | Blender Geometry Nodes, Houdini SOPs/Copy to Points, Unreal PCG, Unity GPU instancing, Three.js InstancedMesh | Density, transforms, random seed, memory/draw calls, collision |
| PBR authoring | Blender shader nodes, Substance 3D, Unreal/Unity material graphs, MaterialCraft, shader code | Channel semantics, color space, normal convention, export |
| Gobo projection | Projected textures/light cookies, gobos in DCC renderers, light functions | Whether renderer supports projection, shadowing and animation |
| Planar reflection | Planar reflection camera/render target, mirror modifier/scene, renderer-specific planar pass | Clipping, recursion, roughness, transparency and performance |
| Volumetrics | Volume shaders, volumetric fog, participating media, renderer volume systems | Units, density, anisotropy, shadowing and temporal stability |
| Emissive bloom | Compositor glare, post-process bloom, HDR threshold bloom | HDR pipeline, threshold, exposure and alpha behavior |
| Color grading | Color management/view transforms, compositor, LUT, grading wheels/curves | Working space, display transform, delivery color space |
| GI / ray tracing | Path tracing, ray tracing, probes, baked GI, screen-space approximations | Accuracy, noise, hardware and fallback behavior |
| Animation / physics | Native rigs, keyframes, procedural controllers, physics engines and simulation solvers | Units, time step, collision, cache and determinism |

## Example application families

- DCC / modeling: Blender, Maya, 3ds Max, Cinema 4D, Houdini, ZBrush.
- Materials / textures: Substance 3D Painter/Designer, Mari, Quixel workflows, MaterialCraft, TextureCraft.
- CAD / visualization: SolidCraft and other CAD or parametric modelers; preserve dimensions and feature history.
- Game / real-time: Unreal Engine, Unity, Godot and custom engines.
- Web 3D: Three.js, React Three Fiber, Babylon.js and WebGPU-based renderers.
- Generative / assisted 3D: ArtCraft and other tools that generate or modify meshes, textures or scenes.
- Renderers: Cycles, Eevee, V-Ray, Arnold, Redshift, Octane and other render backends.

Do not infer that a tool listed here is installed, connected, licensed or capable of a particular feature. If a capability is absent, explain the closest supported alternative and its fidelity/performance trade-off.
