# History

The downloads and the full notes of each version are on the [Releases](https://github.com/kwangsoo-assemble/MCmod_Figura_quadaFork/releases) page.

The two builds count the fourth version number separately.
So `0.1.6.18` on 26.4.1 is not the same change as `0.1.6.18` on 1.21.8.
A date is given where that version has a release.

## 26.4.1 build (`main`)

The build was first released for 26.3 (`+26.3` tags), then for 26.4 (`+26.4` tags), and now for 26.4.1 (`+26.4.1` tags).

- `0.1.6.54+26.4.1` (2026-12-27): spears held on the hand item pivots (`RightItemPivot`, `LeftItemPivot`) now get the same motion as vanilla when stabbing and aiming, and `renderer:setVanillaItemMotion(false)` turns it off.
- `0.1.6.53+26.4.1` (2026-12-26): fixed the game crashing when an avatar with the `SOLID` render type is on screen with shaders off and Improved Transparency on, and `SOLID` parts now sort with other translucent objects there.
- `0.1.6.52+26.4.1` (2026-12-25): particles spawned by avatars no longer stay in memory after they die (with AsyncParticles, or after a dimension change).
- `0.1.6.51+26.4.1` (2026-12-23): [turning off the blur behind screens](Main-Build-Host-API).
- `0.1.6.50+26.4.1` (2026-12-20): the first release tagged for 26.4.1.
- `0.1.6.49`: [also installs on 26.4.x](Builds).
- `0.1.6.48+26.4` (2026-12-17): [fixes taken from the NoFigura 26.4.1 port](Builds).
- `0.1.6.47`: [avatar texture names are reused](Main-Build-Performance).
- `0.1.6.46`: [Blockbench animations of avatars you cannot see](Main-Build-Performance) only advance their time.
- `0.1.6.45`: [furniture on display entities](Main-Build-Performance).
- `0.1.6.42` to `0.1.6.44`: [the `kinematics` global](Main-Build-Performance).
- `0.1.6.41`: hidden or empty WORLD parts no longer stop [radius culling](Main-Build-Performance).
- `0.1.6.39`: three more `/figura perf` columns, and a fix for a crash in the cape stage on mannequins ([Builds](Builds)).
- `0.1.6.37+26.4`: plain punctuation in chat, error and docs text ([Builds](Builds)).
- `0.1.6.36+26.4` (2026-12-14): [`getFirstPersonScreenPos()`](First-Person-and-HUD) works on 26.4.1.
- `0.1.6.35+26.4` (2026-12-14): [reading the vanilla pose, driving vehicles](Main-Build-Host-API).
- `0.1.6.34`: [turning off pushing, forced prone](Main-Build-Host-API).
- `0.1.6.33`: [reading attributes, overrides, name tag distance](Main-Build-Host-API).
- `0.1.6.32`: [camera effect scales, turning off body effects](Main-Build-Host-API).
- `0.1.6.31`: [avatar keybinds in the vanilla Controls screen](Main-Build-Host-API).
- `0.1.6.30`: [input blocking, forced sneaking and a camera type lock](Main-Build-Host-API).
- `0.1.6.29`: the HUD post effect also covers HUD elements drawn again by OneConfig and VanillaHUD.
- `0.1.6.28`: [HUD post effect layer](Main-Build-Host-API).
- `0.1.6.27`: [body control and skins](Main-Build-Host-API), the SillyPlugin features moved into the core.
- `0.1.6.26`: [the popup key opens the wardrobe for other players](Builds).
- `0.1.6.25`: [no official cloud connection](Builds).
- `0.1.6.23`, `0.1.6.24`: [avatar content fingerprint](Main-Build-Host-API).
- `0.1.6.22`: the avatar version warning drops the fourth number of the uploader's version.
- `0.1.6.21`: [part boxes, view checks and auto culling](Main-Build-Performance).
- `0.1.6.20`: [avatar radius culling](Main-Build-Performance).
- `0.1.6.19`: [permissions removed](Main-Build-Performance).
- `0.1.6.18`: [`/figura perf`](Main-Build-Performance).
- `0.1.6.17+26.4`: HUD part levels work with [VanillaHUD](Builds).
- `0.1.6.12+26.3` (2026-12-09): a release of this build for 26.3.

## 1.21.8 build (`1.21.8` branch)

- `0.1.6.18` (2026-12-09): [server state changed while the entity was unloaded](Server-Data) is held, then delivered once.
- `0.1.6.17`: [end portal with shaders on, hidden hand item pivots](Rendering).
- `0.1.6.16` (2026-12-01): [one mob avatar per name](Mob-Avatars).
- `0.1.6.15` (2026-11-26): [name condition for mob avatars](Mob-Avatars).
- `0.1.6.14`: [the `physics` global](Lua-Additions).
- `0.1.6.13`: [`ModelPart:getFirstPersonScreenPos()`](First-Person-and-HUD).
- `0.1.6.12`: [leaving parts out of entity glow](Rendering) with `setGlow(false)`.
- `0.1.6.11`: [`host:getScreenTitle()`](Lua-Additions).
- `0.1.6.10`: [the lighter debug library](Lua-Additions).
- `0.1.6.9`: [HUD part levels](First-Person-and-HUD) and [the drawn size of a text task](Lua-Additions).
- `0.1.6.8`: held items at HUD pivots ([Rendering](Rendering)).
- `0.1.6.6`: [the `FirstPerson` parent type](First-Person-and-HUD).
- `0.1.6.5`: [the wardrobe for other players, data pins, compile-once](Avatars-On-Other-Players).
- `0.1.6.4`: [two upload choices in the Wardrobe](FSB-Client), Main Cloud or FSB.
- Before the fourth number, releases used a SemVer pre-release tag, up to `0.1.6-but-ai-edited.3` ([Upstream Base](Upstream-Base)).
