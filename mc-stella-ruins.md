# Stella Ruins

Stella Ruins adds ruins and dungeons to the Overworld surface and to caves. Each site has an objective, themed mobs, and rewards found nowhere else. Clues to the sites turn up in ordinary chests. A clue turns into a map to the nearest site. The directory is `mc-stella-ruins`. The mod id is `mod-stella-ruins`.

## At a glance

| Item | Value |
|---|---|
| Mod id | `mod-stella-ruins` |
| Directory | `mc-stella-ruins` |
| Minecraft | 26.3 |
| Fabric Loader | 0.19.5 or newer |
| Fabric API | 0.161.0+26.3 |
| Java | 25 or newer |
| Required sibling mods | None |
| Optional sibling mods | mod-stella-mobs |

## Features

### How a site works

- A site has a core block. A player near the core wakes it, and the site's mobs appear.
- When the objective is done, a vault opens as a 9 by 3 chest. It rolls the site's loot table `1 + level / 25` times, at most 5 times.
- Many sites reset after a set number of days. While a player stands in the activation radius, a reset site waits.
- The core and the vault cannot be broken.
- Site mobs are themed. Their gear never drops. A player kill rolls the mob's drops and the site's unique item.
- Rewards are exclusive. Only the site's own loot tables and mob drops can produce them.

### Clues

Any vanilla chest may hold a Ruin Clue. The default chance is 8%. Use the clue to turn it into a map to the nearest site of that kind within 100 chunks. If no site is in reach, the clue stays.

### Sites

The mod registers 11 sites.

| Site | Where | What you do |
|---|---|---|
| Wayshrine | Surface, 21 x 16 x 21 | Offer a gold ingot, an emerald, or a Shrine Shard. Beat three waves. Rearms after one day. |
| Proving Grounds | Surface arena | Ring the gong. Choose a tier of 5, 7, or 10 waves at a lectern. Each tier claims for one day. |
| Sealed Vault | Cave, near the bottom of the world | Find three seals in a two-level maze and use them on the core while the Vault Warden hunts you. 8 guardians, 6 wraiths, and 1 Warden guard it. One claim. |
| Crystal Grotto | Cave | Repeat three chime rounds of 4, 5, and 6 notes. A wrong strike summons 2 Shard Sentinels. Resets after 3 days. |
| Fallen Watchtower | Surface, 21 x 44 x 21 | Clear a garrison of 11 to 16 mobs. One claim. |
| Ambush Camp | Surface, 31 x 10 x 31 | Beat 8 bandits, 2 lookouts, and a hidden Chief. Resets after 2 days. |
| Spider Nest | Cave | Break every egg sac (6 to 10) before the clock ends, or the Nest Matriarch hatches. The first broken sac starts the clock: 1800 ticks plus 60 per sac above 6. Resets after 3 days. |
| Meteor Crater | Surface | Mine the hot star ore while Star Golems and Ember Slimes attack. After 2400 ticks the star cools and the vault opens once for good. |
| Deep Forge | Registered | Not described in the README. |
| Lost Miners Camp | Registered | Not described in the README. |
| Ruined Keep | Registered | Not described in the README. |

### Rewards

Each documented site has an item set and one unique item. The unique drops at `unique_drop_chance`, 0.1% by default.

| Site | Unique item |
|---|---|
| Wayshrine | Pilgrim's Censer (off-hand). Below half health it heals 1 each second. A kill heals 2. |
| Proving Grounds | Gladius of the Crowd. Each consecutive hit adds 6% damage to the next, up to 5 stacks. |
| Sealed Vault | `abyssal_edge`, a netherite sword. A kill opens a void rift for 60 ticks that pulls in hostile mobs within 4 blocks. |
| Crystal Grotto | `echo_prism`. Held in a hand, a hit repeats at half damage 10 ticks later at a 15% chance. |
| Fallen Watchtower | `hawkeye_longbow`. Every fifth arrow pierces 2 targets and makes each glow for 100 ticks. |
| Ambush Camp | `cutthroats_cloak`, a light chestplate. After you take a hit, you turn invisible for 60 ticks. |
| Spider Nest | `widows_fang`, an iron sword. Poison I for 60 ticks and a 20% chance of a cobweb at the target. |
| Meteor Crater | `fallen_star`. In a hand, 10% of hits call a small star for 6 magic damage. |

Sets include the Pilgrim set (Wayshrine, two pieces add 10% max health) and the Champion set (Proving Grounds, two pieces add 10% attack damage).

## Commands

None.

## Keybinds

None.

## Config

`config/mod-stella-ruins/ruins.json`. A bad entry logs a warning and keeps its default.

| Key | Default | Meaning |
|---|---|---|
| `clue_chance` | 0.08 | The chance a vanilla chest holds a clue. |
| `unique_drop_chance` | 0.001 | The chance a player's kill drops the site's unique. |
| `vault_levels_per_roll` | 25 | Container levels for each extra vault roll. |
| `vault_rolls_max` | 5 | The most vault rolls. |
| `reset_days` | `{}` | Site id to days, for sites that reset. |

## Compatibility and bridges

- **mod-stella-mobs.** Optional. With it, a ruin mob carries a level that follows the mobs mod's container and threat levels. The ruin mob never rolls an elite, boss, or Nemesis. See [[mod-stella-mobs]].
- **No required mods.** The `fabric.mod.json` lists only Fabric Loader, Fabric API, Minecraft, and Java.

## Known limits

- The vanilla tags `wither_immune` and `dragon_immune` must list the core and the vault, or a wither can break them. The merged data covers this.
- The README describes 8 of the 11 sites.

## Source

https://github.com/stellarie/mc-stella-mods/tree/main/mc-stella-ruins

Verified against commit 2af8b6cb on main (2026-10-12).
