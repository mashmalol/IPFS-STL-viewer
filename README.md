# STL Viewer

A browser-based STL model viewer built with Three.js. Upload your own `.stl` files, load an example model, and explore the mesh in 3D with orbit controls, reset/viewport shortcuts, wireframe mode, auto-rotation, and flat shading.

## Features

- Upload local STL files
- Load a built-in example model
- Rotate, zoom, and pan the camera with mouse or touch
- Toggle wireframe, rain effect, auto-rotation, and flat shading
- View basic mesh statistics such as vertex count, triangle count, and file size

## Run locally

Open [index.html](index.html) directly in a browser, or serve the folder with a simple local server:

```bash
python3 -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

## Project structure

- [index.html](index.html) — main app UI, styling, and Three.js logic

## Notes

- The app expects STL files in the standard `.stl` format.
- For the best experience, use a modern browser with WebGL support.
