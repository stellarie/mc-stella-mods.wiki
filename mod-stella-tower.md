# Stella Endless Tower

Stella Endless Tower adds an endless tower of floors behind a crying obsidian portal. Each floor is a themed biome room, built the first time anyone reaches it and kept for good. Tower mobs scale with the floor. Elites appear every fifth floor and bosses every tenth. Mobs drop runes that you set into gear. A wandering ghost merchant sells goods. The mod also adds lost castles in the Overworld and a ruined colosseum with two Tower Guardians. Old saves do not carry over, so start a new world.

## At a glance

| Item | Value |
|---|---|
| Mod id | `mod-stella-tower` |
| Minecraft | 26.3 |
| Fabric Loader | 0.19.5 or newer |
| Fabric API | 0.161.0+26.3 |
| Java | 25 or newer |
| Required sibling mods | mod-stella-mobs |
| Optional sibling mods | mod-stella-rpg, mod-stella-spells, mod-stella-equips-enchants, mod-stella-nether |
| Dimension | `mod-stella-tower:endless_tower` |
| Required by | mod-stella-nether |

## Features

### Entering the tower

- Build a frame of crying obsidian and light it with fire from any source. The portal is blue and animated. Obsidian frames still make nether portals.
- A world also builds one ruined colosseum, once, 96 to 256 blocks from its spawn. It holds a lit portal to the tower.
- When you enter, you get a Void Key unless you hold one or keep one in your ender chest. The Void Key works anywhere. It returns you to the entry you used last, or to the world spawn.
- Each floor has a portal that leads up. Every floor above the first also has a back portal that leads down to the foot of the exit stair of the floor below.
- A portal from outside leads to the higher of two floors. One is the best Floor Key you hold. The other is the highest floor you have stood on. A new player starts at floor 1.
- A Floor Key works anywhere. Using it takes you to its floor. Keys are never spent.

### Biome floors

A floor is a room 32 blocks high. The footprint is 64 by 64 blocks or one of four larger shapes. These are 64 by 96, 96 by 96, 96 by 128, and 128 by 128. Floors 1 to 4 are 64 by 64. From floor 5 the share of larger shapes grows by 2 in 100 per floor, up to 65 in 100. Boss floors, the great hall, and the destroyed castle stay 64 by 64.

- Every floor is built from one of 13 layouts. Twelve are biomes. The 13th is the great hall on every floor that is a multiple of ten. Each biome comes about as often as another. A biome does not return within two floors.
- No floor shows a sky. Open biomes have open ground under a solid stone roof. Closed biomes use the tower wall as a roof.
- Walls, roofs, lamps, and portals cannot be mined, blown up, or broken by a wither or the dragon. You can dig the ground.
- Floor 1 has a safe zone around the arrival with a crafting table, a furnace, and an anvil. Every 10th floor (Great Hall) also has a closed entrance safe zone.
- Each floor has hills, cover such as ruined towers and walls, props, and a light over every spot you can reach. Eight walled nooks hold double chests.
- Large open floors may draw a walled town, a canyon, or a fortress yard.

| Biome | Roof | Features |
|---|---|---|
| Rainy forest | Open | Streams, tall trees, a ruined shrine, camps. |
| Destroyed village | Open | Roads, ruined houses, wells, farms. |
| Destroyed castle | Open | A curtain wall, four towers, a keep, ruined halls. |
| Adventurers' graveyard | Open | Fenced grave plots, tombs, a chapel. |
| Scorched battlefield | Open | Craters, trenches, siege wrecks. |
| Jungle | Open | Giant trees, thickets, ponds, overgrown temples. |
| Mistbound marsh | Open | Water over a third of the ground, a boardwalk, fog. |
| Basalt deltas | Closed | Lava lakes, magma, basalt columns. |
| Eternal snowstorm | Open | Drifts, powder snow, ice. Frost builds up in the open. |
| Desert storm | Open | Dunes, cacti, an oasis. A gust slows you in the open. |
| Amethyst cave | Closed | Tuff caves, geodes, stalagmites. |
| Sunken catacombs | Closed | Rooms, halls, flooded rooms. |
| Great hall | Closed | A vault, pillars, pews, galleries. |

### Mobs

- A floor with a player is kept stocked. A base-size floor holds up to 72 tower mobs and gains up to 8 in each round of spawning, every 20 ticks. Larger floors hold more, in step with their area.
- Mobs start at least 12 blocks from every player.
- Floors 1 to 20 hold overworld hostiles only: zombie, skeleton, spider, creeper, husk, stray, cave spider, pillager, and vindicator.
- From floor 21, witches, blazes, wither skeletons, piglin brutes, magma cubes, hoglins, endermen, breezes, and shulkers join. Each biome raises its own kinds.
- Mob level: floor 1 is level 50. Each floor adds one level. Each tenth floor adds 10 more. Each fiftieth floor adds 50 instead of 10.
- Health follows mod-stella-mobs: `1 + 0.5 x level`. Armor rises by 1 for every 5 floors, up to 30. Speed rises 0.2% per floor, up to +50%.
- Each tower mob carries one of eight elements, shown in its name.
- An elite stands in front of the portal on every fifth floor. It has 3 times its floor's health and 1.5 times its damage. A boss stands beside it on every tenth floor. It has 10 times the health and 2 times the damage. A boss shows a health bar and drops a Floor Key. Each returns five minutes after it falls.
- Every 50th floor's boss is the Blaze Sovereign of mod-stella-nether. Without that mod, an Ember Tyrant rises instead. It is a blaze three times the size.
- A tower mob never takes another tower mob for a target.
- **Tower phantom.** From floor 5, open floors with room draw one or two phantoms ridden by skeleton archers in 15 of 100 cases. They hold 10 to 14 blocks over you and never dive.
- **Safe zone.** On floor 1 and every 10th floor (Great Hall), mobs stay out of the arrival zone and do not target a player inside it.
- **Boss floors.** `THORNS` reflection is disabled on boss floors.
- **Floor-X5 Wardens.** Once defeated in the level 45 Promotion Trial, Aurelius and/or Vespera randomly appear on Floors 5, 15, 25, and every 10th floor after. Each drops their guaranteed offhand relic, 48 to 80 Emeralds, 3 to 5 random Tower Runes, and has a 35% chance to drop a Tier-2 book on Floor 25+.

### Rewards on a floor

- **Floor clear.** Kill the last hostile tower mob of a floor while you stand on it. A chime plays and a bonus chest appears near the exit stair. The chest rolls the floor's chest loot `10 + 8 + floor / 10` times. The last term is capped at 6.
- **Milestone.** The first time you stand on a floor that is a multiple of 10, fireworks burst and a chest appears beside the arrival. It holds a rune, a Floor Key for that floor, and the bonus rolls.
- **Boss rewards.** Every tower boss slain by a player drops `128 + 2 x level` emeralds, `4 to 8 + level / 20` diamonds, and one rune.

### Ghosts and the ghost merchant

- **Ghost packs and squads.** A floor with a player may raise a pack of 3 ghosts. It may also raise a squad of 3 to 5 ghost illagers: vindicators, pillagers, evokers, and witches. Ghosts are on your side. They never target a player. They hunt the tower's hostile mobs, and those mobs hunt them. They drop nothing.
- **The merchant.** When you come onto a floor, there is a 10% chance a wandering ghost merchant appears 2 blocks from the entrance. It cannot be killed. Within 8 blocks of it, no mob targets a player and no mob is raised. It sells only in the tower.
- The merchant offers 5 or 6 goods at a time, paid in emeralds. Emerald bags count when mod-stella-equips-enchants is present.

| Good | Price | What it is |
|---|---|---|
| Perfect Invisibility Potion | 32 | Hides you from every mob, undead included, for a minute. An attack lifts it. |
| Soul Tonic | 24 | Full heal and Regeneration III for 30 seconds. |
| Phantom Arrows (32) | 16 | A spectral arrow that pierces 2. |
| Ghost Lantern | 64 | Full light. Invisible mobs within 16 blocks glow. |
| Arcane Shortsword | 96 | Every hit deals 1 damage. 100 MATK, +5 per refine. |
| Arcane Bow | 96 | Needs no arrows. Every hit deals 1 damage. 100 MATK, +5 per refine. |
| Tower Rune | 64 | A rune of a random element. |
| Floor Key | 48 | A key to a floor 1 to 5 above your best floor. |
| Ectoplasm Charm | 128 | Cheats death once. 10 minutes to recover. |
| Tower Whetstone | 192 | The next refine cannot fail. |
| Shield Generator | 192 | The block from mod-stella-mobs. |
| Merchant weapons | 640 each | Six weapons from mod-stella-equips-enchants, in stock only with that mod. |
| Tower-Exclusive Tier-2 Weapons | 3,000 each | *Sovereign's Worldbreaker*, *Astral Singularity Staff*, *Seraphim's Dawnblade*, and *Eclipse Railbow*. |
| Calamity Bell | 6,000 | Summons a random boss (excluding Ender Dragon) at Lv. `max(100, highestPlayerLevel + 20)` plus a bonus Tower Rune. |

### Colosseum and Tower Guardians

The colosseum is a ruined arena with a platform, stair seats, a ring wall, and the offering chest.

- Two Tower Guardians stand in the arena: a skeleton rider with a netherite sword, and a skeleton archer who holds the Rudra Bow. Both are level 50 and twice the normal size.
- A guardian takes only players inside the arena. It attacks with blinks, a fire cone, a ground slam, an arrow volley, and burning arrows.
- The melee guardian drops the Bone Shield. The archer drops the Skeleton Crown. Both items come from mod-stella-equips-enchants.
- Put 128 bones in the offering chest while no guardian lives to raise both again.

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

A tower chest is an indestructible vanilla-looking chest. Hoppers and players can take items out.

- A chest rolls 10 times. Each roll draws a category by weight, out of 10000:
  - Food 1800, potions 1400, scrolls 1400, Scroll of Return 600.
  - Enchanted book 900, spellbook 500, emerald 1100, misc 700.
  - Diamond 400, ancient debris 120, diamond gear 80, netherite gear 5.
  - Nothing 995.
- Books and gear are enchanted at table power 5 on floor 1, rising evenly to 30 at floor 50.
- A guaranteed chest holds one enchanted book and one Scroll of Return.
- The scroll, spellbook, and Scroll of Return rolls need mod-stella-spells. Without it, those rolls are rerolled.
- From Floor 20 onward, tower chests and bosses can drop exclusive Tier-2 spell and skill books.

### Runes

- Every tower mob drops a rune with chance 0.001. A rune holds one of eight elements and the floor it dropped on.
- An anvil sets a rune into a weapon, staff, or one armor piece for 64 emeralds.
- A weapon or staff holds one rune per element. A rune of an element already set replaces it only if its floor is higher. An equal or lower floor changes nothing.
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

Lost castles generate in the Overworld, about 24 chunks apart (at least 8), and stay 6 chunks away from villages. Each castle is an octagon of three storeys over a 3 by 3 lattice of rooms.

- Each storey is an abandoned base. Each room has one theme, such as bedroom, smithy, larder, study, barracks, chapel, crypt, or armory.
- The castle's seed picks one of five environments: Castle, Keep, Maze ward, Flooded ruin, or Sunken crypt. They differ in stone and in one mob added to the spawner lists.
- Turrets hold spawners that wake when you are within 10 blocks. Break a turret to stop its spawner.
- The first time you come within 32 blocks, 3 to 6 tower mobs rise in the courtyard. They never rise again.
- The castle holds 8 chest blocks. Each holds 15 rolls of tower loot from a random floor up to 100.
- The blue portal on the top storey leads to its own room. The room's level is the average XP level of the players online at the first entry. It holds 24 mobs and a boss. Nothing respawns.

## Commands

None.

## Keybinds

None.

## Config

None. The mod writes no config file.

## Compatibility and bridges

- **mod-stella-mobs (required).** Tower mobs carry a mobs threat level and follow its health and damage path. The tower uses `mod-stella-mobs:apply-level` for the guardians. See [[mod-stella-mobs]].
- **mod-stella-nether.** Requires this mod. The tower asks `mod-stella-nether:sovereign-factory` for the Blaze Sovereign boss of every 50th floor. See [[mod-stella-nether]].
- **mod-stella-rpg.** Reads `mod-stella-rpg:health-scale` for tower mobs. Rune effects read rpg stats. The guardians get stats through `mod-stella-rpg:mob-stat-set`. See [[mod-stella-rpg]].
- **mod-stella-spells.** Tower chests find spell items by name. Runes read `mod-stella-spells:spellbooks`. The archer guardian can call a falcon. See [[mod-stella-spells]].
- **mod-stella-equips-enchants.** The tower drops the Bone Shield and Skeleton Crown, sells the merchant weapons, and pays through its emerald purse. Some uniques read `mod-stella-tower:tower_ghost`. The Tower Whetstone uses its refine station. See [[mod-stella-equips-enchants]].

## Source

https://github.com/stellarie/mc-stella-mods/tree/main/mod-stella-tower

Verified against commit f78f9591 on main (2026-10-12).

See also: [[Mining]] for rune shards and the ore sale.
