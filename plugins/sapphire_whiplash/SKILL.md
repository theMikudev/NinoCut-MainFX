---
name: mainfx-sapphire-sapphire-whiplash
description: mainfx-sapphire-sapphire-whiplash usage notes for the NinoCut MainFX suite.
---

# WhipLash

Use `com.themikudev.mainfx.sapphire_whiplash` for a two-input 2D whip transition with Smooth/Bounce/Snap whip-out and optional RGB lash split/blur. Required image input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip).

## Key controls

- `progress` 0..1 (default 0.5); exact early-outs at effective 0 (source) and 1 (`to`). `transition_dir` Wipe Off to Bg / Wipe On from Bg; `auto_trans=true` uses frame/(duration*fps-1).
- `shift` vec2 default [-4,0] is in 1/8 frame units (default = half-frame left). `rotate` degrees, `scale` 0..2 (1), `center` vec2 pivot offsets, `whip_out` Smooth (default) / Bounce / Snap.
- Blur: `motion_blur` 0..8 (1). RGB lash: `mix_rgb` 0..1 (0 = off), `angle`, `blur_amount` (1.25), `shift_rgb` (2), `bias` (0.5), `blur_red` (1), `blur_green` (0.5), `blur_blue` (0), `shift_red` (0.5), `shift_green` (0.25), `shift_blue` (0).
- Output: `edge_mode` Transparent / Repeat / Reflect (default), `soft_borders` bool, `brightness` (1), `offset_darks` (0), `opacity` All Opaque / Normal (default) / As Premult.
- Start with classic_whip; use rgb_lash_split or rgb_lash_diagonal for stylized color streaks; use Bounce/Snap to accent the exit.

## Presets

- `classic_whip`: Documented defaults at 50%: Shift [-4,0] (= half-frame), Smooth whip-out, Motion Blur 1, no RGB mix.
- `quarter_smooth`: 25% into a smooth horizontal whip with scale-up and rotation.
- `three_quarter_bounce`: 75% through with Bounce overshoot, brighter grade and 1.15 scale.
- `snap_whip`: Late overshoot Snap profile with a stronger 30-degree rotation and RGB lash fully mixed.
- `rgb_lash_split`: Mid-transition RGB lash split at Mix RGB 1: strong red/green shift, blue sharp, Bias 0.7, horizontal Angle 0.
- `rgb_lash_diagonal`: Diagonal 28-degree RGB streak lash with negative Bias weighting and tilted shift.
- `vertical_whip`: Vertical downward whip (Shift [0,-4]) with 1.1 scale and Reflect edges.
- `soft_center_pivot`: Pivot shifted 25% right, scale 1.25, Soft Borders on, Transparent edges and +0.05 lifted darks.

## Clean-room limits and fuel

- Sapphire documents controls and defaults but not internal formulas. The Whip Out envelopes, mapping of Shift to 1/8-frame units (so the documented default [-4,0] equals half a frame), RGB lash blur/shift pixel scales, 3-tap kernels, Bias weights and Soft Borders feather are clean-room NinoCut choices.
- The documented Shift, Rotate, Blur Amount and per-channel bounds are "any"/"0 or greater"; NinoCut bounds them (Shift -8..8, Rotate -1440..1440 deg, Blur Amount 0..8, Shift RGB/channels -8..8, channel blurs 0..4, Brightness 0..4, Offset Darks -2..2) for predictable rendering.
- Sapphire shared controls (Mocha mask/tracking, OCIO color management, Load/Save Preset, host motion blur, effect camera) are not exposed. All sampling uses nearest lookup (filter 0) only.
- Single pass, no buffers/state, nearest input sampling only. Sharp path reads 4 channels of each clip (8 reads). RGB lash path adds 3 taps x 3 channels x 2 clips = 18 reads (26 total). Pure motion-blur path uses 3 taps x 4 channels x 2 clips = 24 reads. At most 26 nearest reads per pixel, no other loops beyond the bounded 3-tap kernels. Host fuel = `min(2,000,000,000, 200,000,000 + width*height*1024)` in SDK 1.8.0; no manifest override.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_whiplash --effect-preset classic_whip --effect-input to=shot2.png`.
