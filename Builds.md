# Builds

Since 2026-12-18, `main` is the Minecraft 26.4.1 build.
The 1.21.8 build moved to the [`1.21.8`](https://github.com/kwangsoo-assemble/MCmod_Figura_quadaFork/tree/1.21.8) branch.
26.3 is not supported.
The port first went to 26.3, that branch was moved to 26.4.1, and then the 26.3 branch was deleted.
The old `+26.3` releases are still there.

Old README sections 1 to 27 describe the 1.21.8 build.
This page lists what differs on 26.4.1.
[Performance on 26.4.1](Main-Build-Performance) and [Host APIs on 26.4.1](Main-Build-Host-API) list the features that only 26.4.1 has.

| | 26.4.1 (`main`) | 1.21.8 (`1.21.8` branch) |
|---|---|---|
| Minecraft | 26.4.1 (Fabric), installs on 26.4.x | 1.21.8 (Fabric) |
| Loader | Fabric only | Fabric only (the Forge and NeoForge modules are excluded from the build) |
| Java | 25 | 21 |
| Mod version | `0.1.6.54+26.4.1` | `0.1.6.20` (latest release `v0.1.6.20`) |
| Based on | The `26.3` branch of [NoFigura](https://github.com/Stranik2504/NoFigura) (a 26.x port of Figura, up to `ce0017d2`, its Vulkan rendering included), with this fork's changes on top | A 1.21.8 port of Figura 0.1.5, plus the Figura 0.1.6 (MC 1.21.4) features ported over |
| Companion plugins | `main` of both plugin repositories (Paper / Purpur 26.4.1): FiguraFSB `0.1.6.2+26.4.1`, FiguraController `0.2.3+26.4.1` | [MCplugin_FiguraFSB_quadaFork](https://github.com/kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork) and [MCplugin_FiguraController](https://github.com/kwangsoo-assemble/MCplugin_FiguraController) (Paper / Purpur 1.21.8) |
| Release tags | `v0.1.6.54+26.4.1`, "Latest" on `main` | tags without a suffix |

The fourth version number of the 26.4.1 build is its own release number.
It is counted separately from the 1.21.8 build.
Neither build is wire-compatible with the official FSB.

## Included on 26.4.1

Everything the 1.21.8 build has up to 0.1.6.18 is included:

- the FSB client (connect, upload, download, pings), and server packets for other players' avatars
- `server_data` and the single-player local mode
- the fourth version number, data pins and the folder compile cache
- receiving Flashback packets
- the new commands (sections 8, 9, 12)
- the `FirstPerson` parent type (18)
- holding server state changes while the entity is unloaded (27)
- per-part glow, attached armor and held items included, also in first person (6)
- the first-person rendering fixes (7)
- for mob (CEM) avatars: the render tweaks, full vanilla hiding, name tag hiding, the name condition and per-name avatars (12)
- the Wardrobe screen for other players (17)
- hand item pivots in first person and on the HUD, and HUD part levels (19)
- drawn size of a text task (20), the lighter debug library (21) and the title of the open screen (22)
- leaving parts out of entity glow (23)
- screen position of a part in the first-person hand pass (24)
- small rigid body groups, `physics` (25)
- end portal with shaders on, and hidden hand item pivots (26)

The two upload choices in the Wardrobe from the 1.21.8 build are not here.
See "No official cloud connection" below.

## Differences from the 1.21.8 build

- Chat, error and docs text written by this fork uses plain punctuation (`,` `.` `:` `...` `->`) instead of the em dash, middle dot, ellipsis and arrow characters (`0.1.6.37+26.4`).
- HUD part levels follow the order in which 26.4.1 collects its GUI, so three things moved:
  - inside the hotbar group the order is health, experience, hotbar, item name
  - the F3 debug screen is collected after screens and toasts
  - subtitles come last
  - The full order, bottom to top:
    `BOTTOM · CAMERA_OVERLAY · CROSSHAIR · STATUS_BARS · EXPERIENCE · HOTBAR · ITEM_NAME · EFFECTS · BOSS_BAR · SLEEP · SCOREBOARD · ACTIONBAR · TITLE · CHAT · PLAYER_LIST · SCREEN_BACKGROUND · CHAT_FOCUSED · SCREEN · SCREEN_CARRIED · TOOLTIP · DEBUG · SUBTITLES · TOP`
  - The level names are the same as in the 1.21.8 build, and the visible z range is -10000 to +10000.
- With [VanillaHUD](https://modrinth.com/mod/vanillahud) installed (`0.1.6.17+26.4`):
  - VanillaHUD draws the elements it takes over (health, hotbar, experience, …) again after vanilla's HUD.
    So the levels of those elements are held back and put in right after that.
    Parts stay above the moved elements.
  - The cost: those levels are also above the vanilla elements that VanillaHUD leaves alone, such as the chat lines.
  - Without VanillaHUD nothing changes.
- `setGlow(false)` is rebuilt on the 26.x glow (parts are sent again in the outline stage).
  It behaves the same.

## No official cloud connection (`0.1.6.25`, only on 26.4.1)

The companion server plugin (FSB) is the only way avatars are sent and received and pings are carried.
Nothing connects to the official Figura cloud.

- The Wardrobe's upload and delete buttons are enabled only while connected to an FSB server.
  Pressing upload sends straight to the server, with no menu.
- An upload started some other way (add-ons, other mods) is not sent when there is no FSB.
  It shows "Not uploaded: this server has no Server Cloud" instead.
- Where there is no FSB (single player, replays, servers without FSB), other players' avatars are not shown.
  Pings run only on your own screen.
  Your own avatar still shows, locally.
- Removed along with it:
  - downloading emojis and translation files (emojis are empty and text is in English)
  - the Wardrobe notice (motd)
  - the "new version available" link
  - special badges and `/figura badge`
  - `/figura backend2`
  - the settings `Figura Cloud IP`, `Update Channel`, `Cloud Connection Toasts`, `Local Assets` and `Redownload Assets`
- The fourth slot of the status bar (cloud) shows whether you are connected to an FSB server.
- The avatar version warning compares only with this mod's version.
  The fourth number of the uploader's version is dropped (`0.1.6.22`).
- The Wardrobe has no Help tab either.
  There are two tabs, Wardrobe and Settings.

## The popup key opens the wardrobe for other players (`0.1.6.26`, only on 26.4.1)

Look at another player and press the popup key to open the wardrobe for that player ([section 17](Avatars-On-Other-Players)).
The setting is `Player Wardrobe`, the same key as before.

- The popup menu (Cancel, Reload Avatar) is no longer opened.
  Pressing the key while not looking at another player does nothing.
- Right-clicking a player with a debug stick no longer opens the wardrobe.
  The debug stick is vanilla again.
- The wardrobe has a Reload from Server button.
  It removes the pin and loads the player's own avatar again (in a replay, the recorded one).
  If nothing was pinned, it just reloads their avatar.
  That was the job of the old popup "Reload Avatar".

## Also installs on 26.4.x (`0.1.6.49`)

The accepted game version is widened from `26.4.1` alone to `~26.4` (26.4.x).
The code is unchanged.

## Fixes taken from the NoFigura 26.4.1 port (`0.1.6.48`)

- HUD text with no depth and HUD glow with no culling work again on 26.4.1.
- Fullbright parts with a `_CULL` render type are fullbright.
- `host:screenshot` and atlas textures are filled and uploaded once the GPU read is done.

## Fixed while moving to 26.x

- HUD parts not being drawn.
- A crash in the cape stage when an avatar is put on a mannequin (`0.1.6.39`).
- Text task backgrounds and outlines are now drawn with vanilla's text feature.
- The game crashing on render types such as `CUTOUT` when Improved Transparency (OIT) is on.
- A crash with the `LINES` render type.
- `GLINT2` and `SOLID` now look the way they do on 1.21.8.
- `SOLID` under Iris shader packs.
- A crash when quitting the game.
- Text backgrounds, text shadows and the far side of parts being cut off on the HUD and in portraits (projection depth range).
- Translucent parts on the HUD being sorted in the wrong order with OIT on.
- World-parented parts (props included) not being drawn in first person.
- First-person arm parts barely rotating (radians passed as degrees).
- Translucency sorting being off in the first-person hand pass with OIT on (vanilla translucent held items included).
- The first-person hand pass now uses OIT too.
  Translucent parts that cut into each other, or into a held stained glass, blend correctly.
  Vanilla's hand pass has no OIT.
  This works only without a shader pack, and runs only when translucent hand parts are present (measured about 0.08 ms per frame).
- The blending render types that Figura defines itself (`BLURRY`, `CUTOUT_EMISSIVE_SOLID`) losing translucency sorting with OIT on.
  They now have vanilla OIT counterparts.
- Glint (`GLINT`, `GLINT2`, `TEXTURED_GLINT`) not showing over a translucent base with OIT on.
  It has an additive OIT counterpart.
  Translucency in front still dims it, and there is no measurable frame cost.

## Known issues on 26.4.1

- The maintainer has not fully checked this branch in game yet.
- With OIT on, glint lands on every overlapping translucent face, not just the front one.
  So it is brighter than with OIT off.
- A part whose primary render type is a glint (no base underneath) shows only with OIT on.
  It does not show with OIT off or on 1.21.8.
- The two glint issues above were seen on 26.3 and have not been checked again on 26.4.1.
- `END_PORTAL`, `END_GATEWAY` and `TEXTURED_PORTAL` come out black under Iris shader packs.
- SillyPlugin and FiguraSVC have no 26.4.1 builds yet.

## Building

26.4.1 (`main`): JDK 25.

```
./gradlew :fabric:build
```

The jar goes to `fabric/build/libs/`, named like `figura-<version>+26.4.1-fabric-mc.jar`.

1.21.8 (`1.21.8` branch): JDK 21 is required.
Newer JDKs do not work with this Gradle version.

```
./gradlew :fabric:build
```

The jar goes to `fabric/build/libs/`, named like `figura-0.1.6.20+1.21.8-fabric-mc.jar`.

Build setup changes on the 1.21.8 branch: `settings.gradle` (Fabric and `server-common` only), `gradle.properties` (the version), `build.gradle`, `common/build.gradle`, `fabric/build.gradle`, `fabric.mod.json`
