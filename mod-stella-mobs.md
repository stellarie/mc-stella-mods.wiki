# Stella Mobs

Stella Mobs changes how mobs fight. Each mob rolls a level once when it spawns and keeps it. The level sets health, damage, armor piercing, and the XP a kill pays. The mod also adds elites and bosses, gear, bursts of arrows, shield guards, stances, ambushes, a Blood Moon, and four slime mobs. It rebuilds the Wither fight, splits blaze fireballs, and adds a Shield Generator block. Most rules run on the server.

## At a glance

| Item | Value |
|---|---|
| Mod id | `mod-stella-mobs` |
| Minecraft | 26.3 |
| Fabric Loader | 0.19.5 or newer |
| Fabric API | 0.161.0+26.3 |
| Java | 25 or newer |
| Required sibling mods | None |
| Optional sibling mods | mod-stella-rpg (reads mob threat, role, and the Wither flag; sets Wither stats), mod-stella-equips-enchants (readout, loot, uniques, enchanted books) |
| Required by | mod-stella-tower, mod-stella-learn, mc-stella-villages, mod-stella-nether |

## Features

### Mob levels

A mob rolls its level once, at spawn.

`level = max(area + roll + altitude, floor)`. An elite adds 5 levels. A boss adds 10.

- **Area.** The Overworld adds 1 level per 100 blocks from (0, 0). The Nether starts at level 50 and the End at level 80. Both then add 8 levels per 100 blocks.
- **Roll.** A random roll with an average of 0 and a spread of 6, limited to -18 to +18.
- **Altitude (Overworld only).** Add 1 level per 6.4 blocks below y=0 and 1 level per 80 blocks above it. There is no cap.
- **Floor.** The lowest XP level of players within 128 blocks, minus 2. With no player in range, there is no floor.

### Health, damage, and armor piercing

- Health is multiplied by `1 + 0.50 x level`. An elite has 1.5 times that base health.
- A hostile hit gains 0.5 vanilla damage for each level.
- A hit ignores `min(50%, max(25%, 1.5% x level))` of the target's armor, toughness, and Protection.
- Vanilla still caps max health at 1024 and attack damage at 2048.
- Armor judges a scaled hit as if it were a zombie's base hit. Armor keeps its vanilla share at every level.

### Kill XP

`reward = base + 1.5 x T x clamp(1 + 0.05 x (T - L), 0.1, 1.5)`

`T` is the mob level. `L` is the killer's XP level. The result rounds to a whole number, with a minimum of 1.

- An elite pays 3 times the reward. A Nemesis pays 5 times. The larger multiplier applies, not both.
- A passive mob pays its base only.
- The ender dragon keeps its vanilla reward.
- Base XP by mob: slime, magma cube, and silverfish 2. Endermite and vex 3. Zombie, skeleton, spider, creeper, and similar 6. Hoglin and zoglin 8. Enderman, witch, blaze, ghast, and similar 12. Piglin brute and illusioner 20. Evoker, ravager, elder guardian, and breeze 40. Wither and warden 500. Other hostile mobs pay 6. Other mobs pay 1.

### Elites, bosses, and the Blood Moon

- A natural Overworld spawn can first roll elite 500 blocks from (0, 0) and boss 2000 blocks from (0, 0). Near (0, 0), within 240 blocks, no natural spawn rolls elite or boss.
- Default chances in the config: elite 5%, boss 1%.
- Natural hostile spawns are halved within 16 blocks of an elite and within 32 blocks of a boss.
- A boss has no boss bar. Soul and flame particles drift around it. The client draws a boss at 2.5 times its base size. Its hitbox stays at 1.8 times.
- An elite that a player kills drops `min(32, 2 + level / 10)` emeralds. A boss drops four times that.
- **Blood Moon.** Every seventh night, hostiles that spawn roll elite three times as often and carry Strength until dawn. Every Overworld player is told when it rises and sets.
- **Danger sense.** The action bar warns you, and a low note plays, when a dangerous mob starts hunting you. That means an elite, a boss, or a mob 10 or more levels above you. Each mob warns at most once every 30 seconds.

### Ranged mobs

- **Skeleton bursts.** A skeleton looses a burst of arrows, one every 10 ticks. A plain skeleton fires 3, an elite 5, and a boss 7. The next burst starts 200 ticks (10 seconds) after the last arrow.
- **Single shots.** Between bursts a skeleton fires one arrow every 40 ticks. It slows the target for 2 seconds. The slow is level I, II, or III for a plain, elite, or boss skeleton.
- Skeleton arrows never burn and leave no cloud. Skeletons shoot from up to 24 blocks away.
- Ranged units hold 5 to 24 blocks from the target. An illusioner and an evoker hold 8 to 20 blocks.
- Stray, bogged, blaze, ghast, and witch aim at where a moving target will be.
- **Ambush.** Ranged mobs and witches shoot, hide behind cover, wait 40 to 100 ticks, then peek and shoot again.

### Melee mobs

- **Shield guards.** A melee mob with a shield raises it while you and the mob look at each other. The shield needs 5 ticks to block again after each swing. That gap is your counter window. An axe disables a raised shield for 5 seconds.
- **Zombie pursuit.** A zombie, husk, zombie villager, drowned, or zombified piglin keeps its target for 600 ticks without line of sight. Vanilla drops it after 60 ticks.
- **Spider signal.** A spider that webs you calls up to 6 monsters within 24 blocks. It calls at most once every 100 ticks.
- **Blood scent.** A player at 35% health or less draws idle monsters within 32 blocks. Up to 8 monsters answer. The action bar reads "Your blood draws them in".

### Stances

A mob that hunts a player reads the player's health and its own, then takes a stance.

| Mob health | Player health | Player chases | Stance |
|---|---|---|---|
| low | high | yes | RETREAT |
| low | high | no | KITE |
| high | high | any | FIGHT |
| low | low | any | FIGHT |
| high | low | any | PURSUE |

- A player counts as low at 35% health or less and high again at 50% or more.
- Zombie-class mobs never retreat or kite. They fight.
- Warden, wither, elder guardian, and ravager take no stance.

### Blaze and ghast volleys

- **Blaze.** An ordinary blaze fires every 20 ticks. An elite blaze fires every 15 ticks. A fireball aimed at a target 4 or more blocks away splits after it has flown half the way. Three children fan out: one straight on and one 12 degrees to each side. A child never splits again. The blast radius is 1.5 blocks and breaks no block.
- **Ghast.** Every 7 ticks, while the target is in sight within 64 blocks, a ghast fires 3 shots. Their aim points form a triangle of radius 2.5 blocks around the target's feet. A shot flies 0.4 blocks per tick and burns out after 200 ticks.
- A ghast blast has power 1.0 and breaks no block. A player within 3 blocks takes 4 damage. A cloud of radius 3 lingers 100 ticks and gives Wither and Slowness (Wither II from an elite). It gives no Poison.
- Each blast lights 1 to 3 fires within 3 blocks, only when `mobGriefing` is true. Each fire burns out after 100 ticks.
- The Blaze Sovereign of mod-stella-nether does not use the blaze split.

### True invisibility

The Invisibility effect now hides a player from mobs and hides the player's equipment.

- A mob that is not undead never targets an invisible player.
- An undead mob sees the player as it would without the effect.
- Any damage the player deals reveals the player for 200 ticks (10 seconds). Every mob can then target them.
- A hidden player shows no armor, held item, arrow, elytra, cape, or head item.
- The reveal is not saved, so a server restart ends it.

### Wither boss

A Wither that joins a level fresh is an encounter Wither. This covers the skull build, `/summon`, and a spawn egg. A Wither loaded from an old save stays vanilla.

- **Level.** 100, or 20 above the highest player level near it, whichever is higher. Players within 128 blocks count. Vanilla caps max health at 1024. The rest is kept as a divisor on every hit.
- **Charge-up.** The vanilla 220 ticks and the power-7 blast stay. The new rules start after it.
- **Movement.** It flies at the nearest player and holds 9 blocks away once it sees you. It never flies more than 3 blocks above the ground under it.
- **Skulls.** A skull breaks no block. It hurts every body within 2 blocks of its impact, except the Wither and its minions. A hit adds Wither. With a 40% chance it also adds chill or burning.
- **Volley.** One aimed skull at 0.60 of the standard hit gives Wither II for 100 ticks. Two skulls fly in random directions. The gap between volleys runs from 24 ticks at full health to 8 at none.
- **Minions.** The Wither calls skeletons, zombies, husks, strays, and wither skeletons 10 to 32 blocks away. A wave comes every 160 ticks. A minion has half the Wither's level and drops no loot. The cap is 6 plus 3 per player within 48 blocks, at most 18.
- **Half health.** Every 100 ticks it looses 26 skulls spread over a sphere of 16 blocks. Each hits for 0.12 of the standard hit.
- **Quarter health.** Once, it summons 4 small withers in a ring 4 blocks around it. A small wither has 25% of the original's max health and scale 0.6. It flies 40% faster and fires at half damage. It drops nothing.
- **Stats.** Vitality 200 and the other five stats at random from 50 to 150. This needs the rpg mod's `mob-stat-set` share.
- **Drops.** One nether star as in vanilla, plus `floor(mu)` more and one more with the chance of the remainder. `mu = min(7, 0.25 + 0.0125 x (level - 100))`. It also drops 5 enchanted books with 2 or 3 enchantments each. Neither needs a player kill.

### Shield Generator

A placed Shield Generator guards a 33 by 33 by 33 box centered on it, in any dimension.

- No hostile mob enters the box. This covers bosses and elites and every add path: natural spawn, spawner, summon, and other mods.
- A mob already inside when you place the block stays.
- No mob targets a player who stands in the box. A hostile mob inside holds no target.
- Green sparkles mark the 12 edges to players within 48 blocks.
- Any killed mob drops a generator with chance 0.0001 (0.01%). Wither minions, small withers, and summoned mobs drop none.
- The block drops itself when mined. Creative players find it in the functional blocks tab.
- Limits: an arrow already in flight and an explosion are not stopped. Mobs that are not hostile, such as iron golems, still fight inside the box.

### Status screen flashes

The client no longer draws the first-person fire overlay or the powder snow overlay. A soft ring replaces each. Burning shows an orange pulsing ring. Any freeze shows a bluish-white ring that grows with the percent frozen.

### Slimes

The mod registers four slime mobs: blue, white, black, and red.

- The red slime is a beginner mob with 12 base health and 2 base damage. It never splits and never becomes elite. It leaves in peaceful.
- It spawns in the morning (day time 0 to 3000) and the evening (11000 to 14000). It stays away from light sources within 7 blocks and from players within 24 blocks.
- A biome holds at most 2 red slimes. After one dies, that biome waits 10 seconds.
- It drops 1 to 3 slime balls, and a Potion of Healing half of the time.

## Config

On the first server start the mod writes two files. Edit them by hand. `/reload` reads them again.

### `config/mod-stella-mobs/scaling.json`

Level, health, damage, piercing, and XP numbers. A missing key uses its default. An unknown key is reported once and ignored.

| Key | Default |
|---|---|
| `health_per_level` | 0.50 |
| `tail_flat_per_level` | 0.5 (flat damage per level) |
| `pierce_per_level` | 0.015 |
| `xp_base` | Map of entity id to base XP |
| `xp_base_hostile` | 6 |
| `xp_base_passive` | 1 |
| `xp_level_factor` | 1.5 |
| `xp_gap_step` | 0.05 |
| `xp_gap_min` | 0.1 |
| `xp_gap_max` | 1.5 |
| `xp_elite_multiplier` | 3 |
| `xp_nemesis_multiplier` | 5 |

The file also holds the keys `damage_growth`, `tail_max`, `tail_start`, `tail_end`, `tail_midpoint`, and `tail_width`. The key `xp_level_divisor` is retired and ignored.

### `config/mod-stella-mobs/loadouts.json`

Gear, roles, and spawn rolls.

- `entities` maps an entity id to its gear slots (`mainhand`, `offhand`, `feet`, `legs`, `chest`, `head`) and a `drop_chance`.
- `roles` maps an entity id to `melee`, `ranged`, or `magic`. The default role is `melee`.
- `rolls` holds the spawn numbers:
  - `roll_chance` (0.30), `drop_chance_multiplier` (1.0), `elite_chance` (0.05), and `boss_chance` (0.01).
  - `spawn_safety_radius` (240.0), `elite_min_distance` (500.0), and `boss_min_distance` (2000.0).
  - `elite_bonus_per_100` (0.0005) and `elite_bonus_cap` (0.20).
  - `elite_quiet_radius` (16.0), `boss_quiet_radius` (32.0), and `quiet_factor` (0.5).
  - `biome_levels`, a map of biome id to flat levels.
- Example `biome_levels` defaults: plains 0, forest 3, swamp 6.

A bad entry is logged and skipped. The server keeps running.

### `config/mod-stella-mobs/wither.json`

The numbers of the Wither boss, in sections such as `level`, `move`, `aim`, `blast`, `skull`, `minions`, `sphere`, `small`, `stats`, `stars`, and `books`. A missing key falls back to its default. An unknown key or a bad value is logged and skipped. An existing file keeps its old numbers over new defaults.

### `config/mod-stella-mobs/shield_generator.json`

One key: `drop_chance`, a number from 0 to 1. The default is 0.0001.

## Commands

None.

## Keybinds

None.

## Compatibility and bridges

- **Opt-out tags.** An entity with the tag `mod-stella-mobs.no_spawn_roll` takes none of the spawn-time changes. An entity with `mod-stella-mobs.no_behavior` gets none of this mod's combat goals. Another mod uses these tags for mobs it owns.
- **mod-stella-rpg.** The rpg mod reads the class `com.stella.mobs.RpgFacts` by reflection to get a mob's threat and role. See [[mod-stella-rpg]].
- **Shared values.** The mod publishes `mod-stella-mobs:threat-level`, `container-level`, `mob-rank`, `readout-rank`, and `apply-level` through the Fabric object share. See [[mod-stella-equips-enchants]] for a reader.
- **apply-level.** A mod that owns a mob can give it a level through this share. The mob gets the health scaling of a natural spawn at that level. [[mc-stella-ruins]] and [[mod-stella-tower]] use it.
- **Wither flag.** `mod-stella-rpg` finds `WitherState#hasWitherFlag` by name. The Wither boss reads the rpg share `mod-stella-rpg:mob-stat-set` and the equips share `mod-stella-equips-enchants:enchanted-book`.
- **Required by** [[mod-stella-tower]], [[mod-stella-learn]], [[mc-stella-villages]], and [[mod-stella-nether]].
- **Read by** [[mc-stella-ruins]] for container levels, threat levels, and `apply-level`.

## Source

https://github.com/stellarie/mc-stella-mods/tree/main/mod-stella-mobs

Verified against commit f78f9591 on main (2026-10-12).
