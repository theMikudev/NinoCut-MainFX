# Chromatic Glow

NinoCut MainFX clean-room remake of **Universe - Chromatic Glow** (Maxon / Red Giant Universe, category Blurs and Glows, catalog fx-rg-universe-chromatic-glow, plugin id com.themikudev.mainfx.universe_chromatic_glow). Output: source-sized premultiplied rgba8.

Written only from public research notes (research/parts/redgiant_u01.md, research/docs/maxon/Blurs-and-Glows-chromatic-glow.md); no Red Giant code, binaries or presets were used. The notes name the controls and describe the Threshold map, RGB splitting and per-channel groups, but publish no formulas, numeric defaults/ranges or preset names; all defaults, ranges, formulas and preset looks below are explicit clean-room choices.

## Behavior

1. **Threshold map (cg_prep, rgba32f).** Unpremultiply source RGB; drive v = Rec.709 luminance * alpha. Effective threshold thr = Threshold * (1 - 0.75 * Highlight Cutoff) (raising Highlight Cutoff expands the glowing area). Window half-width tb = Threshold Blur * 0.04; gate = smoothstep(max(thr - tb, 0), min(thr + tb, 1), v) (hard step if the window collapses). Color From Source c: weight w = gate * (0.08 + 0.92*c); pass RGB = w * mix(luminance, source RGB, c) * alpha (so c = 0 leaves a faint 8% neutral residual, c = 100 keeps source colour), pass alpha = gate (the displayed threshold map).
2. **Per-channel blur (cg_rh, cg_rv, cg_gh, cg_gv, cg_bh, cg_bv, rgba32f).** Six passes: each colour channel is blurred horizontally then vertically with a normalized 5-tap Gaussian (weights 0.054488685, 0.244201342, 0.402619947 at offsets -2s, -s, 0, +s, +2s; nearest pass sampling, clamp addressing). Channel sigma: horizontal s_h = Glow Radius * 0.40 + 0.5 * Blur H, vertical s_v = Glow Radius * 0.40 + 0.5 * Blur V. Sigma < 0.05 copies the input through (Glow Radius 0 and Blur 0 give sharp-edged highlights).
3. **Channel placement and colour (shader).** Channel offsets in pixels: Radius X/Y contribute +4*(Radius X, Radius Y) to red and -4*(Radius X, Radius Y) to blue (green stays centred). RGB Split H/V contribute +0.6*Split H and +0.6*Split V to red and the negative to blue. Per-channel Shift Horizontal/Vertical add directly. Each channel samples its final blur pass at its offset and is scaled by Mix/100 (allow >100 for stronger presence). Gain = Intensity * (1 + Boost * 0.04). Tint multiplies each channel by mix(1, Tint, Tint Strength/100).
4. **Mask (optional).** Centre = mask_position * (width, height); base half sizes = mask_width/2, mask_height/2 (mask_height follows mask_width when linked) plus Radius on both half-axes; rotate by mask_rotation. Signed field d = min(hw - |lx|, hh - |ly|) for Rectangle, (1 - hypot(lx/hw, ly/hh)) * min(hw, hh) for Ellipse. Feather f = Feather Size/100 * min(hw, hh); direction dir = Feather Direction/100; mask = smoothstep(-f*max(dir,0), f*(1 - dir), d). Invert flips; Show Masked Area outputs the grayscale mask opaque (Use Mask required). The glow RGB is multiplied by the mask.
5. **Blend.** Glow G (clamped 0..1), original straight S. blended = blend(S, G, Blend Mode) with Normal, Add, Screen, Multiply, Overlay, Soft Light, Hard Light, Difference, Exclusion, Lighten, Darken, Color Dodge, Color Burn. bw = Blend with Original/100; out straight = mix(G, blended, bw); glow alpha ga = max(G); out alpha = mix(ga, sa + ga*(1 - sa), bw); premultiplied output = out straight * out alpha. bw = 0 outputs the glow alone.
6. **Show Threshold** outputs the gate map as opaque grayscale.

## Parameters
| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| threshold | float | 0.5 | 0..1 | Modify the Effect | Brightness level above which pixels feed the glow (documented examples 0.50 and 0.95). Applied to premultiplied luminance. |
| highlight_cutoff | float | 0.2 | 0..1 | Modify the Effect | Expands where the glow is present in the image; raises the effective threshold by lowering it: eff = threshold * (1 - 0.75 * highlight_cutoff). |
| threshold_blur | float | 1.2 | 0..10 | Modify the Effect | Softness of the threshold boundary (window half-width = threshold_blur * 0.04); the documented example value is 1.2. |
| show_threshold | bool | false | bool | Modify the Effect | Displays the extracted brightness/threshold map as opaque grayscale instead of the glow (documented viewing aid). |
| intensity | float | 1 | 0..5 | Modify the Effect | Glow brightness/strength multiplier. |
| boost | float | 10 | 0..100 | Modify the Effect | Overall glow brightness boost (documented examples 0, 10, 100); gain = 1 + boost * 0.04. |
| glow_radius | float | 25 | 0..100 | Modify the Effect | Glow spread; base blur sigma = Glow Radius * 0.40 px (documented examples 10 and 50). |
| radius_x | float | 2 | 0..10 (x4 px) | Modify the Effect | Horizontal chromatic radius separation in pixels x 4; red moves +, blue moves - (documented examples 0 and 5). |
| radius_y | float | 1 | 0..10 (x4 px) | Modify the Effect | Vertical chromatic radius separation in pixels x 4; red moves +, blue moves - (documented examples 0 and 5). |
| rgb_split_h | float | 0 | -100..100 (px x 0.6) | Modify the Effect | Horizontal RGB split: red shifts +0.6 px, blue -0.6 px per unit (documented example 70). |
| rgb_split_v | float | 0 | -100..100 (px x 0.6) | Modify the Effect | Vertical RGB split: red shifts +0.6 px, blue -0.6 px per unit (documented keyframed range -100..100). |
| color_from_source | float | 75 | 0..100 (%) | Color | How strongly source colour drives the glow: 100 = source colour, 0 = neutral faint residual (8% strength, documented as almost removes the glow but not quite). |
| tint | color | #ffffff | color | Color | Glow tint colour (white = neutral); strength controlled by Tint Strength. |
| tint_strength | float | 0 | 0..100 (%) | Color | Strength of the multiplicative Tint applied to the glow. |
| red_shift_h | float | 0 | -200..200 (px) | Red Channel | Red channel glow shift along x in pixels. |
| red_shift_v | float | 0 | -200..200 (px) | Red Channel | Red channel glow shift along y in pixels. |
| red_blur_h | float | 0 | 0..100 | Red Channel | Extra horizontal blur sigma for the red channel glow (adds 0.5 px per unit). |
| red_blur_v | float | 0 | 0..100 | Red Channel | Extra vertical blur sigma for the red channel glow (adds 0.5 px per unit). |
| red_mix | float | 100 | 0..200 (%) | Red Channel | Mix strength of the red glow channel on the layer (default 100). |
| green_shift_h | float | 0 | -200..200 (px) | Green Channel | Green channel glow shift along x in pixels. |
| green_shift_v | float | 0 | -200..200 (px) | Green Channel | Green channel glow shift along y in pixels. |
| green_blur_h | float | 0 | 0..100 | Green Channel | Extra horizontal blur sigma for the green channel glow (adds 0.5 px per unit). |
| green_blur_v | float | 0 | 0..100 | Green Channel | Extra vertical blur sigma for the green channel glow (adds 0.5 px per unit). |
| green_mix | float | 100 | 0..200 (%) | Green Channel | Mix strength of the green glow channel on the layer (default 100). |
| blue_shift_h | float | 0 | -200..200 (px) | Blue Channel | Blue channel glow shift along x in pixels. |
| blue_shift_v | float | 0 | -200..200 (px) | Blue Channel | Blue channel glow shift along y in pixels. |
| blue_blur_h | float | 0 | 0..100 | Blue Channel | Extra horizontal blur sigma for the blue channel glow (adds 0.5 px per unit). |
| blue_blur_v | float | 0 | 0..100 | Blue Channel | Extra vertical blur sigma for the blue channel glow (adds 0.5 px per unit). |
| blue_mix | float | 100 | 0..200 (%) | Blue Channel | Mix strength of the blue glow channel on the layer (default 100). |
| blend_with_original | float | 100 | 0..100 (%) | Composite | Strength of the original layer blended with the glow according to Blend Mode (0 = glow only, 100 = full blend). |
| blend_mode | enum | Screen | Normal, Add, Screen, Multiply, Overlay, Soft Light, Hard Light, Difference, Exclusion, Lighten, Darken, Color Dodge, Color Burn | Composite | Blending mode used to composite the Chromatic Glow result over the original image. |
| use_mask | bool | false | bool | Mask | Constrains the glow to the selected mask shape. |
| show_masked_area | bool | false | bool | Mask | Outputs the mask matte as opaque grayscale (Use Mask must be enabled). |
| mask_shape | enum | Ellipse | Ellipse, Rectangle | Mask | Mask shape: ellipse or rectangle. |
| mask_position | vec2 | [0.5, 0.5] | normalized vec2 | Mask | Mask centre in normalized layer coordinates; Point A/B mask extents are modeled by mask_width/mask_height and mask_position. |
| mask_width | float | 600 | 1..4096 (px) | Mask | Mask width in pixels. |
| mask_height | float | 400 | 1..4096 (px) | Mask | Mask height in pixels. |
| link_width_height | bool | false | bool | Mask | When enabled, Mask Height follows Mask Width. |
| mask_radius | float | 0 | 0..500 (px) | Mask | Spreads the mask outward from its centre by this many pixels on both half-axes. |
| mask_rotation | float | 0 | -180..180 (degrees) | Mask | Mask rotation in degrees. |
| feather_mask | float | 20 | 0..100 (%) | Mask | Feather size: edge softness as a percentage of half the smaller mask dimension (0 = sharp edge). |
| feather_direction | float | 0 | -100..100 | Mask | Feather direction: negative contracts the feathered gradient toward the mask centre, positive expands it toward/outside the edges. |
| invert_mask | bool | false | bool | Mask | Glow occurs outside the mask shape instead of inside. |

## Presets
| Preset | Description |
| --- | --- |
| rainbow_gleam | Rainbow Gleam style: wide red/blue chromatic fringe screened over the footage. |
| neon_cyan_magenta | Cyan/magenta split neon glow with channel shifts and cyan tint. |
| prism_split | Shooter-style lateral prism split with strong horizontal RGB separation. |
| soft_rainbow | Soft low-threshold rainbow diffusion blended with Soft Light. |
| red_blue_haze | Wide offset red and blue glow streaks with extra channel blur. |
| golden_halo | Warm golden star-like halo with tint strength 65%. |
| masked_rainbow | Rainbow glow confined to a feather-edged elliptical mask. |
| boost_bloom | Maximum Boost showcase for solid neon-like bloom. |

## Clean-room approximations

- **Documented**: Threshold (examples 0.50, 0.95), Highlight Cutoff, Threshold Blur (example 1.2), Show Threshold, Intensity, Boost (0, 10, 100), Glow Radius (10, 50), Radius X/Y (0 and 5 examples), RGB Split H/V (H example 70, V keyframed -100..100), Color From Source (0 almost removes glow), Tint, Tint Strength, Red/Green/Blue Channel Shift Horizontal/Vertical, Blur H/V, Mix (default 100), Blend with Original, Blend Mode, Mask group (Use Mask, Show Masked Area, Shape Ellipse/Rectangle, Invert, Point A/Point B, Radius, Feather Size, Feather Direction).
- **Clean-room choices**: all numeric defaults/ranges, the threshold formula and Highlight Cutoff scaling (0.75), window half-width factor 0.04, Color From Source residual 8%, 5-tap Gaussian with nearest pass sampling, pixel scales (Radius X/Y x 4 px, Split H/V x 0.6 px), per-channel blur adding 0.5*Blur px to Glow Radius*0.4 sigma, channel anchoring (red +, blue -, green centre), gain formula 1 + Boost*0.04, multiplicative tint, the mask math and Feather Direction window, Point A/Point B being represented by mask_position/mask_width/mask_height, and all preset names/looks (rainbow_gleam is an original look inspired by the documented Rainbow Gleam preset mention).
- Offsets are applied at nearest-pass sampling; channel mixes above 100 can clip at 1.

## Fuel and limits

- Passes: 7 rgba32f passes + final shader = the SDK maximum of 8.
- Per pixel: cg_prep 4 source reads; each of the six channel blur passes costs 5 nearest pass reads (30 total, or 1 per pass when sigma < 0.05); shader reads 3 final pass channels + 4 source channels + 1 gate. No loops, buffers, state or extra inputs; all loops are statically unrolled 5-tap kernels and nearest sampling only.
- Cost is constant per pixel independent of Glow Radius, shifts and mask; designed for the SDK 1.8.0 fuel budget min(2B, 200M + px*1024). Build-only validation (no CLI renders were run).

## Build

    Build.exe --dir plugins\universe_chromatic_glow --check --json
    Build.exe --dir plugins\universe_chromatic_glow --out D:\fx\ninocut-fx-test\wave7\universe_chromatic_glow\plugin.wasm --no-package --json

License MIT. Original NinoCut DSL v3 clean-room implementation from public research notes.
