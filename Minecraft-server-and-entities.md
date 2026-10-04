# Minecraft: server and entities

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 165-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Twenty-three controls added in 1.0.30 for vanilla Minecraft 1.20.1 code that runs on the server: block-entity and chunk ticking, mob goals and searches, entity lookups, item merging, saving and packet sending. In singleplayer the same code runs on the integrated server. Each one gives the same results as the original code; the one fix (`vanilla_entity_section_x_overflow`) removes a crash far from the world origin. Several are marked "public value": the work they remove hardly showed up in the reference pack and matters in other packs (large item piles, many item frames with maps, long pipe or goat farms). The world-generation and client controls for vanilla code are on [[Minecraft itself]].

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`vanilla_background_level_dat`](#vanilla_background_level_dat) | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt |
| [`vanilla_background_saves`](#vanilla_background_saves) | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt |
| [`vanilla_connection_flush_batching`](#vanilla_connection_flush_batching) | Minecraft 1.20.1 (Forge 47.4.16, Netty 4.1.82) | BOTH | 1.0.30 | opt |
| [`vanilla_cursor_counters`](#vanilla_cursor_counters) | Minecraft 1.20.1 | BOTH | 1.0.30 | opt |
| [`vanilla_entity_class_count_layer`](#vanilla_entity_class_count_layer) | Minecraft 1.20.1 | BOTH | 1.0.30 | opt |
| [`vanilla_entity_section_x_overflow`](#vanilla_entity_section_x_overflow) | Minecraft 1.20.1 | BOTH | 1.0.30 | fix |
| [`vanilla_fire_scan_loop`](#vanilla_fire_scan_loop) | Minecraft 1.20.1 | BOTH | 1.0.28 | opt |
| [`vanilla_framed_map_holder_scan`](#vanilla_framed_map_holder_scan) | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt |
| [`vanilla_game_event_registry_lookup`](#vanilla_game_event_registry_lookup) | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt |
| [`vanilla_goal_flags_none_disabled`](#vanilla_goal_flags_none_disabled) | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt |
| [`vanilla_item_merge_candidates`](#vanilla_item_merge_candidates) | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt |
| [`vanilla_long_jump_weighted_pick`](#vanilla_long_jump_weighted_pick) | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt |
| [`vanilla_raycast_fluid_none`](#vanilla_raycast_fluid_none) | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt |
| [`vanilla_repellent_search_sections`](#vanilla_repellent_search_sections) | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt |
| [`vanilla_selector_type_index`](#vanilla_selector_type_index) | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.29 | opt |
| [`vanilla_spawn_gate_visibility_memo`](#vanilla_spawn_gate_visibility_memo) | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt |
| [`vanilla_strip_formatting_fast_path`](#vanilla_strip_formatting_fast_path) | Minecraft 1.20.1 | BOTH | 1.0.30 | opt |
| [`vanilla_suffocation_scan_loop`](#vanilla_suffocation_scan_loop) | Minecraft 1.20.1 | BOTH | 1.0.28 | opt |
| [`vanilla_sun_burn_deferred_wet_check`](#vanilla_sun_burn_deferred_wet_check) | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt |
| [`vanilla_tag_membership_ids`](#vanilla_tag_membership_ids) | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt |
| [`vanilla_ticker_range_memo`](#vanilla_ticker_range_memo) | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt |
| [`vanilla_ticking_chunk_memo`](#vanilla_ticking_chunk_memo) | Minecraft 1.20.1 (Forge 47.4.16; with or without ModernFix) | BOTH | 1.0.29 | opt |
| [`vanilla_turtle_egg_search_sections`](#vanilla_turtle_egg_search_sections) | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt |

---

### vanilla_suffocation_scan_loop

**Since:** 1.0.28 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`EntityInWallScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_entity/EntityInWallScanMixin.java)

**Suffocation check without a stream.** Every living entity asks Entity.isInWall every tick, and vanilla answers by building a Java stream over the one to four blocks around its eyes (a spliterator, a pipeline and the match operation's objects) before testing a single block. The check now walks the same block positions in the same order with the game's own test and stops at the same block. Any other use of that stream still gets the vanilla stream.

**Measured:** 96 -> 49 ns and 200 -> 80 B per isInWall call on real classes; 840,000 checks identical (with the fire check below).


---

### vanilla_fire_scan_loop

**Since:** 1.0.28 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`EntityFireScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_entity/EntityFireScanMixin.java)

**Fire check of moving entities without a stream.** At the end of every movement, every moving entity checks whether it touches fire or lava through a Java stream over the blocks in its box (a spliterator, a pipeline, a map stage and the match operation's objects). The check now asks the same chunk-loaded question first and reads the same blocks in the same order with the game's own test. A level class that streams its blocks differently keeps its own stream. In the profile this was twice the cost of the suffocation check above.

**Measured:** 555 -> 301 ns and 680 -> 440 B per moving entity per tick on real classes; 840,000 checks identical (with the suffocation check above).


---

### vanilla_ticking_chunk_memo

**Since:** 1.0.29 · **Target:** Minecraft 1.20.1 (Forge 47.4.16; with or without ModernFix) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixin:** [`ChunkHolderTickingMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/chunk_tick/ChunkHolderTickingMemoMixin.java)

**Chunk holders remember their ticking chunk.** Every server tick asks each loaded chunk's holder for its ticking chunk: the holder's chunk future, its result and the chunk inside it, two extra objects per chunk that are usually cache misses. Each holder now keeps the future it last answered for and that answer in two fields of its own, recorded only once that future has completed normally (a completed future's result never changes), and answers from them while the holder still has that same future. A new, unfinished or failed future runs the original code. Only the server thread uses the record; other threads, and every call while C2ME's no-tick view distance is on, run the original code.

**Measured:** offline on the real class (ModernFix's version of the method, as installed) with the caches emptied before each pass: 20.9 -> 7.8 ns per chunk (laid out in order) and 18.2 -> 8.2 ns (scattered), warm 12.8 -> 4.3 and 10.2 -> 3.9 ns, no allocation; 327,815 calls identical over 72,185 future changes, plus other-thread and concurrent runs (1.5 million checks). In-game JFR before: the method and the future read under it were 3.1-4.4% and 4.2% of the integrated server thread (Bons and Furious 1.0.26).


---

### vanilla_selector_type_index

**Since:** 1.0.29 · **Target:** Minecraft 1.20.1 (Forge 47.4.16) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixins:** [`EntityLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/EntityLookupMixin.java), [`EntitySelectorMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/EntitySelectorMixin.java), [`EntitySelectorParserMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/EntitySelectorParserMixin.java), [`EntitySelectorTypeOptionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/EntitySelectorTypeOptionMixin.java)

**Entity selectors with a type tag only visit entities of those types.** A data-pack selector such as @e[type=#incendium:mobs_no_player,tag=!in.checked] walks every loaded entity of the level and runs isAlive and the selector's checks on each one, because vanilla only narrows a scan by type for type=&lt;one id>. Data-pack clock functions run such scans several times a tick (Incendium's main clock: seven type-tag scans every tick). When the selector's first option is a type tag or a negated type, the scan now walks a per-level index of the loaded entities grouped by type and visits only the types the option accepts (plus entities of classes with their own isAlive, health or type methods), in the level's own entity order. Same entities, same order, same limit and sorting; every other selector and every other entity query runs vanilla's code.

**Measured:** offline on the real classes (with Radium's entity data tracker, as installed), seven Incendium-style scans over 1,800 entities 1.64x faster with half of them in the tag and 2.39x with a modded-like mix (up to 7x per scan), no extra allocation; 82,480 selector runs and 2.7 million selected entities identical to vanilla, 6,000 entity adds/removals with the index in step. In-game JFR before: these scans were 3.7-4.9% of the integrated server thread (Bons and Furious 1.0.26).


---

### vanilla_sun_burn_deferred_wet_check

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixin:** [`MobSunBurnOrderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mob_sunburn/MobSunBurnOrderMixin.java)

**Sun-burn checks ask "wet?" only when it can matter.** Zombies, skeletons, phantoms and modded undead ask every daytime tick whether they are in water, rain or a bubble column before the light test and the random roll that decide whether they may burn at all (the roll passes at most 4% of the time). That question reads blocks at the mob's feet and, with Slice & Dice, three more above its feet and head. The switch asks it after the light test and the roll pass, in the same "and" of the same conditions: same answer, the same random numbers. Mob classes with their own water checks or water update keep the original order (18 of the pack's 1,579 mob classes); Spawn's moonstone and sunstone checks in the same method run unchanged.

**Idea:** Gale and Leaf ("Optimize sun burn tick"), idea text only.

**Measured:** offline on the real class (with Spawn's real hooks), mob and chunk data in cache as in the mob's own tick: 130 -> 100 ns and 138 -> 116 B per call without Slice & Dice's reads, 336 -> 128 ns and 271 -> 120 B with them (as in this pack; a busier rerun 255 -> 197 and 583 -> 257 ns); 400,000 calls identical (1.6 million checks). In-game JFR before: the method was 0.5% of the integrated server thread with undead mobs in daylight (Bons and Furious 1.0.26).


---

### vanilla_connection_flush_batching

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16, Netty 4.1.82) · **Side:** BOTH (acts on the server thread) · **Kind:** opt

**Mixins:** [`ConnectionFlushBatchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/network_flush/ConnectionFlushBatchMixin.java), [`TickChunksBatchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/network_flush/TickChunksBatchMixin.java)

**Packet bursts are flushed once instead of once per packet.** Every packet the server sends is handed to the network thread as its own task, which wakes that thread up and then writes and flushes the packet on its own, one socket write per packet. The entity tracker and the block/light change broadcast send hundreds of small packets per tick in one burst, and a player's own tick (chunks, inventory) another. Inside those bursts the same tasks are queued in the same order without waking the network thread, each writes its packet without flushing, and every connection is flushed once when the burst ends, still within the tick. The packets, their order and every byte on the wire stay the same (compression and encryption see the same sequence). Packets with a send listener (disconnects), keep-alives, protocol switches and packets from other threads take Minecraft's usual path.

**Idea:** Krypton (flush consolidation), VMP (avoid network wakeups) and Paper's connection patch title, idea text only

**Measured:** 40 randomized runs over a real encrypted socket and 4 over the integrated server's local channel: identical byte streams and send-listener order. 300-packet bursts: 300 socket flushes -> 1, network thread CPU 8.7 -> 2.6 us per packet, server thread 235 -> 161 ns per send when other work runs between sends.


---

### vanilla_background_saves

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16) · **Side:** BOTH (acts on the server thread of a running server) · **Kind:** opt

**Mixins:** [`SavedDataWriteMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/SavedDataWriteMixin.java), [`PlayerDataStorageWriteMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/PlayerDataStorageWriteMixin.java), [`PlayerAdvancementsWriteMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/PlayerAdvancementsWriteMixin.java), [`ServerStatsCounterWriteMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/ServerStatsCounterWriteMixin.java), [`DimensionDataStorageWaitMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/DimensionDataStorageWaitMixin.java), [`NbtIoReadWaitMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/NbtIoReadWaitMixin.java), [`SaveFlushMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/SaveFlushMixin.java), [`LevelSaveFlushMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/LevelSaveFlushMixin.java), [`WorldAccessWaitMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/WorldAccessWaitMixin.java)

**Saved data and player files are written by a background writer.** An autosave makes the server thread gzip and write every changed saved-data file (data/*.dat of every dimension) and every player's .dat, advancements and stats file before the tick can go on. The server thread still builds each file's content at the same moment as before (the same NBT and text); one background writer then compresses and writes it with the same streams, the same temporary file and the same replace, strictly in order, so the files end up byte for byte the same. Bytes reach disk a moment later; a hard crash in that window loses the newest copy that vanilla would have written. Every read of these files, /save-all flush, world close, server stop and world backups wait for the writer first. Mods whose saved data writes its own file format (Mekanism, Create, Refined Storage, Structure Gel here) stay synchronous, and so do player .dat files while any mod listens to Forge's player-save event (none in this pack).

**Idea:** BetterAutoSave, Fast Async World Save and Paper's incremental saving, idea text only

**Measured:** 289 saved-data files from 0 bytes to 3 MB, 150 player saves, 40 advancement and 40 stats files came out byte for byte identical, also for unwritable files and broken tags (761 checks). All 500 data files of a reference server at once: the server thread 4.9 s -> 0.9 s. A real autosave of the reference server spent about 175 of its 588 ms in this compression and writing.


---

### vanilla_background_level_dat

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16) · **Side:** BOTH (acts on the server thread of a running server) · **Kind:** opt

**Mixins:** [`LevelDatWriteMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/LevelDatWriteMixin.java), [`LevelDatFlushMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/LevelDatFlushMixin.java)

**level.dat is written by the same background writer.** Every autosave also rewrites level.dat (world settings plus Forge's registry snapshot, about 1.2 MB compressed on the reference server) on the server thread. The server thread still builds its content as before; the background writer of the switch above compresses it, writes the temporary file and replaces level.dat (keeping level.dat_old), in order with the other files. Bytes reach disk a moment later; a hard crash in that window loses the newest copy that vanilla would have written. /save-all flush, world close, server stop, backups and every read of level.dat wait for the writer first.

**Idea:** BetterAutoSave and Paper's incremental saving, idea text only

**Measured:** the same writer and proof as above; on the reference server the compression and writing of level.dat took about 80 ms of every autosave.

**Ships switched off.** Set the key to `true` to use it.


---

### vanilla_spawn_gate_visibility_memo

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixins:** [`ServerLevelEntityManagerAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/spawn_gate/ServerLevelEntityManagerAccessor.java), [`EntityManagerEpochsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/spawn_gate/EntityManagerEpochsMixin.java), [`ServerLevelSaveEpochsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/spawn_gate/ServerLevelSaveEpochsMixin.java), [`LevelChunkVisibilityMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/spawn_gate/LevelChunkVisibilityMixin.java), [`ServerChunkCacheSpawnGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/spawn_gate/ServerChunkCacheSpawnGateMixin.java)

**Ticking chunks remember their spawning gate.** Every server tick asks, for each ticking chunk, whether natural spawning is allowed there: a lookup of the chunk in the entity manager's map of every loaded chunk, usually two cache misses per chunk. Each chunk now remembers its last answer. The map changes in one place only (a chunk's status change), and that change marks its 8x8-chunk region as changed, so every chunk of the region asks the map again; saves mark everything as changed. While nothing changes around a chunk, the answer comes from the chunk itself and is always the map's answer. Steps aside when ServerCore is installed, because ServerCore changes the same call.

**Idea:** our own (found in the 1.0.26 profile while measuring the natural-spawning census).

**Measured:** offline on the real classes, 1,000 ticking chunks among 6,000 loaded ones: 30.0 -> 10.5 ns per chunk warm, 251.7 -> 119.6 ns with the caches emptied (2.1x); 1.3 million answers identical over 250,000 status changes, saves and a moving player (80% of answers remembered while 24 edge chunks per tick change). In-game JFR before: the lookup was 1.8-2.8% of the integrated server thread (Bons and Furious 1.0.26).


---

### vanilla_tag_membership_ids

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`HolderReferenceTagIdsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tag_ids/HolderReferenceTagIdsMixin.java), [`TagKeyIdMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tag_ids/TagKeyIdMixin.java)

**Tag tests compare tag numbers.** Every tag test of a block, item, entity type, fluid or biome ("is this block climbable", "is this item a sword") asks the holder's tag set, which hashes the tag key and compares it with the record's generated equals against colliding entries, touching each compared key, its name and both strings. Each tag key now carries a number for its content (equal keys always share a number), and each holder keeps the sorted numbers of its current tag set; a test compares numbers. The holder rebuilds its numbers whenever its tag set is another object (every tag load and reload), so the answer is always the set's own. Sets that are not the JDK's immutable sets keep the original call.

**Idea:** Leaf ("Cache block state tags"), idea text only; our design at the holder level covers every registry.

**Measured:** offline on the real classes, 3,000 holders: 41-55 -> 17-21 ns per test warm (2.1-2.6x), 106-185 -> 66-107 ns with the caches emptied (1.5-1.7x), no allocation; 561,200 tests identical over 29,900 tag rebinds, mutable and polluted sets and racing readers (577,000 checks). In-game JFR before: the tag set test was 2.5-2.9% of the integrated server thread (Bons and Furious 1.0.26), 90% of it in the key's equals.


---

### vanilla_ticker_range_memo

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixins:** [`DistanceManagerTrackerAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ticker_gate/DistanceManagerTrackerAccessor.java), [`TickingTrackerEpochsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ticker_gate/TickingTrackerEpochsMixin.java), [`TickerWrapperMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ticker_gate/TickerWrapperMemoMixin.java), [`LevelTickerContextMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ticker_gate/LevelTickerContextMixin.java), [`ServerLevelTickerGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ticker_gate/ServerLevelTickerGateMixin.java)

**Block-entity tickers remember whether their chunk ticks.** Every tick, each block entity in the level's ticking list asks whether its chunk is in block-ticking range: a lookup of the chunk in the ticket tracker's map. vanilla_block_ticking_range_memo answers a repeat of the same chunk, but most chunks hold one or two tickers and sculk sensors ask about other chunks in between, so the map lookups it leaves were still 3.6% of the integrated server thread. Each ticker now remembers its own last answer. The map changes in one place only, and every change advances the tracker's version and marks the 8x8-chunk region it touched, so a ticker asks the map again whenever its region may have changed. While nothing changes around it, the answer comes from the ticker itself and is always the map's answer. Other callers, and tickers of other mods, ask the map as before.

**Idea:** our own (found in the 1.0.26 profile: the cost vanilla_block_ticking_range_memo leaves).

**Measured:** offline on the real classes with vanilla_block_ticking_range_memo on: 30,000 tickers of 20 players 17.8 -> 10.0 ns per ticker (1.8x), 2,050 tickers of one player 10.5 -> 9.3 ns, the old memo's 11 bytes per ticker of garbage gone; 3.4 million loop answers identical with the switch on and off, over ticket changes during the loop, chunk unloads, other threads and other levels (93% remembered while a player moves). In-game JFR before: the lookup was 3.6-3.9% of the integrated server thread (Bons and Furious 1.0.26).


---

### vanilla_framed_map_holder_scan

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixin:** [`MapItemSavedDataFramedMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_framed_maps/MapItemSavedDataFramedMixin.java)

**Maps in item frames stop scanning every player's inventory for every player.** Every half second each map in an item frame updates itself once for every player in the dimension, and each of those updates checks, for every player the map has seen, whether that player carries the map, by scanning the whole inventory (with Curios, the curio slots too). For a map in a frame the answer cannot change what happens next (the map counts as carried because it is framed), so that inner check now skips the scan. The first check of each update, whose answer matters, maps held in hands, and other mods' map additions (Moonlight, Better Nether Map, Vivecraft) are unchanged; markers, frames and the data sent to players stay the same.

**Idea:** Lithium (framed map updates), Paper ("Improve Maps in item frames performance"), titles and idea text only

**Measured:** public value; not visible in this pack (0.000% in our own recordings). Offline on the real classes, one framed map's update: 1 player 996 -> 765 ns (1.30x), 10 players 7.2 -> 5.1 us (1.40x), 30 players 21.8 -> 15.9 us (1.38x), without Curios' extra slot scan; 600 scenarios (50,400 updates with held maps, removed players and players carrying copies) left identical markers, frames and player states.


---

### vanilla_game_event_registry_lookup

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixins:** [`GameEventDispatcherMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_game_events/GameEventDispatcherMixin.java), [`LevelChunkRegistriesAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_game_events/LevelChunkRegistriesAccessor.java)

**Game events skip chunk sections without listeners instead of creating empty registries.** Every game event (a step, a landing, a splash, eating, a block change, a door or chest...) is offered to the listener registry of every chunk section within 16 blocks, 27 sections. Asking a section for its registry creates an empty one when there is none, and the chunk keeps it for as long as it is loaded, so the next event visits it again. Events now read the registry a section already has and pass over sections that have none, without creating anything. An empty registry has no listener to tell, so the same listeners hear the same events in the same order; block entities and mods that register or remove listeners still use the original lookup, and Valkyrien Skies' handling of events on ships is unchanged.

**Idea:** Lithium (game event dispatch without empty section dispatchers), idea text only

**Measured:** public value; not visible in this pack (game event dispatch was 0-0.26% of the integrated server thread in Bons and Furious 1.0.26). Offline on the real classes: an event with no listener nearby 627 -> 213 ns and 888 -> 24 B (2.9x), with a listener in 4% / 30% of the sections 2.8x / 1.6x, a busy sculk area where every section has listeners unchanged; 300 scenarios with 129,000 events, listeners added and removed during events: identical deliveries, while vanilla kept 346,753 empty registries and the switch 1,202.


---

### vanilla_goal_flags_none_disabled

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`GoalSelectorFlagsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_goal_flags/GoalSelectorFlagsMixin.java)

**Goal selectors skip the disabled-flag loop when nothing is disabled.** Every other tick each mob's goal selectors ask, for every goal, whether one of the goal's control flags (move, look, jump, target) is disabled: a loop over the goal's flags. Flags are only disabled while a rider steers the mob or it sits in a boat, so for nearly every mob the answer is no and the loop decides nothing. The goal's flags are still read once, as before; while nothing is disabled the loop gets an empty set and answers no straight away. Any disabled flag, or a goal without a flag set, runs the original loop.

**Idea:** Paper (goal selector flag sets); idea text only

**Measured:** GoalSelector's flag test is 0.08-0.35% of the integrated server thread (Bons and Furious 1.0.26). Offline on the real classes, 4-12 goals per selector, three runs: 1.06-1.22x per selector tick with Radium's goal set (e.g. 260 -> 229 ns), 1.05-1.26x with vanilla's; unchanged (0.94-1.06x) when a flag is disabled; 400,000 operations identical to vanilla incl. every goal call.


---

### vanilla_item_merge_candidates

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixin:** [`ItemEntityMergeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_item_merge/ItemEntityMergeMixin.java)

**Item merges leave out neighbours that cannot merge before the merge loop.** Every item entity looks for neighbours to merge with every 2 to 40 ticks: it collects every item entity in a small box around it and then tries each one, so in a pile it checks every entity of every other item twice and runs the merge test on it as well. The collection now leaves out the neighbours that the merge test would reject on its first two checks (another item, or both counts together above the stack size), using the same comparisons; everything else goes through vanilla's own checks in the same order. The count check is used only while every stack involved holds at most 64, where the merges themselves cannot change its answer, and items with their own stack-size code are never left out. Same merges in the same order, same capability and stack-size calls.

**Idea:** Lithium (item entity merging grouped by item), idea text only

**Measured:** public value; not visible in this pack (item merging was 0-0.06% of the integrated server thread in Bons and Furious 1.0.26). Offline on the real classes: a 500-entity pile of 50 item types 33.9 -> 17.8 us and 4,161 -> 566 B per merge attempt (1.9x), one item type over half full 1.8x, a 500-entity mob-farm pile with 60% full stacks 1.3x; with Tactical Fishing's merge check (as in this pack) 15.5 kB -> 0.6 kB per attempt. 400 random piles (56,384 merge attempts, 4,215 merges, capability stacks, stacks above 64, items with their own stack size) identical to vanilla.


---

### vanilla_long_jump_weighted_pick

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixin:** [`LongJumpToRandomPosMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_long_jump/LongJumpToRandomPosMixin.java)

**Goats and frogs pick long-jump targets without walking the whole candidate list per pick.** Before a long jump, a goat lists every block in an 11 x 11 x 11 box around it (1,330 candidates; a frog 404) and then draws them one at a time, weighted by distance, until one is a usable landing spot. Every draw adds up all remaining weights, walks the list to the drawn one and searches the list again to remove it, and on a steep slope a goat can go through hundreds of draws in one tick (a frog that wants lily pads empties its whole list in one go). The switch keeps running sums of the weights beside the list, so a draw finds its candidate directly. It makes the same random draw, picks the same candidate and leaves the same list, and checks the list against its sums before every pick (any other change to the list falls back to vanilla's own selection with the same draw). Only vanilla's goat and frog behaviours are handled; other mods' jumping mobs keep the original code.

**Idea:** Lithium (long-jump weighted choice), idea text only

**Measured:** public value; not visible in this pack (no goat jumped during our own recordings). Offline on the real classes: a goat's 1,330 candidates drawn to the end 1.88 ms -> 0.22 ms (8.6x, 1,412 -> 163 ns per draw), a frog's 404 3.5x, a frog draining its list for preferred blocks 2.4x; 600 scenarios (491,000 draws incl. replaced lists and removals behind its back) gave the same candidates, the same lists and the same random numbers.


---

### vanilla_raycast_fluid_none

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`LevelClipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_raycast/LevelClipMixin.java), [`ClipContextAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_raycast/ClipContextAccessor.java)

**Raycasts that ignore fluids skip the fluid reads.** Every step of a raycast reads the fluid in the block it crosses, even when the ray ignores fluids (mobs' line of sight, projectile flight, explosion exposure): for those rays the fluid never matters, and the read is a second chunk lookup of the same position plus a section read. Level now runs such rays with Minecraft's own ray walk and makes every call of the original step except that read. Every other ray, and every level whose class has its own fluid lookup, runs the original code. Stands down whenever another mod gives Level its own raycast (Valkyrien Skies' ship raycasts, or any other mod's): that mod's raycast is kept.

**Idea:** Lithium (raycast), Paper ("Don't lookup fluid state when raytracing"); idea text only

**Measured:** public value; not visible in this pack (0.00% of the integrated server thread, Bons and Furious 1.0.26; and it stands down here because Valkyrien Skies is installed). Offline on the real classes, line-of-sight rays of 8-32 blocks: 1,194 -> 919 ns per ray with vanilla's chunk cache, 1,078 -> 734 ns with Radium's (1.3-1.5x); other rays unchanged; 40,000 rays identical to vanilla incl. chunk lookups, chunk cache and load tickets.


---

### vanilla_turtle_egg_search_sections

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixins:** [`MoveToBlockGoalSearchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_search/MoveToBlockGoalSearchMixin.java), [`RemoveBlockGoalAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_search/RemoveBlockGoalAccessor.java)

**Turtle-egg searches skip sections that cannot hold the target.** Zombies, husks, drowned, zombie villagers and zombified piglins (and mod goals built on the same RemoveBlockGoal, such as Alex's Mobs' and Naturalist's egg goals) look for their target block every 5-10 seconds: about 15,500 positions, each a chunk lookup and two block reads. The search now visits the same positions in the same order and makes the same chunk lookups, but skips the block reads in chunk sections whose palette holds neither the target block nor a block with its own canEntityDestroy: there the test is a pure "no". Every other position runs the goal's own test. Applies only to goal and mob classes that keep vanilla's search, test and restriction methods (checked once per class).

**Idea:** Lithium (non-POI block searches), Leaf, Mobtimizations; idea text only

**Measured:** public value; not visible in this pack (0.00% of the integrated server thread, Bons and Furious 1.0.26). Offline on the real classes, natural terrain: 1,221 -> 673 us per search with vanilla's chunk cache, 925 -> 502 us with Radium's (1.8x; +332 bytes per search); 6,000 searches identical to vanilla incl. chunk lookups, chunk cache and every canEntityDestroy call.


---

### vanilla_repellent_search_sections

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixins:** [`PiglinRepellentSearchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_search/PiglinRepellentSearchMixin.java), [`HoglinRepellentSearchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_search/HoglinRepellentSearchMixin.java)

**Piglin and hoglin repellent searches skip sections without a repellent.** Every piglin and hoglin sensor run (about once a second per mob) looks for the nearest repellent block (soul fire, soul lanterns, warped fungus, ...): 2,601 positions, each a block read and a tag test. The search now visits the same positions in the same order with the same chunk lookups, but skips the block reads in chunk sections whose palette holds no repellent; the first hit is the same position, returned the same way. Only when the whole search box is inside the build height and outside debug worlds; otherwise the original runs.

**Idea:** Lithium (non-POI block searches), Leaf; idea text only

**Measured:** public value; not visible in this pack (0.00% of the integrated server thread, Bons and Furious 1.0.26). Offline on the real classes, nether terrain: 144 -> 80 us per search with vanilla's chunk cache, 105 -> 68 us with Radium's (1.5-1.8x; +32 bytes per search); 6,000 searches identical to vanilla incl. chunk lookups, chunk cache and load tickets.


---

### vanilla_strip_formatting_fast_path

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`StripFormattingMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_text/StripFormattingMixin.java)

**Formatting-code strip without a regex for plain text.** Minecraft removes colour and style codes from a text by running a pattern search over it, even when the text has none. JEI does this for every tooltip line of every item while it builds its search index at world join. A formatting code always starts with the section sign, so a text without one comes back exactly as it went in: the very same text object. Such texts are now returned directly; texts with a section sign still go through the pattern search.

**Idea:** JEIOptimizer (cheaper single-threaded JEI index build), idea text only; the fast path itself is ours

**Measured:** offline on Minecraft's own class, 2,036,620 strings (159,459 item names and tooltip lines from this pack, every single character, random texts with real codes) gave the same result, the same object where the original returns its input; 235 -> 26 ns and 208 -> 0 bytes per call.


---

### vanilla_entity_class_count_layer

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`EntityClassCountStorageMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crittersandcompanions_c2/EntityClassCountStorageMixin.java), [`EntityClassCountSectionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crittersandcompanions_c2/EntityClassCountSectionMixin.java), [`LevelClassCountMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crittersandcompanions_c2/LevelClassCountMixin.java), [`EntityGetterClassCountMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crittersandcompanions_c2/EntityGetterClassCountMixin.java)

**Vanilla: a few entity types are counted where each level keeps its entities.** Needed by crittersandcompanions_red_panda_gate and fdbosses_spawner_presence_gate; it does nothing by itself. Each level keeps a count of red pandas (Critters and Companions) and of boss spawners, Malkuth spawners and Chesed kinetic fields (FD Bosses), updated in the two places where an entity enters or leaves one of the level's entity sections. Searches are not changed by this switch. If something makes a count doubtful (two entities with the same id in one section, or an entity added from another thread), that level's gates run their original searches from then on, with one warning. -Dbons_and_furious.entityClassCountLayer.shadow=true checks every "none" answer by walking the level (for testing).

**Measured:** offline on the game's own entity managers, 24,000 random adds, moves, removals, visibility changes and unloads: every count equal to a full walk of the sections (4.35 million checks), and every duplicate-id or wrong-thread case was caught. Cost: about 5 ns per entity entering or leaving a section, about 50 ns for a counted entity.


---

### vanilla_entity_section_x_overflow

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`EntitySectionXOverflowMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_c2/EntitySectionXOverflowMixin.java)

**Vanilla: entity searches that reach block X 33,554,416 no longer throw.** Minecraft finds entities by reading its entity sections one x column at a time. For the column at block X 33,554,416..33,554,431 (and every 67,108,864 blocks from there, for example -33,554,448..-33,554,433) the end of that read overflows and the game throws "Start element is larger than end element", which crashes the thread that searched. Any entity search whose box touches that column does it, for example a runaway Relics essence or a mod's very large search box. That column is now read up to its last section; every other read is the original one, so every search that worked before gives the same result. Loading and unloading the entities of the chunk at x 2,097,151, z -1 had the same overflow and is fixed the same way.

**Measured:** offline on the transformed class against the original, 90,000 random searches and 40,448 chunk reads: 29,013 searches crashed the original and now return the right sections, all others gave identical results. Ordinary searches cost the same as before (4.7 us, no allocation).


---

### vanilla_cursor_counters

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`Cursor3DCounterMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_c2/Cursor3DCounterMixin.java)

**Vanilla: the cell walker of block collision checks counts instead of dividing.** Collision checks (for example the check for the block an entity stands on, which runs for moving entities every tick) walk the blocks of a small box with a cursor that worked out the x, y and z of every cell from a running number with two integer divisions. For every box it is used with (all three sizes positive, fewer than 2.1 billion cells) the cursor now steps x and carries into y and z: the same cells in the same order with the same values. Any other cursor runs the original code.

**Measured:** offline on the transformed class against the original, 9,000 cursors (including zero, negative, huge and overflowing sizes) gave identical cells, 69.7 million checks. Per cell 4.7 -> 2.8 ns (two runs: 5.7 -> 4.3 ns), no allocation; a collision check of an entity at ground level 907 -> 826 ns.
