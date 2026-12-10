# py-lipsync-animator
# py-lipsync-animator

Lightweight, zero-GPU programmatic 2D character lip-sync and vertical video animation engine built with Python, PyCairo, NumPy, SciPy, and FFmpeg.

Designed for independent creators and solo developers working on entry-level CPUs and integrated graphics (such as AMD Ryzen APUs) who want crisp `1080x1920` (9:16) talking-head animations and kinetic typography without heavy 3D rendering suites.

## Features
- **Zero-GPU Vector Rendering:** Uses `PyCairo` with `ANTIALIAS_BEST` for razor-sharp `1080x1920` frames on standard CPUs and integrated graphics.
- **5-Shape Audio-Reactive Lip-Sync:** Analyzes per-frame RMS amplitude and spectral centroid / zero-crossing rate from raw `.wav` files to drive 5 distinct vector mouth shapes (`closed`, `slight_open`, `wide_open`, `round_o`, `smile_teeth`).
- **Frame-Exact Duration Lock:** Locks video frame count strictly to `audio.duration` and muxes audio via FFmpeg (`aresample=async=1:first_pts=0`) for zero A/V drift.
- **Kinetic Typography & Progress HUD:** Built-in support for timestamped neon text badges, progress bars, and smooth easing animations.

## Installation

```bash
git clone [https://github.com/yourusername/py-lipsync-animator.git](https://github.com/yourusername/py-lipsync-animator.git)
cd py-lipsync-animator
pip install -r requirements.txt
