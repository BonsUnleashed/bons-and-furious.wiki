# Installation and configuration

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

## Requirements

| | |
|---|---|
| Minecraft | Java Edition **1.20.1** only (`mods.toml` pins `[1.20.1]`). |
| Loader | **Forge 47.3.22 or newer** within the 47.x line. 47.3.22 is the declared floor (`mods.toml`); tested with **47.4.28** and **47.4.16**. NeoForge and Fabric are not supported. |
| Java | Whatever your Forge 1.20.1 install uses (Java 17 or 21). The helper classes are compiled with `--release 17`. |
| Dependencies | **None are mandatory.** Every target mod is declared optional with an open version range, so the mod loads in any 1.20.1 Forge pack. |
| Sides | Install the **same JAR on both client and server**. Client-only entries (rendering, shaders, ambience) never load their classes on a dedicated server; server-side entries do nothing on a client that is not hosting a world. |

## Installing

1. Download `bons_and_furious-<version>.jar` (1.0.15 and earlier: `bons_pure_optimizations-<version>.jar`) from the [GitHub releases](https://github.com/BonsUnleashed/bons-and-furious/releases), the [CurseForge files tab](https://www.curseforge.com/minecraft/mc-mods/bons-and-furious/files) or [Modrinth](https://modrinth.com/mod/bons-and-furious). The published 1.0.21 JAR, `bons_and_furious-1.0.21.jar`, is 1,193,773 bytes with SHA-256 `335632b1ca59829d95cf3a0c436a955968f1b71df0d6c62e72307bdf9cec1531`; the 1.0.19 JAR, `bons_and_furious-1.0.19.jar`, is 665,686 bytes with SHA-256 `32b1e64538ffd0b29ce18e5f3cb07f9a538e3506e6319e36be4f65f75666c1f9`; the 1.0.15 JAR, `bons_pure_optimizations-1.0.15.jar`, is 598,458 bytes with SHA-256 `1e8046b57a304b58dab66a3b1e634f5b73e767078896ba7f38ee9ba1c0807b38`.
2. Put it in `mods/` on the client and on the server.
3. Start the game once. The mod writes `config/bons_and_furious.properties` (1.0.15 and earlier: `config/bons_pure_optimizations.properties`) from its bundled defaults (every switch on except the opt-in switches) and logs how many controls are enabled.
4. Optionally edit that file (see below) and restart.

### Upgrading from earlier Bons mods

Bons and Furious absorbed two former companion mods. **Remove their JARs**; the same work is included and the two would otherwise patch the same classes twice.

| Retired mod | Folded in at | What it carried |
|---|---|---|
| **Bons Worldgen Compatibility 1.0.0** | 1.0.11 | The six generation-context fixes of 1.0.11; see [[Generation context fixes]]. |
| **Bons Valkyrien Fixes 1.3.0** (displayed as *Bons to Be Afloat*) | 1.0.15 | All 15 `valkyrien_*` controls on [[Valkyrien Skies]] and the [[Trackwork model repair]]. |

**Technical names changed in 1.0.16.** Up to 1.0.15 the mod id (`bons_pure_optimizations`), the JAR and config file names, the JVM property names and the `Bons Pure Optimizations` log prefix kept the mod's former name; from 1.0.16 on they use `bons_and_furious` / `Bons and Furious` (full list on [[Version history]]). Updating keeps your switches: the first start of 1.0.16 or newer writes `config/bons_and_furious.properties` from its defaults with every switch your old `config/bons_pure_optimizations.properties` set to `false` still `false`, and keeps the old file as `bons_pure_optimizations.properties.migrated`. The old JVM flag spellings are still accepted. Because the file name changed, the new JAR does not replace the old one: **remove `bons_pure_optimizations-<version>.jar` from `mods/` on the client and the server.** With both JARs present Forge refuses to start, because the two mod ids would load the same packages twice. A mod that declares a dependency on this one must name `bons_and_furious` from 1.0.16 on.

## The configuration file

`config/bons_and_furious.properties` is a plain Java properties file. Each key is preceded by a comment block that names the target mod and version, the side, the release it first shipped in, what it changes and what was measured. The shipped default is reproduced in the repository as [`resources/bons_and_furious.default.properties`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/resources/bons_and_furious.default.properties).

```properties
# ----------------------------------------------------------------------------------------------
# Architectury event dispatch without MethodHandle re-resolution
# Target: Architectury API 9.2.14 | side: BOTH | since 1.0.2
# ... description and measurement ...
architectury_event_dispatch=true
```

Rules the loader applies (implemented in [`PureConfig.java`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/pure/config/PureConfig.java)):

- **`true` applies the patch; `false` leaves that target's code exactly as shipped.** Every key ships `true` except `jei_join_recipe_deferral`, `radium_experimental_tickets_spawning`, `vanilla_background_level_dat`, the 189 opt-in switches added in 1.0.49 and the two added in 1.1.0 (`distanthorizons_light_section_lock_skip` and `formations_structure_biome_first`), trade-offs and gameplay fixes whose sections say **Ships switched off** (see their sections). Values are case-insensitive; anything else logs a warning, and the key keeps the default it ships with (since 1.0.34).
- **Some opt-in switches take a number** (since 1.0.49): an interval, a cap or a distance, on its own line `<key>.value=<number>` directly under the switch. A missing line is added with its default; a value that is not a number or lies outside the switch's range gives the default and one warning. The value is read only while its switch is on, and value lines are not counted as switches. `-Dbons_and_furious.value.<key>=<number>` sets one for a single run.
- **If the file cannot be read or created** (a folder of that name, a read-only config folder, a file the loader rejects), every switch keeps its default, so the opt-in switches stay off, and one `ERROR` line says how many are on and which are off. Up to 1.0.48.1 every switch turned on in that case.
- **Changes need a restart.** Every patch is applied while its target class is being loaded, so a running game cannot pick up an edit.
- **Missing keys are appended** with their default and comment block on the next start, so the file stays complete after an update. **Unknown keys are ignored** with one warning line, so a key from a newer or older build does no harm.
- **The file is read before any game class is transformed.** A Mixin config plugin loads it, which Forge initialises before the game's main class is loaded.
- **Fail-open.** If the file cannot be read or written, every patch stays enabled and the reason is logged; the mod never refuses to load. A UTF-8 byte-order mark at the start of the file is tolerated.

At startup the log reports the outcome (1.0.15 and earlier start the line with `Bons Pure Optimizations`), for example (shortened here; since 1.0.49 the line names every switch that is off):

```text
Bons and Furious 1.1.4: 762 of 956 optimizations enabled from C:\...\config\bons_and_furious.properties; disabled: radium_experimental_tickets_spawning, vanilla_background_level_dat, jei_join_recipe_deferral, ...
```

## The cache folder

Since 1.1.4 a client with a shader pack keeps a folder `bons_and_furious_cache` in the game folder:

- `shader_texts.bin`: the finished texts of Oculus' shader programs, at most 256 MB ([`oculus_shader_text_saved`](Oculus#oculus_shader_text_saved)).
- `driver_programs.bin`: a list of the programs the graphics driver has had, for one graphics card and driver version ([`oculus_parallel_program_compile`](Oculus#oculus_parallel_program_compile) and [`colorwheel_parallel_program_compile`](Colorwheel#colorwheel_parallel_program_compile)).

Both can be deleted at any time; they fill again as you enter dimensions. In the first session the folder is still empty, so entering a dimension for the first time takes about as long as without these controls. Leave the folder out of a modpack: its content depends on the player's graphics card, driver and shader pack.

## Opt-in switches

Since 1.0.49, 189 switches ship off. 146 are trade-offs: they save work by doing something less often or less exactly, and their section says what you give up. 43 are gameplay fixes: they fix a mod's behaviour in a way that changes how it plays, so you decide. 40 of them take a number on a `.value` line (see above). Turn one on by setting its key to `true`.

## JVM overrides

Any switch can also be forced off from the JVM command line, which wins over the file:

```text
-Dbons_and_furious.disabled.<key>=true
```

1.0.15 and earlier use `-Dbons_pure.disabled.<key>=true`; newer builds still accept that spelling.

Three older property names from before the switches existed are still honoured, and are set automatically when their key is disabled in the file:

| Key | Legacy property |
|---|---|
| `frame_pacing` | `-Dbons_and_furious.framePacing=false` |
| `terrain_density_memo` | `-Dac.terrain.enabled=false` |
| `ambientsounds_terrain_scan_bound` | `-Dbons_and_furious.ambientHeight=false` |

In 1.0.15 and earlier the first and third are spelled `-Dbons.pure.framePacing` and `-Dbons.pure.ambientHeight`. Newer builds still accept those spellings and log once that the flag uses the mod's former name.

## Which controls run where

The *Side* column of [[All controls]] answers this for every control. `CLIENT` controls patch classes that exist only on the client: rendering, shaders, sounds, menus. `BOTH` controls patch classes that exist on both sides; those for the world (mobs, chunks, commands, saving) do their work on the side that hosts it: the dedicated server, or the client in single player. `SERVER` marks world-generation code that only that side runs. The generation-context fixes and the data-pack function fixes matter there too. The keys are present in both sides' config files; a client-only key on a server is simply never consulted.

## Entries that deliberately change behaviour

Most controls are pure equivalences: same answers, same random draws, same update cadence. A few change *when* or *where* something happens, and their pages say exactly how. Switch them off individually if you want stock behaviour:

- `frame_pacing` — moves the FPS-limiter wait before the display update (timing only). [[Minecraft]]
- `occult_bed_scan_guard` — draws the 1-in-1000 roll before reading blocks and never loads chunks for the scan. [[Occult]]
- `fowlplay_air_targets_loaded_only` — birds only pick flight targets in chunks that are already loaded. [[Fowl Play]]
- `scorched_sandcrab_burrow_gate` — buried sandcrabs are processed only within 192 blocks of a player. [[Scorched]]
- `vanilla_sound_start_no_wait`: two rare cases end differently. A sound for which the sound driver fails to make a channel counts as a stopped sound for up to a second instead of not at all, and a song recording of Supplementaries can hold up to 32 sounds that started just before it instead of one. [[Minecraft]]
- The six generation-context fixes keep generation-time work inside the generation region; two of them draw their random numbers from the region's random instead of the live world's. [[Generation context fixes]]
- The four Valkyrien fixes (`valkyrien_terrain_snapshot_order`, `valkyrien_backoff_nan`, `valkyrien_weather_occlusion`, `valkyrien_sculk_vibrations`) correct defects, so by definition they change an outcome. [[Valkyrien Skies]]

## Dedicated servers and modpacks

- Ship the same config file on both sides if you disable anything; there is no sync, and a control disabled on only one side is simply asymmetric (harmless, but confusing when comparing profiles).
- The mod needs no data-pack or resource-pack installation. Its two built-in data packs register themselves as required packs at the top of the stack when their conditions hold, and its resource repair is applied in memory.
- Do not also ship the retired *Bons Valkyrien Fixes* / *Bons to Be Afloat* or *Bons Worldgen Compatibility* JARs.
