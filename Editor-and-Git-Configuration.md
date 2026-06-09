The toolkit includes pre-configured editor and Git settings that automatically enforce EU5 modding conventions. These handle several common pain points &mdash; encoding issues, line ending mismatches, and inconsistent formatting &mdash; without requiring any manual setup.

## Why This Matters

EU5 has strict file format requirements that are easy to get wrong:

- **UTF-8 BOM encoding** &mdash; The Paradox engine requires a [byte order mark](https://en.wikipedia.org/wiki/Byte_order_mark) (BOM) on all `.txt`, `.yml`, and `.gui` files. Without it, files may fail to load silently. Most editors default to plain UTF-8, so modders frequently lose the BOM when saving files and then struggle to figure out why their changes aren't working.
- **LF line endings** - EU5 uses Unix-style (LF) line endings. Mixed line endings cause subtle parsing issues.
- **Indentation** &mdash; Paradox script files use tabs, but localization YAML uses 1-space indentation. Getting this wrong leads to broken localizations.

The `.editorconfig` and `.gitattributes` files included in the toolkit handle all of this automatically, so you can focus on modding instead of fighting your editor.

## .editorconfig

[EditorConfig](https://editorconfig.org/) is a standard for defining editor settings per-project. The toolkit's `.editorconfig` enforces all EU5 formatting conventions:

| Rule | Files | What It Does |
|------|-------|--------------|
| `charset = utf-8-bom` | `.txt`, `.yml`, `.gui` | Ensures the UTF-8 BOM that the Paradox engine requires. Your editor will automatically save these files with the correct encoding. |
| `end_of_line = lf` | All files | Unix-style LF line endings (except batch files). |
| `end_of_line = crlf` | `.bat`, `.cmd` | Windows batch files, which can misbehave with LF. |
| `indent_style = tab` | Most files | Tabs for Paradox script files. |
| `indent_style = space`, `indent_size = 1` | `.yml`, `.bbcode` | 1-space indentation for localization YAML and Workshop BBCode. |
| `insert_final_newline = true` | All files | Adds a trailing newline, a common best practice. |
| `trim_trailing_whitespace = true` | All files | Removes trailing whitespace. |

### IDE Support

EditorConfig is widely supported, but not every editor has it built in:

- **JetBrains IDEs** (IntelliJ, Rider, etc.) &mdash; Built-in support. Works out of the box, no setup needed.
- **VS Code** &mdash; Requires the [EditorConfig for VS Code](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig) extension. Once installed, it works automatically.
- **Other editors** &mdash; See the [EditorConfig site](https://editorconfig.org/) for a full list of supported editors and plugins.

## .gitattributes

Ensures consistent line endings at the Git level, regardless of what operating system contributors use:

```
* text=auto eol=lf
*.sh text eol=lf
*.bat text eol=crlf
*.cmd text eol=crlf
```

This normalizes all files to LF on checkout (matching what EU5 expects), while keeping Windows batch files as CRLF. This works independently of `.editorconfig`; even if a contributor doesn't have EditorConfig support, Git will still normalize the line endings.

## .gitignore

Excludes files that shouldn't be committed:

- IDE directories (`.vscode/`, `.idea/`)
- `.env` (contains API keys &mdash; never commit this)
- Python cache (`__pycache__/`)
- macOS files (`.DS_Store`)
- `local/` directory (for files you want to keep locally but not track)

## .ignore

A separate search-ignore file used by tools like [ripgrep](https://github.com/BurntSushi/ripgrep). Less aggressive than `.gitignore` &mdash; some files shouldn't be committed but should still appear in search results (e.g., `local/` files that you may want to reference).
