# Stella Ruins

Stella Ruins adds ruins and dungeons to the Overworld surface and to caves. Each site has an objective, themed mobs, and rewards found nowhere else. Clues to the sites turn up in ordinary chests. A clue turns into a map to the nearest site. Sites reset and grow harder, and the mobs scale with the mobs mod. The directory is `mc-stella-ruins`. The mod id is `mod-stella-ruins`.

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
| Optional sibling mods | mod-stella-mobs, mod-stella-rpg, mod-stella-equips-enchants |

## Features

### How a site works

- A site has a core block. A player near the core wakes it, and the site's mobs appear.
- When the objective is done, a vault opens as a 9 by 3 chest. A vault holds 27 stacks. A reward with no free slot waits in the vault and drops above it when a player opens it.
- Many sites reset after a set number of days. While a player stands in the activation radius, a reset site waits.
- The core and the vault cannot be broken.
- Site mobs are themed. Their gear never drops. A player kill rolls the mob's drops and the site's unique item.
- Rewards are exclusive. Only the site's own loot tables and mob drops can produce them.
- A mob that a boss or a trap calls in rolls no drops and no unique. You cannot farm a boss for its summons.

### Where sites appear

All eleven sites share one structure set. One candidate falls in each cell of 12 by 12 chunks, and two sites never stand closer than 9 chunks. Sites keep 8 chunks away from villages. A weight decides which site a candidate becomes.

| Site | Weight | Share |
|---|---|---|
| Wayshrine | 6 | 16.7% |
| Ambush Camp, Fallen Watchtower | 5 each | 13.9% each |
| Crystal Grotto, Spider Nest, Lost Miners Camp | 4 each | 11.1% each |
| Meteor Crater | 3 | 8.3% |
| Proving Grounds | 2 | 5.6% |
| Ruined Keep, Deep Forge, Sealed Vault | 1 each | 2.8% each |

The shares are the odds of a placed candidate. Real counts also depend on whether the ground takes the site.

### Clues and leads

Any vanilla chest may hold a Ruin Clue. The default chance is 8%. Use the clue to turn it into a map to the nearest site of that kind within 100 chunks. If no site is in reach, the clue stays.

The Ruined Keep, the Deep Forge, and the Sealed Vault have no chest clue. A cleared common site can pay a lead instead: a clue to a rarer site, put in its vault with a 50% chance.

| Site that pays | Lead to |
|---|---|
| Wayshrine | Proving Grounds |
| Ambush Camp, Fallen Watchtower | Ruined Keep |
| Lost Miners Camp, Meteor Crater | Deep Forge |
| Crystal Grotto, Spider Nest | Sealed Vault |

The Miner's Compass points at the nearest large ruin. A map or compass never points at a once-only site whose core is complete.

### Tiers, omens, and trophies

- **Tiers.** A reset site starts at tier 0. Each rearm raises its tier by one, up to tier 3. A mob gains 25% health and 10% damage for each tier. The run pays one more vault roll for each tier.
- **Resets.** The Wayshrine resets after 1 day and the Ambush Camp after 2. The Crystal Grotto and the Spider Nest reset after 3. The Fallen Watchtower, the Meteor Crater, and the Lost Miners Camp reset after 7. The Ruined Keep, the Deep Forge, and the Sealed Vault never reset. The Proving Grounds keep one claim for each tier.
- **Omens.** When a core wakes it rolls 0 to 2 omens. Each omen adds one vault roll. The action bar shows them.

| Omen | Effect |
|---|---|
| Frenzied | Roster mobs move 25% faster. |
| Bulwark | Roster mobs gain 8 armor and 25% health. |
| Ferocious | Roster mobs deal 35% more damage. |
| Swarming | The first roster kind comes in 25% greater number. |
| Hexed | Players in the radius get Weakness. |

- **Trophies and pity.** A clear adds the site's unique item to the vault with chance `0.04 + 0.06 x dry clears`, capped at 1. A trophy resets the count. The Proving Grounds pay the trophy for tier III only.
- **Vault rolls.** The count is `min(5, 1 + level / 25)` for the mob level, plus the tier, plus one for each omen, plus extra rolls from the objective.

### Mob levels

With the mobs mod present, a site mob takes a level through `mod-stella-mobs:apply-level`. The site level is the area level plus 10 for a large site, plus 5 per tier, plus 10 for a boss. A boss kind keeps only 30% of its health factor above 1, because the level already multiplies the base. Without the mobs mod, site mobs keep the kind's own stats.

### Sites

| Site | Where | What you do |
|---|---|---|
| Wayshrine | Surface, 21 x 16 x 21 | Offer an item to choose a rite. Beat three waves. |
| Proving Grounds | Surface arena | Ring the gong. Choose a tier of 5, 7, or 10 waves at a lectern. |
| Sealed Vault | Cave, near the bottom of the world | Find three seals in a two-level maze and use them on the core while the Vault Warden hunts you. 8 guardians, 6 wraiths, and 1 Warden guard it. |
| Crystal Grotto | Cave | Repeat three chime rounds of 4, 5, and 6 notes. A wrong strike summons 2 Shard Sentinels. |
| Fallen Watchtower | Surface, 21 x 44 x 21 | Clear a garrison of 11 to 16 mobs. The first archer is a lookout. If it lives for 600 ticks, it lights a signal and 3 crossbowmen arrive. |
| Ambush Camp | Surface, 31 x 10 x 31 | Beat 8 bandits, 2 lookouts, and a hidden Chief. |
| Spider Nest | Cave | Break every egg sac (6 to 10) before the clock ends, or the Nest Matriarch hatches. The clock is 1800 ticks plus 60 per sac above 6. |
| Meteor Crater | Surface | Mine the hot star ore while Star Golems and Ember Slimes attack. After 2400 ticks the star cools and the vault opens. |
| Deep Forge | Cave, 64 x 40 x 64 | Set three Forge Cores, pull three levers, and defeat the Forge Guardian. |
| Lost Miners Camp | Cave, 40 x 12 x 40 | Kill 5 Restless Miners and 6 Tunnel Rats. Light three dark lanterns. Read the lectern journal. |
| Ruined Keep | Surface, 48 x 48 x 48 | Climb the keep. Each floor's Floor Warden drops a key fragment. Three fragments open the throne door and the Castellan. |

The Wayshrine rite depends on the offering:

| Offering | Rite |
|---|---|
| Gold ingot | The pilgrims' own: Pilgrims first, then Wisps, then the Acolyte. |
| Emerald | Wisp heavy. |
| Shrine Shard | Acolyte led. It pays one more vault roll. |

### Rewards

Each site has an item set and one unique item. The unique drops at `unique_drop_chance` (0.1% per kill) or as a trophy.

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
| Deep Forge | Forgeheart Hammer. Every third hit on one target within 80 ticks bursts fire on hostile mobs around it. |
| Lost Miners Camp | Lucky Headlamp. Night Vision below Y 40, and one ore drop in ten comes twice. |
| Ruined Keep | Banner of the Keep (off-hand). While a foe is within 12 blocks, players within 6 blocks gain Resistance I. |

### Sets, hybrids, and affixes

- Sets include the Pilgrim set (two pieces add 10% max health), the Champion set, and Deepsteel gear from the Deep Forge. Deepsteel armor and tools sit between diamond and netherite.
- **Hybrid bonuses.** Two pieces of one set and two of another grant a bonus that neither set gives. Example: Pilgrim plus Champion gives +4 maximum health.
- **Affixes.** An item holds one ruins affix. Cinderbrand sets a target on fire for 5 seconds. Deepdelver adds +2 mining efficiency. Emberward adds +1 armor toughness and puts out a burning wearer.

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
| `trophy_chance` | 0.04 | The base chance a clear adds the site's unique to the vault. |
| `pity_step` | 0.06 | What each dry clear adds to that chance. |
| `lead_chance` | 0.5 | The chance a clear of a common site adds a lead clue. |
| `tier_cap` | 3 | The highest tier. |
| `tier_health_step` | 0.25 | Health gain for each tier. |
| `tier_damage_step` | 0.10 | Damage gain for each tier. |
| `site_mob_scaling` | true | Whether site mobs take a level from the mobs mod. |
| `site_level_large_bonus` | 10 | Levels a large site adds. |
| `site_level_per_tier` | 5 | Levels each tier adds. |
| `site_level_boss_bonus` | 10 | Levels a boss kind adds. |
| `site_boss_health_share` | 0.3 | The share of a boss kind's health factor above 1 that is kept. |

## Compatibility and bridges

- **mod-stella-mobs.** Optional. With it, a ruin mob takes a site level through `mod-stella-mobs:apply-level`. It also reads container and threat levels. The ruin mob never rolls an elite, boss, or Nemesis. See [[mod-stella-mobs]].
- **mod-stella-rpg.** Optional. The rpg mod lists the gear of this mod in its bonus gear tags. See [[mod-stella-rpg]].
- **No required mods.** The `fabric.mod.json` lists only Fabric Loader, Fabric API, Minecraft, and Java.

## Known limits

- The vanilla tags `wither_immune` and `dragon_immune` must list the core and the vault, or a wither can break them. The merged data covers this.
- The reward library is described in `docs/rewards.md` in the repository.

## Source

https://github.com/stellarie/mc-stella-mods/tree/main/mc-stella-ruins

Verified against commit f78f9591 on main (2026-10-12).
