# Building and CI

This page explains how to build the mods, how the tests run, and what the GitHub workflow does.

## Requirements

| Tool | Version |
|---|---|
| Java | 25. CI uses Temurin 25. Every mod sets `options.release = 25`. |
| Python | Python 3. CI runs `python3` on `ubuntu-latest` with no version pin. The minimum version is not documented. |
| Gradle | The wrapper in each mod directory pins 9.5.1. |
| Fabric Loom | 1.17-SNAPSHOT |

Each mod is its own Gradle project. Run `gradlew` from inside the mod directory.

## Build one mod

Run these commands from the mod directory. On Windows, use `gradlew.bat`. On other systems, use `./gradlew`.

```text
cd mod-stella-mobs
./gradlew clean build
./gradlew runGameTest --rerun
```

The jar appears in `<mod>/build/libs/`. Example: `mod-stella-mobs/build/libs/mod-stella-mobs-0.1.0+26.3.jar`.

Some mods build against sibling mods. The sibling directories must sit beside the mod, as they do in the repository.

## Build everything with the release script

The script `scripts/build-release.py` builds all mods, runs the tests, and bundles the jars.

```text
python scripts/build-release.py
```

The output goes to `release-output/`:

- `jars/<mod>/` holds the production jars of each mod.
- `test-logs/<mod>/` holds one log per run, `run-0.log` to `run-5.log`.
- `mc-stella-mods.zip` holds all production jars, flat, with no folders.

### How the script finds mods

A top-level directory counts as a mod when it holds `build.gradle`, `settings.gradle`, `gradlew`, and `gradlew.bat`. The script checks files on disk, not git.

On a clean checkout this finds the ten mods:

- mc-stella-ruins
- mc-stella-villages
- mod-stella-equips-enchants
- mod-stella-food
- mod-stella-learn
- mod-stella-mobs
- mod-stella-nether
- mod-stella-rpg
- mod-stella-spells
- mod-stella-tower

A local checkout can add untracked directories that match the same rule. They join a local build but not CI.

### Script options

| Option | Effect |
|---|---|
| `--list` | Print the detected mod names as a JSON list. |
| `--mod NAME` | Build and test one mod. |
| `--bundle --mods-json '<list>'` | Zip the staged jars. Needs the JSON list of mod names. |
| `--root PATH` | Set the repository root. Default: the repository root. |
| `--output PATH` | Set the output folder. Default: `release-output` in the root. |
| `--input PATH` | Set the jar folder for `--bundle`. Default: `<output>/jars`. |

With no option, the script builds every mod and then bundles. On failure it prints `Release failed:` and exits with code 1.

### What happens for each mod

1. Run `clean build`. The script copies the GameTest log to `run-0.log`.
2. Run `runGameTest --rerun` five times in a row. It deletes the old log before each run and copies the new log to `run-1.log` to `run-5.log`.
3. Copy the production jars to `release-output/jars/<mod>/`. The script skips `-sources`, `-dev`, `-javadoc`, and `-gametest` jars.

The script gives `mod-stella-nether` the Gradle option `--max-workers=1`. Its included builds would otherwise write the mobs jar at the same time.

The five runs are the same `runGameTest` task five times. They are not five different suites.

### What happens at bundle time

The bundle step checks that the staged folders match the expected mod list. It fails on a duplicate jar name. It writes a temporary file and then renames it to `mc-stella-mods.zip`.

## GameTests

All behavior tests are headless GameTests that run on a server.

- `runGameTest --rerun` runs the suite for one mod.
- A new test class must be listed in the mod's `src/gametest/resources/fabric.mod.json`. Otherwise it never runs.
- The test source set also holds the `[BEHAVIOR]` log lines. The shipped jar does not carry them.
- Some cases are tagged as needing a manual check. They stay in the suite, are marked not required, and fail visibly in each run.

Some mods have test switches for runs with or without a sibling mod, or for one test.

| Mod | Switch | Effect |
|---|---|---|
| mod-stella-learn | `-PwithoutSpells` | Runs the suite with mod-stella-spells off the runtime classpath. |
| mc-stella-villages | `-PwithStellaSpells=true` | Runs the suite with mod-stella-spells loaded. The value can also be a jar path. |
| mc-stella-ruins | `-PwithStellaMobs=true` | Test-only switch that loads mod-stella-mobs. |
| mod-stella-spells | `-PequipsEnchantJar=<path>` | Runs the suite with the equips jar loaded. |
| mod-stella-spells | `-PrpgJar=<path>` | Loads the rpg jar for the tests that need it. |
| Six mods | `-PgameTestFilter=<full test id>` | Runs one GameTest instead of the whole suite. The mods are ruins, villages, learn, mobs, spells, and tower. |

The release script passes none of these switches. CI therefore runs the default mode of each mod only.

mc-stella-villages also accepts the property `stellaMobsJar` in its `build.gradle`. The villages README does not describe it.

## The GitHub workflow

The workflow `.github/workflows/release.yml` is named "Build and release jars".

Triggers:

- A push to `main`, which includes a merge.
- A tag that starts with `v`.
- A manual run (`workflow_dispatch`).

Pull requests do not start it. The workflow has `contents: read` permission by default.

Jobs:

1. `discover` runs `scripts/test-build-release.py` (unit tests for the release script). It then runs `build-release.py --list` and passes the mod names on.
2. `build-mod` runs once per mod, in parallel, with `fail-fast: false` and a 120-minute timeout. Each job uses Java 25 and runs `build-release.py --mod`. It uploads the artifacts `gametest-logs-<mod>` and `jars-<mod>`.
3. `bundle` waits for all mod jobs. It downloads every `jars-*` artifact, runs `--bundle`, and uploads the artifact `mc-stella-mods`. This job has `contents: write` permission.

On a tag that starts with `v`, the `bundle` job also runs `gh release create` with the ZIP as an asset and generated notes.

Every mod job must pass before CI creates the ZIP.

## Source

The scripts and the workflow live in the repository:

- https://github.com/stellarie/mc-stella-mods/tree/main/scripts
- https://github.com/stellarie/mc-stella-mods/tree/main/.github/workflows

See [[Contributing]] for the test rules and [[Installation]] for using the ZIP.

Verified against commit f78f9591 on main (2026-10-12).
