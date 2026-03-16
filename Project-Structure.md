# Project Structure

```text
my-mod/
├── .metadata/                      # Mod metadata and thumbnails
│   ├── metadata.json                # Mod identity (name, id, version, tags)
│   ├── thumbnail.png                # Default/dev thumbnail
│   └── thumbnail-release.png        # Release thumbnail (optional)
├── assets/                         # Source assets
│   ├── images/                      # PSD templates, source images
│   └── workshop/                    # Workshop page content
│       ├── workshop-description.bbcode  # Workshop description (BBCode)
│       └── translations/            # Translated workshop pages (generated)
├── in_game/                        # EU5 mod game data
│   └── common/                      # Game files (scripted effects, etc.)
├── main_menu/
│   └── localization/                # YAML localization files
│       ├── english/                  # Source language (default)
│       ├── french/                   # Generated translations
│       ├── german/
│       └── ...                       # 11 languages total
├── submods/                        # Independent sub-mods (optional)
│   └── my_submod/
│       ├── .metadata/
│       ├── in_game/
│       ├── main_menu/localization/
│       └── workshop/
├── tools/                          # Automation scripts and dependencies
│   ├── dependencies/                # Requirements, SteamworksPy DLLs, steamworks module
│   ├── cmm-visual-editor.bat        # CMM Visual Editor launcher
│   ├── config.toml                  # Shared configuration
│   ├── upload.py                    # Workshop upload tool
│   └── translate.py                 # Translation tool
├── .editorconfig                   # Editor settings for EU5 conventions
├── .gitattributes                  # Line ending enforcement
├── .gitignore
└── .env                            # API keys (not tracked)
```

## Formatting Conventions

- **Line endings:** CRLF everywhere except shell scripts (LF). Enforced via `.gitattributes` and `.editorconfig`.
- **Indentation:** Tabs for most files; spaces for YAML (1-space indent) and BBCode (1-space indent).
- **Encoding:** UTF-8 with BOM.
- **Localization YAML:** Header line `l_[language_id]:`, then indented key-value pairs. Not standard YAML &mdash; parsed with regex.

## Supported Languages

english, french, german, spanish, polish, russian, simp_chinese, turkish, braz_por, japanese, korean
