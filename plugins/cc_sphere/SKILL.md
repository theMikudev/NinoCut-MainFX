---
name: mainfx-cc-sphere
description: mainfx-cc-sphere usage notes for the NinoCut MainFX suite.
---

# CC Sphere

Use `com.themikudev.mainfx.cc_sphere` to wrap the source layer around a 3D sphere. `radius` 1..400% (100 = diameter equals the shorter layer side), `offset` normalized center [0.5,0.5], `rotation_x`/`rotation_y`/`rotation_z` degrees (Y spins the front right, X tilts the top away, Z rolls clockwise), `render` Full/Outside/Inside (Inside = interior far wall). Light: `light_intensity` 0..400%, `light_color`, `light_height` px (negative = behind), `light_direction` degrees. Shading: `ambient`, `diffuse`, `specular`, `roughness` (opposite of shininess), `metal` (0 = light color, 100 = layer color), `reflective` 0..100% with optional `--effect-input reflection=<image>` (equirectangular world-space map; absent input falls back to the source layer as equirect environment). Options: `internal_shadows` (interior hits only, exit-alpha shadow approximation), `transparency_falloff` (opaque silhouette edges). Single pass, transparent outside the sphere. Presets: classic_globe, spin_180, axial_tilt, chrome, mirror_ball, inside_globe, interior_shadows, matte_rubber, night_side, glass_rim.
