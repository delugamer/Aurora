# Aurora-Studio

A modern, high-performance **Windows desktop image and graphics editor** designed for smooth real-time editing, responsive workflows, and clean visual ergonomics.

> **Current Status — Phase 0 (UI & Motion Foundation):** Visual shell and animated UI prototype. Core rendering, GPU pipelines, layer engine, and file I/O are not active yet.

---

## Planned Architecture & Performance

* **GPU Acceleration:** Offloads canvas zoom, rotation, blending, and filter passes to the graphics card via modern shaders (such as WebGPU / DirectX / Vulkan / WebGL2) instead of relying solely on CPU processing.
* **Tile-Based Rendering:** Divides large canvases into manageable tiles (e.g., `256x256` px) so brush strokes and local edits only update affected regions.
* **Efficient History (Command / Delta Snapshots):** Stores lightweight deltas or modified tiles per action to support deep Undo/Redo (`Ctrl+Z` / `Ctrl+Y`) without exhausting RAM.
* **Scratch Disk Management:** Spills temporary buffers and large project caches to disk when working on heavy canvases that exceed available system memory.

---

## Core Editing Features (Roadmap)

* **Full Layer System:**
  * Opacity, visibility, layer lock, and transparent-pixel lock.
  * Blend modes (`Multiply`, `Screen`, `Overlay`, `Soft Light`, and more).
  * Layer masks and clipping masks for non-destructive visibility control.
  * Non-destructive adjustment layers (`Brightness/Contrast`, `Hue/Saturation`, `Curves`, `Levels`).
* **Selection & Vector Tools:**
  * Freehand lasso, polygonal lasso, magic wand (color tolerance), quick selection, and Pen tool paths.
  * Feathering and edge smoothing controls.
* **Brush Engine:**
  * Size, opacity, and flow dynamics driven by pen pressure or stroke speed, plus spacing, scatter, and tip textures.
  * Graphics tablet support via Pointer Events / Wintab (pressure and tilt).
* **Transformations & Typography:**
  * Real-time scale, rotate, skew, distort, and perspective transforms.
  * Editable text layers with font family, line height, tracking, and alignment controls.
* **Filters & File Formats:**
  * Gaussian blur, sharpen, liquify, and color grading filters.
  * Open and export `PNG`, `JPG`, `WebP`, `SVG`, and a native project format (or `PSD`) preserving layers and masks.

---

## UX & Workflow Comfort

* **Neutral Dark & Adaptable UI:** Eye-friendly dark gray workspace designed to prevent color distortion and visual fatigue, with dockable, collapsible, or floating panels and smooth UI animations.
* **Fluid Canvas Navigation:**
  * Cursor-anchored zoom (`Alt + Mouse Wheel`).
  * Temporary pan with `Spacebar` without losing the active tool.
  * Free canvas rotation for comfortable drawing angles.
* **Customizable Shortcuts:** Quick keys (`B` Brush, `E` Eraser, `V` Move, `L` Lasso, `M` Marquee) and quick brush size/hardness adjustments (such as `Alt + Right-Click` drag).
* **Guides, Rulers & Snapping:** Draggable guides, pixel grid at high zoom levels, and smart edge/center snapping.
* **Autosave & Crash Recovery:** Periodic background backups to protect work against sudden power loss or unexpected exits.

---

## Development Roadmap

1. **Phase 0 — UI & Animated Shell (Current):** Neutral dark workspace layout, dock/panel transitions, micro-interactions, and motion tests.
2. **Phase 1 — Canvas & Tile Engine:** Viewport pan/zoom/rotate, `256x256` tile grid, and command history.
3. **Phase 2 — Layers, Masks & Brushes:** Layer stack, blend modes, adjustment layers, and dynamic brush strokes.
4. **Phase 3 — Selections, Text & Filters:** Selection tools, vector paths, text layers, filters, and import/export.
5. **Phase 4 — Windows Desktop & Scratch Disk:** Native Windows packaging, Wintab/stylus support, scratch disk caching, and autosave.
