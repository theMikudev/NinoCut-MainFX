# BCC Broadcast Safe

NinoCut MainFX effect `com.themikudev.mainfx.bcc_broadcast_safe` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Broadcast Safe** (catalog `fx-bcc-bcc-image-restoration-bcc-broadcast-safe`, category BCC Image Restoration), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The docs describe BCC Broadcast Safe as keeping projects color and luma safe for delivery to any broadcast market, with a **soft-knee** method that does not hard-clip by default. Applying it at the top of a comp, choosing a **Broadcast Standards** preset and rendering is the documented workflow; **Custom** exposes all controls. Documented controls include Broadcast Standards, Color Range (Automatic / Full Range / Video Range), Color Space (Rec. 601 SD / Rec. 709-1886 HD), View Mode (Final Output / Zebra Pattern / Clipped Pixels), Color Mode (RGB / YRGB / Composite / Composite + RGB / Chroma), Composite Mode (NTSC no Setup / NTSC 7.5 IRE Setup / PAL), per-group clip and knee controls, Chroma Soft/Hard Clip and GPU Rendering. Defaults, ranges, formulas and the exact standard tables are not documented.

### Clean-room model

All limiting happens in **range-relative units** (0..1) and is then encoded into the selected output range.

1. **Neutral early-out**: Broadcast Standards = Neutral leaves the source channels untouched (the default).
2. **Standards table**: each built-in standard selects clean-room Low/High luma-channel limits, Chroma magnitude limit and absolute knee widths:
   - EBU 103: Low 0.015, High 0.98, Chroma 0.42, knees 0.10/0.03/0.06, natural range Video.
   - EBU 103 Extra Safe: 0.035 / 0.94 / 0.34, knees 0.10/0.04/0.07, Video.
   - 0-100 % RGB: 0.0 / 1.0 / 0.50, hard luma/RGB clip, chroma knee 0.05, Full.
   - PAL: 0.015 / 0.94 / 0.40, knees 0.10/0.03/0.06, Video.
   - NTSC: 0.03 / 0.94 / 0.38, knees 0.10/0.04/0.06, Video.
   - NTSC No Setup: 0.0 / 0.94 / 0.40, knees 0.10/0.03/0.06, Video.
   - EBU 103 + PAL: 0.02 / 0.93 / 0.38, knees 0.09/0.03/0.06, Video.
   - EBU 103 + NTSC: 0.03 / 0.93 / 0.36, knees 0.09/0.04/0.06, Video.
   - EBU 103 + NTSC No Setup: 0.015 / 0.93 / 0.38, knees 0.09/0.03/0.06, Video.
   - Custom: uses Low Clip, Low Knee, High Clip, High Knee, Chroma Clip, Chroma Knee; Low/High are ordered if reversed, High is kept at least 0.01 above Low, and knee widths are clamped to their available headroom.
3. **Composite Mode** (Composite / Composite + RGB only): NTSC with no Setup leaves limits unchanged; NTSC with 7.5 IRE Setup raises the low floor to 0.03 and narrows chroma 5%; PAL narrows chroma 3%.
4. **Color Range**: Automatic uses the standard's natural range (Video for EBU/PAL/NTSC/combinations, Full for 0-100 % RGB and Custom). Full Range encodes into 0..1; Video Range encodes into 16/255..235/255. The limits above are applied in range-relative space before encoding.
5. **Color Space**: Rec. 601 uses Kr/Kg/Kb = 0.299/0.587/0.114; Rec. 709 uses 0.2126/0.7152/0.0722. Chroma is `hypot(Cb, Cr)` with `Cb = (B - Y)/(2*(1-Kb))`, `Cr = (R - Y)/(2*(1-Kr))`.
6. **Soft-knee limiters**: upper limit leaves values at or below `Clip - Knee` untouched, then `Clip - Knee * exp(-(v - (Clip-Knee))/Knee)` approaches Clip asymptotically (Knee 0 = hard min); lower limit is symmetric and approaches Clip from above. Outputs therefore stay inside the legal bound without a hard clip when knees are positive.
7. **Color Mode**:
   - **RGB**: per-channel soft upper/lower bounds.
   - **YRGB**: luma limiter (scale RGB by `newY/Y` to preserve hue; tiny Y uses an additive lift), then per-channel RGB bounds.
   - **Composite**: luma limiter, then chroma limiter that scales RGB toward luma. Chroma target is the smaller of the Chroma Clip limit and the chroma allowed under a composite peak cap `Y + chroma <= softUpper(Y + chroma, High)`.
   - **Composite + RGB** (default): Composite steps plus per-channel RGB bounds.
   - **Chroma**: chroma limiter only (no luma/RGB limiting or peak cap).
8. **View Mode**: compares the encoded limited RGB against the original straight RGB. **Final Output** shows the limited result. **Zebra Pattern** replaces altered pixels with 4 px diagonal stripes on an 8 px period (0.82/0.08 gray, from `mod(floor(x)+floor(y),8) < 4`); **Clipped Pixels** replaces altered pixels with magenta (1,0,1); unaltered pixels keep the limited result. These overlays are baked into the render, as the docs warn.
9. **Output**: straight limited RGB is re-premultiplied by the preserved source alpha and clamped to RGBA8.

`gpu_rendering` is accepted for control parity only; all options run the same deterministic RGBA8 WASM path. Mocha/PixelChooser masks, Compare Mode, Beat Reactor, log-file output and separate host IRE-group panels are not implemented; the single Custom Low/High/Chroma clip and knee set covers the documented range groups.

## Clean-room approximations and limits

- The docs publish no numerical tables, formulas, defaults or ranges. Every constant in the standards table, the knee widths, the 0.85/0.03/0.95/0.97 composite refinements and the diagnostic colors are clean-room choices tuned for predictable legalization, not vendor values.
- Documented IRE-oriented groups (Y-Luma Range, RGB Range, NTSC no Setup, NTSC 7.5 IRE Setup, PAL, Chroma) are consolidated into one range-relative limit set for Custom mode rather than separate per-group sliders; Composite Mode applies the small setup/chroma refinements above.
- Chroma is limited by hue-preserving scaling toward luma; there is no separate chroma Soft/Hard Clip selector.
- In an RGBA8 pipeline, **0-100 % RGB** with Automatic range is effectively an identity (source channels are already inside 0..1 and its luma/RGB knees are zero; only its chroma knee is active). Force Color Range = Video Range if a range-conversion pass is wanted.
- Zero texture taps, no loops, passes, buffers, extra inputs or state; fully closed-form per pixel.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| broadcast_standard | enum | "Neutral" | Neutral, EBU 103, EBU 103 Extra Safe, 0-100 % RGB, PAL, NTSC, NTSC No Setup, EBU 103 + PAL, EBU 103 + NTSC, EBU 103 + NTSC No Setup, Custom | Standard preset or Custom; Neutral bypasses. |
| color_range | enum | "Automatic" | Automatic, Full Range, Video Range | Output encoding range. |
| color_space | enum | "Rec. 709/1886 (HD)" | Rec. 601 (SD), Rec. 709/1886 (HD) | Luma/chroma coefficients. |
| view_mode | enum | "Final Output" | Final Output, Zebra Pattern, Clipped Pixels | Result or diagnostic overlay view. |
| color_mode | enum | "Composite + RGB" | RGB, YRGB, Composite, Composite + RGB, Chroma | Limiting domain. |
| composite_mode | enum | "NTSC with no Setup" | NTSC with no Setup, NTSC with 7.5 IRE Setup, PAL | Composite refinement. |
| low_clip | float | 0.015 | 0..1 normalized | Custom lower legal limit. |
| low_knee | float | 0.03 | 0..0.5 normalized | Custom lower soft-knee width; 0 = hard. |
| high_clip | float | 0.94 | 0..1 normalized | Custom upper legal limit. |
| high_knee | float | 0.10 | 0..0.5 normalized | Custom upper soft-knee width; 0 = hard. |
| chroma_clip | float | 0.40 | 0..0.75 normalized | Custom maximum chroma magnitude. |
| chroma_knee | float | 0.06 | 0..0.5 normalized | Custom chroma soft-knee width; 0 = hard. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented rendering preference; no output difference. |

## Presets

`ebu_103`, `ebu_103_extra_safe`, `rgb_0_100`, `pal`, `ntsc`, `ntsc_no_setup`, `ebu_103_pal`, `ebu_103_ntsc`, `ebu_103_ntsc_no_setup`, `custom_soft_gamut` (Custom, High 0.92/knee 0.12, Low 0.02/knee 0.04, Chroma 0.38/knee 0.08), `custom_hard_clip` (Custom, zero knees, Low 0.05, High 0.90, Chroma 0.36), `zebra_check` (EBU 103 Extra Safe, Zebra Pattern), `clipped_pixels_check` (EBU 103, Clipped Pixels). PAL/NTSC presets select Rec. 601; EBU presets select Rec. 709.

## Fuel and performance

SDK 1.8.0 budget per image call is `min(2,000,000,000, 200,000,000 + width*height*1024)` (about 1195 fuel/pixel at 1080x1080). The kernel has **zero texture taps**, zero loops, passes, buffers or extra inputs. Neutral is an immediate passthrough. Active pixels perform closed-form table selection, a few exp calls for soft knees and (in chroma modes) one hypot. Fuel use is small and independent of frame content. Build validation uses SDK 1.8.0 `Build.exe --check` / build.

## Files

`marketplace.json`, `effect.ncut`, `README.md`, `SKILL.md`.
