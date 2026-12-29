# Universal 3D production pipeline

Use the stages that apply. This is a reviewable sequence, not a rule that every project must finish one stage before exploring the next.

| Stage | Work | Exit check |
|---|---|---|
| 1. Creative direction | Purpose, audience, style, realism target, delivery format and constraints | A concise visual brief exists |
| 2. Reference intelligence | Orthographic/product references, scale, material, environment, motion and provenance | Observations separated from estimates |
| 3. Blockout | Silhouette, proportion, composition, scale, camera and primary lighting | Reads correctly without detail |
| 4. Primary modeling | Main forms, topology strategy, thickness, openings and joins | Shape and structure are credible |
| 5. Detail / sculpt | Secondary forms, bevels, sculpted features and controlled imperfections | Detail supports silhouette and scale |
| 6. Procedural construction | Instancing, scatter, geometry nodes, parametric systems and variation | Seeds/parameters are controllable; repetition is not obvious |
| 7. UV and surface preparation | UV layout, texel density, seams, baking and mesh normals | Texture coverage and bake assumptions verified |
| 8. Materials and texturing | PBR maps, shader layers, decals, wear and surface response | Material reads correctly under neutral light |
| 9. Lighting and environment | Key/fill/rim, practicals, gobo, GI, atmosphere and set dressing | Lighting direction, contact and depth make sense |
| 10. Reflection and optical behavior | Planar/SSR/ray tracing, refraction, transmission, lens behavior | Reflection/refraction limitations are understood |
| 11. Rigging, animation and simulation | Rig, timing, physics, secondary motion, particles and dynamics | Motion is coherent and stable |
| 12. Camera, rendering and finishing | Lens, composition, sampling, render passes, bloom and color grading | Final output matches delivery constraints |
| 13. Quality control and delivery | Visual, technical, performance, export and source checks | Evidence and known limitations are reported |

## How to adapt

- Product visualization: prioritize reference accuracy, bevels, surface finish, controlled studio lighting, reflections and clean camera work.
- Architecture / environment: prioritize scale, spatial composition, believable materials, daylight/artificial lighting, vegetation distribution and atmospheric depth.
- Characters: prioritize anatomy, silhouette, topology/deformation, skin/hair/cloth shading, rig quality and natural motion.
- Motion design: prioritize graphic hierarchy in 3D space, camera choreography, timing, procedural repetition and legibility.
- Game / real-time assets: prioritize budgets, LODs, texture memory, draw calls, shader cost, baked/real-time lighting and target hardware.
- CAD / engineering visualization: preserve units, dimensions, constraints and manufacturing intent; visual polish never substitutes for engineering validation.
- Generative 3D: inspect mesh integrity, scale, topology, UVs, materials, provenance and editability; generated output is a starting point, not verified production geometry.

## Review cadence

Inspect after blockout, primary geometry, UV/material setup, lighting, animation/simulation and final render. If a review fails, return to the responsible stage rather than layering compensating effects downstream.
