# BCC Color Choker

NinoCut MainFX effect `com.themikudev.mainfx.bcc_color_choker` (category BCC Stylize, clean-room remake). Clean-room remake of the documented Boris FX Continuum 2027 **BCC Color Choker** filter (BCC Stylize category). Built only from the public control list in `research/parts/third_continuum.md`; no vendor source code was used. The public documentation does not publish defaults, ranges or internal formulas, so every range, default and formula below is an explicit clean-room definition.

## Function

BCC Color Choker posterizes and blurs colors in an image, channel by channel or jointly through the lock controls. Monochrome can be enabled before color processing, channels can be remapped toward target colors, viewed in isolation and softened by per-channel post blur.

## Behavior and formulas (explicit NinoCut definition)

- **Source RGB and alpha:** source colors are un-premultiplied by the pixel alpha for processing; alpha is preserved and the filtered RGB is re-premultiplied on output. Fully transparent pixels stay transparent.
- **Monochrome:** when on, each channel is replaced by Rec.709 luma `0.2126 R + 0.7152 G + 0.0722 B` before levels, choke, remap and blur.
- **Levels / Lock Levels to Red:** per channel `v = clamp((src - Input Black) / max(Input White - Input Black, 0.0001), 0, 1)`. With Lock Levels to Red on (default), Green and Blue use the red Input Black / Input White parameters; when off they read their own values.
- **Intensity:** `v = v * clamp(Red/Green/Blue Intensity, 0, 200) / 100` before posterization and remapping.
- **Choke (posterization):** each channel combines its two choke values using its Choke Mode option: Choke 1 = `c1`; Mix = `(c1 + c2)/2`; Difference = `abs(c1 - c2)`; Subtract Difference = `clamp(c1 - c2, 0, 32)`; Choke 2 = `c2`; Off = 0. The combined amount `c` (0..32) sets the number of quantization steps `N = max(1, round(32 / c))`; when `c < 0.5` posterization is skipped (identity), otherwise `v = floor(clamp(v, 0, 1) * N + 0.5) / N`. Larger choke means fewer steps: c = 1 keeps 32 steps, c = 4 keeps 8, c = 16 keeps 2, c = 32 keeps 1. With Lock Chokes to Red on (default), Green and Blue use the red Choke 1/2 and Choke Mode; when off they use their own.
- **Color Remapping / Remap Mixing:** when Color Remapping is on, each channel value `v` is combined with the matching component `rc` of its Remap color using Remap Mixing: Multiply = `v * rc`; Screen = `1 - (1 - v)(1 - rc)`; Replace = `mix(v, rc, v)`. When off, the Remap colors are not read.
- **Post Blur:** each channel with Post Blur radius > 0.5 px is softened by one 5-tap cross on the base pass: center weight 0.4 plus four axial taps at `(+/-round(radius), 0)` and `(0, +/-round(radius))` with weight 0.15 each. Radius <= 0.5 px early-outs to the unblurred center. The radius is clamped to 0..32 px.
- **View:** Composite outputs the processed RGB; Red, Green or Blue outputs that channel as grayscale (same value in R, G and B). Source alpha is preserved.
- **Mix with Original:** premultiplied blend `out = mix(filtered, source, Mix with Original / 100)`; 0 = full effect, 100 = original source.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `monochrome` | bool | false | on / off | Effect Controls | Convert to grayscale before luminance/choke processing. |
| `color_remapping` | bool | false | on / off | Effect Controls | Toggle channel remapping toward Remap colors. |
| `remap_mixing` | enum | "Multiply" | Multiply, Screen, Replace | Effect Controls | Blend used when remapping. |
| `view` | enum | "Composite" | Composite, Red, Green, Blue | Effect Controls | Output combined RGB or isolate one processed channel as grayscale. |
| `lock_levels_to_red` | bool | true | on / off | Effect Controls | Green/Blue levels follow red levels. |
| `lock_chokes_to_red` | bool | true | on / off | Effect Controls | Green/Blue choke values and mode follow red. |
| `red_intensity` | float | 100 | 0..200 % | Effect Controls | Red channel gain. |
| `remap_red_to` | color | #ff3b30 | color | Effect Controls | Red remap target color (red component used). |
| `input_black` | float | 0 | 0..1 | Effect Controls | Red (and locked) input black level. |
| `input_white` | float | 1 | 0.01..4 | Effect Controls | Red (and locked) input white level. |
| `red_choke_1` | float | 0 | 0..32 steps | Effect Controls | First red choke amount. |
| `red_choke_2` | float | 0 | 0..32 steps | Effect Controls | Second red choke amount. |
| `red_choke_mode` | enum | "Choke 1" | Choke 1, Mix, Difference, Subtract Difference, Choke 2, Off | Effect Controls | How red choke values combine. |
| `red_post_blur` | float | 0 | 0..32 px | Effect Controls | Red post-blur cross radius. |
| `green_intensity` | float | 100 | 0..200 % | Green Group | Green gain. |
| `remap_green_to` | color | #3bff6a | color | Green Group | Green remap target color (green component used). |
| `green_input_black` | float | 0 | 0..1 | Green Group | Green input black when levels are unlocked. |
| `green_input_white` | float | 1 | 0.01..4 | Green Group | Green input white when levels are unlocked. |
| `green_choke_1` | float | 0 | 0..32 steps | Green Group | First green choke when chokes are unlocked. |
| `green_choke_2` | float | 0 | 0..32 steps | Green Group | Second green choke when chokes are unlocked. |
| `green_choke_mode` | enum | "Choke 1" | Choke 1, Mix, Difference, Subtract Difference, Choke 2, Off | Green Group | Green choke combination when unlocked. |
| `green_post_blur` | float | 0 | 0..32 px | Green Group | Green post-blur cross radius. |
| `blue_intensity` | float | 100 | 0..200 % | Blue Group | Blue gain. |
| `remap_blue_to` | color | #3b7dff | color | Blue Group | Blue remap target color (blue component used). |
| `blue_input_black` | float | 0 | 0..1 | Blue Group | Blue input black when levels are unlocked. |
| `blue_input_white` | float | 1 | 0.01..4 | Blue Group | Blue input white when levels are unlocked. |
| `blue_choke_1` | float | 0 | 0..32 steps | Blue Group | First blue choke when chokes are unlocked. |
| `blue_choke_2` | float | 0 | 0..32 steps | Blue Group | Second blue choke when chokes are unlocked. |
| `blue_choke_mode` | enum | "Choke 1" | Choke 1, Mix, Difference, Subtract Difference, Choke 2, Off | Blue Group | Blue choke combination when unlocked. |
| `blue_post_blur` | float | 0 | 0..32 px | Blue Group | Blue post-blur cross radius. |
| `mix_with_original` | float | 0 | 0..100 % | Effect Controls | 0 = full effect, 100 = original source. |

## Presets

| Preset | Description |
| --- | --- |
| `classic_color_choker` | Mild 8-step choke and 2 px cross blur on all channels. |
| `mono_posterize` | Monochrome with strong choke 12 and 1.5 px blur. |
| `split_choke` | Unlocked per-channel chokes 4 / 10 / 18 with 2 px blur. |
| `difference_choke` | Difference between choke 12 and 4 with 1 px blur. |
| `neon_remap` | Monochrome, Multiply remapping to pink/green/blue targets, choke 6, 3 px blur. |
| `soft_mono_choke` | Monochrome Mix choke (10 and 2), 8 px blur, 25% original mix. |
| `red_view_levels` | Red channel view with crushed levels, gain 130%, choke 10, 1 px blur. |

## Clean-room defaults, limits and approximations

- **Defaults** (undocumented officially, chosen here): monochrome off, color remapping off, remap mixing Multiply, view Composite, levels and chokes locked to red, intensities 100%, Input Black 0, Input White 1, choke 1/2 = 0, Choke 1 mode, post blur 0 px, mix 0%, remap colors #ff3b30 / #3bff6a / #3b7dff.
- **Ranges** (undocumented officially, chosen here): intensities 0..200%, Input Black 0..1, Input White 0.01..4, choke 1/2 0..32, post blur 0..32 px, mix 0..100%.
- **Choke** is a clean-room posterization amount, not a vendor-identical formula: combined choke `c` selects `round(32/c)` quantization steps. **Subtract Difference** is approximated as `clamp(c1 - c2, 0, 32)`; the public table's wording is ambiguous. **Remap Mixing** options are not enumerated publicly; Multiply, Screen and Replace are chosen. **Remap Red/Green/Blue to** act on the matching component of each channel value (the documented behavior is terse).
- **Post Blur** is one 5-tap nearest cross, not a full Gaussian or recursive blur, so large radii show a four-spoke sampling pattern. **Red** controls sit in Effect Controls and **Mix with Original** is in Effect Controls, following sibling MainFX grouping rather than the table's apparent Blue Group typo.
- **Not implemented:** Mocha/Pixel Chooser masks, Compare Mode, Beat Reactor, host GPU rendering mode, Continuum factory presets. **Fidelity:** clean-room approximation; not pixel-identical to Boris FX Continuum.
- **Performance / fuel:** one base pass and a compositing shader; nearest pass taps only. Default settings cost 1 base pass write + 3 base pass reads (RGB) in the shader and no blur taps. Each channel with Post Blur > 0.5 px adds 4 neighbor reads (5 taps total including center). Worst case (all three blurs active) is 15 pass reads in the shader, i.e. 5 taps per channel. No loops proportional to radius. The host budget is `min(2,000,000,000, 200,000,000 + width * height * 1024)`; no render benchmark was run for this wave (no CLI renders allowed), so validate on your target size and prefer smaller regions or fewer active channel blurs if fuel is tight.
- **State / determinism:** no temporal state, no noise; output is deterministic RGBA8 at source dimensions with 32-bit float math.
