# Kaze — 3D Portfolio

Game-ready 3D models for Roblox, shown as 360° turntables and a static gallery:
Cloud Kitchen (28 final in-game models), Gasolinahan, custom avatars, the Low-Poly Home Kit
(rooms and furniture, with open/closed doors and drawers) and the Japanese Garden set
(a machiya townhouse, a garden teahouse and a ramen yatai with baked PBR textures).

- `index.html` — the whole site (plain HTML/CSS/JS, no build step)
- `assets/3d/` — every model as Draco-compressed glTF exported from Blender (`tex/` holds the shared Home Kit textures); shown live with three.js
- `assets/vendor/three/` — three.js 0.170 (MIT) with GLTFLoader, DRACOLoader, OrbitControls
- `assets/tt/` — 24-frame turntable strips; used as the loading preview, the gallery stills and the no-WebGL fallback
- `img/` — earlier portfolio images (not used by the current page)

Static site deployed on Render (publish directory: `.`, no build command).
