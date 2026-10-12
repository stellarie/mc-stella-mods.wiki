# Stella Nether Raid

Stella Nether Raid adds an instanced nether raid. A Blaze Guardian stands beside the nether side of every nether portal. Use it to host or join a raid in normal or hard mode. The raid ends with the Blaze Sovereign boss. The mod also seals the stronghold portal behind a chest and adds two Blaze Core enchantments.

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
| Entity | `mod-stella-nether:blaze_guardian` |
| Dimension | `mod-stella-nether:raid` |
| Install on | Server and clients. The mod registers an entity type, so a client needs the mod to join. The guardian window and the blue Sovereign need the client part. |

## Features

### The Blaze Guardian

A nether portal sends you to the normal nether, as in vanilla. It asks nothing. The guardian leads into the raid.

- You arrive in the normal nether with a nether portal within 8 blocks. Then a guardian stands 2 to 3 blocks past the end of that portal, looking at it. A portal with a guardian within 24 blocks gets no second one.
- The guardian is a green blaze at 1.4 times the size, with a green outline and green dust around it. It never moves, cannot be pushed, and takes no damage except from the kill command and the void.
- No natural hostile spawn passes within 16 blocks of a guardian.
- Use the guardian to open a window with two raids, Normal and Hard. Each shows its level and whether a click hosts or joins. A Cancel button closes the window.
- A pick works only for a window the server opened, and for a guardian within 8 blocks of you.

### The shared raids

- The normal raid and the hard raid each keep their own state, run, site, hall, portal out, and Sovereign. Both can run at once.
- A pick hosts the raid of that mode when none runs, and joins it when one does.
- A run opens 48 blocks from the start of a fortress, toward the nearby bastion. The arrival is within 64 blocks of the fortress start.
- Inside the raid, every nether portal leads out to the guardian you used. Logging back in inside the raid and dying in the raid lead there too. With no guardian recorded, you go to your respawn point.
- Each player inside holds one random boon, such as speed, haste, strength, regeneration, or night vision. Leaving takes it away.
- In hard mode, every hostile mob that loads holds two boons.
- Once no player has stood in the raid for 100 ticks (5 seconds), that raid resets. Dying, a Scroll of Return, a portal, and logging out all count as leaving. Loose items in the old run are lost.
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
- It breaks blocks only in its charge, and when it is shut in and suffocating. Then it bursts out with an explosion of power 4. Its dive and its vortex blast break no block and set no ground fire.
- **Hits in halves.** Every hit it lands is struck as two halves of one size. A physical half goes first. A fire half follows. Fire Resistance, Fire Protection, and the Flame Mantle meet the fire half only. A player with Fire Resistance still takes the physical half.


Six specials rotate. The first comes 3 seconds after it first faces a target. Each next one follows 8 seconds after the last ends.

| Special | What it does |
|---|---|
| Flame Spiral | For 5 seconds, a ring of eight fireballs every quarter second. |
| Brood | Five ordinary blazes rise around it and take its target. |
| Dive | It rises 8 blocks and dives onto its target. Everything alive in a 12 by 12 area takes damage and burns for 8 seconds. |
| Vortex | It channels 15 seconds behind a shield worth 8% of its health. Break the shield and it is staggered for 8 seconds. Leave it whole and it bursts, throwing everyone within 16 blocks back. |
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
| `/stellanether sovereign summon` | Level 2 (game master) | Raises a Blaze Sovereign where you run it. The README says it works in the raid nether only. |

The old `/stellanether portal` commands are gone.

## Keybinds

None.

## Config

None. The mod writes no config file.

## Compatibility and bridges

- **Required mods.** The mod declares mod-stella-mobs, mod-stella-equips-enchants, mod-stella-spells, mc-stella-villages, mod-stella-tower, and mod-stella-food as required.
- **mod-stella-mobs.** Raid mobs and the Sovereign use its level and health path. The Sovereign does not use the mobs mod's blaze split. See [[mod-stella-mobs]].
- **mod-stella-spells.** Raid casters use its spells. It supplies the Scroll of Return. See [[mod-stella-spells]].
- **mod-stella-rpg.** Optional. The Sovereign reads `mod-stella-rpg:health-scale`. See [[mod-stella-rpg]].
- **mod-stella-equips-enchants.** Reads `mod-stella-nether:sovereign` so the Sovereign counts as a boss for unique drops. See [[mod-stella-equips-enchants]].
- **mod-stella-tower.** Declared as required. The nether mod publishes `mod-stella-nether:sovereign-factory`, which the tower uses for the boss of every 50th floor. See [[mod-stella-tower]].
- **mc-stella-villages and mod-stella-food.** Declared as required. See [[mc-stella-villages]] and [[mod-stella-food]].

## Source

https://github.com/stellarie/mc-stella-mods/tree/main/mod-stella-nether

Verified against commit f78f9591 on main (2026-10-12).
