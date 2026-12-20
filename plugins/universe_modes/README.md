# Modes

NinoCut MainFX effect `com.themikudev.mainfx.universe_modes` — clean-room remake of Maxon / Red Giant **Universe — Modes** (Universe | Utilities, catalog `fx-rg-universe-modes`). Output: source-sized premultiplied `rgba8`.

Written only from the public research notes (`research/parts/redgiant_u03.md`); no Red Giant code, binaries or presets were used. The notes list the controls, the 21 blend modes and their qualitative descriptions, but not formulas, numeric defaults/ranges or the exact custom-equation evaluation; every formula, default, range and cap below is an explicit clean-room choice.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| background | background | no | Optional background layer, supplied with `--effect-input background=<image>`. Sampled 1:1 at source pixel coordinates by default, or across its full normalized area with bilinear filtering when Stretch Background to Fit is on. Omitted input uses the source itself as background (so mode effects become self-blends). |

## Clean-room model

1. **Layer preparation.** Source is premultiplied RGBA8; foreground straight color is `c = clamp(rgb / a, 0, 1)`. The background input is also un-premultiplied; if absent, the source's straight color and alpha are used as the background. Foreground and Background Intensity multiply straight RGB (clamped 0..1). Swap FG/BG reverses which layer is foreground (source role) and background (backdrop role).
2. **Linear.** When on, both layers' RGB pass through the sRGB EOTF before Input Color Space and blending; the final RGB is encoded back with the sRGB OETF.
3. **Input Color Space.** Applied identically to both layers:
   - RGB: unchanged.
   - RGB to HSL: packs H (normalized 0..1), S, L into R, G, B.
   - RGB to YUV: packs Y (BT.601 luma), Cb and Cr (centered at 0.5) into R, G, B.
   - HSL to RGB: interprets the stored R, G, B channels as H, S, L and converts to RGB.
   - YUV to RGB: interprets R, G, B as Y, Cb, Cr and converts to RGB.
   - RGB to Lightness: all channels become `(max(R,G,B) + min(R,G,B)) / 2`.
   - RGB to Luminance: all channels become `0.2126 R + 0.7152 G + 0.0722 B`.
4. **Blend modes.** Each mode is evaluated per channel with backdrop `b` and foreground/source `s`:
   - Normal = s; Darken = min(b,s); Multiply = b·s; Add = min(1, b+s); Lighten = max(b,s); Screen = b+s−b·s; Subtract = max(0, b−s); Difference = |b−s|; Exclusion = b+s−2bs.
   - Color Burn = `s<=0 ? 0 : b>=1 ? 1 : 1 − min(1, (1−b)/s)`; Color Dodge = `s>=1 ? 1 : min(1, b/(1−s))`.
   - Overlay = `b<0.5 ? 2bs : 1−2(1−b)(1−s)`; Hard Light = the same with b and s swapped.
   - Soft Light = W3C formula (`s<=0.5 ? b − (1−2s)b(1−b) : b + (2s−1)(D(b)−b)`, with `D(x)=((16x−12)x+4)x` for `x<=0.25`, else `sqrt(x)`).
   - Vivid Light = Color Burn with `2s` for `s<=0.5`, Color Dodge with `2s−1` above; Linear Light = `clamp(b + 2s − 1)`; Pin Light = `s<0.5 ? min(b,2s) : max(b,2s−1)`.
   - Hue, Saturation, Color, Luminosity are non-separable and use an HSL clean-room interpretation: Hue takes H from foreground and S,L from backdrop; Saturation takes S from foreground and H,L from backdrop; Color takes H,S from foreground and L from backdrop; Luminosity takes L from foreground and H,S from backdrop.
5. **A <-> B Mix.** `result = mix(A, B, mix_ab/100)` per RGB channel.
6. **Custom Blend Settings** (only when Enable Custom Blend is on). Let `c` be the blended straight RGB and `a` the source alpha. If Initial Operator is not None, each base channel is `base = op(initial_value, current_channel)`; otherwise `base = current_channel`. Operators are Add (a+b), Subtract (a−b), Multiply (a·b), Divide (a / max(|b|,1e-5)·sign-preserving), Less Than (a<b ? 1 : 0), Greater Than (a>b ? 1 : 0), min and max. Each channel formula computes `val = op(select(source) * source_multiplier, base, operator) * destination_multiplier`, where select options are Red, Green, Blue, Alpha, 1−Red, 1−Green, 1−Blue, Full On (1), Full Off (0). Routing writes `val` to Red/Green/Blue/Alpha, writes `1−val` for inverted destinations, and Full On/Off write 1/0 to that channel's own RGB slot. Unwritten RGB channels become 0; unwritten alpha keeps the source alpha. With Combine (R=G=B), the Red formula result is written to all three RGB channels and alpha is untouched.
7. **Output Color Space.** Pass Through leaves values unchanged; the other six options apply the same channel transforms as Input Color Space. If Linear is on, sRGB encoding follows. Final RGB is clamped and premultiplied by final alpha.

## Parameters

30 params across Blending, Color Space, Custom Blend, Red/Green/Blue Channel and Output groups. Key controls: `blend_mode_a`, `blend_mode_b` (21 modes each: Normal, Darken, Multiply, Color Burn, Add, Lighten, Screen, Color Dodge, Overlay, Soft Light, Hard Light, Vivid Light, Linear Light, Pin Light, Difference, Exclusion, Subtract, Hue, Saturation, Color, Luminosity), `mix_ab` (0..100, default 50), `fg_intensity` / `bg_intensity` (0..2, default 1), `swap_fg_bg`, `stretch_background`, `input_color_space`, `output_color_space`, `linear`, `custom_enable`, `initial_value`, `initial_operator`, `combine_rgb`, and per-channel `r_*`, `g_*`, `b_*` source/multiplier/operator/destination/multiplier pairs, plus `show_equations`. See `marketplace.json` for types, defaults, groups and descriptions.

## Presets

| Preset | Description |
| --- | --- |
| `normal_identity` | Neutral Normal/Normal 50% mix with unit intensities (fast identity path). |
| `screen_add` | 50/50 Screen + Add. |
| `hard_vivid` | 50/50 Hard Light + Vivid Light. |
| `multiply_burn` | 60/40 Multiply + Color Burn with fg intensity 1.1. |
| `color_luminosity` | 50/50 Color + Luminosity (nonseparable HSL approximation). |
| `linear_overlay_soft` | 60/40 Overlay + Soft Light with Linear processing. |
| `swapped_glow` | Swap FG/BG, stretch background, 50/50 Screen + Linear Light. |
| `custom_channel_shift` | Custom equations: Red = Green − Red, Green = Green + Blue, Blue = Blue + Red. |
| `yuv_blend` | Soft Light + Screen in YUV space (RGB to YUV in, YUV to RGB out). |

## Approximations and limits

- **Documented**: Background Layer, Input Color Space options (RGB / RGB to HSL / RGB to YUV / HSL to RGB / YUV to RGB / RGB to Lightness / RGB to Luminance), the 21 Blend Mode A/B options, A <-> B Mix, Foreground/Background Intensity, Swap FG/BG, Stretch Background to Fit, Custom Blend Settings controls (Initial Value, Initial Operator, Combine R=G=B, per-channel Source/Multiplier/Operator/Destination/Multiplier), Output Color Space options (Pass Through plus the same transforms), Linear, Show Equations.
- **Clean-room choices**: Background Layer is represented by the optional `background` image input (NinoCut has no timeline layer picker); absent input falls back to source. Numeric defaults/ranges (mix 50%, intensities 0..2, multipliers −4..4), BT.601 YUV packing, HSL non-separable modes, divide-by-zero guards, custom-equation evaluation order described above and preset looks are original.
- **Show Equations** is a graphical diagnostic strip, not text: a dark 14%-height bottom band with red/green/blue bar lengths proportional to `(Blend Mode A index + 1)/21`, `(Blend Mode B index + 1)/21` and 1 when Custom Blend is enabled (0 otherwise).
- **Alpha**: normal/custom-disabled output keeps source alpha and premultiplies RGB; custom destination Alpha can replace alpha. Background input alpha is used for un-premultiplication and fallback only.
- **Fuel**: single shader pass, no loops, at most 4 bilinear background samples when the optional input is used. Default/neutral and fully transparent pixels take an early-out. Constant per-pixel cost well inside the NinoCut 1.8.0 budget at HD.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_modes' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_modes' --out 'D:\fx\ninocut-fx-test\wave2\universe_modes\plugin.wasm' --json
```

License MIT. Original NinoCut DSL v3 implementation.
