# Custom models with external AI

**English** | [Português](Modelos-Personalizados-PT)

You don't need OpenRouter (or any API key in the plugin) to create your own structures. You can generate the JSON **with any AI chat** (Claude, ChatGPT, etc.), save it to the `prebuilts/` folder, and let the builder NPC construct it in game. This page explains the full workflow, with the official prompt, a complete example, and the 3D preview.

## 1. Generate the JSON with an external AI

The plugin ships two files inside `plugins/AIBuilder/prebuilts/` (copied on first run):

- **`PROMPT-EN.md`** — a ready-made prompt that constrains the AI to emit AIBuilder-compatible JSON only.
- **`exemplo_abrigo.json.example`** — a complete, valid example (a wooden shelter).

**Workflow:**

1. Open your favorite AI chat.
2. Copy everything between `=== BEGIN PROMPT ===` and `=== END PROMPT ===` from `PROMPT-EN.md` (also in the repository: [PROMPT-EN.md](https://github.com/ElitonVita/aibuilder-plugin/blob/main/src/prebuilt-kit/PROMPT-EN.md)).
3. Paste it and add your request at the end (where it says `## REQUEST`).
4. The AI must answer with **one raw JSON file and nothing else** (no markdown, no comments).

The prompt enforces the rules the importer checks: `id` lowercase unique, coordinates relative to the area corner, `y >= -1`, solid blocks only, child-safe themes, no world coordinates, no forbidden materials (TNT, lava, command blocks, etc.).

## 2. Save it to the `prebuilts/` folder

Save the answer as `<id>.json` in **`plugins/AIBuilder/prebuilts/`** (top level only, no subfolders):

```text
plugins/AIBuilder/prebuilts/
├── abrigo_madeira.json        <- your model
├── LEIA-ME.md
├── PROMPT-EN.md
└── exemplo_abrigo.json.example
```

Then run `/builder reload` (or restart the server). The plugin validates the file, refreshes the catalog automatically, and lists it with `/builder prebuilt list`.

## 3. Preview it in 3D (HTML)

The plugin generates **`plugins/AIBuilder/prebuilts/preview/index.html`** automatically. Open it in any browser:

- Shows the compiled geometry of every model (built-in and user models)
- Rotate view, height slider, light-source and night-view toggles, EN/PT button
- Rejected files are listed at the top with the reason
- Refreshes automatically every 5 seconds when a JSON changes in `prebuilts/`
- Large models may use a clearly labelled visual sample; the build itself is never reduced

> **Try it now:** a standalone copy of the preview is included in this wiki repository at [`preview-demo/`](https://github.com/ElitonVita/aibuilder-plugin.wiki/preview-demo) — download `index.html` and `data.js`, open `index.html` in your browser, and you will see the `Abrigo de Madeira` example below rendered live. (This is a demo with baked-in data; on your server the plugin generates `data.js` itself.)

## 4. Build it in game

1. `/builder spawn` (or select your builder)
2. Mark the area with the diamond shovel (left click corner 1, right click corner 2)
3. `/builder <builder> prebuilt <id>` and inspect the preview
4. Confirm with `/builder <builder> yes` — the NPC builds it block by block

## Complete example (`abrigo_madeira`)

This is the exact file from `exemplo_abrigo.json.example` — a 5×5×6 wooden shelter with a stone floor, plank walls, an oak door and a spruce roof:

```json
{
  "id": "abrigo_madeira",
  "title": "Abrigo de Madeira",
  "description": "5 x 5 x 6. Piso de pedra, paredes de tabua, porta de carvalho e telhado de abeto.",
  "category": "casas",
  "parts": [
    { "type": "box", "material": "STONE_BRICKS", "from": [0, 0, 0], "to": [4, 0, 4] },
    {
      "type": "walls",
      "material": "OAK_PLANKS",
      "from": [0, 1, 0],
      "to": [4, 1, 4],
      "height": 4,
      "openings": [ { "side": "south", "at": 2, "width": 1, "height": 2 } ]
    },
    { "type": "box", "material": "OAK_DOOR", "data": "minecraft:oak_door[facing=south,half=lower,hinge=left,open=false,powered=false]", "from": [2, 1, 4], "to": [2, 1, 4] },
    { "type": "box", "material": "OAK_DOOR", "data": "minecraft:oak_door[facing=south,half=upper,hinge=left,open=false,powered=false]", "from": [2, 2, 4], "to": [2, 2, 4] },
    { "type": "box", "material": "SPRUCE_PLANKS", "from": [0, 5, 0], "to": [4, 5, 4] },
    { "type": "box", "material": "CRAFTING_TABLE", "from": [1, 1, 1], "to": [1, 1, 1] },
    { "type": "box", "material": "GLOWSTONE", "from": [3, 4, 2], "to": [3, 4, 2] }
  ]
}
```

**Part types:** `box` (solid volume), `walls` (closed ring with openings), `wall` (straight line), `roof_steps` (stepped roof). Parts are applied in order — later parts overwrite earlier ones on the same cell. See [[Models]] for limits and validation rules.
