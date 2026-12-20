# BrushOil

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_brushoil`. Clean-room remake of the publicly documented Boris FX Sapphire 2027 **BrushOil** effect (AutoPaint & HalfTone category, plug-in identifier S_Brush:Oil). No vendor code was used; internal brush rasterization is undocumented, so all formulas are documented clean-room choices.

## Documented Sapphire behavior

- Mimics an oil painting by layering brush strokes of varied sizes and directions (shared S_Brush plug-in; Oil matches Round as its style shape, Chalk matches Sponge).
- **Shape** (default Match To Style): Felt Tip, Splat, Water Color, Stipple, Pencil, Pastel, Sponge, Splodge, Round, Cubes.
- **Max Size** (default 1.5, 0..10), **Size Range** (default 0.01, 0..1), **Angle** (default 60, 0..360), **Vary Angle** (default 20, 0..360), **Contour Alignment** (default 0.5, 0..1).
- **Layers** (default 3, 1..5), **Density** (default 80, 1..100), **Rel X Density** (default 1), **Rel Y Density** (default 0.8), **Vary Position** (default 1, 0..10).
- **Roughness** (default 0.5, 0..10): intensity of highlights on the paint (thicker paint). **Intensity** (default 1, 0..10): scales saturation of brush opacity, growing the brush perimeter. **Deterioration** (default 0, 0..10): shadows from roughness, like cracking/peeling paint.
- **Contrast** (default 0.05), **Smooth Colors** (default 0.08, 0..1), **Use Source Color** (default 0.8, 0..1), **Paint Color** (default #ffffff), **Bg Opacity** (default 1, 0..1), **Seed** (default 0.123).
- Optional **Matte** (Matte Use Luma/Alpha, Invert Matte): applied to the source before brushes are generated; monochrome mattes pick source areas, colour mattes tint brush colours.

## NinoCut clean-room math

- **Brush scale.** `px = clamp(Max Size * 0.02 * min(width,height), 0.5, 256)`; per-layer radius `rad = max(px * (1 - Size Range * l/Layers) * (0.85 + 0.3*h3) * (1 + 0.04*Intensity), 0.35)`. Intensity therefore grows the perimeter (up to +40% at 10).
- **Lattice.** Each layer offsets its lattice by `l * (1.37, 2.11)` cells; spacing `spx = max(px * (1.25 - 0.6*Density) / RelXDensity, 0.75)`, `spy` likewise with Rel Y Density. Cell hashes give jitter (Vary Position, clamped to 2 cells), centre and rotation.
- **Direction.** `Angle` vector interpolated with the contour tangent `(-gy, gx)/|g|` by Contour Alignment (forward luminance gradient, 2 shared nearest taps), then rotated by up to +/- Vary Angle/2.
- **Shape coverage.** Stroke-local coordinates normalized by radius feed `bo_covf`; Match To Style resolves to Round (soft oval) for Oil.
- **Roughness highlight.** A per-pixel grain hash `g` drives a dab-centre highlight `pow(clamp(1 - 0.75*hypot(u,v)), 2) * Roughness * 0.12 * (g - 0.3)`, added warm (1.0, 0.96, 0.86).
- **Deterioration.** A thresholded coarse grain mask (`threshold = clamp(10*Deterioration, 0, 0.85)` via 0.12*Deterioration, sampled at 0.45 px cells) darkens brush colour by up to 45% and cuts coverage by up to 60% where cracks appear; 0 disables the hash lookup entirely.
- **Intensity & opacity.** Per-brush opacity `clamp(0.45 + 0.25*Intensity + 0.3*h3, 0, 1)`; source colour additionally scales alpha by sampled source alpha.
- **Colour and compositing.** One colour tap per layer at the dab centre (nearest when Smooth Colors <= 0.0005, else bilinear). Colour = `mix(Paint Color, straight source * matte, Use Source Color)`, contrast `(c - 0.5)*(1 + Contrast) + 0.5`. Brushes composite premultiplied "over" the background (source * Bg Opacity). Matte Luma uses straight matte RGB as per-channel scales; Alpha uses matte alpha; missing matte leaves colours unscaled.

## Parameters

| Name | Type | Default | Range / Options |
| --- | --- | --- | --- |
| shape | enum | Match To Style | Match To Style, Felt Tip, Splat, Water Color, Stipple, Pencil, Pastel, Sponge, Splodge, Round, Cubes |
| max_size | float | 1.5 | 0..10 |
| size_range | float | 0.01 | 0..1 |
| angle / vary_angle | float | 60 / 20 | 0..360 deg |
| contour_alignment | float | 0.5 | 0..1 |
| layers | int | 3 | 1..5 |
| density | float | 80 | 1..100 |
| rel_x_density / rel_y_density | float | 1 / 0.8 | 0..4 |
| vary_position | float | 1 | 0..10 |
| contrast | float | 0.05 | 0..10 |
| roughness | float | 0.5 | 0..10 |
| intensity | float | 1 | 0..10 |
| deterioration | float | 0 | 0..10 |
| smooth_colors | float | 0.08 | 0..1 |
| use_source_color | float | 0.8 | 0..1 |
| paint_color | color | #ffffff | |
| bg_opacity | float | 1 | 0..1 |
| seed | float | 0.123 | 0..9999 |
| use_matte / matte_use / matte_invert | bool/enum/bool | off / Luma / off | |

## Presets

`oil_default`, `thick_impasto`, `cracked_peel`, `broad_contour`, `pastel_comet`, `gold_mono_oil`, `cubes_mosaic`.

## Clean-room approximations and fuel

- Sapphire's real brush splatting, normal-map lighting and paint relief are undocumented; NinoCut uses analytic hashed dabs, a grain-driven highlight (Roughness) and a thresholded grain crack mask (Deterioration) instead of a height-field lighting model. Shape coverage, size normalization and matte channel scaling are clean-room choices.
- Smooth Colors only switches nearest vs bilinear colour taps; there is no separate palette-blur pass.
- Taps: 2 shared gradient taps + 1 colour tap per layer (3 layers = 5 taps, 5 layers = 7 taps) + up to 3 matte reads when Use Matte is on. Early-outs skip work when Max Size is 0 or when pixel, background and source-only colour are all transparent.
- Inputs: implicit `source`; optional `matte` (matte role). Output: premultiplied RGBA8, same dimensions.
