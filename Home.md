# CopySign Wiki

CopySign is a Paper / Folia plugin that lets players copy and paste sign text, colors, and per-side glow state with NBT data storage and a personal sign library system.

**Current version:** 2.3.0 — Minecraft 1.21.11, Folia support, per-side glow, Adventure Component API.

## Documentation

| | |
|---|---|
| [Installation](Installation) | Download, install dependencies, get the plugin running |
| [Commands](Commands) | Every `/copysign` command and its arguments |
| [Permissions](Permissions) | Every permission node and what it gates |
| [Configuration](Configuration) | Walkthrough of `config.yml` — every section explained |
| [Sign Library](Sign-Library) | Personal saved-sign system: save, load, GUI, limits |
| [Server Templates](Server-Templates) | Admin-managed sign templates available to all players |
| [Folia and Paper Compatibility](Folia-and-Paper-Compatibility) | What works on which server software, version matrix |
| [FAQ and Troubleshooting](FAQ-and-Troubleshooting) | Common issues and fixes |

## Quick start

1. Install [NBT-API](https://www.spigotmc.org/resources/nbt-api.7939/) (required dependency) and CopySign in your `plugins/` folder
2. Restart your server
3. In-game: `/copysign on`, hold a sign, **shift + left-click** an existing sign to copy, then place your sign to paste

For anything more, see the pages above.

## Reporting issues

Please open an issue at https://github.com/SirClearPixels/CopySign/issues with:
- Server software and version (Paper, Folia, Purpur, etc.)
- Minecraft version
- CopySign version
- Steps to reproduce
- Relevant console output (enable `general.debug: true` in `config.yml` for verbose logs)
