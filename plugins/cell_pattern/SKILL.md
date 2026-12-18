---
name: mainfx-cell-pattern
description: mainfx-cell-pattern usage notes for the NinoCut MainFX suite.
---

# Cell Pattern

Use `com.themikudev.mainfx.cell_pattern` to generate grayscale cellular noise patterns for backgrounds, textured mattes, transition maps, displacement maps or texture overlays (Multiply/Screen/Overlay).

Key controls:
- `cell_pattern`: Bubbles, Crystals, Pillow, Mixed Crystals, Tubular (contrast-based), Plates, Static Plates, Crystallize (sharpness-based), plus HQ Bubbles, HQ Crystals, HQ Pillow, HQ Mixed Crystals, HQ Tubular (second half-size octave for more detail).
- `size` (px, default 60), `disperse` 0..2 (0 = gridlike, 1 = full-cell jitter, >1 may cross cells), `offset` (vec2 in cell units).
- `contrast_sharpness` 0..100: contrast for curved patterns, seam sharpness for Plates/Static Plates/Crystallize.
- `overflow`: `Clip`, `Soft Clamp`, `Wrap Back` (contrast patterns only; ignored for sharpness patterns).
- `invert`, `enable_tiling` with `cells_horizontal` / `cells_vertical` (seamless repeat), `evolution` (revolutions), `cycle_evolution` + `cycle`, `random_seed`.
- `opacity` 0..100 sets generated layer alpha; RGB is the gray value. `blending_mode`: None, Normal, Add, Screen, Multiply, Overlay, Darken, Lighten.

Presets: `bubbles_matte`, `crystal_veins`, `soft_pillows`, `tubular_rings_screen`, `plates_evolved`, `static_plates_multiply`, `mixed_crystals_add`, `tiled_hq_bubbles_screen`, `crystallize_wrap`, `cycle_evolution_overlay`.

Tips:
- Animate `evolution` smoothly; enable `cycle_evolution` with `cycle` = 1 for a seamless loop. Avoid animating `random_seed` (it flashes the pattern).
- `Static Plates` keeps uniform lightness while evolving; `Plates` shifts cell lightness with Evolution.
- Use small `size` (12-24 px) for 64-128 px test frames and larger sizes for HD frames.
- Output is RGBA8 premultiplied at source dimensions.
