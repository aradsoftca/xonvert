# Xonvert — Browser File Workbenches (Zero Upload)

> **Convert, inspect, and edit PDF, CAD/3D (`DWG`, `STEP`, `IGES`, `STL`, `GLB`), archives (`ZIP`, `7Z`, `RAR`, `ISO`), images, video, and audio directly in your browser with zero file uploads.**

Live app: **[https://xonvert.com](https://xonvert.com)**

---

## Workbenches

| Workbench | URL | Client-Side Engines |
| :--- | :--- | :--- |
| **PDF Workbench** | [xonvert.com/pdf](https://xonvert.com/pdf) | NDA Metadata Inspector & Sanitizer (strips Title, Author, Subject, Creator, Producer, Keywords & `Info` dict), **In-Memory Multi-Step Pipeline** (`Merge → Strip Metadata → Compress`), split, sign, 20-language OCR (Tesseract), PDF ↔ Image, rotate, protect & unlock via `pdf-lib` & `pdfjs-dist` |
| **Image Workbench** | [xonvert.com/image](https://xonvert.com/image) | MozJPEG / OxiPNG / WebP / AVIF encoding (jSquash WASM), batch resize/compress, `HEIC → JPG/PNG`, EXIF/GPS stripper, on-device AI background removal |
| **Video Workbench** | [xonvert.com/video](https://xonvert.com/video) | Compress, trim, convert, `Video → GIF`, extract MP3, and screen record via WebCodecs & multi-threaded FFmpeg WASM |
| **Audio Workbench** | [xonvert.com/audio](https://xonvert.com/audio) | Format conversion, trim, merge, normalize, RNNoise denoising, vocal separation, and local Whisper transcription |
| **CAD & 3D Workbench** | [xonvert.com/cad](https://xonvert.com/cad) | 3D WebGL Inspector (`STEP`, `IGES`, `BREP`, `STL`, `OBJ`, `GLB`) with `Draft / Standard / Fine` Open CASCADE tessellation, `mm / in` dimensions & `256 mm³` build-plate check; **2D DXF/DWG Layer Viewer** with layer toggles & SVG export; `DWG → DXF` (LibreDWG), `STEP/IGES → STL/OBJ` (Open CASCADE), `FBX/OBJ/STL/3MF → GLB` (Assimp) |
| **Archive Inspector** | [xonvert.com/archive](https://xonvert.com/archive) | Inspect `ZIP`, `7Z`, `RAR`, `TAR`, `GZ`, `BZ2`, `XZ`, `ISO`, and `CAB` contents safely in RAM (`libarchive.js` + `fflate`), extract individual entries with zip-slip protection, and rebuild sanitized `.zip` archives |
| **Universal Converter** | [xonvert.com/convert](https://xonvert.com/convert) | 260+ formats across documents, archives, CAD/3D, and media detected locally on drop |
| **Encrypted P2P Send** | [xonvert.com/send](https://xonvert.com/send) | Direct peer-to-peer WebRTC file transfer and 1-click handoff from CAD, PDF, and Archive workbenches |

---

## Live Sample Walkthroughs

- **CAD (`/cad`):** Click **Load Sample `.STEP`** (ISO-10303-21 AP214 solid) or test the **2D DXF/DWG Layer Viewer** with layer toggles and SVG export.
- **PDF (`/pdf`):** Click **Load Sample NDA Contract (`.PDF`)** in `#nda-sanitizer` to inspect and strip 6 hidden metadata fields down to `0`, or load 2 sample PDFs in `#pipeline` to run `Merge → Strip → Compress` in memory.
- **Archive (`/archive`):** Click **Load Sample Archive (`.ZIP`)** to inspect paths, filter entries, extract single files, or export a clean `.zip`.
- **Offline Caching:** Click **`0 B uploaded`** in the header → **Prepare for Airplane Mode** to cache all workbenches locally and keep working without Wi-Fi.

---

## Workflows & Recipes

Chain up to **3 local conversion steps**, save workflows locally in your browser, generate a GitHub README badge, or run pre-built pipelines at **[xonvert.com/recipes](https://xonvert.com/recipes)**:

- [STEP / IGES → Slicer-Ready STL](https://xonvert.com/r/bambu-step-to-stl)
- [AutoCAD DWG → Open DXF](https://xonvert.com/r/autocad-dwg-to-dxf)
- [3D Mesh (FBX / OBJ / STL / 3MF) → Web GLB](https://xonvert.com/r/3d-model-to-web-glb)
- [PDF → Plain Text](https://xonvert.com/r/nda-pdf-to-text)
- [Custom Chained Workflow Example (`STEP → STL → ZIP`)](https://xonvert.com/recipes/custom?from=step&steps=stl,zip)

---

## Verify Zero-Upload Behavior

1. Open [xonvert.com](https://xonvert.com) or any workbench (`/pdf`, `/cad`, `/archive`).
2. Click **`0 B uploaded`** in the header → **Prepare for Airplane Mode**, then disconnect Wi-Fi (or monitor Chrome DevTools → **Network**).
3. Run a conversion or pipeline — every step executes inside local WebAssembly / Web Workers and exports directly from browser memory (`blob:`).

---

## Engineering Articles

- [Running Open CASCADE & LibreDWG in WebAssembly](https://xonvert.com/blog/open-cascade-libredwg-wasm-browser-cad)
- [STEP to STL for 3D Printing: Tessellation, Units & Build-Plate Fit Guide](https://xonvert.com/blog/step-to-stl-3d-printing-tessellation-tolerance-guide)
- [Why Most PDF Redaction Tools Still Leak Your Text](https://xonvert.com/blog/why-most-pdf-redaction-tools-still-leak-text)
- [How to Prove a Browser Tool Never Uploads Your Files](https://xonvert.com/blog/verify-zero-upload-airplane-mode-test)
- [Batch-Optimizing Product Photos Locally: HEIC & PNG to WebP](https://xonvert.com/blog/batch-optimize-product-photos-heic-png-to-webp-locally)
