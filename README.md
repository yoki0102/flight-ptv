# Flight PTV

A cinematic in-flight passenger TV (PTV) experience for the browser — globe spin, slot-machine destination reveal, two-stage camera flythrough, and a horizon-grazing arrival shot with a Boeing 777 on the surface.

![Flight PTV screenshot](demo/screenshot.png)

> Inspired by the seatback PTV interfaces on **Cathay Pacific** flights. This is an independent fan project, **not affiliated with, endorsed by, or sponsored by Cathay Pacific Airways Limited**. All third-party trademarks remain the property of their respective owners.

---

## 🔗 Live Demo

**https://yoki0102.github.io/flight-ptv/**

> ⏳ **First load takes a moment.** The site streams ~25 MB of high-resolution Earth textures and a Draco-compressed 3D plane model on the first visit. A loading screen with a real-time progress bar shows actual bytes received — you can watch it fill. Subsequent visits are near-instant thanks to browser caching.

---

## ✨ Features

- **Real-time day/night Earth** lit by the actual sub-solar point computed from current UTC time (try `?utc=6` in the URL to fast-forward)
- **16K NASA Blue Marble imagery** over a custom GLSL day/night blend shader with a soft terminator and Fresnel rim glow
- **Slot-machine destination reveal** — each character is its own mechanical reel that locks in left-to-right, measured against real font kerning so the letters land at native spacing
- **Two-stage cinematic camera** flies from space down to the destination, then sweeps back across the great-circle path to the origin while the route arc draws itself in
- **Horizon-grazing arrival shot** with a 3D Boeing 777-300ER parked on the surface
- **Live tweaks panel** (press `M`) for editing colors, sizes, timing, and 70+ Asian/global route presets in real time
- **Three languages** — Simplified Chinese, Traditional Chinese, English
- **Pause / restart** keyboard shortcuts (`Space`, `R`)

---

## 🛠 Tech Stack

React 18 (production UMD) · Three.js r147 · custom GLSL shaders · DRACOLoader · esbuild bundle · WebP textures · Line2 fat-line arcs

---

## 🎨 Credits

Built on the work of others — please retain these credits if you fork or adapt this project.

- **Boeing 777-300ER 3D model** by [hakai315](https://sketchfab.com/hakai315), licensed under [CC-BY-4.0](http://creativecommons.org/licenses/by/4.0/).
  *This work is based on ["Boeing 777-300ER Model"](https://sketchfab.com/3d-models/boeing-777-300er-model-322e7961d2024bba834887878d2d49a2) by hakai315.*
- **Earth day/night imagery** based on NASA's [Visible Earth Blue Marble](https://visibleearth.nasa.gov/collection/1484/blue-marble) dataset (public domain).
- **Milky Way panorama** — 8K equirectangular starfield from NASA/ESO imagery (public domain).
- **Ubuntu** and **Ubuntu Condensed** fonts © Canonical Ltd., licensed under the [Ubuntu Font License](https://ubuntu.com/legal/font-licence).
- **Chiron GoRound TC** font by Sora Sagano, licensed under [SIL Open Font License 1.1](https://scripts.sil.org/OFL).
- **Three.js**, **React**, and **esbuild** — MIT.

Visual and interaction design inspired by the seatback PTV systems on **Cathay Pacific** long-haul flights. Cathay Pacific is not affiliated with this project.

---

## 📄 License

The original code and the animation it produces are licensed under
**[Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](LICENSE)**.

**You may** use, study, modify, and share this project for **non-commercial**
purposes, as long as you give credit and link back to this repository.

**You may not** use it for any **commercial** purpose — including in a paid
product or service, in advertising, or in promotional material — without
separate written permission.

**Attribution example** (keep this when you share or adapt the work):

> "Flight PTV" by yoki0102 — https://github.com/yoki0102/flight-ptv —
> licensed under CC BY-NC 4.0.

Bundled third-party assets (the Boeing model, fonts, NASA imagery, React,
Three.js, esbuild, etc.) keep their **own original licenses** — see Credits
above. This NonCommercial license applies only to the original work.
