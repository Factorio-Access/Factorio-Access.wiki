# Inserters

Inserters are single-tile-sized robotic arms that move items automatically. They swing back and forth, grabbing from the tile in front and placing on the tile behind (except for the long handed inserter that reaches further). They can face any of four directions and they can interact with machines, chests, vehicles, and transport belts, making them essential for nearly all automated production.

## Basics

All inserters except for burner inserters run on electricity. Most hold one item at a time, though technology upgrades can raise the base hand capacity.

When interacting with chests and buildings, the direction of the inserter is simple: If it faces away from the building, it will work to add in inputs or fuel, and if it faces towards a building, it will work to take out outputs. Pointing to specific parts of buildings is not required.

Inserter interactions with transport belts are a little more direction-dependent: When taking from a transport belt, an inserter prefers the closer one of the two belt lanes but it can grab from both. When placing onto a belt, the inserter can only place onto the further one of the two lanes, even if the near lane is empty. This might sound annoying at first but it is beneficial for keeping lanes separated. 

Burner inserters are slow while electric inserters have regular and fast variants. The speed matters for transporting items faster, but also, slower inserters fail to catch items that are traveling along fast-moving belts. For example burner, inserters can only keep up with basic belts, regular inserters can keep up with fast belts, and fast inserters can keep up with any belts.

## Automatic filtering and sharing

Inserters automatically filter to items relevant to their destination machine. For example, an inserter feeding a lab will only pick up science packs, or am inserter feeding an assembling machine with a specific crafting recipe will only pick up items that are used in the recipe. Similarly, if the building uses a fuel, an input inserter will supply fuel to it as well, while an output inserter will never take out fuel.

As an automatic way to prevent item hoarding, inserters stop after "sufficiently" filling the input slots of the buildings they feed, leaving the remainder of the source items available for other machines to use. Similarly, when multiple inserters share a source tile, they take turns in picking up from it so that the source is distributed evenly between the available inserters.

## Custom Filtering

Any inserter can be configured to use custom item filters. You can set up to 5 filters for specific items or in some cases item groups. The filtering can use either a whitelist logic, where filter items are the only ones picked up, or they can use a blacklist logic, where filter items are the only ones ignored.

## Burner inserter

Burner inserters are the earliest available inserter and run on burner fuels such as wood or coal. They can refuel themselves by picking up fuel from a belt or chest when their fuel level is low, but they cannot draw fuel from other burner machines. One piece of coal provides enough energy for 57 inserter operations. When first placed, they start with a small free energy charge.

Their constant fuel demand makes them impractical at scale unless they are already moving fuel. Their ideal uses are feeding coal to boilers and refueling coal-producing burner mining drills. They are the slowest inserter type and the least energy-efficient compared to electric alternatives.

## Regular inserter

The regular inserter is the standard electric inserter and the most widely used. It is faster than the burner inserter and far more energy-efficient. It is also an ingredient in the crafting recipe for every other electric inserter. Regular inserters are fast enough for most early-game assembler recipes and can keep up with fast transport belts.

## Long-handed inserter

The long-handed inserter operates at regular speed but with extended reach. Instead of taking from the tile directly in front, it takes from the second tile ahead and places on the second tile behind, skipping the nearest tiles entirely. This makes it useful for feeding machines surrounded by multiple ingredient belts without interference. It benefits from hand capacity upgrades but has no special variants.

## Fast inserter

Fast inserters are unlocked with automation science and handle any belt speed. They resupply machines quickly enough for most mid-game demands. As an alternative to fast inserters, two regular inserters placed side by side can approximate the same throughput at lower research cost.

## Bulk inserter

Bulk inserters are unlocked with logistics science and are both fast and high-capacity. They start with a hand capacity of two items, which can be increased to twelve through subsequent research. They are the right choice for high-throughput applications such as loading and unloading trains.

[[Home]] | See also: [[Transport Belts]] | [[Chests]] | [[Furnaces]]
