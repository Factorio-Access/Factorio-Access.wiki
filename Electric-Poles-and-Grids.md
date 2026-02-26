# Under Construction

This page is being updated for Factorio Access v2.0 and may be incomplete.

---

# Electric Poles and Grids

Electric poles distribute power to machines. Each pole has a supply area — any machine with at least one tile within that area is automatically connected to the pole's network. Poles also have a wire reach range: if two poles are close enough for their wire ranges to overlap, they connect automatically with copper wires at no cost. Any pole can carry any amount of power.

Two poles that are physically connected but not linked back to a generator form a disconnected network. Machines on a disconnected network receive no power. Checking a pole's status with `RIGHT BRACKET` will indicate whether it has power and point toward the nearest powered pole if not.

## Small electric pole

The small electric pole is a 1×1 pole available from the start. Its supply range extends 2 tiles in every direction including diagonals. Its wire reach is 7.5 tiles, which means poles can be spaced slightly further apart than their supply areas while remaining connected. Keeping no more than 4 empty tiles between any two small poles ensures continuous coverage.

Build lock mode (`CTRL + B`) for small poles is set up to support maximum wire reach spacing, useful for running power across long distances with minimal poles.

## Larger electric poles

Medium and large electric poles are unlocked through research and cover greater supply areas and wire reaches, making them better suited for powering large factory sections with fewer poles. Build lock mode for medium electric poles supports area coverage spacing rather than maximum wire reach.

[[Home]] | See also: [[Steam Power and Electric Grids]] | [[Solar Power and Accumulators]]
