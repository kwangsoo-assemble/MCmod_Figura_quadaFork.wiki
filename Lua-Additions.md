# Lua Additions

## 14. `entity:getVariable` and `world.avatarVars()`: read-only views instead of copies

These two APIs read the values that other avatars publish with `avatar:store(key, value)` ("avatar variables").

- Both used to make a recursive deep copy of the other avatar's whole store on every call.
  They now return a read-only view that wraps the store without copying.
  - `entity:getVariable(key)` wraps just that slot (the whole store when no key is given).
  - `world.avatarVars()` gives one view per avatar.
  - Nested tables are wrapped lazily, when read.
  - Reading one key from a store of 100,000 values (offline measurement):
    original slots read 118,007 to 2, allocation 3.1 MB to 1.3 KB, 1.2 ms to 73 ns.
- Writes (`t.x = 1`, `rawset`, `table.insert`, `setmetatable`, …) raise `table is read-only`.
- It is a live view, not a snapshot.
  If you keep it, later changes by that avatar show through.
  Fetch it again after that avatar reloads.
  If the owner removes keys while you iterate it with `pairs`, `next` may raise an error.
- Bonus: the old copy overflowed the stack on cyclic tables (`a.b.a == a`).
  The view does not.
- Public API signatures are unchanged, so add-ons do not need to be rebuilt.

Code: `lua/ReadOnlyLuaView.java` (new), `lua/api/entity/EntityAPI.java`, `lua/api/world/WorldAPI.java`

## 20. Drawn size of a text task: `TextTask:getTextWidth()`, `getTextHeight()` (0.1.6.9)

- They return the width and height of the text a text task is drawing now, in GUI pixels (before the task scale).
  This is after wrapping by the max width (`setWidth`) and after badges and emojis are put in.
- `getWidth()` is the wrap width setting, so it cannot size a box to the text.
  Use these to fit a box or background to the text.
- Height = lines x 9 + (lines - 1) x 1.
  Both are 0 when there is no text.
- It is the same calculation as `client.getTextDimensions(text, maxWidth, wrap)`, without parsing the text again.
  It uses the cache the renderer uses.

Code: `model/rendertasks/TextTask.java` (`getTextWidth`, `getTextHeight`)

## 21. Cheaper Lua execution: a lighter debug library (0.1.6.10)

- Just by being loaded, the LuaJ debug library records the call state (with a synchronized lock) on every Lua instruction.
  The instruction limit, error line numbers and stack tracebacks read that record.
  Even with no hook set, this was about half of the Lua time.
- The subclass `FiguraDebugLib` keeps the current frame from the call and return events.
  On each instruction it only writes the instruction position (`pc`) into that frame.
  Lua runs about 36 to 39% faster for every avatar.
  Measured offline, one frame of a mob avatar went from 0.385 to 0.246 ms.
- These give the same output as upstream (24 comparisons, no difference):
  error file:line, stack tracebacks, `error(msg, 2)`, the instruction limit, blocking a `pcall` escape after the limit, periodic hooks (SillyPlugin's execution time limit), line, call and return hooks, and coroutines.
- To turn it off, the JVM argument `-Dfigura.stockDebugLib=true` uses the upstream `DebugLib` (no rebuild needed).
  `latest.log` gets one line saying which one is loaded (`Lua debug library: …`).
- The debug library is not removed altogether.
  Without it, an endless loop is never stopped.

Code: `common/src/main/java/org/luaj/vm2/lib/FiguraDebugLib.java` (new, it lives in the LuaJ package to use LuaJ's package-private fields), `lua/FiguraLuaRuntime.java`

## 22. Title of the open screen: `host:getScreenTitle()` (0.1.6.11)

- It returns the title of the screen that is open now, as plain text (`Component.getString()`).
  For a chest it is that chest's name (a `CustomName` set with an anvil or a command).
  It is `nil` when not the host or when no screen is open.
- The name of a chest, trapped chest or barrel does not reach the client in the block entity NBT (its update tag is empty).
  The only place the client gets the name is the title of the "open screen" packet.
  So together with `getScreen()` (class name) and `getScreenSlotCount()`, this tells which chest was opened.

Code: `lua/api/HostAPI.java` (`getScreenTitle`)

## 25. Small rigid body groups (ragdolls) in Java: the `physics` global (0.1.6.14)

- It computes a few bodies joined by joints, such as a ragdoll, in Java.
  This is much lighter than physics written in avatar Lua.
  Block collision is read directly, without creating Lua objects.
- `physics:newWorld(table)` returns a world handle.
  Bodies (half size, mass, position, rotation), joints (a point joint plus a cone and twist range) and pairs that never collide are given as tables.
  `physics.VERSION` tells the feature version.
- Handle methods:
  - `step()` (one tick)
  - `setVelocity`, `getVelocity` (blocks per tick)
  - `getBodyPos`, `getBodyRot`
  - `getState`, `setState` (root position plus a quaternion per body, the shape to send to other screens and rebuild there)
  - muscles: `captureMuscleTargets`, `setMuscle` (hold briefly, then go limp)
  - a grab spring: `setGrab`, `clearGrab`
  - sleeping: `isAsleep`, `wake`
  - `isHealthy` (false after the world rolled back a bad step)
  - start-pose tidying right after `newWorld`:
    `clampToLimits` folds every joint into its range, and `ignoreStartOverlaps` turns off collision between body pairs that start inside each other until they separate.
- The solver is sequential impulses with substeps and soft constraints (stiffness as Hz, damping ratio).
  It is stable even for limbs with small inertia.
- A step with non-finite values or excessive speed is rolled back.
  No exception is thrown to Lua.
- It charges avatar instructions for "bodies x substeps", the same way as `Avatar.punish`.

Code: `lua/api/physics/` (`PhysicsAPI`, `PhysicsWorldAPI`, `LevelBoxSource`), `lua/api/physics/solver/` (a solver with no Minecraft dependency, offline tests live in the harness, `projects/template_promotions/tests/ragdoll_physics/`)
