---
name: mainfx-3d-glasses
description: mainfx-3d-glasses usage notes for the NinoCut MainFX suite.
---

# 3D Glasses

Use `com.themikudev.mainfx.3d_glasses` to combine a Left View (the source layer) with a same-size Right View supplied as required image input `right` (`--effect-input right=right.png`). 3D View options: `Stereo Pair (Side by Side)`, `Over Under`, `Interlace Upper L Lower R`, `Red Green LR`, `Red Blue LR` (red/cyan), `Balanced Red Green LR`, `Balanced Red Blue LR`, `Balanced Colored Red Blue`. Scene Convergence and Vertical Alignment (Units Pixels or % of Source) shift the eyes only in non-layout modes; Swap Left-Right flips the views in every mode; Balance 0..200 suppresses ghosting in Balanced modes (100 = full equalization). Output is fixed at source size. Presets: ${presets.map(p => p.name).join(', ')}.
