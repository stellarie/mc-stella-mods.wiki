# mc-stella-mods

mc-stella-mods is a set of Minecraft mods for a private Fabric server. Each mod is a separate Gradle project with its own build and jar.

The mods change how mobs fight, how gear and enchanting work, how players grow, and what the world holds. They also add a tower, a nether raid, ruins, village missions, food, and spellbooks.

Verified against commit f78f9591 on main (2026-10-12).

## Target platform

| Item | Version |
|---|---|
| Minecraft | 26.3 |
| Fabric Loader | 0.19.5 (mods require 0.19.5 or newer) |
| Fabric API | 0.161.0+26.3 |
| Java | 25 |
| Mod version | 0.1.0+26.3 |

## The ten mods

| Mod | Page and directory | Purpose |
|---|---|---|
| Stella Mobs | [[mod-stella-mobs]] | Mob levels, elites, bosses, gear, ranged AI, stances, ambushes, a Wither boss fight, and a Shield Generator. |
| Stella Equips and Enchants | [[mod-stella-equips-enchants]] | Emerald-priced enchanting, refining to +15, uniques, crafted bows, player power, and a mob threat plate. |
| Stella Spellbooks | [[mod-stella-spells]] | Mage, archer, fighter, and priest spellbooks, 48 Tier-2 books, scrolls, imbued gear, combos, and casting mobs. |
| Stella RPG | [[mod-stella-rpg]] | Six stats, an XP curve, dice damage, jobs and Lv. 45 Tier-2 promotions, tombstones, a 54-slot bag, quickslots, and bonuses from mined ore. |
| Stella Endless Tower | [[mod-stella-tower]] | An endless tower of biome floors behind a crying obsidian portal, with runes, a ghost merchant, guardians, Floor-X5 Wardens, and lost castles. |
| Stella Nether Raid | [[mod-stella-nether]] | Nether raids entered through a Blaze Guardian, ending with the Blaze Sovereign boss. |
| Stella Food | [[mod-stella-food]] | Food buffs, combined dishes, potion infusion, and a cooking station. |
| Stella Learning Mobs | [[mod-stella-learn]] | Mobs learn each player's fighting habits, counter them, and call for help. |
| Stella Ruins | [[mc-stella-ruins]] | Eleven surface and cave ruins with objectives, tiers, omens, themed mobs, and rewards found nowhere else. |
| Mc Stella Villages | [[mc-stella-villages]] | Village patrols, Nemesis missions, a job trainer, and small raids. |

The mod id of `mc-stella-ruins` is `mod-stella-ruins`. Every other directory name matches its mod id.

## Which mods need which

Most links between mods are optional bridges. A bridge does nothing when the other mod is missing.

Some `fabric.mod.json` files still declare a required sibling. These are the declared requirements.

| Mod | Requires | Suggests |
|---|---|---|
| mod-stella-tower | mod-stella-mobs | none |
| mod-stella-learn | mod-stella-mobs | mod-stella-spells |
| mc-stella-villages | mod-stella-mobs | none |
| mod-stella-nether | mod-stella-mobs, mod-stella-equips-enchants, mod-stella-spells, mc-stella-villages, mod-stella-tower, mod-stella-food | none |
| mod-stella-spells | none | mod-stella-mobs |
| all other mods | none | none |

## Guides

- [[Installation]] explains the release ZIP and the platform needs.
- [[Building-and-CI]] explains the local build, the GameTests, and the GitHub workflow.
- [[Recipe Book|Recipe-Book]] lists every recipe and custom enchantment.
- [[Item Gallery|Item-Gallery]] shows every mod item with its icon.
- [[Mining]] gathers the ore drops, the ore sale, and the mining bonuses.
- [[Contributing]] explains branching, mod interoperability, and the test rules.

## Source

Source repository: https://github.com/stellarie/mc-stella-mods
