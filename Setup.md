# Setup

## Automatic Setup

`setup.py` copies all toolkit files into your mod folder and adds the toolkit repository as a Git remote. Having the remote lets you update the toolkit later by merging from the `toolkit-release` branch.

1. **Push your mod to a Git repository:**
   - **Existing mods:** If you haven't already, push your mod to a Git repository.
   - **New mods:** Create, initialize, and push a new empty Git repo in the Europa Universalis V `mod/` folder.

2. **From the root of your mod folder, run:**
   ```bash
   curl.exe -sL https://raw.githubusercontent.com/Europa-Universalis-5-Modding-Co-op/community-mod-toolkit/toolkit-release/tools/setup.py -o setup.py
   python setup.py
   ```

The script will not overwrite existing files and is safe to run on existing repositories. After running, it deletes itself and installs the Python dependencies automatically.

## Manual Setup

1. Copy any files you want from the `toolkit-release` branch into your mod folder.
2. Install the Python dependencies:
   ```bash
   pip install -r tools/dependencies/requirements.txt
   ```

Without the toolkit remote, you will need to manually check and copy over updates. If you are familiar with Git, you can also manually add the remote for ease of updating.

## Updating

If you used the automatic setup, update the toolkit by merging from the remote:
```bash
git fetch community-mod-toolkit
git merge community-mod-toolkit/toolkit-release --allow-unrelated-histories
```
