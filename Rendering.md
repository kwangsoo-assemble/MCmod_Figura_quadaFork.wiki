# Rendering

## 6. Per-part vanilla glow (outline)

- Model part Lua methods `setGlow(bool)` and `setGlowColor(r, g, b)`, with the getters `getGlow()` and `getGlowColor()`.
  `nil` follows the parent, and a value overrides it (values are not multiplied together).
- `setGlow(false)` also keeps that part out of the entity glow outline (Glowing effect, team glow) (0.1.6.12, see section 23 below).
- Vanilla armor and items attached to a glowing part glow with it.
- The held item is drawn at the avatar's item pivot.
  - This works on third-person body parts, first-person world-parent parts, `FirstPerson` parts ([section 18](First-Person-and-HUD)) and HUD parts (0.1.6.8).
  - When drawn at a first-person pivot, the vanilla first-person held item is not drawn.
  - A HUD pivot draws the item like an inventory slot, and leaves the vanilla first-person held item as is.
  - First-person armor is not supported yet.

![Per-part glow example](https://raw.githubusercontent.com/kwangsoo-assemble/MCmod_Figura_quadaFork/main/docs/images/part_glow.webp)

*Each part can have its own glow color (red, blue), and vanilla items held by a part glow in that part's color.*

Code: `model/FiguraModelPart.java`, `model/PartCustomization.java`, `model/rendering/`, `utils/RenderUtils.java`, `avatar/Avatar.java`, `mixin/render/` (level renderer, layer and held-item mixins), `fabric/…/mixin/fabric/` (armor and level renderer mixins)

## 7. First-person rendering fixes

- Fixed `partToWorldMatrix()` freezing in first person for skull parts inside item displays, item frames and dropped items.
- In first person, hidden parts skip matrix calculation.
  This is the same behavior as third person.

Code: `avatar/Avatar.java`, `fabric/…/mixin/fabric/LevelRendererMixinFabric.java`, `model/rendering/ImmediateAvatarRenderer.java`, `model/rendering/texture/RenderTypes.java`

## 13. Text task and name tag outlines

- Fixed `setOutline(true)` outlines on text tasks (`TextTask`) and name tags not showing.
  - In 1.21.8, `Font` uses the alpha of the color it is given as is (older versions turned alpha 0 into opaque).
  - The outline color was passed on as the RGB from `setOutlineColor` (alpha 0), so the shader discarded it.
- Also fixed `setOpacity` being ignored on text tasks with an outline.
  The body color was fixed to opaque white.
- On translucent text the outline fades faster than the text: outline alpha = text alpha ^ 8.
  - The outline is drawn as 8 copies of the text, shifted by one step, under the text.
  - As is, the inside of translucent glyphs would turn muddy with the outline color.
  - So the outline only shows when the text is nearly opaque.
    With the vanilla shader, there is no outline at an opacity of 0.75 or less.
- See-through (`setSeeThrough(true)`) text draws its body only once, so it does not get denser from being drawn twice.

Code: `model/rendertasks/TextTask.java`, `mixin/render/renderers/EntityRendererMixin.java`

## 23. Leaving parts out of entity glow: `setGlow(false)` (0.1.6.12)

- For an entity with the Glowing effect or team glow, vanilla wraps the buffer that draws the entity in an outline buffer.
  The fork draws world-parent (`WORLD`) parts with the same buffer while drawing that entity.
  So objects placed in the world got the outline too.
- Now a part with `setGlow(false)` (including a `false` inherited from a parent) is drawn into the inner buffer, before the wrapping.
  So it gets no outline.
- `true` and `nil` are unchanged.
  World parts still follow entity glow by default, and `setGlow(true)` can turn it on per part.
- Each part is judged by the one value it inherits.
  A part given `setGlow(true)` under a `false` parent glows again, along with the parts below it.
- The target buffer and render type batching are the same (the inner buffer is vanilla's real buffer).
- On older versions `false` only means "do not add" (no errors).
- On 26.4.1 this is rebuilt on the 26.x glow and behaves the same (see [Builds](Builds)).

Code: `mixin/render/OutlineBufferSourceAccessor.java` (new), `model/rendering/ImmediateAvatarRenderer.java` (the "no outline" slots of `VertexBuffer`)

## 26. End portal with shaders on, hidden hand item pivots (0.1.6.17)

### End portal with shaders on

With an Iris shader pack on, parts with the `END_PORTAL` or `END_GATEWAY` render type came out as a black silhouette.
Iris does not know Figura's render types, and draws them with a default pipeline.

- They are now drawn with a copy of the vanilla end portal pipeline (`figura_iris_portal`).
- The block entity ID is set to the end portal block's ID only while that part's vertices are written.
  So the shader pack draws them in the same branch as a real end portal block (`blockID == 252` in BSL-style `gbuffers_block`).
- Shaders off and no Iris look as before.
- `IrisApi.assignPipeline(…, BLOCK)` falls back to `MOVING_BLOCK` because the vertex format differs.
  `IrisPipelines.copyPipeline(END_PORTAL, …)` gives both the main and the shadow pass (as of Iris 1.9.6).
- If a shader pack makes the star pattern jump on tilted faces, draw it from the UV in the pack (the harness shader pack fork's `DrawEndPortalSurface`).
  This mod only supplies the block ID.
- On 26.4.1 these render types still come out black under Iris shader packs (see "Known issues" in [Builds](Builds)).

### Hidden hand item pivots

`renderer:setHiddenItemPivotsHideVanilla(bool)` defaults to `false`, which is original Figura.

Vanilla moves a spear on its own, apart from the arm, when it stabs or aims.
On 26.4.1 the hand item pivots get that same motion (0.1.6.54).
`renderer:setVanillaItemMotion(false)` turns it off for avatars whose own attack animation moves the item pivot.

- When on, a hidden hand item pivot (itself or a parent `setVisible(false)`) also counts as "drawn by a pivot".
  So the vanilla held item is not drawn.
- When off it is as before.
  If no pivot draws, the vanilla held item shows.
- Use it so an item does not float in the hand of a staff member whose avatar is hidden.

Code: `compat/IrisCompat.java`, `compat/IrisPortal.java` (class boundary for when Iris is absent), `model/rendering/texture/RenderTypes.java`, `model/rendering/ImmediateAvatarRenderer.java`, `model/rendering/AvatarRenderer.java`, `avatar/Avatar.java` (`pivotPartRender`), `lua/api/RendererAPI.java`
