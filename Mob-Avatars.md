# Mob Avatars

## 12. Mob (CEM) avatars: leak fix, `/figura cem build` and `status`, full vanilla hiding, name tag hiding

Figura puts `assets/figura/cem/<ns>/<type>.nbt` from a resource pack on every mob of that type as an avatar (CEM).
The furniture changes for display entities on 26.4.1 are in [Performance on 26.4.1](Main-Build-Performance).

### Leak fix

Avatars of mobs that died or went away were never released, and they kept running tick and render events.
The 1.21.8 client returns `null` for a removed entity, but the cleanup only checked `isRemoved()`.
`null` now counts as gone too, and `clean()` is called.
A mob that leaves tracking range is dropped as well, and recreated when it comes back.

### `/figura cem build <folder>`

It compiles local avatar folders into CEM avatars.
It is meant for making several avatars, one per mob type, in one go.

- `<folder>` is relative to the local avatar folder, like `/figura load`.
  If it has a `cem.json`, that folder is built.
  Otherwise every direct subfolder that has one is built.
- `cem.json` is `{"entity": "minecraft:husk"}`, with one mob type or a list.
  If two folders name the same type with the same name condition, nothing is built.
- Name condition (0.1.6.15): with `"name": "kraken"` in `cem.json`, the avatar is applied only to mobs with that custom name.
  - Mobs of the same type with no name or another name render as vanilla, without the avatar.
    This keeps it apart when someone else uses the same type (interaction, display, …) for something else.
  - The name is stored as `cemName` at the top of the compiled NBT.
    It is compared character for character with the custom name (`getCustomName`).
    The type name and translated name are not used.
  - A name added later takes effect on the next render.
  - Once applied, the avatar stays even if the name is removed or changed.
    It is dropped when the mob is removed or leaves tracking range.
- One avatar per name (0.1.6.16): the same mob type can have several avatars, one per name condition.
  For example, two item displays named `kraken` and `octo_corpse`.
  - A mob gets the avatar whose name condition equals its custom name.
    Otherwise it gets the type's avatar without a name condition (one per type).
  - An avatar with a name condition is written as `<type>.<name part>.nbt`.
    The name is used as is if it only uses resource path characters (`a-z 0-9 _ -`).
    Otherwise it is replaced and a hash is appended.
  - For the same type and name, `<type>.<name part>.nbt` wins over `<type>.nbt`.
    An old file built with 0.1.6.15 can stay for old jars.
  - Old jars (0.1.6.15 and earlier) cannot match `<type>.<name part>.nbt` to any type, and do not apply that avatar.
- Output goes to `figura/cem_out/<ns>/<type>.nbt` (`<type>.<name part>.nbt` with a name condition).
  Copy it as-is under a resource pack's `assets/figura/cem/`.
  It never writes to a resource pack itself.
- The written file is read back and applied right away.
  Mob avatars of that type are recreated on the next render.
  A resource reload (F3+T) goes back to the resource pack version.

### `/figura cem status`

It shows how many mob avatars are running right now, per type.
Mob avatars load when first rendered and do not show up in F3.
So this is how to see how many mobs actually have one.

### Full vanilla hiding

When a mob avatar calls `vanilla_model.ALL:setVisible(false)`, the vanilla body and every layer are not drawn.
Layers means armor, held items, outer clothing, head blocks and profession outfits.

- Upstream only hid the parts of humanoid models.
  So non-humanoid mobs such as villagers kept their whole body.
  The drowned, stray and bogged outer clothing (layers with their own models) stayed visible too.
- Shadow, name tag and avatar parts (including the red tint when hurt) are unchanged.
- Player avatars are not affected.

### Mob name tag hiding

`nameplate.ENTITY:setVisible(false)` now works for mob avatars.
Upstream only checked it for players.
It is useful when a mob's custom name selects its variant and that name should not show.

Code: `avatar/AvatarManager.java` (CEM cleanup, per-type `clearCEMAvatars`), `commands/CemCommand.java` (new), `avatar/local/LocalAvatarLoader.java` (the compile inside `loadAvatar` moved out to `compileAvatarFolder`, and the background queue `async` made public, with the same behavior), `mixin/render/renderers/LivingEntityRendererMixin.java` (vanilla body and layers), `mixin/render/renderers/EntityRendererMixin.java` (name tag)
