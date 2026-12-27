<div align="center">

#  Fidget Galaxy 

*Windows desktop particle & shader playground*

![Windows](https://shields.io)
![OpenGL 3.3](https://shields.io)
![Python](https://shields.io)

</div>
<div align="center">

<br>

<img width="70%" height="70%" alt="Screenshot 2026-12-27 010403" src="https://github.com/user-attachments/assets/db4cb1f3-d500-4b81-8e5e-07f54aac41bd" />

</div>

<br>


A Windows desktop galaxy playground using pyglet and OpenGL 3.3, with visuals rendered directly by GPU shaders.

Click or drag to emit glowing particles with optional short synthesized sounds. Particle movement uses deterministic integer fixed-point math, while GPU shader arithmetic uses floating point as required by GLSL.

Because the visuals run on shaders and integer math, Fidget Galaxy stays light on system resources in the background:

* **CPU:** ~0.3%
* **Memory:** ~63 MB
* **GPU:** ~0.7%

This is a small project coded using Codex, just a bit of fun for anyone who likes fidgeting while on their PC :p

## Project Policy

Fidget Galaxy is my personal project. The source, assets, and releases are protected by copyright; no license is granted for reuse, modification, redistribution, or commercial use.

External contributions, pull requests, issue reports, and discussion posts are not being accepted. Please do not submit a pull request or fork the repository expecting to have changes merged.

## Start


Extract the `.7z` archive and double-click **`Fidget Galaxy-v0.1.0.exe`** (keep the `_internal` folder in the same directory). No Python required—this portable build bundles everything needed to run on Windows. *(Tested on Windows with Python 3.14 and an RTX 3080 Ti.)*

The application attempts to pin its process to one available logical CPU on Windows. 
The HUD/console reports the result. 
Graphics execution still uses the GPU and driver processes are outside the application's affinity setting.

## Controls

| Input | Action |
| :--- | :--- |
| **Click** | Emit a spark burst |
| **Hold / drag** | Continuously emit sparks along the pointer path |
| **Hold right mouse** | Activate gravity attractor *(when enabled in Settings)* |
| **Tab** | Open or close Settings menu |
| **Space** | Pause simulation |
| **M** | Toggle sound |
| **C** | Clear sparks |
| **F** | Toggle 30 / 60 FPS target |
| **H** | Toggle performance HUD |
| **Esc** | Close Settings menu or exit |

<img width="35%" height="35%" alt="image" src="https://github.com/user-attachments/assets/72b29727-51bd-41cb-b0b7-c21677ae1a36" /> 

### In-App Settings (`Tab`)
Press **Tab** to toggle features and tweak visuals:
* **Working Toggles:** Gravity attractor, Mouse particle trails, Galaxy customization (meh), Particle collisions (eh), System audio visualization, GPU timing breakdown, Performance dashboard.
* **Planned / Placeholder Toggles:** Adaptive shader quality and Particle pooling, Visual presets *(not implemented yet)*.
* **Adjustments:** Cycle **Presets**, adjust **Arms**, **Rotation**, and **Brightness**, toggle **FPS cap**, or toggle **Click sounds**.


## Performance

<img width="453" height="39" alt="image" src="https://github.com/user-attachments/assets/ed738d0a-2601-447a-a0b7-c21677ae1a36" />


The HUD shows frame interval, FPS, a 120-frame graph, CPU update and time, P95 work time, and the latest available asynchronous GPU scene time. 
GPU timing covers the background and sparks, excluding the HUD. CPU submission time measures command preparation and submission, not GPU completion. 
The graph and FPS use frame intervals including the frame cap.

Run from a terminal for a five-second synthetic load *(not currently working)*:

```cmd
start.cmd --benchmark 5 --no-sound
```