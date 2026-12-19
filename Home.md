# MCmod_Figura_quadaFork

An AI-assisted fork of [Figura](https://github.com/FiguraMC/Figura) for Fabric.
It adds an FSB (Figura Server Backend) client, server-owned states, replay support and many tools for producing video content.
`main` is the Minecraft 26.4.1 build.
The 1.21.8 build is on the [`1.21.8`](https://github.com/kwangsoo-assemble/MCmod_Figura_quadaFork/tree/1.21.8) branch.

## Notice

This fork changes Figura to behave the way the maintainer needs it to.
That means integration with and control from a game server for producing video content for broadcast, replay compatibility, and so on.

Because of that, it includes features that break the existing rules of the Figura community.
For example:

- A `netlock` command, added to keep avatars fixed in place while watching replays.
- A feature that lets you put any local avatar you choose on other players.

So please do not casually use this mod, or redistribute and share it.
It is meant for people who can analyze and understand the code.
Please use it or refer to it only if that is you.

This is an unofficial fork and is not affiliated with FiguraMC.
Most changes were written with an AI coding assistant (Claude Code) and checked by the maintainer in real use.
Before reporting a problem to upstream Figura, please make sure it is not caused by this fork.

## Pages

- [Upstream Base](Upstream-Base): the upstream commit, the Figura 0.1.6 features ported over, and the four-part version number.
- [FSB Client](FSB-Client): the server backend client, server packets for other players' avatars, Flashback replays and distribution fixes.
- [Avatars on Other Players](Avatars-On-Other-Players): `nonhost_load`, `netlock`, `/figura reload all`, the wardrobe for other players and data pins.
- [Server Data](Server-Data): `server_data`, the single-player local mode, and state changes held while an entity is unloaded.
- [Mob Avatars](Mob-Avatars): mob (CEM) avatars, `/figura cem build`, name conditions and full vanilla hiding.
- [Rendering](Rendering): per-part glow, first-person fixes, text outlines, leaving parts out of entity glow, the end portal and hidden pivots.
- [First Person and HUD](First-Person-and-HUD): the `FirstPerson` parent type, HUD part levels and first-person screen positions.
- [Lua Additions](Lua-Additions): read-only views of avatar variables, text size, the lighter debug library, screen titles and `physics`.
- [Builds](Builds): the 26.4.1 build next to the 1.21.8 build, what differs, known issues and how to build.
- [Performance on 26.4.1](Main-Build-Performance): `/figura perf`, removed permissions, culling, `kinematics` and other speedups.
- [Host APIs on 26.4.1](Main-Build-Host-API): content fingerprints, body control, the HUD post effect, input blocking, camera and attribute APIs.
- [History](History): which version added what, newest first.

The short overview lives in the [README](https://github.com/kwangsoo-assemble/MCmod_Figura_quadaFork#readme).

## Old README sections

Other READMEs point to sections of the old README by number, such as "core README section 17".
Each page keeps the old section numbers in its headings.

| Old section | Page |
|---|---|
| Notice | this page |
| At a glance | [README](https://github.com/kwangsoo-assemble/MCmod_Figura_quadaFork#readme), [Builds](Builds) |
| Changes from upstream (intro) | [Upstream Base](Upstream-Base) |
| 1. Figura 0.1.6 features ported | [Upstream Base](Upstream-Base) |
| 2. FSB (Figura Server Backend) client | [FSB Client](FSB-Client) |
| 3. Server packets for other players' avatars | [FSB Client](FSB-Client) |
| 4. Flashback replay support | [FSB Client](FSB-Client) |
| 5. FSB avatar distribution fixes | [FSB Client](FSB-Client) |
| 6. Per-part vanilla glow (outline) | [Rendering](Rendering) |
| 7. First-person rendering fixes | [Rendering](Rendering) |
| 8. New commands `nonhost_load`, `nonhost_unload`, `netlock` | [Avatars on Other Players](Avatars-On-Other-Players) |
| 9. New command `/figura reload all` | [Avatars on Other Players](Avatars-On-Other-Players) |
| 10. UI | [FSB Client](FSB-Client) |
| 11. Version number | [Upstream Base](Upstream-Base) |
| 12. Mob (CEM) avatars | [Mob Avatars](Mob-Avatars) |
| 13. Text task and name tag outlines | [Rendering](Rendering) |
| 14. `entity:getVariable` and `world.avatarVars()` | [Lua Additions](Lua-Additions) |
| 15. `server_data` | [Server Data](Server-Data) |
| 16. Single-player local mode | [Server Data](Server-Data) |
| 17. Wardrobe for other players, data pins, compile-once | [Avatars on Other Players](Avatars-On-Other-Players) |
| 18. New parent type `FirstPerson` | [First Person and HUD](First-Person-and-HUD) |
| 19. HUD part levels | [First Person and HUD](First-Person-and-HUD) |
| 20. Drawn size of a text task | [Lua Additions](Lua-Additions) |
| 21. Cheaper Lua execution | [Lua Additions](Lua-Additions) |
| 22. Title of the open screen | [Lua Additions](Lua-Additions) |
| 23. Leaving parts out of entity glow | [Rendering](Rendering) |
| 24. Screen position of a part in the first-person hand pass | [First Person and HUD](First-Person-and-HUD) |
| 25. Small rigid body groups (ragdolls), `physics` | [Lua Additions](Lua-Additions) |
| 26. End portal with shaders on, hidden hand item pivots | [Rendering](Rendering) |
| 27. Server state changed while the entity was unloaded | [Server Data](Server-Data) |
| 26.4.1 build (main) | [Builds](Builds), [Performance on 26.4.1](Main-Build-Performance), [Host APIs on 26.4.1](Main-Build-Host-API) |
| Building | [Builds](Builds) |
| Related projects | this page |
| License | [README](https://github.com/kwangsoo-assemble/MCmod_Figura_quadaFork#license) |

Sections 1 to 27 describe the 1.21.8 build.
The 26.4.1 build has all of them too, except where [Builds](Builds) says otherwise.

## Related projects

- [MCplugin_FiguraFSB_quadaFork](https://github.com/kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork): the companion server plugin (Paper / Purpur). It holds the original of `server-common/`.
- [MCplugin_FiguraController](https://github.com/kwangsoo-assemble/MCplugin_FiguraController): the server-owned state and signal plugin (see [Server Data](Server-Data), Paper / Purpur, MIT).
- [MCmod_SillyPlugin_quadaFork](https://github.com/kwangsoo-assemble/MCmod_SillyPlugin_quadaFork): the SillyPlugin add-on built against this fork.
- [MCmod_FiguraFlashback](https://github.com/kwangsoo-assemble/MCmod_FiguraFlashback): keeps recorded avatars in Flashback replays.
