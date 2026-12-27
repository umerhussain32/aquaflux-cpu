# AquaFlux CPU — Water Simulation (No GPU)

A 3D shallow-water simulation that runs fully on CPU.
Live: https://umerhussain32.github.io/aquaflux-cpu/ No GPU, no install,
no internet needed. One file: `index.html`. Open it in any browser
(Chrome on phone or PC).

## Why this exists
Fluid Flux 2.0 (Unreal Engine) uses GPU shallow-water simulation.
This program uses the same family of math — the pipe model from
Matthias Müller's "Real-time Simulation of Large Bodies of Water
with Small Scale Details" — written with typed arrays so a CPU
can run it in real time.

The 3D view is a CPU software renderer: terrain + water mesh,
sun glint, fresnel sky reflection, foam, fog, trees, 3D boat.
Drag to orbit, pinch/scroll to zoom. A Map 2D view is also included.

Honest limit: exact Unreal Fluid Flux quality needs a GPU.
What is real here: waves, shoreline foam, wet sand, river flow,
waterfall, rain, boat wake, floating crates, and flood spreading.

## Scenes
- Island Coast — waves roll in and break on the beach
- River — water flows down a winding valley
- Waterfall — stream falls into a pool, spray at the base
- Rain Lake — rain fills the lake
- Flood Valley — press "Break the Dam" and watch the town flood

## Tools
- Move Camera — drag to orbit the 3D scene, pinch/scroll to zoom
- Splash — tap/drag on water
- Boat — drag, the boat follows and leaves a wake (WASD / arrows too)
- Raise Land / Dig Land — reshape terrain, water reacts live
- Sliders: Waves, Rain, Flow
- Quality: Phone (128x96, fastest), Normal (192x144), High (256x192, PC)
- Save Picture — downloads a PNG of the scene

## Speed (measured)
- 192x144 grid: about 1,600 simulation steps/second on a desktop CPU
  (the app needs 120/second, so it uses a small part of one core)
- 256x192 grid: about 755 steps/second
- Phone screens auto-start on the Phone size for weak devices

## Files
- `index.html` — the whole program (physics + screen, no libraries)
