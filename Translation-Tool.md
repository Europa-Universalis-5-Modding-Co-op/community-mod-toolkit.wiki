`translate.py` auto-translates localization files and Steam Workshop page titles/descriptions using DeepL or Gemini. It reads from the source language directory and writes translated files for every EU5 supported language.

Localization and workshop translations are independent &mdash; either side can be missing and the script processes whatever is available.

## Setup

1. Copy `.env-template` to `.env`.
2. Add your API keys:
   ```
   DEEPL_API_KEY=your_key_here
   GEMINI_API_KEY=your_key_here
   ```
3. Review `tools/config.toml` translation settings (see [Configuration](Configuration#translation-settings)).
4. Install dependencies (if not already done):
   ```bash
   pip install -r tools/dependencies/requirements.txt
   ```

## Usage

Run with your configured defaults:
```bash
python tools/translate.py
```

Override defaults for a specific run with flags:
```bash
python tools/translate.py -m               # translate mod localization only
python tools/translate.py -wp              # translate workshop pages only
python tools/translate.py -cn              # translate change notes only
python tools/translate.py -s               # include submods
python tools/translate.py -m -cn           # translate localization + change notes
```

Long-form flags (`--mod`, `--workshop-pages`, `--change-notes`, `--submods`) also work.

Mod localization (`-m`) and change notes (`-cn`) do not require a `workshop_upload_item_id`. Workshop pages (`-wp`) do, since the `$item-id$` token must be resolved before translation.

## Localization

Reads YAML files from `main_menu/localization/<source_language>/` and writes translated `.yml` files to each target language directory. Translated files whose source file no longer exists are removed automatically.

EU5 markup tags are preserved during translation: `[...]`, `$...$`, `@...!`, `#...#!`.

Lines with no letters outside of tags (numbers, symbols, or pure formatting) are automatically skipped.

### Output Validation

Translated values are validated before they are written:

- Gemini responses that are not a single localization value (leaked file structure, code fences, added line breaks, or runaway length) are rejected and retried up to 3 times.
- If no usable translation is produced, the line keeps its source text and the key is automatically retried on the next run.
- Unescaped double quotes in translated values are escaped so they cannot break the `.yml` file.

### Localization Tags

| Tag | Effect |
|-----|--------|
| `# NO-TRANSLATE` | Skip a single line |
| `# NO-TRANSLATE BELOW` | Skip this line and everything below until the end marker |
| `# NO-TRANSLATE END` | End a `NO-TRANSLATE BELOW` block (optional; block can run to EOF) |
| `# LOCK` | Prevent overwriting a translated output line |

## Workshop Pages

When `translate_workshop_by_default = true` in config, the tool translates your Workshop title and description.

- **Title** is read from `.metadata/metadata.json` (`name` field, with trailing ` Dev` removed), or from `workshop_name` in `tools/config.toml` when set.
- **Description** is read from `assets/workshop/workshop-description.bbcode`.
- Translated outputs are written to `assets/workshop/translations/`.

To show a game version like `[1.2]` in front of the title, do not put it in the mod name (it would get translated and duplicated). Use `workshop_version_card` instead, which the [Upload Tool](Upload-Tool#version-card) prepends untranslated at upload time.

### Workshop Tags and Tokens

| Token | Description |
|-------|-------------|
| `--NO-TRANSLATE-BELOW--` | Skip this line and everything below for workshop translations |
| `$item-id$` | Replaced with `workshop_upload_item_id` before translation or upload |
| `===WORKSHOP_TITLE===` | Title block marker in translation outputs/templates |
| `===WORKSHOP_DESCRIPTION===` | Description block marker in translation outputs/templates |

### Template Tokens

For customizing `assets/workshop/translations/translation_template.txt`:

`$Translated-Title$`, `$Original-Title$`, `$Translated-Language$`, `$Original-Language$`, `$Translated-Description$`, `$Original-Description$`

If the template is missing or invalid, the script falls back to a default output format.

## Submods

With `-s`/`--submods`, each folder under `submods/` is processed independently:

| Path | Purpose |
|------|---------|
| `submods/<name>/main_menu/localization/<source_language>/` | Localization source |
| `submods/<name>/main_menu/localization/<target_language>/` | Translated localization output |
| `submods/<name>/.metadata/metadata.json` | Workshop title source |
| `submods/<name>/workshop/workshop-description.bbcode` | Workshop description source |
| `submods/<name>/workshop/translations/` | Workshop translation output |

Template resolution order for submods: submod template &rarr; main mod template &rarr; built-in default.

Every input part is optional. If a submod has only a workshop description and no localization folder, the script translates the description and skips localization for that submod.

## Change Notes

Change notes are an independent translation target, separate from workshop pages. They do not require a valid `workshop_upload_item_id`.

```bash
python tools/translate.py -cn
```

Or set `translate_change_notes_by_default = true` in `tools/config.toml`.

Change notes are read from `assets/workshop/change-notes.bbcode`. The file supports multiple versioned entries using `# v` headers &mdash; only the latest (topmost) entry body is translated (the version header line is never included in translations). See [Upload Tool &mdash; Change Notes](Upload-Tool#change-notes) for the file format.

Translated change notes are written to `assets/workshop/translations/change-notes_<lang>.txt`.

## Caching

Translation hashes are stored in `tools/dependencies/.translate_hashes.json`. Only changed content is re-translated.

- **Localization:** Keys unchanged since last translation are skipped.
- **Workshop descriptions:** Re-translated only when the `.bbcode` file changes or when the selected translation provider changes.
- **Workshop titles:** Re-translated when the source title or the selected translation provider changes.

Delete `.translate_hashes.json` to force a full re-translation.

## API Limits

- **DeepL free tier:** 500,000 characters per month.
- **Gemini free tier:** 20 requests per day. This allows roughly 2 workshop descriptions or 1 title+description per day. Localization uses far more requests and will exceed the free tier quickly.
- Gemini generally performs better than DeepL for workshop page translations.
