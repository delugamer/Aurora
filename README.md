# Aurora-Studio

**FhotoSell** is a web-based image and graphic editing studio built from GitHub, designed for responsive performance, non-destructive editing, and a comfortable, distraction-free workspace.

> **Current Stage — UI & Animated Interface Base:** This initial foundation focuses on the visual layout and animated UI effects only. Canvas editing tools, filters, layers, and export engines are not functional yet.

---

## Planned Architecture & Performance

* **GPU Acceleration:** Offload zooming, canvas rotation, and image filters to the graphics card via shaders instead of relying solely on CPU processing.
* **Tiled Rendering System:** Divide the canvas into small blocks (e.g., `256x256` px) and update only the tiles affected by a stroke or change rather than recalculating the entire image.
* **Efficient History (Command Pattern / Snapshots):** Store compact deltas or modified tiles per action to support deep Undo/Redo (`Ctrl+Z` / `Ctrl+Y`) without exhausting memory.
* **Memory & Scratch Disk Management:** Spill heavy project data temporarily to storage/disk when working with large canvases to prevent out-of-memory crashes.

---

## Core Editing Features (Roadmap)

* **Full Layer System:**
  * Layer opacity, visibility, layer lock, and transparent-pixel lock.
  * Blend modes (Multiply, Screen, Overlay, Soft Light, and more).
  * Layer masks and clipping masks for non-destructive hiding and framing.
  * Non-destructive adjustment layers (Brightness/Contrast, Hue/Saturation, Curves, Levels).
* **Selection & Vector Tools:**
  * Lasso, polygonal lasso, magic wand (color tolerance), quick selection, and Pen tool for vector paths.
  * Feathering and edge smoothing on selections.
* **Brush Engine:**
  * Shape dynamics (size, opacity, and flow driven by pressure or velocity), spacing, scatter, and tip textures.
  * Graphics tablet support via pointer pressure and tilt APIs.
* **Transform & Typography:**
  * Real-time scale, rotate, skew, distort, and perspective transforms.
  * Editable text layers with font family, line height, letter tracking, and alignment controls.
* **Filters & Export:**
  * Gaussian blur, sharpen, liquify, and color correction.
  * Import and export support for PNG, JPG, WebP, SVG, and a project format that preserves layers and masks.

---

## Comfort & UX/UI

* **Neutral Dark & Adaptable Interface:** Neutral dark gray surfaces to reduce eye strain and preserve accurate color perception, with collapsible, dockable, or floating panels.
* **Fluid Canvas Navigation:**
  * Cursor-anchored zoom (`Alt + Scroll`), panning with `Spacebar` without losing the active tool, and free canvas rotation.
* **Customizable Shortcuts:** Quick keys for core tools (`B` Brush, `E` Eraser, `V` Move, `L` Lasso, `M` Marquee) plus fast brush size/hardness adjustment via modifier drag (`Alt + Right Click`).
* **Guides, Rulers & Snapping:** Draggable guides, pixel grid at high zoom levels, and magnetic alignment to centers and edges.
* **Autosave & Recovery:** Periodic background backups to protect work against unexpected interruptions.

---

## Project Roadmap

1. **Phase 1 (Current):** Neutral dark workspace layout and animated UI motion showcase (non-functional canvas).
2. **Phase 2:** Canvas viewport, cursor-centered zoom, pan, rotation, and tiled rendering prototype.
3. **Phase 3:** Layer stack, blend modes, masks, and adjustment layers.
4. **Phase 4:** Brush engine, tablet pressure support, selections, text/transforms, filters, and export.
