# Three-Body Problem — 3D Visualizer

**Live: https://iknalos.github.io/ThreeBody/**

An interactive 3D gravity laboratory in a single HTML file. Real N-body physics
(RK4 integration with timescale-adaptive stepping), famous three-body solutions
from the literature, the full Solar System with true mass ratios and orbital
eccentricities, realistic planet rendering, collisions, and a live collision
predictor. Works on desktop and mobile (touch orbit / pinch zoom, ☰ menu).

## Presets

| Preset | What it is |
|---|---|
| Figure-8 | Chenciner–Montgomery choreography (2000) — three equal masses on one figure-eight |
| Butterfly | Šuvakov–Dmitrašinović zero-angular-momentum periodic orbit (2013) |
| Lagrange Triangle | Exact rotating equilateral solution (1772), perturbed so you can watch it unravel |
| Pythagorean | Burrau's 3-4-5 problem (1913) — ends in a real gravitational ejection |
| Star + Two Planets | Hierarchical system: Sun, Earth, ringed Saturn on inclined orbits |
| Our Solar System | Sun (333,000 M⊕) + 8 planets + Pluto, true mass ratios, true eccentricities & inclinations (perihelion starts via vis-viva); distances compressed for viewing |
| Chaotic | Random masses/positions/velocities, momentum-zeroed — a new universe each Reset |

## Physics

- Newtonian N-body gravity, G = 1 natural units; masses in Earth masses
- RK4 integrator; step recursively halves until it is a small fraction of the
  system's dynamical timescale `min(√(r³/GM), r/v_rel)` — close encounters and
  tight sun binaries stay accurate (live energy-drift readout as proof)
- Collisions: perfectly inelastic merger — momentum conserved exactly, the lost
  kinetic energy is rendered as the flash / shockwave / debris
- **Stabilize** button: computes circular-orbit velocities for whatever masses
  you've configured (two heavy suns → mutual binary; light body → circumbinary
  orbit) and rescales the clock so fast orbits stay watchable
- **Impact predictor**: a ghost copy of the system is integrated forward with
  the same physics; the first predicted collision (pair + time, in real years
  for the Solar System) shows in the stats panel and refreshes as chaos unfolds

## Body types

Per body: glowing star, shader-plasma Sun (simplex-noise granulation, limb
darkening), Mercury→Pluto + Moon with real texture maps, procedural gas giant
and alien planet (new world each selection), cratered asteroid, and a space
shuttle that noses along its velocity vector. Each type carries its real mass,
editable via slider or exact-value box.

## Run locally

Just open `index.html` in a browser (internet needed for CDN textures/three.js).

## Credits

- [three.js](https://threejs.org/) (MIT) — rendering, Earth/Moon textures
- Planet texture maps by James Hastings-Trew
  ([planetpixelemporium.com](http://planetpixelemporium.com/)) via
  [threex.planets](https://github.com/jeromeetienne/threex.planets)
- Simplex noise GLSL by Ashima Arts / Stefan Gustavson (MIT)
