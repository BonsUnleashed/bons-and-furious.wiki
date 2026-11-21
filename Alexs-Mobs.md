# Alex's Mobs

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Seven controls for **Alex's Mobs 1.22.9** (mod id `alexsmobs`). Two were added in 1.0.30: the nearest partner is found without sorting the whole list, and the crows' pumpkin search is answered from the chunk's block lists where nothing can be found. Since 1.0.36 its 3D items reuse one item renderer each on the client. Since 1.0.49 creepers skip their search for snow leopards, or for tigers, while the level holds none, spiders skip their fly search while it holds no fly, and wild crows skip the block reads of their crop search in sections that cannot hold crow food. Also since 1.0.49, a fix lets closed worlds go: Alex's Mobs kept every world opened and closed in a session, with its chunks and entities, in memory until the game quit. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`alexsmobs_creeper_avoid_presence_gate`](#alexsmobs_creeper_avoid_presence_gate) | Alex's Mobs 1.22.9 | BOTH | 1.0.49 | opt |
| [`alexsmobs_crow_crop_scan_palette_check`](#alexsmobs_crow_crop_scan_palette_check) | Alex's Mobs 1.22.9 | BOTH | 1.0.49 | opt |
| [`alexsmobs_crow_scan_palette_check`](#alexsmobs_crow_scan_palette_check) | Alex's Mobs 1.22.9 | BOTH | 1.0.30 | opt |
| [`alexsmobs_item_renderer_reuse`](#alexsmobs_item_renderer_reuse) | Alex's Mobs 1.22.9 | CLIENT | 1.0.36 | opt |
| [`alexsmobs_partner_min_scan`](#alexsmobs_partner_min_scan) | Alex's Mobs 1.22.9 | BOTH | 1.0.30 | opt |
| [`alexsmobs_release_level_maps`](#alexsmobs_release_level_maps) | Alex's Mobs 1.22.9 | BOTH | 1.0.49 | fix |
| [`alexsmobs_spider_fly_presence_gate`](#alexsmobs_spider_fly_presence_gate) | Alex's Mobs 1.22.9 | BOTH | 1.0.49 | opt |

---

### alexsmobs_partner_min_scan

**Since:** 1.0.30 · **Target:** Alex's Mobs 1.22.9 · **Side:** BOTH (acts where mob AI runs) · **Kind:** opt

**Mixin:** [`PartnerSortMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexsmobs_search/PartnerSortMixin.java)

**Alex's Mobs finds the nearest partner without sorting.** Devil's Hole pupfish looking for a chase partner, fed triops looking for a mate and catfish looking for food sort every candidate nearby by distance and then take only the first. The switch finds that same first candidate in one pass: the nearest one, and among equally near ones the same one as before.

**Idea:** Alex's Mobs: Tweaks, idea text only

**Measured:** a search among 30 candidates 1,325 -> 304 ns, among 300 16.2 -> 2.6 us; 30,000 searches identical (choice, partner links, random draws). Public value for big fish and triops farms; not visible in this pack

---

### alexsmobs_crow_scan_palette_check

**Since:** 1.0.30 · **Target:** Alex's Mobs 1.22.9 · **Side:** BOTH (the goal runs on the server) · **Kind:** opt

**Mixins:** [`CrowAvoidPumpkinsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexsmobs_c2/CrowAvoidPumpkinsMixin.java), [`ServerChunkCacheHolderAccess`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexsmobs_c2/ServerChunkCacheHolderAccess.java)

**Alex's Mobs: crows' pumpkin search is answered from the chunk's block lists where nothing can be found.** Every few seconds each wild crow looks for something it fears (pumpkins and the like) in a 39 x 11 x 39 box around it: 16,731 block reads, usually to find nothing. A 16x16x16 section of a chunk can only hold the blocks on its block list, so when no list in the box shows a feared block (and every chunk there is already fully loaded), the answer is known: nothing. The search then makes only the chunk lookups the reads would have made, in the same order, so chunk loading and bookkeeping stay exactly as before, and skips the block reads (consecutive lookups of the same chunk are made once, so the profiler's "getChunk" counter, counted only while /debug or /perf runs, shows fewer lookups; cache misses and tickets are unchanged). Anywhere a feared block could be, Alex's Mobs' own search runs. The crows' crop search is left alone (it uses vanilla's search, which another switch covers). With Collections Of Optimizations: COO's alexsmobs.crowScanPrecheck makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Alex's Mobs' own class, 20,000 searches (loaded and unloaded chunks, pumpkins near and far, old block-list entries, datapack tags) gave the same results, destinations and chunk bookkeeping; a search over open ground took half the time offline, where the chunk lookups dominate; in game the reads it skips cost more.

---

### alexsmobs_item_renderer_reuse

**Since:** 1.0.36 · **Target:** Alex's Mobs 1.22.9 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`AlexsMobsRendererMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/item_renderers/AlexsMobsRendererMixin.java), [`AlexsMobsStackRendererMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/item_renderers/AlexsMobsStackRendererMixin.java)

**Alex's Mobs item renderer reuse.** Every draw of an Alex's Mobs item with a 3D model built a new item renderer with seven dummy block entities. One renderer per item is now kept and reused on the render thread and dropped at every resource reload; its cache of display mobs (empty in a new renderer) is cleared before each reuse, so mob items still make their display mob per draw as before. Same draw calls and pixels.

**Idea:** Collections Of Optimizations (cataclysm.shareItemRenderer), idea text only, widened to other mods

**Measured:** per draw 240 ns and 1,480 B -> 43 ns and 16 B before capability listeners; 0 state differences (Core Ultra 9 285K).

**Fixed in 1.0.49.** The reused renderers kept the last world's client level in memory after you left it. They are now reset when the client level unloads.

---

### alexsmobs_creeper_avoid_presence_gate

**Since:** 1.0.49 · **Target:** Alex's Mobs 1.22.9 · **Side:** BOTH (where mob AI runs) · **Kind:** opt

**Mixin:** [`AlexsMobsCreeperAvoidVouchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goal_presence_gates/AlexsMobsCreeperAvoidVouchMixin.java)

**Alex's Mobs: creepers stop searching for snow leopards and tigers while none exist.** Alex's Mobs gives every creeper two goals that flee from snow leopards and tigers; each searches around the creeper every other tick. This switch marks those two goals for vanilla_goal_class_presence_gate: while the creeper's level holds no snow leopard (or no tiger), that goal's search leaves out its entity walk. Creepers flee exactly as before.

**Idea:** Collections Of Optimizations (alexsmobs.skipCreeperAvoidGoals), idea text only

With Collections Of Optimizations: COO's alexsmobs.skipCreeperAvoidGoals makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 247 -> 51 ns and 249 -> 168 bytes per goal check with 300 mobs around (Core Ultra 9 285K); the goals and their priorities stay as Alex's Mobs adds them (only the two constructor calls are wrapped).

---

### alexsmobs_spider_fly_presence_gate

**Since:** 1.0.49 · **Target:** Alex's Mobs 1.22.9 · **Side:** BOTH (where mob AI runs) · **Kind:** opt

**Mixin:** [`AlexsMobsSpiderFlyVouchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goal_presence_gates/AlexsMobsSpiderFlyVouchMixin.java)

**Alex's Mobs: spiders stop searching for flies while no fly exists.** Alex's Mobs gives every spider a goal that hunts its flies and searches for one on every goal check (no random interval). This switch marks that goal for vanilla_goal_class_presence_gate: while the spider's level holds no fly, the search leaves out its entity walk. Spiders hunt flies exactly as before.

**Idea:** Collections Of Optimizations (alexsmobs.spiderFlyScanInterval), idea text only

With Collections Of Optimizations: COO's alexsmobs.spiderFlyScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 413 -> 63 ns and 343 -> 136 bytes per search with 300 mobs around (Core Ultra 9 285K).

---

### alexsmobs_release_level_maps

**Since:** 1.0.49 · **Target:** Alex's Mobs 1.22.9 · **Side:** BOTH (the maps fill on the server) · **Kind:** fix

**Mixins:** [`AMWorldDataReleaseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexsmobs_coo49/AMWorldDataReleaseMixin.java), [`ServerEventsWhaleReleaseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexsmobs_coo49/ServerEventsWhaleReleaseMixin.java)

**Alex's Mobs: closed worlds are let go.** Alex's Mobs keeps two lists keyed by world (its world data and its beached-whale spawners) and never removes a world from them, so every world opened and closed in one game session (with its chunks and entities) stays in memory until the game quits. When a world unloads, the switch removes it from both lists; a world that is opened again gets a new entry from Alex's Mobs' own code, as on first use. Nothing else changes; next to a mod that already clears them (AllTheLeaks) the removal simply finds nothing. None of Alex's Mobs' code is copied.

**Idea:** Collections Of Optimizations (alexsmobs.releaseLevelMaps), idea text only

**Measured:** offline on the real classes: with the switch off an unloaded world stays in both lists and is never freed (the leak); with it on the unloaded world leaves both lists and is freed; other worlds keep their entries; a second unload is harmless.

---

### alexsmobs_crow_crop_scan_palette_check

**Since:** 1.0.49 · **Target:** Alex's Mobs 1.22.9 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`CrowCropSearchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexsmobs_crow_c49/CrowCropSearchMixin.java)

**Alex's Mobs: crows look for crops only where crops can be.** Every 10 to 20 seconds each wild crow looks for crops to steal: it checks 67,473 positions around it (17 layers of 63 x 63), reading the block at each one. The switch walks the same positions in the same order and makes the same chunk lookups, but skips reading blocks in chunk sections that cannot hold any crow food (a section's palette lists every block it can hold); where a section may hold food it reads exactly as before. The crow finds the same crop, or none, and no chunk is loaded or kept loaded differently.

**Idea:** Collections Of Optimizations (alexsmobs.crowScanPrecheck), idea text only

With Collections Of Optimizations: COO's alexsmobs.crowScanPrecheck makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes: 8,000 random searches (crops near, far, absent, restricted crows, crows at the top and bottom of the world, unloaded chunks) find the same crop at the same position with the same chunk lookups (40,008 checks, 0 failures, Ryzen 9 3900X); one search over open ground 1,078.9 -> 555.9 us, near a wheat field 66.4 -> 45.3 us (Core Ultra 9 285K; 10 rounds, interleaved, median).
