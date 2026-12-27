# GalaxyDesk

A Windows desktop galaxy playground using pyglet and OpenGL 3.3. The scene is
rendered by GPU shaders. Click or drag to emit glowing particles with optional
short synthesized sounds. Particle movement uses integer fixed-point positions
and velocities. GPU shader arithmetic uses floating point, as required by GLSL.

## Start

Double-click **start.cmd**. On first launch it creates a local .venv and installs
the pinned pyglet dependency from PyPI. Python 3.14 is preferred, or put a
compatible Python on PATH. An OpenGL 3.3 capable graphics driver is required.
The tested environment used Python 3.14 and an RTX 3080 Ti.

The application attempts to pin its process to one available logical CPU on
Windows. The HUD/console reports the result. Graphics execution still uses the GPU
and driver processes are outside the application's affinity setting.

## Controls

| Input | Action |
|---|---|
| Click | Emit a spark burst |
| Hold / drag | Continuously emit sparks along the pointer path |
| Space | Pause simulation |
| M | Toggle sound |
| C | Clear sparks |
| F | Toggle 30 / 60 FPS target |
| H | Toggle performance HUD |
| Esc | Close |

## Performance

The HUD shows frame interval, FPS, a 120-frame graph, CPU update and submission
time, P95 work time, and the latest available asynchronous GPU scene time.
GPU timing covers the background and sparks, excluding the HUD. CPU submission
time measures command preparation and submission, not GPU completion. The graph
and FPS use frame intervals including the frame cap. Work time excludes sleep.

Run from a terminal for a five-second synthetic load:

    start.cmd --benchmark 5 --no-sound

Limit particles or export per-frame measurements:

    start.cmd --limit 500 --fps 30
    start.cmd --trace frame-times.csv

The trace is opt-in and overwrites the named CSV. GPU time can lag several frames
because queries are read without blocking. Trace writes add some overhead.
The benchmark creates repeated bursts and reports work-time mean and P95.

## Tests

    start.cmd --self-test

No startup entry is created. Delete .venv to remove the local dependency
environment. Temporary sound files are removed when the application exits.
