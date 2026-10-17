# Mining

Mining feeds several mods. This page gathers the drops, the sale, and the bonuses in one place.

## Rune shards (Stella Endless Tower)

A player who breaks a deepslate ore or ancient debris may find a rune shard.

- Sources: deepslate coal, iron, copper, gold, redstone, lapis, diamond and emerald ore, and ancient debris.
- Chance: 4% per break. The element is random.
- A silk touch break leaves no shard. A break by anything but a player leaves none.
- Elements: Fire, Ice, Water, Lightning, Wind, Void, Holy, Dark.

Crafting uses the crafting grid, shapeless:

| Inputs | Result |
|---|---|
| 9 shards of one element | A floor 10 rune of that element |
| 1 rune and 8 shards of its element | The same rune, 10 floors higher. There is no cap. |

A mix of elements makes nothing.

## Selling ore to the tower merchant

The ghost merchant buys raw ores and gems for emeralds. The shop must be in the tower.

1. Open the merchant shop.
2. Click a stack in your own inventory.
3. The merchant takes the whole stack and pays emeralds, rounded down. Items that do not make a whole emerald stay with you.

The book in the last shop slot lists the rates.

| Item | Rate |
|---|---|
| Coal | 1 emerald per 64 |
| Copper ingot, raw copper | 1 emerald per 32 |
| Raw iron | 1 emerald per 16 |
| Raw gold | 1 emerald per 12 |
| Redstone | 1 emerald per 32 |
| Lapis lazuli | 1 emerald per 24 |
| Nether quartz | 1 emerald per 24 |
| Amethyst shard | 1 emerald per 16 |
| Diamond | 2 emeralds each |
| Ancient debris, netherite scrap | 6 emeralds each |

- The merchant takes raw iron and raw gold only. It does not buy iron or gold ingots.
- A raw ore block counts as 9 items (raw copper, raw iron and raw gold blocks).

## Refine Catalyst (Stella Equips and Enchants)

- Sources: deepslate diamond ore, deepslate emerald ore and ancient debris.
- Chance: 5% per break. A break that gives no drop (wrong tool, silk touch) gives no catalyst.
- Use: a refine of a piece at +7 or higher consumes one catalyst from your inventory only when the failed roll would lower the level.
  A failure that would lose a level happens at +11, +13 and +14. The level then stays. A successful refine spends nothing.

## Mana Crystal (Stella Spellbooks)

- Sources: amethyst clusters, lapis ore and deepslate lapis ore.
- Chance: 10% per break. A break that gives no drop (wrong tool, silk touch) gives no crystal.
- Use: a crystal scroll recipe (paper, the spell's material and a crystal) makes 4 scrolls of that spell instead of 2.

## Depth XP and LUK (Stella RPG)

- Ore experience grows with depth. The multiplier is `1 + max(0, 64 - y) / 64`. It is ×1 at y = 64 and above, ×2 at y = 0, and ×3 at y = -64.
- Only an ore that a player breaks scales.
- The bonus ore roll chance gains +0.5% for each point of LUK. The chance caps at 100%.

## Other mining extras

- Ore Mender (Equips): mining an ore heals half a heart.
- Ore Regeneration (Equips): a mined ore regrows with a 5% chance per level, once per second at most.
- Prospector (Equips): each block broken adds 1% mining speed, up to 6 stacks per level.
- Lucky Headlamp (Ruins, lost miners camp): Night Vision below Y 40, and one ore drop in ten comes twice.
- Meteor crater hot ore (Ruins): a mined hot ore block drops 1 to 2 raw starmetal and wakes an Ember Slime.

## See also

[[mod-stella-tower]], [[mod-stella-equips-enchants]], [[mod-stella-spells]], [[mod-stella-rpg]], [[mc-stella-ruins]]
