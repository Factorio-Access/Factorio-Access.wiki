# Under Construction

This page is being updated for Factorio Access v2.0 and may be incomplete.

---

# Travel Points

## Overview

Travel Points (also called Fast Travel Points) are named locations you can create anywhere on the map and instantly teleport to. They serve as permanent bookmarks for frequently visited areas, eliminating the need to navigate complex factory layouts repeatedly. This is an accessibility feature unique to Factorio Access.

## Why Travel Points Matter

In visual Factorio, players can quickly scan the screen and click to navigate anywhere. For blind players, navigating through a factory with dozens or hundreds of buildings is time-consuming and cognitively demanding. Travel points solve this by providing instant access to important locations.

**Common use cases:**
- Your mall (central crafting area)
- Power generation stations
- Oil processing areas
- Train stations
- Mining outposts
- Storage warehouses
- Science production lines
- Perimeter defense points

## Opening the Travel Points Menu

See [basics.md](../FactorioAccess/docs/features/basics.md) for travel point menu controls.

The travel points menu allows you to:
- View all your created travel points
- Teleport to a selected point
- Create new travel points
- Rename existing points
- Delete points you no longer need

## Creating a Travel Point

To create a travel point:

1. **Position the cursor** at the desired location
   - You can use Cursor Mode to position precisely
   - You can select a scanner entry
   - You can simply face the location you want to mark

2. **Open travel points menu**

3. **Select "Create new point" option**

4. **Enter a descriptive name** when prompted

5. **Confirm** to save the point

**Naming strategy:** Use clear, consistent names that indicate the purpose or contents of the location:
- "Mall - Green Circuits"
- "Power - Coal Steam"
- "Mining - Iron East"
- "Science - Blue/Purple"
- "Train Station - Oil"

## Using Travel Points

Once created, travel points appear in your travel points list sorted alphabetically or by creation order (depends on settings).

**To teleport to a point:**
1. Open travel points menu
2. Navigate to desired point
3. Select teleport option

**Teleportation restrictions:**
- Cannot teleport while in a vehicle (exit first)
- Cannot teleport with a menu open (close menus first)
- If exact target is blocked, teleports to nearest valid tile

## Managing Travel Points

### Renaming Points

As your factory evolves, you may want to update point names to reflect their current purpose:
1. Open travel points menu
2. Navigate to the point
3. Select rename option
4. Enter new name

### Deleting Points

Remove obsolete travel points to keep your list clean:
1. Open travel points menu
2. Navigate to the point
3. Select delete option
4. Confirm deletion

**When to delete:**
- Depleted mining outposts
- Decommissioned factory sections
- Temporary construction sites

## Travel Point Strategies

### Factory Organization

Create a hierarchical naming scheme for large factories:

```
Power-Coal-Main
Power-Solar-North
Power-Solar-South
Production-GreenCircuits-A
Production-GreenCircuits-B
Production-RedCircuits
Storage-Central
Storage-Overflow
Mall-Belts
Mall-Inserters
Mall-Assemblers
Train-Iron-Station1
Train-Copper-Station2
```

### Efficient Workflows

**Research and planning:** Before expanding, create a travel point at the proposed site. Visit multiple times during planning without re-navigating.

**Multi-stage projects:** Create temporary points for construction projects. Delete them when complete.

**Defense and maintenance:** Place points at defensive perimeters for quick response to attacks.

### Combining with Other Features

**Travel points + Scanner:** Scan for a resource, select it, create a travel point at that location for future visits.

**Travel points + Kruise Kontrol:** Teleport near a construction site, then use Kruise Kontrol for automated building.

**Travel points + Cursor bookmarks:** Use travel points for distant locations, use cursor bookmarks (if available) for local markers within an area.

## Travel Points vs Other Navigation

**Travel Points:**
- ✓ Permanent, named locations
- ✓ Organized list interface
- ✓ Work across entire map
- ✓ Ideal for frequently visited areas
- ✗ Require setup

**Scanner + Teleport:**
- ✓ Find anything without setup
- ✓ Good for one-time navigation
- ✗ No persistence
- ✗ Requires rescanning

**Walking/Kruise Kontrol:**
- ✓ No setup needed
- ✓ Can interact along the way
- ✗ Time-consuming for distant locations
- ✗ Risk of getting lost in complex areas

## Tips and Best Practices

**Start early:** Begin creating travel points as soon as you establish permanent areas. Don't wait until your factory is huge.

**Update names:** Periodically review and rename points to match current factory state.

**Consistent naming:** Develop a naming convention and stick to it. This makes alphabetical sorting useful.

**Defensive points:** Create points at 4 or 8 compass directions around your factory for quick response to breaches.

**Train integration:** Place travel points at train stations for quick access to remote outposts.

**Before demolition:** Delete travel points for areas you're about to rebuild or remove.

**Backup via notes:** Consider keeping a text file list of important travel points and their purposes as documentation.

## Accessibility Context

Travel points represent the mod's philosophy of providing equivalent functionality through different means. Visual players navigate by clicking the map; blind players navigate through the travel points system. Both achieve the same goal—rapid access to factory locations—through different interfaces.

This feature, combined with the scanner and cursor systems, forms the core navigation triad that makes large-scale factory building accessible.

## Related Pages

- [[Mod Cursor Features]] - Positioning cursor to create travel points
- [[Scanner Tool]] - Finding locations to bookmark
- [[Kruise Kontrol]] - Automated navigation after teleporting

---

*For v2.0 specific travel point controls, see [basics.md](../FactorioAccess/docs/features/basics.md) in the main repository.*
