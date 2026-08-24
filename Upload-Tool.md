`upload.py` builds a minimal release folder (stripping tooling, git files, and development artifacts) and uploads it to the Steam Workshop. It can also upload Workshop page titles, descriptions, and tags.

Steam must be running for uploads to work.

To upload from GitHub Actions instead, see the [Release Workflow](Release-Workflow). It shares this tool's configuration, but cannot set Workshop tags or upload translated Workshop pages, so those stay here.

## Setup

1. **Set your mod's metadata:** Edit `.metadata/metadata.json` with your mod name and ID. Append ` Dev` to the name and `.dev` to the ID for development (these suffixes are stripped for release builds). The `tags` array sets the mod's Steam Workshop tags. To give the Workshop page a different title than the mod name, set `workshop_name` in `tools/config.toml`.

2. **Set the Workshop item ID:** Update `workshop_upload_item_id` in `tools/config.toml`. Set to `0` to create a new item on first upload.

3. **Add thumbnails:**
   - `.metadata/thumbnail.png` - Used for dev uploads (and release if no release thumbnail exists).
   - `.metadata/thumbnail-release.png` - Used for release uploads (optional).

4. **Set default upload targets** in `tools/config.toml`:
   - `upload_mod_by_default` - Upload mod files by default.
   - `upload_workshop_pages_by_default` - Upload workshop pages by default.
   - `upload_submods_by_default` - Upload submods by default.
   - `upload_change_notes_by_default` - Upload change notes by default.

5. **Install dependencies** (if not already done via setup.py):
   ```bash
   pip install -r tools/dependencies/requirements.txt
   ```

## Uploading

Run with your configured defaults:
```bash
python tools/upload.py
```

Override defaults for a specific run with flags:
```bash
python tools/upload.py -m                # upload mod content only
python tools/upload.py -wp               # upload workshop pages only
python tools/upload.py -cn               # upload change notes only
python tools/upload.py -s                # upload all submods
python tools/upload.py -m -wp -cn        # upload mod, pages, and change notes
```

Long-form flags (`--mod`, `--workshop-pages`, `--change-notes`, `--submods`, `--dev`) also work.

`-wp` applies the mod's `tags` too, so you can update tags without re-uploading content.

When mod upload runs, a release folder is created at `../mod-name-release` containing:
- `metadata.json` with ` Dev` and `.dev` removed from name and ID
- The release thumbnail (or default if no release thumbnail exists)
- `in_game/`, `main_menu/`, and any other paths specified in `SOURCES` within `upload.py`

## Version Card

Set `workshop_version_card` in `tools/config.toml` to show a game or mod version in the Workshop title. Bracket formats are shown in front of the title; suffix formats are appended after it:

| Format | Example value | Workshop title |
|--------|---------------|----------------|
| One version | `1.3` | `[1.3] Mod Name` |
| Two versions | `1.3 & 1.4` | `[1.3 & 1.4] Mod Name` |
| Version range | `1.3-1.5` | `[1.3-1.5] Mod Name` |
| Suffix | `- 1.3` | `Mod Name - 1.3` |
| Suffix with `v` | `- v1.3` | `Mod Name - v1.3` |
| Suffix with version name | `- v1.2 Pavia` | `Mod Name - v1.2 Pavia` |

The card is applied to every title the tool sets for the mod: the release title, the dev title, and the page title in every language. It is applied at upload time rather than being part of the mod name, so it never goes through translation and appears exactly once in each translated title.

Steam limits Workshop titles to 128 bytes. A translated title that ends up over the limit is uploaded with the source-language title instead; a source title over the limit is skipped with a warning.

Keep the version out of the name in `metadata.json` and out of `workshop_name`; the card is added on top of whichever name is used. Submod titles are not affected.

## Dev Uploads

Upload to a separate Workshop item using your dev metadata and thumbnail:
```bash
python tools/upload.py -d
```

Configure in `tools/config.toml`:
- `workshop_upload_item_id_dev` - Dev Workshop item ID (set to `0` for first-time creation).
- `workshop_dev_name` - Optional name override for dev uploads.

This creates a release folder at `../mod-name-dev` and uploads it to the dev Workshop item.

To give the dev item its own Workshop page text, add `assets/workshop/workshop-description-dev.bbcode`. A dev upload uses it in place of `workshop-description.bbcode`; a file that is missing or empty falls back to the release description, so a blank placeholder never wipes the dev page.

Write `$release-description$` anywhere in it and the release description is substituted in at upload time, so the dev page can be a short warning followed by the normal text without keeping two copies of it:

```
[b]This is the development build. Expect breakage.[/b]

$release-description$
```

The dev description is not translated, so it applies to the source language and the other languages keep the translated release text.

## Submods

Upload all submods from `submods/`:
```bash
python tools/upload.py -s
```

Each submod uses its own `submods/<name>/.metadata/metadata.json` for identity, version, and Workshop tags. Configure submod Workshop IDs with `[[submods]]` entries in `tools/config.toml`:

```toml
[[submods]]
mod_id = "my_submod_1"
workshop_id = 1234567890

[[submods]]
mod_id = "my_submod_2"
workshop_id = 0
```

Submods without a matching `mod_id` entry are uploaded as new Workshop items, and the ID is written back to the config.

To include submods in every upload by default, set `upload_submods_by_default = true`.

## Change Notes

Change notes are an independent upload target: they are submitted separately from mod content and workshop page uploads, so they never create duplicate changelog entries.

```bash
python tools/upload.py -cn
```

Or set `upload_change_notes_by_default = true` in `tools/config.toml` to include them on every upload.

This means you can freely re-run `-wp` to update workshop pages without creating new changelog entries, and use `-cn` only when you want to post a changelog update.

Change notes are read from `assets/workshop/change-notes.bbcode`. The file supports multiple versioned entries using `# v` headers, with the latest version at the top:

```
# v1.2.0:
[list]
[*] Added feature X
[*] Fixed bug Y
[/list]

# v1.1.0:
[list]
[*] Initial release
[/list]
```

When uploading, the tool matches the version in `.metadata/metadata.json` against the entries in the file. The `#` delimiter is stripped and the behavior depends on whether the header has a trailing colon:

- **With colon** (`# v1.2.0:`) - The version line is prepended to the upload as `[b]v1.2.0:[/b]`, followed by the body.
- **Without colon** (`# v1.2.0`) - Only the body is uploaded.

BBCode headers (`[b]v1.2.0:[/b]` or `[b]v1.2.0[/b]`) are also accepted; the header line is always included in the upload.

For example, the `v1.2.0` entry above would be uploaded as:

```
[b]v1.2.0:[/b]
[list]
[*] Added feature X
[*] Fixed bug Y
[/list]
```

If no matching entry is found, change notes are skipped with a warning.

Translated change notes from `assets/workshop/translations/change-notes_<lang>.txt` (generated by the [Translation Tool](Translation-Tool)) are submitted as per-language changelog updates, provided they match the latest entry.

## Version Gating

Set `upload_only_on_version_change = true` in `tools/config.toml` to only upload when the `version` field in `metadata.json` has changed since the last successful upload.

Last uploaded versions are tracked in `tools/dependencies/.upload_versions.json` (created automatically).

Passing any target flag on the command line (`-m`, `-wp`, `-s`, `-cn`) forces the selected uploads to run and bypasses version gating for that run, even when `upload_only_on_version_change = true`.
