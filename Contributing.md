# Contributing

These rules come from `AGENTS.md` in the repository. They apply to every mod and to every change.

## Branching

- `main` is the only trunk. Do not create or use another long-lived branch.
- Branch every change from the current tip of `origin/main`.
- Name a work branch `<type>/<mod>-<topic>` in kebab case.
  - `feat` is for a feature.
  - `bug` is for a defect fix.
  - `hotfix` is for an urgent production fix.
  - Example: `feat/rpg-armor-sets`.
- One branch changes one mod directory. Split a change that spans mods.
- If a change needs a shared contract, land the contract on `main` first. Then branch each mod from it.
- Stack a branch on another work branch only when the task lists a dependency. Retarget the child to `main` after the parent merges.
- Open a pull request into `main`. Merge it with a merge commit. Do not squash. Do not rebase-merge.
- Update a branch by merging `origin/main` into it. Do not rebase a pushed branch.
- Delete the branch and its worktree after the merge.
- `master` is the original repository baseline. It is not a development target.

## Mod interoperability

- Every mod must load and work with every other mod present.
- Every mod must also load and work when any other mod is absent.
- A mod does not require a sibling in `fabric.mod.json` `depends`. It reaches a sibling through an optional bridge and does nothing when the sibling is missing.
- Each cross-mod bridge has a game test with the sibling present and a test with the sibling absent.
- A mod does not change another mod's balance numbers. It calls the other mod's public API.

Four mods currently declare a required sibling anyway: mod-stella-tower, mod-stella-learn, and mc-stella-villages require mod-stella-mobs. mod-stella-nether requires six siblings. See [[Home]] for the full list.

## Shared files

- A work branch does not edit the root `README.md` or `AGENTS.md`.
- Put mod notes in that mod's own directory.
- Update a root file in a separate commit at merge time. This keeps parallel branches from conflicting.

## Verification

- Prove each behavior change with a headless server-side GameTest. A client test is not proof. A manual check is not the only evidence.
- Write the test first. Record the failing run.
- Run `gradlew.bat clean build` and `gradlew.bat runGameTest --rerun` from the mod directory. Both must exit 0.
- Run the full suite at least five times in a row before you claim completion. A suite that fails one run in several is not a gate.
- Verify the artifact, not the summary. Read the generated file, jar, log, or config.
- State how often a feature appears in play, and measure it.
- Before you trust a passing test, remove the behavior and confirm the test turns red. Restore it and confirm green.
- List every new GameTest class in `src/gametest/resources/fabric.mod.json`. A class that is not listed never runs.
- Assert against the constant that ships, not a copy of its value.

See [[Building-and-CI]] for the commands and the workflow.

## When a test will not go green

- Do not stop the work, and do not delete the test.
- After three attempts at the same failure, tag the case as needing a manual check.
- A tagged case stays in the suite. It is marked not required, and it fails visibly in every run.
- Name the tagged case so that it says which gap it proves. Record the manual check as an acceptance item.
- Tag a behavior that the harness cannot observe the same way, without waiting for three failures.
- Never leave a required test that fails intermittently.

## Test habits

- Build the scenario in the test: a controlled arena and a subject mob with fixed gear.
- Wait for a condition. Do not assert on a fixed tick when the result is random.
- The default `maxTicks` is 20. A time-based test sets 200.
- The game test clock barely advances. Do not assert on elapsed game time.
- Record the identities an ability spawns, and assert against that record.
- When a test counts neighbors, name the subject in the predicate, not the kind.
- Restore the global config store in a `finally` block when a test writes it.
- A zombie burns in daylight, so set the test level to night.
- A gate run that dies within a few seconds can mean a stale Gradle daemon holds the log. Run `gradlew.bat --stop`, delete the log, and run again.
- Run one gate run per command. Copy the log before the next run.

## Behavior logging

- Log every mob behavior through the mod logger at INFO.
- Write one line per state change, plus a heartbeat every five ticks. Do not log every tick.
- Write one summary line per test, with the outcome as a named value. Example: `[BEHAVIOR] test=shieldRaises RESULT shieldRaisedAt=37 blockedMelee=3`.
- Keep the logging in the gametest source set. The shipped jar and a real server carry none.
- Copy the run log out of `build/` before a `clean build`. Copy it the moment a run exits non-zero.

## Work standard

- Keep one writer per file.
- Run the gate before the next slice of work starts.
- Have someone other than the author review each phase.
- Record each deviation from a plan, with its reason.
- Keep the config editable by hand. An exact entry wins over a generated one. A bad entry logs and is skipped. It does not stop the server.
- Keep gameplay logic on the server. Rendering may run on the client.
- A mod that registers new entity types and ships their renderers needs the client install.
- Put client code in `src/client`. Keep client-only classes out of the main source set.
- Commit by path. Do not use `git add -A`, because the repository holds more than one mod.

## Source

Source repository: https://github.com/stellarie/mc-stella-mods

Verified against commit 2af8b6cb on main (2026-10-12).
