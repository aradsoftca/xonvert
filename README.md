# Xonvert — Offline CAD, PDF & Media Workbenches (Zero Upload)

> **Convert, edit, and inspect CAD/3D (`DWG`, `STEP`, `IGES`, `STL`, `GLB`), PDF, image, video, and audio files 100% locally in your browser — works in airplane mode with `0 B` uploaded.**

Live app: **[https://xonvert.com](https://xonvert.com)**

---

## 6 Offline Workbenches

| Workbench | URL | What Runs Locally |
| :--- | :--- | :--- |
| **CAD & 3D Workbench** | [xonvert.com/cad](https://xonvert.com/cad) | Live 3D WebGL X-Ray Inspector (`STEP`, `IGES`, `BREP`, `STL`, `OBJ`, `GLB`), `DWG → DXF` (LibreDWG), `STEP/IGES → STL/OBJ` (Open CASCADE), `FBX/OBJ/STL/3MF → GLB` (Assimp) |
| **NDA-Safe PDF Workbench** | [xonvert.com/pdf](https://xonvert.com/pdf) | Merge, split, compress, sign, 20-language OCR (Tesseract), PDF ↔ Image, rotate, protect & unlock via `pdf-lib` & `pdfjs-dist` |
| **Batch & AI Photo Workbench** | [xonvert.com/image](https://xonvert.com/image) | MozJPEG / OxiPNG / WebP / AVIF encoding (jSquash), batch resize/compress, `HEIC → JPG/PNG`, EXIF/GPS stripper, on-device AI background removal |
| **Local Video Workbench** | [xonvert.com/video](https://xonvert.com/video) | Compress, trim, convert, `Video → GIF`, extract MP3, screen record via WebCodecs & multi-threaded FFmpeg WASM |
| **Local Audio Workbench** | [xonvert.com/audio](https://xonvert.com/audio) | Format conversion, trim, merge, normalize, RNNoise denoising, vocal remover, and local Whisper transcription |
| **Universal Format Matrix** | [xonvert.com/convert](https://xonvert.com/convert) | 260+ formats detected locally on drop |

---

## Shareable Offline Recipes

Run or build 1-click multi-step local file pipelines (with automatic multi-file batch ZIP export) at **[xonvert.com/recipes](https://xonvert.com/recipes)**:

- [STEP / IGES → Slicer-Ready STL](https://xonvert.com/r/bambu-step-to-stl)
- [AutoCAD DWG → Open DXF](https://xonvert.com/r/autocad-dwg-to-dxf)
- [3D Mesh (FBX / OBJ / STL / 3MF) → Web GLB](https://xonvert.com/r/3d-model-to-web-glb)
- [NDA PDF → Clean Plain Text](https://xonvert.com/r/nda-pdf-to-text)
- [Custom Multi-Step Recipe Builder](https://xonvert.com/recipes/custom?from=step&steps=stl,zip)

---

## Verify Zero-Upload Privacy in 10 Seconds

1. Open [xonvert.com/cad](https://xonvert.com/cad) or [xonvert.com](https://xonvert.com).
2. Turn on **Airplane Mode** (or disconnect Wi-Fi) — or open Chrome DevTools → **Network**.
3. Click **Load Sample 3D Part (.STL)** or drop any file. Every conversion executes inside isolated WebAssembly / WebGPU workers and downloads directly from browser RAM (`blob:`).

---

## Technical Deep Dives

- [Running Open CASCADE & LibreDWG in WebAssembly](https://xonvert.com/blog/open-cascade-libredwg-wasm-browser-cad)
- [Why Most PDF Redaction Tools Still Leak Your Text](https://xonvert.com/blog/why-most-pdf-redaction-tools-still-leak-text)
- [How to Prove a Browser Tool Never Uploads Your Files](https://xonvert.com/blog/verify-zero-upload-airplane-mode-test)
