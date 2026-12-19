# FSB Client

## 2. FSB (Figura Server Backend) client

Instead of the official cloud, the server you are connected to relays avatar uploads, downloads and pings.
The implementation comes from the official Figura repository's 1.20.6 branch.
The diff against `35d1b591`, the last commit before FSB, is ported to 1.21.8.

- Choosing where to upload: `Destination` (`BACKEND`, `FSB`, `BOTH`, `FSB_OR_BACKEND`).
- Upload and delete menus in the Wardrobe have two choices, Main Cloud or FSB (0.1.6.4).
  - On a server with FSB the Main Cloud entry is greyed out.
  - Elsewhere (single-player, replays, servers without FSB) the FSB entry is greyed out.
  - Hover a greyed entry to see why.
  - "Both" was removed, because template-based avatars quickly hit the Main Cloud size limit.
    `Destination.BOTH` stays for the SillyPlugin command.
  - The 26.4.1 build has no Main Cloud. See "No official cloud connection" in [Builds](Builds).
- FSB connection state in the status bar, and an FSB checkbox in the server edit screen.
- Lua: the `server_packets` global, so avatar scripts and server plugins can exchange packets.
  Also `client:fsbConnected()`, `client:pingRateLimit()` and `client:pingSizeLimit()`.
- The `server-common/` module holds the shared FSB protocol.
  It is the same source as the companion server plugin.

Code: `backend2/FSB.java`, `server/`, `lua/api/ServerPacketsAPI.java` (all new), `backend2/NetworkStuff.java`, `gui/screens/WardrobeScreen.java`, `gui/widgets/StatusWidget.java`, `mixin/gui/EditServerScreenMixin.java` (new), `mixin/ServerDataMixin.java` (new), `lua/api/ClientAPI.java`, `fabric/…/backend2/` (new), `server-common/` (new)

## 3. Server packets for other players' avatars (protocol change)

`CustomFSBPacket` gains an `avatarOwner` UUID.
Upstream only lets the host (your own avatar) use `server_packets`.
Now other players' avatar scripts can exchange packets with the server too.

- Because of this change the fork is not wire-compatible with the official FSB server or client.
  Use it together with the companion server plugin.
- The server decides whether to allow it, with the server setting `allowNonHostPackets` (off by default).

Code: `server-common/…/packets/CustomFSBPacket.java`, `lua/api/ServerPacketsAPI.java`, `server/packets/handlers/s2c/S2CCustomFSBPacketHandler.java`

## 4. Flashback replay support

While you watch a [Flashback](https://modrinth.com/mod/flashback) replay, recorded FSB server packets are still delivered to avatars.

- It is an optional dependency attached through reflection.
  Everything works without Flashback.
- Server packets are handled when `connected() || isInReplay()`.

Code: `compat/FlashbackCompat.java` (new), `backend2/FSB.java`, `server/packets/handlers/s2c/ConnectedPacketHandler.java`

## 5. FSB avatar distribution fixes

- The origin of an avatar hash is passed explicitly as an `AvatarSource` enum.
  Before, an FSB hash could be looked up on the official cloud, and the answer was cached under the FSB hash name.
  That brought old avatars back.
- The cache is split by origin.
  Official cache file names are unchanged, so existing caches are kept.
- Two missing `return`s in `FSB.acceptDataChunk` are fixed.
- Added a receiver for the `s2c/stream/init` packet that the server sends ahead of every avatar stream.
  Upstream had no receiver for it, so every avatar download logged an `Unknown custom packet payload` warning.
  Delivery was never affected, and the new receiver only accepts the packet.

Code: `avatar/AvatarSource.java` (new), `avatar/UserData.java`, `avatar/local/CacheAvatarLoader.java`, `backend2/NetworkStuff.java`, `backend2/FSB.java`, `server/packets/handlers/s2c/S2CInitializeAvatarStreamPacketHandler.java` (new), `server/packets/handlers/s2c/Handlers.java`

## 10. UI

- The FSB connection state is shown with the same icon and color (green `+`) as the official cloud connection.

Code: `gui/widgets/StatusWidget.java`
