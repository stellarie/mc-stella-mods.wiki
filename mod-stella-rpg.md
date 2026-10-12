# Stella RPG

Stella RPG gives every player and every mob six stats. It adds point allocation, a new XP curve, dice damage, jobs, tombstones on death, a bag, a weapon slot, and a second hotbar. A health scale multiplies all health, so a player has 450 max health at level 1. The server holds all rules. The optional client part adds a stats screen and a health bar.

## At a glance

| Item | Value |
|---|---|
| Mod id | `mod-stella-rpg` |
| Minecraft | 26.3 |
| Fabric Loader | 0.19.5 or newer |
| Fabric API | 0.161.0+26.3 |
| Java | 25 or newer |
| Required sibling mods | None |
| Optional sibling mods | mod-stella-mobs, mod-stella-equips-enchants, mod-stella-spells, mod-stella-food, mod-stella-tower |
| Install on | Server. The client adds the stats screen, the HUD, and the weapon slot display. |

## Features

### Health scale

Every damage formula stays in vanilla units. The health scale K (default 15) multiplies health once, at the end. A zombie at threat 0 has 300 health. Healing is also multiplied by K.

### Stats and points

The six stats are STR, AGI, VIT, DEX, INT, and LUK.

- Total points are `12 + XP level`. One base value tops out at 1024.
- Respec costs 320 emeralds from your inventory. Emeralds in emerald bags count when mod-stella-equips-enchants is present.
- Every 10 full levels give 3 bonus points in every stat.
- A death keeps your XP level and drops no XP orbs.

### XP curve

The XP needed for the next level is `round(10 + 2.5 x L^1.5)`. It replaces the vanilla curve.

| Level | XP to next |
|---|---|
| 1 | 13 |
| 10 | 89 |
| 100 | 2,510 |
| 1000 | 79,067 |

### Player health

Max health before K is `(30 + 3 x (level - 1)) x (1 + VIT / 100) x job factor`.

| Job | Factor |
|---|---|
| Fighter | 1.3 |
| Priest | 1.1 |
| Archer | 1.0 |
| Mage | 0.85 |
| None | 1.0 |

- A level gain heals you fully and gives Speed II for 30 seconds.
- Every 100 ticks a living player below full health heals `max health x (0.005 + 0.0002 x VIT)`.
- Players in bed heal to full when the night is skipped.

### Stat effects

Each effect follows `max x s / (s + half)`, where `s` is the stat.

| Effect | Stat | Max | Half |
|---|---|---|---|
| Attack speed | AGI | 1.00 | 250 |
| Bow draw speed | AGI | 0.50 | 250 |
| Damage reduction | VIT | 0.60 | 300 |
| Cooldown reduction | INT + DEX | 0.50 | 400 |
| Crit chance | LUK | 0.50 | 300 |
| Crit damage taken reduction | LUK | 0.50 | 300 |

A critical hit multiplies damage by 1.5 by default and ignores all armor.

### Dice damage

STR sets the melee dice. DEX sets the projectile dice.

- The number of dice is `1 + floor(s / 25)`. The sides are `4 + floor(s / 100)`.
- A mob rolls the same dice and keeps half of the result by default.
- Each weapon adds its own die. A wooden sword adds 1d2. A netherite sword adds 1d8. Void gear adds 2d6.
- A bow rolls 1d4 and a crossbow 1d6.
- Material and refine level multiply the dice. Material factors run from 1.0 for wood to 2.0 for void.
- Strength adds 10% damage per level. Weakness removes 10% per level.

| Stat | Dice | Average |
|---|---|---|
| 0 to 24 | 1d4 | 2.5 |
| 25 | 2d4 | 5.0 |
| 50 | 3d4 | 7.5 |
| 100 | 5d5 | 15.0 |
| 250 | 11d6 | 38.5 |
| 1024 | 41d14 | 307.5 |

### Mob stats

Every mob has a stat set by its role. A mob stat is `round(base x (1 + mob_amplifier x threat))`, from 1 to 1024. The default `mob_amplifier` is 0.03. At threat 10 the factor is 1.3. At threat 50 it is 2.5.

| Role | STR | AGI | VIT | DEX | INT | LUK |
|---|---|---|---|---|---|---|
| melee | 12 | 6 | 12 | 3 | 1 | 3 |
| ranged | 4 | 10 | 5 | 12 | 2 | 10 |
| magic | 2 | 4 | 6 | 6 | 14 | 4 |

Without mod-stella-mobs, every mob has threat 0 and the melee role. A mob that hits a player whose level is below its threat deals 10% more damage for each full 10 levels of gap.

### Debuff resistance

A harmful timed effect is shortened by `E = VIT + 0.5 x STR`. The duration becomes `duration x (1 - 0.75 x E / (E + 100))`. The cut approaches 75% and never reaches it.

### Gear rolls and armor sets

- Weapons and armor roll random stat bonuses and affixes when crafted, looted, or dropped. A weapon gets 1, 2, or 3 roll slots with weights 50, 35, and 15. Each slot picks a stat 70% of the time and an affix 30% of the time.
- Tier ranges for a stat roll run from 1 to 2 (wood and leather) to 4 to 10 (netherite). Void gear rolls 6 to 12.
- A full armor set of one material gives a set bonus. Example: a full diamond set gives VIT +12 and STR +4.

### Jobs

From level 10 you choose one job. The choice is permanent.

| Job | Main stat (+2 per level) | Second stat (+1 per level) | Job item |
|---|---|---|---|
| Archer | DEX | AGI | Mechanical Bow |
| Fighter | STR | VIT | Knight Sword |
| Mage | INT | DEX | Witch Hat |
| Priest | VIT | INT | Priest Garbs |

- Each job item gains perks at refine levels +7, +10, +12, and +15.
- A boss trial comes at level 40, 70, 100, and every 30 levels after. Each trial adds +5 to the main stat and +1 to every other stat.
- mc-stella-villages hosts the job trainer and the trials.

### Weapon slot and hotbar

- The weapon slot is inventory slot 35. In quick bar mode it is the only item held in your main hand.
- In quick bar mode the keys 1 to 9 act on the item in that hotbar slot. A spellbook casts. A weapon swaps with the weapon slot. Armor swaps with the worn piece. Food is eaten at once. Other items are used on your target.
- The Inventory tab has a button that switches between quick bar mode and the vanilla hotbar. Quick bar mode is the default.
- You carry a second hotbar row of nine slots. A toggle at the hotbar row in the inventory screen swaps the rows.
- An Auto-pickup checkbox is on by default. When off, sneaking picks up items.

### Bag

The Bag tab opens 27 extra slots. A pickup goes into the bag only when your inventory has no room.

### Death

- With `keepInventory` off, a death places a tombstone block. It holds `min(n, 5 + random 0..3)` stacks, where `n` counts your non-empty stacks. You keep all other stacks.
- You get a Grave Compass when you respawn. It points to the tombstone.
- The owner can open the tombstone at any time. Other players can open it after 12000 ticks (10 minutes).
- Chat lists up to 6 hits from the last 10 seconds after you die.
- **Second Wind.** Once per 300 seconds, a hit that would kill you leaves you at 1 health with Resistance V for 2 seconds.
- A new player without a bonus chest gets one Beginner Sword (iron sword, 5 attack damage, 400 durability).

### Other rules

- Nausea makes an attack fail 70% of the time.
- Poison, Wither, and Regeneration deal or heal 3% of max health per tick. The minimum is 1 vanilla point.
- Environmental damage such as falls and fire scales with your max health.

### Client features

- **Stats tab.** A 256 by 200 pixel screen with the stat rows, a Status Point total, and the damage and defense lines. Add points with the plus buttons and confirm with Add Stats. Reset Stats needs two clicks within 5 seconds.
- **Health bar.** One 81 by 9 pixel bar replaces the hearts. A breath bar and a hunger bar replace the vanilla rows.
- **Tooltips.** Item tooltips show attack damage and max health multiplied by K.

## Commands

`/rpgstats` needs no permission.

| Command | Effect |
|---|---|
| `/rpgstats` | Prints your stats, unspent points, and dice. |
| `/rpgstats allocate <stat> <amount>` | Spends unspent points. Stat keys: `str`, `agi`, `vit`, `dex`, `int`, `luk`. |
| `/rpgstats respec` | Resets every base value for 320 emeralds. |
| `/rpgstats dmgcounter on\|off` | Turns a chat damage log on or off. |

## Keybinds

| Action | Default key | Notes |
|---|---|---|
| Ready Weapon (`key.mod-stella-rpg.ready_weapon`) | `R` | Selects the weapon slot again. |

In quick bar mode the number keys 1 to 9 act on their hotbar slots.

## Config

`config/mod-stella-rpg/stats.json` is written on the first server start. `/reload` reads it again.

| Key | Default | Meaning |
|---|---|---|
| `health_scale` | 15 | The health scale K, from 1 to 1000. It applies to entities when they load. |
| `mob_amplifier` | 0.03 | Mob stat growth per threat level. |
| `mob_dice_share` | 0.5 | The share of the dice a mob keeps. |
| `crit_multiplier` | 1.5 | Damage multiplier of a crit. |
| `xp_curve` | base, factor, exponent | The XP curve. |
| `dice` | 1, 4, 25, 100 | `base_count`, `base_sides`, `count_step`, `sides_step`. |
| `hp` | see README | Player max health and regeneration numbers. |
| `mob_stats` | see table above | Base stats by role. |
| `armor_sets` | see README | Item lists, per-piece stats, and set bonuses by material. |
| `weapon_rolls` | see README | Roll slots, affix chance, and ranges by tier. |
| `magic` | see README | Magic damage, resistance, and penetration numbers. |

Curve keys such as `attack_speed` and `damage_reduction` hold `{ "max": ..., "half": ... }`. A bad value logs an error and uses its default.

A dedicated server with a custom `stats.json` shows the default curves on the client.

## Compatibility and bridges

All links are optional.

- **mod-stella-mobs.** Reads a mob's threat and role by reflection from `com.stella.mobs.RpgFacts`. See [[mod-stella-mobs]].
- **mod-stella-equips-enchants.** Reads `mod-stella-equips-enchants:emerald-count`. Equips reads the health scale and the bag. Enchantments grant stats. See [[mod-stella-equips-enchants]].
- **mod-stella-spells.** Spells reads `RpgSpells` and `RpgSkills` for MATK, cooldowns, and durations. See [[mod-stella-spells]].
- **mod-stella-food.** Food effects grant stats. `surefooted` gives STR +20, `deep_breath` VIT +20, `light_step` AGI +20, `current_rider` DEX +20, `ember_skin` INT +20, `second_wind` LUK +20. See [[mod-stella-food]].
- **mod-stella-tower.** Tower mobs read the health scale. Void gear rolls by item id. See [[mod-stella-tower]].
- **mod-stella-nether.** The Blaze Sovereign reads the health scale. See [[mod-stella-nether]].
- **mc-stella-villages.** Reads `mod-stella-rpg:jobs`, `outgoing-damage`, and `mob-stat-grow`. See [[mc-stella-villages]].
- **Published values.** `health-scale`, `bag-view`, `outgoing-damage`, `xp-curve`, `jobs`, and `mob-stat-grow`.

## Source

https://github.com/stellarie/mc-stella-mods/tree/main/mod-stella-rpg

Verified against commit 2af8b6cb on main (2026-10-12).
