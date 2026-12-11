# Ice and Fire

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Fourteen controls for **Ice and Fire 2.1.13-1.20.1-beta-5** (mod id `iceandfire`). Two are world-generation fixes: the lake guard checks structures inside the generation region (a server freeze), and pixie villages read the difficulty inside it (a generation exception). Background on [[Generation context fixes]]. The others are optimizations: reference lists allocated only when used, entity tag checks that reuse their tag keys, model files found without searching every jar, and a pathfinding debug context that is prepared only at the render stages that use it. Since 1.0.49 entity data lookups (frozen, chained, siren-charmed and such) remember their last answer, multipart bodies push their neighbours with a plain loop, and on the client the dragon renderer keeps its textures by state and its armour, banner and rider layers skip dragons with nothing to draw. Three are trade-offs that ship switched off: dragon caves are generated whole as structures instead of being cut off at chunk borders, though at structure positions with their own spacing; a second switch gives those caves their own distance from the spawn; and dragons look for targets in a box that reaches only 32 blocks above and below them by default, instead of their whole follow range. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind | Result |
|---|---|---|---|---|---|
| [`iceandfire_dragon_armor_layer_ordinals`](#iceandfire_dragon_armor_layer_ordinals) | Ice and Fire 2.1.13-1.20.1-beta-5 | CLIENT | 1.0.49 | opt | 26.4 → 8.2 ns and 109 → 0 bytes per dragon without armour |
| [`iceandfire_dragon_layers_empty_skip`](#iceandfire_dragon_layers_empty_skip) | Ice and Fire 2.1.13-1.20.1-beta-5 | CLIENT | 1.0.49 | opt | 57.1 → 6.3 ns and 488 → 16 bytes for both layers on a dragon with nothing to draw |
| [`iceandfire_dragon_target_search_height`](#iceandfire_dragon_target_search_height) | Ice and Fire 2.1.13-1.20.1-beta-5 | SERVER | 1.0.49 | change | 65.4 → 19.0 µs per target search among 1,200 mobs |
| [`iceandfire_dragon_texture_key`](#iceandfire_dragon_texture_key) | Ice and Fire 2.1.13-1.20.1-beta-5 | CLIENT | 1.0.49 | opt | 132.0 → 98.0 ns and 113 → 16 bytes per texture lookup |
| [`iceandfire_entity_data_memo`](#iceandfire_entity_data_memo) | Ice and Fire 2.1.13-1.20.1-beta-5 | BOTH | 1.0.49 | opt | 29.1 → 19.7 ns and 16 → 0 bytes per lookup |
| [`iceandfire_entity_tag_keys`](#iceandfire_entity_tag_keys) | Ice and Fire 2.1.13-1.20.1-beta-5 | BOTH | 1.0.30 | opt | 33.9 → 20.3 ns and 24 → 0 bytes per chicken check |
| [`iceandfire_lake_guard_region`](#iceandfire_lake_guard_region) | Ice and Fire 2.1.13-1.20.1-beta-5 | BOTH | 1.0.11 | fix | fixes a server freeze |
| [`iceandfire_lazy_reference_lists`](#iceandfire_lazy_reference_lists) | Ice and Fire 2.1.13-1.20.1-beta-5 | BOTH | 1.0.12 | opt | 84 → 56 B mixed initialise |
| [`iceandfire_multipart_part_lean`](#iceandfire_multipart_part_lean) | Ice and Fire 2.1.13-1.20.1-beta-5 | SERVER | 1.0.49 | opt | 296.4 → 151.8 ns and 408 → 144 bytes per body part's collision pass |
| [`iceandfire_path_debug_stage_gate`](#iceandfire_path_debug_stage_gate) | Ice and Fire 2.1.13-1.20.1-beta-5 | CLIENT | 1.0.30 | opt | debug context prepared only at the render stages that use it |
| [`iceandfire_pixie_village_difficulty`](#iceandfire_pixie_village_difficulty) | Ice and Fire 2.1.13-1.20.1-beta-5 | BOTH | 1.0.11 | fix | fixes a generation exception |
| [`iceandfire_structure_dens`](#iceandfire_structure_dens) | Ice and Fire 2.1.13-1.20.1-beta-5 | SERVER | 1.0.49 | change | whole caves instead of 30.5% of their blocks dropped; a cave is made in 21 ms |
| [`iceandfire_structure_dens_cave_spawn_distance`](#iceandfire_structure_dens_cave_spawn_distance) | Ice and Fire 2.1.13-1.20.1-beta-5 | SERVER | 1.0.49 | change | caves keep the set distance from the spawn; no timing |
| [`iceandfire_tabula_lookup_index`](#iceandfire_tabula_lookup_index) | Ice and Fire 2.1.13-1.20.1-beta-5 | CLIENT | 1.0.30 | opt | 192 model lookups 244-327 → 10-14 ms |

---

### iceandfire_lake_guard_region

**Target:** Ice and Fire 2.1.13-1.20.1-beta-5 · **Side:** BOTH · **Since:** 1.0.11 (first as a patched JAR 2026-09-09) · **Kind:** fix
**Patched:** `com.github.alexthe666.iceandfire.mixin.gen.NoLakesInStructuresMixin.iaf_noLakesInMausoleum` (Ice and Fire's own Mixin into `LakeFeature.place`) — 1.0.19 script `bons_and_furious-NoLakesInStructuresMixin.js`
**Mixin (since 1.0.20):** [`LakeGuardRegionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire/LakeGuardRegionMixin.java)

**What upstream did.** Ice and Fire keeps lakes out of its structures. Its lake check fetched the structure manager of the **live `ServerLevel`** even when the lake was being placed in a generation region, so every protection check could force live chunks to load on the server thread. Under Distant Horizons generation this froze the server.

**What the patch does.** Binds the structure manager to the supplied region with `StructureManager.forWorldGenRegion`, which is exactly what vanilla features do.

**What stays the same.** Every lake-protection check and its result. Contexts that are not a generation region take the original path.

**Measured.** Fixes a server freeze (Spark `tcY7ssqYNr`: 93.9 % of 411.6 sampled seconds in blocking chunk requests; the reproduction froze for 98 s with 11 Ice and Fire workers and then 12 Structure Gel workers blocked). With this and `structure_gel_lake_guard_region` applied: 3,700 ticks in 185.001 s (20 TPS), zero live-chunk waits in 60 Distant Horizons worker observations.

**Since 1.0.34.** A lake placed off the centre chunk of its generation region (a jigsaw lake with an offset) asks the live level as before. Looked up inside the region, such a lake could reach a structure start 9 chunks from the centre, outside the region, and stop world generation. Lakes in the centre chunk, and every lake in Distant Horizons' regions, keep the region lookup. `structure_gel_lake_guard_region` follows the same rule.

---

### iceandfire_pixie_village_difficulty

**Target:** Ice and Fire 2.1.13-1.20.1-beta-5 · **Side:** BOTH · **Since:** 1.0.11 (first as a patched JAR 2026-09-10) · **Kind:** fix
**Patched:** `com.github.alexthe666.iceandfire.world.gen.WorldGenPixieVillage.place` — 1.0.19 script `bons_and_furious-WorldGenPixieVillage.js`; helper [`agentcraft.iceandfire.PixieDifficultyCompat`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/agentcraft/iceandfire/PixieDifficultyCompat.java)
**Mixin (since 1.0.20):** [`PixieVillageDifficultyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire/PixieVillageDifficultyMixin.java)

**What upstream did.** Pixie village placement asks the level for the local difficulty at each house. Distant Horizons supplies extra temporary chunks *around* a region, but the inherited vanilla `WorldGenRegion.getCurrentDifficultyAt` checks the base region's bounds and **throws** for those positions, so pixie villages failed to generate there with an exception.

**What the patch does.** Changes that one call site (five bytes of a 658-byte method) to `PixieDifficultyCompat.get`, which reads the difficulty at the region's centre when the position is outside the region.

**What stays the same.** Vanilla derives a region's difficulty from global values with zero inhabited time, so the result is the same at every position of the region; in-bounds positions and non-region levels make the original call.

**Measured.** Fixes a generation exception. 1,663 assertions under JVM verification; on an actual Distant Horizons region the vanilla out-of-bounds call throws while the helper returns the same difficulty as bracketing centre reads, and natural pixie feature calls returned through the repaired branch.

---

### iceandfire_lazy_reference_lists

**Since:** 1.0.12 · **Scripts (1.0.19 and earlier):** `furious10-chains.js` (`ChainData`), `furious10-scepters.js` (`MiscData`)
**Patched:** `com.github.alexthe666.iceandfire.entity.props.ChainData.initialize` / `serialize` and `MiscData.initialize`
**Mixins (since 1.0.20):** [`ChainDataMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire/ChainDataMixin.java), [`MiscDataMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire/MiscDataMixin.java)

**What upstream did.** The chain and scepter capability data allocated entity lists in `initialize` before knowing whether any saved reference resolves, and `ChainData.serialize` created a UUID `ListTag` even when `chainedTo` was null, a tag that was never inserted anywhere.

**What the patch does.** Starts with no list and allocates on the first accepted entity; moves the UUID tag construction inside the existing non-null branch.

**What stays the same.** Lookup order, duplicates, ID/UUID precedence, missing-reference handling, initialisation flags and the UUID path's client-update flag even when nothing resolves; the empty `chainedData` compound and all NBT keys and types; chains, scepter behaviour, network timing and update flags.

**Measured.** chain-mixed-initialize 28.05 → 24.54 ns (−12.5 %, 84 → 56 B) and chain-mixed-serialize 340.64 → 318.15 ns (−6.6 %, 1,475 → 1,412 B). Two specialised cases are slightly slower and save nothing warm: chain-empty-initialize 7.12 → 8.03 ns and chain-null-serialize 268.69 → 274.63 ns. This is a load, synchronisation and save opportunity, not an every-tick saving.

---

### iceandfire_tabula_lookup_index

**Since:** 1.0.30 · **Target:** Ice and Fire 2.1.13-1.20.1-beta-5 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`IceAndFireTabulaLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/module_resources/IceAndFireTabulaLookupMixin.java)

**Ice and Fire model files found without searching every jar.** While the game starts, Ice and Fire loads about 190 dragon and sea-serpent model files, and Forge finds each one by asking all ~530 jars (about 1.4 s in our own recording). Now each model folder is listed once in every jar and the lookups read those lists. Ice and Fire reads exactly the same files; jars cannot change while the game runs, and anything the lists cannot answer exactly is still asked directly.

**Idea:** lazyyyyy (faster Ice and Fire model loading), idea text only

**Measured:** offline on Forge's own class loader over this pack's 506 jars, 66,640 checks identical; the 192 model lookups 244-327 -> 10-14 ms.

**Since 1.0.33.** In 1.0.30 this control switched itself off at every start. The lookup index it shares with two other controls first checks the versions of two Forge libraries, and it could not read the version of one of them, so it logged `game-layer resource index off` and left the original lookups in place. It reads that version correctly now and the control runs.

---

### iceandfire_entity_tag_keys

**Since:** 1.0.30 · **Target:** Ice and Fire 2.1.13-1.20.1-beta-5 · **Side:** BOTH (works on the server tick) · **Kind:** opt

**Mixins:** [`ServerEventsTagKeyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire_c2/ServerEventsTagKeyMixin.java), [`DragonUtilsTagKeyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire_c2/DragonUtilsTagKeyMixin.java)

**Ice and Fire: entity tag checks reuse their tag keys.** Ice and Fire asks "is this mob a chicken?" (its rotten-egg feature) for every mob on every server tick, and asks the same kind of question for livestock, sheep, villagers, cockatrice targets and dragon targets. Each question built a new tag key from the same fixed tag name and looked it up in a shared table of tag keys. The key made the first time is now kept and handed back. A tag key is just the tag's name, so the answers are the same, and they still follow the current tags after a /reload or a datapack change (only the key is kept, never the answer).

**Measured:** offline on Ice and Fire's own classes with Forge's tag manager, 120,000 checks over 400 tag reloads gave the same answers; the chicken check 33.9 -> 20.3 ns and 24 -> 0 bytes per call. Before, it was 0.4-0.8% of the server thread in our pack.

---

### iceandfire_path_debug_stage_gate

**Since:** 1.0.30 · **Target:** Ice and Fire 2.1.13-1.20.1-beta-5 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`PathDebugStageGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire_client_c2/PathDebugStageGateMixin.java)

**Ice and Fire: the pathfinding debug context is prepared only at the render stages that use it.** Ice and Fire's world-render listener handed every one of Forge's eleven render stages per frame to its pathfinding debug context, which copied seven values into its fields, pushed a pose, moved it to the camera and popped it again. Only two stages use any of it: the one that draws the debug paths and the one that ends their batch. At the other stages the call now stops right after fetching the buffer source, which is where the original starts. What is left out only reads values and writes fields that are read nowhere else before the next used stage rewrites them, and the pushed pose is popped again, so the pose stack is left exactly as before. Whenever the original would fail (no player, no or an empty pose stack) it still runs and fails at the same stage.

**Measured:** offline on Ice and Fire's own classes, 360 frame pairs (4,320 stage calls each way, with the buffer source made lazily, no player and an empty pose stack): the same outcome, pose stack bits, buffer source and batches, and the same context at the stages that use it; 718 -> 195 ns and 1,864 -> 496 bytes per frame (median of 7 rounds).

---

### iceandfire_dragon_target_search_height

**Since:** 1.0.49 · **Target:** Ice and Fire 2.1.13-1.20.1-beta-5 · **Side:** SERVER · **Kind:** change

**Mixin:** [`DragonTargetSearchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire_ai_c49/DragonTargetSearchMixin.java)

**Ice and Fire dragons search a lower box for targets.** A dragon looking for something to attack lists every entity in a box as tall as it is wide: its follow range (64 to 128 blocks) in every direction, so up to 256 blocks of height. With the switch on the box reaches only the value above and below the dragon; its width stays the same.

**Trade-off** (off by default): dragons no longer pick targets farther above or below them than the value.

**Value:** blocks above and below the dragon, default 32 (COO's default), range 1-512

**Idea:** Collections Of Optimizations (iceandfire.dragonTargetSearchHeight), idea text only

With Collections Of Optimizations: COO's iceandfire.dragonTargetSearchHeight makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Ice and Fire 2.1.13 (Ryzen 9 3900X): 40,000 search boxes exactly stock with the switch off and exactly 32 (or 8) blocks high with it on; one search among 1,200 mobs 65.4 -> 19.0 us, 808 -> 231 entities listed.

**Ships switched off.** Set the key to `true` to use it.

---

### iceandfire_entity_data_memo

**Since:** 1.0.49 · **Target:** Ice and Fire 2.1.13-1.20.1-beta-5 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`EntityDataProviderMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire_c49/EntityDataProviderMemoMixin.java), [`LivingEntityDataMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire_c49/LivingEntityDataMemoMixin.java)

**Ice and Fire entity data lookups remember their answer.** Ice and Fire keeps extra data for every living entity (frozen, chained, siren-charmed and such) in one map per side and looks an entity up in it many times per tick. Each entity now remembers the answer it got last; the remembered answer is used only while Ice and Fire's map still holds exactly that entry, and is dropped whenever Ice and Fire removes the entry or clears the map. The answer is always the same object Ice and Fire's own lookup would return.

**Idea:** Collections Of Optimizations (iceandfire.fastEntityDataLookup), idea text only

With Collections Of Optimizations: COO's iceandfire.fastEntityDataLookup makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Ice and Fire 2.1.13 (Ryzen 9 3900X): 400 random sequences of 400 joins, leaves, id reuses, removals and clears gave the same answers and maps with the switch on and off (4,165,319 checks); a lookup 29.1 -> 19.7 ns, 16 -> 0 bytes.

---

### iceandfire_multipart_part_lean

**Since:** 1.0.49 · **Target:** Ice and Fire 2.1.13-1.20.1-beta-5 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`MutlipartPartLeanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire_c49/MutlipartPartLeanMixin.java)

**Ice and Fire multipart bodies push their neighbours with a plain loop.** Every body part of a hydra, cyclops, sea serpent or similar Ice and Fire creature looks for mobs touching it each tick and pushes them, through a stream with two filters built anew every time. The same list is now walked with a plain loop that makes the same checks and pushes in the same order.

**Idea:** Collections Of Optimizations (iceandfire.leanMultipartTick), idea text only

With Collections Of Optimizations: COO's iceandfire.leanMultipartTick makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Ice and Fire 2.1.13 (Ryzen 9 3900X): 20,000 random scenes around a body part gave the same checks and pushes in the same order with the switch on and off (26,842 calls); one part's collision pass 296.4 -> 151.8 ns, 408 -> 144 bytes.

---

### iceandfire_dragon_armor_layer_ordinals

**Since:** 1.0.49 · **Target:** Ice and Fire 2.1.13-1.20.1-beta-5 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`LayerDragonArmorMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire_client_c49/LayerDragonArmorMixin.java)

**Ice and Fire armour layer skips dragons without armour.** Every frame the dragon armour layer builds two texts per dragon from its four armour slots and draws only when they differ, which they do exactly when the dragon wears armour. The layer now reads the same four slots and returns at once when all are empty; armoured dragons are drawn by Ice and Fire's own code as before. Nothing is drawn differently.

**Idea:** Collections Of Optimizations (iceandfire.skipEmptyArmorLayer), idea text only

With Collections Of Optimizations: COO's iceandfire.skipEmptyArmorLayer makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Ice and Fire 2.1.13 (Core Ultra 9 285K): 20,000 random dragons gave the same buffer requests, model draws, exceptions and pose stack with the switch on and off; a dragon without armour 26.4 -> 8.2 ns and 109 -> 0 bytes.

---

### iceandfire_dragon_layers_empty_skip

**Since:** 1.0.49 · **Target:** Ice and Fire 2.1.13-1.20.1-beta-5 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`LayerDragonBannerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire_client_c49/LayerDragonBannerMixin.java), [`LayerDragonRiderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire_client_c49/LayerDragonRiderMixin.java)

**Ice and Fire banner and rider layers skip empty dragons.** Every frame the dragon banner layer and the rider layer each save the render position, look for a banner in the off hand or for riders, and restore the position again when there is nothing to draw. They now make the same test first and return when there is nothing to draw; dragons with a banner or riders are drawn by Ice and Fire's own code as before.

**Idea:** Collections Of Optimizations (iceandfire.skipEmptyDragonLayers), idea text only

With Collections Of Optimizations: COO's iceandfire.skipEmptyDragonLayers makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Ice and Fire 2.1.13 (Core Ultra 9 285K): 20,000 random dragons gave the same draws, exceptions and pose stack with the switch on and off; both layers on a dragon with nothing to draw 57.1 -> 6.3 ns and 488 -> 16 bytes.

---

### iceandfire_dragon_texture_key

**Since:** 1.0.49 · **Target:** Ice and Fire 2.1.13-1.20.1-beta-5 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`RenderDragonBaseTextureMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire_client_c49/RenderDragonBaseTextureMixin.java)

**Ice and Fire dragon renderer keeps its textures by state.** Every frame the dragon renderer joins seven values (colour, age stage, sex, sleep, blink and two death states) into a new text and looks it up in its own texture table. The renderer now reads the same seven values in the same order and finds the texture in a small table of its own, keyed by those values; on a first sight Ice and Fire's own code runs and its answer is kept. Ice and Fire never changes a texture once made, so the same texture object comes back every time.

**Idea:** Collections Of Optimizations (iceandfire.cacheDragonTexture), idea text only

With Collections Of Optimizations: COO's iceandfire.cacheDragonTexture makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Ice and Fire 2.1.13 (Core Ultra 9 285K): 30,000 random lookups returned the same texture object and left the same state with the switch on and off (27,087 more compared one by one); a lookup 132.0 -> 98.0 ns, 113 -> 16 bytes.

---

### iceandfire_structure_dens

**Since:** 1.0.49 · **Target:** Ice and Fire 2.1.13-1.20.1-beta-5 · **Side:** SERVER · **Kind:** change

**Mixin:** [`DragonCaveDenMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire_dens_c49/DragonCaveDenMixin.java)

**Ice and Fire dragon caves generate whole.** Ice and Fire builds its fire, ice and lightning dragon caves as plain world features, and the game lets a feature place blocks only close to the chunk being generated. A cave reaches up to about 50 blocks from its centre, so every block placed farther away is dropped ("Detected setBlock in a far chunk" in the log) and caves come out cut off at chunk borders. With the switch on the caves are structures instead: each cave is made once by Ice and Fire's own generator and every chunk it covers places its part, so caves come out whole, with their dragon, gold and chests. Ice and Fire's chance, distance from the spawn, biomes and depth still decide where caves go. Dragon roosts stay as they are.

**Trade-off** (off by default): caves sit at structure positions, at most one per 48 x 48 chunks and at least 32 chunks apart, in place of Ice and Fire's own separation check; a cave's ores, stalactites and treasure are laid out as if the ground around it were stone (a chest, spawner or unbreakable block in its way stays, but the rest of the cave does not change around it); worlds made with the switch on hold structures of this mod, which the game drops with a log line if the switch is turned off later (the placed blocks stay). Read at start-up.

**Idea:** Collections Of Optimizations (iafdragonfix.structureDens), idea text only

With Collections Of Optimizations: COO's iafdragonfix.structureDens makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Ice and Fire 2.1.13 (Core Ultra 9 285K): 12 caves (792,981 block positions) came out the same when made whole, chunk by chunk in random order and made again for every chunk, with the same chests, loot, gold and dragon; today's game drops 30.5% of the same caves' blocks; a cave is made in 21 ms.

**Ships switched off.** Set the key to `true` to use it.

**Since 1.1.2** this switch steps aside next to Sannan's Dragons 1.1.0, which keeps dragon caves away from its citadels in the method that the dens of this switch do not call.

---

### iceandfire_structure_dens_cave_spawn_distance

**Since:** 1.0.49 · **Target:** Ice and Fire 2.1.13-1.20.1-beta-5 · **Side:** SERVER · **Kind:** change

**Mixin:** none of its own; its value is read by the cave structures of [`iceandfire_structure_dens`](#iceandfire_structure_dens).

**Ice and Fire dragon caves keep their own distance from the spawn.** Ice and Fire keeps its dragon caves and other dangerous places a set distance from the world spawn (its "Dangerous World Gen Dist From Spawn"). With this switch on, and iceandfire_structure_dens on, the whole caves keep the value's distance instead; everything else keeps Ice and Fire's.

**Trade-off** (off by default): dragon caves can come nearer to or stay farther from the spawn than Ice and Fire's setting says.

**Value:** the smallest distance of a dragon cave from the world spawn in blocks, default 800 (COO's default), range 0-30000000

**Idea:** Collections Of Optimizations (iafdragonfix.caveSpawnDistance), idea text only

With Collections Of Optimizations: COO's iafdragonfix.caveSpawnDistance makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Ice and Fire 2.1.13 (Ryzen 9 3900X): the caves' distance test gave Ice and Fire's own answer in 200,000 random places near and far from the limit; with the switch on the caves used the value (800, and 1500 when set).

**Ships switched off.** Set the key to `true` to use it.
