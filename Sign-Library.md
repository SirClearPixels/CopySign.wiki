# Sign Library

The Sign Library is each player's **personal**, persistent collection of saved sign designs. Saved signs survive server restarts and can be loaded onto any blank sign item.

For server-wide templates managed by admins, see [Server Templates](Server-Templates).

## Workflow

### Saving a sign

1. Hold any sign item
2. Shift + left-click an existing sign in the world to copy it
3. Run `/copysign save <name>` — the held sign's NBT data is saved to your library under `<name>`

```
/copysign save welcome-spawn
/copysign save shop-header
/copysign save rules-section1
```

### Loading a saved sign

1. Hold a blank sign item
2. Run `/copysign load <name>`
3. Place the sign — text, colors, and glow are applied automatically

### Deleting

```
/copysign delete <name>
```

### GUI browser

```
/copysign library
```

Opens a chest GUI showing every saved sign as an item. **Click** to load it onto your held sign. **Right-click** to delete (subject to your permissions). The GUI's title and size are configurable — see [Configuration](Configuration#library).

## Storage limits

A player's cap is determined in this order:

1. `copysign.library.unlimited` → no limit
2. Highest of any `copysign.library.limit.X` nodes the player holds (5, 10, 25, 50, 75, 100)
3. The global `library.max-saved-signs` value in `config.yml` (default `50`)

When a player hits their cap, save attempts are rejected with an error message.

## Naming rules

- Max length: `validation.max-sign-name-length` (default `32`)
- Cannot match any name in `validation.reserved-names` (defaults: `template`, `system`, `default`, `confirm`, `cancel`, `list`, `create`, `delete`, `use`)
- Allowed characters: alphanumeric, hyphens, underscores. Special characters depend on `templates.allow-special-characters` setting.

## Overwrite behavior

By default (`library.allow-overwrite: false`), `/copysign save <name>` fails if `<name>` already exists — the player must `/copysign delete <name>` first. Set `allow-overwrite: true` in `config.yml` to allow silent overwrites.

## Where data is stored

Each player's library lives in `plugins/CopySign/players/<uuid>.yml`. CopySign auto-saves every `storage.auto-save-interval` minutes (default 5) and on player quit / server shutdown. Backups rotate per `storage.backup.*` settings.

## Common commands recap

| Command | What it does |
|---|---|
| `/copysign save <name>` | Save held sign to library |
| `/copysign load <name>` | Apply saved sign to held sign item |
| `/copysign delete <name>` | Remove from library |
| `/copysign library` | Open GUI browser |

## Required permissions

Minimum: `copysign.library` plus the specific action node (`copysign.library.save`, `.load`, `.delete`, `.view`). See [Permissions](Permissions#personal-sign-library).
