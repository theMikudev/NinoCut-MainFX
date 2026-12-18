# Gradient

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_gradient` — a clean-room, single-effect remake of **Boris FX Sapphire 2027 Gradient** (`S_Gradient`, catalog `fx-sapphire-gradient`, category Gradients, Grid & Shape), implemented only from public research notes and documentation of the controls. No Boris FX source code, binaries, or presets were used.

## Behavior
Makes a smooth color gradient across the frame between the Start and End locations and colors, applies dither/noise and color controls, and optionally combines the gradient with the background clip (the implicit `source` layer) or blends through an optional Mask input.

### Research basis and clean-room choices
The public documentation documents the controls, defaults and ranges listed below but not the internal formulas. The following clean-room formulas are exact for this plugin:
1. **Coordinates** — pixel centers are mapped to centered normalized layer coordinates `nx = ((x + 0.5)/width - 0.5)*2`, `ny = ((y + 0.5)/height - 0.5)*2` (center 0,0; edges -1..+1; x right, y down). Start/End are interpreted in these coordinates. The documented defaults [0, 0.596] and [0, -0.596] therefore place Start at 79.8% down the frame and End at 20.2% down for the default white-to-black gradient.
2. **Gradient coordinate** — `t = dot(p - Start, End - Start) / |End - Start|^2`, clamped to 0..1 (degenerate Start == End gives t = 0). Endpoint colors hold outside the Start/End segment.
3. **Smooth Curve** — `t = mix(t, t*t*(3 - 2*t), smooth_curve)`; 0 is linear, 1 is a full smoothstep S-curve with zero slope at both locations.
4. **Swap Colors** — reverses the direction by evaluating the ramp at `1 - t`.
5. **Color ramp** — Start Color at t=0, End Color at t=1. Enabled mid colors (Mid Color1/2/3) are placed evenly in order at `k/(m+1)` for `m` enabled mids (1 mid at 0.5; 2 mids at 1/3 and 2/3; 3 mids at 0.25, 0.5 and 0.75), with linear RGB interpolation between knots. Mid defaults are rgb [0.7 0.7 0.7], [0.5 0.5 0.5], [0.2 0.2 0.2] per the documentation.
6. **Add Noise / pre controls** — when Add Noise > 0, a deterministic hash3 noise value `h` in [0,1) at the pixel/frame is shaped by `pat = clamp(h * pre_scale_lights, 0, 1)`, then `pat = clamp(pat + (pre_offset_darks/8) * (1 - pat), 0, 1)`. The gradient coordinate becomes `t = clamp(t + (pat - 0.5) * (add_noise / 255), 0, 1)`, so Add Noise = 1.0 adds +/- 1/255 coordinate noise tuned for 8-bit debanding. Pre Scale Lights and Pre Offset Darks only affect this noise and do nothing when Add Noise is 0.
7. **Post-color** — gradient RGB is multiplied by `scale_lights * brightness`; Offset Darks adds `(offset_darks/8) * (1 - clamp(luma, 0, 1))` to RGB (Rec.709 luma; negative value increases contrast by lowering darks more than lights). RGB is clamped to 0..1.
8. **Hue Shift / Saturation** — RGB is converted to HSL; hue is shifted by `hue_shift` revolutions (wrapped mod 1); saturation is scaled by `max(saturation, 0)` (<= 0 is monochrome), clamped to 0..1; converted back to RGB.
9. **Background and Combine** — background RGB is multiplied by Bg Brightness and clamped. Grad Only outputs the gradient alone. Mult = `bg*g`; Add = `bg+g`; Screen = `bg+g-bg*g`; Difference = `|bg-g|`; Overlay uses the background as base: `bg < 0.5 ? 2*bg*g : 1 - 2*(1-bg)*(1-g)`. Result is clamped to 0..1.
10. **Input Opacity** — **Normal** unpremultiplies the source (`rgb/alpha`, alpha 0 gives black) and uses its alpha; **All Opaque** treats the source as opaque (effective alpha 1); **As Premult** uses stored premultiplied RGB directly as background color with source alpha as opacity (clean-room interpretation).
11. **Output Opacity** — **Copy From Input** copies the effective source alpha; **All Opaque** outputs alpha 1. Output RGB is straight result multiplied by output alpha (premultiplied RGBA8).
12. **Mask (optional)** — when Use Mask is on, the Mask input is converted to a scalar (Luma: Rec.709 luminance of straight RGB after unpremultiplying; Alpha: mask alpha), optionally blurred by two separable 5-tap Gaussian passes with sigma = blur_mask pixels (taps at `k*sigma`, k=-2..2, weights `exp(-0.5*k*k)`, clamped edges; skipped when blur_mask <= 0.0501) and optionally inverted. Final straight RGB is `mix(source_straight, result, mask)` (white = effect result, black = source clip). Alpha is unchanged by the mask.

## Inputs
- **source** (implicit, role source) — the Background / current layer combined with the gradient and used as the Source clip for masking.
- **mask** (optional extra input, role matte, `--effect-input mask=<png>`) — white areas use the effect result, black areas keep the source. Evaluated only when `use_mask` is on. An unconnected mask samples as 0.

## Parameters
%%PT%%

## Clean-room extensions and omissions
- `use_mask` (bool, default false) is a NinoCut-only enable toggle: public Sapphire documentation lists the Mask input as "Defaults to None" (auto-attached when supplied), but NinoCut cannot detect whether an optional input was supplied, so enable `use_mask` when passing `mask=<png>`; off behaves as Mask = None (full effect).
- `show_start` / `show_end` are accepted for control parity; they only toggle host on-screen widgets and are no-ops in NinoCut.
- Mocha tracking/masking controls, Preset Browser buttons and host widget interaction are host-level Sapphire features and are not implemented; use NinoCut's own masking/compositing.
- `blur_mask` is modeled as a Gaussian sigma in pixels (UI bound 0..100), and `offset_darks`/`pre_offset_darks` use the clean-room `offset/8 * dark_weight` mapping because the documentation gives only the range (-8..2) and a verbal description.
- All parameters are clamped/bounded to their declared ranges; documentation ranges of "0 or greater" or "any" are bounded to reasonable UI caps (0..8, -4..4, 0..10, 0..100).

## Alpha
Input is premultiplied RGBA8. Source straight color is recovered as `rgb/alpha` (black when alpha is 0). Output is straight result multiplied by the output alpha (Copy From Input copies the effective source alpha; All Opaque sets alpha 1), so transparent pixels stay transparent black unless Output Opacity is All Opaque. The Mask input is used only for blending RGB; it does not change output alpha.

## Performance and limits
Three passes/shader total: two optional separable 5-tap mask passes (5+5 bilinear taps per pixel when `use_mask` and blur are active; skipped/nearest otherwise; the vertical pass reads only the single scalar channel of the horizontal pass) and one closed-form final shader with no loops and no source texture taps (source RGBA is read directly). Fuel is well within the 200M/frame budget at any resolution, including 64x64. Deterministic; Add Noise uses frame in its hash seed so it is stable per frame. Output is 8-bit RGBA (rgba8), same dimensions.

## Presets
- `classic_black_white` — documented defaults: white Start to black End, vertical, Grad Only.
- `sunset_vertical` — warm orange to deep purple with two mids, smooth curve 0.6, Add Noise 1.
- `ocean_diagonal` — diagonal cyan to deep blue, smooth curve 1, saturation 1.2, Add Noise 1.
- `tri_color_heat` — magenta/yellow/violet using Mid Color2, smooth curve 0.75.
- `multiply_background` — swapped warm gradient multiplied over a brightened background.
- `add_fire` — red to dark blue added over the background, brightness 1.2, saturation 1.5.
- `overlay_teal_magenta` — hue-shifted teal to magenta combined with Overlay.
- `masked_luma_noise` — Luma mask, 4 px mask blur, debanding noise (supply `--effect-input mask=<png>`).

## Build
`Build.exe --dir plugins\sapphire_gradient --check --json` then `Build.exe --dir plugins\sapphire_gradient --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
