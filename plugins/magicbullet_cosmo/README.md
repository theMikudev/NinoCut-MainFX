# Magic Bullet Cosmo II

NinoCut MainFX clean-room effect `com.themikudev.mainfx.magicbullet_cosmo` (catalog slug `magicbullet_cosmo`, type effect).

## Clean-room note

Magic Bullet Cosmo II is a Maxon (Red Giant) cosmetic-cleanup plug-in. Public documentation describes its controls (Skin Sample, Selection Offset, Selection Tolerance, Show Selection, Skin Smooth, Preserve Detail, Preserve Contrast, Sharpen Texture, Restore Noise, Automatic Color Correct, Skin Yellow/Pink, Skin Color Unify, Show Skin Overlay, Strength) but publishes no algorithms, defaults, ranges, color models or presets. This plugin is a clean-room reconstruction with independent formulas, constants, presets and synthetic defaults. It is a spatial bilateral/color-balance approximation, not a face-aware frequency-separation system.

## Behavior and formulas

**Pipeline**: straight (unpremultiplied) RGB. Pass `mc_bilateral` (rgba32f): radius `rad = 1 + floor(1.999*sm)` px (1 for Skin Smooth < 50, 2 otherwise), range sigma `sig = 0.05 + 0.16*sm` where `sm = skin_smooth/100`. Samples center, left, right, up, down (5-tap cross); weight center = 1.0, each neighbor = `0.25*exp(-0.5*((L_n - L_c)/sig)^2)`; output is the weighted average of of straight RGB. Final shader: unpremultiply -> skin mask -> (Show Selection view) -> smooth/detail/contrast/noise -> skin color -> Strength -> optional overlay -> clamp/premultiply by untouched alpha.

**Skin selection**: `tgt = frac(hue(skin_sample) + 0.16*selection_offset/100)`; tolerance half-window `tw = 0.03 + 0.12*selection_tolerance/100`; `dh` = circular hue distance `min(|h-tgt|, 1-|h-tgt|)`; `mask = (1-smoothstep(tw, tw+0.035, dh)) * smoothstep(0.02,0.09,chroma) * smoothstep(0.06,0.20,L) * (1-smoothstep(0.90,1.0,L))` where `chroma = max-min`. Default sample `#d99a75` (RGB 0.851,0.604,0.459) has hue ~0.062 (~22 deg).

**Show Selection**: outputs `r=g=b=mask*alpha`, `a=alpha` and skips all other processing.

**Smoothing and detail**: `detail = source - bilateral`. Preserve Contrast: `l_rest = L_sm + 0.70*pc*(L_src - L_sm)`, `scale = clamp(l_rest/max(L_sm,0.03), 0.45, 1.65)`, `base = bilateral * scale`. Preserve Detail and Sharpen Texture add `(0.85*pd + 0.90*st) * detail` to the base. Restore Noise adds `0.06*rn*mask*n` where `n = hash3((x+0.5)*1.37 + frame*17.31, (y+0.5)*1.71 + frame*9.17, 4.2)*2-1`.

**Skin Color**: Automatic Color Correct scales the sample color to current luma `target_c = clamp(sample_c * L / max(L_sample,0.05), 0, 1)` and blends 35%*acc*mask toward it. Skin Color Unify computes the luma-scaled target chroma `target_c - L` and mixes 65%*su*mask of the pixel chroma toward it. Skin Yellow/Pink: `p = max(syp,0)*mask`, `n = max(-syp,0)*mask`; `R += 0.050p+0.020n`, `G += -0.025p+0.045n`, `B += 0.040p-0.055n`. Color steps apply across the image weighted by the skin mask (not only to smoothed pixels).

**Strength / overlay**: `out = mix(source, clamp(processed), strength/100)` in straight RGB. When `show_skin_overlay` is on, pixels with `mask > 0.35` on an 8-pixel grid (`mod(floor(x),8) < 1` or `mod(floor(y),8) < 1`) blend 85% toward RGB (0.15,1.00,0.35) after Strength. Early-outs: Strength 0 or alpha 0 returns the source unchanged; Show Selection returns the mask.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `skin_sample` | color | #d99a75 | #d99a75 | Skin Selection | Skin color to isolate (eyedropper sample color). Its hue defines the skin-selection target; independent of strength. |
| `selection_offset` | float | 0 | -100..100 | Skin Selection | Rotates the hue of the current skin sample to fine-tune the selected hue: value/100 * 0.16 turns of hue (about plus/minus 57 degrees). |
| `selection_tolerance` | float | 50 | 0..100 | Skin Selection | Widens or narrows the range of hues around the offset sample: half-window = 0.03 + 0.12*tolerance/100 of the hue circle, with a 0.035 soft edge. |
| `show_selection` | bool | false | on / off | Skin Selection | Displays the skin-selection matte as a premultiplied grayscale image (diagnostic view; overrides the grade while on). |
| `skin_smooth` | float | 40 | 0..100 | Skin Smoothing | Overall smoothing applied inside selected skin regions. Drives the 5-tap bilateral pass radius (1 px below 50, 2 px at 50 and above) and range sigma 0.05 + 0.16*smooth/100. |
| `preserve_detail` | float | 50 | 0..100 | Skin Smoothing | Brings fine detail (fine lines, eyelashes) back after smoothing: adds 0.85 * preserve_detail/100 of the source-minus-smoothed high-pass back into skin pixels. |
| `preserve_contrast` | float | 50 | 0..100 | Skin Smoothing | Restores luminance contouring lost to smoothing: blends smoothed luma 70% back toward source luma (scaling factor clamped 0.45..1.65) per preserve_contrast/100. |
| `sharpen_texture` | float | 0 | 0..100 | Skin Smoothing | Sharpens residual fuzziness by re-adding 0.90 * sharpen_texture/100 of the source high-pass detail to the smoothed skin. |
| `restore_noise` | float | 0 | 0..100 | Skin Smoothing | Brings back fine noise/grain on the smoothed skin: deterministic per-pixel, per-frame signed hash noise with amplitude 0.06 * restore_noise/100 limited to the skin mask. |
| `automatic_color_correct` | float | 50 | 0..100 | Skin Color | Pulls skin pixels toward the sampled skin color at matching luma: blends 35% * automatic_color_correct/100 toward the luma-scaled sample color, weighted by the skin mask. |
| `skin_yellow_pink` | float | 0 | -100..100 | Skin Color | Shifts selected skin between yellow (negative) and pink (positive) without changing non-skin pixels: R += 0.050p+0.020n, G += -0.025p+0.045n, B += 0.040p-0.055n (p/n = positive/negative amount * mask). |
| `skin_color_unify` | float | 50 | 0..100 | Skin Color | Reduces variance in selected skin hues: blends 65% * skin_color_unify/100 of each skin pixel's chroma toward the luma-scaled sampled skin chroma direction, weighted by the skin mask. |
| `show_skin_overlay` | bool | false | on / off | Diagnostics | Draws a visible 8-pixel grid over pixels in the selected skin range. In NinoCut it is rendered in the output whenever on; switch off for final output. |
| `strength` | float | 100 | 0..100 | Output | How much Cosmo's result overlays onto the footage: 0% is an exact pass-through, 100% applies the full cosmetic cleanup. |

## Presets

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `natural_cleanup` | Balanced everyday skin cleanup with moderate smoothing, preserved detail and mild color unification. | `{"skin_sample":"#d99a75","selection_offset":0,"selection_tolerance":50,"show_selection":false,"skin_smooth":35,"preserve_detail":55,"preserve_contrast":55,"sharpen_texture":10,"restore_noise":15,"automatic_color_correct":55,"skin_yellow_pink":0,"skin_color_unify":50,"show_skin_overlay":false,"strength":100}` |
| `glamour_smooth` | Strong editorial smoothing with united color, light texture sharpen and restored noise for a polished complexion. | `{"skin_smooth":85,"preserve_detail":25,"preserve_contrast":35,"sharpen_texture":20,"restore_noise":10,"automatic_color_correct":60,"skin_color_unify":65,"strength":100}` |
| `detail_retain` | Conservative retouch that keeps pores and fine lines while evening out skin tone. | `{"skin_smooth":60,"preserve_detail":85,"preserve_contrast":70,"sharpen_texture":25,"restore_noise":25,"automatic_color_correct":40,"skin_color_unify":35,"strength":100}` |
| `warm_peach` | Warmer, slightly pinker skin with stronger automatic color matching to the sampled tone. | `{"skin_sample":"#d99a75","skin_smooth":45,"preserve_detail":55,"preserve_contrast":55,"skin_yellow_pink":40,"automatic_color_correct":70,"skin_color_unify":60,"strength":100}` |
| `deep_skin_tone` | Example tuning for deeper skin: darker sample color, wider tolerance and gentle smoothing. | `{"skin_sample":"#8d5a45","selection_offset":0,"selection_tolerance":65,"skin_smooth":40,"preserve_detail":60,"preserve_contrast":60,"automatic_color_correct":45,"skin_color_unify":45,"strength":100}` |
| `mask_check` | Diagnostic preset: shows the skin-selection matte for tuning Skin Sample, Offset and Tolerance. | `{"show_selection":true,"selection_tolerance":50}` |
| `neutral_bypass` | Pass-through: Strength 0 leaves the source untouched. | `{"show_selection":false,"show_skin_overlay":false,"strength":0}` |

## Limitations, approximations and fuel

- **Approximations**: Cosmo II's vendor skin detection, face tracking, frequency separation and blemish removal are not replicated. This plugin uses a hue/chroma/luma skin window around `skin_sample` (non-skin warm surfaces such as wood or terracotta can be selected - use Offset/Tolerance or Show Selection), and a 5-tap cross bilateral filter (center + 4 neighbors at 1-2 px). Blemish removal is only implicit through smoothing; there is no temporal analysis or landmark tracking.
- **Fuel**: two passes (one rgba32f bilateral pass with 5 source taps per pixel, one final shader). The bilateral pass always runs regardless of Strength; no loops, no extra inputs, comfortably inside the default 1024 fuel-per-pixel allowance.
- **Show Selection / Show Skin Overlay** are diagnostic outputs that replace or draw on the visible image; disable them for final renders.
