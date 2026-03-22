A community-driven toolkit for [Europa Universalis V](https://store.steampowered.com/app/3450310/Europa_Universalis_V/) modding. It provides a mod template, [editor and Git configuration](Editor-and-Git-Configuration) that automatically enforces EU5 formatting conventions (UTF-8 BOM, line endings, indentation), and a set of integrated tools for automating common tasks like Steam Workshop uploads and localization translation.

The tools share a common configuration (`tools/config.toml`) and project structure, so you can set up once and use any combination of them.

This toolkit is a companion to the [Community Mod Framework](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework) ([wiki](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/wiki)), which provides shared in-game features like the Community Mod Menu, Custom Alerts, Action Bar Elements, and more. The toolkit handles the development workflow (uploading, translating, project setup), while the framework provides the in-game systems.

## Tools

| Tool | Description |
|------|-------------|
| [Upload Tool](Upload-Tool) | Build a minimal release folder and upload to Steam Workshop. Supports dev/release separation, workshop page updates, submods, and version-gated uploads. |
| [Translation Tool](Translation-Tool) | Auto-translate localization files and Workshop page titles/descriptions using DeepL or Gemini. Hash-based caching to skip unchanged content. |
| [CMM Visual Editor](CMM-Visual-Editor) | Browser-based visual editor for creating [Community Mod Menu](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/wiki/Community-Mod-Menu) settings without writing code. |

## Requirements

- **Python 3.x** &mdash; Required for running the tools.
- **Git** &mdash; Required for version control and toolkit setup/updates.
- **Europa Universalis V** &mdash; The game this toolkit is designed for.

## Links

- [GitHub Repository](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-toolkit)
- [Community Mod Framework Wiki](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/wiki)
