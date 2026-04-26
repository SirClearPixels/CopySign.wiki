# Server Templates

Server templates are **admin-managed sign designs available to every player** who has the relevant permissions. Use them for standardized signage like spawn welcomes, shop headers, rule signs, region markers, etc.

For each player's own private collection, see [Sign Library](Sign-Library).

## Workflow

### Creating a template (admin)

1. Hold a sign item, shift + left-click an existing sign to copy it (just like personal library)
2. Run `/copysign templates create <name>`

```
/copysign templates create welcome-spawn
/copysign templates create shop-header
/copysign templates create rules-section1
```

Requires `copysign.templates.create`.

### Using a template (any permitted player)

1. Hold a blank sign item
2. `/copysign templates use <name>`
3. Place the sign — template applies on placement

Requires `copysign.templates.use`.

### Browsing templates (GUI)

```
/copysign templates list
```

Opens a chest GUI showing every available template. Click to apply onto held sign. Templates the player can't use (per permission) are hidden.

### Deleting a template

```
/copysign templates delete <name>
```

By default this prompts: `/copysign confirm` to proceed (within `general.confirmation-timeout` seconds, default 30) or `/copysign cancel` to abort. Skip the prompt with:

```
/copysign templates delete <name> -force
```

Requires `copysign.templates.delete`.

## Naming rules

Same rules as personal library names — see [Sign Library — Naming rules](Sign-Library#naming-rules). Additionally, names beginning with `templates.system-template-prefix` (default `system_`) are treated as system / built-in templates.

## Sign-type validation

When a player runs `/copysign templates use <name>`, the held sign type is checked against the template type. With `features.strict-sign-type: true` (default), a hanging-sign template can only be applied to a hanging sign, and a regular template only to a regular sign. Set to `false` to allow cross-type pasting.

## Where data is stored

Server templates live in `plugins/CopySign/templates.yml` (single file, server-wide). Backups rotate per `storage.backup.*` settings.

## Permissions recap

| Node | Allows |
|---|---|
| `copysign.templates` | General access |
| `copysign.templates.view` | Open the templates GUI |
| `copysign.templates.use` | Apply a template onto a sign |
| `copysign.templates.create` | Create new templates |
| `copysign.templates.edit` | Edit existing templates |
| `copysign.templates.delete` | Delete templates |

See [Permissions](Permissions#server-templates) for details and defaults.

## Tips

- Use a consistent prefix for related templates (e.g. `shop-`, `region-`, `rules-`) — tab completion groups them naturally
- Use the `system_` prefix for templates you don't want regular players poking at, then turn on `templates.hide-system-templates-in-tab` to keep tab completion clean
- For one-off custom signs that don't need to be server-wide, use the personal [Sign Library](Sign-Library) instead — keeps the template list focused
