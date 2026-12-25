# Third-party notices — Open Atelier prototype

This prototype is an evaluation of an open-source production route. It is **not** built from the V12 procedural engine and does not reuse V12 code or assets.

## 1. Chronograph Watch (3D model and textures)

- File: `assets/ChronographWatch.glb`
- Source: KhronosGroup/glTF-Sample-Assets — `Models/ChronographWatch`
  <https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/ChronographWatch>
- License: **Creative Commons Attribution 4.0 International (CC BY 4.0)**
  <https://creativecommons.org/licenses/by/4.0/>
- Attribution (from the asset metadata and README):
  - © 2025 Darmstadt Graphics Group GmbH — model and textures, adapted by Eric Chadwick.
  - Original asset: “Chronograph Watch Mudmaster” by graphiccompressor, licensed CC BY 4.0 — <https://skfb.ly/oAsPA>.
  - Khronos logo © 2015 Khronos Group; 3D Commerce logo © 2017 Khronos Group; DGG logo © 2020 Darmstadt Graphics Group GmbH. The trademark/logo files are covered by the Khronos LegalMark terms and are **not** relicensed by CC BY 4.0. This prototype does not claim endorsement by any of these organisations.
- Modifications in this prototype: runtime lighting/environment, shadow stage, explosion controls, part selection and informational UI, view presets. The GLB file itself is unmodified.
- Full upstream README preserved at `assets/ChronographWatch.README.md`.

## 2. gltf-exploder

- File: `vendor/gltf-exploder.esm.js`
- Package: `gltf-exploder@1.0.2` (npm) — <https://www.npmjs.com/package/gltf-exploder>
- License: **MIT** — full text at `vendor/gltf-exploder.LICENSE.txt`.
- Role: exploded-view displacement algorithms (size-weighted, axial, radial, hierarchical, force-field), camera interaction manager, part highlighting/isolation helpers.
- Note: gltf-exploder 1.0.2 declares `three >= 0.125` as a peer, but its ESM build imports the `Controls` base class that is only available in newer Three.js releases. This prototype therefore uses **three@0.170.0** (CDN import map) rather than pinning to the V12 engine's three@0.161.0. This mismatch is itself a finding of the evaluation.

## 3. Three.js

- Loaded at runtime from the CDN, version **0.170.0**, MIT license.
  - `https://unpkg.com/three@0.170.0/build/three.module.js`
  - `https://unpkg.com/three@0.170.0/examples/jsm/`
- Addons used: `GLTFLoader` (via gltf-exploder), `OrbitControls` not imported directly, `RoomEnvironment` for the neutral studio PMREM environment.

## 4. Fonts

- Display and text fonts are loaded from Google Fonts if the network allows; local serif/mono/sans fallbacks are defined in the CSS. Fonts are not bundled with this prototype.
- Families: “Bodoni Moda” (display), “IBM Plex Sans” (UI text), “IBM Plex Mono” (technical labels), each under the SIL Open Font License 1.1.
