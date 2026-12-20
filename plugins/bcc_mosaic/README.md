# BCC+ Mosaic

NinoCut MainFX effect `com.themikudev.mainfx.bcc_mosaic` (category BCC Stylize, classic/BCC+ clean-room remake). Clean-room remake of the documented Boris FX Continuum 2027 **BCC+ Mosaic** filter (BCC Stylize category). Built only from the public control list in `research/parts/third_continuum.md`; no vendor source code was used. The official documentation does not publish defaults, ranges or internal formulas, so every concrete range, default and formula below is an explicit clean-room definition.

## Function

BCC+ Mosaic produces a pixelated version of the source image, with controls for pixel size, shape distortion, grid position, scramble randomness, pre-blur and blend strength.

## Behavior and formulas (explicit NinoCut definition)

- **Cell size:** `baseW = clamp(Size, 1, 512) * clamp(Size X, 0.25, 4)`, `baseH = clamp(Size, 1, 512) * clamp(Size Y, 0.25, 4)` (Size is the master pixel size maintaining aspect ratio; Size X / Size Y scale each axis).
- **Scale to Fit:** `Off` uses `cellW = baseW`, `cellH = baseH`. `Horizontal`: `n = max(1, round(width / baseW))`, `cellW = width / n` and `cellH = baseH * (width / (n * baseW))`, i.e. a whole number of cells spans the frame width and the height scales proportionally. `Vertical`: `n = max(1, round(height / baseH))`, `cellH = height / n` and `cellW = baseW * (height / (n * baseH))`. In Horizontal mode the optional `Vertical` parameter overrides cellH when > 0; in Vertical mode the optional `Horizontal` parameter overrides cellW when > 0.
- **Grid and shift:** `i = floor((x - Shift X) / cellW)`, `j = floor((y - Shift Y) / cellH)`; cell center `cx = (i + 0.5) * cellW + Shift X`, `cy = (j + 0.5) * cellH + Shift Y`. Shift X / Shift Y move the grid (and therefore the mosaic tiles) in pixels.
- **Scramble:** when Scramble > 0, the sampling position of each cell is jittered deterministically: `jx = (hash2(i + 0.5 + Seed * 17, j + 0.5 + 1) - 0.5) * Scramble% * cellW`, `jy = (hash2(i + 0.5 + Seed * 31 + 7, j + 0.5 + 37) - 0.5) * Scramble% * cellH` (the 2-argument DSL `hash2(x, y)` folds the seed into its inputs); the jittered point is sampled with the nearest sampler.
- **Cell color sampling:** the premultiplied source RGBA is read with nearest taps (`sample_r/g/b/a`; offsets rounded to whole pixels) at the cell center (after Scramble jitter). **Color Smoothness <= 0.5 px:** one tap per channel. **Color Smoothness > 0.5 px:** average 3 taps along the main diagonal - center weight 0.5 plus taps at `(+rad, +rad)` and `(-rad, -rad)` with weight 0.25 each, where `rad = Color Smoothness / 2` px - giving softer cell colors.
- **Blend Mode:** the mosaic cell color is converted to straight RGB; source is the backdrop and the mosaic is the top layer. Normal replaces the source RGB with the mosaic; Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten and Difference blend per channel. Output alpha is the mosaic cell alpha for Normal (premultiplied output), and blend results are premultiplied by the mosaic cell alpha.
- **Mix with Original:** `out = mix(mosaicResult, source, Mix with Original / 100)` on premultiplied RGBA; 0 = full mosaic, 100 = original source.
- **GPU Rendering:** parity-only enum (Default, 16 Bit Float, 32 Bit Float, Disabled); all options render identically in NinoCut's 32-bit float WASM shader.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `color_smoothness` | float | 0 | 0..64 px | Effect Controls | Blur before pixelation: 0 samples one bilinear tap at the cell center; values above 0 average a 5-tap cross (center weight 0.4, four axial taps at radius Color Smoothness/2 px with weight 0.15 each) for softer, diffused mosaic colors. |
| `scale_to_fit` | enum | "Off" | Off, Horizontal, Vertical | Effect Controls | How mosaic pixels are scaled: Off (cells keep their Size/Size X/Size Y dimensions), Horizontal (cells are fitted so a whole number of cells spans the frame width; cell height scales by the same factor) or Vertical (whole number of cells spans the frame height; cell width scales by the same factor). |
| `size` | float | 16 | 1..512 px | Effect Controls | Master pixel size while maintaining aspect ratio: base cell width and height are both Size (before Size X / Size Y multipliers). |
| `size_x` | float | 1 | 0.25..4 x | Effect Controls | Independent horizontal cell-size multiplier applied to Size (clean-room interpretation: cell width = Size * Size X). |
| `size_y` | float | 1 | 0.25..4 x | Effect Controls | Independent vertical cell-size multiplier applied to Size (clean-room interpretation: cell height = Size * Size Y). |
| `horizontal` | float | 0 | 0..512 px | Effect Controls | Explicit cell width in pixels used when Scale to Fit is Vertical; 0 = automatic (scaled from Size * Size X). |
| `vertical` | float | 0 | 0..512 px | Effect Controls | Explicit cell height in pixels used when Scale to Fit is Horizontal; 0 = automatic (scaled from Size * Size Y). |
| `shift_x` | float | 0 | -512..512 px | Effect Controls | Moves the mosaic grid horizontally in pixels; cell centers shift with the grid. |
| `shift_y` | float | 0 | -512..512 px | Effect Controls | Moves the mosaic grid vertically in pixels; cell centers shift with the grid. |
| `scramble` | float | 0 | 0..100 percent | Effect Controls | Adds randomness to pixel placement: each cell's sampling point is jittered by up to +/- Scramble% of the cell size in x and y (deterministic hash of cell index and Scramble Seed). 0 = regular grid. |
| `scramble_seed` | int | 1 | 0..9999 | Effect Controls | Deterministic random seed for the Scramble jitter pattern; change it to vary the random configuration. |
| `blend_mode` | enum | "Normal" | Normal, Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten, Difference | Effect Controls | How the mosaic is blended with the source: Normal (mosaic replaces the source), Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten or Difference (source is the backdrop, mosaic is the top layer). |
| `mix_with_original` | float | 0 | 0..100 percent | Effect Controls | Blends the mosaic result (0 = full effect) with the original source (100 = original source). Animatable. |
| `gpu_rendering` | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect Controls | Host rendering preference (Default, 16 Bit Float, 32 Bit Float, Disabled = CPU). Parity-only control: NinoCut always executes the WASM shader in 32-bit float, so every option renders identically. |

## Presets

| Preset | Description |
| --- | --- |
| `classic_mosaic` | Square 16 px mosaic cells with no pre-blur. |
| `soft_pixelate` | Larger cells with a soft 5-tap color pre-blur. |
| `fit_horizontal` | 20 px cells snapped to span the frame width exactly. |
| `fit_vertical` | 20 px cells snapped to span the frame height exactly. |
| `wide_tiles` | Double-width rectangular tiles. |
| `tall_tiles` | Double-height rectangular tiles. |
| `shifted_grid` | Offset grid with 8 px horizontal and -6 px vertical shift. |
| `scrambled_mosaic` | Deterministic scrambled sampling with seed 42. |
| `overlay_blend` | Mosaic blended with Overlay at 25% mix with original. |
| `fine_mosaic` | Fine 4 px pixelation. |
| `half_mix` | 16 px mosaic mixed 50% with the original. |

## Clean-room defaults, limits and approximations

- **Defaults** (undocumented officially, chosen here): `color_smoothness = 0`, `scale_to_fit = "Off"`, `size = 16` px, `size_x = 1`, `size_y = 1`, `horizontal = 0` (auto), `vertical = 0` (auto), `shift_x = 0`, `shift_y = 0`, `scramble = 0`, `scramble_seed = 1`, `blend_mode = "Normal"`, `mix_with_original = 0`, `gpu_rendering = "Default"`.
- **Ranges** (undocumented officially, chosen here): size 1..512 px, size_x/size_y 0.25..4x, horizontal/vertical 0..512 px, shift_x/shift_y -512..512 px, color_smoothness 0..64 px, scramble 0..100 %, scramble_seed 0..9999, mix_with_original 0..100 %.
- **Size X / Size Y** are clean-room axis multipliers on Size (the public docs say they set pixel width/height independently; no linkage rule is documented). **Horizontal / Vertical** are implemented as explicit pixel-size overrides active only when Scale to Fit is Vertical / Horizontal respectively, per the documented 'sets pixel size when vertical/horizontal scaling is enabled'.
- **Color Smoothness** is a 3-tap diagonal nearest average at the cell center, not a true pre-blur of the whole source (the mosaic discards non-cell pixels anyway); cell colors are therefore smoothed without an extra blur pass or bilinear taps. Cell colors are sampled nearest instead of bilinearly, so cell interiors are crisp at pixel granularity and sub-pixel Scramble jitter only affects which pixel is picked.
- **Scramble** jitters each cell's sampling point within the cell neighborhood rather than permuting cell rectangles. **Blend Mode** options are not enumerated in the public control list; the 10 modes follow sibling BCC / MainFX conventions.
- **Not implemented:** Mocha/Pixel Chooser masks, Compare Mode, Beat Reactor, host Allow Resizing (output dimensions are always `same`), Continuum factory presets. **Fidelity:** clean-room approximation; not pixel-identical to Boris FX Continuum.
- **Performance / fuel:** single shader, no passes, no loops, nearest taps only. Color Smoothness <= 0.5: 4 source fetches per pixel (one per channel) plus 2 two-argument `hash2` calls when Scramble > 0. Color Smoothness > 0.5: 12 source fetches per pixel (3 taps x 4 channels). Cost is independent of Size, Scale to Fit, Shift and Scramble. **Verified with SDK 1.8.0 CLI:** default renders OK at 64x64 and 512x288; at 1920x1080 the default exhausts the 2,000,000,000 fuel cap. Invocation cost is roughly 2,000-2,900 fuel per pixel, fitting the scaled budget `min(2,000,000,000, 200,000,000 + width * height * 1024)` up to roughly 500x500-900x900, but not 1080p. Deterministic, no temporal state, RGBA8 same-size output, 32-bit float math.

## Usage

```powershell
# Validate and build
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_mosaic' --check --json
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_mosaic' --out 'D:\fx\ninocut-fx-test\wave2\bcc_mosaic\plugin.wasm' --json

# Apply with the default parameters or a preset
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.bcc_mosaic --session-id <ID> --json
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.bcc_mosaic --effect-preset classic_mosaic --session-id <ID> --json
```

Preset parameter sets:

```text
  --effect-preset classic_mosaic --effect-params '{"size":16,"size_x":1,"size_y":1,"color_smoothness":0}'
  --effect-preset soft_pixelate --effect-params '{"color_smoothness":8,"size":24}'
  --effect-preset fit_horizontal --effect-params '{"scale_to_fit":"Horizontal","size":20}'
  --effect-preset fit_vertical --effect-params '{"scale_to_fit":"Vertical","size":20}'
  --effect-preset wide_tiles --effect-params '{"size":16,"size_x":2,"size_y":1}'
  --effect-preset tall_tiles --effect-params '{"size":16,"size_x":1,"size_y":2}'
  --effect-preset shifted_grid --effect-params '{"shift_x":8,"shift_y":-6,"size":14}'
  --effect-preset scrambled_mosaic --effect-params '{"scramble":70,"scramble_seed":42,"size":18,"color_smoothness":2}'
  --effect-preset overlay_blend --effect-params '{"blend_mode":"Overlay","size":20,"mix_with_original":25}'
  --effect-preset fine_mosaic --effect-params '{"size":4,"color_smoothness":0}'
  --effect-preset half_mix --effect-params '{"mix_with_original":50,"size":16}'
```

## Compatibility

- Schema `ninocut.plugin/v3`, ABI `ninocut.effect/v2`, output `rgba8`, dimensions `same`, no extra inputs, no persistent state.
- Deterministic, non-temporal; animatable float/color parameters accept keyframes in `--effect-params` (global plugin renders) or scene generic channels (node plugin effects: `plugin_effect.<index>.<param>`).
- Standalone WASM payload is built outside the repository (for example `D:\fx\ninocut-fx-test\wave2\bcc_mosaic\plugin.wasm`); no binaries are checked into `plugins/bcc_mosaic/`.
