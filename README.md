# Three.js Cursor Interaction

A small interactive 3D experiment. A torus knot reacts to the mouse in real time, with GSAP smoothing the motion. I built it to explore pointer-driven animation, lighting and camera controls in Three.js with TypeScript.

## What it shows

- Mapping cursor position to object transforms, animated with **GSAP**
- Physically based material (`MeshStandardMaterial`) lit by point, directional and ambient lights
- `OrbitControls` for camera interaction
- A canvas that resizes with the window, with typed sizing state in TypeScript

## Tech stack

Three.js · TypeScript · GSAP · Vite · Tailwind CSS

## Running locally

```bash
npm install
npm run dev
```
