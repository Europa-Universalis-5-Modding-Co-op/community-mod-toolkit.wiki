`.github/workflows/cmt-create-release.yml` publishes your mod to the Steam Workshop from GitHub Actions and cuts a GitHub release. It uses SteamCMD, so no Steam client and no local machine are involved. Everything it decides comes from `tools/config.toml` and `.metadata/metadata.json`, through the `tools/ci_release.py` helper, so a CI release and a local `python tools/upload.py` build the same folder, resolve the same title, and cut the same change notes.

The workflow has two channels. **Release** publishes to `workshop_upload_item_id`, tags the commit, and creates a GitHub release. **Dev** publishes to `workshop_upload_item_id_dev` and does nothing else: no tag, no GitHub release, no submods, and no version check.

## Setup

1. **Create the Workshop item first.** The workflow never creates one, because a new item would land with no thumbnail and no visibility you have reviewed. Run `python tools/upload.py` once locally for the release item and `python tools/upload.py -d` for the dev item; each writes the new ID into `tools/config.toml`. Commit those IDs.

2. **Add the Steam account as repository secrets.** In the repository, go to Settings, then Secrets and variables, then Actions, and add:
   - `WORKSHOP_USERNAME` - the Steam account that owns the Workshop items.
   - `WORKSHOP_PASSWORD` - that account's password.
   - `STEAM_CONFIG_VDF` - the account's SteamCMD credentials, see [Steam Guard](#steam-guard). Only an account with Steam Guard turned off can skip this one.

3. **Check the workflow file is in your repository** at `.github/workflows/cmt-create-release.yml`. The toolkit setup puts it there. Pushing it for the first time needs a credential allowed to write workflow files. SSH keys, GitHub Desktop and `gh` already are; a classic personal access token needs the `workflow` scope and a fine-grained one needs Contents and Workflows write access, or the push is rejected with `refusing to allow ... to create or update workflow`.

## Steam Guard

Steam Guard does not have to be turned off, and the code only has to be answered once, on your own machine. SteamCMD caches what it gets back in a `config.vdf`, and handing that file to the workflow is what lets it log in without a prompt.

1. Download Valve's [SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD), run it, and log in at its own prompt:
   ```bash
   steamcmd
   ```
   ```bash
   login <username>
   ```
   It asks for the password, then the Steam Guard code. Type the password at SteamCMD's prompt rather than passing it on the command line: a password containing `&`, `^`, `|` or `%` is mangled by the shell before SteamCMD ever sees it, and the login fails with no code email to show for it.

2. Type `quit`, then confirm the login is cached. This should go straight through with no code:
   ```bash
   steamcmd +login <username> +quit
   ```

3. Copy the encoded credentials to your clipboard. Run this in PowerShell, from any directory:
   ```powershell
   $steam = Split-Path (Get-Command steamcmd).Source
   Set-Clipboard ([Convert]::ToBase64String([IO.File]::ReadAllBytes("$steam\config\config.vdf")))
   ```
   It finds `config\config.vdf` next to `steamcmd.exe` on its own. If `steamcmd` is not on your PATH, set `$steam` to the folder holding `steamcmd.exe` instead of using the first line.

4. Paste it into the `STEAM_CONFIG_VDF` repository secret. Nothing was written to disk, so there is nothing to clean up, and the credential leaves your clipboard the next time you copy something. It belongs in neither the repository nor a chat window.

The workflow decodes it into SteamCMD's config directory before every login. If a run ever fails on a Steam Guard prompt again, the cached credential has expired: repeat the steps above, or run `steamcmd +set_steam_guard_code <code>` locally with the new emailed code, and replace the secret.

## Running a Release

In the repository's Actions tab, pick **Create Release**, then Run workflow:

| Input | Default | Effect |
|-------|---------|--------|
| `channel` | `release` | Which Workshop item to publish to. |
| `publish` | `true` | Uncheck for a dry run: the build, the change notes and the generated Workshop metadata all appear in the run summary, and Steam is never contacted. |
| `upload-workshop-description` | `true` | Also update the Workshop page title and description. |
| `upload-change-notes` | `true` | Attach this version's change notes to the Workshop update. |
| `upload-submods` | `false` | Also publish the submods listed under `[[submods]]`. |

The version comes from `.metadata/metadata.json`, exactly as it does locally. A release run tags the commit with that version, so bump it before releasing.

A dry run with `publish` unchecked is the safest first use: it proves the staging, the title, the change notes and the generated metadata are right before any of it reaches the Workshop.

## Dev Uploads

Set `channel` to `dev` to publish to `workshop_upload_item_id_dev` instead. A dev run uses the dev identity throughout: the ` Dev` name suffix and `.dev` ID are kept rather than stripped, `.metadata/thumbnail.png` is used rather than `.metadata/thumbnail-release.png`, `workshop_dev_name` overrides the title if it is set, and an `assets/workshop/workshop-description-dev.bbcode` holding any text is used as the page description in place of the release one, with `$release-description$` in it replaced by the release description. This is the same build a local `python tools/upload.py -d` produces.

Dev runs ignore the version. Publishing the same version to the dev item over and over is the point, so there is nothing to bump between runs.

## Automatic Uploads

Each channel can publish on its own, on a branch you name. Both are off until you set a trigger in `tools/config.toml`, in the Release Workflow section the toolkit adds between the upload settings and the GUI update settings:

```toml
ci_dev_upload_trigger = "push"
ci_dev_upload_branches = ["dev"]

ci_release_upload_trigger = "pr-merge"
ci_release_upload_branches = ["main"]
```

| Trigger | Fires |
|---------|-------|
| `off` | Never. Only a manual run publishes this channel. |
| `push` | On any push to a listed branch, which includes a merged pull request. |
| `pr-merge` | Only on a pull request merged into a listed branch, so direct commits publish nothing. |
| `nightly` | Once a night, and only when there is something new. See below. |

**A release upload always requires the version to have changed.** An automatic release run stops when the version in `.metadata/metadata.json` is already tagged and already on the Workshop, whatever `upload_only_on_version_change` says. So a branch configured for automatic releases publishes when, and only when, you bump the version.

A dev upload has no version check on `push` or `pr-merge`, and publishes every time its trigger fires.

An automatic release run also uploads the Workshop description and this version's change notes. An automatic dev run uploads neither, unless `ci_dev_upload_workshop_description = true`, which keeps a per-commit dev upload from filling the item's changelog.

## Nightly Uploads

Set a channel's trigger to `nightly` and it publishes once a night from the first branch in its `_branches` list:

```toml
ci_dev_upload_trigger = "nightly"
ci_dev_upload_branches = ["dev"]
```

Only one channel can be nightly. If both are set, the release channel wins.

A nightly run publishes only when there is something new:

- **Dev** compares the branch tip against the commit the dev item was last built from, recorded as a `cmt-dev-uploaded-<branch>` tag that every dev upload moves. A quiet day publishes nothing.
- **Release** uses the version, exactly as any other automatic release run does. A night with no version bump publishes nothing.

The time is the `cron` line at the top of `.github/workflows/cmt-create-release.yml`, set to 04:17 UTC. GitHub reads the schedule from the workflow file, so it cannot come from `tools/config.toml`; change the time by editing that one line. Scheduled runs are queued rather than exact and can be delayed by several minutes at busy times.

Two things GitHub does to scheduled workflows, worth knowing before you rely on one:

- A schedule always fires on the repository's default branch, so the workflow reads `tools/config.toml` from there to learn which branch to publish. Keep the nightly settings on the default branch, not only on the branch being published.
- In a public repository, scheduled workflows are disabled automatically when no repository activity has occurred in 60 days, and turning them back on takes a visit to the Actions tab.

## Release Downloads

Every release attaches a zip of the mod content, named after the repository and version. To attach anything else, list it in `tools/config.toml`.

Files are attached exactly as they are in the repository:

```toml
ci_release_files = ["tools/cmm-visual-editor.bat"]
```

Archives are built from repository files, with `from` the path in the repository and `to` the path inside the zip:

```toml
[[ci_release_archives]]
name = "my-extra-download"
files = [{ from = "submods/my-submod/main_menu/gui/my_check.gui", to = "main_menu/gui/my_check.gui" }]
```

That produces `my-extra-download.zip` beside the mod zip. A `to` ending in `/` keeps the source filename. Every `[[ci_release_archives]]` entry must come after all other settings in the file, since TOML reads everything below an array of tables as part of it.

## What the Workflow Does Not Do

- **Workshop tags.** SteamCMD has no way to set them, so tags come from a local `python tools/upload.py -wp`.
- **Translated Workshop pages.** SteamCMD writes the item's default language page only. Run `python tools/upload.py -wp` locally for the pages in every other language.
- **Creating Workshop items.** A channel whose item ID is `0` stops the run and tells you to create the item locally.

## Configuration

| Key | Default | Description |
|-----|---------|-------------|
| `ci_release_upload_trigger` | `"off"` | When the workflow publishes the release Workshop item on its own. Options: `off`, `push`, `pr-merge`, `nightly` |
| `ci_release_upload_branches` | `["main"]` | Branches watched by `ci_release_upload_trigger`. A nightly uses the first. |
| `ci_release_upload_submods` | `false` | Also upload submods on an automatic release run |
| `ci_dev_upload_trigger` | `"off"` | When the workflow publishes the dev Workshop item on its own. Options: `off`, `push`, `pr-merge`, `nightly` |
| `ci_dev_upload_branches` | `["dev"]` | Branches watched by `ci_dev_upload_trigger`. A nightly uses the first. |
| `ci_dev_upload_workshop_description` | `false` | Also update the Workshop description on an automatic dev run |
| `ci_release_files` | `[]` | Repository files attached to every GitHub release as-is |
| `[[ci_release_archives]]` | *(none)* | Zips built from repository files and attached to every GitHub release |

The workflow also reads the upload settings the local tool uses: `workshop_upload_item_id`, `workshop_upload_item_id_dev`, `workshop_name`, `workshop_dev_name`, `workshop_version_card`, `upload_only_on_version_change`, `source_language`, and `[[submods]]`. See [Configuration](Configuration#upload-settings).
