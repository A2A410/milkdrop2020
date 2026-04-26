# MilkDrop Preset Keys and Values Reference

This document lists the keys (parameters) used in `.milk` files, categorized by their function.

## General Parameters

| Key | Type | Description |
| :--- | :--- | :--- |
| `fRating` | float | Preset rating (0..5) |
| `fGammaAdj` | float | Gamma adjustment (brightness) |
| `fDecay` | float | Image decay (fade to black); 1.0=none, 0.9=strong |
| `fVideoEchoZoom` | float | Zoom factor for the video echo effect |
| `fVideoEchoAlpha` | float | Opacity of the video echo layer |
| `nVideoEchoOrientation` | int | Orientation of video echo (0..3) |
| `bRedBlueStereo` | bool | Red/Blue stereo mode |
| `bBrighten` | bool | Nonlinear brightening (sqrt) |
| `bDarken` | bool | Nonlinear darkening (square) |
| `bSolarize` | bool | Solarize effect |
| `bInvert` | bool | Invert colors |
| `fShader` | float | Amount of "hue shader" effect |
| `b1n`, `b2n`, `b3n` | float | Blur 1, 2, 3 minimum thresholds |
| `b1x`, `b2x`, `b3x` | float | Blur 1, 2, 3 maximum thresholds |
| `b1ed` | float | Blur 1 edge darkening amount |

## Waveform Parameters (Built-in)

| Key | Type | Description |
| :--- | :--- | :--- |
| `nWaveMode` | int | Waveform type (0..7) |
| `bAdditiveWaves` | bool | Additive blending for waves |
| `bWaveDots` | bool | Draw wave as dots instead of lines |
| `bWaveThick` | bool | Double thickness for wave lines/dots |
| `bModWaveAlphaByVolume` | bool | Modulate wave opacity by audio volume |
| `bMaximizeWaveColor` | bool | Scale wave colors to maximum intensity |
| `fWaveAlpha` | float | Base wave opacity |
| `fWaveScale` | float | Wave amplitude scale |
| `fWaveSmoothing` | float | Wave smoothing amount |
| `fWaveParam` | float | Mystery parameter (varies by wave mode) |
| `fModWaveAlphaStart` | float | Volume threshold for alpha modulation start |
| `fModWaveAlphaEnd` | float | Volume threshold for alpha modulation end |
| `wave_r`, `wave_g`, `wave_b` | float | Wave color (RGB) |
| `wave_x`, `wave_y` | float | Wave position |

## Motion Vectors

| Key | Type | Description |
| :--- | :--- | :--- |
| `nMotionVectorsX` | float | Number of vectors in X direction |
| `nMotionVectorsY` | float | Number of vectors in Y direction |
| `mv_dx`, `mv_dy` | float | Motion vector placement offset |
| `mv_l` | float | Motion vector length |
| `mv_r`, `mv_g`, `mv_b`, `mv_a` | float | Motion vector color and opacity |

## Motion Parameters (Per-Vertex/Global)

| Key | Type | Description |
| :--- | :--- | :--- |
| `zoom` | float | Global zoom factor |
| `rot` | float | Global rotation amount |
| `cx`, `cy` | float | Center of rotation/zoom |
| `dx`, `dy` | float | Constant horizontal/vertical motion |
| `warp` | float | Warp magnitude |
| `sx`, `sy` | float | Horizontal/vertical stretching |
| `bTexWrap` | bool | Wrap textures at edges |
| `bDarkenCenter` | bool | Continually dim the center point |
| `fWarpAnimSpeed` | float | Warp animation speed scale |
| `fWarpScale` | float | Warp scale |
| `fZoomExponent` | float | Curvature of the zoom effect |
| `ob_size`, `ob_r`, `ob_g`, `ob_b`, `ob_a` | float | Outer border size and color |
| `ib_size`, `ib_r`, `ib_g`, `ib_b`, `ib_a` | float | Inner border size and color |

## Custom Wave Parameters (`wavecode_N_`)

Replace `N` with the wave index (0..3).

| Key | Type | Description |
| :--- | :--- | :--- |
| `enabled` | bool | Enable custom wave |
| `samples` | int | Number of samples (up to 512) |
| `sep` | int | Separation between samples |
| `bSpectrum` | bool | Use frequency spectrum instead of waveform |
| `bUseDots` | bool | Draw as dots |
| `bDrawThick` | bool | Draw with double thickness |
| `bAdditive` | bool | Additive blending |
| `scaling` | float | Amplitude scaling |
| `smoothing` | float | Smoothing amount |
| `r`, `g`, `b`, `a` | float | Base color and opacity |

## Custom Shape Parameters (`shapecode_N_`)

Replace `N` with the shape index (0..3).

| Key | Type | Description |
| :--- | :--- | :--- |
| `enabled` | bool | Enable custom shape |
| `sides` | int | Number of sides (3..100) |
| `additive` | bool | Additive blending |
| `thickOutline` | bool | Thicker outline |
| `textured` | bool | Use previous frame as texture |
| `num_inst` | int | Number of instances (1..1024) |
| `x`, `y` | float | Position |
| `rad` | float | Radius |
| `ang` | float | Rotation angle |
| `tex_ang` | float | Texture rotation angle |
| `tex_zoom` | float | Texture zoom |
| `r`, `g`, `b`, `a` | float | Center color and opacity |
| `r2`, `g2`, `b2`, `a2` | float | Outer color and opacity |
| `border_r`, `border_g`, `border_b`, `border_a` | float | Border color and opacity |
