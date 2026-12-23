# Host APIs on 26.4.1

Everything on this page is only in the 26.4.1 build (`main`), not in the 1.21.8 build.

## Avatar content fingerprint (`0.1.6.23`, `0.1.6.24`)

- `avatar:getContentHash()` returns a SHA-256 hash (64 lower-case hex characters).
- `avatar:getContentSize()` returns the size in bytes.
- The same avatar gives the same values whoever uploaded it and whichever folder it was loaded from.
  Use them to check whether everyone is wearing the same avatar.
- They are measured over the bytes written out without compression.
  The metadata's name, version, authors, id and uploader UUID are left out, and the keys are sorted by name.
  The rules are in the header comment of `utils/AvatarFingerprint.java`.
- `avatar:getSize()` is still the compressed size.
  It changes with the uploader, the version and the folder name.

## Body control and skins (`0.1.6.27`)

These are the SillyPlugin features we use, moved into the core.
No SillyPlugin is needed.
The names are SillyPlugin's, on `host:` and `client:` instead of `silly:`.
There is no cheat setting and no server opt-out check.

- Host only (it does nothing when someone else's avatar calls it):
  `host:setVelocity(vec)`, `setPos(vec, [packet only])`, `setRot(vec2)`, `setGravity`, `setFriction(bool | number)`, `setFly`, `setCanFly`, `setNoclip`, `setEntityCollisions`, `setSwimAllowed`, `setBindPressed("key.jump", bool)`, `setHandBobScale(scale, [ticks])`, `setHandSwayScale`.
  - `nil` restores vanilla for the body states.
  - When the avatar is removed or its script stops, everything is vanilla again.
- Display on the avatar's own entity, on every client that sees it:
  - `host:setBoundingBoxScale(n | w, h)` (0.05 to 16).
    The eye height and the server hitbox stay vanilla.
    Mob (CEM) avatars use `user:setBoundingBoxScale`.
  - `host:setSprintParticles(bool)` and `host:setBodyRot(n)`.
- Reading: `host:getDeltaMovement()`, `getHandBobScale()`, `getHandSwayScale()`.
- `client:getSkin(name | UUID | player)` returns the skin texture id.
  Give it to `setPrimaryTexture("RESOURCE", id)`.
  `client:getSkinModel(…)` returns `"SLIM"` or `"WIDE"`.
  - Players who are not in the tab list return `nil` while they are fetched, and the value on a later call.
  - It is `nil` if not found.
- Unlike SillyPlugin:
  - there is no `silly` global and no `setVel` alias
  - there is no skin callback (it registered an avatar texture)
  - the block slipperiness override only applies on the client thread

## HUD post effect layer (`0.1.6.28`)

`renderer:setHudPostEffect(id | nil)` runs a post effect (`post_effect/<id>.json`) above the HUD and below screens.
The namespace defaults to `minecraft`.
Screens means the inventory panel, the open chat and the menu blur.
Only the camera owner's avatar runs it, like `setPostEffect`.

- It sits in one place, where vanilla runs the menu blur.
  When the menu blur is on in the same frame, this effect runs first and the blur comes after it.
- Toasts, F3, subtitles and HUD part levels from `SCREEN_BACKGROUND` up are drawn above it.
- The effect may only use the `minecraft:main` target.
- `renderer:setHudPostUniform(name, value)` changes a uniform every frame until it is changed again.
  - `name` is the `name` of an entry in the effect's `uniforms`, and every pass with that name changes.
  - The value is a number, `vec2`, `vec3`, `vec4` or `matrix4x4`.
  - `nil` goes back to the value in the file.
  - Values are cleared when a different effect is set.
- Test effect in the jar: `figura:hud_test_wave` (wave distortion, uniform `Progress` 0 to 1).
  The vanilla `minecraft:blur` works too (uniform `Radius`).
- With OneConfig and VanillaHUD, the HUD elements they draw again (hearts, hotbar and so on) are below the effect too (`0.1.6.29`).

## Blur behind screens (`0.1.6.51`)

`renderer:setScreenBlur(false)` turns off the vanilla blur behind screens (the pause menu, dialogs, options).

- `true` or `nil` goes back to the vanilla option.
- `renderer:shouldBlurScreen()` reads the value.
- The dark background stays.
- Only your own avatar changes your screen, and the blur comes back when the avatar is removed.

## Input blocking, forced sneaking and a camera type lock (`0.1.6.30`)

Keys are not blocked.
The input of the tick is overridden instead.
The input sent to the server changes too, so other players see the same thing.
These are host only, and `nil` restores vanilla.
They are not applied in spectator mode or while viewing through another entity.
When the avatar is removed or its script stops, everything is released.

- Blocking:
  - `host:setMovementAllowed(bool)`
  - `setSprintAllowed` (double-tap forward included)
  - `setSneakAllowed` (the sneak key still fires key events)
  - `setJumpAllowed` (auto-jump included)
  - `setGlideAllowed` (opening the elytra)
  - `setHotbarAllowed` (number keys and the scroll wheel, slots set by the server still apply)
  - `setOffhandSwapAllowed` (the swap-offhand key)
- Forcing: `host:setForcedSneak(bool)`.
  The server sees the sneak too.
  It is not applied while riding, because sneaking dismounts.
- Camera:
  - `host:setForcedCameraType("FIRST_PERSON" | "THIRD_PERSON_BACK" | "THIRD_PERSON_FRONT" | nil)` locks it, and the perspective key does nothing.
    `nil` unlocks it and restores the camera type from before the lock.
  - `host:setCameraType(…)` changes it once without locking (a lock wins while it is on).
  - `host:getCameraType()`.
- Fix: in the Figura keybind screen, an unbound key no longer shows a conflict with every other unbound vanilla, mod or avatar key.
  On 26.4.1 the unbound key number is 0, not -1.

## Avatar keybinds in the vanilla Controls screen (`0.1.6.31`)

If the fourth argument of `keybinds:newKeybind(name, key, gui, vanillaCategory)` is a string, the keybind also shows in Options > Controls > Key Binds under that category, with its Lua name.

- Your own avatar only.
- There is one key.
  Changing it in either screen changes the Figura keybind, saved on the avatar side.
- It is not written to `options.txt`, and it is removed when the avatar is unloaded.
- `keybind:getVanillaCategory()`.
- The vanilla name comes from the category and keybind name (`figura.<hash>.<hash>`).
  So Key Filter hide and lock and KeyBindProfiles profiles carry over when the avatar is loaded again.
- Key Filter "disable" does not affect Figura keybinds.

## Camera effect scales, turning off body effects (`0.1.6.32`)

- Scales are host only, and take `(scale, [ticks])`.
  `nil` is 1, and with ticks it eases over that time.
  - `host:setCameraBobScale` (camera bobbing while walking)
  - `setHurtShakeScale` (tilt when hurt)
  - `setFovEffectScale` (sprint, speed and underwater FOV effects)
  - Getters: `getCameraBobScale()`, `getHurtShakeScale()`, `getFovEffectScale()`.
- Own body, shown on every client (`nil` is on):
  - `host:setWaterEffects(bool)` (water splash, drowning bubbles and their sounds)
  - `host:setStepSounds(bool)` (step, landing and swim sounds)
  - The footstep engine mod (block_custom_rules) follows `setStepSounds` from 3.2.2.
    With older versions, steps out of water still come from that mod.

## Reading attributes, overrides, name tag distance (`0.1.6.33`)

- Read: `entity:getAttribute(id)` returns the value the server sent (no override).
  `minecraft:` may be omitted.
  It is `nil` if not a living entity, and an unknown id is an error.
- Override (host only, your own entity on your own client): `host:setAttributeOverride(id, value | nil)` and `host:getAttributeOverride(id)`.
  - The server value stays, so the server may correct movement that disagrees.
    It is for prediction and effects.
  - Only attributes read through `LivingEntity.getAttributeValue` are affected (`gravity`, `friction_modifier`, `air_drag_modifier`, `bounciness`, …).
    Ones read directly, such as `scale`, are not.
  - A `camera_distance` override also wins while riding.
    Vanilla uses the larger of your distance and the vehicle's.
- Own body, shown on every client: `host:setNameTagDistance(distance, belowNameDistance)`.
  - It sets how far the name tag and the line below it (scoreboard) can be seen.
  - 0 hides them.
  - A `nil` slot uses the vanilla attribute.
  - No arguments resets both.

## Turning off pushing, forced prone (`0.1.6.34`)

- Own body, shown on every client (`nil` is vanilla): `host:setPushable(bool)`.
  When false, the entity neither pushes nor gets pushed (players, mobs, mannequins).
- Host only: `host:setForcedProne(bool)` puts your own body in the swimming pose.
  - On land you crawl and fit through 1-block gaps.
  - In water you swim without sprinting.
  - It is ignored while riding, sleeping or spectating.
  - Other players see the pose the server sets.
    So set the player's pose on the server too (for example CommandHelper `set_entity_pose(uuid, 'SWIMMING', true)`).

## Reading the vanilla pose, driving vehicles (`0.1.6.35`)

- Read: `entity:getVanillaPose()` returns the vanilla third-person part rotations of a player or mannequin.
  - The keys are `head`, `body`, `leftArm`, `rightArm`, `leftLeg` and `rightLeg`, in degrees, with the same signs as `vanilla_model` `getOriginRot`.
  - It is cached for the tick, and `nil` for other entities.
  - Calling it inside a render event does not disturb the body being drawn (the model pose is put back afterwards).
- Host only: `host:setVehicleVelocity(v)`, `host:setVehiclePos(v)`, `host:setVehicleRot(v)`.
  - They work only on the vehicle you control (boats, horses, pigs, …), and return `false` otherwise.
  - Boats and horses recompute their velocity every tick, so call it every tick.
  - The server moves the vehicle back if it moves more than 10 blocks in one tick.
  - Vehicles that follow the rider's look, such as horses, overwrite the rotation on the next tick.
