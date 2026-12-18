---
name: mainfx-shatter
description: mainfx-shatter usage notes for the NinoCut MainFX suite.
---

# Shatter

Use com.themikudev.mainfx.shatter to explode a layer into extruded 3D pieces with forces, gravity, tumbling, lighting, textures and camera control.

- Main controls: pattern (Blocks | Bricks | Diamonds | Shards | Custom Map), repetitions, direction, origin, extrusion_depth, white_tiles_fixed. Strength is px/s at a 100-px cell reference (internal speed = Strength * cellSize / 100).
- Forces: force1_position/depth/radius/strength and force2_position/depth/radius/strength (radius 0 disables; negative strength pulls inward).
- Timing: shatter_threshold (0% never, 100% all contacted pieces) with optional gradient_layer input and invert_gradient.
- Physics: rotation_speed, tumble_axis (Free|None|X|Y|Z|XY|XZ|YZ), randomness, viscosity, mass_variance, gravity, gravity_direction, gravity_inclination.
- Textures: front_mode/side_mode/back_mode (Color | Layer | Tinted Layer | + Opacity variants) with front_layer/side_layer/back_layer inputs (unconnected falls back to source), per-face color and opacity.
- Lighting and camera: light_type, light_intensity/color/position/depth, ambient_light, diffuse_reflection, specular_reflection, highlight_sharpness; camera_system (Default | Camera Position | Corner Pins), x/y/z_rotation, x/y_position, z_position, focal_length, transform_order, corner pin vec2s, auto_focal_length, focal_length_corner_pins.
- Inputs: optional custom_map (alpha/class shapes, white fixed), gradient_layer (timing), front_layer, side_layer, back_layer. Pass them with --effect-input name=path.png.
- Views: Rendered (default) or Wireframe / Wireframe Front View (+ Forces) for setup previews. Render selects Whole scene, Layer remainder or Pieces only.
- Presets: explosion, center_blast, brick_fall, two_forces, glass_shatter, timed_reveal, wireframe_preview.
- Clean-room note: age = time + 0.12 s so frame 0 already displays the blast; animate force radius/threshold/strength or set them to 0 to delay.
