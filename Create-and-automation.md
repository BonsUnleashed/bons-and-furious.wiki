# Create and automation

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 165-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Thirteen controls added in 1.0.30 for Create 6.0.8 and for storage, pipe and machine mods: Pipez, Storage Drawers, Cucumber, CoFH Core, Immersive Engineering, Slice & Dice and Cooking for Blockheads. Every target is optional. The tested builds are in each section; another build is left untouched with one `WARN` line.

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`cofh_translucent_renderer_memo`](#cofh_translucent_renderer_memo) | CoFH Core 11.0.2 | CLIENT | 1.0.28 | opt |
| [`cookingforblockheads_compat_reload_once`](#cookingforblockheads_compat_reload_once) | Cooking for Blockheads 16.0.15 (Minecraft 1.20.1) | BOTH | 1.0.30 | fix |
| [`create_collision_single_pass`](#create_collision_single_pass) | Create 6.0.8 | BOTH | 1.0.30 | opt |
| [`create_item_helper_empty_slots`](#create_item_helper_empty_slots) | Create 6.0.8 | BOTH | 1.0.30 | opt |
| [`create_mounted_slot_index`](#create_mounted_slot_index) | Create 6.0.8 | BOTH | 1.0.30 | opt |
| [`create_single_pass_extraction`](#create_single_pass_extraction) | Create 6.0.8 | BOTH | 1.0.30 | opt |
| [`cucumber_tile_dispatch_range_first`](#cucumber_tile_dispatch_range_first) | Cucumber 7.0.16 | BOTH | 1.0.28 | opt |
| [`ie_multiblock_sound_replaced`](#ie_multiblock_sound_replaced) | Immersive Engineering 10.2.0-183 | CLIENT | 1.0.30 | fix |
| [`pipez_empty_filter_fast_path`](#pipez_empty_filter_fast_path) | Pipez 1.20.1-1.2.26 | BOTH | 1.0.30 | opt |
| [`pipez_sorted_connections_memo`](#pipez_sorted_connections_memo) | Pipez 1.20.1-1.2.26 | BOTH | 1.0.30 | opt |
| [`sliceanddice_wet_air_gate`](#sliceanddice_wet_air_gate) | Slice & Dice 3.6.0 | BOTH | 1.0.30 | opt |
| [`storagedrawers_count_label_memo`](#storagedrawers_count_label_memo) | Storage Drawers 12.15.1 | CLIENT | 1.0.28 | opt |
| [`storagedrawers_count_sync_holders`](#storagedrawers_count_sync_holders) | Storage Drawers 1.20.1-12.15.1 | BOTH | 1.0.30 | opt |

---

### cucumber_tile_dispatch_range_first

**Since:** 1.0.28 · **Target:** Cucumber 7.0.16 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`TileEntityHelperDispatchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cucumber/TileEntityHelperDispatchMixin.java)

**Cucumber block entity updates built only for someone.** Cucumber sends a block entity's update by first building the packet (its whole saved data: inventory, energy, progress) and then sending it to each player within 64 blocks. Mystical Agriculture's machines do this every tick they run, so an unattended machine wrote its data every tick for nobody. The switch asks Cucumber's own range question first and builds the packet only when someone is in range; the players, their order and the packet are unchanged. Block entities whose class builds its own update packet keep the original order.

**Measured:** 782 ns and 3,664 B -> 3 ns and 0 B per dispatch with nobody in range, on real classes; 117,093 checks identical.


---

### storagedrawers_count_label_memo

**Since:** 1.0.28 · **Target:** Storage Drawers 12.15.1 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`CountFormatterMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/storagedrawers/CountFormatterMixin.java)

**Storage Drawers count labels formatted once per count.** With the Quantify Key, every drawer face in view formats its item count every frame, and every count from 10,000 up goes through String.format ("12.3K", "45M"): a new formatter and float formatting per slot per frame. On the render thread each such call now looks up a table keyed by every input String.format uses (the format, the number and the current locale) and returns the text it produced before; the table holds up to 2,048 labels and is cleared when full. Smaller counts and other threads are formatted as before.

**Measured:** 323 -> 13 ns per label on real classes (100 -> 8 us per frame for 256 labels); 2,520,218 checks identical, locale switches included.


---

### cofh_translucent_renderer_memo

**Since:** 1.0.28 · **Target:** CoFH Core 11.0.2 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`DispatcherRenderersAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cofh/DispatcherRenderersAccessor.java), [`TranslucentRendererLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cofh/TranslucentRendererLookupMixin.java)

**CoFH translucent pass looks up only translucent types.** After the particles of every frame CoFH Core asks the renderer of every client entity, only to keep the few whose renderer is one of CoFH's translucent ones. The entity types with such a renderer (and whether any player renderer is one) are now worked out once per set of renderers, and only entities of those types are asked; the rest are answered "not translucent", as their renderer would. This holds only while the game's renderer lookup is unchanged, so the switch checks after all mods are loaded that no other mod changed it, and otherwise leaves the pass alone (this pack: BadOptimizations, Friends and Foes and Vivecraft change it, so here the switch stays out of the way).

**Measured:** 7.2-12.5 -> 3.7-7.9 ns per entity per frame on real classes (2,000 entities: about 7-9 us per frame); 15,407 checks identical.


---

### create_collision_single_pass

**Since:** 1.0.30 · **Target:** Create 6.0.8 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ContraptionCollisionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_contraptions/ContraptionCollisionMixin.java), [`VoxelShapeAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_contraptions/VoxelShapeAccessor.java)

**Create contraption collision boxes in one pass.** When a contraption or train is assembled, loaded or changes a block, Create builds its collision boxes in the background by joining every block's shape into one shape, block after block, and each join rebuilds everything joined so far: a few hundred blocks take tenths of a second and hundreds of megabytes of garbage. The switch collects the same block shapes and builds the combined shape's boxes in one pass: the same boxes in the same order, to the last bit. Where Minecraft's joining could round or merge nearly equal coordinates, or for shape types it does not know, Create's own joining runs instead.

**Idea:** Create issue #6902 and Create 6.0.9's changelog (1.21.1), backported by Create Optimized Trains; idea text only. This is not Create 6.0.10's later collision change.

**Measured:** a 200-block carriage 31.3 -> 0.22 ms and 13.2 -> 0.11 MB, a 400-block carriage 369 -> 1.3 ms and 108 -> 0.25 MB, 5,000 plain blocks 150 -> 1.5 ms; 10,349 shape lists and 600 real contraptions identical, also with Radium's shape code


---

### create_mounted_slot_index

**Since:** 1.0.30 · **Target:** Create 6.0.8 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`MountedSlotIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_logistics/MountedSlotIndexMixin.java)

**Create contraption storage slot lookup.** Every slot access on a contraption's or train's combined storage (Forge's CombinedInvWrapper inside Create's MountedItemStorageWrapper) first scans the list of mounted chests and vaults to find the one holding that slot. The switch answers from a table built once from the same fixed slot boundaries: the same storage for every slot number, including out-of-range ones; a wrapper class other than Create's two keeps the scan.

**Idea:** Create PR #9706 (1.21.1) and Create Repair, idea text only

**Measured:** slot reads through the wrapper 6.5 -> 5.7 ns (4 storages), 14.7 -> 6.4 ns (40), 26.7 -> 5.9 ns (120); 5.5 million slot answers on 3,000 real wrappers identical, incl. adversarial boundary arrays


---

### create_item_helper_empty_slots

**Since:** 1.0.30 · **Target:** Create 6.0.8 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ItemHelperExtractMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_logistics/ItemHelperExtractMixin.java), [`SidedInvWrapperAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_logistics/SidedInvWrapperAccessor.java), [`CompoundContainerAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_logistics/CompoundContainerAccessor.java)

**Create extraction skips empty slots.** Create's item extraction loop (funnels, chutes, contraption funnels, deployers, the schematicannon) simulates an extraction from every slot of a chest, empty or not, and funnels and chutes repeat it every tick while nothing can be taken. For Forge's and Minecraft's own inventory classes, whose code was checked for this, an empty slot cannot give anything, so it is skipped before that call; every other inventory keeps Create's loop as it is.

**Idea:** Create PR #9706 (1.21.1) and Create Repair, idea text only

**Measured:** an idle poll of an empty chest 887 -> 576 ns, of a chest with 3 stacks 794 -> 296 ns; 60,000 extraction cases on 13 inventory kinds identical (results, contents, predicate and handler call logs)


---

### create_single_pass_extraction

**Since:** 1.0.30 · **Target:** Create 6.0.8 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`InvManipulationExtractMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_logistics/InvManipulationExtractMixin.java), [`FilteringBehaviourAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_logistics/FilteringBehaviourAccessor.java)

**Create funnels extract in one pass.** When a funnel takes items out of an inventory, Create first runs the whole extraction simulated and then again for real. For funnels with no filter or a plain item filter on Forge's and Minecraft's own inventory classes, the simulated pass changes nothing, so the real pass alone gives the same items and leaves the same inventory.

**Idea:** Create PR #9706 (1.21.1) and Create Repair, idea text only

**Measured:** a funnel taking one item from a chest 257 -> 212 ns (item in the first slot), 724 -> 393 ns (last slot); 30,000 funnel extraction cases identical (results, contents, call logs)


---

### ie_multiblock_sound_replaced

**Since:** 1.0.30 · **Target:** Immersive Engineering 10.2.0-183 · **Side:** CLIENT · **Kind:** fix

**Mixins:** [`MultiblockSoundMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ie_sound/MultiblockSoundMixin.java), [`SoundEngineReplacementMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ie_sound/SoundEngineReplacementMixin.java)

**Immersive Engineering machine sounds pile up under earmuffs.** Immersive Engineering's machines (crusher, diesel generator, arc furnace and others) restart their machine sound whenever they think it stopped. With IE's earmuffs on, the earmuffs swap in a muffled copy of the sound, the machine no longer recognises it as its own and starts a new one every tick, 20 per second per machine, until no sound channel is left and other sounds stop playing. The switch lets the machine recognise its muffled copy, so one muffled sound plays, as intended. Sounds that nothing swapped play exactly as before.

**Idea:** Immersive Engineering issue #6378, issue text only

**Measured:** offline, with the earmuffs' real muffled sound: 149 machine sounds after 149 ticks before, 1 after; 2,000 random machine runs behave tick for tick as without earmuffs


---

### pipez_sorted_connections_memo

**Since:** 1.0.30 · **Target:** Pipez 1.20.1-1.2.26 · **Side:** BOTH (pipe logic on the server, incl. the integrated server) · **Kind:** opt

**Mixin:** [`UpgradeTileEntitySortMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/pipez_logistics/UpgradeTileEntitySortMixin.java)

**Pipez pipes stop re-sorting an unchanged pipe network on every transfer.** Every item transfer, every fluid and gas pipe tick and every energy push into a pipe asks for the network's destinations in distribution order, and Pipez sorts the connection list again through a stream each time, although the list only changes when pipes change. Each pipe now keeps the order of its last sorted list and hands out a new copy while the list is the same object with the same entries in the same order and the distribution is the same. The order is the original's: both sorts are stable and use the same distance; random distribution still shuffles as before, and any unusual entry (a missing or modded connection) runs the original. Not in our pack: public value.

**Idea:** our own finding (found while reading Pipez for the Pipez Optimizer idea, idea text only)

**Measured:** public value; not visible in this pack. Offline on the real classes (untransformed classes as the baseline, 11 interleaved rounds, median): 53 -> 12 ns per call with 1 connection, 114-135 -> 37 ns with 4, 490-500 -> 100 ns with 16, and 330-600 -> 48-128 B; 60 random scenarios (29,857 calls incl. list replacements, in-place edits, all distributions, missing levels, null and modded entries) gave the original's lists.


---

### pipez_empty_filter_fast_path

**Since:** 1.0.30 · **Target:** Pipez 1.20.1-1.2.26 · **Side:** BOTH (pipe logic on the server, incl. the integrated server) · **Kind:** opt

**Mixins:** [`ItemPipeTypeFilterMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/pipez_logistics/ItemPipeTypeFilterMixin.java), [`FluidPipeTypeFilterMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/pipez_logistics/FluidPipeTypeFilterMixin.java), [`GasPipeTypeFilterMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/pipez_logistics/GasPipeTypeFilterMixin.java)

**Pipez pipes without filters stop building filter lists for every slot they try.** Item, fluid and gas pipes check their filters for every slot or tank they try for every destination (in round-robin mode for every single item), and the check builds two filtered lists through streams even when no filter is set, which is the usual case. With no filter the check is now answered at once: over an empty filter list the original cannot refuse, so the answer is the same; pipes with filters run the original check. Not in our pack: public value.

**Idea:** our own finding (found while reading Pipez for the Pipez Optimizer idea, idea text only)

**Measured:** public value; not visible in this pack. Offline on the real classes (untransformed classes as the baseline, 11 interleaved rounds, median): item check 133 -> 3.6 ns and 880 -> 0 B per call, fluid check 120 -> 4.9 ns and 816 -> 0 B; 5,803 random checks (empty, missing and filled filter lists of all kinds) answered like the original.


---

### cookingforblockheads_compat_reload_once

**Since:** 1.0.30 · **Target:** Cooking for Blockheads 16.0.15 (Minecraft 1.20.1) · **Side:** BOTH (server data reload; singleplayer shares it) · **Kind:** fix

**Mixins:** [`JsonCompatLoadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cookingforblockheads_c2/JsonCompatLoadMixin.java), [`CookingRegistryAddMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cookingforblockheads_c2/CookingRegistryAddMixin.java), [`KitchenConnectorAddMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cookingforblockheads_c2/KitchenConnectorAddMixin.java)

**Cooking for Blockheads: compat data no longer piles up on every world join and /reload.** Cooking for Blockheads reads its compat files (tools, water and milk items, non-food recipes, oven fuels and recipes, toaster recipes, kitchen connector blocks) with a server reload listener, so they load again at every server start, every singleplayer world joined in one session and every /reload, and every load added all entries again: the lists and the oven and toaster tables grow (a sink offers each water item once per load), and after a data pack edit old and new oven values coexist and table order decides which one is used. Now an entry that repeats one an earlier compat load added is not added again, and a changed oven fuel time, oven result or toaster result replaces the earlier value in place. The first load is exactly as before; duplicates inside one load and everything other mods or Cooking for Blockheads itself register through its API are kept untouched. An entry the files no longer list stays, as before.

**Measured:** offline on the real loader with Cooking for Blockheads' own 16 compat files and one test file: the original grew from 21 entries to 40, 60, 79, 98 and 117 over six loads (the sink offered 13 water items instead of 2); with the switch the first load was identical and every later load left the same objects in place. 600 random load sequences (2,382 loads, changed data, duplicates, API registrations in between) matched a reference model in all 19,056 collection states.


---

### sliceanddice_wet_air_gate

**Since:** 1.0.30 · **Target:** Slice & Dice 3.6.0 · **Side:** BOTH (answers on the server thread) · **Kind:** opt

**Mixins:** [`WetAirRainCheckMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/sliceanddice_c2/WetAirRainCheckMixin.java), [`WetAirExtinguishMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/sliceanddice_c2/WetAirExtinguishMixin.java), [`HashMapPaletteWetAirScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/sliceanddice_c2/HashMapPaletteWetAirScanMixin.java)

**Slice & Dice: the wet-air checks are answered from the chunk's block lists.** Slice & Dice looks for its sprinklers' "wet air" all the time: at every mob on every tick (to put fires out), and above every spot the game asks "is it raining here?", even on dry days (three blocks or more each time). Each look is a chunk lookup and a block read. A 16x16x16 section of a chunk can only hold the blocks on its block list, and a section that holds only air reads as air (wet air counts as air). So when the lists of the sections involved show no wet air, Slice & Dice's answer is already known: no wet air. The check then answers after one chunk lookup. Wherever wet air is listed, Slice & Dice's own check runs, so sprinklers work exactly as before. None of its code is copied. The one internal difference, by design: the original's lookups can add a chunk ticket that lasts one tick; the new lookup adds none. Blocks, mobs, fire, saves and visuals are unchanged; at most a border chunk that lost all its other tickets in the same tick starts unloading one tick earlier.

**Measured:** offline on the real classes, 939,000 checks with identical results and fire handling (every kind of block list, crops, dried-up wet air, refilled lists, unloaded chunks, other threads); the is-it-raining check 58-82 -> 22-34 ns even with the original's chunk lookups all hitting the cache (in game they also miss it and add tickets). Before, about 1% of the server thread in our pack.


---

### storagedrawers_count_sync_holders

**Since:** 1.0.30 · **Target:** Storage Drawers 1.20.1-12.15.1 · **Side:** BOTH (server logic; singleplayer runs it on the integrated server) · **Kind:** opt

**Mixins:** [`DrawerCountSyncMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/storagedrawers_sync_c2/DrawerCountSyncMixin.java), [`CompDrawerCountSyncMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/storagedrawers_sync_c2/CompDrawerCountSyncMixin.java), [`PlayerListCountSyncMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/storagedrawers_sync_c2/PlayerListCountSyncMixin.java)

**Storage Drawers: drawer count updates only to players who can hold the drawer's chunk.** Every change of a drawer's stored amount (a hopper or pipe moving items, every slot of a shift-click deposit) sent a count update to every player of the dimension within 500 blocks, standard and compacting drawers alike. A client that does not hold the drawer's chunk looks the drawer up, finds nothing and drops the update, so each of those sends cost the server a packet hand-off, an encode and the bytes on the wire for nothing. The update now skips players outside the chunk's tracking set (ChunkMap.getPlayers, the set vanilla sends block changes to; mods that show chunks elsewhere, such as SecurityCraft cameras and Valkyrien Skies ships, extend that set). Everyone else gets the same packet in the same order on the same tick: the 500-block distance, the dimension test and other mods' changes to the broadcast are untouched, and every skipped packet is one the client would have discarded. When the drawer's dimension has at most one player (singleplayer included) the update is sent exactly as before, without the check. Without Storage Drawers nothing is applied; with it, every broadcast other than a drawer count update is unchanged.

**Measured:** offline on the real PlayerList.broadcast and ChunkMap.getPlayers in 4,000 random player layouts (both dimensions, view distance 2-32, 778 of them with at most one player in the dimension): the recipients were exactly the original's recipients that hold the chunk, in the same order, and exactly the original's with one player (25,557 checks). Each skipped recipient saves about 0.4 us of encode and send work and 38 bytes on the wire; with 2 players at the drawer and 8 more within 500 blocks a count update took 1.1 us instead of 4.5 us. Singleplayer costs nothing extra (421 vs 418 ns); two players who both hold the chunk pay about 0.1 us per count update.
