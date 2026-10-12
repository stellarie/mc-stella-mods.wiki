# Mc Stella Villages

Mc Stella Villages adds patrol guards, Nemesis missions, and small raids to vanilla villages. Each village gets a patrol led by a duke. Right-click the duke for a mission board. Right-click a guard for a daily quest. The mod also adds a mage, a job trainer, a training dummy, and a bell that rallies the patrol.

## At a glance

| Item | Value |
|---|---|
| Mod id | `mc-stella-villages` |
| Minecraft | 26.3 |
| Fabric Loader | 0.19.5 or newer |
| Fabric API | 0.161.0+26.3 |
| Java | 25 or newer |
| Required sibling mods | mod-stella-mobs (matching 0.1.0+26.3 build) |
| Optional sibling mods | mod-stella-spells, mod-stella-rpg, mod-stella-equips-enchants |
| Install on | Server and each client, together with mod-stella-mobs. |
| Required by | mod-stella-nether |

## Features

### The patrol

- Each discovered vanilla village gets one patrol of up to seven members. They are the duke (the head), two melee guards, two ranged guards, the mage, and the job trainer. The mage needs mod-stella-spells.
- The mod checks the chunks near each player every 5 seconds. A village that is missing members raises them again.
- The head guards within 8 blocks of the village bell and never chases a threat beyond that.
- A melee guard carries an iron sword and a shield. A ranged guard carries a crossbow and fires at hostile mobs within 24 blocks.
- The head wears full netherite, enchanted (Protection IV, Unbreaking III, Feather Falling IV on the boots). It carries a netherite axe with Sharpness V. The kit never drops.
- Patrol members never despawn and do not count toward the mob cap. On Peaceful they leave.
- Villagers do not fear their patrol. Golems never target a member. You can sleep in a bed beside the patrol.
- A patrol takes on any mob that has a player or a villager as its target.
- Patrol members wear the village banner. Each wears a label: "Duke" on the head and "Guard" on the rest. It is green while the village is calm and red while you provoke it.
- Patrol members are one side. A stray hit between members does no damage.

### Mission board

Right-click the duke within 8 blocks to open the Village Missions board. It offers nine contracts: three Nemesis, three elite, and three kill contracts. Each contract targets a different hostile mob type.

- **Accepting a Nemesis, elite, or kill contract** gives you a map to a random safe spot 256 to 384 blocks from the bell.
- **Slayer contract** (slot 0, repeatable, one at a time). Defeat one enraged red slime 128 to 256 blocks from the bell. It is level 20 with 1000 health and permanent Speed II and Strength II. A kill drops the Apprentice's Chestplate. It is iron armor with 1000 durability. It removes 1.5% of incoming damage for each light level below 15. That is 22.5% in full darkness. It needs mod-stella-mobs.
- **Nemesis contract.** A persistent elite Nemesis and an elite companion appear. The Nemesis has 100 health above its elite health, diamond or netherite armor, and three random enchantments per piece. A player kill drops a book, two stacks of 64 emeralds, and two random potions. Extra rolls add 5% for 32 diamonds, 5% for one equipped piece, and 0.1% for one ancient debris. The Nemesis gives 5 times the kill XP.
- **Elite contract.** One elite and two ordinary mobs appear at the target. The elite pays 64 emeralds and a reward roll at double budget.
- **Kill contract.** Five to ten ordinary mobs of one type appear within 6 blocks of the target. The last death pays one reward roll. The action bar shows `[Quest] Kill Zombie 3/7`.
- **Potions.** The board sells Healing, Swiftness, and Strength potions for 32 slime balls each. With mod-stella-spells, it sells a Scroll of Return for 16 slime balls.
- Quest mobs never despawn and carry a `[Quest] ` name prefix. A boss lost to the sun, a fall, or another mob pays nothing.

### Quest rewards

Elite, kill, and guard contracts pay by the mob. A mob's tier comes from its vanilla health plus three times its attack damage. Values below 25, 40, 70, and 120 give tiers 1 to 4. Higher values give tier 5.

- Base budget by tier: 60, 90, 140, 220, 350.
- Budget = base x elite x threat. Elite is 2 for an elite contract and 1 otherwise. Threat is `1 + level / 50`, with the level capped at 150.
- The budget buys up to six picks: ores and ingots 40%, enchanted gear 20%, enchanted books 20%, and cooked food with beneficial effects 20%.
- No elite, kill, or guard reward holds netherite.

### Guard quest

Right-click a guard (not the duke or the mage). The quest is to kill 3 to 6 of one hostile type 128 to 256 blocks from the bell, marked on a map. It pays 32 emeralds and one reward roll. Each guard gives each player one quest a day.

### Mage and shop

With mod-stella-spells, every village also has a witch by its bell, labeled "Mage", in full diamond armor.

- It throws splash healing and buffs at nearby players, villagers, and patrol members every 5 seconds. It throws splash Harming, Poison, or Wither at hostile mobs on a separate 5-second timer.
- Right-click the mage within 8 blocks to open the Mage Shop. It sells five enchanted books, each priced from 320 to 960 emeralds. The clock in slot 7 rerolls the books for 32 emeralds. The shop also rerolls at every midnight.

### Job trainer

Each village has a trainer, a guard with a book, labeled "Trainer". Right-click it within 8 blocks.

- Jobs need mod-stella-rpg. Without it, the trainer says jobs are unavailable.
- At level 10 or higher, with no job, you pick archer, fighter, mage, or priest. The choice is permanent.
- A mage also gets a Spark Shot spellbook and one random spellbook. A priest also gets the Mending Word and Stoneguard books. Every book carries Doublecast. These need mod-stella-spells.
- From level 40, and every 30 levels after, a boss trial is offered. It sends you to a skeleton, spider, or evoker boss 128 to 256 blocks from the bell. A kill adds +5 to your main stat and +1 to every other stat.

### Other village features

- **Bell rally.** Ring the bell within 48 blocks of the village's first bell. The loaded patrol teleports to within 8 blocks of it. Each member gets Speed II and Strength II for five minutes.
- **Mini raid.** Each day has a 10% chance of a mini raid. The roll is fixed by the world seed and the day. The first village with a player within 64 blocks of its center gets one wave of 3 to 5 pillagers. A Raid Omen raid keeps every vanilla number.
- **Raid alert.** Any raid at a village alerts its guards. Each guard targets the nearest raider within 48 blocks of the bell.
- **Defender growth.** Each time a guard, the duke, or the mage kills, it gains 0.5 points in one random stat.
- **Weapon smith.** Sneak and right-click a weaponsmith, toolsmith, or armorer while holding a weapon. 12 emeralds buy +1 attack damage, up to +5 per weapon.
- **Mob head trade.** Hold a mob head and right-click any duke to trade it for three random enchanted books.
- **Training dummy.** Each recorded village gets a dummy near the bell. Every hit is recorded and cancelled. Its name shows the average of the last 20 hits, the last hit, the hit count, and damage per second.

## Commands

None.

## Keybinds

None.

## Config

None. The mod writes no config file.

## Compatibility and bridges

- **mod-stella-mobs (required).** Patrols run the mobs AI. Elite and Nemesis mobs use its ranks and gear. See [[mod-stella-mobs]].
- **mod-stella-spells.** Adds the mage, spells on the head's axe, and the Scroll of Return trade. See [[mod-stella-spells]].
- **mod-stella-rpg.** Reads `mod-stella-rpg:jobs`, `outgoing-damage`, and `mob-stat-grow`. Without rpg, defenders gain a permanent attribute modifier. See [[mod-stella-rpg]].
- **mod-stella-equips-enchants.** Reads the emerald purse values so bag emeralds pay for shops. See [[mod-stella-equips-enchants]].
- **mod-stella-nether.** Declares this mod as required. See [[mod-stella-nether]].

## Source

https://github.com/stellarie/mc-stella-mods/tree/main/mc-stella-villages

Verified against commit 2af8b6cb on main (2026-10-12).
