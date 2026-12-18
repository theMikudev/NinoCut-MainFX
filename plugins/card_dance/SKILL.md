---
name: mainfx-card-dance
description: mainfx-card-dance usage notes for the NinoCut MainFX suite.
---

# Card Dance

Use `com.themikudev.mainfx.card_dance` to split the source into a Rows x Columns grid of 2D cards and drive each card's Position X/Y/Z, Rotation X/Y/Z and Scale X/Y from gradient control layers, with 3D lighting and an optional Back Layer.

## Inputs

- `gradient1` / `gradient2` (`--effect-input gradient1=<png>`, optional): control maps sampled at each card center. White = +1, 50% gray = 0, black = -1. Absent reads as 0.
- `back` (`--effect-input back=<png>`, optional): imagery on card backs; absent/transparent falls back to source.
- Pre-size extra inputs to the layer.

## Controls and formulas

- `rows_columns`: Independent or Columns Follows Rows (`columns` ignored then). `rows`, `columns` 1..1000 (defaults 10).
- For each property: `value = source_value * multiplier + offset`, source is None, Intensity/Red/Green/Blue 1 or 2. Position units are fractions of source width (X/Z) or height (Y); rotation is degrees; scale offset 1.0 = 100%.
- `rotation_order` (XYZ..ZYX) orders multi-axis card rotations; `transformation_order` orders Scale/Rotate/Position application.
- `camera_system`: Effect's Camera Position (camera_x/y/z_rotation, camera_x/y_position, camera_z_position default 1000, camera_focal_length default 1000 where smaller zooms in, camera_transform_order), Effect's Corner Pins (upper_left/right, lower_left/right corners, auto_focal_length, focal_length), or Default Composition Camera. Camera Position effective focal = 1e6 / camera_focal_length.
- Lighting: light_type (Distant Source, Point Source, First Comp Light -> Point Source controls), light_intensity, light_color, light_position [0.5,0.5], light_depth 500 (negative = behind layer), ambient_light (1 with others 0 = fully lit), diffuse_reflection, specular_reflection, highlight_sharpness. Default specular is 0 to keep the default render neutral.
- Output premultiplied RGBA8, same dimensions. No card hit = transparent; gaps appear when cards rotate/scale away. Candidate search is capped to the 3x3 neighboring cells; keep position offsets within ~1 cell of home for exact coverage.

## Presets

- `pin_wave`: extruded pin-sculpture Z displacement (position_z_multiplier 0.35) plus X tilt (25 deg/unit) from gradient1, closer camera (Z 700) and directional point light.
- `x_tilt_wave`: X Rotation driven 90 deg/unit from gradient1; top row tilts back, bottom forward.
- `scatter_tiles`: gradient1 drives Z position and Z rotation, gradient2 drives X/Y scale; perspective camera.
- `dramatic_tilt`: tilted effect camera, X tilt and Z lift from gradient1, angled light.
- `corner_perspective`: Corner Pins camera with Auto Focal Length, Y rotation and Z lift from gradient1.
- `point_shadow_dance`: Columns Follows Rows 14, Y/Z rotation and Z displacement from both gradients, warm point light.

## Tips

- Animate `position_z_multiplier` or `rotation_x_multiplier` with ease keyframes for wave animations.
- Rotate cards past 90 degrees (e.g. rotation_y_multiplier > 100) and supply `back` to show card backs.
- Use `ambient_light` 0.2-0.4 with a low `light_depth` and `specular_reflection` 0.4-0.8 for readable 3D highlights.
- Grayscale gradient layers give the most predictable Intensity values.
