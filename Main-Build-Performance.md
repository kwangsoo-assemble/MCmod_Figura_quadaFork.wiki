# Performance on 26.4.1

Everything on this page is only in the 26.4.1 build (`main`), not in the 1.21.8 build.

## Restructuring for filming (`0.1.6.18` to `0.1.6.21`)

The picture on screen stays the same, and drawing other players' avatars costs less.

### Measuring tool (`0.1.6.18`)

- `/figura perf [seconds]` (1 to 120, default 10) collects numbers per avatar:
  the time spent in tick, world render Lua, render Lua, part traversal and vertex writing, and the counts of drawn parts, faces and skips.
- The result goes to `figura/perf/perf_<time>.txt` and the log, with one line in chat.
- `/figura perf size` lists faces, parts and textures per loaded avatar.
- From `0.1.6.39` there are three more columns:
  animation apply (ms/frame), queued events (pings and so on, ms/s and count/s) and main-thread allocation (KB/frame, vertex writing excluded).
- Figura's sections in vanilla's profiler (F3 + L) are now behind the setting `profiler_sections` (off by default).
  Left on, they cost an open and close per part.

### Permissions removed (`0.1.6.19`)

- Every avatar always runs at MAX.
- There is no permissions screen, no trust buttons in the popup menu and no saved permissions file.
- `avatar:getPermissionLevel()` always returns `"MAX"`.
- The permission getters in Lua (`getMax…`, `canRenderOffscreen`, …) keep their names and return the MAX values.
- The "Reload all" button of [section 9](Avatars-On-Other-Players) went away with the permissions screen.
  Use the command `/figura reload all`.

### Avatar radius culling (`0.1.6.20`)

The old "render offscreen" at MAX drew avatars behind you and behind walls too.
Instead, an entity with an avatar is now drawn only while a sphere around its model touches the view.
The sphere radius is the farthest vertex x 2, at least 2 blocks.

- Distance and Sodium occlusion still do not hide it, so far avatars do not disappear.
- The Iris shadow pass checks its own shadow view, so shadows of avatars off screen stay.
- `renderer:setCullRadius(blocks | nil | false)`: nil is automatic, and false is always draw.
  `renderer:getCullRadius()` returns the value in use.
- Avatars with a visible WORLD part are never culled.
  Hidden or empty WORLD parts (no faces and no render tasks) do not count.
  WORLD and HUD parts are left out of the radius (0.1.6.41).
- Turning the setting `avatar_culling` (on by default) off draws everything as before.
- Avatars whose scripts move parts far away (tens of blocks with `setPos`) should set `setCullRadius(n)` or `false`.

### Part boxes, view checks and auto culling (`0.1.6.21`)

- `part:getBounds()` gives the rest-pose box in the part's pixel coordinates.
- `setBounds(min, max | nil)` sets it.
- `getWorldBounds()` gives the box enlarged 1.5x and moved by the last world matrix.
- `isInView([margin 0.5])`.
- `isOccluded()` is true only when the part is surely hidden by opaque full blocks.
  Glass, slabs and leaves do not hide it, and it is false beyond 64 blocks.
- `setAutoCull(bool)` (off by default): when on, the main pass skips the group in frames where its box is out of view.
  That skips its vertices, tasks, children and part Lua.
  `getAutoCull()` and `isCulled()` read it.
- The shadow pass, first person, HUD, portraits and skulls are never auto culled.
- A hidden part's matrix freezes, so ask a visible parent group.

### Measured

Test avatars, shaders off:

- An avatar behind you (24,000 faces): 7.24 to 0.63 ms per frame.
- Auto culling with half of the groups out of view: Figura time 3.17 to 1.36 ms.

## Pose blending and leg solving in Java, the `kinematics` global (`0.1.6.42` to `0.1.6.44`)

It takes the heavy per-tick and per-frame math of many-legged mob avatars out of avatar Lua.
It was made for the octopus mob.
Deciding which leg moves, when and where, stays in Lua.

- `kinematics:newPose(slots)` takes a list of part slots (`rot`, `pos`, `scale`) whose values are read from two Lua tables.
  - `pose:lerp(a, b, t)` blends them by t, and writes only the slots that moved more than their `eps`.
  - `pose:invalidate()` makes the next one write all.
- `kinematics:newLegs(settings)` is the octopus leg solver.
  - The leg state stays in the avatar's Lua tables, bound once with `legs:bind(tables)`.
  - Each tick: `legs:begin(...)`, then per leg `legs:anchored` (planted), `legs:travel` (stepping, after Lua wrote the target), `legs:air` or `legs:tentacle`.
  - Height cache read straight from the blocks: `ground`, `groundT`, `clearSpot`, `refresh`, `clear`.
  - Check mode: `snap`, `check`, `checkFree` and `checkStats` solve the same input in Java and compare with the Lua solver.
- Instructions are charged for the work done, about a quarter of what the Lua version cost.
  One leg solve is 370, one height lookup is 12, and one pose slot is 4.
- `kinematics.VERSION` is `3`.
- Measured (octopus test mobs on bumpy ground, shaders off):
  - 10 mobs: tick 0.549 to 0.175 ms per mob, render 40.1 to 27.5 µs per mob and frame, FPS 192 to 205.
  - 20 mobs: tick 0.471 to 0.186 ms, FPS 83 to 132.
- The results equal the Lua solver bit for bit.
  Offline tests live in the harness, `projects/mc_repositories/tests/leg_java/`.

Code: `lua/api/kinematics/` (`KinematicsAPI`, `PoseAPI`, `LegsAPI`, `LegsLua`, `LevelGround`), `lua/api/kinematics/solver/` (`PoseBuffer`, `LegSolver`, with no Minecraft or LuaJ dependency)

## Furniture on display entities (`0.1.6.45`)

This is for a mob (CEM) avatar on `item_display`, `block_display` or `text_display`.

- WORLD parts are auto-culled unless the script calls `setAutoCull` on that part (`setAutoCull(false)` turns it off).
  Furniture behind you costs almost nothing.
- Parts without `setLight` all take the entity's light.
  That is the light at the display's position, or its `brightness` NBT.
  So there is one light for the whole piece, and it follows torches and day and night.
- If the display's position is inside a solid block, that light is 0 and the furniture is dark.
  This is the same rule that vanilla displays follow.
  Put the entity in an air block or give it `brightness`.
- Other avatars (players, living mobs) are unchanged.
- Measured (40 test furniture pieces, shaders on): behind you 0.958 to 0.042 ms/frame, in view 0.920 to 0.878 ms/frame.
  The rest in view is vertex writing.

## Blockbench animations of avatars you cannot see (`0.1.6.46`)

An avatar that was not drawn in the last 2 frames only advances its animation time, and skips blending the channels.
Loops and code keyframes still run.

- When it is drawn again, the channels are blended right before that draw.
  So the first frame already has the right pose.
- While an avatar is not drawn, script reads of animated part values (such as `getAnimPos`) see no animation.

## Avatar texture names are reused (`0.1.6.47`)

A freed texture name goes back to a pool.
So reloading avatars no longer grows the game's render type tables.

- Texture names are `figura:avatar_tex/<number>`.
  They used to carry the owner and a random id.
