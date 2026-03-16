# Upload Tool

`upload.py` builds a minimal release folder (stripping tooling, git files, and development artifacts) and uploads it to the Steam Workshop. It can also upload Workshop page titles and descriptions.

Steam must be running for uploads to work.

## Setup

1. **Set your mod's metadata:** Edit `.metadata/metadata.json` with your mod name and ID. Append ` Dev` to the name and `.dev` to the ID for development (these suffixes are stripped for release builds).

2. **Set the Workshop item ID:** Update `workshop_upload_item_id` in `tools/config.toml`. Set to `0` to create a new item on first upload.

3. **Add thumbnails:**
   - `.metadata/thumbnail.png` &mdash; Used for dev uploads (and release if no release thumbnail exists).
   - `.metadata/thumbnail-release.png` &mdash; Used for release uploads (optional).

4. **Set default upload targets** in `tools/config.toml`:
   - `upload_mod_by_default` &mdash; Upload mod files by default.
   - `upload_workshop_pages_by_default` &mdash; Upload workshop pages by default.
   - `upload_submods_by_default` &mdash; Upload submods by default.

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
python tools/upload.py --mod                 # upload mod content only
python tools/upload.py --workshop-pages      # upload workshop pages only
python tools/upload.py --mod --workshop-pages # upload both (ignoring config defaults)
```

When mod upload runs, a release folder is created at `../mod-name-release` containing:
- `metadata.json` with ` Dev` and `.dev` removed from name and ID
- The release thumbnail (or default if no release thumbnail exists)
- `in_game/`, `main_menu/`, and any other paths specified in `SOURCES` within `upload.py`

## Dev Uploads

Upload to a separate Workshop item using your dev metadata and thumbnail:
```bash
python tools/upload.py --dev
```

Configure in `tools/config.toml`:
- `workshop_upload_item_id_dev` &mdash; Dev Workshop item ID (set to `0` for first-time creation).
- `workshop_dev_name` &mdash; Optional name override for dev uploads.

This creates a release folder at `../mod-name-dev` and uploads it to the dev Workshop item.

## Submods

Upload all submods from `submods/`:
```bash
python tools/upload.py --submods
```

Each submod uses its own `submods/<name>/.metadata/metadata.json` for identity and version. Configure submod Workshop IDs with `[[submods]]` entries in `tools/config.toml`:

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

## Version Gating

Set `upload_only_on_version_change = true` in `tools/config.toml` to only upload when the `version` field in `metadata.json` has changed since the last successful upload.

Last uploaded versions are tracked in `tools/dependencies/.upload_versions.json` (created automatically).
