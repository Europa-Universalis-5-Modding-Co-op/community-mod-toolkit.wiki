A community-driven toolkit for [Europa Universalis V](https://store.steampowered.com/app/3450310/Europa_Universalis_V/) modding. The tools share a common configuration (`tools/config.toml`) and project structure, so you can set up once and use any combination of them.

This toolkit is a companion to the [Community Mod Framework](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework) ([wiki](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/wiki)), which provides shared in-game features like the Community Mod Menu, Custom Alerts, Action Bar Elements, and more. The toolkit handles the development workflow (uploading, translating, project setup), while the framework provides the in-game systems.

## Features

| Feature | Description |
|---------|-------------|
| [Mod Template](Mod-Template) | Ready-to-use project structure with metadata, thumbnails, localization starters, Workshop page template, submod example, and README. |
| [Editor and Git Configuration](Editor-and-Git-Configuration) | Pre-configured `.editorconfig`, `.gitattributes`, `.gitignore`, and `.ignore` that automatically enforce EU5 formatting conventions (UTF-8 BOM, line endings, indentation). |
| [Upload Tool](Upload-Tool) | Build a minimal release folder and upload to Steam Workshop. Supports dev/release separation, workshop page updates, change notes, submods, and version-gated uploads. |
| [Translation Tool](Translation-Tool) | Auto-translate localization files and Workshop page titles/descriptions using DeepL or Gemini. Hash-based caching to skip unchanged content. |
| [GUI Update Tool](GUI-Update-Tool) | Track the vanilla GUI definitions your mod overrides and three-way merge vanilla changes into them after each game update. |
| [Release Workflow](Release-Workflow) | Publish to the Steam Workshop and cut a GitHub release from GitHub Actions, on a manual run or automatically on a push or merged pull request. Separate release and dev channels. |
| [CMM Visual Editor](CMM-Visual-Editor) | Browser-based visual editor for creating [Community Mod Menu](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/wiki/Community-Mod-Menu) settings without scripting by hand. |

## Requirements

- **Python 3.x** - Required for running the tools.
- **Git** - Required for version control and toolkit setup/updates.
- **Europa Universalis V** - The game this toolkit is designed for.

## Links

- [GitHub Repository](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-toolkit)
- [Community Mod Framework Wiki](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/wiki)
