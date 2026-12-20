---
name: mainfx-universe-channel-surf
description: mainfx-universe-channel-surf usage notes for the NinoCut MainFX suite.
---

# Channel Surf (Universe)

Use `com.themikudev.mainfx.universe_channel_surf` as a two-input Universe transition. Source is the outgoing clip A; the required image input `to` (`--effect-input to=<image>`) is the incoming clip B. Keyframe `mix` 0..100% (0 = pure source, 100 = pure `to`, both exact early-outs).

Key controls:
- `source` (enum, default "Video"): What the first part of the transition shows: the outgoing video source, generated colour bars, or black.
- `video_transition` (enum, default "Dissolve"): How the second part of the transition moves from the selected Source to the incoming input 'to': hard cut, dissolve, or slide off frame (Slide Down: clip B enters from the top while clip A exits downward; Slide Up: clip B enters from the bottom while clip A exits upward).
- `hold_ab_frames` (bool, default false): When on, pins the first 6% of Mix to an exact copy of source A and the final 6% to an exact copy of 'to', approximating the vendor's hold-first/last-frame behavior in a host-agnostic way. Exact early-outs at 0 and 100 always apply.
- `ease_in_distortion` (bool, default false): When on, multiplies the analog artifact envelope by smoothstep(0, 0.45, progress) so skew, turbulence, glow, noise and tint ease in gradually instead of appearing immediately.
- `noise` (float, default 25): Fuzziness of the shot: amplitude of deterministic animated fractal noise (2-octave fbm2) plus a chroma-noise term, scaled by the transition envelope.
- `skew` (float, default 0): Horizontal shear angle of the picture during the transition (clean-room shear = Skew * 0.35 * envelope * (y - height/2)); negative/positive values skew in opposite directions. Research compares -1 and 1.
- `brightness_flicker` (float, default 35): Amount of strobing brightness boost during the transition; gain = 1 + flicker/100 * envelope * (0.35 + 0.95 * per-frame hash) at 24 Hz.
- `glow` (float, default 25): Brightness-boosted bloom look: highlights above luma 0.35 receive an additive tonal glow scaled by Glow and the transition envelope (single-pass tonal halation, no spatial blur).
- `tint` (color, default "#4f7cff"): Colour used to tint the footage during the transition; has no effect when Tint Amount is 0.
- `tint_amount` (float, default 0): How strongly Tint colourises the footage, scaled by the transition envelope. 0 disables tint regardless of the Tint colour (research illustrates 0 and 70).
- `secondary_overlay` (bool, default false): When on, overlays a magnified, turbulence-distorted copy of the outgoing source image over the footage during the transition, blended by Overlay Mix.
- `overlay_scale` (float, default 1.6): Magnification factor of the secondary overlay image around the frame centre (higher = larger duplicated features).

Presets: `analog_roll`, `color_bars_noise`, `slide_down`, `slide_up_cut`, `double_image_surf`, `clean_switch`.

Two-phase analog-TV transition: phase 1 (Mix 0..45) shows Source (Video/Color Bars/Black); phase 2 (45..100) uses Cut/Dissolve/Slide Down/Slide Up to reach `to`. Artifacts (noise, skew, brightness flicker, tonal glow, tint, optional magnified secondary overlay, turbulence, scrolling scanlines) peak at mid-transition via `sin(pi*progress)`; with Hold A/B Frames the first/final 6% are exact copies.

Approximations: - **Fuel:** single pass, no loops over kernels or aux passes. The main path uses 4 nearest taps for clip A, 4 for clip B, 2 noise calls for turbulence, 1 `fbm2(...,2)` + 1 `noise2` for fuzz and 4 optional nearest taps for Secondary Image Overlay. Endpoints cost one nearest copy; Hold A/B pinned edges cost one nearest copy.

See README.md for the full parameter table and clean-room notes.
