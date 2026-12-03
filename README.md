# Kaze — 3D Portfolio

Game-ready 3D models for Roblox (127 models), sorted by type — characters, buildings, furniture & rooms,
props, food, weapons, nature and maps — with one shared 360° viewer. Projects: Cloud Kitchen (39 in-game models),
Gasolinahan, custom avatars, and asset kits (Home Kit, Japanese Garden, Village Gate Set, Woodland Kit,
Japanese Weapons, Filipino Heritage).

- `index.html` — the whole site (plain HTML/CSS/JS, no build step). Model list is the `MODELS` array.
- `assets/3d/` — every model as Draco-compressed glTF; shown live with three.js (`tex/` holds shared textures)
- `assets/vendor/three/` — three.js 0.170 (MIT) with GLTFLoader, DRACOLoader, OrbitControls
- `assets/tt/` — 24-frame turntable strips (loading preview and no-WebGL fallback)
- `assets/thumbs/` — 256px stills for the model grid
- `assets/fonts/` — self-hosted Instrument Serif, Geist and Geist Mono (SIL OFL)
- `img/` — earlier portfolio images (not used by the current page)

Static site deployed on Render (publish directory: `.`, no build command).
