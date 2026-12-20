# BrushChalk

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_brushchalk`. Clean-room remake of the publicly documented Boris FX Sapphire 2027 **BrushChalk** effect (AutoPaint & HalfTone category, plug-in identifier S_Brush:Chalk). No vendor code was used; internal brush rasterization is undocumented, so all formulas are documented clean-room choices.

## Documented Sapphire behavior

- Mimics a chalk drawing by stacking brush strokes of varied sizes and directions (part of the shared S_Brush plug-in; Chalk matches Sponge as its style shape, Oil matches Round).
- **Shape** (default Match To Style): Felt Tip, Splat, Water Color, Stipple, Pencil, Pastel, Sponge, Splodge, Round, Cubes.
- **Max Size** (default 1.5, 0..10), **Size Range** (default 0.01, 0..1), **Angle** (default 60, 0..360), **Vary Angle** (default 20, 0..360), **Contour Alignment** (default 0.5, 0..1).
- **Layers** (default 3, 1..5), **Density** (default 80, 1..100), **Rel X Density** (default 1), **Rel Y Density** (default 0.8), **Vary Position** (default 1, 0..10).
- **Contrast** (default 0.05), **Chalkiness** (default 0.6, 0..1), **Blending** (default 0.6, 0..1), **Smooth Colors** (default 0.08, 0..1), **Use Source Color** (default 0.8, 0..1), **Paint Color** (default #ffffff), **Bg Opacity** (default 1, 0..1), **Seed** (default 0.123).
- Optional **Matte** (Matte Use Luma/Alpha, Invert Matte): applies to the source before brushes are generated; monochrome mattes pick source areas, colour mattes tint brush colours.

## NinoCut clean-room math

- **Brush scale.** `px = clamp(Max Size * 0.02 * min(width,height), 0.5, 256)`; per-layer dab radius `rad = max(px * (1 - Size Range * l/Layers) * (0.85 + 0.3*h3), 0.35)`.
- **Lattice.** Each layer offsets its lattice by `l * (1.37, 2.11)` cells; spacing `spx = max(px * (1.25 - 0.6*Density) / RelXDensity, 0.75)`, `spy` likewise with Rel Y Density. Hashes per cell give position jitter (Vary Position, clamped to 2 cells), centre, radius factor and rotation factor.
- **Direction.** `Angle` is a base vector; `Contour Alignment` interpolates it with the source contour tangent `(-gy, gx)/|g|` computed from a forward luminance gradient (2 shared nearest taps); `Vary Angle` rotates the result by up to +/- Vary Angle/2.
- **Shape coverage.** The dab transforms the pixel offset into stroke-local coordinates normalized by radius; `bc_covf` returns 0..1 coverage for each of the 10 shapes plus Match To Style (Sponge for Chalk). Sponge/Stipple/Splat/Water Color use deterministic hash grain/holes.
- **Chalkiness.** Adds ±0.225 normalized-coordinate edge raggedness from a per-pixel grain hash and multiplies coverage by a smoothstep grain threshold, moving from a smooth stroke (0) to sparse coarse chalk (1).
- **Colour and compositing.** One colour tap per layer at the dab centre: nearest when Smooth Colors <= 0.0005, bilinear above. Colour = `mix(Paint Color, straight source * matte, Use Source Color)`, then contrast `(c - 0.5)*(1 + Contrast) + 0.5`. Per-brush opacity = `mix(1, 0.3 + 0.55*h3, Blending)`; brush alpha additionally scales by sampled source alpha when using source colour. Brushes composite premultiplied "over" the background (source * Bg Opacity). Matte Luma uses straight matte RGB as per-channel scales (a monochrome matte scales like luma; a colour matte tints); Alpha uses matte alpha. Missing matte with Use Matte on leaves colours unscaled.

## Parameters

| Name | Type | Default | Range / Options |
| --- | --- | --- | --- |
| shape | enum | Match To Style | Match To Style, Felt Tip, Splat, Water Color, Stipple, Pencil, Pastel, Sponge, Splodge, Round, Cubes |
| max_size | float | 1.5 | 0..10 |
| size_range | float | 0.01 | 0..1 |
| angle | float | 60 | 0..360 deg |
| vary_angle | float | 20 | 0..360 deg |
| contour_alignment | float | 0.5 | 0..1 |
| layers | int | 3 | 1..5 |
| density | float | 80 | 1..100 |
| rel_x_density / rel_y_density | float | 1 / 0.8 | 0..4 |
| vary_position | float | 1 | 0..10 |
| contrast | float | 0.05 | 0..10 |
| chalkiness | float | 0.6 | 0..1 |
| blending | float | 0.6 | 0..1 |
| smooth_colors | float | 0.08 | 0..1 |
| use_source_color | float | 0.8 | 0..1 |
| paint_color | color | #ffffff | |
| bg_opacity | float | 1 | 0..1 |
| seed | float | 0.123 | 0..9999 |
| use_matte / matte_use / matte_invert | bool/enum/bool | off / Luma / off | |

## Presets

`chalk_default`, `soft_pastel`, `dry_sponge`, `stipple_layers`, `pencil_sketch`, `white_darkboard`, `cubes_collage`.

## Clean-room approximations and fuel

- Sapphire's true brush-splatting renderer, shape bitmaps and S_Brush lighting are undocumented; NinoCut evaluates one hashed dab per layer per pixel with analytic shape coverage, not a geometric multi-pixel splat. Shape coverage, size normalization and matte channel scaling are clean-room choices.
- Smooth Colors only selects nearest vs bilinear colour taps plus the matte; there is no separate palette-blur pass.
- Taps: 2 shared gradient taps + 1 colour tap per layer (3 layers = 5 taps, 5 layers = 7 taps) + up to 3 matte reads when Use Matte is on. Early-outs skip work when Max Size is 0 or when the pixel and background are fully transparent with source-only colours.
- Inputs: implicit `source`; optional `matte` (matte role). Output: premultiplied RGBA8, same dimensions.
