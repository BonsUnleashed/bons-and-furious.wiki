# Installation and configuration

## Requirements

| | |
|---|---|
| Minecraft | Java Edition **1.20.1** only (`mods.toml` pins `[1.20.1]`). |
| Loader | **Forge 47.3.22 or newer** within the 47.x line. 47.3.22 is the first build that ships coremods 5.2.4, which the scripts need (`ASMAPI.castNumber`). Tested with **47.4.16**. NeoForge and Fabric are not supported. |
| Java | Whatever your Forge 1.20.1 install uses (Java 17 or 21). The helper classes are compiled with `--release 17`. |
| Dependencies | **None are mandatory.** Every target mod is declared optional with an open version range, so the mod loads in any 1.20.1 Forge pack. |
| Sides | Install the **same JAR on both client and server**. Client-only entries (rendering, shaders, ambience) never load their classes on a dedicated server; server-side entries do nothing on a client that is not hosting a world. |

## Installing

1. Download `bons_pure_optimizations-1.0.15.jar` from the [GitHub release](https://github.com/dialectikproductions/bons-and-furious/releases/tag/v1.0.15), the [CurseForge files tab](https://www.curseforge.com/minecraft/mc-mods/bons-and-furious/files) or [Modrinth](https://modrinth.com/mod/bons-and-furious). The published 1.0.15 JAR is 598,458 bytes with SHA-256 `1e8046b57a304b58dab66a3b1e634f5b73e767078896ba7f38ee9ba1c0807b38`.
2. Put it in `mods/` on the client and on the server.
3. Start the game once. The mod writes `config/bons_pure_optimizations.properties` from its bundled defaults (every switch `true`) and logs how many controls are enabled.
4. Optionally edit that file (see below) and restart.

### Upgrading from earlier Bons mods

Bons and Furious absorbed two former companion mods. **Remove their JARs**; the same work is included and the two would otherwise patch the same classes twice.

| Retired mod | Folded in at | What it carried |
|---|---|---|
| **Bons Worldgen Compatibility 1.0.0** | 1.0.11 | The six generation-context fixes on [[Structures and world generation]]. |
| **Bons Valkyrien Fixes 1.3.0** (displayed as *Bons to Be Afloat*) | 1.0.15 | All 15 `valkyrien_*` controls on [[Valkyrien Skies]] and the [[Trackwork model repair]]. |

The mod id (`bons_pure_optimizations`), the config file name, the JVM property names and the `Bons Pure Optimizations:` log prefix are unchanged from the earlier *Bons Pure Optimizations* name, because other Bons mods and tooling parse them.

## The configuration file

`config/bons_pure_optimizations.properties` is a plain Java properties file. Each key is preceded by a comment block that names the target mod and version, the side, the release it first shipped in, what it changes and what was measured. The shipped default is reproduced in the repository as [`resources/bons_pure_optimizations.default.properties`](https://github.com/dialectikproductions/bons-and-furious/blob/main/resources/bons_pure_optimizations.default.properties).

```properties
# ----------------------------------------------------------------------------------------------
# Architectury event dispatch without MethodHandle re-resolution
# Target: Architectury API 9.2.14 | side: BOTH | since 1.0.2
# ... description and measurement ...
architectury_event_dispatch=true
```

Rules the loader applies (implemented in [`PureConfig.java`](https://github.com/dialectikproductions/bons-and-furious/blob/main/src/bons/pure/config/PureConfig.java)):

- **`true` (default) applies the patch; `false` leaves that target's code exactly as shipped.** Values are case-insensitive; anything else logs a warning and counts as `true`.
- **Changes need a restart.** Every patch is applied while its target class is being loaded, so a running game cannot pick up an edit.
- **Missing keys are appended** with their default and comment block on the next start, so the file stays complete after an update. **Unknown keys are ignored** with one warning line, so a key from a newer or older build does no harm.
- **The file is read before any game class is transformed.** A Mixin config plugin loads it, which Forge initialises before the game's main class is loaded.
- **Fail-open.** If the file cannot be read or written, every patch stays enabled and the reason is logged; the mod never refuses to load. A UTF-8 byte-order mark at the start of the file is tolerated.

At startup the log reports the outcome, for example:

```text
Bons Pure Optimizations 1.0.15: 72 of 74 optimizations enabled from C:\...\config\bons_pure_optimizations.properties; disabled: frame_pacing, adastra_gravity_primitive
```

## JVM overrides

Any switch can also be forced off from the JVM command line, which wins over the file:

```text
-Dbons_pure.disabled.<key>=true
```

Three older property names from before the switches existed are still honoured, and are set automatically when their key is disabled in the file:

| Key | Legacy property |
|---|---|
| `frame_pacing` | `-Dbons.pure.framePacing=false` |
| `terrain_density_memo` | `-Dac.terrain.enabled=false` |
| `ambientsounds_terrain_scan_bound` | `-Dbons.pure.ambientHeight=false` |

## Which controls run where

Client-only controls (their target classes exist only on the client): `ambientsounds_biome_match_cache`, `ambientsounds_terrain_scan_bound`, `frame_pacing`, `presencefootsteps_duplicate_tracking`, `ryoamiclights_chunk_iteration`, every `oculus_*` control, every `embeddium_*` control, `immediatelyfast_offset_layer_prefixes` and `valkyrien_render_interpolation`. Everything else runs on both sides, and the generation-context fixes and data-pack function fixes matter on whichever side hosts the world (the dedicated server, or the client in single-player). The keys are present in both sides' config files; a client-only key on a server is simply never consulted.

## Entries that deliberately change behaviour

Most controls are pure equivalences: same answers, same random draws, same update cadence. A few change *when* or *where* something happens, and their pages say exactly how. Switch them off individually if you want stock behaviour:

- `frame_pacing` — moves the FPS-limiter wait before the display update (timing only). [[Minecraft itself]]
- `occult_bed_scan_guard` — draws the 1-in-1000 roll before reading blocks and never loads chunks for the scan. [[Mobs animation and AI]]
- `fowlplay_air_targets_loaded_only` — birds only pick flight targets in chunks that are already loaded. [[Mobs animation and AI]]
- `scorched_sandcrab_burrow_gate` — buried sandcrabs are processed only within 192 blocks of a player. [[Data pack function fixes]]
- The six generation-context fixes keep generation-time work inside the generation region; two of them draw their random numbers from the region's random instead of the live world's. [[Structures and world generation]]
- The four Valkyrien fixes (`valkyrien_terrain_snapshot_order`, `valkyrien_backoff_nan`, `valkyrien_weather_occlusion`, `valkyrien_sculk_vibrations`) correct defects, so by definition they change an outcome. [[Valkyrien Skies]]

## Dedicated servers and modpacks

- Ship the same config file on both sides if you disable anything; there is no sync, and a control disabled on only one side is simply asymmetric (harmless, but confusing when comparing profiles).
- The mod needs no data-pack or resource-pack installation. Its two built-in data packs register themselves as required packs at the top of the stack when their conditions hold, and its resource repair is applied in memory.
- Do not also ship the retired *Bons Valkyrien Fixes* / *Bons to Be Afloat* or *Bons Worldgen Compatibility* JARs.
