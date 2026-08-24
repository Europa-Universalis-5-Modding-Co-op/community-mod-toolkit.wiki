The toolkit uses two configuration files: `tools/config.toml` and `.env` in the mod root.

## config.toml

`tools/config.toml` is the central configuration file shared by all tools.

### Translation Settings

| Key | Default | Description |
|-----|---------|-------------|
| `source_language` | `"english"` | Source language for translations. Options: english, french, german, spanish, polish, russian, simp_chinese, turkish, braz_por, japanese, korean |
| `localization_translator` | `"deepl"` | API for localization translation. Options: `deepl`, `gemini-3-flash` |
| `translate_workshop_by_default` | `false` | Auto-translate workshop title and description. Overridden by `-wp`/`--workshop-pages` |
| `workshop_description_translator` | `"gemini-3-flash"` | API for workshop description translation |
| `workshop_title_translator` | `"gemini-3-flash"` | API for workshop title translation |
| `gemini_localization_system_prompt` | *(preset in config.toml)* | System prompt for Gemini localization translations |
| `gemini_description_system_prompt` | *(preset in config.toml)* | System prompt for Gemini description translations |
| `gemini_title_system_prompt` | *(preset in config.toml)* | System prompt for Gemini title translations |
| `gemini_additional_context` | `""` | Optional additional context appended to all Gemini translation prompts (localization, title, and description). Useful for providing mod-specific terminology or thematic context. Skipped when blank. |
| `translate_change_notes_by_default` | `false` | Include change notes when running `translate.py` without `-cn`/`--change-notes` |
| `translate_submods_by_default` | `false` | Include submods when running `translate.py` without `-s`/`--submods` |

### Upload Settings

| Key | Default | Description |
|-----|---------|-------------|
| `workshop_upload_item_id` | `0` | Workshop item ID for release uploads. Set to `0` to create a new item on first upload. |
| `workshop_upload_item_id_dev` | `0` | Workshop item ID for `-d`/`--dev` uploads. Set to `0` to create a new item. |
| `upload_mod_by_default` | `true` | Upload mod files when running `upload.py` without flags |
| `upload_workshop_pages_by_default` | `false` | Upload workshop pages when running `upload.py` without flags |
| `upload_only_on_version_change` | `false` | Only upload when `metadata.json` version changes since last upload. Bypassed when target flags (`-m`, `-wp`, `-s`, `-cn`) are passed on the command line. |
| `upload_change_notes_by_default` | `false` | Upload change notes when running `upload.py` without `-cn`/`--change-notes` |
| `upload_submods_by_default` | `false` | Upload submods when running `upload.py` without `-s`/`--submods` |
| `workshop_name` | `""` | Optional override for the release Workshop title when it should differ from the `metadata.json` name. Also used as the source text for title translation. |
| `workshop_dev_name` | `""` | Optional override for the dev mod name with `-d`/`--dev` |
| `workshop_version_card` | `""` | Optional game version card added to the Workshop title in every language. Bracket formats (`1.x` for one version, `1.x & 1.y` for two versions, `1.x-1.y` for a version range) are shown in front of the title, e.g. `[1.3] Mod Name`. Suffix formats (`- 1.x` or `- v1.x`, optionally with a version name like `- v1.x Pavia`) are appended after it, e.g. `Mod Name - v1.2 Pavia`. Applied at upload time, so it is never translated. See [Upload Tool](Upload-Tool#version-card). |

### Release Workflow Settings

Used by the [Release Workflow](Release-Workflow) in GitHub Actions. The workflow also reads the Upload Settings above.

| Key | Default | Description |
|-----|---------|-------------|
| `ci_release_upload_trigger` | `"off"` | When the workflow publishes the release Workshop item on its own. Options: `off`, `push`, `pr-merge`, `nightly`. An automatic release always requires the version to have changed. |
| `ci_release_upload_branches` | `["main"]` | Branches watched by `ci_release_upload_trigger`. A nightly uses the first. |
| `ci_release_upload_submods` | `false` | Upload submods on an automatic release run |
| `ci_dev_upload_trigger` | `"off"` | When the workflow publishes the dev Workshop item on its own. Options: `off`, `push`, `pr-merge`, `nightly`. A `nightly` dev upload runs only when the branch has moved; the other triggers ignore the version entirely. |
| `ci_dev_upload_branches` | `["dev"]` | Branches watched by `ci_dev_upload_trigger`. A nightly uses the first. |
| `ci_dev_upload_workshop_description` | `false` | Update the Workshop description on an automatic dev run |
| `ci_release_files` | `[]` | Repository files attached to every GitHub release as-is, e.g. `["tools/cmm-visual-editor.bat"]` |

### GUI Update Settings

| Key | Default | Description |
|-----|---------|-------------|
| `game_directory` | `""` | Path to the EU5 `game` directory, used by the [GUI Update Tool](GUI-Update-Tool). Auto-detected from the standard Steam locations when empty. |
| `beta_game_directory` | `""` | Path to the EU5 closed beta `game` directory (Project Caesar Review), used with `--beta`. Auto-detected when empty. |

### Submod Mapping

Used with `upload.py -s`/`--submods`. Add one `[[submods]]` entry per submod:

```toml
[[submods]]
mod_id = "my_submod_1"
workshop_id = 1234567890

[[submods]]
mod_id = "my_submod_2"
workshop_id = 0
```

Any submod in `submods/` without a matching `mod_id` entry will be uploaded as a new Workshop item and written back to the config.

Both `[[submods]]` and `[[ci_release_archives]]` must come after every other setting in the file, since TOML reads everything below an array of tables as part of it.

### Release Archives

Used by the [Release Workflow](Release-Workflow). Each `[[ci_release_archives]]` entry builds one zip from repository files and attaches it to every GitHub release. `from` is the path in the repository, `to` is the path inside the zip:

```toml
[[ci_release_archives]]
name = "my-extra-download"
files = [{ from = "submods/my-submod/main_menu/gui/my_check.gui", to = "main_menu/gui/my_check.gui" }]
```

A `to` ending in `/` keeps the source filename.

## .env

API keys for translation services. Copy `.env-template` to `.env` and fill in your keys:

```
DEEPL_API_KEY=your_key_here
GEMINI_API_KEY=your_key_here
```

This file should **never** be committed to a public repository.

