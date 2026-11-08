# Safety and behavior

**English** | [Português](Segurança-PT)

- Only the builder's owner or a server operator can control that NPC. The global command permission `aibuilder.use` defaults to operators; grant it deliberately if regular players should use it.
- AI-generated work is checked against server-side dimensions, materials, area, block budget, and protections. Players confirm every plan before it runs.
- Build zones, world height/borders, and the spawn exclusion zone stay enforced. GriefPrevention claims remain protected; a broken claim integration fails closed.
- Without CoreProtect, the plugin cannot distinguish player-placed dirt/grass/stone from natural terrain. The default permits removing natural terrain/vegetation only inside the confirmed selection; set `allow-break-without-coreprotect-in-selection: false` for fully conservative behavior.
- Terrain cleaning/leveling uses a preview and confirmation. A cancelled operation keeps changes already made. Deep clean is operator-only, off by default, and can remove structures inside the selected box; protection events can still prevent some edits.
- Stay stops following but does not cancel a confirmed build. Follow uses bounded physical walking; it does not teleport. The Call command teleports to a safe location and pauses work without deleting the queue.
- If the builder stays on the "walking to the build" route without moving for 8 seconds, it starts the same physical self-clear and resumes the pending block after moving clear. This cannot discard the queued action.
- Undo only targets recorded blocks that still match the builder's work. It preserves blocks that changed or are now protected; it is not a general world rollback.
- NPC appearance, movement, lighting, and block physics depend on the running Paper version and other plugins. The preview is not a Minecraft screenshot. Test important structures in a safe area.
- Large blueprints may exceed server memory, configured limits, world height, action quotas, or practical build time. Raising a plugin limit does not raise the world's height or server capacity.

## Security reporting

For vulnerabilities, see the repository's [SECURITY.md](https://github.com/ElitonVita/aibuilder-plugin/blob/main/SECURITY.md).
