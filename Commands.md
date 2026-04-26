# Commands

Base command: `/copysign` — alias `/cs`.

All command syntax assumes you have the relevant permission. See [Permissions](Permissions) for what each one requires.

## Toggle and utility

| Command | Description |
|---|---|
| `/copysign on` | Enable sign-copy feature for yourself |
| `/copysign off` | Disable sign-copy feature for yourself |
| `/copysign clear` | Clear stored NBT sign data from the sign item in your hand |
| `/copysign confirm` | Confirm a pending destructive action (e.g. template deletion) |
| `/copysign cancel` | Cancel a pending destructive action |
| `/copysign reload` | Reload `config.yml` and `messages.yml` without restarting |

## Personal sign library

| Command | Description |
|---|---|
| `/copysign save <name>` | Save the sign data on your held sign to your personal library under `<name>` |
| `/copysign load <name>` | Apply a saved sign from your library onto the sign item in your hand |
| `/copysign delete <name>` | Delete a saved sign from your library |
| `/copysign library` | Open the GUI browser for your personal library |

See [Sign Library](Sign-Library) for the full workflow, naming rules, and storage limits.

## Server templates

| Command | Description |
|---|---|
| `/copysign templates` | Show available template subcommands |
| `/copysign templates list` | Open the GUI browser for server-wide templates |
| `/copysign templates use <name>` | Apply a server template onto the sign in your hand |
| `/copysign templates create <name>` | Create a server template from your held sign (must have copied data) |
| `/copysign templates delete <name> [-force]` | Delete a server template; `-force` skips the confirmation prompt |

See [Server Templates](Server-Templates) for the admin workflow.

## Tab completion

Tab completion is enabled for all subcommands and for player-library / server-template names you have permission to see. Names are filtered by permission — you won't see template names you can't use.

## Sign-copy interactions (not commands)

These are the in-world actions, controlled by `sign-interaction` in `config.yml`:

| Action | Default trigger |
|---|---|
| **Copy** an existing sign onto your held sign item | **Shift + left-click** the target sign while holding any sign item |
| **Paste** stored sign data when placing | Place the held sign item normally (sneaking is **not** required by default) |

Both behaviors can be toggled in [Configuration](Configuration#sign-interaction) — `require-sneak-to-copy` and `require-sneak-to-paste`.
