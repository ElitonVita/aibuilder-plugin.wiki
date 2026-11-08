# Commands

**English** | [Português](Comandos-PT)

All commands may start with `/builder`, `/aibuilder`, or the legacy alias `/construtor`. A command can target a builder by name, e.g. `/builder alfred status`. Without a name, it uses the selected builder. Names are Alfred, Bruce, Clark, Diana, and Tony. Chat requests use `@<builder-name> <request>`.

| Command | Use |
|---|---|
| `spawn` | Create a builder at your location and select it |
| `list` | List your builders and their status |
| `select <name>` | Select one of your builders |
| `menu` | Open the clickable menu (no arguments also opens it) |
| `help` | Show commands and examples |
| `settings` | Show configuration tips in chat |
| `settings language EN\|PT` | Change the interface language (operator only) |
| `reload` | Reload the config and built-in/user models (operator only) |
| `delete` | Remove an idle builder and its tool (saved build records are kept) |
| `status` | Show position, queue, selected area, and build state |
| `tool` | Get the selection shovel; left click corner 1 and right click corner 2 |
| `yes` | Confirm a pending plan |
| `cancel` / `no` | Cancel a request, preview, or running operation; placed blocks are kept and the active build is saved |
| `stay` / `follow` | Stop following / walk after the owner (a confirmed build continues in Stay mode) |
| `stop` | Cancel queued work, discard a pending plan, and pause the current build |
| `call` / `call all` | Bring your builder(s) near you to a safe location; pauses work (resume with Follow or Build > Continue) |
| `distance <4..64>` | Set the maximum owner distance in blocks |
| `zone set1\|set2\|show\|clear` | Mark, view, or remove the build area |
| `terrain inspect` | Read the selected terrain without changing blocks |
| `terrain clean` | Preview and remove only classified vegetation (grass/plants, tree logs and leaves, flowers, vines, moss, similar growth), then confirm with `terrain clean yes` |
| `terrain level` | Preview leveling to the most common surface height; vegetation is cleared first in the same confirmed plan |
| `terrain cancel` | Stop terrain work; changes already applied remain |
| `terrain deep clean\|level` | Optional operator-only deep clean (requires `terrain.deep-clean.enabled: true`; removes structures, liquids, and bedrock inside the box) |
| `prebuilt list` / `prebuilt <id>` | List or select a built-in or imported model without AI |
| `orientation north\|south\|east\|west\|original` | Set the entrance direction for future built-in models |
| `build` | Show the active build's progress |
| `build save` | Save the open build and pause its queue (resume with `build continue [name]`) |
| `build continue [name]` | Continue a named saved build from chat, or open the unfinished-build menu |
| `build speed [on\|off]` | Operator-only fast mode: the builder hovers in place and skips physical travel checks (area, material, claim, world-border, spawn, and protection-event checks still apply) |
| `build undo` | Safely remove unchanged blocks placed by the open build, when enabled |
| `build finish` | Close the current build; later requests start a new build |
| `project corner1\|corner2\|save <name>\|list\|place <name>` | Save and place a player-created block project |
| `mission` | View mission progress and earned rewards |
| `parent hours\|limit\|history` | Configure parental controls (operator only; legacy: `pais`) |

## Examples

```text
/builder spawn
/builder alfred zone set1
/builder alfred zone set2
/builder alfred prebuilt casa_moderna
/builder alfred yes
/builder settings language EN
@alfred build a small stone cottage with a garden
```
