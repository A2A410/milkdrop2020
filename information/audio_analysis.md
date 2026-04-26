# MilkDrop Audio Analysis and Visualization Translation

This document explains how raw audio data is processed and translated into the variables used by MilkDrop presets.

## Raw Data Capture

MilkDrop captures audio in blocks (typically 512 or 1024 samples).
- **Waveform Data**: Time-domain samples of the audio.
- **Spectrum Data**: Frequency-domain data obtained via Fast Fourier Transform (FFT).

## Frequency Bands

The audio spectrum is divided into three primary bands:
1.  **Bass**: Low frequencies (approx. 0 Hz to 761 Hz).
2.  **Mid**: Middle frequencies (approx. 761 Hz to 2897 Hz).
3.  **Treb**: High frequencies (approx. 2897 Hz to 11025 Hz).

## Variable Derivation

For each frame, the `AudioAnalyzer` computes the following for each band (Bass, Mid, Treb):

### 1. Instantaneous Level (`bass`, `mid`, `treb`)
The raw "immediate" level of the audio in that frequency band for the current block.

### 2. Moving Averages
MilkDrop maintains moving averages to provide a "history" of the song's volume.
- **Short-term Average**: A smooth average over a small number of frames (approx. 1/15th of a second). Used for `bass_att`, `mid_att`, `treb_att`.
- **Long-term Average**: An average over a longer period (approx. 2 seconds). Used as a baseline to determine if the current audio is "loud" or "quiet" relative to the rest of the song.

### 3. Attenuated Levels (`bass_att`, `mid_att`, `treb_att`)
These are smoothed versions of the instantaneous levels. They change more slowly and are less "jittery," making them ideal for smooth animations.

### 4. Relative Levels (`imm_rel`, `avg_rel`)
Computed by dividing the instantaneous or short-term average by the long-term average.
- A value of `1.0` means the current volume is exactly average for the song.
- Values `> 1.0` indicate a "spike" or loud moment (e.g., a bass drum hit).
- Values `< 1.0` indicate a quiet moment.
- In EEL2, `bass` actually retrieves a value similar to `imm_rel` (clamped/processed to be around 1.0).

## Translation to Visualization

Presets use these variables to drive nearly every aspect of the visualization:

- **Zoom and Movement**: `zoom = 1.0 + bass_att * 0.05;` (pulsing with the beat).
- **Colors**: `wave_r = treb;` (flashing red on high notes).
- **Custom Shapes**: `rad = mid_att * 0.2;` (shape size follows mid-range intensity).
- **Warping**: Increasing `warp` during loud bass segments to create a more chaotic effect.

## Technical Implementation Details

- **FFT**: Used to convert time-domain samples to frequency-domain.
- **Root Mean Square (RMS)** or Simple Averaging: Used to calculate the "power" in each frequency band.
- **Square Root Scaling**: Relative levels are often passed through a `sqrt` function to keep them in a more usable range (typically 0.7 to 1.3).
