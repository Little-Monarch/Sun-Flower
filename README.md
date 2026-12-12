# Sunflower Point-Lines

An interactive 3D WebGL particle and line-art sunflower scene in a single HTML file that procedurally generates golden-angle seed disks, outer and inner ray florets, bracts, a nodding sunflower, a closed bud, serrated leaves, ribbed hairy stems, fine surface hairs, and depth-offset connecting threads, animated with shader flow ripples, grain shimmer, and smooth pointer/time rotation.

## How It Works

### 1. Procedural Sunflower, Bud, Leaf & Stem Geometry (`frame`, `petalSurface`, `addPetal`, `addDisk`, `addBack`, `addSunflower`, `addLeaf`, `addBud`, `addStem`, `buildScene`)
- Builds local orthonormal frames (`frame`) and curved/twisted/ruffled petal surfaces (`petalSurface`) supporting optional serration (`serr`), tip notches (`notch`), veins (`nv`), and radial offsets (`r0`, `z0`).
- Places seed-disk florets along the golden-angle spiral (`GOLDEN`) with dome height, parastichy ring modulation (`13` / `34` spiral family), open florets, and pollen-tipped tubes (`addDisk`), backed by a green cushion and overlapping bracts (`addBack`).
- Assembles three upright/angled sunflowers (`addSunflower`), one nodding head (`nod`), a spiraled bud (`addBud`), six leaves (`addLeaf`), ribbed hairy stems (`addStem`), and up to `6,000` faint connecting line pairs (`CONN`) across nearby vertical bins (`surfSamples`).

### 2. WebGL Shaders & Depth/Blend Passes (`VS`, `FS`, `frameLoop`)
- Uploads point and line vertex attributes (`position`, `color`, `vector`, `seed`, `flag`) into static WebGL buffers (`PTS`, `HAIR`, `CONN`) and renders them with a single vertex/fragment shader pair (`VS` / `FS`).
- Applies two-octave sinusoidal `flow` motion, per-vertex grain shimmer, animated hair sway (`uHair`), and perspective projection (`w = 6.0 - q.z`).
- Renders opaque points first (`gl.POINTS` with depth writes enabled), followed by blended connecting threads (`gl.LINES`, `uAlpha = 0.2`) and depth-biased hairs (`uBias = 0.004`, `uAlpha = 0.7`) with depth writes disabled.

## Controls

- **Pointer movement**: Smoothly tilts and pans the view (`mouse.x` / `mouse.y`) combined with gentle time-based oscillation.
- **`Space`**: Pause / resume animation time `t`.

## Requirements

- Any modern web browser with WebGL support (runs directly from the standalone HTML file with no external dependencies).

## Usage

Open the HTML file directly in a browser, or serve it over a local static server.

## Aperçu

![Aperçu](Imgs/preview.png)
