# Stella Mobs

Stella Mobs changes how mobs fight. Each mob rolls a level once when it spawns and keeps it. The level sets health, damage, armor piercing, and the XP a kill pays. The mod also adds elites and bosses, gear, bursts of arrows, shield guards, stances, ambushes, a Blood Moon, and four slime mobs. Most rules run on the server.

## At a glance

| Item | Value |
|---|---|
| Mod id | `mod-stella-mobs` |
| Minecraft | 26.3 |
| Fabric Loader | 0.19.5 or newer |
| Fabric API | 0.161.0+26.3 |
| Java | 25 or newer |
| Required sibling mods | None |
| Optional sibling mods | mod-stella-rpg (reads mob threat and role), mod-stella-equips-enchants (readout, loot, uniques) |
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

## Commands

None.

## Keybinds

None.

## Compatibility and bridges

- **Opt-out tags.** An entity with the tag `mod-stella-mobs.no_spawn_roll` takes none of the spawn-time changes. An entity with `mod-stella-mobs.no_behavior` gets none of this mod's combat goals. Another mod uses these tags for mobs it owns.
- **mod-stella-rpg.** The rpg mod reads the class `com.stella.mobs.RpgFacts` by reflection to get a mob's threat and role. See [[mod-stella-rpg]].
- **Shared values.** The mod publishes `mod-stella-mobs:threat-level`, `container-level`, `mob-rank`, and `readout-rank` through the Fabric object share. See [[mod-stella-equips-enchants]] for a reader.
- **Required by** [[mod-stella-tower]], [[mod-stella-learn]], [[mc-stella-villages]], and [[mod-stella-nether]].
- **Read by** [[mc-stella-ruins]] for container and threat levels.

## Source

https://github.com/stellarie/mc-stella-mods/tree/main/mod-stella-mobs

Verified against commit 2af8b6cb on main (2026-10-12).
