# Stella Equips and Enchants

Stella Equips and Enchants changes how you enchant and improve gear. Enchanting costs emeralds, never XP. The mod adds a large enchantment catalogue, weapon mastery, and refining from +0 to +15. It also adds unique items, crafted bows, merchant weapons, container loot, an emerald bag, and player power. The client part adds a mob threat plate, a low-health warning, gear compare, and damage numbers.

## At a glance

| Item | Value |
|---|---|
| Mod id | `mod-stella-equips-enchants` |
| Minecraft | 26.3 |
| Fabric Loader | 0.19.5 or newer |
| Fabric API | 0.161.0+26.3 |
| Java | 25 or newer |
| Required sibling mods | None |
| Optional sibling mods | mod-stella-mobs, mod-stella-rpg, mod-stella-spells, mod-stella-nether, mod-stella-tower |
| Install on | Server. A client install adds the heart cap and the client features below. |

## Features

### Enchanting prices

- **Anvil.** Each enchantment the operation applies costs `2^n` emeralds, where `n` counts the enchantments the item already holds. The first costs 1, the second 2, the third 4. A book that applies two to an item with one costs 2 + 4 = 6. Spell enchantments and runes do not count in `n`. A repair that applies none is free.
- **Enchanting table.** The price is the offered enchantment level. A level 5 offer costs 5 emeralds.
- Neither container spends XP.
- A vanilla client still draws the table rows from its own XP level. A player with fewer levels than the price sees a disabled row, although the server would accept the emeralds.

### Chestplate auras

- **Mist Armor** (levels 1 to 3). Once a second, enemies within 4 blocks take freeze damage of 3% of your max health per level. They also get Slowness (level I to III) for 1.5 seconds.
- **Blaze Armor** (levels 1 to 3). Once a second, enemies within 3 blocks take fire damage of 10% of your max health. Each level adds a 10% chance to set them on fire for 3 seconds. The wearer has Fire Resistance.

### Weapon enchantments and mastery

- **Tempo.** A direct hit slows the victim for 2 seconds. A player attacker gets Speed for 2 seconds.
- **Undertow** (trident). A hit pulls the wielder and the victim to their midpoint, one block apart.
- **Waveform** (levels 1 to 3). A melee hit sends out a wave. Every enemy within 12, 16, or 20 blocks gets Slowness II for 3 seconds and is thrown back. It then rests for 3 seconds.
- **Soulbound** (rare). The item stays with you when you die.
- **Shakedown** (levels I to III). A hostile mob you kill drops 0 to 2 emeralds per level.
- **Scholar** (level I). Each worn or held piece adds 15% to the XP from an orb.
- **Prospector** (levels I to V, pickaxes). Each block you break adds a stack, up to 6 stacks per level. Each stack adds 1% mining speed.
- **Weapon Mastery.** A sword, axe, spear, trident, or mace counts the hostiles you kill with it. At 10, 50, 150, and 400 kills it reaches Mastery I to IV. Each tier adds half a point of attack damage.

At Mastery IV each weapon unlocks a perk:

| Weapon | Perk | Effect |
|---|---|---|
| Sword | Lifesteal | Heals you 3% of the damage dealt. |
| Axe | Cleave | Hostiles within 2.5 blocks of the target take half the hit. |
| Spear | Momentum | Speed I for 3 seconds. |
| Trident | Tidecaller | Conduit Power for 5 seconds. |
| Mace | Aftershock | Hostiles within 3 blocks of the target take 30% of the hit. |

### Refining

Weapons, armor, and shields refine from +0 to +15. Use the Refine tab of any anvil. A Refining Anvil (nine anvils in a craft) opens the anvil on the Refine tab.

- A step costs 1 of the piece's repair material, plus 1 for every three levels the piece already has.
- A success raises the level by one and repairs the piece fully.
- Below +10 a failure keeps the level. From +10 up, a failure lowers it by one, but never below +10 or +12 once the piece reached them.
- A failure never breaks the piece or costs durability. The last step (to +15) has a 15% chance.
- Each level adds 50 to the durability cap. A melee weapon gains +0.75 attack damage per level. A bow or crossbow gains +0.75 arrow damage. Armor gains +0.5 armor per level.
- Spellbooks from mod-stella-spells refine with amethyst shards.
- A shield refines with iron ingots. The Bone Shield refines with netherite ingots.

Special effects begin at a level and keep working above it:

| Piece | Level | Effect |
|---|---|---|
| Melee weapon | +7 | Keen: 5% chance for 1.5 times damage. |
| Melee weapon | +10 | An element effect that depends on the material (bleed, burn, or Slowness II). |
| Melee weapon | +12 | Rending: hits also inflict Wither for 3 seconds. |
| Melee weapon | +15 | Ascended: a shockwave deals 40% of the hit to hostiles within 3 blocks. |
| Bow or crossbow | +10 | Piercing: an arrow passes through one more mob. |
| Bow or crossbow | +15 | Volley: each shot looses one more arrow at 50% damage. |
| Helmet | +7 | Clarity: harmful effects on you last 10% less. |
| Chestplate | +7 | Fortitude: +3% max health. |
| Leggings | +7 | Stride: +5% movement speed. |
| Boots | +7 | Featherfall: 30% less fall damage. |
| Armor | +12 | Thorned: a melee blow pricks the attacker for 10% of the damage you took. |
| Armor | +15 | Blessed: you heal 1% of max health every 5 seconds per piece. |
| Shield | +10, +12, +15 | Parry: sends back 25%, 50%, or 75% of the blocked damage. |

A material factor scales each special: leather and wood 0.6, stone, chainmail, copper, and gold 0.8, iron 1.0, diamond 1.35, netherite 1.7, void 2.0.

### Wear by material

A point of wear on a vanilla tool, weapon, or armor piece is charged with a chance set by its material. Unbreaking rolls after it. A shield, a bow, and every mod item keep the full chance.

| Material | Chance of a point |
|---|---|
| Leather, wood | 100% |
| Gold | 80% |
| Stone, chainmail | 60% |
| Iron | 40% |
| Diamond | 20% |
| Netherite, Skeleton Crown | 10% |

Copper has no row and keeps the full chance.

### Player power

Player power follows your XP level, capped at `level_cap` (1024). It grants max health only. Kills, deaths, and XP orbs work as in vanilla.

### Emerald bag

A bundle and an emerald make an Emerald Bag. It holds any number of emeralds. Use it to open a screen with Deposit and Withdraw buttons for 1, 16, 64, or all.

- All acquired emeralds (including those taken from chests) auto-vacuum straight into a bag in your inventory, except manual withdrawals from the bag. A checkbox turns this off.
- Purchases spend loose emeralds first and then bag emeralds.

### Slime heart

Blue and red slimes from mod-stella-mobs drop a Slime Heart with a 0.1% base chance. Put an armor piece and a heart in an anvil. Each worn piece with a heart delays 12.5% of an attack, up to 50% with four pieces. You take the delayed part in five equal parts, one each second.

### Arcane Shortsword and Arcane Bow

The tower merchant sells both for 96 emeralds each.

- Every hit deals 1 damage. Damage comes from MATK instead.
- Each gives 100 MATK, plus 5 MATK for each refine level.
- Both are netherite tier and fire-proof.
- The bow needs no arrows and uses none. Its arrow cannot be picked up.

### Staff attack

A staff swing fires a charged MATK soul bolt with no crits, at sword attack speed scaled by AGI. Imbued spells proc only on a full charge, at 75% strength with a 20% base chance plus LUK. Each refine level adds 2 MATK. See [[mod-stella-spells]] for Memorize, Soul Vulcan, and friendly pass-through.

### Nether star imbue

Put a weapon, a bow, or an armor piece in the anvil's first slot and a nether star in the second. The result holds one more imbue. A shield, a book, and a plain item take none. A piece can be imbued again and again.

- The price is emeralds, never levels: `16 x (n + 1)` for a piece that holds `n` imbues. The first costs 16, the second 32, the tenth 160.
- On a weapon, a melee hit or an arrow hit applies Wither II for 5 seconds. A hit on a target that holds Wither deals 3 times its damage. A Wither boss and a wither skeleton cannot be withered.
- On armor, one worn imbued piece makes the wearer immune to Wither.
- Each imbue also gives +10 to all six stats when mod-stella-rpg is present. The imbue works without it and skips the stat grant.

### Uniques

A unique is an epic item with one base effect and four refine bonuses, at +7, +10, +12, and +15. The first unique is the Bonewhisper Bow from the skeleton. Many more bows, weapons, and mantles exist.

- Drop chance: `0.001 x rank x (1 + 0.5 x Looting + share bonus)`, capped at 1.
- Rank: normal 1, elite 3, Nemesis 5, boss 10. A summoned mob has rank 0 and drops nothing.
- The server announces each drop: `{player} found {item}!`.

### Guardian gear

Two items drop from the Tower Guardians of mod-stella-tower. They are not uniques.

- **Bone Shield.** A shield with 2000 durability. Each blow it blocks adds a stack of +5% damage, up to 12. Your next melee blow deals the bonus, spends every stack, and shoves hostile mobs within 4 blocks in front. It refines with netherite ingots.
- **Skeleton Crown.** A helmet with netherite durability and armor. Your arrows deal +25% damage, and 10% more at each of +7, +10, +12, and +15 (+65% at +15). It refines with netherite ingots.

### Crafted bows

Nine bows and crossbows are crafted from a vanilla bow or crossbow. The weapon sits in the center of a shaped recipe. A smithing recipe with the netherite upgrade template makes the last two.

| Item | Durability | Draw or charge time | Arrow damage | Signature |
|---|---|---|---|---|
| Hunter Bow | 448 | 0.95 | 1.00 | 20% chance to keep the arrow |
| Composite Bow | 576 | 0.85 | 1.10 | Shorter draw |
| Gakkung | 400 | 0.65 | 0.90 | Much shorter draw |
| Great Bow | 1200 | 1.25 | 1.40 | Damage. Arrows fly 1.3 times as fast. |
| Rudra Bow | 2400 | 1.15 | 1.55 | A hit heals 5% of the damage dealt. |
| Arbalest | 700 | 1.00 | 1.30 | Damage |
| Repeater | 560 | 0.55 | 0.85 | Shorter charge |
| Ballista | 1300 | 1.50 | 1.70 | Each bolt pierces 2 more foes. |
| Siege Arbalest | 2600 | 1.35 | 1.85 | Each bolt pierces 3 more foes and knocks back. |

Times and damage are multipliers against the vanilla weapon. A crafted bow refines like any bow. Its signature grows at +7, +10, +12, and +15. Infinity, Power, Multishot, Piercing, and Unbreaking apply.

### Merchant weapons

Six netherite-tier weapons are sold by the wandering ghost merchant of mod-stella-tower. Each has 2031 durability, epic rarity, and fixed stat and affix rolls. Each refines with netherite ingots to +15.

| Item | Kind | Effect |
|---|---|---|
| Soulreaver | Sword | 15% on hit: a soul-fire slash for +50% of the hit. |
| Gravecleaver | Axe | A hit deals 50% to foes within 3 blocks of the target. |
| Wraithstring | Bow | Draw 25% faster, arrows +20% damage, pierce 2. |
| Hexbolt | Crossbow | Three bolts a shot, each bursts on impact in 1.5 blocks. |
| Wraithpike | Spear | Reach +1 block. A charge hit gives Wither II for 60 ticks. |
| Archmage's Staff | Staff | While held in the main hand, spells deal +25% damage and cool down 20% faster. |

### Enchanted book share

The mod publishes `mod-stella-equips-enchants:enchanted-book`. It returns an enchanted book with a requested number of distinct, compatible, non-curse enchantments. mod-stella-mobs uses it for Wither drops.

### Container loot

Every container a player searches keeps its vanilla loot and adds these rolls:

| Roll | Chance | Content |
|---|---|---|
| Jackpot | 0.01% | Diamond or netherite gear with 5 enchantments. |
| Enchanted equipment | 1% | A weapon, tool, armor piece, or spellbook with 1 enchantment. |
| Ordinary equipment | 30% | One unenchanted weapon, tool, or armor piece. |
| Food | 25% | 2 to 5 of one vanilla food. |
| Potion | 5% | One random potion. |
| Emeralds | 5% | 1 to 64 emeralds. |

Gear material follows the container level. Without mod-stella-mobs the level is the opener's level minus 2.

| Container level | Material |
|---|---|
| 0 to 9 | Stone tools, leather armor |
| 10 to 19 | Copper |
| 20 to 49 | Iron |
| 50 to 79 | Diamond at 5%, else iron |
| 80 and up | Netherite at 5%, else the 50 to 79 roll |

### Client features

These need the mod on the client.

- **Mob threat plate.** A plate shows over the one mob you look at, within 32 blocks. A circle shows the mob's level and its health as a red arc. The level takes a danger color. Green means 5 or more levels below you. White means 4 below to 4 above. Yellow means 5 to 9 above. Red means 10 or more above. With mod-stella-mobs, elite and boss mobs carry a rank tag.
- **Low-health warning.** Below 30% of max health, a heartbeat plays and a red vignette fades in. It shows in survival and adventure mode.
- **Gear compare.** Rolled gear shows "Hold Shift to compare". Shift lists each stat difference against your current item.
- **Damage numbers.** Each hit shows a white number over the target. Each heal shows a green number with a plus sign. You never see numbers over your own head.
- **Heart cap.** A client mixin caps the drawn heart rows for high-health players.

## Commands

| Command | Effect |
|---|---|
| `/stellaequips readout on` | Turns your mob threat plate on. |
| `/stellaequips readout off` | Clears your plate and stops new ones. |

Only a player can run it. The command needs no permission level.

## Keybinds

None. Hold Shift (the vanilla sneak key) to compare gear in a tooltip.

## Config

`config/mod-stella-equips-enchants/power.json` is written on first start. The mod re-reads it when the data pack reloads. A key you set wins. A key you delete falls back to the bundled value.

| Key | Meaning |
|---|---|
| `level_cap` | The level where player power stops. Default 1024. |
| `health_base` | Base max health from power. |
| `health_per_level` | Max health per level from power. |
| `readout.enabled_by_default` | Whether new players see the threat plate. |
| `readout.radius` | The look range of the plate in blocks. |
| `bands` | Danger color bands. The file still loads them. The plate no longer draws them. |

## Compatibility and bridges

All links are optional.

- **mod-stella-mobs.** Reads `mod-stella-mobs:threat-level`, `container-level`, and `mob-rank`. See [[mod-stella-mobs]].
- **mod-stella-rpg.** Reads `mod-stella-rpg:health-scale` and `bag-view`. Reads the gear rolls for gear compare. Calls `mod-stella-rpg:grant-bonus` for each nether star imbue. Its emerald purse feeds the rpg respec price. The rpg Second Wind effect needs the armor enchantment of the same name. See [[mod-stella-rpg]].
- **mod-stella-spells.** Finds spellbooks by class name. Reads `mod-stella-spells:servant-level`. Its anvil replaces the XP price of spell enchantments. The spells mod reads the Archmage's Staff through an item tag. See [[mod-stella-spells]].
- **mod-stella-nether and mod-stella-tower.** Some uniques read `mod-stella-nether:sovereign` and `mod-stella-tower:tower_ghost`. The tower drops the guardian gear and sells the merchant weapons by item id. See [[mod-stella-nether]] and [[mod-stella-tower]].
- **Published values.** `mod-stella-equips-enchants:emerald-count`, `emerald-spend`, `drop-rate`, and `enchanted-book`. [[mc-stella-villages]] reads the purse values.

## Source

https://github.com/stellarie/mc-stella-mods/tree/main/mod-stella-equips-enchants

Verified against commit f78f9591 on main (2026-10-12).

See also: [[Mining]] for the Refine Catalyst.
