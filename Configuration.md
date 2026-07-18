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
| `workshop_version_card` | `""` | Optional game version card added to the Workshop title in every language. Bracket formats (`1.x` for one version, `1.x & 1.y` for two versions, `1.x-1.y` for a version range) are shown in front of the title, e.g. `[1.2] Mod Name`. Suffix formats (`- 1.x` or `- v1.x`, optionally with a version name like `- v1.x Pavia`) are appended after it, e.g. `Mod Name - v1.2 Pavia`. Applied at upload time, so it is never translated. See [Upload Tool](Upload-Tool#version-card). |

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

## .env

API keys for translation services. Copy `.env-template` to `.env` and fill in your keys:

```
DEEPL_API_KEY=your_key_here
GEMINI_API_KEY=your_key_here
```

This file should **never** be committed to a public repository.

