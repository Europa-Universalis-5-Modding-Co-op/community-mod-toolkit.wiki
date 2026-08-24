`.github/workflows/cmt-create-release.yml` publishes your mod to the Steam Workshop from GitHub Actions and cuts a GitHub release. It uses SteamCMD, so no Steam client and no local machine are involved. Everything it decides comes from `tools/config.toml` and `.metadata/metadata.json`, through the `tools/ci_release.py` helper, so a CI release and a local `python tools/upload.py` build the same folder, resolve the same title, and cut the same change notes.

The workflow has two channels. **Release** publishes to `workshop_upload_item_id`, tags the commit, and creates a GitHub release. **Dev** publishes to `workshop_upload_item_id_dev` and does nothing else: no tag, no GitHub release, no submods, and no version check.

## Setup

1. **Create the Workshop item first.** The workflow never creates one, because a new item would land with no thumbnail and no visibility you have reviewed. Run `python tools/upload.py` once locally for the release item and `python tools/upload.py -d` for the dev item; each writes the new ID into `tools/config.toml`. Commit those IDs.

2. **Add the Steam account as repository secrets.** In the repository, go to Settings, then Secrets and variables, then Actions, and add:
   - `WORKSHOP_USERNAME` - the Steam account that owns the Workshop items.
   - `WORKSHOP_PASSWORD` - that account's password.

   SteamCMD logs in without a prompt, so the account must be able to sign in non-interactively. An account that answers every login with a Steam Guard code cannot be used.

3. **Check the workflow file is in your repository** at `.github/workflows/cmt-create-release.yml`. The toolkit setup puts it there. Pushing it for the first time needs a credential with the `workflow` scope: SSH keys, GitHub Desktop and `gh` have it, a classic personal access token without that scope is rejected with `refusing to allow ... to create or update workflow`.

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

Set `channel` to `dev` to publish to `workshop_upload_item_id_dev` instead. A dev run uses the dev identity throughout: the ` Dev` name suffix and `.dev` ID are kept rather than stripped, `.metadata/thumbnail.png` is used rather than `.metadata/thumbnail-release.png`, and `workshop_dev_name` overrides the title if it is set. This is the same build a local `python tools/upload.py -d` produces.

Dev runs ignore the version. Publishing the same version to the dev item over and over is the point, so there is nothing to bump between runs.

## Automatic Uploads

Each channel can publish on its own when you push or merge into a branch you name. Both are off until you configure them.

```toml
ci_dev_upload_trigger = "push"
ci_dev_upload_branches = ["dev"]

ci_release_upload_trigger = "pr-merge"
ci_release_upload_branches = ["main"]
```

`push` fires on any push to a listed branch, which includes a merged pull request. `pr-merge` fires only on a pull request merged into one, so direct commits to the branch publish nothing. `off` disables the channel's trigger.

**A release upload always requires the version to have changed.** An automatic release run stops when the version in `.metadata/metadata.json` is already tagged and already on the Workshop, whatever `upload_only_on_version_change` says. So a branch configured for automatic releases publishes when, and only when, you bump the version.

A dev upload has no such check and publishes every time its trigger fires.

An automatic release run also uploads the Workshop description and this version's change notes. An automatic dev run uploads neither, unless `ci_dev_upload_workshop_description = true`, which keeps a per-commit dev upload from filling the item's changelog.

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
| `ci_release_upload_trigger` | `"off"` | When the workflow publishes the release Workshop item on its own. Options: `off`, `push`, `pr-merge` |
| `ci_release_upload_branches` | `["main"]` | Branches watched by `ci_release_upload_trigger` |
| `ci_release_upload_submods` | `false` | Also upload submods on an automatic release run |
| `ci_dev_upload_trigger` | `"off"` | When the workflow publishes the dev Workshop item on its own. Options: `off`, `push`, `pr-merge` |
| `ci_dev_upload_branches` | `["dev"]` | Branches watched by `ci_dev_upload_trigger` |
| `ci_dev_upload_workshop_description` | `false` | Also update the Workshop description on an automatic dev run |
| `ci_release_files` | `[]` | Repository files attached to every GitHub release as-is |
| `[[ci_release_archives]]` | *(none)* | Zips built from repository files and attached to every GitHub release |

The workflow also reads the upload settings the local tool uses: `workshop_upload_item_id`, `workshop_upload_item_id_dev`, `workshop_name`, `workshop_dev_name`, `workshop_version_card`, `upload_only_on_version_change`, `source_language`, and `[[submods]]`. See [Configuration](Configuration#upload-settings).
