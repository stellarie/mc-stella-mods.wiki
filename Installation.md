# Installation

This page lists only what the repository states. Steps the repository does not state are marked as not documented.

## What you need

| Item | Version |
|---|---|
| Minecraft | 26.3 |
| Fabric Loader | 0.19.5 or newer |
| Fabric API | 0.161.0+26.3 (each mod accepts any Fabric API version) |
| Java | 25 or newer |

Every mod lists these four needs in its `fabric.mod.json`. The Fabric API pin `0.161.0+26.3` is the version the mods build against.

## Get the jars

CI builds one jar for each of the ten mods and bundles them into one ZIP named `mc-stella-mods.zip`. The ZIP holds the jars directly, with no folders.

- Every push to `main` runs the workflow and uploads the ZIP as the workflow artifact `mc-stella-mods`. Find it in the Actions tab.
- A tag that starts with `v` also creates a GitHub release. The release carries the same ZIP as its asset.
- You can start a run by hand from the Actions tab.

You can also build the jars yourself. See [[Building-and-CI]].

## Put the jars in place

The mod READMEs say to copy the jar into the `mods` folder of a Fabric client instance or a Fabric server.

- Copy the jars to the server.
- Copy the jars to each client where the table below says a client install is needed or useful.
- Install Fabric API beside them.

Install steps for Fabric itself, for a launcher, and for a dedicated server are not documented in the repository.

## Server and client

The table shows what each mod README says. Every mod declares the environment `*` (client and server).

| Mod | Install on | Source of the statement |
|---|---|---|
| mod-stella-mobs | Server. The README says no client mod is required. The client part draws boss size and status overlays. | Root README |
| mod-stella-equips-enchants | Server. A client install adds the heart cap, the threat plate, the low-health warning, and gear compare. | Mod README |
| mod-stella-spells | Server and every client. The mod registers entities, so a client without it cannot join. | Mod README |
| mod-stella-rpg | Server holds all rules. The optional client part adds the stats screen and the health bar. | Mod README |
| mod-stella-learn | Server only. It needs no client jar. | Mod README |
| mc-stella-villages | Server and each client, together with mod-stella-mobs. | Mod README |
| mod-stella-nether | Server and clients. The mod registers the Blaze Guardian entity, so a client needs the mod to join. The guardian window and the blue Sovereign need the client part. | Mod README |
| mod-stella-tower | Not documented. | None |
| mod-stella-food | Not documented. | None |
| mc-stella-ruins | Not documented. | None |

## Required companions

Some mods declare other mods of this set as required. Fabric refuses to start without them.

- mod-stella-tower requires mod-stella-mobs.
- mod-stella-learn requires mod-stella-mobs.
- mc-stella-villages requires mod-stella-mobs.
- mod-stella-nether requires mod-stella-mobs, mod-stella-equips-enchants, mod-stella-spells, mc-stella-villages, mod-stella-tower, and mod-stella-food.

Installing the whole ZIP satisfies all of these. The other cross-mod links are optional.

## Configuration files

Five mods write a config file on first start. Edit it by hand. The pages of each mod describe the keys.

| Mod | File |
|---|---|
| mod-stella-mobs | `config/mod-stella-mobs/scaling.json`, `loadouts.json`, `wither.json`, and `shield_generator.json` |
| mod-stella-equips-enchants | `config/mod-stella-equips-enchants/power.json` |
| mod-stella-rpg | `config/mod-stella-rpg/stats.json` |
| mod-stella-learn | `config/mod-stella-learn/learn.json` |
| mc-stella-ruins | `config/mod-stella-ruins/ruins.json` |

## Worlds

The repository states one world rule. Old saves do not carry over for mod-stella-tower, so start a new world for the tower. See [[mod-stella-tower]].

Other save-compatibility rules are not documented here.

## Not documented

- Fabric Loader and launcher setup.
- Dedicated server setup and start scripts.
- Which jars are needed on which client for the mods marked "Not documented" above.
- A player-facing upgrade guide.
