The toolkit includes template files to help you get a new mod set up quickly. After running [setup](Setup), you'll have the following starter files to customize.

## metadata.json

`.metadata/metadata.json` &mdash; Pre-filled with placeholder values. Update the `name`, `id`, `short_description`, `supported_game_version`, and `tags` for your mod.

The template uses `[Mod Name] Dev` and `[modname].dev` as the name and ID. The ` Dev` / `.dev` suffixes let the [Upload Tool](Upload-Tool) distinguish between your development and release versions.

## Thumbnails

- `.metadata/thumbnail.png` &mdash; Default thumbnail used in-game and for dev uploads.
- `.metadata/thumbnail-release.png` &mdash; Used for release uploads (falls back to `thumbnail.png` if missing).
- `assets/images/thumbnail.psd` &mdash; Photoshop template for creating your own thumbnail.
- `assets/images/thumbnail-alt.psd` &mdash; Alternative Photoshop template.

## Localization

`main_menu/localization/english/tmp_l_english.yml` &mdash; Starter localization file showing the expected format:

```yaml
l_english:
 localization_key: "The Localization"
```

Rename and edit this file with your mod's localization keys. The [Translation Tool](Translation-Tool) will generate the other language files from your source language.

## Workshop Page

`assets/workshop/translations/translation_template.txt` &mdash; Controls the format of translated Workshop pages. Uses tokens like `$Translated-Title$`, `$Original-Title$`, `$Translated-Description$`, etc. See [Translation Tool &mdash; Template Tokens](Translation-Tool#template-tokens) for details.

## README

`README-TEMPLATE.md` &mdash; A readme template for your mod's GitHub repository with placeholder sections for mod name, description, Steam Workshop badge, and installation instructions. Rename to `README.md` when ready.

## Environment and Editor Config

- `.env-template` &mdash; Copy to `.env` and fill in your DeepL and/or Gemini API keys. See [Configuration](Configuration#env).
- `.editorconfig` &mdash; Enforces EU5 formatting conventions (CRLF line endings, tabs, UTF-8 with BOM). Most editors pick this up automatically.
- `.gitattributes` &mdash; Ensures CRLF line endings for all files except shell scripts (LF).
- `.gitignore` &mdash; Excludes IDE directories, `.env`, and Python cache from version control.
