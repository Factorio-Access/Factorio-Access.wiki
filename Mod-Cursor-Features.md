# Under Construction

This page is being updated for Factorio Access v2.0 and may be incomplete.

---

# Mod Cursor Features

The mod uses its own keyboard-based cursor, which can move to any tile including off-screen tiles. It substitutes every mouse-based action including entity selection in the world and creating building previews. It gets visualized with a small square that is drawn at ground level.

The cursor represents the player's attention on the physical map. Accordingly, when you select an object from a menu list, the cursor moves over to it on the map. Similarly, an item held in hand is held at the cursor, just like with the graphical mouse pointer.

## Basic Cursor Behavior

Normally, the cursor automatically stays in front of your character, moving with you as you walk and turn, and identifying entities and terrain that you encounter. When the cursor identifies an entity, it announces the entity's name and basic information. This is considered "selecting" the entity, which enables further interactions.

You can query the cursor's current coordinates by pressing `K`. The world uses a coordinate system where (0, 0) is the tile where you started the game upon landing on the planet.

## Cursor Mode

Cursor Mode allows you to move the cursor independently without moving your character. This is essential for:

- Exploring how buildings are positioned without walking between them
- Precisely placing machines
- Interacting with entities you cannot directly reach due to obstacles
- Area scanning with enlarged cursors

**Toggle Cursor Mode:** Press `I`

**Movement in Cursor Mode:**

- Use `W A S D` or `ARROW KEYS` to move the cursor
- Cursor moves in single-tile steps across the grid (or n-tile steps for larger cursors of size n)
- Character remains stationary

**Exit Cursor Mode:** Press `I` again or start moving your character

## Area Scanning with Large Cursors

In Cursor Mode, you can resize the cursor to scan larger areas at once. This is incredibly useful for surveying factory sections, counting resources, or analyzing layouts.

**Increase cursor size:** `SHIFT + I`
**Decrease cursor size:** `CONTROL + I`
**Default size:** 1x1 tile

When the cursor is larger than 1x1, it performs an **area scan** that:
- Counts all entities within the cursor area (based on their anchor points)
- Lists entities sorted by count
- Reports paved tiles and water tiles in the area
- Can distinguish between charted and uncharted areas

**Charted vs Uncharted:** When scanning distant areas, charted areas report entities or "nothing," while uncharted areas give no information. This helps you know where you've explored.

## Cursor and Entity Interaction

When an entity is selected by the cursor, you have many interaction options:

**Information:**
- `RIGHT BRACKET` - Check entity status
- `Y` - Read written description
- `K` - Read coordinates
- `K` (in Cursor Mode) - Read exact part under cursor (e.g., "southwest corner")
- `SHIFT + K` - Check distance from character

**Direct Actions:**
- `LEFT BRACKET` - Open entity menu
- `TAB` / `SHIFT + TAB` - Switch between entity sectors
- `R` - Rotate entity (preview or placed)
- `X` (hold) - Mine or pick up entity
- `CONTROL + LEFT BRACKET` - Collect all relevant items from entity
- `C` - Shoot at entity (not recommended)

**Building Adjustments:**
- `CONTROL + SHIFT + W/A/S/D` - Nudge entity one tile in that direction

## Items in Hand and Cursor Preview

When you have a deployable item in hand, the cursor shows a **preview** of where the entity would be placed. The cursor announces preview information including:
- Entity name and size
- Whether placement is valid
- Rotation direction

**Preview Corner Behavior:**
- In Cursor Mode: Always held from northwest corner
- While walking:
  - Facing south/east: Northwest corner
  - Facing west: Northeast corner (extends west)
  - Facing north: Southwest corner (extends north)

**Rotation:** Press `R` to rotate the preview by 90 degrees

## Build Lock Mode

Build Lock Mode automatically places entities as you move, perfect for building repetitive structures like belts, pipes, or rails.

**Toggle Build Lock:** `CONTROL + B` (with deployable item in hand)

**Special Behaviors:**
- **Rails:** Constantly tries to append rails around you
- **Belts (walking mode):** Automatically changes direction to follow you (you must add corners manually)
- **Small/Big Electric Poles:** Places at maximum connection distance
- **Medium Poles/Substations:** Places with continuous coverage

**Auto-disable:** Switching to/from Cursor Mode or emptying your hand disables Build Lock

## Cursor Shortcuts

### Quickbar (Shortcut 1)

Quickly access frequently used items without opening inventory.

**Set quickbar slot:** `CONTROL + [1-9]` while item selected in inventory
**Use quickbar slot:** Press the number key to put item in hand
**Put away:** Press same number again

**Common Quickbar Setup:**
1. Coal
2. Electric mining drill
3. Stone furnace
4. Assembling machine
5. Inserter
6. Long handed inserter
7. Small electric pole
8. Transport belt
9. Underground belt
0. Splitter

### Fast Item Pickups (Shortcut 2)

With empty hand and cursor over an entity:

- `CONTROL + LEFT BRACKET` - Pick up all output items that fit in inventory
- `CONTROL + RIGHT BRACKET` - Pick up half of output items

Works with output slots of furnaces, all slots of chests, etc.

### Fast Item Loading (Shortcut 3)

With item in hand and cursor over an entity with available slot:

- `Z` - Insert single item
- `SHIFT + LEFT BRACKET` - Insert full stack
- `SHIFT + RIGHT BRACKET` - Insert half stack
- `CONTROL + LEFT BRACKET` - Insert all that can fit

### Smart Pipette/Picker Tool (Shortcut 4)

- `Q` - If cursor is over a machine and you have more in inventory, grabs the stack
- Special shortcuts exist, e.g., selecting ore and pressing `Q` gets a mining drill

### Copy/Paste Entity Settings (Shortcut 5)

With empty hand and cursor over entity:

- `SHIFT + RIGHT BRACKET` - Copy entity settings
- `SHIFT + LEFT BRACKET` - Paste settings onto another entity

**Common Uses:**
- Copying recipes between assembling machines
- Copying filter settings between filter inserters
- Sound cues play when copying and pasting

## Cursor and Teleportation

You can instantly teleport to the cursor's position:

**Teleport to cursor:** `SHIFT + T`

**Restrictions:**
- Cannot teleport while in a vehicle
- Cannot teleport when a menu is open
- If target is invalid, teleports to nearest valid location

This is especially useful for teleporting to scanner list entries or distant locations.

## Related Features

- **Scanner Tool:** Works with cursor to identify distant entities
- **Travel Points:** Create named locations to teleport to
- **Kruise Kontrol:** Activated by selecting target with cursor

## Related Pages

- [[Scanner Tool]] - Finding entities with the scanner
- [[Travel Points]] - Fast travel system
- [[Kruise Kontrol]] - Automated character actions

---

*For v2.0 specific keybind references, see the [basics.md](../FactorioAccess/docs/features/basics.md) documentation in the main repository.*
