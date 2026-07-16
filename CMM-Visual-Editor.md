A browser-based visual editor for creating mod settings in the [Community Mod Menu (CMM)](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/wiki/Community-Mod-Menu) without scripting by hand. It generates all necessary script and localization files automatically.
![CMM Visual Editor](https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/main/assets/images/cmm/CMM_Visual_Editor.png)

Supported setting types: toggle, button, numeric, slider, dropdown, text, and settings list - with per-mod tabs, groups, search, and global settings with host-only access in multiplayer.

For full CMM documentation, see the [Community Mod Framework wiki](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework/wiki/CMM-Visual-Editor).

## Usage

Double-click `tools/cmm-visual-editor.bat`, or run from the terminal:
```bash
tools\cmm-visual-editor.bat
```

The launcher opens the mod it is inside, regardless of the directory it is run from. Relaunching for the same mod asks to replace the running editor; editors for other mods are left running and the new launch uses the next free port. Closing the editor's last browser tab stops it.

| Flag | Effect |
|------|--------|
| `--update` | Force reinstall the latest version |
| `--dev` | Use the dev branch |

The launcher automatically installs Python and pipx if needed, and installs/updates the editor via pipx from the [Community Mod Framework](https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-framework) repository.

## Self-Update

The launcher prompts to update itself when a newer version is available.
