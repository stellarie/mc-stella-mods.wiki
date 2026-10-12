# Stella Endless Tower

Stella Endless Tower adds an endless tower of floors behind a crying obsidian portal. Each floor is built the first time anyone reaches it and kept for good. Tower mobs scale with the floor, elites appear every fifth floor, and bosses appear every tenth. Mobs drop runes that you set into gear. The mod also adds lost castles in the Overworld. Old saves do not carry over, so start a new world.

## At a glance

| Item | Value |
|---|---|
| Mod id | `mod-stella-tower` |
| Minecraft | 26.3 |
| Fabric Loader | 0.19.5 or newer |
| Fabric API | 0.161.0+26.3 |
| Java | 25 or newer |
| Required sibling mods | mod-stella-mobs |
| Optional sibling mods | mod-stella-rpg, mod-stella-spells |
| Dimension | `mod-stella-tower:endless_tower` |

## Features

### Entering the tower

- Build a frame of crying obsidian and light it with fire from any source. The portal is blue and animated. Obsidian frames still make nether portals.
- The portal leads to floor 1. When you enter, you get a Void Key unless you hold one or keep one in your ender chest. Use the Void Key inside the tower to return to the portal you entered by.
- Each floor has its own portal that leads up. Light it to reach the next floor.
- From outside, a portal takes you to the higher of two floors. One is the best Floor Key you hold. The other is the floor you last stood on. A new player starts at floor 1.

### Floors

- A floor is 64 by 64 blocks and 24 blocks high. It holds one to three stories joined by stairs or ramps.
- Walls, ceiling, lamps, and each floor's portal frame cannot be mined, blown up, or broken by a wither or the dragon. You can dig the room inside.
- Every fifth floor is a hall. Every other floor draws one of three archetypes and never repeats the archetype of the floor below:
  - **Labyrinth.** Two mazes stacked on top of each other.
  - **Great Hall.** A tall nave with pillars and a gallery. The portal is in the apse.
  - **Crystal Cavern.** Cave stories with amethyst clusters and stalagmites.
- Chorus fruit, endermen, and shulkers cannot teleport out of the room they are in.
- Floors are built ahead of you in the background. Lighting a portal outside starts floor 1. Arriving on a floor starts the one above.

### Mobs

- A floor with a player is kept stocked at four mobs a second, up to 36 tower mobs. Mobs start at least 12 blocks from every player and from the arrival spot.
- Floors 1 to 20 hold overworld hostiles only: zombie, skeleton, spider, creeper, husk, stray, cave spider, pillager, and vindicator.
- From floor 21, witches, blazes, wither skeletons, piglin brutes, magma cubes, hoglins, endermen, and endermites join.
- A tower mob has level `floor + 19`. Floor 1 mobs are level 20. Health follows mod-stella-mobs: `1 + 0.5 x level`. A floor 100 zombie has 1210 health and 22 armor.
- Armor rises by 1 for every 5 floors, up to 30. Speed rises 0.2% per floor, up to +50%.
- Each tower mob carries one of eight elements, shown in its name.
- An elite stands in front of the portal on every fifth floor. It has 3 times its floor's health and 1.5 times its damage.
- A boss stands beside it on every tenth floor. It has 10 times the health and 2 times the damage. A boss shows a health bar to players on its floor and drops a Floor Key for its floor. Keys are never spent.
- Each returns five minutes after it falls.
- **Safe zones.** Each floor's entrance and each boss floor's safe room keep mobs out. A player inside a zone draws no aggro.

### Element auras

Each tower mob's element has a small effect:

| Element | Effect |
|---|---|
| Ice | Slowness I within 4 blocks on players. |
| Dark | +1 armor per hit taken, up to 10. |
| Holy | Heals itself and hurt tower mobs within 6 blocks by 2% of max health every 40 ticks. |
| Fire | Sets its target on fire for 3 seconds. |
| Water | Pushes its target 0.4 blocks further away. |
| Wind | Lifts its target 0.3 blocks. |
| Void | Gives its target Darkness for 60 ticks. |
| Lightning | Runs 10% faster while it has a target. |

### Tower chests

A tower chest is an indestructible vanilla-looking chest. Hoppers and players can take items out. Each planned floor has at least 5 double chests. Elite and boss floors have a guaranteed one.

- A chest rolls 10 times. Each roll draws a category by weight, out of 10000:
  - Food 1800, potions 1400, scrolls 1400, Scroll of Return 600.
  - Enchanted book 900, spellbook 500, emerald 1100, misc 700.
  - Diamond 400, ancient debris 120, diamond gear 80, netherite gear 5.
  - Nothing 995.
- Books and gear are enchanted at table power 5 on floor 1, rising evenly to 30 at floor 50.
- A guaranteed chest holds one enchanted book and one Scroll of Return.
- The scroll, spellbook, and Scroll of Return rolls need mod-stella-spells. Without it, those rolls are rerolled.

### Runes

- Every tower mob drops a rune with chance 0.001. A rune holds one of eight elements and the floor it dropped on.
- An anvil sets a rune into a weapon or one armor piece for 64 emeralds.
- The floor sets a tier multiplier. Weapon hits multiply by it and armor divides tower mob blows by it.
- The effects read your stats from mod-stella-rpg. Without it, every stat is 0 and each effect stays at its floor.

| Element | Weapon | Full armor set |
|---|---|---|
| Fire | Hits stack Heat. The fifth stack combusts for STR x 2% of the hit. | Attackers burn 3 s and take VIT / 10% of their hit back. |
| Ice | Hits chill. +INT / 4% damage to slowed or frozen targets. | AGI / 10% chance (cap 40) to freeze an attacker for 1 s. |
| Water | Soaked targets take +LUK / 3% damage for 5 s. | Regenerate VIT / 20% of max health every 10 s. |
| Lightning | Every 4th hit chains to 2 mobs for DEX / 2% of the hit. | Each hit taken stores a charge (max 5). The next attack deals +DEX / 5% per charge. |
| Wind | +AGI / 3% damage to airborne targets. | AGI / 20% dodge chance (cap 30). |
| Void | Hits shred 2% of target armor, up to INT / 5%. | INT / 20% magic resistance (cap 30). |
| Holy | Heal VIT / 10% of damage dealt, double against undead. | VIT / 5% less damage from undead (cap 60). |
| Dark | +STR / 5% damage to targets below 30% health. | Attackers get Weakness I for LUK / 20 s (min 1 s). |

Each worn armor piece of an element adds a quarter of the full set value.

### Lost castles

Lost castles generate in the Overworld, about 24 chunks apart (at least 8), and stay 6 chunks away from villages. Each castle is a ruin of tower wall. Its seed picks one of five shapes: Castle, Keep, Maze ward, Flooded ruin, or Sunken crypt.

- The first time you come within 32 blocks, 3 to 6 tower mobs rise in the courtyard. They never rise again.
- The castle holds a crafting table, an anvil, a furnace, and at least four stocked chests. Each chest holds tower loot from a random floor up to 100.
- The castle portal leads to its own room. The room's level is the average XP level of the players online at the first entry. It holds 24 mobs and a boss. Nothing respawns.
- Every tower boss slain by a player drops `128 + 2 x level` emeralds, `4 to 8 + level / 20` diamonds, and one rune.

## Commands

None.

## Keybinds

None.

## Config

None. The mod writes no config file.

## Compatibility and bridges

- **mod-stella-mobs (required).** Tower mobs carry a mobs threat level and follow its health and damage path. See [[mod-stella-mobs]].
- **mod-stella-rpg.** Reads `mod-stella-rpg:health-scale` for tower mobs. Rune effects read rpg stats. See [[mod-stella-rpg]].
- **mod-stella-spells.** Tower chests find spell items by name. Runes read `mod-stella-spells:spellbooks`. See [[mod-stella-spells]].
- **mod-stella-equips-enchants.** Some uniques read `mod-stella-tower:tower_ghost`. See [[mod-stella-equips-enchants]].
- **mod-stella-nether.** Requires this mod. See [[mod-stella-nether]].

## Source

https://github.com/stellarie/mc-stella-mods/tree/main/mod-stella-tower

Verified against commit 2af8b6cb on main (2026-10-12).
