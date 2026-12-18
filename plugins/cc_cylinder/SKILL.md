---
name: mainfx-cc-cylinder
description: mainfx-cc-cylinder usage notes for the NinoCut MainFX suite.
---

# CC Cylinder

Use `com.themikudev.mainfx.cc_cylinder` to wrap the source layer around a 3D cylinder. `radius` is a percent of the circumference-equals-width radius (100 = W/(2*pi)); `position_x`/`position_y`/`position_z` move the cylinder in layer pixels (positive Z is farther away); `rotation_x`/`rotation_y`/`rotation_z` rotate it in degrees (Y spins the front toward the right, X tilts the top away, Z rolls clockwise). `render` = Full, Outside or Inside (Outside/Inside split front and interior back wall for compositing). Light: `light_intensity` 0..400%, `light_color`, `light_height` px (negative = behind), `light_direction` degrees (-135 = upper-left). Shading: `ambient`, `diffuse`, `specular`, `roughness` (opposite of shininess), `metal` (0 = light-colored specular, 100 = layer-colored). Single pass, transparent outside the cylinder, no caps; presets: classic_cylinder, spin_90, three_quarter, inside_back, outside_only, polished_metal, matte_wrap, rim_backlight, wide_zoom.
