# SparklesColor

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_sparklescolor` (catalog `fx-sapphire-sparklescolor`, vendor Boris FX Sapphire 2027, category Procedural Textures, plug-in id S_SparklesColor). Built only from the public Boris FX documentation summary, documented inputs and the documented control table in research/parts/third_sapphire.md. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

Generates a collection of sparkling glint elements with varied per-sparkle colours. Frequency, Density and Size tune the sparkle pattern; each cell of a hashed grid can hold one sparkle with a round core and four star rays (horizontal, vertical and two diagonals) whose brightness and length are set per ray and per RGB channel for chromatic fringes. Shift and Sparkle Speed animate the field and twinkle. An optional Matte (sampled at sparkle centres before rays are generated) confines or tints sparkles, and the glints are added over the optional Background/source scaled by Bg Brightness; same-size premultiplied RGBA8 output.

### Algorithm (clean-room)

- **Grid**: frame-centred coordinates normalised by the smaller frame dimension, shifted by `Shift Start + Shift Speed * time` and scaled by Frequency (cells per frame unit). Each cell can contain one sparkle jittered to 20-80% of the cell; the pixel inspects its own cell and the 8 neighbours (3x3, early-out outside the ray reach).
- **Per-cell hashes**: deterministic `hash2` taps select existence (cell is active when `hash <= Density`), sub-cell position, twinkle phase, colour hue and brightness variation. `Seed` offsets all hashes.
- **Per-sparkle colour**: hue comes from the cell hash mapped through an HSV rainbow (fully saturated, value 1). `Color Variation` mixes between white (0) and the full hue (1) before multiplying by Color; above 1 it boosts saturation around the luma of the tinted colour (up to 4x). Every sparkle therefore gets its own colour, optionally filtered by Color.
- **Twinkle**: when either component of Sparkle Speed is non-zero, each sparkle pulses as `0.5 + 0.5*cos(2*pi*(time*rate + phase + sweep))` with per-cell `rate = sp.x*(0.5+hb) + sp.y*(ht-0.5)` and a spatial sweep from `sp.y`; the pulse is smoothstepped (`tw^2*(3-2tw)`) or, with Smooth Anim, softened to `0.35 + 0.65*tw` so glints fade rather than reach black.
- **Glint rays**: a round Gaussian core plus four analytic rays through the sparkle centre: horizontal (`exp(-|dy|/perp) * exp(-|dx|/lenX_c)`), vertical, diagonal 1 (top-left to bottom-right) and diagonal 2 (top-right to bottom-left, using rotated 45-degree coordinates). `perp = max(0.55, cellPx*0.022)` px is the ray width; ray lengths are `cellPx * 0.9 * 1.15 * Size * Size_ray`. Per-channel lengths multiply each ray by `Size Red/Green/Blue`, producing chromatic fringes (all equal = monochrome). Brightness X/Y/Diag1/Diag2 scale each ray's amplitude; Swap Diagonals exchanges the two diagonal rays and their settings.
- **Matte**: if a `matte` input is supplied it is sampled once per candidate sparkle at the sparkle centre (before the rays are generated, so rays are never clipped): RGB mode uses the matte RGB as a per-channel colour multiplier, Alpha mode uses a monochrome alpha value; Invert Matte flips it.
- **Combine**: sparkle colour is `twinkle * Brightness * tintedColor * matte * rayProfile`. The Background (optional `background` input, else the source) is read according to Opacity (All Opaque / Normal / As Premult), scaled by Bg Brightness and the sparkles are added: `clamp(bg*bg_brightness + sparkles, 0, 1)`. Output alpha is `clamp(bgAlpha + max(sparkles)*Affect Alpha, 0, 1)` (1 for All Opaque), and RGB is premultiplied by that alpha.

### Fuel, limits and approximations

- **Fuel**: Single shader, no named passes. Per pixel: 9 cells x 6 `hash2` calls = 54 hashes, a distance early-out before twinkle/ray work, and for cells within ray reach 17 `exp` evaluations plus one per-cell twinkle cosine and cheap rainbow-channel terms. Matte sampling adds 1 bilinear tap per candidate sparkle only when a matte input is supplied. The bounded 3x3 footprint has no loops over Density or Size, keeping 1080p renders well within the 1.8.0 fuel budget; very high Frequency with large Size increases the number of cells passing the reach test, so reduce Size or Frequency if fuel is exhausted on very large frames.
- **Approximations**: Internal glint profiles (Gaussian core, exponential ray falloff, ray width, 0.9*1.15 length constant), cell hashing, twinkle law, the per-sparkle rainbow hue mapping / Color Variation saturation law and the exact Combine rule are clean-room definitions derived only from the documented control descriptions; the vendor's unpublished sampling kernel is not copied. Sparkles are added (not screened) over the background; output alpha adds the maximum sparkle brightness scaled by Affect Alpha. Frequency is capped at 100 (documented 0.01 or greater), Size/Brightness-style controls at 0..8, Color Variation at 0..8, Shift and Sparkle Speed at +-100, Affect Alpha at 0..4 and Seed at 0..10000 for bounded fuel and stable numbers. `Show Size` is an on-screen widget toggle and is not exposed.

## Controls

28 typed parameters, 5 presets, optional inputs `background` (background), `matte` (matte), output rgba8 at the same dimensions (premultiplied). Parameter values outside the listed bounds are clamped internally as documented. Enums and toggles are non-animatable; float/int/color/vec2 controls are animatable.

| Parameter | Label | Type | Default | Bounds / Options | Group | Description |
| --- | --- | --- | --- | --- | --- | --- |
| `frequency` | Frequency | float | 25 | 0.01..100 | Sparkles | Frequency of the sparkle grid (cells per frame unit); increase to zoom out to more, smaller sparkles, decrease to zoom in. Default 25; clean-room bounded 0.01..100. |
| `density` | Density | float | 0.65 | 0..1 | Sparkles | Fraction of grid cells that produce a sparkle; increase to add more sparkles (1 = every cell). Default 0.65, range 0..1. |
| `seed` | Seed | float | 0.23 | 0..10000 | Sparkles | Deterministic seed for sparkle placement, twinkle phase and colour variation; the same value repeats identically. Default 0.23; clean-room bounded 0..10000. |
| `brightness` | Brightness | float | 1 | 0..8 | Brightness | Scales the brightness of all sparkles (core and glint rays). Default 1, range 0..8. |
| `color` | Color | color | [1, 1, 1] | — | Brightness | Scales the colour of all sparkles; e.g. [1, 1, 0] zeroes blue. Default rgb [1, 1, 1]. |
| `color_variation` | Color Variation | float | 1 | 0..8 | Brightness | Scales the saturation of the sparkles: 0 gives white monochrome glints, 1 gives fully saturated per-sparkle hues from the full colour wheel, and values above 1 boost saturation further. Default 1, range 0..8. |
| `brightness_x` | Brightness X | float | 1 | 0..8 | Glint Rays | Scales the brightness of the horizontal glint rays. Default 1, range 0..8. |
| `brightness_y` | Brightness Y | float | 1 | 0..8 | Glint Rays | Scales the brightness of the vertical glint rays. Default 1, range 0..8. |
| `brightness_diag1` | Brightness Diag1 | float | 1 | 0..8 | Glint Rays | Scales the brightness of the diagonal rays from top-left to bottom-right. Default 1, range 0..8. |
| `brightness_diag2` | Brightness Diag2 | float | 1 | 0..8 | Glint Rays | Scales the brightness of the diagonal rays from top-right to bottom-left. Default 1, range 0..8. |
| `size` | Size | float | 1 | 0..8 | Glint Size | Scales the length of all glint rays and the core. Default 1, range 0..8. |
| `size_x` | Size X | float | 1 | 0..8 | Glint Size | Scales the length of the horizontal glint rays. Default 1, range 0..8. |
| `size_y` | Size Y | float | 1 | 0..8 | Glint Size | Scales the length of the vertical glint rays. Default 1, range 0..8. |
| `size_diag1` | Size Diag1 | float | 0.5 | 0..8 | Glint Size | Scales the length of the diagonal rays from top-left to bottom-right. Default 0.5, range 0..8. |
| `size_diag2` | Size Diag2 | float | 0.5 | 0..8 | Glint Size | Scales the length of the diagonal rays from top-right to bottom-left. Default 0.5, range 0..8. |
| `size_red` | Size Red | float | 0.6 | 0..8 | Glint Size | Scales the length of the red component of the rays; equal R/G/B sizes give monochrome glints. Default 0.6, range 0..8. |
| `size_green` | Size Green | float | 0.8 | 0..8 | Glint Size | Scales the length of the green component of the rays. Default 0.8, range 0..8. |
| `size_blue` | Size Blue | float | 1 | 0..8 | Glint Size | Scales the length of the blue component of the rays. Default 1, range 0..8. |
| `shift_start` | Shift Start | vec2 | [0, 0] | — | Transform | Translation offset of the sparkle field in frame units (1 = smaller frame dimension; clean-room bounded +-100). Default [0, 0]. |
| `shift_speed` | Shift Speed | vec2 | [0, 0] | — | Transform | Automatic translation speed of the sparkle field in frame units per second; 0 keeps the field still. Default [0, 0]; clean-room bounded +-100. |
| `sparkle_speed` | Sparkle Speed | vec2 | [0.1, 0] | — | Animation | Automatic twinkle rate (cycles/s) and spatial shimmer sweep; [0, 0] makes every sparkle steady. Default [0.1, 0]; clean-room bounded +-100. |
| `affect_alpha` | Affect Alpha | float | 1 | 0..4 | Alpha | Scales how much of the maximum sparkle brightness is added to the background alpha; 0 leaves background alpha untouched. Default 1; clean-room bounded 0..4. |
| `bg_brightness` | Bg Brightness | float | 1 | 0..8 | Composite | Scales the brightness of the Background (optional background input, else the source) before adding the sparkles; 0 renders only the sparkles over black. Default 1, range 0..8. |
| `smooth_anim` | Smooth Anim | bool | false | — | Animation | Enables steadier twinkle animation (raises the twinkle floor so sparkles fade smoothly instead of pulsing to black), especially useful at high Frequency. Default off. |
| `invert_matte` | Invert Matte | bool | false | — | Matte | Inverts the Matte input so sparkles appear where the matte is black instead of white. No effect without a matte input. Default off. |
| `matte_use` | Matte Use | enum | RGB | RGB / Alpha | Matte | How the Matte input scales sparkle colours: RGB uses the matte RGB channels as a colour multiplier (sampled at each sparkle centre before rays are generated, so rays are not clipped); Alpha uses the matte alpha. Default RGB. |
| `opacity` | Opacity | enum | Normal | All Opaque / Normal / As Premult | Alpha | How input opacity is interpreted: All Opaque treats stored RGB as opaque, Normal unpremultiplies by alpha, As Premult uses stored premultiplied RGB. Default Normal. |
| `swap_diagonals` | Swap Diagonals | bool | false | — | Glint Size | Flips the sparkles vertically by swapping the two diagonal ray directions (and their Size/Brightness settings). Default off. |

## Inputs and output

- **`background`** (role `background`, optional): Optional Background clip the sparkles are added to (--effect-input background=<png>). When omitted, the implicit source layer is the background; Bg Brightness scales it before the sparkles are added.
- **`matte`** (role `matte`, optional): Optional Matte clip (--effect-input matte=<png>). Sampled at each sparkle centre before the glint rays are generated: RGB mode multiplies sparkle colours per channel (monochrome matte restricts where sparkles appear, a colour matte tints them), Alpha mode uses matte alpha; Invert Matte flips it. Rays are never clipped per pixel.
- **Output**: formats ["rgba8"], dimensions "same", premultiplied RGBA8.

## Presets

- **`rainbow_glints`**: Documented Sapphire defaults with Color Variation 1: fully saturated per-sparkle hues on the default 25-frequency grid with gentle twinkle.
- **`pastel_confetti`**: Denser, softer pastel-coloured sparkles with larger rays and slightly zoomed-in grid.
- **`neon_party`**: Bold, fast-twinkling neon sparkles with boosted saturation, higher density and lively sweeps.
- **`gold_and_cyan`**: Warm-tinted colour glints with long horizontal anamorphic rays and short vertical/diagonal rays.
- **`quiet_shimmer`**: Subtle sparse colour glints with low brightness and desaturated variation for backgrounds and titles.

## Usage

```powershell
ninocut render start project.json --output out.mp4 --frames 0:120 `
  --effect-plugin com.themikudev.mainfx.sapphire_sparklescolor --effect-preset rainbow_glints `
  --effect-params '{"frequency": 25}' --session-id <ID> --json
```

Supply optional inputs with repeatable `--effect-input name=path.png` flags.
Presets are applied first and `--effect-params` overrides are layered on top; see SKILL.md for recommended ranges.
