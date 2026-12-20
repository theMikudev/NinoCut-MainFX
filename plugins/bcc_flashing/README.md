# BCC+ Flashing

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_flashing` (BCC Film Style/Lights clean-room remake, catalog slug `bcc_flashing`, type effect).

## Clean-room note and fuel

BCC+ Flashing (Continuum 2027, BCC Film Style category) replicates a motion-picture lab process in which film receives a small extra light exposure at various developing/printing stages. The public control list documents View (Output, Shadows, Threshold), separate Shadow and Highlight groups (Brightness, Presets, Color, Position, Range), Mix with Original and GPU Rendering. Defaults, ranges and internal math are not published; this plugin supplies its own clean-room bounds, palettes and formulas.

Public vendor documentation (Boris FX Continuum 2027 effect list and documentation pages, as recorded in `third_continuum.md`) was consulted only for documented controls and intended behavior. No vendor code, presets, stock data, sprite art, formulas, or parameter defaults were used; every formula, constant, palette/profile entry, default and preset below is a clean-room choice. See the fuel/cost note at the end.

## Behavior and formulas

1. **Unpremultiply** the source RGBA8 pixel (`S = rgb / a`, clamped 0..1) and compute Rec.709 luma `L = 0.2126 R + 0.7152 G + 0.0722 B`.
2. **Shadow matte**: `w_sh = 1 - smoothstep(p_s - r_s, p_s + r_s, L)` with `p_s = shadow_position/100` and `r_s = 0.03 + 0.47 * shadow_range/100`. Range 0 gives a narrow band around Position; larger ranges widen it so more values count as shadows.
3. **Highlight matte**: `w_hl = smoothstep(p_h - r_h, p_h + r_h, L)` with `p_h = highlight_position/100` and `r_h = 0.03 + 0.47 * highlight_range/100`.
4. **Optional matte input**: when `matte` is supplied, `m = clamp(alpha_matte(x,y), 0, 1)` (bilinear); otherwise `m = 1`. It multiplies both flashing strengths in Output view.
5. **Shadow flash**: `A_s = shadow_brightness/100`, `lift = A_s * w_sh * m`; per channel `T_c = S_c + lift * C_shadow_c * (1 - S_c)`. Pure black therefore lifts by `lift * C_shadow_c`, while already bright pixels receive less lift. `C_shadow` comes from the Shadow Preset palette unless Custom is selected, in which case `shadow_color` is used.
6. **Highlight flash**: `A_h = highlight_brightness/100`, `h = A_h * w_hl * m`; per channel `H_c = T_c + h * (C_highlight_c - T_c)`. Highlights blend toward the highlight flash color, softening whites and adding a cast.
7. **Mix with Original**: `O_c = mix(H_c, S_c, mix_with_original/100)`, clamped 0..1, premultiplied by the untouched alpha, clamped to `[0, a]` by RGBA8 output.
8. **View**: `Shadows` writes `w_sh` as premultiplied grayscale; `Threshold` writes `w_hl` as premultiplied grayscale. View mattes are not multiplied by the optional matte input.
9. **Early-outs**: zero brightness on both groups, `mix_with_original = 100`, transparent pixels, or non-Output views without remaining work return the source directly (matte views aside).

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Shadows, Threshold | Effect Controls | Viewer output: Output renders the final flashed image; Shadows outputs a grayscale matte isolating the selected shadow region; Threshold outputs a grayscale matte isolating the selected highlight region. Mattes are premultiplied by source alpha. |
| shadow_brightness | float | 25 | 0..100 (%) | Shadows | Amount of light flashed into the shadows. Lifts dark tones toward shadow_color weighted by the shadow matte, raising blacks and reducing shadow contrast. 0 disables shadow flashing. |
| shadow_preset | enum | "Custom" | Custom, Neutral, Warm, Cool, Amber, Rose | Shadows | Named shadow-flash palette: Neutral (gray), Warm (soft orange), Cool (steel blue), Amber (golden), Rose (pink), or Custom to use shadow_color. |
| shadow_color | color | "#b98a6e" | color | Shadows | Shadow flash color used when shadow_preset is Custom. RGB 0..1 scaled to the shadow lift. |
| shadow_position | float | 35 | 0..100 (%) | Shadows | Tonal center (percent of source luma) that receives the most shadow flashing. Lower values concentrate the lift in deeper blacks; higher values push it into the midtones. |
| shadow_range | float | 55 | 0..100 (%) | Shadows | Width of the shadow selection around Shadow Position. Higher values consider more tonal values as shadows and soften the transition into the midtones. |
| highlight_brightness | float | 20 | 0..100 (%) | Highlights | Amount of highlight flashing. Blends bright tones toward highlight_color weighted by the highlight matte, softening whites and reducing highlight contrast. 0 disables highlight flashing. |
| highlight_preset | enum | "Custom" | Custom, Neutral, Warm, Cool, Amber, Rose | Highlights | Named highlight-flash palette: Neutral (soft white), Warm (cream), Cool (pale blue), Amber (gold), Rose (blush), or Custom to use highlight_color. |
| highlight_color | color | "#fff0dd" | color | Highlights | Highlight flash color used when highlight_preset is Custom. |
| highlight_position | float | 70 | 0..100 (%) | Highlights | Tonal center (percent of source luma) that receives the most highlight flashing. Higher values restrict the softening to the brightest whites. |
| highlight_range | float | 50 | 0..100 (%) | Highlights | Width of the highlight selection around Highlight Position. Higher values consider more tonal values as highlights. |
| mix_with_original | float | 0 | 0..100 (%) | Composite | Blends the flashed result back toward the original source: 0 = full effect, 100 = original untouched. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility | Documented BCC+ compatibility control. NinoCut WASM renders one deterministic f32 RGBA8 path for every option. |

## Presets

| Preset | Description | Parameters |
| --- | --- | --- |
| neutral_flash | No shadow or highlight flashing: exact source pass-through. | `{"shadow_brightness":0,"highlight_brightness":0,"mix_with_original":0}` |
| negative_flash | Warm low-level flash raising blacks; highlights left untouched. | `{"shadow_brightness":42,"shadow_preset":"Warm","shadow_position":35,"shadow_range":60,"highlight_brightness":0}` |
| print_flash | Balanced lab flash: gentle neutral shadow lift and softer warm whites. | `{"shadow_brightness":14,"shadow_preset":"Neutral","highlight_brightness":26,"highlight_preset":"Warm","highlight_position":70,"highlight_range":50}` |
| cool_shadows | Steel-blue shadow flash with a subtle white softening. | `{"shadow_brightness":35,"shadow_preset":"Cool","shadow_position":30,"shadow_range":55,"highlight_brightness":8,"highlight_preset":"Custom","highlight_color":"#fff0dd"}` |
| full_lab_flash | Strong golden shadow flash plus warm highlight compression. | `{"shadow_brightness":55,"shadow_preset":"Amber","shadow_position":40,"shadow_range":65,"highlight_brightness":35,"highlight_preset":"Warm","highlight_position":65,"highlight_range":55}` |
| half_mix | Full warm flash blended 50% back toward the original. | `{"shadow_brightness":40,"shadow_preset":"Warm","highlight_brightness":25,"highlight_preset":"Neutral","mix_with_original":50}` |

## Inputs and output

Only the implicit `source` plus the optional `matte` image input (`role: matte`, `required: false`, sampled bilinearly with clamp; omitted means full frame). Mattes are only used in Output view.

`rgba8`, `dimensions: same`, standard premultiplied RGBA. Source alpha is preserved and RGB is premultiplied by it.

## Caps, approximations, and fuel

- **Controls approximated**: Presets are named five-color palette tables (Neutral, Warm, Cool, Amber, Rose) plus Custom; vendor preset names/colors are not documented publicly, so no vendor preset data was used.
- **Position/Range model**: the vendor only states that Position chooses the adjusted tonal center and Range widens the selected tonal region; this remake uses symmetric smoothstep bands over Rec.709 luma, with a width mapping of `0.03 + 0.47 * range/100`.
- **Highlight flash model**: vendor highlight flashing softens whites; this remake blends highlights toward a chosen flash color, which lowers highlight contrast when the color is bright and tints when colored.
- **Alpha**: source alpha is preserved unchanged; matte views are premultiplied by source alpha. Transparent pixels never flash.
- **GPU Rendering**: documented compatibility enum only; every option uses the same deterministic RGBA8 f32 shader path.
- **Fuel**: single pass, no passes/blur/loops; constant-time per pixel (two smoothsteps, palette ternaries, arithmetic), well inside the SDK 1.8.0 per-call fuel budget.
