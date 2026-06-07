# 🪐 Tech-Sphere: 3D Product Universe

<p align="center">
  <img src="https://img.shields.io/github/package-json/v/Saadi2612/tech-sphere-project?style=for-the-badge&color=61dafb&label=Version" alt="Version">
  <img src="https://img.shields.io/github/last-commit/Saadi2612/tech-sphere-project?style=for-the-badge&color=833ab4" alt="Last Commit">
  <img src="https://img.shields.io/badge/Three.js-Black?style=for-the-badge&logo=three.js&logoColor=white" alt="Three.js">
</p>

---

**Tech-Sphere** is a high-fidelity 3D web application engineered to showcase consumer hardware and tech assets natively in the browser. By combining an optimized WebGL runtime with modern frontend infrastructure, the platform delivers immersive 360° asset interaction, real-time physically based rendering (PBR), and responsive UI layouts.

---

## ⚡ Core Features

- **Real-Time PBR Rendering:** Interactive hardware manipulation showcasing high-detail physical materials (brushed metals, glass refractions, and anodized finishes).
- **Exploded View Logic:** Procedural keyframe animations that programmatically disassemble 3D meshes to reveal internal components and circuit boards.
- **Dynamic Environment Maps:** Real-time lighting controls allowing users to cycle studio setups to analyze how surface reflections interact with varying light directions.
- **Responsive WebGL Canvas:** Inertia-dampened camera matrices optimized for frictionless mobile touch gestures (pinch-to-zoom, orbit, and pan).

---

## 🏗️ Technical Architecture

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **UI Framework** | `React` / `Next.js` | State orchestration, responsive HUD overlays, and metadata routing |
| **3D Engine** | `Three.js` / `R3F` | Scene graph tree lifecycle and WebGL context abstraction |
| **Canvas Hooks** | `@react-three/drei` | Custom shader utilities, camera controls, and texture loaders |
| **Asset Delivery** | `glTF` / `GLB` | Low-overhead 3D transmission geometry containing PBR materials |
| **Styling** | `Tailwind CSS` | Floating interface components, typography control, and layout bounds |

---

## 🛠️ Asset Pipeline & Local Development

### 1. Mesh Optimization (Mandatory)
To maintain swift Initial Page Load (IPL) speeds, all source 3D models must be parsed through Draco compression before production bundling to drastically reduce the asset payload:

```bash
# Compress heavy glTF files into production-ready GLB binaries
npx gltf-pipeline -i input_model.gltf -o public/models/product.glb -d
