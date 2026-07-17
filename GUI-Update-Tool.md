`gui_update.py` tracks the vanilla GUI definitions your mod overrides and merges vanilla changes into your overrides when the game updates. Instead of re-diffing whole `.gui` files by hand after every patch, each overridden definition gets a normal three-way merge: your override, the vanilla it was written against, and the new vanilla.

The tool scans `.gui` files under `in_game/`, `main_menu/`, and `loading_screen/` and tracks four kinds of definitions:

- `type` definitions inside `types` blocks
- `template` definitions
- Top-level widgets, matched by their `name = "..."` property
- File-scope `@constant` declarations that your overrides reference

Your mod must be a Git repository with a clean working tree (untracked files are fine). The tool makes its own commits for tracking state; your mod `.gui` files are only ever changed by `apply`, and those changes are left uncommitted for you to review.

## Before You Start

Tracking must be initialized against the vanilla version your overrides are currently written for. Initialize now, while that version is installed, rather than after a patch has already landed.

If the game has already updated past your overrides, downgrade to the matching version first (Steam: right-click the game, Properties, Betas), then:

```bash
python tools/gui_update.py init
```

Then update the game back to the latest version and run a normal [merge](#updating-after-a-game-patch).

The same applies later when you add new overrides to the mod: they need to be tracked while the game version they were written against is installed.

## Setup

From the mod root:

```bash
python tools/gui_update.py init
```

This scans your mod and the installed game, detects every overridden definition, and asks you to confirm the game version (auto-detected from the launcher's `continue_game.json`). It then creates:

- `tools/dependencies/gui-tracking/` - one tracking file per overridden definition, holding your mod's current version of it, plus a `manifest.json`. Committed to your current branch.
- `gui/vanilla` - a branch holding the vanilla version of every tracked definition. Each game update adds a commit, so the branch is a browsable history of vanilla changes to exactly the definitions you override.
- `gui/vanilla-merged` - a bookmark branch marking the last vanilla state you merged. Used as the base for three-way merges.

The branches are pushed to `origin` automatically when the repo has a remote.

To wipe existing tracking and start over:

```bash
python tools/gui_update.py init --force
```

## Updating After a Game Patch

After EU5 updates, see what changed:

```bash
python tools/gui_update.py check
```

This is read-only. It reports vanilla changes to tracked definitions, definitions vanilla removed, new overrides in your mod that are not tracked yet, tracked overrides you deleted from the mod, and vanilla definitions missing from full-file overrides, then suggests the next command to run.

To pull the changes into your overrides:

```bash
python tools/gui_update.py merge
```

Merge commits a sync of the tracking files from your current mod content, records the new vanilla state on `gui/vanilla` (confirming the new game version), and runs a per-definition three-way merge. New overrides found in the mod are tracked, and definitions that vanilla removed are untracked with a note (your mod files are not touched; review whether to keep those overrides).

If everything merges cleanly, the result is committed and you continue with `apply`. If a definition has conflicts, the run stops and stages them as regular Git merge conflicts, so your usual merge tool (IDE, `git mergetool`, etc.) shows the standard three panes: your override, the old vanilla base, and the new vanilla. Resolve the conflicts, commit the merge, then:

```bash
python tools/gui_update.py apply
```

Apply writes the resolved tracking content back into your mod's `.gui` files, replacing each tracked definition in place. The mod file changes are left uncommitted for you to review, test, and commit.

If a previous merge was left unfinished, `merge` resumes it without re-scanning the game. To force a fresh scan instead (for example after another game hotfix landed mid-merge):

```bash
python tools/gui_update.py merge --repull
```

## Full-File Overrides

A mod `.gui` file at a vanilla file's path replaces that vanilla file wholesale, so it must carry every vanilla top-level widget - including ones you never modified. When vanilla adds a new widget or constant to such a file, your override silently loses it.

The tool handles this: `check` reports vanilla definitions missing from your full-file overrides, `merge` queues them, and `apply` inserts them into your mod file at the position they hold in the vanilla file.

## Tracking New Overrides

When you add or remove overrides in the mod and the game has not changed, `check` will suggest:

```bash
python tools/gui_update.py refresh
```

Refresh rebuilds tracking from the current mod and game state without merging: new overrides are tracked, removed ones are pruned, and everything is re-baselined to the installed vanilla. If un-merged vanilla changes would be dropped by re-baselining, it warns and asks before proceeding.

You do not need refresh for the normal patch cycle - `merge` tracks new overrides on its own.

## Beta Builds

Every command that reads the game accepts `--beta` (`-b`) to target the EU5 closed beta install (Project Caesar Review) instead of the live game:

```bash
python tools/gui_update.py check --beta
python tools/gui_update.py merge --beta
```

Vanilla commits made from a beta install are tagged `(beta)` in their subject.

## Commands

| Command | Effect |
|---------|--------|
| `init` | Set up tracking for this mod. `--force` resets existing tracking first. |
| `check` | Report vanilla drift and override changes. Read-only. |
| `merge` | Record the new vanilla state and three-way merge it into the tracking files. `--repull` re-scans the game when a previous merge is pending. |
| `apply` | Write resolved tracking content back into the mod's `.gui` files. |
| `refresh` | Re-baseline tracking to the current mod and game without merging. |
| `status` | List tracked definitions and merge state. |

| Flag | Commands | Effect |
|------|----------|--------|
| `--game-dir <path>` | all | Override the game directory for this run. |
| `--game-version <v>`, `--gv <v>` | `init`, `merge`, `refresh` | Set the game version for commit subjects, skipping detection and prompting. |
| `--beta`, `-b` | `init`, `check`, `merge`, `refresh` | Read from the closed beta install. |
| `--force` | `init` | Reset existing tracking state before initializing. |
| `--repull`, `--force-pull` | `merge` | Re-scan the game instead of resuming a pending merge. |

## Configuration

The game install is auto-detected from the standard Steam locations. If yours lives elsewhere, set it in `tools/config.toml`:

| Key | Default | Description |
|-----|---------|-------------|
| `game_directory` | `""` | Path to the EU5 `game` directory. Auto-detected when empty. |
| `beta_game_directory` | `""` | Path to the closed beta `game` directory, used with `--beta`. Auto-detected when empty. |

The game version used in commit subjects is read from the launcher's `continue_game.json` and confirmed interactively; pass `--game-version` to skip the prompt.
