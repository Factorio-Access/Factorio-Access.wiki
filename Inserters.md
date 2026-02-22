# Inserters

Inserters are single-tile robotic arms that move items automatically. They swing back and forth, taking from the tile in front and placing on the tile behind. They face four directions and can interact with machines, chests, and transport belts, making them essential for nearly all automated production.

## Basics

All inserters except burner inserters run on electricity. Most hold one item at a time, though technology upgrades can raise the base hand capacity to three items.

When taking from a transport belt, an inserter prefers the closer lane but can draw from both. When placing onto a belt, it can only place onto the further lane, even if the near lane is empty. Slower inserters may fail to catch items on fast-moving belts or around corners. As a rule: burner inserters are too slow for fast belts, regular inserters handle most situations, and fast inserters can keep up with any belt speed.

## Inserter logic

Inserters automatically filter to items relevant to their destination machine. An inserter feeding a lab will only pick up science packs, for example. They also stop after placing a small number of items, leaving the remainder available for other machines drawing from the same source. When multiple inserters share a source, they take turns so the source is distributed evenly.

This handful limit does not apply when transferring between chests or between a chest and a belt, so you can fully empty a chest onto a belt without restriction.

## Filtering

Any inserter can be configured with item filters. In whitelist mode, you define up to five filter slots and the inserter will only pick up those items. In blacklist mode, it picks up everything except the filtered items.

## Burner inserter

Burner inserters are the earliest available inserter and run on solid fuel. They can refuel themselves by picking up fuel from a belt or chest when their fuel level is low, but they cannot draw fuel from other burner machines. One piece of coal provides enough energy for 57 inserter operations. When first placed, they start with a small free energy charge.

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
