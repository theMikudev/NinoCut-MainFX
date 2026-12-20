---
name: mainfx-bcc-overexpose
description: mainfx-bcc-overexpose usage notes for the NinoCut MainFX suite.
---

# BCC Overexpose

Use `com.themikudev.mainfx.bcc_overexpose` to simulate stopping a film camera open: blown highlights, soft halation/bloom and creamy filmic white rolloff.

Key controls:
- `amount` 0..100% (default 50) sets how much of the image is pushed into overexposure and lowers the highlight threshold.
- `intensity` 0..400% (default 100) scales exposure gain and bloom. Keep 50-140 for natural footage; 200+ for stylized blowouts.
- `blur` 0..100% (default 25) sets highlight bloom spread via a bounded 9-tap kernel.
- `mix_with_original` 0..100% (default 100) blends back to the untouched source.

Presets: `mild_halation`, `stopped_up_plus_2`, `blown_highlights`, `soft_dream`, `flash_whiteout`, `half_mix`.

Tips:
- Animate `intensity` or `amount` with ease keyframes for a camera flash or exposure ramp; use `flash_whiteout` as the peak.
- Source alpha is preserved, so titles and transparent layers keep their shape while RGB gets brighter.
- For neutral output set `amount` or `intensity` to 0 (early-out copies the source).
