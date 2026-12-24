# Alex's Caves

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Twelve controls for **Alex's Caves 2.0.2** (mod id `alexscaves`). Two are in its magnetism code: one point-of-interest query instead of two, and equipment checked without cloning arrays. One remembers the rare cave biome lookup per column during world generation. One is a fix: the Teletor's spawn setup stays inside the generation region, which stops a crash with C2ME. One, added in 1.0.36, reuses the client's item renderers for its 3D items. One, added in 1.0.45, answers the screen-shake search without walking the entity sections while no shaking mob exists. One, added in 1.1.0, ends its rare cave biome hook at once in dimensions that none of its biome conditions lists (by default every dimension but the overworld), such as the Nether and the planets of space mods. Four came in 1.1.3. Three of them are for world generation: noise answers, biome writes and the climate in the middle of a cave area are no longer worked out or written again and again while a cave is carved. The fourth lets an entity that stands on the ground look for other entities only when it has to. One, added in 1.1.4, asks the mod's own map of rare caves whether an Abyssal Chasm is near a shipwreck or an ocean monument before it looks up the biomes of 3,000 places. Background on [[Generation context fixes]]. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind | Result |
|---|---|---|---|---|---|
| [`alexscaves_cave_biome_writes_once`](#alexscaves_cave_biome_writes_once) | Alex's Caves 2.0.2 | BOTH | 1.1.3 | opt | 0.9 → 0.1 % of generation time in the Abyssal Chasm |
| [`alexscaves_cave_noise_memo`](#alexscaves_cave_noise_memo) | Alex's Caves 2.0.2 | BOTH | 1.1.3 | opt | 20 → 9 to 17 % of generation time in the Abyssal Chasm |
| [`alexscaves_cell_climate_memo`](#alexscaves_cell_climate_memo) | Alex's Caves 2.0.2 | BOTH | 1.1.3 | opt | 5.2 → 0.7 ms per chunk |
| [`alexscaves_chasm_map_first`](#alexscaves_chasm_map_first) | Alex's Caves 2.0.2 | BOTH | 1.1.4 | opt | 2.2 → 0.7 % of the server's CPU samples |
| [`alexscaves_collide_on_demand`](#alexscaves_collide_on_demand) | Alex's Caves 2.0.2 | BOTH | 1.1.3 | opt | 747 → 415 ns per movement on the ground |
| [`alexscaves_equipment_enumeration`](#alexscaves_equipment_enumeration) | Alex's Caves 2.0.2 | BOTH | 1.0.8 | opt | 64 → 0 B per call |
| [`alexscaves_item_renderer_reuse`](#alexscaves_item_renderer_reuse) | Alex's Caves 2.0.2 | CLIENT | 1.0.36 | opt | 248 → 39 ns and 1,400 → 16 B per draw |
| [`alexscaves_magnet_query`](#alexscaves_magnet_query) | Alex's Caves 2.0.2 | BOTH | 1.0.2 | opt | one POI query instead of two |
| [`alexscaves_rare_biome_column_memo`](#alexscaves_rare_biome_column_memo) | Alex's Caves 2.0.2 | SERVER | 1.0.28 | opt | 112 → 20 ns and 422 → 5 B per lookup |
| [`alexscaves_rare_biome_dimension_first`](#alexscaves_rare_biome_dimension_first) | Alex's Caves 2.0.2 | BOTH | 1.1.0 | opt | 23.9 → 5.0 % of the Moon's generation time, 15.2 → 1.7 % on Mars |
| [`alexscaves_shake_scan_presence_gate`](#alexscaves_shake_scan_presence_gate) | Alex's Caves 2.0.2 | CLIENT | 1.0.45 | opt | 5,523 → 14 ns and 5,040 → 72 B per frame with 300 mobs around |
| [`alexscaves_teletor_generation_context`](#alexscaves_teletor_generation_context) | Alex's Caves 2.0.2 | BOTH | 1.0.11 | fix | fixes a crash with C2ME |

---

### alexscaves_magnet_query

**Since:** 1.0.2 · **Script (1.0.19 and earlier):** `bons_and_furious-MagnetUtil.js`
**Patched:** `com.github.alexmodguy.alexscaves.server.entity.util.MagnetUtil.tickMagnetism`
**Mixins (since 1.0.20):** [`MagnetUtilQueryMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves/MagnetUtilQueryMixin.java), [`LivingEntityJumpingAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves/LivingEntityJumpingAccessor.java)

**What upstream did.** Ran **two** nearby-magnet point-of-interest queries per eligible entity per tick, one for attracting and one for repelling magnets.

**What the patch does.** Runs a single traversal and partitions the results in their original order before the unchanged force callbacks and the rest of the tick.

**What stays the same.** Force accumulation order, radius, per-tick response, motion, attachment and world-wide magnet operation; no persistent cache and no biome restriction. 1,772 assertions equal, including 250 raw-bit force/velocity comparisons with the original method.

**With Collections Of Optimizations** (tested 4.4, since 1.0.27). Its option `alexscaves.singleMagnetQuery` makes the same change. While that option is on, this control steps aside; while it is off, this control applies and leaves COO's copy out, so only one copy runs. See [[Compatibility and target versions]]. With both copies (1.0.26 and earlier), Mixin refused COO's wrappers inside this patch and the game crashed on the first magnetism tick.

**Measured.** The magnetism hotspot was about 3.8 % of sampled server-thread busy time in the profile that motivated this; that is a baseline cost, not a measured saving, because the assertion harness measured equivalence rather than time.

---

### alexscaves_equipment_enumeration

**Since:** 1.0.8 · **Script (1.0.19 and earlier):** `furious8-magnet.js`
**Patched:** `MagnetUtil.isDynamicallyMagnetic`
**Mixin (since 1.0.20):** [`MagnetUtilEquipmentMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves/MagnetUtilEquipmentMixin.java)

**What upstream did.** Called `EquipmentSlot.values()` for every full equipment scan; that enum method returns a **cloned array** each time.

**What the patch does.** Keeps one private copy and iterates it in the same order.

**What stays the same.** The Magnetizing-effect check, the feet-only branch, every equipment and tag callback and the early-return order; equipment changes and tag reloads take effect immediately.

**Measured.** **64 → 0 B per call** in both cases. Wall time: miss 31.60 → 35.31 ns (regressed in the final sample after improving in three earlier runs), last hit 32.92 → 31.12 ns. The consistent result is the removed array, not a time saving; it is kept because it is exact.

---

### alexscaves_teletor_generation_context

**Target:** Alex's Caves 2.0.2 · **Side:** BOTH · **Since:** 1.0.11 (first as a patched JAR 2026-09-11) · **Kind:** fix
**Patched:** `com.github.alexmodguy.alexscaves.server.entity.living.TeletorEntity.finalizeSpawn` — 1.0.19 script `bons_and_furious-TeletorEntity.js`
**Mixin (since 1.0.20):** [`TeletorSpawnContextMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves/TeletorSpawnContextMixin.java)

**What upstream did.** `TeletorEntity.finalizeSpawn` drew from the live world's random four times and added its floating weapon entity to the **live `Level`** even when it was handed a generation region. On a C2ME worker thread the random read stops generation with a `ConcurrentModificationException`, and the weapon insertion reaches into the live world from generation.

**What the patch does.** Takes both the random and the weapon insertion from the supplied region.

**What stays the same.** Ordinary spawning keeps the original path; weapon choice, equipment and enchantment logic and the Teletor-weapon UUID links are unchanged. **Deliberate difference:** during generation the four draws come from the region's random (same distribution) and the weapon is saved with the chunk instead of being added to the live world.

**Measured.** Fixes a C2ME crash. Twelve helper boundary/error cases and 2,000 concurrent operations pass; the actual Forge-transformed original fails on a worker thread, while the patched method passes 16 Teletors and 16 snails per native test with every weapon contained and linked. Together with `scuba_gear_generation_context` the exact 172-chunk C2ME ocean-ruin replay completes in 65.875 s.

---

### alexscaves_rare_biome_column_memo

**Since:** 1.0.28 · **Target:** Alex's Caves 2.0.2 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`RareBiomeColumnMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves/RareBiomeColumnMixin.java)

**Alex's Caves rare-biome lookup once per column.** Alex's Caves asks, before every overworld noise-biome lookup, whether a rare cave biome sits at that spot: a Voronoi cell search with two noise samples and its own allocations. The answer does not depend on height, yet a chunk's biome fill asks it for every quart of every section: 3,072 times per 768-high chunk for the same 16 columns. Each world generation thread now keeps the answers for the columns it is filling, keyed by the seed, the column, Alex's Caves' width-randomness setting and its configuration generation, and hands back the object Alex's Caves returned for that key. Every other lookup runs Alex's Caves' own code.

**Measured:** 112 -> 20 ns and 422 -> 5 B per lookup on real classes (0.34 -> 0.06 ms per 768-high chunk); 907,201 checks identical.

---

### alexscaves_item_renderer_reuse

**Since:** 1.0.36 · **Target:** Alex's Caves 2.0.2 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`AlexsCavesRendererMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/item_renderers/AlexsCavesRendererMixin.java), [`AlexsCavesStackRendererMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/item_renderers/AlexsCavesStackRendererMixin.java)

**Alex's Caves item renderer reuse.** Every draw of an Alex's Caves item with a 3D model (raygun, gauntlets, spears, dread bow, ...) built a new item renderer with seven dummy block entities. One renderer per item is now kept and reused on the render thread and dropped at every resource reload; the dread bow's dummy arrow, which a new renderer starts without, is cleared before each reuse, so the bow still makes its arrow per draw as before. Same draw calls and pixels.

**Idea:** Collections Of Optimizations (cataclysm.shareItemRenderer), idea text only, widened to other mods

**Measured:** per draw 248 ns and 1,400 B -> 39 ns and 16 B before capability listeners; 0 state differences (Core Ultra 9 285K).

**Fixed in 1.0.49.** The reused renderers kept the last world's client level in memory after you left it. They are now reset when the client level unloads.

---

### alexscaves_shake_scan_presence_gate

**Since:** 1.0.45 · **Target:** Alex's Caves 2.0.2 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`AlexsCavesShakeGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/client_shake_gate/AlexsCavesShakeGateMixin.java)

**Alex's Caves: the screen-shake search walks no entity sections while no shaking mob exists.** Every frame Alex's Caves checks every mob within 64 blocks of the camera for screen-shaking creatures (tremorsaurus, tremorzilla, sauropods, forsaken, gum worms). vanilla_entity_class_count_layer now counts those creatures; while the level holds none, the search is answered without walking the entity sections (see vanilla_entity_walk_skip). The camera and its random tremor offsets are exactly as before.

**Idea:** Collections Of Optimizations, idea text only

With Collections Of Optimizations (tested 5.1, client): its option alexscaves.cacheShakeScan changes the same search. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 5,523 ns and 5,040 bytes per frame with 300 mobs around, 14 ns and 72 bytes with the switch (Core Ultra 9 285K).

---

### alexscaves_rare_biome_dimension_first

**Since:** 1.1.0 · **Target:** Alex's Caves 2.0.2 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`AlexsCavesHandlerGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves_dimension_gate/AlexsCavesHandlerGateMixin.java), [`BiomeConfigGenerationMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves_dimension_gate/BiomeConfigGenerationMixin.java), [`ConditionDimensionsAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves_dimension_gate/ConditionDimensionsAccessor.java)

**Alex's Caves: rare cave biomes are not tried in dimensions they cannot appear in.** Alex's Caves hooks every biome lookup of every multi-noise dimension. For a position inside one of its rare-biome cells it samples the climate at the position, then for each of its biome conditions samples it again at the cell centre and tests five climate ranges and the depth, and only at the end tests whether the condition allows the dimension. Its cave biomes are overworld-only by default, so in the other dimensions it hooks (the Nether, the planets of space mods) all of that work is thrown away on every lookup. With the switch the dimension is tested first: when none of Alex's Caves' biome conditions lists the dimension, its hook ends at once, as it ends after the work. The answer is kept per biome source and worked out again when Alex's Caves reloads its biome config. A biome source that was not given its dimension, a condition without a dimension list, or any failure runs the original. Every biome stays the same.

**Idea:** ours

**Measured:** pregenerating 576 chunks on the Moon and 256 on Mars (two planets of a space mod) in this pack (about 520 mods, Tectonic terrain, C2ME) on an otherwise idle Ryzen 9 3900X (12 cores, 32 GB), recorded with JFR: Alex's Caves' hook took 23.9 % of the Moon's and 15.2 % of Mars' world-generation worker time without the switch, 5.0 % and 1.7 % with it. This pack's Nether is unchanged (4.5 %): its lookups go through a biome source Alex's Caves never gives a dimension (BCLib's Nether source), where Alex's Caves lets every dimension pass, so the original runs there. A run that let every hook run as shipped counted 4,681,915 lookups the switch skips and 0 in which Alex's Caves set a biome.

---

### alexscaves_cave_noise_memo

**Since:** 1.1.3 · **Target:** Alex's Caves 2.0.2 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ACMathNoiseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves_carving/ACMathNoiseMixin.java)

**Alex's Caves: repeated noise samples while a cave is carved are remembered.** Alex's Caves carves its caves block by block and asks its noise functions for every block of a column, although most of the questions depend only on the column or on every tenth block of it. With the switch each thread remembers the last answers per column and noise. The answers are the same numbers bit for bit, so the caves have the same shape.

**Idea:** Alex's Caves Optimization (its store page), idea text only; the code is ours

**Measured:** test harness, time for one block test of a cave shape: 65 % less for the seamounts of the Abyssal Chasm, 48 % for its trench, 15 to 35 % for three other caves, 0 to 9 % more for the magnetic caves, where no question comes back. In the pack, six cave areas generated: 95 % of the 186 million flat and 84 % of the 374 million deep questions were answered from memory, every one computed again, none different. World generation, recorded twice with and twice without: in the Abyssal Chasm this noise took 20 % of the generation threads' time without the switch, 17 and 9 % with it. In the other five caves neither a gain nor a loss could be seen in the pack.

**Since 1.1.4** a thread finds its own table of answers faster. Finding it took about 5 % of the processor time for new chunks in an Abyssal Chasm, so the figures above, measured with 1.1.3, are a little worse than what the control does now.

---

### alexscaves_cave_biome_writes_once

**Since:** 1.1.3 · **Target:** Alex's Caves 2.0.2 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`CaveBiomeSectionsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves_carving/CaveBiomeSectionsMixin.java), [`TrenchBiomesOnceMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves_carving/TrenchBiomesOnceMixin.java)

**Alex's Caves: a cave writes its biome into a chunk once, not up to 32 times.** When a cave is carved, Alex's Caves writes the cave biome into every 16 block section twice, and the Abyssal Chasm does all of that again after every row of blocks, up to 16 times for one chunk. Writing it again changes nothing. With the switch each section is written once, at the moment of the first write.

**Idea:** Alex's Caves Optimization (its store page), idea text only; the code is ours

**Measured:** in the pack, six cave areas generated: 63,991 repeated writes compared, none would have changed anything. World generation, recorded twice with and twice without: 0.9 % of the generation threads' time in the Abyssal Chasm without the switch, 0.1 % or less with it. In the other caves they cost next to nothing.

---

### alexscaves_cell_climate_memo

**Since:** 1.1.3 · **Target:** Alex's Caves 2.0.2 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`CellCentreSampleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves_cell_climate/CellCentreSampleMixin.java), [`CheckedSamplerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves_cell_climate/CheckedSamplerMixin.java)

**Alex's Caves: the climate at the centre of a cave biome cell is worked out once per height.** Wherever Alex's Caves could place one of its cave biomes, it looks at the climate in the middle of that area for every single biome lookup. The middle is the same for the whole area, so all 16 columns of a chunk ask for the same points. With the switch each thread remembers the answers for these points while it works on the chunk. The key is the full position, and only climate data made of known functions of the position is remembered, so every biome is the one Alex's Caves would place. It also leaves vanilla_climate_sample_repeat its own remembered sample, which the lookup right after can then use. A biome mod that adds its own climate functions keeps the original code.

**Idea:** Alex's Caves Optimization (its store page), idea text only; the code is ours

**Measured:** test harness, all these questions of one chunk inside such an area: 5.2 ms before, 0.7 ms with the switch. In the pack, six cave areas generated: 95 % of 15.1 million questions answered from memory, every one computed again, none different. World generation, recorded in six cave areas: this check took 0.4 to 1.6 % of the generation threads' time without the switch, 0.05 to 0.2 % with it.

---

### alexscaves_collide_on_demand

**Since:** 1.1.3 · **Target:** Alex's Caves 2.0.2 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`EntityCollideOnDemandMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves_collide/EntityCollideOnDemandMixin.java), [`MovingBlockSeenMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves_collide/MovingBlockSeenMixin.java)

**Alex's Caves: moving entities look for other entities only when they have to.** Alex's Caves replaces the step that works out where a moving entity ends up, so that its moving magnetic blocks can be stood on. Its version first collects every solid entity around the mover and then searches for moving blocks, for every mob, item and projectile in every tick. With Radium installed that list is only looked at when the blocks of the world leave some movement over, and for a mob or item that stands on the ground they do not: gravity is stopped by the floor. For an entity that rests on the ground the switch makes both searches only when the list is read, with the same arguments, so it skips them, as it does with Radium but without Alex's Caves. For entities that walk or fall they are made as before. The search for moving blocks is also left out for everyone as long as the game has not created one. Every movement ends exactly where it did. Without Radium only the search for moving blocks can be saved.

**Idea:** Collections Of Optimizations (alexscaves.radiumEntityCollisions), idea text only; the code is ours

**Measured:** 480,000 movements computed both ways, with boats, body parts and moving blocks around the movers: the same result bit for bit. Per movement with Radium (Core Ultra 9 285K), before and after: standing on the ground 747 and 415 ns, walking 1300 and 1229 ns, falling 404 and 367 ns. Once a moving block has existed: standing 706 and 424 ns, walking 1237 and 1263 ns, falling 403 and 417 ns, so walking and falling then cost 2 to 3 % more than without the switch. In recordings of our pack the two searches took about 1.1 % of the server thread's time, which is the most this can save.

---

### alexscaves_chasm_map_first

**Since:** 1.1.4 · **Target:** Alex's Caves 2.0.2 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`MonumentChasmMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/climate_trace/MonumentChasmMixin.java), [`ShipwreckChasmMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/climate_trace/ShipwreckChasmMixin.java)

**Alex's Caves: its own map says whether the Abyssal Chasm is near a shipwreck.** Alex's Caves keeps shipwrecks and ocean monuments away from its Abyssal Chasm. To know whether one is near it asks for the biome of more than 3,000 cells around every candidate, on land too. The chasm only comes from the mod's own map of rare caves, so with this switch that map is asked first, and the 3,000 look-ups are only made near one of the chasm's cells. Shipwrecks and monuments stand where they stood. Needs vanilla_climate_search_trace.

**Idea:** ours

**Measured:** recorded with JFR while a dedicated server pregenerated 2 x 1,024 new chunks in this pack (about 520 mods, Tectonic terrain, C2ME), two runs per setting on a Core Ultra 9 285K (24 cores, 64 GB) that had other work to do as well: the look-ups around shipwreck candidates fell from 2.2 % to 0.7 % of the server's CPU samples. Server runs that made all of them anyway compared 268 candidates, a test harness 93,000 more, and found 0 differences.
