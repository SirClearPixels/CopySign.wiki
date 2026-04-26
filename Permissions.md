# Permissions

Every CopySign permission defaults to **`op`** unless noted as **`false`**. To open features to non-op players, grant the relevant nodes through your permission plugin (LuckPerms, etc.).

## Base permissions

| Node | Default | Allows |
|---|---|---|
| `copysign.use` | op | Basic sign copy/paste — minimum required to use the plugin |
| `copysign.admin` | op | Full administrative access to all CopySign features |
| `copysign.reload` | op | Run `/copysign reload` |

## Feature-specific

| Node | Default | Allows |
|---|---|---|
| `copysign.copycolor` | op | Copy sign **text colors** |
| `copysign.copyglow` | op | Copy sign **glow state** (front + back) |
| `copysign.copy.regular` | op | Copy from regular standing/wall signs |
| `copysign.copy.hanging` | op | Copy from hanging signs |
| `copysign.paste.regular` | op | Paste onto regular signs |
| `copysign.paste.hanging` | op | Paste onto hanging signs |

## Personal sign library

| Node | Default | Allows |
|---|---|---|
| `copysign.library` | op | General access to library features |
| `copysign.library.save` | op | Save signs to personal library |
| `copysign.library.load` | op | Load signs from personal library |
| `copysign.library.delete` | op | Delete signs from personal library |
| `copysign.library.view` | op | View personal library GUI |
| `copysign.library.unlimited` | false | Bypass storage limits entirely |
| `copysign.library.limit.5` | false | Cap personal library at 5 saved signs |
| `copysign.library.limit.10` | false | Cap at 10 |
| `copysign.library.limit.25` | false | Cap at 25 |
| `copysign.library.limit.50` | false | Cap at 50 |
| `copysign.library.limit.75` | false | Cap at 75 |
| `copysign.library.limit.100` | false | Cap at 100 |

When a player holds multiple `copysign.library.limit.X` nodes, the **highest value wins**. If they hold `copysign.library.unlimited`, no limit applies. If none of these nodes are granted, the global cap from `library.max-saved-signs` in `config.yml` applies.

## Server templates

| Node | Default | Allows |
|---|---|---|
| `copysign.templates` | op | General access to server templates |
| `copysign.templates.view` | op | View the templates GUI |
| `copysign.templates.use` | op | Apply a template onto a sign |
| `copysign.templates.create` | op | Create new server templates |
| `copysign.templates.edit` | op | Edit existing server templates |
| `copysign.templates.delete` | op | Delete server templates |

## Bypass nodes

These default to **`false`** — must be explicitly granted.

| Node | Allows |
|---|---|
| `copysign.bypass.cooldowns` | Skip all command cooldowns |
| `copysign.bypass.limits` | Bypass various plugin limits |
| `copysign.bypass.worlds` | Use CopySign in worlds where it's been disabled |
| `copysign.bypass.worldguard` | Bypass WorldGuard region checks (admin/moderator use) |

## Suggested permission groups

```yaml
# Basic player — can copy/paste plain text only
copysign_basic:
  permissions:
    - copysign.use
    - copysign.copy.regular
    - copysign.paste.regular

# Trusted builder — colors, glow, personal library
copysign_builder:
  permissions:
    - copysign.use
    - copysign.copycolor
    - copysign.copyglow
    - copysign.copy.regular
    - copysign.copy.hanging
    - copysign.paste.regular
    - copysign.paste.hanging
    - copysign.library
    - copysign.library.save
    - copysign.library.load
    - copysign.library.delete
    - copysign.library.view
    - copysign.library.limit.50

# Staff — everything including templates and reload
copysign_staff:
  permissions:
    - copysign.admin
    - copysign.reload
    - copysign.templates
    - copysign.templates.create
    - copysign.templates.edit
    - copysign.templates.delete
    - copysign.bypass.cooldowns
```

Or grant `copysign.*` for full access (LuckPerms wildcard).
