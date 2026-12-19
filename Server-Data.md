# Server Data

## 15. `server_data`: server-owned states and signals (companion: FiguraController)

The companion server plugin [MCplugin_FiguraController](https://github.com/kwangsoo-assemble/MCplugin_FiguraController) (Paper / Purpur, MIT) attaches states to players, mobs and a global scope.
The core receives them and keeps them in a client-wide store outside avatars.
Every avatar reads them through the Lua global `server_data`, player avatars and mob (CEM) avatars alike.

- Transport: a single FSB server packet named `figuracontroller:v1` (`id` is the name's `hashCode()`).
  - The body is a binary op stream (name dictionary, subject, SET, UNSET, FULL, DROP, SIGNAL, RESET).
  - The core intercepts it before avatars, so nothing is lost while an avatar is not loaded yet.
  - Values survive avatar reloads and mob avatars being recreated.
- The server decides who receives what.
  - Player and mob states go only to clients that are tracking the subject, and are dropped when they stop tracking it.
  - Global states go to everyone.
- Lua `server_data` is read-only, because only the server writes.
  Call its methods with a colon `:`.
  - `server_data:get(name)` and `server_data:get(entity|uuid, name)` return the subject's own value, falling back to the global value.
  - `getGlobal(name)` and `getAll([entity|uuid])`.
  - Returned tables are read-only (writing raises an error).
    `getAll` returns a new table on every call.
  - `watch(entity|uuid)` and `unwatch(…)` also receive events for another subject.
    Its current values arrive once as `initial` right away.
  - `send(name, data)` sends a signal to the server.
    It works only for the host player avatar (it is an error from mob or other players' avatars).
    It returns `false` when FSB is not connected.
- Events: `server_data.STATE_CHANGED:register(fn[, name])`, or assign `function server_data.STATE_CHANGED(...)`.
  Assignment registers too, and names are case-insensitive, like `events`.
  - `STATE_CHANGED(name, new, old, subject, initial)` fires on the next tick, only when old and new differ.
    When an avatar loads, the current values arrive once with `initial = true`.
    `subject` is a UUID (`nil` for global).
  - `SIGNAL(name, data, subject)` is one-shot.
    A global signal reaches every avatar on the client.
  - A global change reaches only the avatars that have no own value for that name (the ones showing the global value).
- On connect the core sends HELLO (protocol version).
  The server sends everything once and then only changes.
  There is no periodic full resend.
- Flashback: the whole store is written into every recording snapshot.
  So rewinding and skipping ahead restore the state of that moment.
- On servers without the plugin it does nothing.

Code: `serverdata/` (new), `lua/api/ServerDataAPI.java` (new), `mixin/compat/FlashbackRecorderMixin.java` (new), `server/packets/handlers/s2c/S2CCustomFSBPacketHandler.java` (interception), codec `kr/asmbl/figuracontroller/protocol/` (new, the original lives in the plugin repository and the same files are copied here)

## 16. Single-player local mode: states, signals and pings without a server

Single-player has no FiguraController or FSB server, so `server_data` stays empty.
With `sync_pings` on, pings also do not run until the avatar is uploaded and the ping has made a round trip through the cloud.
To check avatars quickly in single-player, the core plays that part only while an integrated server is running on this PC.

- It is on when you are the host of the integrated server (single-player, or the host of a LAN world), it is not a Flashback replay, and FSB is not connected.
- It is off when you join a multiplayer server, in replays and for LAN guests.
  Then the original code runs unchanged.
- `/fc` has the same shape as the FiguraController server's `/fc`: `state get|set|unset|clear`, `signal`, `status`, `local quiet [on|off]`.
  - Targets are only you (`@s`, your name, your UUID) and `global`.
    There are no mobs.
  - Values are read the way the server reads them: strict JSON gives that value, and anything else stays a plain string.
  - Arguments are split on spaces like the server.
    So a command typed in single-player works as-is on the server.
  - `--expire <ticks>` is emulated, and it pauses while the game is paused.
  - `--private`, `--transient`, `--to` and `--dry-run` are accepted and ignored.
    There are no presets.
  - It is a client command, but it is usable only while the mode is on.
    Otherwise it is an "unknown command", and Fabric passes it on to the server's `/fc`.
    It does not hide the server command or its suggestions in multiplayer.
  - Commands an avatar types with `host:sendChatCommand("/fc …")` are handled too, when Figura's "chat messages" setting is on.
  - Success replies (set, unset, clear, signal) are printed in grey.
    `/fc local quiet on` turns them off together with the avatar-signal printout.
    Queries and errors still show, and it comes back on after a restart.
    On the server, `/fc` success replies are off by default (`commandFeedback`).
- States and signals are turned into the same protocol bodies the server sends, and put into the store.
  So events, `old` and `initial` arrive through the same path as with a server.
  Everything is cleared when you leave the world (nothing is saved).
- `server_data:send` has no server to receive it.
  So it is printed to chat as `[싱글 fc] 신호 ← name data` and returns `true` (turn it off with `/fc local quiet on`).
- Pings run on the spot, with no upload and no cloud round trip, even right after a file-save reload.
  - Limits are counted the same way as the FSB server (a fixed 20-tick window), with the constants in `PingLimiter`.
  - They are currently 64 pings and 131,072 B.
    These are the maintainer's server FSB config, not the FSB defaults of 32 and 1,024.
  - Over the limit, the same error toast as the server appears and the ping is dropped.
  - `client.pingRateLimit()` and `client.pingSizeLimit()` return these values too.
- Single-player recordings (Flashback) do not contain changes, signals or pings.
  Check replay-related behaviour on a server.

Code: `serverdata/LocalServerData.java`, `serverdata/LocalBodies.java`, `serverdata/LocalValueParse.java` (a copy of FiguraController `core/ValueParse`), `serverdata/PingLimiter.java`, `serverdata/LocalArgs.java`, `commands/LocalFcCommand.java` (all new), `serverdata/ServerDataStore.java`, `avatar/AvatarManager.java`, `lua/api/ping/PingFunction.java`, `backend2/NetworkStuff.java`, `fabric/src/main/java/org/figuramc/figura/commands/fabric/FiguraCommandsFabric.java` (`/fc` registration)

## 27. Server state changed while the entity was unloaded: held, then delivered once (0.1.6.18)

On a viewer's client, `server_data` state changes could arrive while the avatar owner's entity was unloaded (a far teleport, out of tracking range).
They fired no `STATE_CHANGED` and were dropped.
`ENTITY_INIT` does not run again when the entity comes back.
So an avatar that changes its look from events stayed in the old look, on that client only.

- Those changes are now held per avatar.
  They are delivered once after the entity is back, as "first value to current value".
  Nothing is delivered if the value ends up the same.
  - A name whose global value changed is delivered on the tick the entity returns.
  - A name whose own value (or a `watch`ed subject's) was touched is delivered 3 ticks later.
    This way the value is not seen as briefly missing while the server sends "drop, then the full set" when tracking starts again.
  - As a result, the `nil` to value event that used to fire every time a player came back into view is gone (no change, no event).
  - `SIGNAL` is still dropped, because a one-shot effect that happened while the entity was away is over.
  - Changes before `ENTITY_INIT` (while the avatar is first loading) are also still dropped.
    The initial values are given at `ENTITY_INIT`.
- Stored values (`server_data:get`, `getAll`) were always current.
  Only the events changed.

Code: `serverdata/HeldChanges.java` (new), `serverdata/ServerDataStore.java` (`flushEvents`)
