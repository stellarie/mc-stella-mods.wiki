# Stella Spellbooks

Stella Spellbooks adds 45 mage spellbooks and a school of archer books. Each book casts one fixed spell. A cast starts a cooldown and does not use up the book. The mod also adds single-use scrolls, the Scroll of Return, imbued gear, spell combos, and awakened books. It adds eight spell enchantments, a summoned skeleton, a summoned wolf, a quiver, and mobs that cast spells. The server runs the spell logic. Clients draw icons, empty hands, and spell effects.

## At a glance

| Item | Value |
|---|---|
| Mod id | `mod-stella-spells` |
| Minecraft | 26.3 |
| Fabric Loader | 0.19.5 or newer |
| Fabric API | 0.161.0+26.3 |
| Java | 25 or newer |
| Required sibling mods | None |
| Suggested sibling mods | mod-stella-mobs |
| Optional sibling mods | mod-stella-rpg, mod-stella-equips-enchants, mc-stella-villages |
| Install on | The server and every client. The mod registers entities, so a client without it cannot join. |

## Features

### Using a spellbook

Hold a spellbook and use it. A cast that finds no valid target does nothing and starts no cooldown.

- **Hostile** spells hit the first hostile mob you look at within 16 blocks.
- **Block** spells land on the block you look at within 16 blocks.
- **Self** spells act on you.
- **Riftwalk** moves you onto the block you look at within 16 blocks. Aimed at a wall, it lands in front of the wall.

Mage book cooldowns run from 3 seconds (Spark Shot, Frostbind, Gale Step) to 25 seconds (Dragonfall). A tooltip lists the target, the effect, and the cooldown of each book. The numbers on it show what a cast by you does now.

A few examples:

| Book | Material | Cooldown | Target | Effect |
|---|---|---|---|---|
| Spark Shot | Flint | 3 s | Hostile | 3 magic damage and 6 s of fire. |
| Mending Word | Gold ingot | 7 s | Self | Heals 4. |
| Riftwalk | Ender pearl | 10 s | Aimed spot | Teleports you up to 16 blocks away. |
| Chainstorm | Lightning rod | 15 s | Block | Lightning jumps between up to 5 hostiles, 6 damage each. |
| Life Bloom | Ghast tear | 17 s | Self | Heals 8 and gives Regeneration I for 15 s. |
| Dragonfall | Dragon's breath | 25 s | Block | 10 damage to hostiles within 3 blocks of the point. |

Summon Skeleton is also one of the 42 mage books.

Offensive area and chain spells hit only mobs that are hostile by nature. They do not hit players, pets, or villagers.

### Getting spellbooks

- **Crafting.** Put one book in the center and the book's material in the four corners.
- **Scrolls.** Eight scrolls of one spell around a book make that spellbook.
- **Container loot.** Each searchable container has a 10% chance to hold one random spellbook.
- **Witches.** Each witch death has a 50% chance to drop one random spellbook.
- **Clue books.** About 3 searchable containers in 10 hold a tattered clue book. It teaches one spell's recipes.
- **Tome of Knowledge.** Grants a guaranteed job-matched, Tier-N-gated spell or skill book. Also craftable via a 3x3 recycle recipe using any 9 spell or skill books.

### Tier-2 spell and skill books

48 exclusive Tier-2 books (12 each for **Warlord**, **Archmage**, **Seraph**, and **Deadeye**) are strictly gated to Tier-2 classes. They feature higher scaling, unique icons, live scaled damage tooltips, and can be imbued and awakened.

- **Sources.** Tower Floor 20+ chests and bosses, Floor 25+ Wardens, Tome of Knowledge (Tier-2 players only), and the level 45 Promotion Trial. They never appear in early Overworld chests.

### Zone spells

- **Negative Field** (Mage and Witch). Creates a 6-block 3D hex-prism barrier. Inside the field, the caster's spells deal +25% damage and incoming spells deal -25% damage.
- **Silent Zone.** Renders a 3D Dome of Smoke VFX. Witch Silent Zone is gated to Elite and Boss Witches, and Witch zone casts have an interruptible 1.25-second telegraph.

### Archer books

The archer school follows the Ragnarok Online Archer, Hunter, and Sniper line. Every archer book needs a bow or a crossbow in the main hand, the off hand, or the rpg weapon slot. No book needs an arrow. Arrow Crafting and Blitz Beat need no bow.

| Book | Effect |
|---|---|
| Arrow Crafting | Turns one material into 32 arrows of its kind (48 when awakened). |
| Grappling Hook | One arrow flies its arc and carries you to where it lands. |
| Double Strafe | Two archer hits on the hostile you look at. |
| Sharp Shooting | One arrow through every hostile on a 32 block line, with a better critical chance. |
| Arrow Shower | Five pulses over the ground you look at. Each hurts and pushes away every hostile within 4 blocks. |
| Vulture's Eye | 30 minutes: each hit gains 2% damage per block of distance beyond 8, up to 40%. |
| Summon Wolf | Tames a wolf that guards you. Right-click it with an empty hand to ride it. |
| Blitz Beat | 30 minutes: hits can call a spectral falcon that strikes the target 3 times. |
| Ankle Snare | A trap on the ground you look at. The first hostile within 1.5 blocks is rooted for 3 seconds. |
| Arrow Repel | One heavy shot that knocks the hostile back several blocks. |
| True Sight | 30 minutes: every archer skill hit deals 1.2 times its damage. |
| Concentrate | 30 minutes of steadier aim while a bow is held. |
| Spectral Quiver | 30 minutes in which the bow draws an arrow it does not spend, at three quarters damage. |
| Wind Walk | 30 minutes at a quarter more walking speed. |
| Aimed Bolt | The next arrow draws half again as slowly, hits 4 times as hard, and stops its target for 2 seconds. |
| Triangle Shot | 30 minutes in which a shot has a 30% chance to loose three arrows. |
| Explosive Arrow | The next arrow bursts for 1.5 times its damage and splashes hostiles within 3 blocks. |

Summon Wolf has no scroll. The source also registers skill books for the fighter school (10 books) and the priest school (12 books). The README does not describe them.

**Crafted arrows.** Arrow Crafting makes arrows of ten kinds. The materials are bone, flint, iron ingot, diamond, amethyst shard, blaze powder, packed ice, spider eye, gunpowder, and glowstone dust. Iron Arrow deals 40% more damage. Fire Arrow sets the target on fire for 4 seconds. Frost Arrow gives Slowness II for 3 seconds. Blast Arrow deals 3 damage to hostiles within 2 blocks.

**Quiver.** Craft it from leather and string. It holds nine stacks of arrows and fireworks. In the off hand it is the first ammunition a bow or crossbow draws. Five skills spend quiver arrows and add each arrow's damage and effect: Double Strafe, Sharp Shooting, Arrow Shower, Arrow Repel, and Grappling Hook.

### Spell enchantments

Eight enchantments change how spells behave. They cost no XP at the anvil. With mod-stella-equips-enchants, its anvil charges one emerald per new or raised enchantment.

| Enchantment | Slot | Per level |
|---|---|---|
| Quickening | Spellbook | Cooldown -10%. |
| Potency | Spellbook | Damage and healing +10%. |
| Precision | Spellbook | Area and chain radius +10%. |
| Arcane Sight | Helmet | Target range +2 blocks. |
| Clear Mind | Helmet | Cooldown -5%. |
| Arcane Weave | Chestplate | Duration of effects on enemies +10%. |
| Spellguard | Chestplate | Duration of effects on you +10%. |
| Doublecast | Helmet or a trainer's book | 50% chance a cast lands twice. One level. |

A cooldown never drops below half its base or below 1 second.

### Imbued gear

Put a weapon, a stack of arrows, or a chestplate on the left of an anvil and a spellbook on the right. The book is used up.

- A piece can hold several spells, never the same one twice. An imbue costs `5^n` where `n` is the number of spells the piece holds plus one: 5, then 25, then 125, in levels or in emeralds.
- A **weapon** casts every ready imbued spell on each melee hit at half power. Right-click a hostile to cast at full strength.
- **Arrows** cast on whatever they hit, at half power. **Chestplates** cast on whatever strikes the wearer.
- A bow or crossbow takes six archer books: Double Strafe, Sharp Shooting, Arrow Shower, Ankle Snare, Arrow Repel, and Explosive Arrow. Arrows it looses cast them on the victim at half power.
- Tide Lungs and Summon Skeleton cannot be imbued.
- A hostile mob that spawns with a melee weapon has a 5% chance to carry one random mob spell imbued on it.

### Awakening

A book counts its own casts that hit something. At 120 such casts it awakens by itself. An awakened book shows a glint and a gold icon. On an anvil, an awakened book gives a weapon an awakened imbue. A weapon holds at most one.

### Scrolls

- **Scroll of Return.** One paper, one ender pearl, and one feather make 16 scrolls. Reading one takes you to your bed, or to the world spawn, from any dimension. Each scroll crumbles when read. You wait 5 seconds before the next.
- **Spell scrolls.** Every spell except Summon Skeleton and Summon Wolf has a single-use scroll. One paper and the spell's material make 2 scrolls. A scroll crumbles only when the spell lands. A scroll has a 1-second cooldown of its own. Containers hold 1 or 2 scrolls in 25% of searches.
- **Scroll Book.** It holds 9 different scrolls, one type per slot, up to 16 each. Craft it with a book in the center, paper on the four sides, and leather in the four corners.

### Combos

Cast two spells in order within 5 seconds to land a combo. The pair is spent.

| First | Then | Combo | Bonus |
|---|---|---|---|
| Frostbind | Spark Shot | Thermal Shock | 4 more magic damage. |
| Briar Snare | Wither Seal | Blight Bloom | Poison II for 5 s. |
| Static Lash | Tidal Push | Riptide Current | 3 more damage, Slowness III, and Soaked for 3 s. |
| Stoneguard | Aegis of the Deep | Bastion | Absorption IV for 8 s. |
| Time Lock | Dragonfall | Frozen Meteor | 5 more damage to hostiles within 3 blocks. |

### Spell status effects

Spells apply their own status effects. The README documents these nine:

- Chilled (stacks of cold; a fourth chill becomes Frozen).
- Frozen (the mob cannot move or attack; a player melee hit deals 1.5 times damage and ends it).
- Soaked (lightning spells deal 1.5 times damage).
- Scorched (healing received is halved).
- Brittle (the next player hit deals 1.5 times damage).
- Marked (player hits deal 1.2 times damage and the mob glows).
- Staggered (the mob cannot move or attack).
- Arcane Ward (a pool of damage taken before health).
- Bleeding (loses 2% of current health each second).

The source registers more status effects than these nine. The README does not describe the others.

### Summons (Skeleton and Wolf)

Craft Summon Skeleton from a book and four bone blocks. Both summoned skeletons and summoned wolves share the following rules:

- **Scaling.** Dual ATK + MATK scaling; health grows with mod-stella-rpg and follows the highest threat level seen with mod-stella-mobs.
- **Duration and cooldown.** 5-minute duration and 30-second cooldown.
- **Behavior.** 16-block indiscriminate hostile aggro and 25% XP orb vacuum.
- **Summon Wolf.** Translucent spectral wolf (1.25x scale when awakened) with silent death. Right-click with an empty hand to ride it.
- **Summon Skeleton.** No inventory screen. Casting again while the skeleton lives calls it to your side.

### Mage staff

A staff in the item tag `mod-stella-equips-enchants:mage_staffs`, held in the main hand, changes every spell you cast. The Archmage's Staff from mod-stella-equips-enchants is one. Spell power is 1.25 times at +0 and 0.10 more for each refine level +7, +10, +12, and +15. Cooldowns are 20% shorter, and 5% shorter again for each of those levels (40% at +15). A cooldown never drops below 20 ticks.

#### Staff attack

A staff has no melee attack. Its normal attack is a charged MATK soul bolt.

- **Damage.** The bolt uses MATK, scaled by the vanilla attack charge. It never crits.
- **Speed.** Every staff swings at the vanilla sword speed, scaled by AGI.
- **Imbued spells.** Imbued spells trigger only on a fully charged swing. Each book rolls 20% base chance plus LUK and casts at 75% strength and duration. A soul-fire aura shows at the staff head while the swing is charged.
- **Doublecast.** A proc can doublecast.
- **Friendly units.** The bolt passes through villagers, golems, pets, patrol members and team allies. A hit on a friendly unit in melee range lands as a melee hit.
- **Refine.** Each refine level adds 2 MATK.

#### Staff spells

| Book | Effect | Get it |
|---|---|---|
| Memorize | The next 10 fully charged staff attacks that hit trigger every imbued spell, with no roll. | Craft: book in the center, ink sacs in the corners. Also scrolls, loot, witches. |
| Soul Vulcan | For 1 minute, a staff bolt that hits also fires 5 homing bolts at the target and foes within 6 blocks of it. Needs a staff in the main hand, so cast it from the off hand. | Craft: book in the center, soul sand in the corners. Also scrolls, loot, witches. |
| Spell Writer | Writes 32 scrolls of the spellbook in the off hand. Cast it from the main hand. With no valid book in the off hand it writes nothing and has no cooldown. | Craft: book in the center, book and quills in the corners. Also scrolls, loot, witches. |

### Mobs that cast

- **Witches** carry two spells each: one to strike and one to aid their side.
- **Strays** cast Ice Lance. An elite or boss stray also casts Frozen Meteor.
- **Evokers and illusioners** cast Sanctuary over hurt illagers, at most once every 20 seconds.
- **The village witch** joins the village patrol when mc-stella-villages is present.

### Nausea

A cast under Nausea fizzles 70% of the time. The cooldown still starts.

### Client visuals

- While a spellbook is selected, a colored glowing circle follows your feet. The book stays hidden in your hands.
- Every successful cast draws spell-specific particles. Area spells mark their landing with an element-colored circle.
- A failed cast draws nothing.
- Every archer skill plays a colored ring, an impact burst, and a layered sound. The Blitz Beat falcon and the summoned wolf are entities with client renderers.

## Commands

| Command | Permission | Effect |
|---|---|---|
| `/spellbook awaken` | Level 2 (game master) | Sets the held book to 120 casts and awakens it. |

## Keybinds

None. The rpg weapon slot hotkeys can cast spellbooks. See [[mod-stella-rpg]].

## Config

None. The README states that effect numbers are fixed in code.

## Compatibility and bridges

- **mod-stella-rpg.** Reads `com.stella.rpg.RpgSpells` and `RpgSkills` by name. The rpg mod hands a new archer starter books once. The critical chance of True Sight and Sharp Shooting reaches rpg through its critical bonus seam. Reads `mod-stella-rpg:health-scale`. Damage follows the caster's MATK and the cooldown follows INT. Without rpg, spells use flat numbers. See [[mod-stella-rpg]].
- **mod-stella-equips-enchants.** Its anvil charges emeralds for spell enchantments and imbues. It refines spellbooks. It reads `mod-stella-spells:servant-level`. See [[mod-stella-equips-enchants]].
- **mod-stella-mobs.** Suggested. Summon Skeleton reads the highest threat level. See [[mod-stella-mobs]].
- **mc-stella-villages.** Adds a village witch that casts these spells and sells Scrolls of Return. See [[mc-stella-villages]].
- **mod-stella-tower and mod-stella-nether.** Tower chests hold spell items. Nether raid mobs drop Scrolls of Return and cast spells. See [[mod-stella-tower]] and [[mod-stella-nether]].

## Source

https://github.com/stellarie/mc-stella-mods/tree/main/mod-stella-spells

Verified against commit f78f9591 on main (2026-10-12).

See also: [[Mining]] for the Mana Crystal.
