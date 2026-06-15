# img2px

![img2px banner](banner.svg)

Turn **any image into a spinnable 3D cloud** — every pixel becomes a surface-aligned 3D Gaussian splat, positioned in depth by an AI depth model running entirely in your browser. Drag to spin, move the cursor over it to scatter the splats, and watch them spring back together.

It's a single self-contained `index.html`. **No build step, no `npm install`, no backend** — just open it through a static server.

---

## What it does

- **Pixels → 3D splats.** Each pixel of the image is rendered as an oriented Gaussian splat (a soft, surface-aligned disc), sized to overlap into a continuous, gap-free surface.
- **Real depth, not brightness.** A monocular depth-estimation model ([Depth Anything V2](https://huggingface.co/onnx-community/depth-anything-v2-base)) runs in-browser to place each splat in Z — the face/figure pushes forward, the background recedes.
- **Volume, not a flat card.** Interior pixels are inflated backward using a silhouette thickness field, so rotating reveals a solid body instead of a hollow relief sheet. Silhouette edges get an occlusion-fill skirt so there are no see-through holes.
- **Subject isolation.** The background is removed using depth (far pixels are dropped) plus connected-component cleanup — no green screen needed.
- **Interactive physics.** Move the cursor over the cloud to repel splats; they spring back with damped physics. Spinning, dragging, and idle states skip the simulation so high splat counts stay smooth.
- **Directional lighting** derived from the depth-map surface normals, plus exposure controls to pull detail out of dark images.

## Quick start

A local server is required (the browser blocks reading image pixels and fetching the model over `file://`):

```bash
python3 -m http.server 8731
# then open http://localhost:8731/
```

Any static server works (`npx serve`, `caddy`, etc.). First load downloads the depth model once (cached afterward).

**Use your own image:** click *Load image…* or drag-and-drop any image onto the window.

## Controls

| Control | What it does |
|---|---|
| **Drag** | Orbit / spin the cloud |
| **Move cursor over it** | Scatter the splats (they reassemble on their own) |
| **Scroll** | Zoom |
| **Resolution** | Detail level (splat count) |
| **Cutout** | Depth threshold for background removal *(AI mode)* |
| **Volume** | How much the figure is inflated into a 3D body |
| **Depth** | Strength of the depth relief |
| **Point size** | Splat radius |
| **Brightness / Lighting** | Exposure + depth-normal shading |
| **Scatter** | Repulsion strength |
| **Depth: AI / Brightness** | Toggle the depth source |

## How it works

1. The image is sampled to a grid at the chosen resolution.
2. **Depth Anything V2** predicts a per-pixel depth map (run via Transformers.js — WebGPU when available, WebAssembly otherwise).
3. Foreground is isolated by depth threshold + largest-connected-component.
4. Each kept pixel becomes a splat: XY from the grid, Z from depth, color from the pixel (exposure + depth-normal lighting applied), orientation from the local depth gradient.
5. Splats are drawn as instanced, surface-aligned Gaussian quads in a single draw call. A lightweight CPU spring/repel simulation drives the scatter interaction and pauses when the cloud is at rest.

## Dependencies

**Zero install.** Everything is loaded at runtime via an [import map](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script/type/importmap) from a CDN:

| Dependency | Version | Purpose |
|---|---|---|
| [**three**](https://threejs.org/) | `0.161.0` | WebGL rendering, OrbitControls, instanced splat mesh |
| [**@huggingface/transformers**](https://github.com/huggingface/transformers.js) (Transformers.js) | `3.0.2` | Runs the depth model in-browser |
| [**onnx-community/depth-anything-v2-base**](https://huggingface.co/onnx-community/depth-anything-v2-base) | — | Depth Anything V2 (Base) depth model, fetched from the HuggingFace Hub at runtime (fp16 on WebGPU / int8 on WASM) |

No package manager, no bundler, no server-side code.

## Browser support

- **WebGL2** required (rendering).
- **WebGPU** used when available for faster depth inference; falls back to **WebAssembly** automatically.
- Tested in recent Chromium-based browsers. The first run downloads the depth model (~100–200 MB depending on the chosen precision), cached by the browser thereafter.

## License

[MIT](LICENSE) — free to use, modify, and distribute, including commercially. Note that the bundled example image, the Three.js / Transformers.js libraries, and the Depth Anything V2 model each carry their own upstream licenses.
