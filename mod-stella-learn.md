# Stella Learning Mobs

Stella Learning Mobs makes mobs learn how each player fights. The mod counts a player's blocks, sword hits, arrow hits, and retreats. Mobs then counter the habits they see and call each other for help. It runs on the server. Players need no client jar.

## At a glance

| Item | Value |
|---|---|
| Mod id | `mod-stella-learn` |
| Minecraft | 26.3 |
| Fabric Loader | 0.19.5 or newer |
| Fabric API | 0.161.0+26.3 |
| Java | 25 or newer |
| Required sibling mods | mod-stella-mobs |
| Suggested sibling mods | mod-stella-spells |
| Install on | Server only. |

## Features

### A profile per player

Each fight adds to counters saved on the player: blocked blows, sword hits, arrow hits, and retreats. Each counter halves every 6000 ticks (5 minutes). Mobs forget old habits.

### Counters

- **Archers keep their distance from a rusher.** A ranged mob pushes its near band out by up to 6 blocks. This happens against a player with 8 recent sword hits.
- **Mobs wait out a turtle.** This happens against a player with 5 recent blocks. A melee mob holds its swing and a ranged mob holds its fire while the shield is up. The wait lasts up to 100 ticks, then the mob rests 40 ticks.
- **Melee mobs take cover from a shooter.** This happens against a player with 6 recent arrow hits. A melee mob in the shooter's sight walks to a spot out of sight, more than 6 blocks off.
- **Mobs gather outside a chokepoint.** Against a player with 4 recent retreats, a melee mob waits at a staging point before a one-block gap. It waits until 3 monsters have gathered or 200 ticks have passed, then goes in.
- **Mobs read how a player moves.** Every 5 ticks the mod samples the player's movement. A player who circles one way gets flankers on that side. A player who charges meets a tighter ring. A player who kites is met where they will be, 12 ticks ahead. A player who jumps then swings makes a melee mob step back.

### Mobs learn per player

Where a mob has more than one sensible answer, it picks one from what worked against this player. This is an epsilon-greedy bandit. An untried tactic is tried first. Then the best known tactic wins, with a chance to explore that shrinks from 0.3 to a floor of 0.05.

The reward is the hit points the mob dealt minus the hit points it took over the next 30 ticks, minus 10 if it died.

| Situation | Tactics |
|---|---|
| The player swings within 4.5 blocks | `SHIELD`, `BACK_OFF`, `TRADE` |
| The player's arrow is flying at the mob | `EVADE`, `SHIELD`, `TANK` |
| A ranged mob has just shot | `HIDE`, `HOLD` |

A mob in the `FIGHT` or `PURSUE` stance from mod-stella-mobs is not offered `SHIELD` or `BACK_OFF`.

### Callouts

A monster hurt by a player calls. Every monster within 24 blocks of the player is asked. Each one decides for itself. At most 4 accept. A caller rests 100 ticks between calls.

| The caller | It asks for | Who can answer |
|---|---|---|
| Below half health | A heal (6 hit points) | A witch, or a mob with a support spell within 6 blocks. |
| Facing a turtle | A slowness debuff on the player | A witch, a spellcasting illager, or a mob with a striking spell, within 16 blocks. |
| Facing a rusher | A strength buff | A witch, a spellcasting illager, or a mob with a support spell. |
| Otherwise | A rally: stand on a flank, 6 blocks to one side of the player | Any monster. |

Survival goals outrank any request. A mob in the `RETREAT` stance declines.

When a monster calls, a burst of colored dust rises over its head. A beam runs to each mob that accepted. Players within 48 blocks see it. The `callout_fx` setting switches it off.

### Not built yet

The kite and heal counters, chokepoints wider than one block, and a machine-learning phase are not built.

## Commands

| Command | Effect |
|---|---|
| `/stellalearn profile` | Prints your counters, one per line. |

## Keybinds

None.

## Config

`config/mod-stella-learn/learn.json` is written on first start. An entry that is not a positive number is logged and skipped. A broken file gives every default. A file from an older build gains new keys only when you add them by hand.

| Key | Default | Meaning |
|---|---|---|
| `callout_radius` | 24.0 | Blocks from the player within which mobs are asked. |
| `max_responders` | 4 | Mobs that may accept one call. |
| `callout_cooldown_ticks` | 100 | Rest between two calls from one caller. |
| `profile_half_life_ticks` | 6000 | Ticks for a counter to halve. |
| `rush_band_gain` / `rush_saturation` | 6.0 / 8.0 | Blocks the near band grows by, and the sword hits that count as a full rusher. |
| `shield_saturation` / `shield_threshold` | 5.0 / 0.5 | Blocks that count as a full turtle, and the share at which mobs start waiting. |
| `shield_patience_ticks` / `shield_rest_ticks` | 100 / 40 | How long a mob waits out one shield, and how long it rests. |
| `ranged_saturation` / `cover_threshold` | 6.0 / 0.5 | Arrow hits that count as a full shooter, and the share at which mobs take cover. |
| `retreat_saturation` / `choke_threshold` | 4.0 / 0.5 | Retreats that count as a full retreater, and the share at which mobs stop entering a gap alone. |
| `choke_group` / `choke_patience_ticks` / `choke_rest_ticks` | 3 / 200 / 40 | Mobs that must gather, how long one waits, and its rest after any other stop. |
| `callout_fx` | true | Whether a call plays its particles and sound. |
| `behavior_log` / `log_summary_ticks` | true / 600 | Whether `[BEHAVIOR]` lines are written, and the ticks between two summary lines. |

The file holds more keys for cover, movement, and learning. The mod README lists all of them.

## Compatibility and bridges

- **mod-stella-mobs (required).** The mod uses its stances, bands, and ambush goals. See [[mod-stella-mobs]].
- **mod-stella-spells (suggested).** Some callout answers come from mobs that carry spells. The code checks whether mod-stella-spells is loaded. See [[mod-stella-spells]].

## Source

https://github.com/stellarie/mc-stella-mods/tree/main/mod-stella-learn

Verified against commit 2af8b6cb on main (2026-10-12).
