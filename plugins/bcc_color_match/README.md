# BCC Color Match

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_color_match`, a reimplementation of **BCC Color Match** in Boris FX Continuum 2027, category **BCC Color and Tone**.

Independent clean-room remake based only on public research documentation (`research/parts/third_continuum.md` and `research/docs/bcc/bcc-color-match.md`). No vendor source, binaries, presets or assets are used; not affiliated with or endorsed by Boris FX. Product names describe compatibility intent only.

## Documented behavior
Public documentation describes matching color and luma of two clips by setting values for quarter (shadow), mid and three-quarter (highlight) areas. Controls include Quality (Faster/Smoother), View (Normal; Highlight/Midtone/Shadow masks; HMS Colorized), Master Level and Master Color, Source and Target colors for Highlight/Midtone/Shadow, Highlight/Midtone/Shadow Level (how much source luminance is changed toward target luminance), Highlight/Midtone/Shadow Color (how much source color is changed toward target color), Highlight/Midtone Bias, Midtone/Shadow Bias and Mix with Original. Vendor defaults, ranges and numerical formulas are not published.

## Clean-room model
This plugin does not sample or analyze a second clip. Source and Target colors for each zone are explicit color parameters; NinoCut presets and user params set them.

1. **Straight input and luma.** Unpremultiply RGB and compute Rec.709 luma `Y = 0.2126R + 0.7152G + 0.0722B`.
2. **Zone thresholds.** `bl = min(0.08 + 0.50*ms_bias/100, bh - 0.06)`, `bh = max(0.42 + 0.50*hm_bias/100, bl + 0.06)`. Defaults (bias 50) give 0.33 and 0.67.
3. **Zone weights (sum to 1).** Smoother: `ws = 1 - smoothstep(0, bl, Y)`, `wh = smoothstep(bh, 1, Y)`, `wm = 1 - ws - wh`. Faster: linear ramps `ws = clamp(1 - Y/bl, 0, 1)`, `wh = clamp((Y - bh)/(1 - bh), 0, 1)`, `wm = 1 - ws - wh`.
4. **Per-zone deltas.** For zone z with source color Cs, target color Ct, luma Ys/Yt, effective level `aL = level_z/100 * master_level/100` and effective color `aC = color_z/100 * master_color/100`:
   `delta_z = aL*(Yt - Ys) + aC*((Ct - Yt) - (Cs - Ys))` per RGB channel.
5. **Output.** `out = source + wh*delta_h + wm*delta_m + ws*delta_s`, clamped 0..1 and blended with the source by Mix with Original.
6. **Diagnostic views.** Highlight/Midtone/Shadow output their zone weight as grayscale. HMS Colorized maps shadow -> blue (0.10, 0.25, 0.90), midtone -> green (0.12, 0.80, 0.22), highlight -> red-orange (0.95, 0.82, 0.15). Views override Mix.

With `Level = Color = 100%`, `delta_z = Ct - Cs` (a full shift toward the target color). With Level only, luma moves while chroma is preserved; with Color only, chroma moves while luma is preserved. Defaults are an exact identity.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| quality | enum | Faster | Faster, Smoother | Linear vs smoothstep zone ramps. |
| view | enum | Normal | Normal, Highlight, Midtone, Shadow, HMS Colorized | Render or diagnostic output. |
| master_level | float | 100 | 0..100 % | Scales all three Level amounts. |
| master_color | float | 100 | 0..100 % | Scales all three Color amounts. |
| highlight_source / midtone_source / shadow_source | color | #c8c8c8 / #808080 / #303030 | color | Source colors to match from. |
| highlight_target / midtone_target / shadow_target | color | #c8c8c8 / #808080 / #303030 | color | Target colors to match to. |
| highlight_level / midtone_level / shadow_level | float | 0 | 0..100 % | Luminance matching amount per zone. |
| highlight_color / midtone_color / shadow_color | float | 0 | 0..100 % | Chroma matching amount per zone. |
| highlight_midtone_bias | float | 50 | 0..100 % | Moves the highlight/midtone crossover. |
| midtone_shadow_bias | float | 50 | 0..100 % | Moves the midtone/shadow crossover. |
| mix_with_original | float | 0 | 0..100 % | Normal view only: 0 = matched, 100 = original. |

All floats are animatable; `quality` and `view` are static enums.

## Presets
`neutral`, `warm_match`, `cool_match`, `brighten_luma`, `luma_only`, `color_only`, `highlight_boost`, `full_match`, `half_mix_match`, `hms_view`. Preset color/level choices are NinoCut clean-room values, not vendor factory presets.

## Alpha and color handling
RGB is processed unpremultiplied, clamped to 0..1 and re-premultiplied by the unchanged alpha. Diagnostic views are also premultiplied, so transparent pixels remain transparent.

## Fuel, limits and approximations
- Single-pass direct per-pixel shader: zero texture taps, zero loops, zero buffers, zero extra inputs. Fuel cost is a small constant per pixel; deterministic and non-temporal. Zone branches avoid unnecessary color math when inactive.
- No automatic target-clip analysis, eyedroppers, Mocha/Pixel Chooser masks or Compare Mode are implemented; colors are set through params/presets. Defaults, ranges, zone formulas, bias mapping and all preset values are clean-room approximations, not pixel-identical to Continuum.

## Build
`Build.exe --dir plugins\bcc_color_match --check --json`, then `Build.exe --dir plugins\bcc_color_match --out <path>\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
