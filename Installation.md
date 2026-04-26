# Installation

## Requirements

| | |
|---|---|
| **Minecraft** | 1.21.x (tested through 1.21.11; 1.21.4 backwards-compatible) |
| **Server software** | Paper, Folia, or compatible forks (Purpur, etc.) |
| **Java** | 21 or newer |
| **Required dependency** | [NBT-API](https://www.spigotmc.org/resources/nbt-api.7939/) v2.15.1+ |
| **Optional dependency** | [WorldGuard](https://enginehub.org/worldguard) — for region protection |

## Step 1 — Install dependencies

1. Download **NBT-API** from https://www.spigotmc.org/resources/nbt-api.7939/
2. Drop `NBTAPI-X.X.X.jar` into your server's `plugins/` folder
3. *(Optional)* Drop **WorldGuard** in `plugins/` if you want region-aware protection
4. Start the server once so the dependencies load

## Step 2 — Install CopySign

1. Download `CopySign-2.3.0.jar` from the [Releases page](https://github.com/SirClearPixels/CopySign/releases)
2. Drop it into `plugins/`
3. Restart the server

A `plugins/CopySign/` folder will be created on first run, containing `config.yml`, `messages.yml`, and per-player data files.

## Step 3 — Verify

In-game, run `/copysign` — you should see the help / status output. In console, you should see `[CopySign] Enabled` (or similar) on startup.

## Step 4 — Grant permissions

Every CopySign permission defaults to `op`, so non-op players can't use anything until you grant them via your permission plugin (LuckPerms, etc.). The minimum useful permission is `copysign.use`.

See the [Permissions](Permissions) page for the full list and recommended permission groups.

## Updating

1. Stop the server
2. Replace the old `CopySign-X.Y.Z.jar` with the new one
3. Start the server

`config.yml` is not overwritten on update. Check release notes for any new keys you may want to add manually.

## Uninstall

1. Stop the server
2. Delete `plugins/CopySign.jar`
3. *(Optional)* Delete `plugins/CopySign/` to wipe all saved data

Player libraries and server templates live in `plugins/CopySign/` — back this folder up before deleting if you may want to restore later.
