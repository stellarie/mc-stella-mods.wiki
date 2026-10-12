# mc-stella-mods

mc-stella-mods is a set of Minecraft mods for a private Fabric server. Each mod is a separate Gradle project with its own build and jar.

The mods change how mobs fight, how gear and enchanting work, how players grow, and what the world holds. They also add a tower, a nether raid, ruins, village missions, food, and spellbooks.

Verified against commit 2af8b6cb on main (2026-10-12).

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
| Stella Mobs | [[mod-stella-mobs]] | Mob levels, elites, bosses, gear, ranged AI, stances, and ambushes. |
| Stella Equips and Enchants | [[mod-stella-equips-enchants]] | Emerald-priced enchanting, refining to +15, uniques, player power, and a mob threat plate. |
| Stella Spellbooks | [[mod-stella-spells]] | Forty-two spellbooks, scrolls, imbued gear, combos, and casting mobs. |
| Stella RPG | [[mod-stella-rpg]] | Six stats, an XP curve, dice damage, jobs, tombstones, and a second hotbar. |
| Stella Endless Tower | [[mod-stella-tower]] | An endless tower of floors behind a crying obsidian portal, with runes and lost castles. |
| Stella Nether Raid | [[mod-stella-nether]] | A shared nether raid that ends with the Blaze Sovereign boss. |
| Stella Food | [[mod-stella-food]] | Food buffs, combined dishes, potion infusion, and a cooking station. |
| Stella Learning Mobs | [[mod-stella-learn]] | Mobs learn each player's fighting habits, counter them, and call for help. |
| Stella Ruins | [[mc-stella-ruins]] | Surface and cave ruins with objectives, themed mobs, and rewards found nowhere else. |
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
- [[Contributing]] explains branching, mod interoperability, and the test rules.

## Source

Source repository: https://github.com/stellarie/mc-stella-mods
