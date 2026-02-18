# Under Construction

This page is being updated for Factorio Access v2.0 and may be incomplete.

---

# Chests

Chests are 1 by 1 crate-like entities that have no specific rotation. They provide the option to store items at a fixed location. Wooden chests have 16 storage slots, iron chests have 32 storage slots, and steel chests and their upgraded versions all have 48 storage slots. Like with the engineer's inventory, each slot in a chest can hold a partial or full stack of any item. Items can be added or removed from a chest either manually, or using any type of inserter that is next to the chest. In addition, mining drills can directly drop ores into chests located in front of their output chutes.

Chests cannot be moved until they are picked up and they can only be picked up when empty. If you attempt to pick up a chest with items, the items in it will be transferred to you inventory first, but if your inventory fills you'll be unable to pick it up. If a chest is destroyed, all the items inside are lost.

---

## Chest inventories versus player inventories

Chest inventories and player inventories have some important differences:

- The player inventory always keeps itself sorted and puts all the empty spaces to the bottom. The chest inventory does not sort itself at all and you can mix the item stacks and empty spaces as you please.
- The player inventory has a row length of 10 and chest inventories have a row length of 8, which matches the capacity of every chest being a multiple of 8. While in vanilla Factorio chest inventory row length is 10, we made this adjustment for the Access mod so that moving up and down the rows will not sometimes skip over multiple rows at once due to the last row being incomplete. The resulting effect is that the chest GUI rows are different from the mod rows, but you still at least tell which item stacks are in the chest.
- Player inventories do not support locked slots but chests inventories do.

---

## Locking chest slots (also called inventory bar or inventory restricting)

It is possible to restrict the inventory size of a chest by locking some or most of its slots, which is useful for preventing the overfilling of automatically filled chests. When a slot is locked, inserters or item transfer shortcuts will not be able to put any items into it. You can only manually put items into it using "LEFT CLICK" with the stack in hand. Meanwhile, items can be removed from locked slots as normal.

When the chest inventory is open, press "PAGE UP" or "PAGE DOWN" to increase or decrease the limit by 1. Hold "SHIFT" while pressing to increase or decrease by 5. Hold "CONTROL" while pressing to increase or decrease by 100 maximum amount. The locking of chest slot begins with the end of the last row and it moves backward until the first row.

The best use case for locked slots is the output chest of an assembling machine. If you want to produce exactly 3 stacks of the output item at most, then you take a wooden chest and adjust the locking until you have only 3 slots unlocked. The assembling machine will stop working when the 3 unlocked slots are all full.

---

[Return to Home](Home) | See also: [[Smelting]] | [[Inserters]]
