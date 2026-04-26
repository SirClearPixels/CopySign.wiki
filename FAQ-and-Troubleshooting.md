# FAQ and Troubleshooting

## FAQ

### Does CopySign work on Folia?
Yes — CopySign 2.3.0 declares `folia-supported: true` and uses region-aware scheduling. See [Folia and Paper Compatibility](Folia-and-Paper-Compatibility).

### Does it work with hanging signs?
Yes. Hanging signs (introduced in 1.20) are fully supported. By default, `features.strict-sign-type: true` enforces matching types — a regular-sign template only pastes onto regular signs, and hanging onto hanging. Set `strict-sign-type: false` if you want to mix them.

### Does it work with Pale Oak signs (1.21+)?
Yes. `PALE_OAK_SIGN`, `PALE_OAK_WALL_SIGN`, `PALE_OAK_HANGING_SIGN`, and `PALE_OAK_WALL_HANGING_SIGN` are all in the default allow-list.

### Are colors and formatting preserved?
Yes, including `&` color codes, formatting like `&l` (bold), and per-side glow state. The player must have `copysign.copycolor` (and `copysign.copyglow` for glow) for those to be copied.

### Can I disable copying without uninstalling?
Yes — set `features.sign-copy: false` in `config.yml` and reload. Or revoke `copysign.use` from your players.

### Where is the data stored?
- Personal libraries: `plugins/CopySign/players/<uuid>.yml`
- Server templates: `plugins/CopySign/templates.yml`
- Player toggle states: stored in player data files
- Backups: `plugins/CopySign/backups/` (when enabled)

### Can a player exceed `library.max-saved-signs`?
Only if they have `copysign.library.unlimited`, or one of the `copysign.library.limit.X` nodes set higher than the global cap. See [Sign Library — Storage limits](Sign-Library#storage-limits).

### Does it collect any personal data?
No. bStats collects only anonymous server-level info (server version, plugin version, player count buckets, etc.) — no IPs, no UUIDs, no sign content. Set `metrics.enabled: false` to opt out.

---

## Troubleshooting

### Plugin fails to load — "NBTAPI not found"
NBT-API is a **hard dependency**. Download it from https://www.spigotmc.org/resources/nbt-api.7939/ and put `NBTAPI-X.X.X.jar` in your `plugins/` folder, then restart.

### "No permission" message in-game
Every CopySign permission defaults to `op`. Non-op players need explicit grants from your permission plugin (LuckPerms, etc.). Minimum: `copysign.use`. See [Permissions](Permissions) for the full list and recommended groups.

### Shift + left-click does nothing
Check, in order:

1. `/copysign on` — feature must be enabled for the player
2. The player has `copysign.use` and the relevant `copysign.copy.regular` / `copysign.copy.hanging` node
3. The player is holding a sign item in their main hand
4. The target block is actually a sign (and is in `sign-types.allowed`)
5. `features.sign-copy: true` in config
6. WorldGuard isn't blocking it (if installed) — try `copysign.bypass.worldguard` to test

Enable `general.debug: true` and watch the console — sign operations log there.

### Pasting doesn't apply text
1. Confirm the held sign actually has copied data — check the item lore for a preview, or run `/copysign clear` and try again
2. If `sign-interaction.require-sneak-to-paste: true`, you must sneak while placing
3. Verify the target sign type is allowed (`features.strict-sign-type` may block hanging↔regular)
4. Check `copysign.paste.regular` / `copysign.paste.hanging` permission

### `/copysign save` says "library full"
The player has hit their library cap. Either:
- Delete some entries: `/copysign delete <name>`
- Grant a higher `copysign.library.limit.X` node, or `copysign.library.unlimited`
- Raise the global `library.max-saved-signs` in `config.yml`

### `/copysign templates create` says "no sign data"
The held sign item must already have copied NBT data. Shift + left-click an existing sign first to copy it, **then** run the template create command.

### Confirmation prompt times out before I can confirm
Default window is 30 seconds (`general.confirmation-timeout`). Either:
- Increase the timeout in config
- Use `-force` on `/copysign templates delete <name> -force` to skip the prompt

### Sounds aren't playing
1. `sign-interaction.sounds.enabled: true`?
2. Are the configured sound names valid for your Minecraft version? CopySign uses registry lookup, so any valid sound on your version should work — invalid names are logged on startup
3. Player's client volume settings (master / blocks)

### Folia: "Cannot run task synchronously from region thread"
This shouldn't happen in 2.3.0 — all scheduling goes through `SchedulerUtil`. If you see this, please open an issue with the full stack trace, your server version, and `general.debug: true` console output.

### Config changes aren't taking effect after `/copysign reload`
A few changes need a full server restart — see [Configuration — Reload notes](Configuration#reload-notes). Specifically: `features.*` master toggles and `metrics.enabled`.

### Lost player libraries after a crash
Check `plugins/CopySign/backups/` — CopySign keeps `storage.backup.max-backups` rotating copies (default 5). Restore the most recent backup over the corrupted file.

---

## Still stuck?

Open an issue at https://github.com/SirClearPixels/CopySign/issues. Include:

- Server software + version
- Minecraft version
- CopySign version (`/copysign reload` shows it; or check `plugin.yml`)
- The exact steps that reproduce the problem
- Console output with `general.debug: true` enabled
- Any other plugins relevant (NBT-API version, WorldGuard, permission plugin)
