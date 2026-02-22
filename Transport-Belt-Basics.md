# Transport Belt Basics

Transport belts are machines for automating the transport the items across the land. Each belt is made up of single-tile-sized belt units. A belt unit can face any of the four cardinal directions and it moves items on it towards the direction it faces, with items stopping at the end of the belt if they have nowhere to go. Multiple belt units can get placed end-to-end to create longer belts that can snake around the factory as you please. Weaving multiple long belts around the factory can create messy belt networks affectionately known by the Factorio community as belt spaghetti. 

Belts require no power source and they work with constant speed and predictable rules, making them satisfying to work with. If you stick to having only one type of item per belt, then things are pretty simple: The item goes where the belt goes, no questions asked.

Things get more complex when thinking about carrying multiple item types on the same belt, which makes it important to think about the lanes. Even though a belt unit is a single tile wide, it has two lanes on it, with one on the left side and the other on the right with respect to the direction of travel.

## Belt tiers

There are three belt tiers. Yellow (regular) belts carry 15 items per second, red (fast) belts carry 30, and blue (express) belts carry 45. Higher tiers are significantly more expensive in terms of iron gear wheels. They are also too fast for burner inserters to pick items off of.

## Items on belts

Items on a belt travel in the belt's direction until stopped by the end of the lane or by backed-up items ahead of them, forming queues. A belt unit holds up to four items per lane. A belt with no empty spaces is said to be compressed.

The engineer can pick items directly off a belt by holding `F`, or place items onto a belt by holding `Z`.

## Inserter and drill placement

Inserters place onto the farther belt lane from them, even if the nearer lane is empty. They pick up from both lanes but prefer the nearer one. Mining drills drop onto the nearer lane.

Belt corners are worth noting here: when a belt turns, both lanes travel around the corner simultaneously despite covering different distances, which means one lane moves temporarily faster than the other. Slow inserters positioned at corners may fail to catch items because of this.

## Sideloading

When a belt segment ends at the side of another belt's middle section rather than its end, it sideloads onto it. Both lanes of the pouring belt empty onto the single nearer lane of the receiving belt, mixing the contents of two lanes into one. This also halves the effective throughput of the receiving belt because two lanes are being forced into one.

If you are going to merge two belts, sideloading one belt onto the other is generally not advantageous because of the mixing problems described above. The recommended solution is to create a safe merge junction and a third belt: If both belts sideload onto the same tile from opposite sides, onto a belt unit that is perpendicular to both, then you get a safe merge junction, which is when the opposing belts load onto the opposing lanes and the contents of the two lanes do not mix.

## Item type strategy

The simplest approach is one item type per belt. You never have to think about lanes and any inserter drawing from the belt is guaranteed to get the right item. The cost is needing more belts and more space.

A more efficient approach is one item type per lane, effectively doubling a belt's carrying capacity. This works well as long as you avoid sideloading onto that belt and are careful about where inserters deposit onto it, since either can cause lane mixing.

Putting more than two item types on a belt risks blocking it. If inserters remove some items but leave others, the unused items accumulate and eventually fill the lanes, stopping everything. The extreme deliberate version of this — putting a little of everything on one belt and carefully managing it — is known as a sushi belt.

## Transport line analyzer

The transport line analyzer is a Factorio Access tool for inspecting belt contents. Select a belt unit and press `LEFT BRACKET` to open it. The interface shows all items on the belt broken down by lane, as well as what is upstream and downstream from the selected unit. It also reads the ID assigned to the belt. Press `TAB` to switch between information tabs and use `W` `A` `S` `D` to navigate between lane views.

## Building belts

For long straight runs, hold a belt in hand, face the direction you want, and enable build lock with `CTRL + B`. The belt is placed on every tile you step off. Outside cursor mode, changing your running direction also rotates the belt to match, though corner units may not be placed automatically.

For corners and sideloading junctions, cursor mode gives you more precise control over which unit is where.

## Beyond the basics

Belts on their own handle one-to-one and many-to-one transport well — moving ore from drills to furnaces, feeding an assembler from a chest, routing items across your factory. As your production grows, you will unlock underground belts and splitters, which open up more complex belt systems: crossing belts without mixing them, splitting one supply line into several, balancing flow across parallel lines, and sorting mixed belts by item type. These are covered on the [[Transport Belt Systems]] page.

[[Home]] | See also: [[Transport Belt Systems]] | [[Inserters]]
