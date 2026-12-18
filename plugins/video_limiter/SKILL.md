---
name: mainfx-video-limiter
description: mainfx-video-limiter usage notes for the NinoCut MainFX suite.
---

# Video Limiter

Use `com.themikudev.mainfx.video_limiter` to clip footage to legal broadcast ranges. All limits are in IRE (100 IRE = 1.0 channel value): `luminance_min`/`luminance_max` (0..100), `chroma_min`/`chroma_max` (-200..0 / 0..200, per Cb/Cr component), with toggles `limit_luminance` and `limit_chrominance`. Rec.709 Y'CbCr; chroma is clipped first, then luma via equal RGB offset, then RGB gamut. Alpha preserved. Defaults (0/100 luma, -100/100 chroma) are identity. Presets: broadcast_legal_8bit, studio_setup_7_5, chroma_only, luma_only, soft_web.
