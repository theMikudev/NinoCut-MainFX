---
name: mainfx-sapphire-layer
description: mainfx-sapphire-layer usage notes for the NinoCut MainFX suite.
---

# Layer

Use `com.themikudev.mainfx.sapphire_layer` to composite the Foreground (implicit source) over an optional Background clip with 24 blending modes and per-layer / result grading (clean-room Sapphire Layer remake).

- **Inputs:** source = Foreground. Optional `background` (Background layer; omitted = transparent black). Optional `matte` = Foreground opacity (overrides Foreground alpha), converted by `matte_use` = Alpha (default), Luma, All Opaque. Pass `--effect-input background=bg.png` (and optionally `matte=matte.png`).
- **Mode** (`mode`): Normal (default), Dissolve, Multiply, Screen, Overlay, Soft Light, Hard Light, Color Dodge, Color Burn, Darken, Lighten, Add, Subtract, Difference, Exclusion, Hue, Saturation, Chroma, Luminance, Linear Dodge, Linear Burn, Linear Light, Vivid Light, Pin Light. Blend functions combine Foreground as source and Background as backdrop; result uses W3C source-over with blend function.
- **Swap Inputs** (`swap_inputs`): exchanges the two clips; Fg* parameters and the Matte then affect the original Background clip and Bg* parameters affect the source layer.
- **Per-layer tone:** `fg_lights/bg_lights` (1), `fg_darks/bg_darks` (0), `fg_saturation/bg_saturation` (1), `fg_hue_shift/bg_hue_shift` (0 rev, YIQ rotation) applied after optional blur. Order: Saturation -> Hue Shift -> Lights -> Darks; clamped 0..1.
- **Blur:** `fg_blur` / `bg_blur` (0, sigma = value * min(width,height) px, 5-tap separable Gaussian on premultiplied stored values). `blur_subpixel` on (default) = fractional sigma; off = rounded. `soft_borders` on = outside-frame samples read transparent black; off = clamp to edge pixels.
- **Opacity:** `fg_opacity` (1, 0..1) scales Foreground matte/alpha. `comp_premult` on (default): Foreground RGB is premultiplied by the Matte; off: straight RGB when a separate Matte is passed. `opacity` = Normal (default, unpremultiply inputs / premultiplied output), All Opaque (alpha 1), As Premult (stored RGB already premultiplied, blended directly).
- **Result tone:** `result_lights` (1), `result_darks` (0), `result_saturation` (1), `result_hue_shift` (0 rev) applied after blending on straight result, then premultiplied.
- **Presets:** `normal_default`, `screen_blend`, `multiply_tint`, `soft_light_glow`, `linear_dodge_pop`, `hue_blend`, `dissolve_50`, `swapped_subtract`, `blurred_foreground`, `luminance_bw`. Example: `--effect-plugin com.themikudev.mainfx.sapphire_layer --effect-preset screen_blend --effect-input background=bg.png`.
- **Limits / clean-room notes:** RGBA8 premultiplied output, same dimensions. 4 blur passes (5 taps each, skipped internally when sigma rounds to 0) + shader = 5 passes. Caps: opacity 0..1, lights/darks -8..8, saturation 0..8, hue -4..4 revolutions, blur 0..4 short side. Sapphire internals are undocumented: hue shift uses YIQ rotation, blur is a 5-tap Gaussian applied before tone, Dissolve uses deterministic `hash2(x*0.731+4.37, y*0.917+9.13) < W`, and non-separable blends follow W3C ClipColor/SetLum/SetSat with luma 0.3/0.59/0.11. Mocha/tracking and host preset UI are not included.
