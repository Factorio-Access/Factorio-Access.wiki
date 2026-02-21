# Under Construction

This page is being updated for Factorio Access v2.0 and may be incomplete.

---

# Scanner Tool

## Overview

The Scanner Tool is your long-range detection system for finding entities across the map. It creates a list of nearby entities sorted by distance, allowing you to locate specific buildings, resources, or enemies without having to walk everywhere. The scanner can filter by entity type and integrates seamlessly with the cursor system and teleportation.

## How Scanning Works

The scanner detects entities within a large radius around your character and compiles them into a list. Each entry represents an entity that existed at that position at the time of scanning. **Important:** Moving or destroyed entities will be listed incorrectly until you rescan.

**Scanner radius:** Detects entities within a wide area (specific range depends on settings)

**Charting integration:** The scanner can chart locations within 100 tiles without actively running a scan. Multiple players on the same team exchange charting information automatically.

## Opening and Using the Scanner

See [basics.md](../FactorioAccess/docs/features/basics.md) for scanner controls.

The scanner interface presents a list of entities with the following information for each entry:
- Entity name and type
- Distance from your character
- Direction (compass bearing)
- Coordinates

## Navigating the Scanner List

Use directional keys to move through the scanner list. Each entry can be interacted with in several ways:

**Select entry:** Moves cursor to that entity's location
**View details:** Get additional information about the selected entity
**Teleport:** Combine with teleport command to jump directly to the entity

The scanner list persists until you rescan, allowing you to return to it multiple times.

## Scanner Filters

The scanner can be filtered to show only specific categories of entities. This is essential when you're looking for particular things in a busy area.

**Change filter category:** See [basics.md](../FactorioAccess/docs/features/basics.md) for filter controls.

**Common Filter Categories:**
- **All entities:** Shows everything
- **Buildings:** Only player-built structures
- **Resources:** Ore patches, trees, rocks
- **Enemies:** Biters, spitters, spawners, worms
- **Vehicles:** Cars, tanks, trains
- **Power poles:** Electrical infrastructure
- **And more:** Various other categories

Filtering is especially useful when searching for:
- A specific machine in your factory
- Nearest ore patches
- Enemy bases in range
- Your parked vehicles

## Scanner and Charted Areas

The scanner's effectiveness depends on whether areas are charted (explored):

**Charted areas:** Full entity detection and listing
**Uncharted areas:** No entity information until you explore them

**Charting methods:**
- Walking through an area
- Scanner auto-charts within 100 tiles
- Radars continuously reveal and chart their surroundings
- Team members share charting data

When using area scanning with large cursors, you can distinguish between charted and uncharted regions. Charted areas report entities or "nothing," while uncharted areas give no response.

## Common Scanner Workflows

### Finding Resources
1. Open scanner
2. Filter to "Resources"
3. Navigate list to find desired ore type
4. Select entry to move cursor there
5. Check distance with `SHIFT + K`
6. Teleport if desired, or note coordinates

### Locating a Lost Machine
1. Open scanner
2. Filter to "Buildings" or specific type
3. Navigate list to find the machine
4. Cursor automatically moves to it
5. Check status with `RIGHT BRACKET`

### Scouting Enemy Bases
1. Open scanner
2. Filter to "Enemies"
3. Review distances to nearest threats
4. Plan approach based on counts and locations

### Finding Your Vehicle
1. Open scanner
2. Filter to "Vehicles"
3. Select your vehicle from list
4. Teleport or navigate to it

## Integration with Other Systems

**Cursor System:** Scanner selections move the cursor, enabling all cursor interactions without walking to the location.

**Teleportation:** After selecting a scanner entry, you can teleport directly there.

**Travel Points:** Combine scanner with travel points to create permanent bookmarks for frequently visited scanner locations.

**Kruise Kontrol:** Select a scanner entry, then activate Kruise Kontrol to have your character automatically walk/work there.

## Scanner Limitations

**Snapshot in time:** The scanner list doesn't update automatically. Moving entities (biters, vehicles) may have changed position since the scan.

**Chart dependency:** Can only detect entities in charted areas.

**Range limits:** Very distant entities may not appear depending on scanner range settings.

**Performance consideration:** In very large factories, scanning may take a moment to compile the list.

## Tips and Techniques

**Regular rescanning:** Rescan frequently when tracking dynamic situations (combat, construction).

**Combine with filters:** Use filters proactively to reduce list size in busy areas.

**Mark important locations:** After finding something important with scanner, consider creating a travel point.

**Factory organization:** Use scanner to audit your factory layout - filter to specific machine types to see their distribution.

**Resource planning:** Periodically scan for resources to plan mining expansion before current patches deplete.

## Related Pages

- [[Mod Cursor Features]] - Cursor interactions with scanned entities
- [[Travel Points]] - Creating permanent bookmarks
- [[Radars-and-Charting]] - Extending scanner range
- [[Kruise Kontrol]] - Automated navigation to scanned locations

---

*For v2.0 specific scanner controls, see [basics.md](../FactorioAccess/docs/features/basics.md) in the main repository.*
