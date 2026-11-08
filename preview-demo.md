# 3D Preview Demo

**English** | [Português](preview-demo-PT)

A live, working copy of the AIBuilder 3D model preview:

**→ https://elitonvita.github.io/aibuilder-plugin/preview-demo/**

Open it in your browser: you will see the `Abrigo de Madeira` example rendered in 3D. You can rotate the view, slice by height, toggle light sources and night view, and switch EN/PT.

## About this demo

- This is a **standalone demo** with baked-in data (the `abrigo_madeira` example from the [[Custom-Models]] page).
- On a real server, the plugin generates the same preview automatically at `plugins/AIBuilder/prebuilts/preview/index.html` and regenerates `data.js` from your `prebuilts/` folder.
- The source files are in the repository at [`docs/preview-demo/`](https://github.com/ElitonVita/aibuilder-plugin/tree/main/docs/preview-demo).

## How it works

The preview reads `data.js` (a list of blocks per model), renders an isometric 3D view on a canvas, and refreshes every 2 seconds. Light halos are visual hints — they do not simulate Minecraft lighting or brightness.
