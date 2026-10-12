# Stella Spellbooks

Stella Spellbooks adds 42 spellbooks. Each book casts one fixed spell. A cast starts a cooldown and does not use up the book. The mod also adds single-use scrolls, the Scroll of Return, imbued gear, spell combos, and awakened books. It adds eight spell enchantments, a summoned skeleton, and mobs that cast spells. The server runs the spell logic. Clients draw icons, empty hands, and spell effects.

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
| Install on | The server and every client. |

## Features

### Using a spellbook

Hold a spellbook and use it. A cast that finds no valid target does nothing and starts no cooldown.

- **Hostile** spells hit the first hostile mob you look at within 16 blocks.
- **Block** spells land on the block you look at within 16 blocks.
- **Self** spells act on you.
- **Riftwalk** moves you onto the block you look at within 16 blocks. Aimed at a wall, it lands in front of the wall.

Cooldowns run from 3 seconds (Spark Shot, Frostbind, Gale Step) to 25 seconds (Dragonfall). A tooltip lists the target, the effect, and the cooldown of each book. The numbers on it show what a cast by you does now.

A few examples:

| Book | Material | Cooldown | Target | Effect |
|---|---|---|---|---|
| Spark Shot | Flint | 3 s | Hostile | 3 magic damage and 6 s of fire. |
| Mending Word | Gold ingot | 7 s | Self | Heals 4. |
| Riftwalk | Ender pearl | 10 s | Aimed spot | Teleports you up to 16 blocks away. |
| Chainstorm | Lightning rod | 15 s | Block | Lightning jumps between up to 5 hostiles, 6 damage each. |
| Life Bloom | Ghast tear | 17 s | Self | Heals 8 and gives Regeneration I for 15 s. |
| Dragonfall | Dragon's breath | 25 s | Block | 10 damage to hostiles within 3 blocks of the point. |

Summon Skeleton is also one of the 42 books.

Offensive area and chain spells hit only mobs that are hostile by nature. They do not hit players, pets, or villagers.

### Getting spellbooks

- **Crafting.** Put one book in the center and the book's material in the four corners.
- **Scrolls.** Eight scrolls of one spell around a book make that spellbook.
- **Container loot.** Each searchable container has a 10% chance to hold one random spellbook.
- **Witches.** Each witch death has a 50% chance to drop one random spellbook.
- **Clue books.** About 3 searchable containers in 10 hold a tattered clue book. It teaches one spell's recipes.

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

- A piece can hold several spells. Each imbue costs five times the last: 5, then 25, then 125, in levels or in emeralds.
- A **weapon** casts every ready imbued spell on each melee hit at half power. Right-click a hostile to cast at full strength.
- **Arrows** cast on whatever they hit, at half power. **Chestplates** cast on whatever strikes the wearer.
- Tide Lungs and Summon Skeleton cannot be imbued.

### Awakening

A book counts its own casts that hit something. At 120 such casts it awakens by itself. An awakened book shows a glint and a gold icon. On an anvil, an awakened book gives a weapon an awakened imbue. A weapon holds at most one.

### Scrolls

- **Scroll of Return.** One paper, one ender pearl, and one feather make 16 scrolls. Reading one takes you to your bed, or to the world spawn, from any dimension. Each scroll crumbles when read. You wait 5 seconds before the next.
- **Spell scrolls.** Every spell except Summon Skeleton has a single-use scroll. One paper and the spell's material make 2 scrolls. A scroll crumbles only when the spell lands. A scroll has a 1-second cooldown of its own. Containers hold 1 or 2 scrolls in 25% of searches.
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

### Summon Skeleton

Craft the book from a book and four bone blocks. Casting raises one skeleton with a bow and 30 base health. Its health grows with mod-stella-rpg. With mod-stella-mobs, it also follows the highest threat level the server has seen.

- It fights hostiles within 8 blocks of you and follows you.
- It gathers nearby items into an 18-slot pack. Combat and support spellbooks in the pack let it cast.
- Use it to open its screen.
- The book rests for 300 seconds after a summon. Casting again while the skeleton lives calls it to your side.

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

## Commands

| Command | Permission | Effect |
|---|---|---|
| `/spellbook awaken` | Level 2 (game master) | Sets the held book to 120 casts and awakens it. |

## Keybinds

None. The rpg weapon slot hotkeys can cast spellbooks. See [[mod-stella-rpg]].

## Config

None. The README states that effect numbers are fixed in code.

## Compatibility and bridges

- **mod-stella-rpg.** Reads `com.stella.rpg.RpgSpells` and `RpgSkills` by name. Reads `mod-stella-rpg:health-scale`. Damage follows the caster's MATK and the cooldown follows INT. Without rpg, spells use flat numbers. See [[mod-stella-rpg]].
- **mod-stella-equips-enchants.** Its anvil charges emeralds for spell enchantments and imbues. It refines spellbooks. It reads `mod-stella-spells:servant-level`. See [[mod-stella-equips-enchants]].
- **mod-stella-mobs.** Suggested. Summon Skeleton reads the highest threat level. See [[mod-stella-mobs]].
- **mc-stella-villages.** Adds a village witch that casts these spells and sells Scrolls of Return. See [[mc-stella-villages]].
- **mod-stella-tower and mod-stella-nether.** Tower chests hold spell items. Nether raid mobs drop Scrolls of Return and cast spells. See [[mod-stella-tower]] and [[mod-stella-nether]].

## Source

https://github.com/stellarie/mc-stella-mods/tree/main/mod-stella-spells

Verified against commit 2af8b6cb on main (2026-10-12).
