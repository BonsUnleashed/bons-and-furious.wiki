# Troubleshooting and log messages

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Every line the mod writes starts with `Bons and Furious` (1.0.15 and earlier: `Bons Pure Optimizations`, the mod's former name). Search `latest.log` for that prefix to see exactly what happened at start-up.

## Log messages and what they mean

### Configuration

| Level | Message | Meaning |
|---|---|---|
| INFO | `wrote the default configuration to <path>` | First start: the file was created from the bundled defaults, everything on except the opt-in switches. |
| INFO | `added missing switches to <path>` | After an update, new keys were appended with their defaults and comment blocks. |
| INFO | `Bons and Furious <version>: N of M optimizations enabled from <path>; disabled: a, b` | The start-up summary. `M` is 956 for 1.1.4, 909 for 1.1.2, 901 for 1.1.0.1, 901 for 1.1.0, 894 for 1.0.50.1, 894 for 1.0.50, 885 for 1.0.49.2, 885 for 1.0.49.1, 885 for 1.0.49, 384 for 1.0.48.1, 384 for 1.0.48, 384 for 1.0.47, 383 for 1.0.46, 313 for 1.0.42, 307 for 1.0.41, 306 for 1.0.39, 306 for 1.0.38, 306 for 1.0.36, 255 for 1.0.35, 254 for 1.0.34, 253 for 1.0.33, 248 for 1.0.30, 127 for 1.0.26 and 1.0.27 (107 for 1.0.23) (84 for 1.0.21, 78 for 1.0.19, 74 for 1.0.15). |
| INFO | `Bons and Furious: <key> steps aside: <mod> <version> makes the same change (<mixin>, option <option> on); <class> is left unchanged by this switch` | Another installed mod patches the same code the same way. Only that mod's copy runs. In 1.0.49, 547 controls do this for Collections Of Optimizations (versions 4.6 to 5.8), two for GeckolibBetterFPS and one each for Generator Accelerator, ServerCore and Valkyrien Skies. For Collections Of Optimizations, set its option to false to use the Bons control instead; for the other mods the line names the mixin and no option. See [[Compatibility]]. |
| INFO | `Bons and Furious: mob class warm-up loaded and linked N classes (E entity, A mod AI, M vanilla entity/AI) in T ms on a background thread` | Since 1.0.35, once per start, from `vanilla_mob_class_warmup`: the mob classes are ready before their first spawn. A tail `; N loaded only (a constructor names a client-only class)` or `; N skipped` counts classes it did not verify. |
| INFO | `Bons and Furious: <key> steps aside: <mixin> already replaces <method>; that method is left to it` | Another mod replaces the whole method the control would change, so the control leaves it alone. Example: `vanilla_model_bone_lookup` with Embeddium and no Oculus. |
| INFO | `Bons and Furious: <key> steps aside: <mod> <version> (<mixin>) also changes that call; <what> is left to it` | Since 1.0.33. Another mod changes the same call in a chunk's terrain set-up, so the control leaves that call to it. The controls that do this are `terrain_density_memo`, `terrain_final_density_reuse` and `vanilla_noise_wrap_presize`. Seen with FastChunkGen and the `c2meforge` port of C2ME. |
| INFO | `Bons and Furious: <key> keeps working next to <mod> <version> (<mixin>): <reason>` | Since 1.0.33. Another mod changes the same call in a chunk's terrain set-up, and that change was checked for that version of the mod: it hands the control's part on, so the control keeps working. Seen with Bye Pregen 1.1.2.4. |
| INFO | `Bons and Furious: <key> stands down: <reason>; <what runs instead>` | While the game runs, the control found code from another mod in the class it works on and has not been checked with that code. The original code runs for the rest of the session. Seen with FastChunkGen, Bye Pregen and other world-generation mods; see [[Known conflicts and workarounds]]. |
| INFO | `Bons and Furious: <key> applies; the same change in <mod> <version> (<mixin>, option <option> off) is left out, so only one copy runs` | The other mod's copy is switched off in its own config, so the Bons control applies and that mod's mixin is not loaded. MixinSquared logs `Cancelled mixin ...` for it at the same moment. |
| INFO | `Bons and Furious: <key> steps aside: <mod> <version> also changes <class>.<method> and the two changes cannot run together (<mixin>, option <option> on); <class> is left unchanged by this switch` | Since 1.0.48. The other mod replaces a method this control changes, or changes a method this control replaces, and the two cannot be applied together. Only that mod's change runs. Examples: `vanilla_ticking_tracker_prune` next to Collections Of Optimizations 5.6 and newer, `terrablender_namespace_rule_memo` next to Lithoform 2.0 (no option is named for Lithoform). |
| INFO | `Bons and Furious: <key> applies; <mod> <version>'s change to <class>.<method> (<mixin>, option <option> off) is left out, since the two changes to <class>.<method> cannot run together` | Since 1.0.48. The same case with the other mod's option off: the Bons control applies and that mod's mixin is not loaded. |
| INFO | `Bons and Furious: <key> steps aside for <what> in <class>.<method>: <other mod> changes that itself; <what keeps the switch's change>` | Since 1.0.49. Another mod already changes one of the places this control changes (for example Too Fast's three speed limits next to `vanilla_movement_check_slack`), so the control leaves that place to it and keeps its change everywhere else. Next to Too Fast, Mixin also logs one `@ModifyConstant conflict. Skipping` line for each limit Too Fast takes over. Expected; nothing to do. |
| INFO | `Bons and Furious: vanilla_entity_section_x_overflow steps aside in net.minecraft.world.level.entity.EntitySectionStorage.<method>: <reason>; the other call keeps the fix` | Since 1.0.48.1. Another mod changed one of the two calls this control changes before it was applied: it replaces the method or changes the call first. That call is left to it; the reason names the other mod's mixin when Mixin recorded it. When both calls were changed, the line ends with "this switch changes nothing there". Nothing to do. |
| INFO | `Bons and Furious: <key>: <mixin> is left out because <class> is not installed; <class it changes> is left unchanged by it` | Since 1.0.34. One part of the control needs a class of a mod that is not installed, so that part is left out and the rest of the control applies. Example: `pipez_empty_filter_fast_path` next to Pipez Optimizer without Mekanism. |
| INFO | `Bons and Furious: <key> applies: <mod> <version>'s own copy (<mixin>) is left out by its mixin plugin (<detail>), so only this switch's copy runs` | Since 1.0.45. The other mod would step aside for this one (Collections Of Optimizations 4.7 and newer do this next to Bons and Furious), so the control applies. |
| WARN | `Bons and Furious: could not ask <mod>'s mixin plugin about <mixin> for <key> (<detail>); <key> follows <mod>'s config alone, as before` | Since 1.0.45. The other mod's mixin plugin could not be asked, so the rule of earlier releases decides: the control steps aside while that mod's option is on. |
| INFO | `Bons and Furious: <key> steps aside: <mod> <version> (<canceller>) cancels <owner>'s <mixin>, the mixin this switch changes; <class> is left unchanged by this switch` | Since 1.0.38. The control works inside another mod's mixin, and a third mod removes that mixin through MixinSquared, so the control leaves the class alone. Example: `elysium_lean_replacer` next to Collections Of Optimizations 4.6 with ElysiumAPI. |
| INFO | `Bons and Furious: <key> steps aside: <owner>'s <mixin> is not in <class> (another mod removed it), so this switch has nothing to change there` | Since 1.0.38, for `elysium_lean_replacer`: the same case, noticed after the class was built. Nothing of the control was added. |
| INFO | `Bons and Furious: vanilla_chunk_palette_direct_nbt steps aside for sections held in <class> (another mod's container type); those sections are left to the codec` | Since 1.0.39. Another mod keeps chunk sections in its own block storage (Bye Pregen does this for chunks that are still being generated), so the regular writer saves those sections. Logged once for each kind of storage. |
| INFO | `Bons and Furious: valkyrien_packets_server_thread runs Valkyrien Skies' player packets on the server thread (first one from <player>, received on <thread>)` | Since 1.0.40, once per start, at the first packet a player's client sends Valkyrien Skies. |
| INFO | `Bons and Furious: oculus_shader_text_saved applies (<n> finished texts, <m> MB …)` | Since 1.1.4. The number of finished shader texts in `bons_and_furious_cache/shader_texts.bin`; 0 in the first session. |
| INFO | `Bons and Furious: <control>: <n> shader programs this graphics driver did not have were made side by side in <s> s …` | Since 1.1.4 (`oculus_parallel_program_compile`, `colorwheel_parallel_program_compile`). Expected after a change of the shader pack, one of its options or the graphics driver. |
| INFO | `Bons and Furious: <control> stays off (measured only on Windows, with NVIDIA's driver …)` or `(this graphics driver did not give the game what the helpers had made; next try a week after that, or when <file> is deleted)` | The same two controls. The game compiles its shader programs one after another, as without them. |
| INFO | `Bons and Furious: vanilla_sound_engine_one_thread_at_a_time: <code> started the sound <sound> from the thread "<thread>" …` | Since 1.1.4, for up to ten sounds. A mod starts this sound from another thread than the game's own; the threads take turns, so this no longer crashes the game. The line names the code to report to that mod. |
| INFO | `Bons and Furious: vanilla_sound_engine_one_thread_at_a_time: the thread "<thread>" waited <n> ms for the sound engine and goes ahead without its turn …` | Since 1.1.4, at most once. A thread waited about 0.2 s and then went on as in Minecraft, so that two threads that need each other cannot stand still. |
| INFO | `Bons and Furious: vanilla_sound_start_no_wait stands down (<reason>)` | Since 1.1.4. Another version of Sound Physics Remastered or of Supplementaries, or a mod that changes the sound classes and was not checked. Sounds start as in Minecraft. |
| INFO | `Bons and Furious: vanilla_climate_search_trace leaves the biome look-ups of a world as they are (<reason>)`, `… vanilla_biome_fill_columns is off for the rest of this run …`, `… lithostitched_jigsaw_biome_first stays out: <mod> changes <what> and has not been checked` | Since 1.1.4. A mod the control does not know takes part in choosing biomes or in placing structures. New chunks are made as without these controls. |
| WARN | `Bons and Furious: terrablender_stale_layer_guard: an older copy of TerraBlender's surface rules that this world keeps in its level.dat has "<namespace>" rules that need the noise <noise>, which no installed mod or data pack provides …` | Since 1.0.47, once per namespace and noise. A mod that adds that noise was removed, or changed to a version without it, after the world was opened with it; without this control every new chunk of that dimension would crash. Installing that mod version again brings those rules back. |
| ERROR | `could not read <guard table> (<reason>); no patch will be applied (every switch stands down)` | Since 1.0.49. Bons and Furious could not read its own guard table (a damaged or hand-edited jar), so it applies no patch at all and leaves every other mod's patches alone. Download the jar again. |
| ERROR | `<guard table> is missing from the jar; no patch will be applied (every switch stands down)` | Since 1.0.49. The same, for a jar without its guard table. |
| WARN | `'<key>' has invalid value '<v>'; using <default>` | The value was not `true`/`false`; the key keeps the default it ships with, and the line names it. Up to 1.0.33 the line said `using true` also for a key that ships `false`, which then stayed off. |
| WARN | `unknown key '<key>' in <path> is ignored` | A key this build does not know (typo, or from another version). Harmless. |
| WARN | `'<key>' <key>.value=<v> in <where> is not a whole number from <min> to <max>; using <default>` | Since 1.0.49. The value line of an opt-in switch holds something else; the switch uses its default value. Some values take decimals (`is not a number from ...`). |
| INFO | `<key> value <v> set by JVM flag -Dbons_and_furious.value.<key>` | Since 1.0.49. A JVM flag sets the value of that switch for this run; it wins over the file. |
| INFO | `<key> disabled by JVM flag -Dbons_and_furious.disabled.<key>=true` | The command line overrode a `true` in the file. |
| ERROR | `could not read its configuration; every switch keeps its bundled default (<n> of <m> on; off: <keys>)` | Since 1.0.49. The file could not be read or written; every switch keeps the value it ships with, so the opt-in switches stay off. The stack trace says why (permissions, a locked file, …). |
| ERROR | `could not read its configuration; every optimization stays enabled` | Up to 1.0.48.1 the line for the case above, when every switch turned on. Since 1.0.49 only when the bundled defaults could not be read either. |
| INFO | `carried the switches over from bons_pure_optimizations.properties (the mod's former name) to <path>: N of M switched off (a, b); the old file is kept as <old path>.migrated` | First start of 1.0.16 or newer after 1.0.15 or earlier: the new file was written from the defaults with your `false` switches kept. Appears once. |
| INFO | `<old path> is from the mod's former name and is no longer read; the switches are in <path>` | A `bons_pure_optimizations.properties` still sits next to the new file (copied in from an older pack, for example). Only `bons_and_furious.properties` is read. |
| WARN | `could not carry <old path> over to <path> (…); reading <old path> for this session` | The new file could not be written; the old file's switches apply for this session. |
| INFO | `JVM flag -Dbons.pure.<flag>=<value> uses the mod's former name; applied as -Dbons_and_furious.<flag>=<value>` | A launcher flag in the 1.0.15 spelling; it still works. |

### Patches (one line per target class)

| Level | Message | Meaning |
|---|---|---|
| DEBUG | `<key> applied to <class>` | The patch is in. Not shown at the default log level. |
| INFO | `<key> is disabled by config; <class> is left unchanged` | You switched it off. |
| WARN | `<key> skipped for <class> because the installed class does not match the supported version (<reason>); the class is left unchanged` | The target is at another build, or another mod's transformer changed the method first. The whole switch is inactive; nothing else is affected. See [[Compatibility and target versions]]. |
| INFO | `Bons and Furious: <key>: fixed upstream in <mod> <version>, stands down (installed <mod> <version>; <what changed upstream>); <class> is left unchanged` | Since 1.0.46. That build of the target makes the same change itself (several of these came from our pull requests), so the control leaves it alone there. On older builds it works as before. |
| DEBUG | `<key> not applied to <class>: <detail>` | A class or another mod's mixin the switch depends on is not there; the switch stays off for that class. Not shown at the default log level. |

### Option restores and self-checks (1.0.22 and 1.0.23)

| Level | Message | Meaning |
|---|---|---|
| INFO | `<key> switched Radium's <option> back on: the C2ME module that replaces it is off (<module> = false)` | A Radium option was given back (see [[Radium Re-Reforged]]). Expected on a client with C2ME installed and those modules off. |
| INFO | `<key> switched ModernFix's mixin.perf.cache_strongholds back on: C2ME <version> does not touch stronghold placement` | ModernFix's stronghold cache was given back. |
| INFO | `<key> has nothing to do: …` / `<key> leaves Radium's <option> off …` | Nothing was changed: C2ME is absent, the option is already on, your Radium config sets it, or C2ME's own version of it is on. Each line says which. |
| WARN | `<key> could not check Radium's <option> (…)` / `… could not read whether C2ME's module is on …` | Radium, ModernFix or C2ME is at another build; their options are left as they set them. |
| INFO | `immediatelyfast_known_core_shaders: <file> from <pack> is a known batching-safe file; it does not switch HUD batching off` | Call of Yucutan's entity shader was recognised; HUD batching stays on. |
| INFO | `vanilla_noise_column_cache keeps the original code for world generators with <density type>` / `vanilla_climate_sample_repeat keeps the original code for climate samplers with <type>` | A world generator uses another mod's density-function type that has not been reviewed, so that generator is not served from memory. Other generators still are. |
| WARN | `vanilla_noise_column_cache switched itself off (…)` / `… switched off for one world generator: …` | The self-check found a served height that differed from a recomputed one; the table is off for that generator for the session. Please report it with the log. |
| INFO | `distanthorizons_rough_surface_xz_cache caches <N> two-dimensional parts of the rough-surface density` | The cached density copy is in use for that level. |
| INFO | `distanthorizons_rough_surface_xz_cache keeps the original density (…)` | The copy was not used for that level (another mod's density type, or a probe of the copy differed); DH's own density runs. |
| INFO | `forge_render_layer_memo stays off because ItemBlockRenderTypes also carries <mixin>` | Another mod hooks the render-layer method; the memo is not used. |

### Mixins that predate 1.0.20

| Level | Message | Meaning |
|---|---|---|
| INFO | `<key> is disabled by config; <mixin> is not applied to <class>` | One of `vanilla_data_merge_unchanged`, `terrain_density_memo` or `frame_pacing` was turned off; these log per mixin instead of the line above. |

### Data-pack function fixes

| Level | Message | Meaning |
|---|---|---|
| INFO | `<key> applied to <mod> (N original functions verified)` | The built-in pack is registered; all replaced functions matched their SHA-256. |
| INFO | `<key> is disabled by config; <mod> functions are left unchanged` | Switched off. |
| WARN | `<key> skipped for <mod> because the installed <path> does not match the supported version; its functions are left unchanged` | Scorched / Sakes Structures changed that function; the mod keeps its own. |
| WARN | `<key> skipped because its built-in pack could not be read` / `… could not be registered (…)` | The pack resource could not be opened (a corrupted download, usually). |
| WARN | `function fix index could not be read (…); no function fixes applied` | `bons_and_furious_packs/index.json` unreadable; both function fixes are inactive. |

There is no message for a target mod that is **absent**: its classes are never loaded, so its mixins never apply.

## Common situations

**A target mod was updated and something no longer feels optimized.** Look for `skipped for` lines naming that mod's classes. That control is inactive until a build of Bons and Furious supports the new version; everything else keeps working. Please open an issue with the mod's new version so the fingerprint can be checked again. Since 1.0.46 a `fixed upstream in ...` line means the new version makes that change itself: nothing is lost.

**Stutter or odd frame timing on the client.** Set `frame_pacing=false` first (or launch with `-Dbons_and_furious.framePacing=false`; 1.0.15 and earlier: `-Dbons.pure.framePacing=false`); it is the one control that changes frame delivery. If that does not change anything, turn the `oculus_*` and `embeddium_*` groups off next.

**Sandcrabs, birds or Tendrils behave differently than in a pack without this mod.** Those are the documented deliberate changes: `scorched_sandcrab_burrow_gate` (192-block gate), `fowlplay_air_targets_loaded_only` (loaded chunks only) and `occult_bed_scan_guard` (no chunk loading, draw before read). Each can be switched off individually.

**Ships behave differently than in stock Valkyrien Skies.** Seven `valkyrien_*` entries are fixes and change outcomes on purpose: terrain snapshot order, zero-vector back-off, weather occlusion, sculk vibrations, player packets on the server thread and, since 1.0.46 on the client, ship block entities and world chunks that are unloaded again. See [[Valkyrien Skies]] for what each changes; the eleven others are exact.

**A crash report lists Bons and Furious under "Suspected Mods".** Forge names every mod whose code is anywhere on the crashing thread's stack, also when that code only called into the part that failed. Up to 1.0.40, `frame_pacing` ran the FPS limiter from its own method, and the game handles clicks and key presses while the limiter waits, so a crash in almost any menu named Bons and Furious (for example a broken data pack when a world is created). 1.0.41 no longer has that method on the stack. NeoForge 1.21.1 crash reports have no "Suspected Mods" list, but up to 1.0.39+mc1.21.1 the same method showed in their stack traces; 1.0.41+mc1.21.1 removes it there too. Read the error message and the lines just above it in `logs/latest.log`: they name the data pack or mod that failed.

**New chunks crash with `Missing element ResourceKey[minecraft:worldgen/noise / <noise>]`, and the stack trace shows TerraBlender's `NamespacedSurfaceRuleSource`.** The world was opened with a mod that adds that noise, and that mod was later removed or changed to a version without it: for example `minecraft:small_patch` after going from VanillaBackport 1.2 back to 1.1.7.10. In worlds whose overworld settings are stored in level.dat, TerraBlender keeps an older copy of its surface rules for every time the world was opened and rebuilds all of them for every new chunk, so the copy from that time asks for the missing noise. This also happens without Bons and Furious; its `bons$deferNamespaces` and `bons$flattenStackedBase` lines in that stack trace only hand the call on. Install the mod version the world was opened with again, or use 1.0.47 or newer, where `terrablender_stale_layer_guard` skips those saved rules with one `WARN` line (see [[TerraBlender]]).

**A crash report mentions `bons_and_furious`, `bons_pure_optimizations` (the mod id up to 1.0.15), `bons.furious.*`, `bons.pure.*`, `agentcraft.*` or `AcVs*` classes.** Please report it (see below). To keep playing meanwhile, disable the control whose class appears: the class names on the control pages map directly to keys, and any key can be disabled from the launcher's JVM arguments without editing files: `-Dbons_and_furious.disabled.<key>=true` (1.0.15 and earlier: `-Dbons_pure.disabled.<key>=true`).

**The game crashes at start or when a world loads, and the error names another mod next to this one.** Look at [[Known conflicts and workarounds]] first. Each known case lists the one switch that avoids it.

**How to bisect.** Disable half of the keys (by mod: all `oculus_*`, all `valkyrien_*`, …), restart, check; repeat. Every key is independent except the pairs documented on their pages (`valkyrien_entity_ship_collision` uses the cached path only when `valkyrien_chunk_set_version` is on; the two Scuba Gear mixins share one key; `oculus_reuse_empty_graphs` and `embeddium_direct_upload_preparation` build on earlier patches but are switched separately).

**Forge refuses to load the mod.** You are on a Forge build older than 47.3.22 (the declared floor) or not on Minecraft 1.20.1. Update Forge within 47.x.

**The game no longer starts after updating to 1.0.16 or newer, and the error names `bons.pure` or `agentcraft` packages in two modules (or two mods providing the same package).** Both `bons_pure_optimizations-<version>.jar` and `bons_and_furious-<version>.jar` are in `mods/`. Forge names each mod's module after its mod id, so the old and the new JAR would load the same packages twice. Remove the old JAR; your switches are carried over from its config file automatically.

**"Duplicate mod" or the same classes patched twice.** Remove the retired *Bons Valkyrien Fixes* / *Bons to Be Afloat* and *Bons Worldgen Compatibility* JARs; their work is included in this mod.

## Reporting an issue

Open an issue at [github.com/BonsUnleashed/bons-and-furious/issues](https://github.com/BonsUnleashed/bons-and-furious/issues) with:

1. Minecraft and Forge versions, and whether it is the client or a dedicated server.
2. The Bons and Furious version and the versions of the target mods involved.
3. `logs/latest.log` (at least every line containing `Bons and Furious`, or `Bons Pure Optimizations` in 1.0.15 and earlier, in particular the summary line and any `skipped for` lines) and the crash report if there is one.
4. Your `config/bons_and_furious.properties` (1.0.15 and earlier: `config/bons_pure_optimizations.properties`) if you changed anything.
5. What you expected, what happened, and how to reproduce it. If you already bisected it to one key, say which.

Performance reports are most useful with a Spark profile link and a note of which keys were enabled.
