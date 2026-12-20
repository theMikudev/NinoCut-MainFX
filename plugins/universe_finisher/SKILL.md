---
name: mainfx-universe-finisher
description: mainfx-universe-finisher usage notes for the NinoCut MainFX suite.
---

# Finisher

Clean-room remake of Universe Finisher (`com.themikudev.mainfx.universe_finisher`, catalog `fx-rg-universe-finisher`): a quick DSLR image-improvement grade with tone shaping, saturation, sharpening/softening and 16 one-click looks.

## Controls and defaults

- `filter`: None (default) + 16 looks - Broadway, Florence, Victoria (documented names), Cinema Teal, Golden Hour, Arctic, Velvet, Noir, Faded Film, Punch, Pastel, Autumn, Emerald, Rose, Cyber, Coastal (clean-room substitutes for the undocumented bank).
- `filter_strength`: 0..100%, default 100; 0 is no filter. Selecting a filter never resets the manual sliders.
- `enhanced_contrast`: 0..100%, default 0. Deepens darks and lifts lights only; midtones stay untouched.
- `contrast`: -100..100, default 0 (-100 flat gray, +100 doubled around 0.5).
- `exposure`: -3..3 stops, default 0 (linear gain 2^value).
- `saturation`: -100..100, default 0 (-100 grayscale, +100 double).
- `detail`: -100..100, default 0 (positive sharpens against a 5-tap Gaussian blur, negative softens, 0 bypasses).
- Defaults are a neutral identity. No extra inputs.

## Presets

- `neutral_identity` - everything neutral.
- `dslr_clean` - Enhanced Contrast 35, Contrast 12, Exposure +0.15, Saturation 8, Detail 35.
- `broadway`, `florence`, `victoria` - the three documented filter names with light manual polish.
- `faded_film`, `noir_punch`, `cinematic_teal`, `portrait_pastel` - creative finishing looks.

## Tips

- For subtle footage cleanup start with `dslr_clean`; back off Enhanced Contrast if highlights clip.
- Combine a filter at 60-80% strength with manual Exposure/Detail tweaks to taste.
- Clean-room notes: only three filter names are public; the other 13 looks and all look tables/formulas are original approximations. Enhanced Contrast uses a piecewise S-curve active only below/above 0.5; detail uses a separable [1,4,6,4,1]/16 blur and 1.6x sharpening gain; manual operations work on straight color and re-premultiply alpha.
- Fuel: two fixed 5-tap blur passes plus a direct shader; filter stage early-outs at None/strength 0, each manual block early-outs at neutral. Costs 20 fixed taps/pixel in the blur passes and 1 center lookup for Detail.
