# BCC+ Magic Sharp

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_magic_sharp` (catalog slug `bcc_magic_sharp`, type effect). Clean-room remake of BCC+ Magic Sharp (Boris FX Continuum 2027, BCC Image Restoration category, catalog slug `bcc_magic_sharp`).

## Clean-room note

Public Boris FX documentation (BCC+ Magic Sharp page and Continuum 2027 effects list, as recorded in `third_continuum.md`) was consulted only for the documented controls (Sharpen Amount, Sharpen Threshold, Sharpen Radius, Edge Sensitivity, Fine/Small/Medium/Coarse Pass and Sharpen, Luma/Chroma/Red/Green/Blue, High/Mid/Shad Sharpen On, Range Preview, Highlight/Midtone High/Midtone Low/Shadow Threshold, Highlight/Midtone/Shadow, Mix with Original, GPU Rendering) and their intent. Internal algorithms, kernels, ranges and defaults are undocumented; every formula, radius, bound, default and preset here is a clean-room choice.

## Behavior and formulas

- **Four blur passes (`ms_blur_fine`, `ms_blur_small`, `ms_blur_medium`, `ms_blur_coarse`, rgba32f)**: each computes a compact 5-tap cross blur of premultiplied RGB (center weight 0.40, four axis neighbours weight 0.15 at `rad` px, bilinear clamp sampling), with base radii 0.65, 1.4, 3.0 and 6.2 px, each scaled by `Sharpen Radius/100` (clamped 0.1..4.0x; radius 100 = base radii). A disabled pass copies RGB with zero taps.
- **Detail per stage**: `d_i = src_straight - blur_i_straight`, where both are divided by the centre pixel's alpha; each stage is multiplied by its relative `*_Sharpen / 100` (0..200 %).
- **Edge Sensitivity**: soft coring `d *= smoothstep(core, 2*core + 1e-4, |d|)` per channel with `core = Edge Sensitivity/100 * 0.06`; larger values suppress minor (noise-like) detail amplitudes while leaving genuine edges untouched. `0` disables coring.
- **Multi-scale sum**: `D = sum_i stageWeight_i * d_i`. Local contrast `C = max(|D_R|, |D_G|, |D_B|)`.
- **Sharpen Threshold halo guard**: `w_thr = 1 - smoothstep(c0, c0 + 0.12, C)` with `c0 = 0.03 + 0.55 * Threshold/100`. Low-contrast details are sharpened fully; stronger high-contrast edges are progressively exempted; raising Threshold allows sharper edges to be sharpened too.
- **Channel Tuning**: with `Yd = luma(D)`, `D_c' = (Yd * Luma/100 + (D_c - Yd) * Chroma/100) * Ch_c/100` for `Ch = Red, Green, Blue` (0..200 % each). At defaults (all 100) the tuning is an exact identity.
- **Range Tuning**: source Rec.709 luma is partitioned into Highlight (`smoothstep(Midtone High, Highlight Threshold, L)`), Shadow (`1 - smoothstep(Shadow Threshold, Midtone Low, L)`) and Midtone (`1 - Highlight - Shadow`, clamped) weights, forcing ordered thresholds. When `High/Mid/Shad Sharpen On` is enabled, detail gain is weighted by `wH*Highlight/100 + wM*Midtone/100 + wS*Shadow/100`; otherwise the range amounts are bypassed.
- **Composite**: `out_c = clamp(src_c + (Sharpen Amount/100) * w_thr * rangeGain * D_c', 0, 1)`, then `mix(out_c, src_c, Mix with Original/100)`, premultiplied by the untouched source alpha.
- **Range Preview**: `Off` shows the final result; `Highlights`, `Midtones` or `Shadows` overlays a ruby `(1.0, 0.1, 0.2)` mask on pixels outside the selected tonal range while selected pixels keep their original color.
- **Early-outs**: transparent pixels, all four passes disabled, `Sharpen Amount = 0`, or `Mix with Original = 100` return the source unchanged (disabled stages also skip their blur taps).
- **GPU Rendering**: documented compatibility enum only; all options use the same deterministic f32 RGBA8 path.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| sharpen_amount | float | `100` | 0..400 (%) | Effect Controls | Master sharpening amount scaling all detail stages proportionally (100 = unit gain, 0 = neutral early-out). |
| sharpen_threshold | float | `35` | 0..100 (%) | Effect Controls | Limits sharpening on already sharp, high-contrast edges: halo-guard knee c0 = 0.03 + 0.55 * Threshold/100 (soft transition c0..c0+0.12 on detail contrast). Higher values also sharpen sharper edges; lower values restrict sharpening to lower-contrast detail. |
| sharpen_radius | float | `100` | 10..400 (%) | Effect Controls | Master radius multiplier for all four detail stages (base blur radii 0.65, 1.4, 3.0, 6.2 px at 100 %). Larger values favor larger physical details. |
| edge_sensitivity | float | `10` | 0..100 (%) | Effect Controls | Amount of soft coring applied to minor details (core = Edge Sensitivity/100 * 0.06). Use sparingly on noisy clips to limit noise enhancement while still sharpening genuine detail; 0 disables coring. |
| fine_pass | bool | `true` | bool | Detail Tuning Group | Enable/disable the finest detail stage (blur radius 0.65 px * Sharpen Radius). Disabled passes skip their blur taps. |
| fine_sharpen | float | `100` | 0..200 (%) | Detail Tuning Group | Relative amount of sharpening for fine details. |
| small_pass | bool | `true` | bool | Detail Tuning Group | Enable/disable the small detail stage (blur radius 1.4 px * Sharpen Radius). |
| small_sharpen | float | `100` | 0..200 (%) | Detail Tuning Group | Relative amount of sharpening for small details. |
| medium_pass | bool | `true` | bool | Detail Tuning Group | Enable/disable the medium detail stage (blur radius 3.0 px * Sharpen Radius). |
| medium_sharpen | float | `80` | 0..200 (%) | Detail Tuning Group | Relative amount of sharpening for medium details. |
| coarse_pass | bool | `false` | bool | Detail Tuning Group | Enable/disable the coarsest detail stage (blur radius 6.2 px * Sharpen Radius). Off by default (clean-room choice) to keep the default look crisp without broad halos. |
| coarse_sharpen | float | `60` | 0..200 (%) | Detail Tuning Group | Relative amount of sharpening for coarse details (used when Coarse Pass is enabled). |
| luma | float | `100` | 0..200 (%) | Channel Tuning Group | Relative sharpening of the luminance component of the detail vector (100 = neutral; 0 removes luma sharpening). |
| chroma | float | `100` | 0..200 (%) | Channel Tuning Group | Relative sharpening of the chroma component of the detail vector (100 = neutral; 0 leaves only luma detail). |
| red | float | `100` | 0..200 (%) | Channel Tuning Group | Per-channel gain applied to the red sharpening detail. |
| green | float | `100` | 0..200 (%) | Channel Tuning Group | Per-channel gain applied to the green sharpening detail. |
| blue | float | `100` | 0..200 (%) | Channel Tuning Group | Per-channel gain applied to the blue sharpening detail. |
| high_mid_shad_sharpen_on | bool | `false` | bool | Range Tuning Group | Enables tonal-range weighting of the sharpening amount using Highlight, Midtone and Shadow amounts and the four luma thresholds. Off = all ranges sharpened equally. |
| range_preview | enum | `"Off"` | Off, Highlights, Midtones, Shadows | Range Tuning Group | Diagnostic view: Off = final result; Highlights/Midtones/Shadows overlay a ruby mask (1.0, 0.1, 0.2) on pixels outside the selected tonal range while selected pixels keep their original color. |
| highlight_threshold | float | `70` | 0..100 (%) | Range Tuning Group | Luma above this level is fully in the Highlight range; blended smoothly down to Midtone High Threshold. |
| midtone_high_threshold | float | `60` | 0..100 (%) | Range Tuning Group | Luma below this level (and above Midtone Low Threshold) is fully in the Midtone range; blended up to Highlight Threshold. |
| midtone_low_threshold | float | `40` | 0..100 (%) | Range Tuning Group | Luma above this level (and below Midtone High Threshold) is fully in the Midtone range; blended down to Shadow Threshold. |
| shadow_threshold | float | `30` | 0..100 (%) | Range Tuning Group | Luma below this level is fully in the Shadow range; blended smoothly up to Midtone Low Threshold. |
| highlight | float | `100` | 0..200 (%) | Range Tuning Group | Relative sharpening amount in the Highlight range (active when High/Mid/Shad Sharpen On is enabled). |
| midtone | float | `100` | 0..200 (%) | Range Tuning Group | Relative sharpening amount in the Midtone range (active when High/Mid/Shad Sharpen On is enabled). |
| shadow | float | `100` | 0..200 (%) | Range Tuning Group | Relative sharpening amount in the Shadow range (active when High/Mid/Shad Sharpen On is enabled). |
| mix_with_original | float | `0` | 0..100 (%) | Range Tuning Group | Blends the sharpened result back toward the original source: 0 = full effect, 100 = original untouched (neutral early-out). |
| gpu_rendering | enum | `"Default"` | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility | Documented BCC+ compatibility control. NinoCut WASM renders one deterministic f32 RGBA8 path for every option. |

## Presets

| Preset | Description | Parameters |
| --- | --- | --- |
| subtle_detail | Light fine/small sharpening for gentle detail enhancement. | `{"sharpen_amount":60,"sharpen_threshold":30,"sharpen_radius":100,"edge_sensitivity":10,"fine_pass":true,"fine_sharpen":100,"small_pass":true,"small_sharpen":80,"medium_pass":false,"medium_sharpen":0,"coarse_pass":false}` |
| crisp_texture | Balanced crisp texture with stronger luma detail. | `{"sharpen_amount":130,"sharpen_threshold":25,"sharpen_radius":110,"edge_sensitivity":5,"fine_sharpen":110,"small_sharpen":100,"medium_pass":true,"medium_sharpen":80,"luma":110,"chroma":90}` |
| portrait_soft | Low-chroma detail with coring to avoid enhancing skin noise. | `{"sharpen_amount":80,"sharpen_threshold":40,"sharpen_radius":90,"edge_sensitivity":35,"fine_sharpen":70,"small_sharpen":90,"medium_pass":true,"medium_sharpen":50,"chroma":40}` |
| dehalo_clean | Higher threshold guard against halos on already sharp edges. | `{"sharpen_amount":110,"sharpen_threshold":70,"sharpen_radius":100,"edge_sensitivity":25,"fine_sharpen":100,"small_sharpen":100,"medium_pass":true,"medium_sharpen":60,"chroma":70}` |
| wide_detail | All four stages with tonal-range weighting favoring midtones. | `{"sharpen_amount":100,"sharpen_threshold":40,"sharpen_radius":120,"edge_sensitivity":10,"fine_sharpen":100,"small_sharpen":100,"medium_sharpen":90,"coarse_pass":true,"coarse_sharpen":60,"high_mid_shad_sharpen_on":true,"highlight":80,"midtone":100,"shadow":60}` |
| chroma_clean | Luma-only sharpening that leaves chroma detail untouched. | `{"sharpen_amount":100,"sharpen_threshold":35,"luma":120,"chroma":0}` |
| heavy_magic | Aggressive full-range sharpening with all stages boosted. | `{"sharpen_amount":200,"sharpen_threshold":55,"sharpen_radius":130,"edge_sensitivity":0,"fine_sharpen":120,"small_sharpen":120,"medium_pass":true,"medium_sharpen":110,"coarse_pass":true,"coarse_sharpen":80}` |
| range_preview_shadows | Shows which pixels fall into the Shadow tonal range. | `{"range_preview":"Shadows"}` |

## Inputs and output

Implicit `source` only (no extra inputs). `rgba8`, `dimensions: same`, premultiplied RGBA. Source alpha is preserved unchanged; sharpening is applied to RGB and re-premultiplied by alpha.

## Caps, approximations, and fuel

- **Kernel approximation**: the vendor's multi-pass detail extraction is undocumented. This clean-room remake uses four 5-tap cross blurs (axis taps only) instead of isotropic Gaussian/pyramid blurs, so diagonal detail response is slightly softer than axial response.
- **Stage radii and defaults**: base radii 0.65, 1.4, 3.0, 6.2 px, enabled stages (Fine/Small/Medium on, Coarse off), relative amounts 100/100/80/60, Sharpen Threshold default 35, Edge Sensitivity default 10 and Sharpen Radius default 100 are clean-room choices; only control names and intent come from public documentation.
- **Sharpen Threshold**: documented only as limiting sharpening on regions with already sharp, high-contrast edges and allowing higher values to sharpen sharper edges; the contrast knee `c0 = 0.03 + 0.55*T`, width 0.12, and measurement on accumulated detail magnitude are clean-room choices.
- **Edge Sensitivity**: implemented as soft magnitude coring of details (core = `0.06 * Edge Sensitivity/100`), not as explicit noise detection.
- **Channel Tuning**: Luma/Chroma split uses a 2-component decomposition of the detail vector (`Yd` vs `D - Yd`); at 100 % for all channels it is an exact identity.
- **Tonal thresholds**: forced ordered (`Shadow <= Midtone Low <= Midtone High <= Highlight`) with a minimum gap of 0.0001; weights are partition-of-unity smoothsteps of source Rec.709 luma. Range Preview uses the same weights and a ruby `(1.0, 0.1, 0.2)` mask.
- **Alpha**: blur passes operate on premultiplied RGB and the final shader divides blur and source by the centre pixel alpha; on translucent edges this is an approximation (alpha itself is never modified).
- **GPU Rendering**: compatibility enum only; every option uses the same deterministic f32 RGBA8 path.
- **Fuel**: 4 rgba32f blur passes + final shader. Each enabled blur pass = 4 neighbour taps x 3 channels (12 bilinear source reads) + center reuse; disabled passes copy with 0 taps. Final shader: 1 source read + 12 pass reads (3 channels x 4 stages) only for enabled stages, plus pure math. No loops; constant bounded work per pixel.
