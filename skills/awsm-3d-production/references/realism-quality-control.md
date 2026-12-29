# Photorealism and 3D quality control

Photorealism is a result of coherent evidence across geometry, scale, materials, lighting, optics, motion and camera—not a preset or a pile of effects.

## 1. Reference and scale

- Compare silhouette and proportions against reference views.
- Establish real-world units or an explicit scene scale.
- Check object thickness, edge radius, contact, gravity and plausible clearances.
- Identify what is measured, inferred or stylized.

## 2. Geometry

- Inspect silhouette at hero and thumbnail size.
- Look for floating/intersecting parts, holes, non-manifold regions, flipped normals, pinching, shading artifacts and implausible bevels.
- Check topology where deformation, subdivision, fabrication or export requires it.
- Add imperfections only at a scale appropriate to the object and camera distance.

## 3. Materials

- Judge materials under neutral, broad lighting before a dramatic look.
- Verify PBR channel semantics, texture color space, UV seams, normal direction, roughness range and metallic assignment.
- Vary roughness and wear by use, exposure, handling and material layering—not uniform random noise.
- Confirm scale of pores, grain, scratches, fingerprints, dust and coating thickness.
- Test transparent/transmissive materials for sorting, IOR, thickness and render limitations.

## 4. Lighting and reflections

- Identify motivated sources and direction. Balance key, fill, rim and practicals.
- Gobo patterns must be motivated, correctly projected and consistent with the source.
- Check contact shadows, bounce, highlight roll-off and reflected environment.
- Planar/SSR/ray-traced reflection limitations must be inspected at camera edges and around occlusion.
- Volumetrics need plausible density and depth; prevent flat fog overlays and clipped god rays.
- Avoid overexposed bloom that erases geometry or material response.

## 5. Camera and composition

- Validate focal length, perspective, horizon, framing, scale cues and depth hierarchy.
- Use depth of field and motion blur only when consistent with lens, aperture, shutter and shot intent.
- Avoid extreme wide-angle distortion unless deliberate.
- Inspect the final composition at the actual delivery aspect ratio and size.

## 6. Animation and simulation

- Check acceleration, deceleration, inertia, contact, collision, secondary motion and loop continuity.
- Inspect simulation caches, frame ranges, jitter, intersections and temporal stability.
- Ensure shadows, reflections, particles and volumetrics do not flicker between frames.

## 7. Render and delivery

- Verify renderer, color management, output color space, resolution, frame rate and alpha requirements.
- Inspect noise, fireflies, denoising artifacts, aliasing, banding, shadow acne, light leaks and render-pass consistency.
- Check performance budgets, memory, draw calls, texture sizes and load time for real-time delivery.
- Reopen/import exported assets in the intended consumer where possible. Confirm scale, axis, pivot, normals, UVs, materials, animation and file size.
- Preserve source files and state exactly what was tested.

## Quality gate

Mark each area PASS, NEEDS WORK or NOT APPLICABLE, with evidence:
- Reference fidelity and scale
- Silhouette and geometry integrity
- Material and texture correctness
- Lighting, shadows and reflections
- Camera and composition
- Animation/simulation stability
- Render/color/output correctness
- Performance and export integrity

Never label a result photorealistic solely because it has bloom, volumetrics, DOF, grain or cinematic grading.
