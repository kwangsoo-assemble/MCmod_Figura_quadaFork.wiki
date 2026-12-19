# First Person and HUD

## 18. New parent type `FirstPerson`: vanilla's first-person hand pass (0.1.6.6)

- Some parts are drawn in the same pass as vanilla's first-person hands:
  - a group whose name starts with `FirstPerson` (aliases `FIRST_PERSON`, `FIRSTPERSON`, upper case only)
  - a part switched with `part:setParentType("FirstPerson")` in Lua
- The coordinate space is camera space.
  - Units are pixels (1/16 block).
  - +X is right, +Y is up, and -Z is forward (Blockbench's north is the view direction).
  - The origin is the eye.
- Like vanilla hands, it gets hurt and walking bob (following the "View Bobbing" option) and the delayed look sway.
  It does not get vanilla's per-arm transforms (equip height, swing).
  Motion is up to the avatar's animations.
- It is drawn with the hand depth, so it does not sink into walls or the floor.
  Shader packs (Iris) pick it up as a hand, and light and shadow it like vanilla hands.
- It shows when vanilla hands show: your own first-person view, GUI visible, not spectating, not sleeping.
  The field of view is the hand pass's own, so the FOV setting and sprinting do not change it.
- There is no new Lua API.
  Hide the vanilla arms and held items with the existing `renderer:setRenderLeftArm`, `setRenderRightArm`, `vanilla_model.LEFT_ITEM` and `RIGHT_ITEM`.
  The Lua `render` event (context `FIRST_PERSON`) runs before drawing.
- Faces are sorted within one render type.
  - Translucent volumes that cut into each other, or into a translucent held item, lose some faces.
    This is the same as vanilla hands (1.21.8, or OIT off).
  - In the 26.4.1 build with Improved Transparency (OIT) on, the hand pass is drawn with OIT too and blends correctly (no shader pack).
  - Under Iris shader packs, translucency behind translucency loses more.
- Cores older than this release (official Figura included) do not know this parent name.
  They draw those parts as normal body parts, so on other players' screens the first-person parts stick to the body.
  Use it only once every client that sees the avatar has this release.

Code: `model/ParentType.java`, `model/rendering/PartFilterScheme.java`, `avatar/Avatar.java` (`firstPersonPartsRender`), `mixin/render/renderers/ItemInHandRendererMixin.java`

## 19. HUD part levels: `part:setHudLevel(level)` (0.1.6.9)

- Give a HUD parent part a vanilla GUI group name, for example `part:setHudLevel("CHAT")`.
  It is drawn right above that group and below the next one.
- `part:getHudLevel()` returns the value set on that part (`nil` when unset).
  `nil` follows the parent.
  With no ancestor set it is `BOTTOM`, where HUD parts always were (below every GUI element).
- Levels, bottom to top:
  `BOTTOM`, `CAMERA_OVERLAY`, `CROSSHAIR`, `HOTBAR`, `STATUS_BARS` (armor, hearts, food, air, mount health), `EXPERIENCE`, `ITEM_NAME`, `EFFECTS`, `BOSS_BAR`, `SLEEP`, `DEBUG`, `SCOREBOARD`, `ACTIONBAR`, `TITLE`, `CHAT` (closed chat), `PLAYER_LIST`, `SUBTITLES`, `SCREEN_BACKGROUND` (screen blur, inventory panel), `CHAT_FOCUSED` (chat messages in the open chat screen), `SCREEN` (screen contents), `SCREEN_CARRIED` (item carried by the mouse), `TOOLTIP` (tooltips of every screen, chat hover text included), `TOP` (above everything, toasts included).
  The `HudLevels` list in the docs has the same order.
  The 26.4.1 build uses a slightly different order (see [Builds](Builds)).
- Chat has two levels.
  While the chat screen is open, vanilla skips the HUD chat and draws the chat inside the chat screen.
  - Above the closed chat is `CHAT`.
  - Above the open chat (below the input box and command suggestions) is `CHAT_FOCUSED`.
  - In other screens `CHAT_FOCUSED` sits right above the background, and with no screen open, above the whole HUD.
  - Switch between them from Lua with `host:isChatOpen()`.
- However many GUI layers a group stacks (hearts, armor and air bubbles add more), and even with chat text, the part stays above it.
  The vanilla 1.21.6+ GUI places an element "one layer above the highest overlapping one" instead of using a z number.
  So the part goes in as one screen-sized picture right after that group is submitted.
- Each level is drawn into its own screen-sized texture (only the levels used that frame).
  The visible z range of the parts is -10000 to +10000 (GUI pixels).
- When vanilla skips a group (F1, spectator, no screen open), the parts are still drawn at the next point.
  They do not disappear.
- Lua render functions of parent parts (`preRender`, `midRender`, `postRender`) run once for every level used below them.
- Elements that other mods insert between vanilla HUD groups sit above or below the parts, depending on where those mods insert them.

Code: `model/HudLevel.java` (new), `model/FiguraModelPart.java` (`setHudLevel`, `getHudLevel`), `model/rendering/AvatarRenderer.java` (`prepareHudLevels`), `model/rendering/ImmediateAvatarRenderer.java` (level filter), `gui/FiguraHudLayers.java`, `gui/FiguraHudRenderer.java`, `gui/FiguraHudRenderState.java` (new), `mixin/gui/GuiHudLevelMixin.java`, `ScreenHudLevelMixin.java`, `ContainerScreenHudLevelMixin.java`, `ChatScreenHudLevelMixin.java` (new), `mixin/render/GameRendererMixin.java`

## 24. Screen position of a part in the first-person hand pass: `ModelPart:getFirstPersonScreenPos()` (0.1.6.13)

- `FirstPerson` parent parts are drawn in vanilla's first-person hand pass.
  They get that pass's hurt tilt, walking bob and view sway, so they sway like the vanilla hand.
  That pass is not in world space, so `partToWorldMatrix()` does not change there.
- This returns where the part's pivot was drawn in that pass, in GUI pixels from the screen center (+x right, +y down).
  These are the same units as `renderer:setCrosshairOffset`.
  It uses the same projection as the hand pass (`getFov(…, false)`).
- It returns `nil` when:
  - the part was not drawn in the last first-person hand pass (third person, hidden, another parent type)
  - that pass is over 0.1 s old
  - the point is behind the camera
- `post_render` (context `FIRST_PERSON`) runs where the hand pass ends.
  Read it there, and the same frame's GUI (the crosshair, say) can use it.
- Fixed in the 26.4.1 build in `0.1.6.36`.
  On 26.4.1 it returned `nil` even for drawn parts.
  The saved hand-pass matrix was turned 180 degrees around Y from camera space, so every point counted as behind the camera.
  With the fix, a crosshair put on the pivot follows the hurt tilt and walking bob.

Code: `model/FiguraModelPart.java` (`savedFirstPersonMat`, `getFirstPersonScreenPos`), `model/rendering/ImmediateAvatarRenderer.java` (records in the FIRST_PERSON pass), `avatar/Avatar.java` (`fpRenderStamp`, `fpProjection`)
