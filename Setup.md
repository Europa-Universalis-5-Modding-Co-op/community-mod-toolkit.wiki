## Automatic Setup

`setup.py` copies all toolkit files into your mod folder and links the toolkit's Git history. The link lets you update the toolkit later by merging from the `toolkit-release` branch. If your repository has an `origin` remote, the toolkit is also added as a fetch-only `cmt` remote.

1. **Prepare your mod folder:**
   - **New mods:** Create an empty folder in the Europa Universalis V `mod/` folder. The setup script initializes a Git repository in it.
   - **Existing mods:** The mod folder must be a Git repository with your work committed.

2. **From the root of your mod folder, run:**
   ```bash
   curl.exe -sL https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-toolkit/toolkit-release/tools/setup.py -o setup.py
   python setup.py
   ```

The script will not overwrite existing files and is safe to run on existing repositories. After running, it deletes itself and installs the Python dependencies automatically.

One of the files it adds is `.github/workflows/cmt-create-release.yml`, the [Release Workflow](Release-Workflow). Pushing it needs a credential allowed to write workflow files. SSH keys, GitHub Desktop and `gh` already are; a classic personal access token needs the `workflow` scope and a fine-grained one needs Contents and Workflows write access, or the push is rejected with `refusing to allow ... to create or update workflow`. The workflow does nothing until you configure a Workshop item ID and the Steam secrets, so deleting it is fine if you do not want it.

## Manual Setup

1. Copy any files you want from the `toolkit-release` branch into your mod folder.
2. Install the Python dependencies:
   ```bash
   pip install -r tools/dependencies/requirements.txt
   ```

You will need to manually check and copy over updates.

## Updating

If you used the automatic setup, update the toolkit by merging the latest release:
```bash
git fetch https://github.com/Europa-Universalis-5-Modding-Co-op/community-mod-toolkit.git toolkit-release
git merge FETCH_HEAD --no-edit
```
