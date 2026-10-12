# Stella Food

Stella Food gives every food a buff. It adds a cooking station, six combined dishes, and potion-infused dishes. It also changes how potions stack and rewards a full night of sleep.

## At a glance

| Item | Value |
|---|---|
| Mod id | `mod-stella-food` |
| Minecraft | 26.3 |
| Fabric Loader | 0.19.5 or newer |
| Fabric API | 0.161.0+26.3 |
| Java | 25 or newer |
| Required sibling mods | None |
| Optional sibling mods | mod-stella-rpg reads the seasoned effects and the dish buffs. |
| Required by | mod-stella-nether |

## Features

### Eating

- You can eat any edible item at full hunger.
- Every food gives Regeneration I for 2 seconds.
- Ordinary food gives a category buff for 5 minutes. Hover over a food to see its buff.

| Food | Buff |
|---|---|
| Meat and poultry | Steady Hand |
| Fish | River Sense |
| Fruit | Quick Step |
| Vegetables | Sturdy |
| Bread and baked food | Endurance |
| Sweets | Sugar Rush |
| Suspicious food | Wild Taste |
| Other food, including food from other mods | Nourished |

### Combined dishes

Each dish gives a distinct buff for 30 minutes.

| Dish | Buff | Ingredients |
|---|---|---|
| Hunter's Stew | Surefooted | Cooked meat, mushroom, carrot |
| Miner's Lunch | Deep Breath | Baked potato, cooked meat, beetroot |
| Orchard Tart | Light Step | Apple, wheat, honey |
| Fisher's Feast | Current Rider | Cooked fish, kelp, potato |
| Nether Skewer | Ember Skin | Cooked pork, warped fungus, blaze powder |
| Golden Supper | Second Wind | Golden carrot, cooked meat, honey |

You can also combine each dish's ingredients in a crafting table.

### Cooking station

Craft the station with five coal, one flint and steel, and one crafting table. Right-click it to open a 3 by 3 crafting screen.

- The left list shows the six dishes, Cook Food, and Infuse Dish. Select a dish to fill the grid with ingredients from your inventory.
- Put one food in the grid and take the output to cook it. A food without a vanilla cooked form gains up to 2 nutrition points.
- Put a dish and one potion in the grid and take the output to infuse it.
- The station returns empty bottles from honey and potions.

### Infusion

Combine a dish with one regular, splash, or lingering potion. The dish buff and the timed potion effects last 45 minutes. Instant effects apply when eaten. Harmful effects stay harmful.

Food never poisons, withers, starves, or harms you. A damaging effect becomes a mild debuff for 5 minutes:

| Potion effect | Mild debuff |
|---|---|
| Poison, Hunger | Queasy: -10% movement speed |
| Wither | Sluggish: -10% attack speed |
| Harming | Heavy: -15% mining speed |

Slowness, Weakness, and Mining Fatigue apply as before.

### Seasoned bonus

The station rolls one small stat bonus when it infuses a dish. The stat is random: STR, AGI, VIT, DEX, INT, or LUK. The amount is from 5 to 10. The tooltip shows it, for example "Seasoned: +7 DEX".

- Eating the dish gives the effect `mod-stella-food:seasoned_<stat>` for 45 minutes, at a level equal to the amount.
- mod-stella-rpg adds one stat point for each level. Without it, the effects do nothing but show an icon.

### Container loot

Every searchable container has two dish rolls. 10% gives a random combined dish. 5% gives a random dish tipped with a potion and a seasoning bonus.

### Potion stacks

- Potions, splash potions, and lingering potions stack to 16.
- Only potions with the same contents stack.
- Glass bottles keep the vanilla stack size of 64.

### Well Rested

Wake at dawn or in the morning (day time 23000 to 2000) after a full sleep to get Well Rested for 20 minutes. Kills then give 20% more XP. A nap or a sleep cut short gives nothing.

## Commands

None.

## Keybinds

None.

## Config

None. The mod writes no config file.

## Compatibility and bridges

- **mod-stella-rpg.** Reads the dish buffs and the seasoned effects as stat bonuses. The food mod itself has no link to rpg. See [[mod-stella-rpg]].
- **mod-stella-equips-enchants.** Container loot rolls from equips and the food mod use the same containers. See [[mod-stella-equips-enchants]].
- **mod-stella-nether.** Declares this mod as required. See [[mod-stella-nether]].

## Source

https://github.com/stellarie/mc-stella-mods/tree/main/mod-stella-food

Verified against commit f78f9591 on main (2026-10-12).
