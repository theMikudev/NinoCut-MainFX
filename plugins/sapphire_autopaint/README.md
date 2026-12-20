# AutoPaint

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_autopaint`. Clean-room remake of the publicly documented Boris FX Sapphire 2027 **AutoPaint** effect (AutoPaint & HalfTone category, plug-in identifier S_AutoPaint). No vendor code was used; because Boris FX does not publish the internal brush algorithm, all formulas below are documented clean-room choices.

## Documented Sapphire behavior

- Creates a paint-brushed copy of the source clip.
- **Style** (default Van Gogh): Van Gogh aligns stroke directions with image edges; Hairy Paint draws strokes perpendicular to edges; Pointalize draws cellular, non-directional pointy dabs.
- **Frequency** (default 50, range >= 0.1): density of strokes; higher = smaller strokes.
- **Stroke Length** (default 2): stroke length along the edge direction; negative values switch between Van Gogh and Hairy Paint.
- **Stroke Align** (default 0.2, >= 0): higher values make nearby strokes more parallel/aligned to a common direction.
- **Smooth Colors** (default 0, >= 0): smooths source colours so nearby strokes agree.
- **Seed** (default 0), **Jitter Frames** (default 0): repeatable randomization; Jitter Frames 1 re-randomizes strokes every frame, 2 every second frame, etc.
- **Sharpen** (default 1), **Sharpen Width** (default 0.1): post-process sharpening relative to stroke size.
- **Mix With Source** (default 0, 0..1): 0 = painted result, 1 = original source.
- Optional **Mask** (Mask Use Luma/Alpha, Blur Mask default 0.05, Invert Mask): white areas show the result, black areas the source.

## NinoCut clean-room math

- **Brush lattice.** Spacing in pixels `sp = clamp(min(width,height) * 0.9 / (Frequency + 8), 1, 96)`; higher Frequency shrinks the cell. Each pixel maps to cell `(floor(x/sp), floor(y/sp))` which is hashed (hash3 with Seed + Jitter offset `floor(frame / Jitter Frames)` when Jitter Frames >= 1) into random offsets, direction jitter and stroke length factor.
- **Direction.** A forward luminance gradient uses two nearest taps: `gx = L(x+1,y) - L(x,y)`, `gy = L(x,y+1) - L(x,y)`. The edge tangent is `(-gy, gx) / |g|` (Van Gogh); the gradient itself is used for Hairy Paint. A negative Stroke Length swaps the style. The random cell direction is mixed in by `Stroke Align * 0.85`.
- **Stroke sample.** One displaced colour tap at `(x + ox, y + oy)` where the offset is the hashed position along the (signed) stroke direction plus a small perpendicular scatter; Pointalize uses a centred random dab inside the cell. Sampling is nearest unless Smooth Colors > 0, which uses bilinear filtering. Smooth Colors also blends the tap toward the centre pixel with weight `(s*0.25)/(1+s*0.25)`.
- **Post sharpen.** Unsharp relative to the centre colour with strength `Sharpen * 0.25 / (1 + 1.5 * Sharpen Width)`.
- **Alpha and mask.** Output is premultiplied RGBA8; alpha follows the stroke sample (and centre blend). The mask pass builds a matte from straight-RGB Rec.709 luma or alpha; Blur Mask applies a 5-point cross Gaussian (centre 0.4, four neighbours at sigma 0.15 each). Result = `mix(source, painted, matte)`, then `mix(result, source, Mix With Source)`. If Use Mask Input is on without a supplied mask, the matte is 1 (effect everywhere).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| style | enum | "Van Gogh" | Van Gogh, Hairy Paint, Pointalize | Stroke style. |
| frequency | float | 50 | 0.1..200 | Stroke density; higher = smaller strokes. |
| stroke_length | float | 2 | -4..4 | Stroke length in brush-cell units; negative swaps Van Gogh/Hairy Paint. |
| stroke_align | float | 0.2 | 0..1 | Random-direction weight (higher = less edge aligned). |
| smooth_colors | float | 0 | 0..4 | Colour smoothing / bilinear stroke tap. |
| seed | float | 0 | 0..9999 | RNG seed. |
| jitter_frames | int | 0 | 0..100 | Re-randomize every N frames (0 = fixed). |
| sharpen | float | 1 | 0..4 | Post sharpening amount. |
| sharpen_width | float | 0.1 | 0..2 | Sharpening damping width. |
| mix_with_source | float | 0 | 0..1 | 1 = original source. |
| use_mask / mask_use / blur_mask / invert_mask | bool/enum/float/bool | off / Luma / 0.05 / off | 0..100 | Optional mask input controls. |

## Presets

`van_gogh_default`, `hairy_paint`, `pointalize_dabs`, `smooth_impression`, `crisp_brush`, `animated_strokes`, `half_mix_source`, `masked_paint`.

## Clean-room approximations and fuel

- Sapphire's real brush rasterizer, stroke splatting and stroke-size normalization are undocumented. NinoCut uses one hashed stroke cell per pixel with a single displaced colour tap instead of true multi-pixel stroke splatting, so output is a piecewise-constant painted copy rather than a geometric brush simulation.
- Frequency, Stroke Length, Smooth Colors and Sharpen are bounded clean-room ranges (Sapphire documents open-ended ranges for several of these); values at the bounds are clamped.
- Blur Mask uses a fixed 5-point cross Gaussian rather than an arbitrary separable blur.
- Taps: 2 nearest gradient taps + 1 stroke tap per pixel (+ 5 mask-pass points only when Use Mask Input is on). Early-outs skip all work at Mix With Source = 1, at fully transparent pixels, and mask passes stay cheap when the mask is disabled. Safe under SDK 1.8.0 fuel limits.
- Inputs: implicit `source`; optional `mask` (matte role). Output: premultiplied RGBA8, same dimensions.
