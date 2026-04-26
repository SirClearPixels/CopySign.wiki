# Folia and Paper Compatibility

CopySign 2.3.0 declares `folia-supported: true` and uses a region-aware scheduler abstraction (`SchedulerUtil`) so the same JAR runs cleanly on both Paper and Folia.

## Server software matrix

| Server | Supported | Notes |
|---|---|---|
| **Paper** | ✅ Full support | Primary development target |
| **Folia** | ✅ Full support | Region-aware scheduling via `SchedulerUtil` |
| **Purpur** | ✅ Should work | Paper fork — not actively tested but no Paper-specific APIs are used outside the standard API surface |
| **Spigot** | ⚠️ Limited | The plugin will load but lacks Paper-only features. Not actively tested. |
| **Bukkit / CraftBukkit** | ❌ Not supported | Missing required APIs |

## Minecraft version matrix

| Minecraft | Status |
|---|---|
| **1.21.11** | ✅ Tested (compiled against Paper API 1.21.11) |
| **1.21.4 – 1.21.10** | ✅ Backwards-compatible (registry-based sound lookup, capability detection) |
| **1.21.0 – 1.21.3** | ⚠️ Likely works, untested |
| **1.20.x and earlier** | ❌ Not supported (sign API differences) |

## Java version

Java **21+** is required. The JAR is compiled for Java 21 bytecode.

## What "Folia support" means in practice

- All scheduling goes through `SchedulerUtil`, which picks the right scheduler at runtime:
  - On **Paper**: `BukkitScheduler` (global)
  - On **Folia**: `RegionScheduler`, `EntityScheduler`, `GlobalRegionScheduler`, or `AsyncScheduler` depending on what the task touches
- File I/O for player libraries and templates is async (when `performance.async-operations: true`, the default)
- No global state is mutated from region threads without proper scheduling

## What's logged on startup

When the plugin enables, you'll see a capability summary in the console — server software, version, sound registry status, scheduler type, and whether NBT-API and WorldGuard are detected. Use this to verify your environment is set up correctly. Enable `general.debug: true` for extra detail.

## Known limitations

- **WorldGuard on Folia**: WorldGuard's Folia support is provided by the `folia-supported.jar` build of WorldGuard. CopySign respects WG checks via the standard API, but ensure you're using a WG build that supports Folia if you run both.
- **bStats on Folia**: bStats is loaded normally; data still uploads correctly.

## Reporting compatibility issues

If you hit a region-thread access exception or a `ClassNotFoundException` related to scheduling, please open an issue at https://github.com/SirClearPixels/CopySign/issues with:

- Server software + version (e.g. `Folia 1.21.11-77`)
- Minecraft version
- Full stack trace
- `general.debug: true` console output around the error
