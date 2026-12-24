# Minecraft 1.21.1 / NeoForge

This is the Minecraft 1.21.1 port of Bons and Furious 1.1.2. It uses mod ID `bons_and_furious`, version
`1.1.2+mc1.21.1`, and requires Java 21 and NeoForge 21.1.252 or newer. Minecraft is restricted to exactly 1.21.1.
The tested loader is 21.1.252; later loaders are not automatically qualified.

[Download 1.1.2+mc1.21.1](https://github.com/BonsUnleashed/bons-and-furious/releases/tag/v1.1.2%2Bmc1.21.1). This is a separate build from Forge 1.20.1.

## Install

Put `bons_and_furious-neoforge-1.1.2+mc1.21.1.jar` in the `mods` folder of a Minecraft 1.21.1 NeoForge instance. Optional
target mods are not required; their patches only apply when the relevant targets and method fingerprints match.
MixinSquared is bundled; NeoForge supplies MixinExtras.

The first launch creates `config/bons_and_furious.properties`. Set a switch to `false` and restart to disable it.
Existing JVM disable flags remain supported. Client rendering patches only run on clients. The same JAR works on
dedicated servers, where client-only target mods should not be installed.

## Added in 1.1.2

Three controls from Bons and Furious 1.1.1 and 1.1.2:

- `vanilla_density_add_scratch` (on by default): every addition in the terrain graph allocated a second array for its other argument on every fill. With the switch an addition borrows that array from a small store of its thread, cleared to zeros like a new one, and returns it afterwards. The values are computed in the same order with the same results, bit for bit.
- `immersiveengineering_vein_overlap_grid` (Immersive Engineering 12.4.2-194): when a new chunk may start a mineral vein, Immersive Engineering tests whether it would cross an existing one by going through every vein of the dimension, inside one lock for all dimensions, and the list only grows. With the switch the veins are also filed in a grid of 64-block cells and Immersive Engineering's own test runs only on the veins near the chunk. The answer is the same; the gain grows with the number of veins a world has.
- `distanthorizons_texture_registry_reads` (Distant Horizons 3.3.3, clients): with textured LODs on (Distant Horizons' default), the LOD loader threads and the render thread look up block textures in one shared table under its lock. With the switch the table also publishes a copy for readers, and these lookups read the copy instead of waiting for the lock. Distant Horizons 3.4 replaced this table; there the switch stands down.

The other three controls of Bons and Furious 1.1.1 are not part of this port: the two background-save refinements build on the background save writer, which is retired on 1.21.1, and Dungeon Now Loading has no author-published Minecraft 1.21.1 NeoForge build. The two controls new in Forge 1.1.2 (`vanilla_model_variant_state_index`, `scguns_adjudicator_dodge_no_sleep`) are not in this port.

## Fixed in 1.1.2

- `embeddium_draw_batch_cache` checks whether another mod has changed Embeddium's command fill before it replays remembered commands. The check now also reads other mods' MixinExtras injectors, which change the method only after the check ran (found on Forge 1.20.1 with Chunks Fade In 3.0.27); with such an injector the cache stands down for the session with one log line.
- A compatibility row's version floor treats a placeholder version such as "0.0NONE" as unknown.
- `vanilla_density_zero_term_skip` leaves terms that can give NaN or an infinity to the original fill (a gradient between two equal heights, Tectonic's Invert over a range that holds 0, huge noise scales).
- `formations_structure_biome_first`: the column caches forget a stopped world, so a closed world's biome lookups no longer stay in memory.
- `mob_tick_dimension_refresh_always_skip` steps aside next to Vanilla Backport (its spear charge counts a mob's known speed), and `vanilla_noise_column_cache` next to tiefbau (it lifts the ground and answers the base height itself), each with one log line.
- Next to ModernFix 5.28 with its BETA features on, `architectury_event_dispatch` and `vanilla_system_report_hardware_reuse` step aside, so one copy of the same change runs.
- Target builds released since 1.1.0+mc1.21.1: ten switches whose patch is still correct on a newer build of their target now apply there too, and seventeen switches whose work the newer build now does itself say so when they stand down there; the other switches whose target changed stand down there as before.

## Added in 1.1.0

Three controls from Bons and Furious 1.1.0:

- `vanilla_density_zero_term_skip` (on by default): when a world's noise settings add a term that a constant 0 switches off, Minecraft still computes the term for every block before it multiplies it by zero. Such a term can change the sum only where the other side of the addition is -0.0 or not a number, so the switch computes it only there; every density value stays identical, bit for bit. Vanilla 1.21.1 has no such term; data packs and terrain mods can add one.
- `formations_structure_biome_first` (Formations 1.0.4; ships switched off): a Formations structure looks up the biomes its start can land in before it searches for a place, and ends the attempt at once when it allows none of them. Where two biomes tie exactly in Minecraft's climate lookup, an attempt can then take the other of the two, which is why it ships off.
- `distanthorizons_light_section_lock_skip` (Distant Horizons 3.3.3; ships switched off): Distant Horizons' light sections skip their thread-check lock, a debug check that two threads never touch one section at once. If Distant Horizons itself ever did that, it would no longer stop that task with an error, which is why it ships off.

The other four controls of Bons and Furious 1.1.0 are not part of this port: Alex's Caves, Assets Protector and Oceanic Realms have no author-published Minecraft 1.21.1 NeoForge build, and Simply Swords 1.70.2 reads its loot settings from a config object it loads once, so the config file reads that `simplyswords_loot_hook_config_scope` removes on Forge do not happen here.

## Fixed in 1.1.0

- Next to Chunks Fade In, freshly loaded chunks could stay half transparent while the camera stood still (found on Forge 1.20.1; the NeoForge build of Chunks Fade In has the same hook): `embeddium_draw_batch_cache` replayed remembered draw commands instead of running Embeddium's command fill, where Chunks Fade In advances its fade. It now steps aside next to Chunks Fade In and Chunk Animator, and stands down for the session, with one log line, whenever another mod has changed that method. `embeddium_shader_source_memo` also steps aside next to Chunks Fade In and AnvilCraft, which change the text Embeddium's shader loader returns.
- Structure Essentials stops a long structure search after its timeout, but not while `vanilla_structure_ring_search` answers the search itself (found on Forge 1.20.1; the NeoForge build has the same hook). The switch now steps aside next to Structure Essentials and Gensokyo Legacy, and next to Structurify from 2.0.36 on, the first Structurify for NeoForge 1.21.1 that changes this search; next to older Structurify builds it keeps working, and Structurify's own changes run as before.
- `forgeendertech_start_config_reads_once` kept its start-time copies of ForgeEndertech's config files after the server had started. It now keeps nothing once the server has started or stopped.
- `embeddium_hidden_block_skip`: blocks with a block entity take the stock path. On Forge 1.20.1 the skip had kept Fancy World Animations' finished jukebox animation drawn every frame; the port takes the same fix.
- Nine more controls step aside next to mods whose own changes sit in code they skip, each with one log line: `bettercombat_weapon_attributes_memo` next to History Stages, Better Selective Combat, Raven DnD Origins, Create: Chromeware, Apprentice's Codex, NoBroken, Goety Mastery of Magic, Better Inventory, Barehand Better Combat, Reverie Foundry and Exception Melee Animation; `terrain_surface_estimate_share` next to Basal and Better Cubic Chunks; `jei_tooltip_words` next to JEI Rewired; `immersiveaircraft_hud_blit_batch` next to Auto Hide HUD; `vanilla_noise_column_cache` next to Berk Dragon Academy; `crittersandcompanions_red_panda_gate` next to Witchery; `patchouli_book_item_prefilter` next to Goldstein Wrench and EnigmaticLegacy+; `industrialforegoing_stasis_filter_peek` next to Android Optimizer; `mobgrindingutils_chicken_tag_peek` next to Android Optimizer.

## Fixed in 1.0.50.1

A fix release of 1.0.50+mc1.21.1 with the same 561 controls and no new switch.

- `embeddium_shader_source_memo` (Embeddium 1.0.15) keeps the first text Embeddium reads for each chunk shader. Another mod can hook Embeddium's shader loader and return a different text for the same shader depending on what is being compiled. On Forge 1.20.1, Luxium: Let there be light does this for its water pass, and the kept text stopped the game at world load. Before it keeps a text, the switch now lists the mixins merged into the shader loader; when one of them belongs to another mod, it stands down for the session with one log line and every shader is read as before. Luxium has no NeoForge build; the check covers any mod that changes the loader. Without such a mod the switch works as before.

## Added in 1.0.50

Five controls from Bons and Furious 1.0.50, all on by default:

- `vanilla_flat_cache_outside_columns`: while a chunk is generated, a flat cache of the noise router remembers the columns it computed outside its own chunk and answers a repeated column from that table. It acts only for routers made of density functions known to be pure; next to C2ME or SuperChunk, whose compiled density functions are not on that list, it keeps the original code.
- `vanilla_chunk_climate_sampler_reuse`: a chunk keeps the climate sampler it made and hands it back when it is asked again with the same router and spawn target. Vanilla asks once per chunk; mods that ask again skip the second walk.
- `embeddium_hidden_block_skip` and `fusion_hidden_block_models` (Embeddium 1.0.15; with Sodium they do not apply): while Embeddium builds a chunk section, a block with no visible face whose model can only draw faces skips the model step. The meshes stay byte-identical.
- `forgeendertech_start_config_reads_once`: while a server starts, ForgeEndertech's config files are read from disk once, and later loads of the same file parse the same bytes from memory.

The other four controls of Bons and Furious 1.0.50 are not part of this port: Valkyrien Skies and Cosmic Horizons have no author-published Minecraft 1.21.1 NeoForge build, and Simply Swords 1.70.2 keeps its loot settings in memory, so the file reads that `simplyswords_loot_table_name_first` removes on Forge do not happen here.

## Fixed in 1.0.50

- A dedicated server could stop next to Mutant Monsters when another mod's entity carries code that only exists on clients (for example the charged ender pearl of Bosses of Mass Destruction). `mutantmonsters_spawn_limit_index` now asks about the one method it needs, and so do `forge_absent_effect_remove_skip`, `jei_unsupported_menu_weak_set` and `subtleeffects_ticker_removal_drain`.
- The game could stop next to three more mods that change the same code as a control here. `geckolib_keyframe_locals` steps aside next to Animorph so that Animorph's change always applies, `vanilla_entity_outline_composite_skip` next to VulkanMod, and `immersiveoptimization_be_priority_front_cache` on clients next to Moonrise Compats with Immersive Optimization, each with one log line.
- `titanium_sided_transfer_empty_skip` keeps Titanium's scan next to a chest, barrel or shulker box that still has its loot to roll. In 1.0.49+mc1.21.1 and 1.0.49.2+mc1.21.1 such a container stayed unrolled until the first item or the first player arrived.
- `mobgrindingutils_fan_sync_dedup`: a client that lost its copy of a fan has it again within a second.
- `companions_tesla_lazy_distances`: the delayed rebuild runs only on the server thread, and a base that loads a second time keeps the saving.
- `goetydelight_log_scan_lean` (off by default) did almost nothing in 1.0.49.2+mc1.21.1 and works again.

## Fixed in 1.0.49.2

A fix release of 1.0.49+mc1.21.1 with the same 556 controls and no new switch.

- A server stopped at start next to Moonrise 0.1.0-beta.15 or Afterburner 0.2.6. Both replace Minecraft code that some controls here also change; those controls now step aside next to them, with one log line each.
- SuperChunk 0.6.0 and 0.6.1 change the same Distant Horizons code as `distanthorizons_unlocked_byte_stream`. On Forge that stopped a dedicated server at world load, and the NeoForge builds of both mods carry the same pair. The control now steps aside next to SuperChunk.
- Memory that stayed in use after leaving a single-player world is released: the terrain tables (when the server stops), the memos next to Fluidium, Cataclysm, Immersive Optimization and Subtle Effects, the sky and fog colour memos, and the opt-in EMF and Xaero's Minimap switches.
- The client class warm-up no longer stops as soon as the first world opens.
- Config files from NeoForge builds before 1.0.41 still had `radium_experimental_tickets_spawning=true`, although it has been off by default since then. Such a file gets the new default once, with a comment in the file; setting it back to `true` keeps it on.
- `vanilla_block_state_air_flag`, and `goetydelight_log_scan_lean` when it is turned on, no longer make a dedicated server log `invalid dist` errors.
- Three switches that turned themselves off next to common mods now work: `vanilla_inventory_trigger_index` (next to Supplementaries, ElysiumAPI, Lithostitched and All The Leaks), `forge_render_layer_memo` (next to Sodium, Iris, Embeddium and Lionfish API) and the camera zoom part of `legendary_monsters_shake_scan_presence_gate`.
- Smaller fixes: a block entity whose capability code throws an error no longer breaks its chunk's packet next to Supplementaries, and a config file saved with a byte order mark is read correctly where the guard reads Lithium's own options.

## Added in 1.0.49

296 controls added since the previous NeoForge release, covering Minecraft itself and about 120 supported mods. Most cut repeated work: searches for nearby entities and blocks, item and tag lookups, per-frame model and animation work, and resource loading. Switches that change a result or trade one thing for another ship off, and the config file says what each one does. See the coverage and test-results pages for supported versions and exercised behavior.

## Added in 1.0.47

49 controls added since the previous NeoForge release, including the TerraBlender saved surface-rule missing-noise fix. Current surface-rule errors still report normally. Other additions target repeated entity, collision, item, parsing and resource-pack work. See the coverage and test-results pages for supported versions and exercised behavior.

## Added in 1.0.42

`jei_join_recipe_deferral` spreads JEI anvil-book and grindstone recipe work across frames after joining. It ships off; enable it if you accept those recipes appearing later. Tested against JEI 19.51.0.418, including a disconnect and rejoin and recipes added by a later plugin.

`vanilla_spawn_area_preload` prepares spawn terrain before the first login and ships on. It does not add ticking entities or change the forced-chunk set.

Four Ben's Sharks controls reduce empty-queue work, unrelated tick listeners and item-animation checks, and share compatible prey searches. Tested against the author's NeoForge 1.2.6 beta, not Forge 1.3.0. The beta's upstream potion-effect limitations still apply.

## Coverage and compatibility

The port ships **567 controls**: 563 switches guarded by 4,497 method or class-shape checks, three legacy mixin controls and the Scorched function fix. Bons and Furious 1.1.2 has 909 controls in all; 165 are retired on this port because the target changed or already does the work, 175 depend on target mods without an author-published 1.21.1 NeoForge build, and 2 new in Forge 1.1.2 are not in this port. [[NeoForge 1.21.1 control coverage]] accounts for each of the 909. The 47 controls that Bons and Furious 1.1.4 added for Forge 1.20.1 are not in this port either. All 564 controls from the previous NeoForge release are retained.

The Oculus-prefixed switches target Iris. The tested Iris pairing is Iris 1.8.12 with Sodium 0.6.13; these switches leave other Iris builds alone. A client with Sodium 0.8.13 and no Iris also loaded a world and ran cleanly. Supplementaries 4.0.2 refuses Sodium below 0.8.12-beta.1, so it cannot be used with that Iris pairing; it was tested on Embeddium. Embeddium 1.0.15
is tested separately; do not combine Embeddium with Sodium/Iris. Embeddium owns model bone lookup when installed.
Native Lithium owns block-entity state and POI indexing when installed. The Radium compatibility paths apply to Radium
0.13.1, not native Lithium.

Some switches step aside on purpose because another mod replaces the same code: three with C2ME (`0.4.0-alpha.0.122+1.21.1`, the reviewed build), whose density-function compiler also makes the three NoiseChunk
switches stand down and the flat cache switch keep the original code; four with Radium 0.13.1; one with native Lithium's game-event dispatch; one with ServerCore 1.5.19; nine with Generator Accelerator 1.6.2; one with Structurify 2.0.36 or newer; two with Bye Pregen 1.1.3.0; nine with SuperChunk 0.5.0 to 0.6.1; one with Lomka 0.7.0; fourteen with Moonrise 0.1.0-beta.15; one with Moonrise Compats 0.1.0-beta.15+2eae1b1.5; one with Afterburner 0.2.6; one with VulkanMod 0.5.5; one with Animorph 1.1.0; two with ModernFix 5.28 with its BETA features on; and the beardifier
switch whenever another mod adds code to `Beardifier`. The game log names each one and the reason. Distant Horizons direct reads stay disabled when
C2ME's replacement chunk IO is active.

With Sable 2.0.6 (Create Aeronautics) and Storage Drawers, `storagedrawers_count_sync_holders` leaves Sable's
`PlayerList.broadcast` alone and says so in one log line; ports before 1.0.38+mc1.21.1 stopped at start with this pair.

With Bye Pregen 1.1.3.1, `vanilla_chunk_palette_direct_nbt` leaves the chunk sections that Bye Pregen keeps in its
own block storage to the regular writer and says so in one log line. With 1.0.38+mc1.21.1, chunks that were still
being generated were not saved whenever Bye Pregen's own chunk saver was off, which happens when another mod listens
for chunk saves; 1.0.39+mc1.21.1 fixes it.

`frame_pacing` queues its FPS limiter call for the display update, which runs it just before the buffer swap.
Minecraft handles mouse clicks and key presses while the limiter waits, so before 1.0.41+mc1.21.1 a crash in a menu
click or key press had a Bons and Furious method in its stack trace even when another mod or a data pack caused it.
Now no method of this mod is on that stack; the pacing is unchanged.

`radium_experimental_tickets_spawning` is off by default since 1.0.41+mc1.21.1, as in Forge 1.0.40: on Forge 1.20.1,
Radium's experimental mob-cap count crashed a server when another mod moved players off the server thread. A config
file written by an earlier version keeps its value.

The foreign-patch coordination mechanism reads NeoForge's `[[mixins]]` metadata, including side lists and
`requiredMods`. Its Collections Of Optimizations rules are retained for matching declared mixins; no 1.21.1 NeoForge
build of that mod exists to test them against. Missing, changed or unknown targets stay unpatched.

Exact dependency versions, authors, licenses and hashes are in
[upstream-credits.json](https://github.com/BonsUnleashed/bons-and-furious/blob/v1.1.2%2Bmc1.21.1/source/upstream-credits.json). They describe development targets, including targets
inspected and then retired, not required installation lists.

Celestisynth 1.3.9 and Distant Horizons 3.3.3 have a world-generation interaction in Wintereis spikes, reproduced with every Bons and Furious control disabled. This release does not fix that combination.

## Validation

See [[NeoForge 1.21.1 test results]] and the accompanying qualification receipt for the exact tested artifact and
runtime results. The checks cover production server loading, optional mod integrations, in-world client rendering,
deterministic enabled/disabled comparisons and in-game shadow comparisons. They are not a comprehensive modpack or
long-session test. No 1.20.1 performance claim is reused for this port.

## Build

Download the [source ZIP](https://github.com/BonsUnleashed/bons-and-furious/releases/tag/v1.1.2%2Bmc1.21.1), enter its `source` directory, and use Python 3.11+ and a Java 21
JDK:

```text
python fetch_targets.py
gradlew.bat build
```

On Unix, use `./gradlew build`. The wrapper pins Gradle 9.2.1 and the build pins ModDevGradle 2.0.148 and NeoForge
21.1.252. The first build needs network access. `fetch_targets.py` verifies publisher SHA-1 values from
`targets.lock.json` and extracts nested compile targets. It writes into sibling `targets` and `targets-nested`
directories. It does not install those mods into a game.

`build` checks all fingerprints against the pinned targets and refuses a stale guard table. Do not refresh fingerprints
merely to silence a mismatch: review the target's behavior first. Fifty-nine methods have explicitly reviewed alternate
fingerprints for the equivalent NeoForm development and Mojang production instruction layouts (79 guard
entries). No wildcard hashes are accepted.

The output is in `build/libs/`. `src/probe` is a separate qualification mod; `gradlew.bat probeJar` builds it
separately. It is excluded from the release JAR. The archive order, timestamps and compression are deterministic.

License: GPL-3.0-only; see [LICENSE](https://github.com/BonsUnleashed/bons-and-furious/blob/v1.1.2%2Bmc1.21.1/source/LICENSE) and [NOTICE.md](https://github.com/BonsUnleashed/bons-and-furious/blob/v1.1.2%2Bmc1.21.1/source/NOTICE.md). Optional target
JARs, Minecraft, shader packs, game worlds and local account data are not included in the source archive.
