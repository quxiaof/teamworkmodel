# Robotics Mechanical Design & 5-Axis CNC Machining DFM Guide

An open-source engineering reference for robotics engineers, mechatronics teams, and hardware developers designing custom structural linkages, actuator housings, and precision end-effectors.

👉 *Live Interactive Reference:* [https://quxiaof.github.io/teamworkmodel/](https://quxiaof.github.io/teamworkmodel/)

---

## What This Guide Covers

1. **Structural Alloy Selection Matrix** — Yield strength, density, and machinability trade-offs across **Aluminum 6061-T6**, **7075-T6**, **304/316 Stainless**, **17-4 PH**, and **PEEK/Delrin** for [precision robotic components](https://teamworkmodel.com/robot-parts/).
2. **Joint & Bearing Tolerance Standards** — Recommended ISO fits (`H6`/`H7`), cylindricity, and concentricity callouts for cross-roller bearings and harmonic/cycloidal gearbox housings.
3. **5-Axis CNC DFM Rules** — Internal corner fillet ratios, minimum wall thickness (`0.8 mm` in aluminum), blind thread depths, and datum strategies for [5-axis CNC machining services](https://teamworkmodel.com/cnc-machining/).
4. **Surface Finish Dimensional Allowances** — Thickness build-up calculations for Type II/III anodizing, bead blasting, and electropolishing under [custom surface treatments](https://teamworkmodel.com/surface-treatments/).

---

## Quick Tolerance Cheat Sheet

| Feature | Recommended Spec | Notes |
| :--- | :--- | :--- |
| Bearing Bore (`H6/H7`) | `±0.008 mm` – `±0.012 mm` | Mask prior to Type III hard anodizing |
| Gearbox Housing Concentricity | `0.010 mm` to Datum A | Machine in a single 5-axis clamping setup |
| Dowel Alignment Holes | `H7` reamed | True position `Ø0.015 mm` |
| General Non-Mating Pockets | `±0.05 mm` – `±0.10 mm` | Standard ISO 2768-m reduces cycle cost |

---

## Contributing

Pull requests adding new actuator DFM checklists, GD&T templates, or fatigue test notes are welcome.
