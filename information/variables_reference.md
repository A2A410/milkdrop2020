# MilkDrop Built-in Variables Reference

These variables are available for use in the EEL2 expression sections (init, per-frame, per-vertex/per-point).

## Common Variables (Available in most sections)

| Variable | Access | Description |
| :--- | :--- | :--- |
| `time` | Read-only | Seconds since the preset started |
| `fps` | Read-only | Current frames per second |
| `frame` | Read-only | Number of frames elapsed |
| `progress` | Read-only | Progress through preset duration (0..1) |
| `bass` | Read-only | Instantaneous bass level (~1.0 is normal) |
| `mid` | Read-only | Instantaneous mid level |
| `treb` | Read-only | Instantaneous treble level |
| `bass_att` | Read-only | Attenuated (smoothed) bass level |
| `mid_att` | Read-only | Attenuated mid level |
| `treb_att` | Read-only | Attenuated treble level |
| `meshx`, `meshy` | Read-only | Mesh size in X and Y directions |
| `pixelsx`, `pixelsy` | Read-only | Visualizer window size in pixels |
| `aspectx`, `aspecty` | Read-only | Aspect ratio correction factors |
| `q1` - `q32` | Read/Write | Persistent variables for passing data between pools |

## Preset Per-Frame Variables

These can be modified to animate preset parameters.

| Variable | Description |
| :--- | :--- |
| `zoom`, `zoomexp` | Zoom and zoom exponent |
| `rot` | Rotation |
| `warp` | Warp magnitude |
| `cx`, `cy` | Center of zoom/rotation |
| `dx`, `dy` | Horizontal/vertical translation |
| `sx`, `sy` | Horizontal/vertical stretch |
| `wave_mode` | Waveform type (0..7) |
| `wave_x`, `wave_y` | Waveform position |
| `wave_r`, `wave_g`, `wave_b`, `wave_a` | Waveform color and opacity |
| `wave_mystery` | Parameter for built-in waveforms |
| `decay` | Image decay rate |
| `ob_size`, `ob_r`, `ob_g`, `ob_b`, `ob_a` | Outer border properties |
| `ib_size`, `ib_r`, `ib_g`, `ib_b`, `ib_a` | Inner border properties |
| `mv_x`, `mv_y`, `mv_dx`, `mv_dy`, `mv_l` | Motion vector density, offset, and length |
| `mv_r`, `mv_g`, `mv_b`, `mv_a` | Motion vector color and opacity |
| `echo_zoom`, `echo_alpha`, `echo_orient` | Video echo properties |
| `monitor` | Set this to a value to debug it on-screen (press 'N') |

## Preset Per-Vertex Variables

| Variable | Access | Description |
| :--- | :--- | :--- |
| `x`, `y` | Read-only | Position of the vertex (0..1) |
| `rad` | Read-only | Distance from center (0..1) |
| `ang` | Read-only | Angle from center (0..6.28) |
| `zoom`, `rot`, etc. | Read/Write | Same as Per-Frame, but can vary per vertex |

## Custom Shape Per-Frame Variables

| Variable | Access | Description |
| :--- | :--- | :--- |
| `num_inst` | Read-only | Total number of instances |
| `instance` | Read-only | Current instance index (0..num_inst-1) |
| `t1` - `t8` | Read/Write | Persistent variables for custom shapes |
| `sides` | Read/Write | Number of sides |
| `x`, `y`, `rad`, `ang` | Read/Write | Shape position and size |
| `r`, `g`, `b`, `a` | Read/Write | Center color |
| `r2`, `g2`, `b2`, `a2` | Read/Write | Outer color |
| `border_r`, `border_g`, `border_b`, `border_a` | Read/Write | Border color |

## Custom Wave Per-Frame/Per-Point Variables

### Per-Frame
- `r`, `g`, `b`, `a`: Base color and opacity.
- `samples`: Number of points in the wave.
- `t1` - `t8`: Persistent variables for custom waves.

### Per-Point
| Variable | Access | Description |
| :--- | :--- | :--- |
| `sample` | Read-only | Progress through samples (0..1) |
| `value1` | Read-only | Left channel audio sample |
| `value2` | Read-only | Right channel audio sample |
| `x`, `y` | Read/Write | Point position |
| `r`, `g`, `b`, `a` | Read/Write | Point color and opacity |
