# RIP - the hottest texture ripper.

Use it to extract distorted rectangle-shaped textures from any image. Or multiple images. Pack them into a neat atlas and use them in your favorite game engine, Blender, or however you please.

https://github.com/user-attachments/assets/d1bde2fe-b4e2-4e31-ae39-062f79856469

## Running

RIP is a desktop app built with [Tauri 2](https://v2.tauri.app), [SvelteKit](https://svelte.dev) (Svelte 5) and TypeScript. It is built primarily for macOS (14.0 or later).

### Prerequisites

- [Bun](https://bun.sh) (the Tauri config calls `bun run dev` and `bun run build`)
- [Rust](https://www.rust-lang.org/tools/install) (stable)
- Tauri prerequisites, e.g. Xcode Command Line Tools on macOS: see the [Tauri prerequisites guide](https://v2.tauri.app/start/prerequisites/)

### Development

```sh
git clone https://github.com/123654-dev/rip.git
cd rip
bun install
bun run tauri dev
```

The first run compiles the Rust side first and may take a few minutes.

### Production build

```sh
bun run tauri build
```

The bundled app is outputted into `src-tauri/target/release/bundle/`.

## Usage

The window is split in two: source images on the left, the atlas on the right.

**Ripping (left pane)**

| Action | Input |
| --- | --- |
| Add images | Drag and drop image files onto the left pane (each opens in its own tab) |
| Rip a fragment | Left-click the four corners of the surface |
| Cancel a fragment in progress | Right-click |
| Adjust a corner | Drag it (a magnifier shows the pixels under the cursor) |
| Hide all outlines | Hold Shift |
| Pan | Scroll, or drag with the middle mouse button |
| Zoom | Ctrl + scroll, or pinch on a trackpad |

**Arranging (right pane)**

| Action | Input |
| --- | --- |
| Move a tile | Drag it |
| Scale a tile | Drag a corner handle (hold Shift for non-uniform scaling) |
| Rotate a tile | Drag the rotation handle (hold Shift to snap to 15°) |
| Padding, background colour | Controls at the bottom of the pane |
| Export | Export button, saves the atlas as a PNG |

**Everywhere**

| Action | Input |
| --- | --- |
| Undo / redo | Cmd/Ctrl + Z, Cmd/Ctrl + Shift + Z (or Cmd/Ctrl + Y) |
| Delete | Delete or Backspace removes the selected tile, or the active image if no tile is selected |

## Project structure

```
src/
  lib/components/   ImageViewer (ripping), Atlas (arranging, export), controls, tabs
  lib/state/        images, atlas and undo/redo history stores
  lib/glfx.js       vendored glfx.js for the WebGL perspective warp
src-tauri/          Rust shell; writes the exported PNG to disk
```

## License

This repository is MIT-licensed. glfx.js is © Evan Wallace and MIT-licensed.
