# Changelog

Newest first. Jars look like `fairstructureloot-1.0.2-Minecraft26.2.jar`. GitHub tags: `v1.0.2-mc26.2` (26.2) and `v1.0.2` (26.1.2).

Feature version stayed **1.0.2** for the 26.2 port — same fair-loot rules, new Minecraft APIs.

## Minecraft version notes

Fair Structure Loot shipped first on **Minecraft 26.1.2** (Java 25, Fabric Loader 0.19.2, Fabric API `0.149.0+26.1.2`) and was retargeted to **26.2** (Loader 0.19.3, Fabric API `0.157.0+26.2`).

**For players / pack makers:**

- Use the jar whose Minecraft number matches the instance.
- 26.2 does not add new structure groups or loot rules. Chests, barrels, pots, vaults, trial spawners, End-ship elytra barrels, and the green / orange / black HUD triangles work as on 26.1.2.
- Hide-GUI and “a menu is open” follow Minecraft 26.2’s GUI/HUD objects, so the triangles still vanish when vanilla hides the HUD.

**For developers (code / API):**

- 26.2 HUD / overlays read `minecraft.gui.hud.isHidden()` and `minecraft.gui.screen()` (not the older `options.hideGui` / `minecraft.screen` style).
- Official Mojang names throughout. Loot scan paths must not call `level.getBlockEntity` in a way that force-loads chunks (C2ME deadlock — see 1.0.2).

---

## Mod versions

### 1.0.2 (Minecraft 26.2)

GitHub: [v1.0.2-mc26.2](https://github.com/marcosdherrero/FairStructureLoot/releases/tag/v1.0.2-mc26.2) · jar `fairstructureloot-1.0.2-Minecraft26.2.jar`

**For players:**

- Same 1.0.2 fair-loot behavior as 26.1.2, built for Minecraft 26.2.

**For developers:**

- Gradle / `fabric.mod.json` retarget to 26.2. Client HUD uses `Gui` / `Hud` for hide-GUI and the current screen.

### 1.0.2 (Minecraft 26.1.2)

GitHub: [v1.0.2](https://github.com/marcosdherrero/FairStructureLoot/releases/tag/v1.0.2)

**For players:**

- Fixes a crash / freeze with **C2ME** while End chunks were loading (watchdog from nested chunk access during fair-loot scan).
- Includes 1.0.1 HUD and join-sync hardening.

**For developers:**

- Do not call `level.getBlockEntity` on scan / HUD-notify paths (nested `getChunkBlocking`). Resolve loot tables from an already-held block entity or `getChunkNow` only. Same hardening on End-ship elytra conversion nearby-chest / midpoint checks.

### 1.0.1 (Minecraft 26.1.2)

Git commit `577d312` (Release 1.0.1: keep fair-loot HUD marker on top of other overlays). Also includes earlier git work: empty-inventory re-roll fix and advancement-style break hint.

**For players:**

- Fair-loot HUD triangle draws on top of other overlays.
- Breaking a fair chest without sneak is blocked and shows a slide-in / hold / slide-out hint; sneak-break still destroys it for everyone.
- Emptying a personal stash and reopening no longer farms a fresh loot roll.

**For developers:**

- HUD z-order / overlay registration. Cached personal inventories stay even when empty. Join sync of open-chest caches is deferred; chunk scans are rate-limited.

### 1.0.0 (Minecraft 26.1.2)

Initial public release (git `34324b9`). Jar `fairstructureloot-1.0.0-Minecraft26.1.2.jar` was added in-repo; GitHub releases start at 1.0.2.

**For players:**

- Per-player instanced loot for registered structure groups, End-ship elytra barrels, HUD triangles, commands to toggle groups and random vs shared rolls.

**For developers:**

- Overworld `SavedData` for instanced inventories, structure activation, and loot roll mode. Fabric events plus mixins where vanilla fill must be cancelled. Other mods can `FairStructureLootAPI.registerGroup`.
