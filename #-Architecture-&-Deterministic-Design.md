

## 1. Core Architecture
**ARKANSYS Sprite Studio Pro** separates pixel-buffer state from UI rendering so every frame operation remains deterministic, undoable, and fast:
1. **Discrete RGBA Frame Buffers**: Each animation frame is stored as an isolated RGBA buffer (`width × height × 4` bytes) with exact per-pixel alpha fidelity (`0–255`), preventing premultiplied-alpha bleed when exporting game textures.
2. **Bounded Command / Snapshot Stack**: Edits push immutable frame deltas onto a bounded undo/redo stack, keeping RAM usage predictable even during long animation sessions.
3. **Deterministic Nearest-Neighbor Viewport**: Canvas rendering uses strict integer nearest-neighbor scaling so pixel boundaries stay razor-sharp at any zoom level without sub-pixel blurring.

---

## 2. Sprite-Sheet Packing & Metadata Pipeline
When exporting an animation sequence:
1. Frames are laid out in deterministic row-major order (`columns × rows`) with configurable padding (`0px` to `4px`) to prevent texture-atlas UV bleeding in game engines (Godot, Unity, Unreal, Bevy).
2. Output PNGs are written with lossless compression and stripped metadata chunks for reproducible SHA-256 build hashes.

---

## 3. Security & Offline Posture
- **Zero Network Footprint**: No analytics SDKs, crash reporters, or auto-updaters.
- **Local File Sovereignty**: All project files, palettes, and exported sprite sheets remain strictly on local storage.
