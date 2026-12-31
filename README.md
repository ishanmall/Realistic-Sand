# Realistic Sand — 3D Desert & Aeolian Physics Simulation

An interactive 3D desert environment that explores the visual and physical behaviour of sand through procedural terrain generation, wind-driven particle movement, mineral optics, atmospheric effects, and interactive footprints.

The project creates a dynamic desert landscape with continuously changing lighting, realistic dune structures, airborne dust, and environmental conditions.

## Overview

**Realistic Sand** is a browser-based graphics and environmental simulation project built around a custom WebGL 2.0 rendering pipeline. It combines procedural graphics with simplified physical and optical models to create an immersive desert environment.

The simulation explores how wind, grain size, moisture, iron content, and atmospheric conditions influence the appearance and movement of desert sand.

## Features

### 1. Procedural 3D Desert Landscape
- Dynamically generated sand dunes and layered terrain.
- Multiple dune structures and detailed surface formations.
- Smooth terrain interpolation using B-spline sampling.
- Procedural sand grain patterns and surface details.
- Wind-oriented ripple formations.
- Natural-looking dune slopes and slip faces.

### 2. Aeolian Sand Physics
- Wind-driven sand movement and particle transport.
- Saltation particles representing bouncing sand grains.
- Suspended dust particle simulation.
- Wind-dependent terrain modification.
- Sand redistribution and slope relaxation.
- Interactive footprint deformation and terrain recovery.

### 3. Mineral Optics and Sand Composition
- Adjustable sand grain size.
- Iron concentration affecting sand coloration.
- Moisture-dependent surface appearance.
- Mineral-based colour calculations.
- Rough-surface light reflection using Oren–Nayar shading.
- Quartz-inspired Fresnel reflectance approximation.

### 4. Atmospheric and Environmental Effects
- Procedural sky and cloud generation.
- Atmospheric Rayleigh and Mie scattering approximations.
- Dynamic sunlight and moonlight.
- Morning, noon, sunset, and midnight environments.
- Atmospheric dust and haze.
- Haboob-style dust storm effects.
- Atmospheric mirage and heat-shimmer effects.
- Procedural stars and nighttime illumination.

### 5. Interactive Environment
- Mouse and touch-based camera interaction.
- Camera rotation and zoom.
- Interactive sand footprints.
- Automatic walking mode.
- Adjustable wind speed and environmental parameters.
- Automatic interface hiding.
- Reset controls.

### 6. Environmental Audio
- Procedural wind ambience.
- Sand movement and crunch sound effects.
- Thunder audio effects.
- Browser-based audio generation using the Web Audio API.

## Interactive Controls

| Control | Function |
|---|---|
| Morning | Switch to morning lighting |
| Noon | Switch to midday lighting |
| Sunset | Enable sunset environment |
| Midnight | Enable nighttime environment |
| Time | Adjust the time of day |
| Wind | Control wind speed |
| Grain | Adjust sand grain size |
| Iron | Adjust iron concentration |
| Moisture | Control sand moisture |
| Haboob | Enable dust storm conditions |
| Auto Walk | Enable automatic movement |
| Polarizer | Toggle atmospheric polarization effect |
| Mirage | Toggle mirage effect |
| Biocrust | Toggle biological soil crust effect |
| Audio | Enable environmental sound |
| Reset | Restore default settings |

## Technology Stack

- **JavaScript** — Application logic and simulation control.
- **WebGL 2.0** — Hardware-accelerated 3D rendering.
- **GLSL ES 3.00** — Custom vertex and fragment shaders.
- **HTML5 Canvas** — Rendering surface.
- **CSS3** — Interface styling and responsive layout.
- **Web Audio API** — Procedural environmental audio.
- **Three.js** — Declared project dependency.

## Rendering and Simulation Architecture

The project uses a custom graphics pipeline with dedicated shader programs for different environmental systems.

1. Procedural dune generation.
2. Sand terrain rendering and surface shading.
3. Footprint deformation and terrain updates.
4. Saltation and airborne dust particles.
5. Atmospheric and sky rendering.
6. Environmental lighting and optical effects.
7. Final scene composition.

GPU-based rendering and floating-point textures are used for simulation and visual calculations.

## Performance Considerations

- WebGL2 hardware acceleration.
- GPU render targets and shader-based calculations.
- Adaptive rendering resolution based on device performance.
- Mobile-aware simulation settings.
- Different particle and terrain resolutions depending on device capability.

**Compatibility:** Requires a browser with WebGL 2.0 support and suitable floating-point render-target support.

## Project Structure

```text
Realistic-Sand/
├── public/
│   └── index.html
├── package.json
├── package-lock.json
├── firebase.json
├── .firebaserc
└── README.md
```

## Running Locally

Clone the repository:

```bash
git clone https://github.com/ishanmall/Realistic-Sand.git
cd Realistic-Sand
```

Install the declared dependency:

```bash
npm install
```

Serve the project using a local static web server and open the application in a WebGL2-compatible browser.

## About the Simulation

This project combines procedural graphics and simplified environmental models to represent selected characteristics of desert landscapes. Its physical and atmospheric calculations are intended for interactive visualization rather than a complete scientific fluid-dynamics or atmospheric simulation.

## Developer

**Ishan Mall**

- GitHub: https://github.com/ishanmall
- Portfolio: https://portfolio-b1973.web.app/

---

*Realistic Sand — An interactive exploration of desert landscapes, sand movement, and environmental rendering.*
