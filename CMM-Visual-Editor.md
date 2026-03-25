A browser-based visual editor for creating mod settings in the [Community Mod Menu (CMM)](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/wiki/Community-Mod-Menu) without writing code. It generates all necessary Paradox script and localization files automatically.
![CMM Visual Editor](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmm/CMM_Visual_Editor.png)

Supported setting types: toggle, button, numeric, slider, dropdown, text, and settings list &mdash; with per-mod tabs, groups, search, and global settings with host-only access in multiplayer.

For full CMM documentation, see the [Community Mod Framework wiki](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/wiki/CMM-Visual-Editor).

## Usage

Double-click `tools/cmm-visual-editor.bat`, or run from the terminal:
```bash
tools\cmm-visual-editor.bat
```

| Flag | Effect |
|------|--------|
| `--update` | Force reinstall the latest version |
| `--dev` | Use the dev branch |

The launcher automatically installs Python and pipx if needed, and installs/updates the editor via pipx from the [Community Mod Framework](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework) repository.

## Self-Update

The launcher has a self-update mechanism. It compares its `BAT_VERSION` against the remote version and prompts to update if a newer version is available.
