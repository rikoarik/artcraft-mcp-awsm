---
name: awsm-3d-production
description: Universal, software-agnostic 3D production guidance for modeling, procedural workflows, PBR, texturing, lighting, reflections, animation, cinematography, rendering and photoreal quality control. Use for any 3D task across DCC apps, CAD-adjacent visualization, game engines, renderers and generative 3D tools.
---

# Universal 3D production

This skill is capability-first, not application-first. It applies to Blender, Maya, 3ds Max, Cinema 4D, Houdini, ZBrush, Substance 3D, Unreal Engine, Unity, Three.js, React Three Fiber, Babylon.js, ArtCraft, SolidCraft, MaterialCraft, TextureCraft and other current or future tools. The list is illustrative, not a compatibility claim.

## Non-negotiable operating rules

1. Identify the requested artifact and the active toolchain before acting. A 3D model, material graph, texture set, CAD drawing, rendered image, animation and interactive web scene are different deliverables.
2. Discover actual application, renderer, plugin and bridge capabilities from installed tools, official documentation or the live provider schema. Never invent commands, node names, parameters, file formats or feature support.
3. Keep the native editable source. Treat interchange exports and rendered previews as separate deliverables.
4. Choose techniques based on visual and functional requirements, hardware, time, licensing and target platform. Do not enable every effect by default.
5. Use references for important real-world forms and materials. Distinguish measured facts, visual observations and estimates. Ask only when missing information affects function, fit, safety or factual accuracy.
6. Work iteratively: blockout, inspect, refine, inspect again. A successful tool response is not proof of visual correctness.
7. Never claim photorealism, physical accuracy, export fidelity or successful rendering without corresponding evidence.

## Production workflow

Use the 13-stage pipeline in `references/production-pipeline.md` as a planning framework, not a rigid waterfall. Lighting, camera, materials and geometry are expected to iterate. For simple tasks, collapse stages; for complex hero assets, expand them. Preserve explicit user constraints and do not manufacture extra deliverables.

## Technical coverage

Use `references/technique-catalog.md` to select relevant methods across:
- Procedural geometry, instancing, scattering, terrain, geometry nodes, splines, LOD and optimization.
- PBR materials, texture authoring, UVs, triplanar mapping, decals, displacement, SSS and layered shaders.
- Gobo/light-cookie projection, area lights, HDRI, GI, volumetrics, atmospheric scattering, caustics and shadow refinement.
- Planar, screen-space, environment and ray-traced reflections; refraction, transmission and Fresnel response.
- Emissive bloom, glare, tone mapping, LUTs, color management, grading, grain, halation and compositing.
- Rigging, procedural motion, rigid/soft body, cloth, fluid, particles, hair, crowds and destruction.
- Cinematography, lenses, exposure, focus, camera choreography and rendering architecture.

## Tool and renderer adapters

Adapters are capability maps, not hard dependencies. Use `references/tool-adapters.md` to translate intent into a candidate workflow, then verify the exact feature in the active version. Prefer native workflows when they preserve editability. When a requested feature is unavailable, offer a technically honest alternative and explain its trade-offs.

## Photorealism and quality gates

Use `references/realism-quality-control.md` at every major review. Do not use post-processing to conceal weak geometry, incorrect scale, implausible materials or poor lighting. Check silhouette and proportions before micro-detail; validate materials under neutral light before cinematic lighting; inspect final output at delivery resolution and on the target device.

## Completion report

State the artifact and native source, active application/version and renderer when known, techniques actually used, validation performed, preview/export locations, performance constraints and unresolved limitations. Clearly separate completed, inspected, estimated and unverified work.
