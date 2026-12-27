# AquaFlux CPU — Water Simulation (No GPU)

A shallow-water simulation that runs fully on CPU. No GPU, no install,
no internet needed. One file: `index.html`. Open it in any browser
(Chrome on phone or PC).

## Why this exists
Fluid Flux 2.0 (Unreal Engine) uses GPU shallow-water simulation.
This program uses the same family of math — the pipe model from
Matthias Müller's "Real-time Simulation of Large Bodies of Water
with Small Scale Details" — written with typed arrays so a CPU
can run it in real time.

Honest limit: this is 2D top-down water, not full 3D Unreal quality.
A CPU cannot do that in real time. What is real here: waves,
shoreline foam, wet sand, river flow, waterfall, rain, boat wake,
floating crates, and flood spreading.

## Scenes
- Island Coast — waves roll in and break on the beach
- River — water flows down a winding valley
- Waterfall — stream falls into a pool, spray at the base
- Rain Lake — rain fills the lake
- Flood Valley — press "Break the Dam" and watch the town flood

## Tools
- Splash — drag on water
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
