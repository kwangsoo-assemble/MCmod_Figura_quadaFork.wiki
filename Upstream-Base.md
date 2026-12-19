# Upstream Base

## Changes from upstream

The 1.21.8 build is compared against upstream branch `1.21.8` at [`19195ab`](https://github.com/FiguraMC/Figura/commit/19195ab98ae71f76957fdaf95156781daad728ca).
The 26.4.1 build is a different base. See [Builds](Builds).

The "Code" paths under each item on these pages are relative to `common/src/main/java/org/figuramc/figura/`.
Paths that start with `fabric/` or `server-common/` are relative to the repository root.
"(new)" marks files that upstream does not have.

Registration of the new mixins, commands and Lua APIs, and their doc strings, live in these files:
`figura-common.mixins.json`, `commands/FiguraCommands.java`, `lua/FiguraAPIManager.java`, `lua/docs/` and `assets/figura/lang/en_us.json`.

## 1. Figura 0.1.6 features ported

Features added on upstream branch `0.1.6-dev/1.21.4` (MC 1.21.4) are carried over to 1.21.8.

- Updated settings and language entries.
- Lua quality-of-life: the vector `__div` metamethod is static, and operator error messages are clearer.
- `PermissivePath`: an OS-independent path implementation for resolving script and resource paths inside avatars.
- Badge system.
- Rewritten Blockbench parser (`BlockbenchParser2`), with the V4 and V5 formats and lazily compiled keyframes.
- Small upstream fixes that came along:
  - the sign of the 2x2 matrix inverse
  - the environment argument of Lua `load()`
  - sizes shown in KiB
  - the error message for malformed links
  - Blockbench export format 4.10
  - clearing a player's avatar when they join, so it is fetched fresh
- 1.21.8 API changes:
  - NBT getters return `Optional` (`getXxxOr`)
  - `ResourceLocation.fromNamespaceAndPath`
  - the common `Minecraft.disconnect(Screen, boolean)` entry point

Code: `parsers/BlockbenchParser2.java` and 5 more new files in `parsers/` (the old `BlockbenchModel` and `BlockbenchModelParser` are removed), `animation/Keyframe.java`, `utils/PermissivePath.java` (new), `commands/BadgeCommand.java` (new), `lua/LuaTypeManager.java`, `math/`, `mixin/PlayerSocialManagerMixin.java` (new)

## 11. Version number

To avoid confusion with the official 0.1.6, the version adds a fourth number after the upstream version.
For example `0.1.6.18`, with the jar `figura-0.1.6.18+1.21.8-fabric-mc.jar`.
The fourth number is this fork's own release number.
Up to the third release it was a SemVer pre-release tag (`0.1.6-but-ai-edited.3`).

- The wardrobe, F3 and `client:getFiguraVersion()` show all four numbers.
- Comparisons with upstream, backend and avatar versions use 0.1.6 without the fourth number.
  Otherwise `0.1.6.8` would be higher than `0.1.6`, and official 0.1.6 avatars would look outdated.
- `Version` reads, compares and prints the fourth number only when it is present.
  Upstream-style versions (`0.1.5`) stay as they are.
- Older forks and the official Figura read `0.1.6.8` as an invalid version and skip the comparison.
  Avatars still show.
- Fabric Loader accepts a fourth number, so other mods' `figura >=0.1.6` requirements are met.
- The version inside the jar (what the mod list shows) looks like `0.1.6.50+26.4.1`.
  Unlike upstream, no git hash (`-741b6afa`) is appended (26.4.1 build, from `0.1.6.50`).
  The fourth number goes up with every change, so the hash is not needed.
- The 26.4.1 build counts its fourth number separately from the 1.21.8 build.

Code: root `gradle.properties`, `utils/Version.java`, `FiguraMod.java` (`COMPARE_VERSION`), `avatar/Avatar.java`, `backend2/NetworkStuff.java`, `gui/screens/WardrobeScreen.java`
