# Configuration

CopySign is configured through `plugins/CopySign/config.yml`. Use `/copysign reload` to apply changes without restarting (a few changes still need a full restart — noted below).

This page walks through each section in the order it appears in the file.

---

## general

```yaml
general:
  default-enabled: true
  check-for-updates: true
  debug: false
  confirmation-timeout: 30
```

| Key | Default | Effect |
|---|---|---|
| `default-enabled` | `true` | Whether sign-copying is on by default for new players. They can still toggle with `/copysign on/off`. |
| `check-for-updates` | `true` | Check for newer versions on startup. Console-only notification. |
| `debug` | `false` | Verbose logging — sign operations, cache usage, etc. Turn on when reporting issues. |
| `confirmation-timeout` | `30` | Seconds a player has to type `/copysign confirm` for destructive actions like template deletion. |

---

## features — master toggles

```yaml
features:
  sign-copy: true
  sign-library: true
  copy-colors: true
  copy-glow: true
  strict-sign-type: true
  clear-command: true
  server-templates: true
```

Each toggle disables the entire subsystem regardless of permissions. Useful for shrinking the plugin's footprint on minimal servers.

| Key | Effect when `false` |
|---|---|
| `sign-copy` | All sign copying is disabled |
| `sign-library` | Personal library commands stop working |
| `copy-colors` | Text colors are stripped on copy even if the player has the perm |
| `copy-glow` | Glow state is not copied |
| `strict-sign-type` | Allows pasting hanging-sign data onto regular signs (and vice versa) |
| `clear-command` | `/copysign clear` is removed |
| `server-templates` | All `/copysign templates …` subcommands stop working |

---

## library

```yaml
library:
  max-saved-signs: 50
  allow-overwrite: false
  gui:
    title: "&b&lSign Library"
    rows: 6
    show-preview: true
```

| Key | Default | Effect |
|---|---|---|
| `max-saved-signs` | `50` | Per-player cap. `-1` = unlimited (also requires `copysign.library.unlimited`). Per-player `copysign.library.limit.X` nodes override this. |
| `allow-overwrite` | `false` | If `true`, `/copysign save <name>` overwrites an existing entry; if `false`, the player must `/copysign delete` first. |
| `gui.title` | `&b&lSign Library` | GUI title — supports `&` color codes. |
| `gui.rows` | `6` | GUI height (1–6). 6 rows = 54 slots. |
| `gui.show-preview` | `true` | Show a snippet of saved sign text in the item lore. |

---

## cooldowns

```yaml
cooldowns:
  copy: 0
  paste: 0
  save: 2
  load: 1
  delete: 3
  clear: 1
  library: 1
```

All values are in seconds. `0` disables the cooldown for that action. Players with `copysign.bypass.cooldowns` skip all of them.

---

## sign-interaction

```yaml
sign-interaction:
  require-sneak-to-copy: true
  require-sneak-to-paste: false
  sounds:
    enabled: true
    copy: "BLOCK_NOTE_BLOCK_PLING"
    paste: "BLOCK_NOTE_BLOCK_CHIME"
    save: "ENTITY_EXPERIENCE_ORB_PICKUP"
    error: "BLOCK_NOTE_BLOCK_BASS"
```

| Key | Effect |
|---|---|
| `require-sneak-to-copy` | If `true`, a player must hold shift while left-clicking to copy. |
| `require-sneak-to-paste` | If `true`, paste only triggers when sneaking during placement. |
| `sounds.enabled` | Master toggle for all sound feedback. |
| `sounds.copy` / `paste` / `save` / `error` | Bukkit `Sound` enum names. Use `""` to disable a single sound. |

CopySign 2.3.0 uses **registry-based sound lookup**, so any sound name valid on your Minecraft version will work.

---

## sign-types

```yaml
sign-types:
  allowed:
    - "OAK_SIGN"
    - "OAK_WALL_SIGN"
    # …all wood types, hanging variants, PALE_OAK_*, etc.
```

Whitelist of `Material` names that may be copied/pasted. Remove a line to forbid that sign type. If the list is empty, all sign types are allowed.

The default ships with **every wood type plus all hanging variants and PALE_OAK** (1.21+).

---

## storage

```yaml
storage:
  auto-save-interval: 5
  backup:
    enabled: true
    max-backups: 5
    on-startup: true
```

| Key | Default | Effect |
|---|---|---|
| `auto-save-interval` | `5` | Minutes between background flushes of player libraries to disk. `0` = save only on shutdown. |
| `backup.enabled` | `true` | Keep rotating backups of player data files. |
| `backup.max-backups` | `5` | How many old copies to retain per file. |
| `backup.on-startup` | `true` | Take an extra backup at server start. |

---

## protection

```yaml
protection:
  respect-worldguard: true
  max-sign-text-length: 15
  validate-text-content: true
```

| Key | Effect |
|---|---|
| `respect-worldguard` | If WorldGuard is installed, copy/paste respects region permissions. |
| `max-sign-text-length` | Per-line character cap when validating sign data. Minecraft's built-in default is 15. |
| `validate-text-content` | Validate sign text against any blocked-word lists configured by other plugins. |

---

## performance

```yaml
performance:
  cache-toggle-states: true
  async-operations: true
  cache-expiry-seconds: 30
```

| Key | Effect |
|---|---|
| `cache-toggle-states` | Keep player on/off states in RAM; persist on quit and shutdown. |
| `async-operations` | Use async I/O for save/load. **Highly recommended.** Folia uses async-safe scheduling automatically. |
| `cache-expiry-seconds` | How long copied sign data lives in memory after copy. Lower = less RAM, higher = more forgiving for slow players. |

---

## templates

```yaml
templates:
  require-confirmation-on-delete: true
  max-name-length: 32
  allow-special-characters: false
  hide-system-templates-in-tab: false
  system-template-prefix: "system_"
```

| Key | Effect |
|---|---|
| `require-confirmation-on-delete` | Prompt for `/copysign confirm` before deleting a template. |
| `max-name-length` | Max characters in a template name. |
| `allow-special-characters` | Allow non-alphanumeric chars in names. |
| `system-template-prefix` | Names starting with this string are treated as system/built-in templates. |

---

## validation

```yaml
validation:
  max-sign-name-length: 32
  reserved-names:
    - "template"
    - "system"
    - "default"
    - "confirm"
    - "cancel"
    - "list"
    - "create"
    - "delete"
    - "use"
  gui-min-rows: 1
  gui-max-rows: 6
```

Reserved names cannot be used for personal saved signs or server templates — they collide with subcommand keywords.

---

## metrics

```yaml
metrics:
  enabled: true
```

bStats anonymous usage stats. **No personal data, IP addresses, or sign content is ever collected.** View aggregate data at https://bstats.org/plugin/bukkit/CopySign. Set to `false` to opt out.

---

## Reload notes

`/copysign reload` re-reads `config.yml` and `messages.yml` and applies most changes immediately. The following require a **full server restart**:

- Changing `features.*` master toggles (commands need to re-register)
- Changing `metrics.enabled` (bStats only initializes on enable)
