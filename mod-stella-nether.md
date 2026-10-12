# Stella Nether Raid

Stella Nether Raid adds an instanced nether raid. At a nether portal you choose the normal nether or the raid nether. One player hosts a shared raid in normal or hard mode. The raid ends with the Blaze Sovereign boss. The mod also seals the stronghold portal behind a chest and adds two Blaze Core enchantments.

## At a glance

| Item | Value |
|---|---|
| Mod id | `mod-stella-nether` |
| Minecraft | 26.3 |
| Fabric Loader | 0.19.5 or newer |
| Fabric API | 0.161.0+26.3 |
| Java | 25 or newer |
| Required sibling mods | mod-stella-mobs, mod-stella-equips-enchants, mod-stella-spells, mc-stella-villages, mod-stella-tower, mod-stella-food |
| Optional sibling mods | mod-stella-rpg |
| Dimension | `mod-stella-nether:raid` |
| Install on | Server and clients. The portal window and the blue Sovereign need the client part. |

## Features

### Choosing the raid

- Step into an overworld nether portal. A client with the mod opens a window with three stacked options: Normal nether, Host raid: normal, and Host raid: hard. A client without the mod gets a chat prompt with clickable choices.
- The window opens as soon as you step in. Escape sets you down 2 blocks from the portal. A click sends you through at once.
- A choice covers one crossing and lapses after 600 ticks (30 seconds).
- Only a nether portal in obsidian opens the window. The tower portal, in crying obsidian, does not.
- Mobs and other entities always cross to the normal nether. A rider decides for the mount.

### The shared raid

- The raid nether is one shared instance. While no raid is open, the first player through opens it, hosts it, and sets the mode. A later player sees a Join the raid choice.
- A run opens 48 blocks from the start of a fortress, toward the nearby bastion. The arrival is within 64 blocks of the fortress start.
- Inside the raid, every nether portal leads back beside the portal you came in by. Scrolls of Return work unchanged.
- Each player inside holds one random boon, such as speed, haste, strength, regeneration, or night vision. Leaving takes it away.
- In hard mode, every hostile mob that loads holds two boons.
- Once no player has stood in the raid for 100 ticks (5 seconds), the raid resets. Dying, a Scroll of Return, a portal, and logging out all count as leaving. Loose items in the old run are lost.
- If you log back in inside the raid nether, you return to the overworld portal you came in by.
- **Enrage.** At 30 minutes (36000 ticks) every hostile mob gains endless Speed II and Strength II and 64 more blocks of follow range. The enrage lasts until the raid resets.
- **Loot.** Every loot table rolled in the raid nether gives 1.15 times in normal mode and 1.5 times in hard mode.

### Raid mobs

- A raid enemy takes its level once, at its first load. The level is the larger of two numbers. One is 35 in normal mode or 45 in hard mode. The other is the best XP level of a player in the raid dimension. The mobs mod then scales its health and damage as anywhere else. A zombified piglin at level 35 has 370 health.
- Every 2 seconds, each player in the raid is tried for a spawn 16 to 40 blocks away. A blaze rises from the nearest lava. In hard mode, a wither skeleton also appears on solid ground. Each kind stops at 8 within 64 blocks of the player.
- Raid mobs cast spells from mod-stella-spells. The wither skeleton casts Ember Brand and Battle Hymn. The piglin brute casts Flame Ring and Stoneguard. The ghast casts Time Lock and Mending Word.
- Any mob slain in the raid leaves a Scroll of Return 1% of the time.
- Every blaze except the Sovereign keeps low and keeps its distance: it closes in beyond 10 blocks and backs away within 5. This applies wherever the mod is installed.

### The Blaze Sovereign

The Sovereign rises once per run. It rises the first time a player comes within 96 blocks of the run's fortress. It rises again only in a new run.

- Its level is the raid mob level plus 10. That is 45 in normal and 55 in hard with a level 0 player.
- Its health is 300 times the mobs mod's health multiplier at its level. Level 60 gives 9,300.
- It stands three times a blaze's size. Every hit it lands sets the target on fire for 5 seconds.
- A blue boss bar shows to raid players within 96 blocks. The client draws the Sovereign in soul-fire blue. Its fireballs are blue Soul Fire Charges.
- Its normal attack is a burst of five blue fireballs every 5 seconds.
- **The charge.** A player within 96 blocks but farther than 20 is charged through walls until the Sovereign is within 10 blocks. A volley of nine blue fireballs follows. It charges again 10 seconds after each volley.
- It breaks the blocks it moves into. If it is shut in and suffocating, it bursts out with an explosion of power 4.

Six specials rotate. The first comes 3 seconds after it first faces a target. Each next one follows 8 seconds after the last ends.

| Special | What it does |
|---|---|
| Flame Spiral | For 5 seconds, a ring of eight fireballs every quarter second. |
| Brood | Five ordinary blazes rise around it and take its target. |
| Dive | It rises 8 blocks and dives onto its target. Everything in a 12 by 12 area burns for 8 seconds. |
| Vortex | It channels 15 seconds behind a shield worth 8% of its health. Break the shield and it is staggered for 8 seconds. Leave it whole and it bursts, breaking blocks within 16 blocks and throwing everyone back. |
| Charged Wave | A ring spreads out to 16 blocks. It hits each creature once, pushes it, and stuns it. |
| Soul Nova | Eighteen slow blue flames drift out, burst, and throw back whatever stands within 3 blocks. |

A stun is 3 seconds of Slowness VII, Mining Fatigue III, and Weakness II.

### Drops

- A slain Sovereign always drops a **Blaze Core**. It drops a **Flame Mantle** with a 5% chance. It also leaves Scrolls of Return, one per player in the raid plus two.
- The **Flame Mantle** is a chestplate with netherite protection (8 armor, 3 toughness). Worn, it heals you 1 extra health every 2 seconds, sets whoever strikes you alight for 4 seconds, and removes 80% of fire damage. Repair it with Blaze Cores.

### The sealed chest and the stronghold

- Every stronghold's portal room holds one **Sealed Chest**. It is black, unbreakable, and immune to blasts.
- After the eyes are in the frame, the portal stays shut until a Blaze Core sits in the chest. Use one Blaze Core on the chest to open the portal at once. The core is spent and the portal stays open.
- A stronghold generated before this mod has no chest. Completing its frame raises one.

### Blaze Core enchantments

Put a weapon or armor piece on the left of an anvil and a Blaze Core on the right. The cost is the core and 10 levels. These come from neither the enchanting table nor loot.

- **Overclock** (weapons). Each hit on the same enemy strikes 10% harder than the first, up to +100% at the eleventh hit. A hit on another enemy starts over.
- **Magma Armor** (armor). Every hit taken is lessened by what the armor has built. It builds 1% more per hit, up to 30%. After 5 seconds untouched, it cools 2% a second.

## Commands

| Command | Permission | Effect |
|---|---|---|
| `/stellanether portal normal` | None | Choose the normal nether for your next crossing. |
| `/stellanether portal raid` | None | Choose the raid nether in normal mode. |
| `/stellanether portal raid normal` | None | Same as above. |
| `/stellanether portal raid hard` | None | Choose the raid nether in hard mode. |
| `/stellanether sovereign summon` | Level 2 (game master) | Raises a Blaze Sovereign where you run it. The README says it works in the raid nether only. |

## Keybinds

None.

## Config

None. The mod writes no config file.

## Compatibility and bridges

- **Required mods.** The mod declares mod-stella-mobs, mod-stella-equips-enchants, mod-stella-spells, mc-stella-villages, mod-stella-tower, and mod-stella-food as required.
- **mod-stella-mobs.** Raid mobs and the Sovereign use its level and health path. See [[mod-stella-mobs]].
- **mod-stella-spells.** Raid casters use its spells. It supplies the Scroll of Return. See [[mod-stella-spells]].
- **mod-stella-rpg.** Optional. The Sovereign reads `mod-stella-rpg:health-scale`. See [[mod-stella-rpg]].
- **mod-stella-equips-enchants.** Reads `mod-stella-nether:sovereign` so the Sovereign counts as a boss for unique drops. See [[mod-stella-equips-enchants]].
- **mod-stella-tower, mc-stella-villages, and mod-stella-food.** Declared as required. See [[mod-stella-tower]], [[mc-stella-villages]], and [[mod-stella-food]].

## Source

https://github.com/stellarie/mc-stella-mods/tree/main/mod-stella-nether

Verified against commit 2af8b6cb on main (2026-10-12).
