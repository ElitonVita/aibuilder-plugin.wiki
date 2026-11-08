# Models

**English** | [Português](Modelos-PT)

## Built-in models (no AI key)

Compiled into the plugin and work immediately:

| ID | Name |
|---|---|
| `casa_campo` | Country Cottage |
| `casa_moderna` | Modern House |
| `cubo_moderno` | Modern Cube Home |
| `casa_rasa` | Ranch House |
| `arvore_gigante` | Giant Oak Tree |
| `predio_moderno_3_andares` | Modern 3-Story Building |
| `casa_na_arvore` | Treehouse |

## Extra constructions (downloadable packs)

Beyond the 7 built-in models, this release includes **57 extra constructions** as downloadable packs (see `publication/prebuilt-packs/`):

| Pack | Constructions |
|---|---:|
| Monumentos-do-Mundo-Volume-1 | 16 world monuments (Colosseum, Eiffel Tower, Taj Mahal, …) |
| Reinos-Medievais-Volume-1 | 16 medieval buildings (castles, abbeys, guild market, …) |
| Vila-Viva-Volume-1 | 16 village buildings (bakery, tavern, mill, …) |
| Casas-Village-Volume-1 | 7 biome village houses |
| Castelos-e-Casas-Volume-1 | 2 (Cinderella Castle, Modern Cube Home) |

**How to use a pack (server operator):**

1. Extract the zip.
2. Copy the `.json` files — top level only, no subfolders — into `plugins/AIBuilder/prebuilts/`.
3. Run `/builder reload`, then `/builder prebuilt list` to see each construction's `id`, title, and required area.
4. In game: mark an area, then `/builder <builder-name> prebuilt <id>` and confirm.

Each pack contains the JSON files plus its own `README.md` (EN/PT), `manifest.json`, `LICENSE-MIT.txt`, and a `.sha256` sidecar to verify integrity. The full inventory is in `publication/prebuilt-packs/INVENTARIO.md`.

## User model limits

Max **256 user models per server** (`prebuilt.max-user-models`), file size up to `construction.max-file-bytes` (default 64 MiB), height up to 100 blocks. **Full solid blocks only** — doors, beds, stairs, slabs, torches, carpets, plants, and fluids are not supported by the executor. Coordinates are relative to the marked area's minimum corner. Files whose `id` collides with an existing one are skipped; invalid JSON is logged and ignored.

## Making your own

Put a JSON file in `plugins/AIBuilder/prebuilts/` following the format documented in the generated `prebuilts/LEIA-ME.md`, `PROMPT-EN.md`, and the `exemplo_abrigo.json.example` file (copied with the plugin on first run). The plugin validates them and refreshes the catalog automatically.
