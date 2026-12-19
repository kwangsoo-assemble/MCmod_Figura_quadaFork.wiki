# Avatars on Other Players

## 8. New commands `nonhost_load`, `nonhost_unload`, `netlock`

These commands put a local avatar on another player and keep it there.
They are for cases like recording replays, where someone else's avatar has to stay fixed on your side.

- `/figura nonhost_load <target> <path>` puts a local avatar on the target and pins it.
  Cloud, FSB and websocket events can no longer overwrite it.
- `/figura nonhost_unload <target|all>` removes the pin.
- `/figura netlock on|off|status` stops loading avatars from the network entirely.
- Pins and the lock are released when you leave the world (or the replay).
- `<target>` accepts client-side selectors: `@s @p @r @a @e @n` with `[type, name, team, gamemode, distance, x, y, z, dx, dy, dz, x_rotation, y_rotation, limit, sort]`.
  - Vanilla selectors are server-only and do not work in singleplayer or replays.
    So they are resolved from what the client knows (world entities, the tab list, synced teams).
  - Conditions the client cannot know (`tag`, `scores`, `nbt`, …) produce an error instead of an empty result.
- Public API: `AvatarManager.loadLocalAvatarFor`, `unpinAvatar`, `isPinned`, `getPinnedAvatars`, `setNetworkLocked`, `isNetworkLocked`, `acceptsNetworkAvatar` and more.
- Hot-reload watching of local avatars now applies to the host's avatar only.

Code: `commands/NonhostLoadCommand.java`, `commands/NetlockCommand.java`, `commands/TargetArgumentType.java`, `utils/selector/` (all new), `avatar/AvatarManager.java`, the network entry points that respect pins (`avatar/UserData.java`, `backend2/`), `mixin/MinecraftMixin.java`, `avatar/local/LocalAvatarLoader.java`

## 9. New command `/figura reload all`

It does the same as the "Reload all" button in the permissions screen.
It is also a command so that servers or scripts can ask the client to reload.
The 26.4.1 build has no permissions screen, so there only the command is left (see [Performance on 26.4.1](Main-Build-Performance)).

Code: `commands/ReloadCommand.java`

## 17. Wardrobe for other players, data pins, compile-once (0.1.6.5)

- Right-click another player with a debug stick to open a wardrobe for them.
  In the 26.4.1 build, look at them and press the popup key instead (see [Builds](Builds)).
  - Pick one of your local avatars to put on that player and pin it.
    It is the screen version of `/figura nonhost_load`.
  - It works in replays (Flashback's Replay Viewer), single-player, multiplayer and FSB servers.
  - It has no top tabs and none of the upload or delete parts of your own wardrobe.
    The change is only on your screen.
  - "Unselect" removes the pin.
    In a replay the avatar from the recording comes back ([MCmod_FiguraFlashback](https://github.com/kwangsoo-assemble/MCmod_FiguraFlashback)).
    Otherwise the player's own avatar comes back.
  - No interaction packet is sent.
    Right-clicking blocks, air or non-player entities stays vanilla.
- Data pins: `AvatarManager.pinAvatarData(UUID, CompoundTag)` and `getPinSource(UUID)` (`NONE`, `PATH`, `DATA`).
  - A path pin (by hand, `nonhost_load`, the wardrobe above) always wins.
  - Whatever clears the avatar, the same data comes back.
- Avatar load listener: `AvatarManager.addAvatarLoadListener((UUID, CompoundTag) -> …)`.
  It is called on the client tick thread whenever an avatar finishes loading (network, local or data pin).
- Compile once per folder: while a folder's fingerprint (file paths, modification times, sizes) stays the same, a copy of the compiled avatar is handed out.
  So putting one avatar on many players, or seeking a replay, does not compile it again.
  Saving a file recompiles it.

Code: `gui/screens/NonhostWardrobeScreen.java` (new), `gui/widgets/lists/AvatarList.java` (`Picker`), `gui/widgets/avatar/AvatarWidget.java`, `mixin/MinecraftMixin.java` (`startUseItem`), `avatar/AvatarManager.java`, `avatar/UserData.java`, `avatar/local/LocalAvatarLoader.java`
