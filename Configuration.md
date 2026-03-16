# Configuration

The toolkit uses three configuration files. All are located in the mod root or `tools/` directory.

## config.toml

`tools/config.toml` is the central configuration file shared by all tools.

### Translation Settings

| Key | Default | Description |
|-----|---------|-------------|
| `source_language` | `"english"` | Source language for translations. Options: english, french, german, spanish, polish, russian, simp_chinese, turkish, braz_por, japanese, korean |
| `localization_translator` | `"deepl"` | API for localization translation. Options: `deepl`, `gemini-3-flash` |
| `translate_workshop` | `true` | Auto-translate workshop title and description |
| `translate_submods_by_default` | `false` | Include submods when running `translate.py` without `--submods` |
| `workshop_description_translator` | `"gemini-3-flash"` | API for workshop description translation |
| `workshop_title_translator` | `"gemini-3-flash"` | API for workshop title translation |
| `gemini_localization_system_prompt` | *(built-in)* | System prompt for Gemini localization translations |
| `gemini_description_system_prompt` | *(built-in)* | System prompt for Gemini description translations |
| `gemini_title_system_prompt` | *(built-in)* | System prompt for Gemini title translations |

### Upload Settings

| Key | Default | Description |
|-----|---------|-------------|
| `workshop_upload_item_id` | `0` | Workshop item ID for release uploads. Set to `0` to create a new item on first upload. |
| `workshop_upload_item_id_dev` | `0` | Workshop item ID for `--dev` uploads. Set to `0` to create a new item. |
| `upload_mod_by_default` | `true` | Upload mod files when running `upload.py` without flags |
| `upload_workshop_pages_by_default` | `true` | Upload workshop pages when running `upload.py` without flags |
| `upload_submods_by_default` | `false` | Upload submods when running `upload.py` without `--submods` |
| `upload_only_on_version_change` | `false` | Only upload when `metadata.json` version changes since last upload |
| `workshop_dev_name` | `""` | Optional override for the dev mod name with `--dev` |

### Submod Mapping

Used with `upload.py --submods`. Add one `[[submods]]` entry per submod:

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

## metadata.json

`.metadata/metadata.json` is required by EU5 for mods to function. It contains the mod's identity: name, ID, version, supported game version, and tags. The toolkit provides a template for ease of setting up a new mod, and several tools also read from it:

- The upload tool reads `name` and `id`, stripping ` Dev` / `.dev` suffixes for release builds.
- The translation tool reads `name` for workshop title translation.
- Version-gated uploads compare the `version` field against the last successful upload.

Each submod has its own `metadata.json` at `submods/<name>/.metadata/metadata.json`.
