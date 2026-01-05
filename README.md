# CS:S Autoexec

This repository contains autoexec files for Counter-Strike: Source.

## Installation Instructions

1. **Clone this repository** directly into your CS:S game directory:
   ```bash
	git init
	git remote add origin https://github.com/cmdNiels/autoexec-css
	git fetch --depth 1
	git reset --hard origin/master
   ```

2. **Launch CS:S** and the autoexec will be automatically loaded.

## Update Instructions

1. **Pull the latest changes** from your CS:S game directory:
   ```bash
   git pull origin master --depth 1 --force
   ```
   The `--force` flag ensures that any local changes are overwritten automatically.

2. **Replace existing files** automatically without prompts.

3. **Launch CS:S** to ensure the updated autoexec files are loaded.

## Directory Structure

This should be cloned into the CS:S game directory under:
```
Counter-Strike Source/game/csgo/cfg
```

You can find this by right-clicking the game in your Steam library and under "Manage" click "Browse local files".

## Notes

- Make sure to backup any existing configuration files before installation
- The autoexec files will be automatically executed when CS:S starts
- If you need to modify settings, edit the configuration files and restart the game

## Troubleshooting

If the autoexec doesn't load:
1. Verify the files are in the correct directory
2. Check that CS:S has proper file permissions
3. Restart CS:S completely
