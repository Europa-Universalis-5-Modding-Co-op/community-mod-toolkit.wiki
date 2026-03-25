The toolkit provides a complete mod template with everything needed to start a new EU5 mod. After running [setup](Setup) or downloading from the `toolkit-release` branch, you'll have the following files.

## Mod Metadata

`.metadata/metadata.json` &mdash; Pre-filled with placeholder values for `name`, `id`, `short_description`, `supported_game_version`, and all available `tags`. Update these for your mod.

```json
{
	"name": "[Mod Name] Dev",
	"id": "[modname].dev",
	"version": "0.1",
	"game_id": "eu5",
	"supported_game_version": "1.1.*",
	"short_description": "[Short Description]",
	"tags": ["Government and Estates", "Trade and Economics", "..."]
}
```

The ` Dev` / `.dev` suffixes let the [Upload Tool](Upload-Tool) distinguish between your development and release versions.

## Thumbnails

- `.metadata/thumbnail.png` &mdash; Placeholder thumbnail displayed in-game and used for dev uploads.
- `.metadata/thumbnail-release.png` &mdash; Used for release uploads (falls back to `thumbnail.png` if missing).
- `assets/images/thumbnail.psd` &mdash; Template for creating your own thumbnail.
- `assets/images/thumbnail-alt.psd` &mdash; Alternative template.

These `.psd` templates can be edited with [Photopea](https://www.photopea.com/) (free, browser-based) or Adobe Photoshop.

## Localization

`main_menu/localization/english/tmp_l_english.yml` &mdash; Starter localization file showing the EU5 YAML format:

```yaml
l_english:
 localization_key: "The Localization"
```

Rename and edit this file with your mod's localization keys. The [Translation Tool](Translation-Tool) will generate the other language files from your source language.

## Workshop Page

`assets/workshop/workshop-description.bbcode` &mdash; A BBCode template for your Steam Workshop page with placeholder sections for overview, features, planned features, localizations, changelog, and compatibility. Uses `$item-id$` tokens that are automatically replaced with your Workshop item ID by the [Translation Tool](Translation-Tool) and [Upload Tool](Upload-Tool). Includes a `--NO-TRANSLATE-BELOW--` section with links to translated versions of the page.

`assets/workshop/translations/translation_template.txt` &mdash; Controls the format of translated Workshop pages. Uses tokens like `$Translated-Title$`, `$Original-Title$`, `$Translated-Description$`, etc. See [Translation Tool &mdash; Template Tokens](Translation-Tool#template-tokens) for details.

`assets/workshop/change-notes.bbcode` &mdash; Steam Workshop change notes. Supports versioned entries with `# v` headers (latest at top). See [Upload Tool &mdash; Change Notes](Upload-Tool#change-notes) for the format and how versioned entries are matched during upload and translation.

## Game Data

`in_game/common/dummy.txt` &mdash; Stub file to create the `in_game/` directory structure. Replace with your actual mod game data.

## Submod Example

`submods/submod-example/` &mdash; A complete example submod with its own metadata, thumbnail, and localization:

- `submods/submod-example/.metadata/metadata.json` &mdash; Submod metadata with a `dependency` relationship pointing to the primary mod.
- `submods/submod-example/.metadata/thumbnail.png` &mdash; Submod thumbnail.
- `submods/submod-example/main_menu/localization/english/tmp_l_english.yml` &mdash; Submod localization starter.

## README

`README.md` &mdash; A readme template for your mod's GitHub repository with `[Insert ...]` placeholders for mod name, description, and Steam Workshop link. Edit with your mod's details.

## Configuration

- `tools/config.toml` &mdash; Central toolkit configuration. See [Configuration](Configuration#configtoml).
- `.env-template` &mdash; Copy to `.env` and fill in your DeepL and/or Gemini API keys. See [Configuration](Configuration#env).

## Editor and Git Config

The toolkit includes `.editorconfig`, `.gitattributes`, `.gitignore`, and `.ignore` files that automatically enforce EU5 formatting conventions &mdash; handling UTF-8 BOM encoding, line endings, and indentation without any manual setup. See [Editor and Git Configuration](Editor-and-Git-Configuration) for details.

## License

`LICENSE` &mdash; GNU General Public License v3.0.
