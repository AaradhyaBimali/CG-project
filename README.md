# 3D Solar System Simulator

An interactive 3D solar system built with **PyOpenGL**, **pygame**, and **NumPy**.
Orbit the camera around the sun, zoom in on planets, and pause the animation to
inspect the scene.

## Features

- Sun and planets rendered as 3D spheres
- Procedurally generated planet textures
- Orbiting and rotating planets
- Free-look camera with mouse drag and keyboard controls
- Pause/resume animation and reset the camera

## Controls

| Key / input | Action |
|---|---|
| `W` `A` `S` `D` | Rotate the camera around the scene |
| `Q` / `E` | Move the camera up / down |
| Mouse drag | Free-look rotation |
| Scroll or `+` / `-` | Zoom in / out |
| `R` | Reset camera |
| `P` | Pause / resume animation |
| `Esc` | Exit |

## Requirements

```bash
python3 -m pip install -r requirements.txt
```

## Run

```bash
python3 main.py
```

## Project structure

| File | Purpose |
|---|---|
| `main.py` | Application entry point and scene loop |
| `camera.py` | Camera and view controls |
| `planet.py` | Planet model, orbit, and rotation |
| `renderer.py` | OpenGL rendering helpers |
| `texture_generator.py` | Procedural planet textures |

## License

MIT
