# Under Construction

This page is being updated for Factorio Access v2.0 and may be incomplete.

---

# Kruise Kontrol

## About Kruise Kontrol

Kruise Kontrol (note the spelling with two "K"s) is a mod originally created by Factorio developer Klonan. It allows you to instruct your character to perform actions automatically—walking to locations, mining resources, building from blueprints, deconstructing areas, and even engaging in combat. A customized version has been integrated into Factorio Access as a dependency, with bug fixes and interface improvements for accessibility.

## How Kruise Kontrol Works

Kruise Kontrol operates on a simple principle: **select a target location, activate Kruise Kontrol, and your character autonomously performs the appropriate action for what's at that location.**

The action taken depends on the target:

**Empty tile:** Character walks or drives to that location

**Rock, ore patch, or tree:** Character walks there and begins collecting the resource

**Building ghost:** Character walks there and builds ghosts in the area using inventory items (may craft needed items or gather materials from nearby belts)

**Building marked for deconstruction:** Character walks there and mines all marked buildings in the area

**Enemy unit or structure:** Character walks there and engages enemies using equipped weapons

## Activating Kruise Kontrol

See [basics.md](../FactorioAccess/docs/features/basics.md) for Kruise Kontrol controls.

**Basic workflow:**
1. Select target location with cursor (or scanner, or any other method)
2. Activate Kruise Kontrol
3. Character begins autonomous action
4. Kruise Kontrol reports status periodically
5. Cancel when desired or wait until task completes

## Canceling Kruise Kontrol

See [basics.md](../FactorioAccess/docs/features/basics.md) for cancel controls.

Kruise Kontrol continues until it runs out of things to do or you manually cancel. You should cancel if:
- The task is complete
- You need to regain manual control
- An emergency arises
- You want to queue a different action

## Queuing Actions

You can activate Kruise Kontrol on multiple locations in sequence, and it will perform the actions one after another. However, for simpler behavior, many players prefer to manually cancel the current action before instructing a new one.

**Example queuing workflow:**
1. Activate Kruise Kontrol at iron ore patch (character begins mining)
2. While mining continues, activate Kruise Kontrol at copper ore patch
3. After iron depletes, character automatically walks to and mines copper

## Special Behaviors

### Walking to Locations

When walking to a target, Kruise Kontrol has smart obstacle handling:

**Trees and rocks:** Mines them automatically if they're in the way

**Walls (no gate):** Mines walls to pass through, then replaces them after passing

**Pathing:** Generally finds efficient routes around obstacles

### Resource Collection

When instructed to collect rocks, trees, or ore:
- Walks to the target area
- Mines everything of that type in the immediate area
- Does not require you to specify exact boundaries
- Stops when area is cleared or inventory is full

### Building from Ghosts

When positioned at a building ghost:
- Attempts to build all ghosts in the area
- Uses items from character inventory
- May automatically craft required items if resources available
- May gather resources from nearby belts to craft items
- Builds systematically, not randomly

### Deconstruction

When positioned at a marked-for-deconstruction entity:
- Mines all entities marked for deconstruction in the area
- Collects items into inventory
- Useful for large-scale factory renovations
- Can handle mixed entity types

### Combat

When positioned at an enemy:
- Uses equipped weapons intelligently
- Maintains reasonable distance from dangerous enemies
- Focuses on threats systematically
- **Warning:** Can still die if overwhelmed or poorly equipped

## Practical Use Cases

### Large-Scale Mining

Instead of manually mining an entire ore patch:
1. Position cursor at center of patch
2. Activate Kruise Kontrol
3. Character mines autonomously
4. Cancel when desired yield collected

### Tree Clearing

Clearing forests for factory expansion:
1. Select a tree in the forest
2. Activate Kruise Kontrol
3. Character clears trees in area
4. Monitor progress and cancel when sufficient space cleared

### Blueprint Construction

Placing large blueprints becomes manageable:
1. Place blueprint ghosts
2. Fill inventory with required items
3. Select a ghost with cursor
4. Activate Kruise Kontrol
5. Character builds the entire blueprint automatically

**Advanced:** Set up supply belts nearby—Kruise Kontrol may collect items from them to continue building.

### Factory Renovation

Removing old factory sections:
1. Mark buildings for deconstruction
2. Select a marked building
3. Activate Kruise Kontrol
4. Character dismantles entire marked area

### Enemy Base Clearing

Attacking enemy bases with less micromanagement:
1. Equip appropriate weapons and armor
2. Deploy supporting defenses (gun turrets)
3. Select an enemy
4. Activate Kruise Kontrol
5. Character engages enemies autonomously
6. **Stay alert:** Be ready to cancel and retreat if overwhelmed

## Integration with Other Features

**Scanner + Kruise Kontrol:**
- Scan for distant ore patch
- Select it from scanner list
- Activate Kruise Kontrol
- Character walks there and begins mining

**Travel Points + Kruise Kontrol:**
- Teleport near construction site
- Activate Kruise Kontrol on blueprint ghost
- Character builds while you monitor or multitask

**Combat + Kruise Kontrol:**
- Combine with defender capsules for additional firepower
- Place gun turrets first for fallback positions
- Use vehicles for added protection

## Limitations and Considerations

**Inventory management:** Kruise Kontrol stops if inventory fills during resource collection. Periodically clear inventory or use logistic networks for automatic storage.

**Blueprint resources:** Cannot build if required items unavailable in inventory or nearby belts.

**Combat risk:** Kruise Kontrol fights reasonably but isn't perfect. Ensure good equipment and monitor health.

**Pathfinding:** Occasionally gets stuck on complex obstacles. Cancel and reposition if this occurs.

**Vehicle behavior:** Can use vehicles for transport but may exit vehicles unexpectedly in some situations.

## Tips and Best Practices

**Start small:** Test Kruise Kontrol on simple tasks before relying on it for complex operations.

**Monitor status reports:** Kruise Kontrol periodically announces what it's doing. Listen for completion or problems.

**Cancel liberally:** Don't hesitate to cancel if behavior seems incorrect. It's better to regain manual control than to let automation cause issues.

**Prepare inventory:** Before activating for building/crafting tasks, ensure you have necessary items or raw materials.

**Save before combat:** Always save before using Kruise Kontrol for combat. Enemy encounters can be deadly.

**Combine with logistics:** Use logistic bots to resupply inventory during long Kruise Kontrol sessions.

## Factorio Access Customizations

The version integrated into Factorio Access includes:
- **Bug fixes** by EliteHunter for more reliable operation
- **Interface improvements** by AHicks for smooth integration with accessibility features
- **Status reporting** optimized for screen reader users
- **Compatibility** with other Factorio Access systems

These modifications ensure Kruise Kontrol works seamlessly within the accessibility framework.

## Related Pages

- [[The Cursor System]] - Selecting targets for Kruise Kontrol
- [[Scanner Tool]] - Finding distant targets
- [[Travel Points]] - Combining teleportation with automation
- [[Worker-Robots-Basics]] - Alternative automation approach

---

*For v2.0 specific Kruise Kontrol controls, see [basics.md](../FactorioAccess/docs/features/basics.md) in the main repository.*
