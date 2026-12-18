# BCC Tritone

Clean-room NinoCut MainFX remake of **BCC Tritone** (catalog `fx-bcc-bcc-color-and-tone-bcc-tritone`; vendor Boris FX Continuum 2027, category BCC Color and Tone). Plugin id: `com.themikudev.mainfx.bcc_tritone`.

This implementation was written only from public documentation (Boris FX Continuum documentation page for BCC Tritone and shared BCC control notes). It contains no vendor code and is not affiliated with or endorsed by Boris FX. Where the documentation gives behavior but not formulas or numeric defaults, the clean-room choice is stated below.

## Behavior

BCC Tritone builds a toned image from one source channel and maps it through a three-color range: Black Color -> Midpoint Color -> White Color.

1. **Unpremultiply.** Input RGBA is premultiplied, so straight source RGB is `rgb / alpha` (zero when alpha is 0).
2. **Input Channel.** Normalized value v in 0..1:
   - Luma = Rec.709 luma `0.2126*R + 0.7152*G + 0.0722*B` (clean-room choice; docs only say "luma").
   - Red / Green / Blue = that straight channel.
   - Luma Inverse / Red Inverse / Green Inverse / Blue Inverse = `1 - v`.
3. **Repeats and Repeat Mode.** Phase `p = v * repeats / 10`. At the default 10 the phase spans 0..1 once (normal toned image). Larger values loop the tone map; smaller values stay below 1 and fade toward Black Color. Let t be the mapped position in 0..1:
   - **Back and Forth**: `q = mod(p, 2)`; `t = q` for q <= 1, else `t = 2 - q` (black -> white -> black).
   - **Jump**: `t = fract(p)` (black -> white, then jumps back to black).
4. **Tone map.**
   - Use Midpoint Color on (tritone): with m = Midpoint, if `t <= m`, `color = mix(Black, Midpoint, t/m)`; otherwise `color = mix(Midpoint, White, (t-m)/(1-m))`. At t = 0 output is Black Color, at t = m it is Midpoint Color, at t = 1 it is White Color.
   - Use Midpoint Color off (tint): `color = mix(Black, White, t)`; Midpoint and Midpoint Color are ignored.
   - Midpoint is normalized 0..1 (0..1 corresponds to the documented 0..255 input channel value). Midpoint splits the mapped phase t (identical to the input value at default repeats = 10).
5. **Output Channels.**
   - RGB, Red, Green, Blue, Red and Green, Red and Blue, Green and Blue: replace the selected straight RGB channels with the tone-map channels; other RGB channels stay as source.
   - Difference: each RGB channel becomes `abs(tone - source)` (clean-room use of the standard BCC "difference between filtered and source" wording).
   - Alpha: RGB stays source; alpha becomes `alpha * luma(tone color)` (clean-room interpretation, keeps fully transparent pixels transparent).
6. **Alpha and premultiplication.** RGB modes preserve source alpha. Filtered straight RGB is re-premultiplied by the output alpha before writing. Source alpha is clamped to 0..1.
7. **Mix with Original.** Final premultiplied RGBA = `mix(filtered, source, mix_with_original/100)`; 0 = full effect, 100 = original. All parameters are animatable except the two enums and the bool.

## Defaults

Exact name BCC Tritone; defaults are Black Color #000000, Midpoint Color #3b78c3 (blue), Use Midpoint Color on, White Color #ffffff, Midpoint 0.5, Input Channel Luma, Output Channels RGB, Repeats 10, Repeat Mode Back and Forth, Mix with Original 0. The documentation states that the default is Luma-driven with black at black, white at white and blue-toned grays; the exact default blue hex, the 0.5 midpoint and the Rec.709 luma weights are clean-room choices.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| black_color | color | "#000000" | color | Output color when the mapped Input Channel value is 0 (black). |
| midpoint_color | color | "#3b78c3" | color | Output color at the Midpoint when Use Midpoint Color is on (default blue midtone). |
| use_midpoint_color | bool | true | bool | On = tritone Black -> Midpoint Color -> White; off = two-color tint Black -> White. |
| white_color | color | "#ffffff" | color | Output color when the mapped Input Channel value reaches 1.0 (255). |
| midpoint | float | 0.5 | 0..1 | Normalized tone position (0..1 = 0..255) where Midpoint Color is output; below blends Black to Midpoint, above blends Midpoint to White. |
| input_channel | enum | "Luma" | Luma, Red, Green, Blue, Luma Inverse, Red Inverse, Green Inverse, Blue Inverse | Source channel used to drive the tone map; Inverse variants use 1 - value. |
| output_channels | enum | "RGB" | RGB, Red, Green, Blue, Red and Green, Red and Blue, Green and Blue, Difference, Alpha | Channels processed by the tone map; Difference outputs /tone - source/ per RGB channel; Alpha tones the alpha channel only. |
| repeats | float | 10 | 0..50 | Tone map length: 10 = one full Black-to-White pass; higher values loop, lower values fade toward Black Color. |
| repeat_mode | enum | "Back and Forth" | Back and Forth, Jump | How repeats loop: Back and Forth reflects Black-to-White-to-Black; Jump restarts at Black Color. |
| mix_with_original | float | 0 | 0..100 (percent) | 0 = fully toned result, 100 = original source. |

## Limits, caps and approximations

- Closed-form, single pass, zero extra texture taps (only the source channels are read): O(1) work per pixel, well inside the 200M fuel budget.
- No loops regardless of Repeats (0..50); Repeat modes are computed analytically with mod/fract.
- Documented vendor controls not implemented: Mocha/Pixel Chooser masking, Compare Mode, host GPU Rendering mode, factory FX Browser presets. Use an external NinoCut matte/mask pipeline for region limiting.
- Input Channel options exclude Pixel Chooser; only Luma/RGB and their inverses are provided.
- Output Channels options follow the documented "RGB combinations, Difference, and Alpha" description; the exact vendor menu order and the Alpha-mode formula are undocumented and use the clean-room definitions above.
- Output format is rgba8 with source dimensions; alpha is preserved in RGB modes and blended by Mix with Original.

## Clean-room sources

- https://borisfx.com/documentation/continuum/bcc-tritone/
- https://borisfx.com/documentation/continuum/bcc-common-controls/
- https://borisfx.com/products/continuum/

License: MIT (plugin code and docs). BCC and Continuum are trademarks of Boris FX; this project is an independent clean-room implementation.
