# Goety

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Six controls for **Goety 2.5.60.0 (and 2.5.58.4 for five controls)** (mod id `goety`): its soul energy, lichdom and misc data helpers, called from about 140 places, keep each entity's data object instead of walking its capability providers on every call, and an idle necromancer's summon check no longer walks every creature around it to count its servants. On the client, the boss-music check returns at once for every entity but the 14 Goety creatures it plays sounds and music for, the brewing pages of its book share one brew table instead of each building it twice, and the camera-shake and Wight searches skip their walk while no such entity exists. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`goety_boss_music_class_gate`](#goety_boss_music_class_gate) | Goety 2.5.60.0 (also 2.5.58.4) | CLIENT | 1.0.49 | opt |
| [`goety_brew_effects_page_memo`](#goety_brew_effects_page_memo) | Goety 2.5.60.0 (and 2.5.58.4) | CLIENT | 1.0.49 | opt |
| [`goety_capability_handles`](#goety_capability_handles) | Goety 2.5.60.0 | BOTH | 1.0.49 | opt |
| [`goety_shake_scan_presence_gate`](#goety_shake_scan_presence_gate) | Goety 2.5.60.0 (and 2.5.58.4) | CLIENT | 1.0.49 | opt |
| [`goety_summon_goal_scan_after_check`](#goety_summon_goal_scan_after_check) | Goety 2.5.60.0 (and 2.5.58.4) | BOTH | 1.0.49 | opt |
| [`goety_wight_scan_presence_gate`](#goety_wight_scan_presence_gate) | Goety 2.5.60.0 (and 2.5.58.4) | BOTH | 1.0.49 | opt |

---

### goety_boss_music_class_gate

**Since:** 1.0.49 · **Target:** Goety 2.5.60.0 (also 2.5.58.4) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`GoetyBossMusicGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goety_boss_music_gates/GoetyBossMusicGateMixin.java)

**Goety: the per-entity boss-music check returns at once for every entity it cannot act on.** Every client tick Goety runs a check for every living entity: it reads its boss-music option, looks up the entity's Goety data twice (its target), may ask the target's owner and tests an entity-type tag, and acts (summon and attack sounds, boss and pre-boss music) only for 14 of its own creatures (Apostle, Vizier, Wight, Crone and the others). For any other entity the check now returns at its start: everything it did before returning only read values. Goety's creatures, their subclasses and every sound and music start exactly as before.

**Idea:** Collections Of Optimizations (goety.skipBossMusicTargetLookup), idea text only

With Collections Of Optimizations: COO's goety.skipBossMusicTargetLookup makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Goety's own handler bytecode (2.5.60.0 and 2.5.58.4): every call, field write and new object that is not a read sits inside the branch of one of the 14 class tests (60 and 44 such instructions); a skipped call costs 6.9 ns and no memory (Ryzen 9 3900X). The full check it skips reads Goety's per-entity data twice per entity and tick.

---

### goety_capability_handles

**Since:** 1.0.49 · **Target:** Goety 2.5.60.0 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`SEHelperHandlesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/capability_callers/SEHelperHandlesMixin.java), [`LichdomHelperHandlesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/capability_callers/LichdomHelperHandlesMixin.java), [`MiscCapHelperHandlesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/capability_callers/MiscCapHelperHandlesMixin.java)

**Goety's capability helpers reuse each entity's capability data.** Goety reads its soul energy, lichdom and misc data through three helpers called from about 140 places, several times per entity per tick: each call walks all of the entity's capability providers and, for soul energy and lichdom, builds a spare default object it throws away. The data object is now kept in forge_capability_handle_layer's table and handed out again while the entity's capabilities are valid and unchanged, the same object the walk would find. Asking whether a player without allies counts something as an ally now answers "no" at once instead of building two lists.

**Idea:** Collections Of Optimizations (goety.cacheCapabilityOptional, goety.skipCapabilityFallback, goety.fastEmptyAllyCheck), idea text only

With Collections Of Optimizations: COO's goety.skipCapabilityFallback makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which. With Collections Of Optimizations: COO's MixinSEHelper makes the same change; whenever COO's own mixin plugin applies it this switch steps aside, otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** the three helpers 44.77 -> 5.00 ns and 144 -> 0 bytes per round of calls, a player without allies asked about an ally 105.84 -> 7.84 ns and 312 -> 0 bytes (Core Ultra 9 285K, 25 other providers per entity); 75,755 helper asks and 17,854 ally asks identical, 63,239 shadow checks without a mismatch.

---

### goety_brew_effects_page_memo

**Since:** 1.0.49 · **Target:** Goety 2.5.60.0 (and 2.5.58.4) · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`GoetyBrewPageMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goety_brew_coo49/GoetyBrewPageMemoMixin.java), [`GbNamedContentsAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goety_brew_coo49/GbNamedContentsAccessor.java)

**Goety: the brewing book pages share one brew table.** Every brewing page of Goety's book builds Goety's whole brew table twice, once to find its brew and once for its catalyst or sacrifice: about a hundred brew registrations from the brew config and a walk over every registered item and creature type, a few hundred times per book build (resource reloads, joining a world). The pages now share one table, built again only when a brew config value, the order of the item or creature registries (an id remap) or the goety:villagers creature tag has changed; the pages only read it. Exact variant: the pages share one table and its brew and item objects instead of each building its own; every page shows the same text, items and creatures.

**Idea:** Collections Of Optimizations (goety.cacheBrewEffects), idea text only

With Collections Of Optimizations: COO's goety.cacheBrewEffects makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real page processors and Goety's real brew table with Patchouli 84.1 (Core Ultra 9 285K): 60 trials with brew config changes, id remaps and tag rebinds with and without their event: every variable of every page (both processors, every brew id, description ids, unknown ids) equal to the shipped processors' (5,235 checks, 0 failures) and the kept table equal to a new one field by field after every change; shadow mode 3,615 comparisons, 0 mismatches; a 200-page book build against the jar's page processors as shipped (9 rounds, interleaved, median): with 40,000 registered items 166.6 ms -> 2.5 ms (per page 832.8 us and 78 KB -> 12.3 us and 6 KB), with the game's own items 15.8 -> 4.2 ms; a table built again after a change (tags reloaded or a brew config value changed), at the page's call against the shipped new table (11 rounds): 35.9 -> 36.4 us and 36.1 -> 36.5 us with the game's items, 371.6 -> 371.9 us and 385.4 -> 387.2 us with 40,000.

---

### goety_shake_scan_presence_gate

**Since:** 1.0.49 · **Target:** Goety 2.5.60.0 (and 2.5.58.4) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`GoetyShakeGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goety_coo49/GoetyShakeGateMixin.java)

**Goety: the camera shake check skips its search while no shake exists.** On every frame Goety searches the entities within 20 blocks of the camera for its camera shake entities (which some of its attacks and effects spawn) to shake the view. vanilla_entity_class_count_layer now counts those entities while Goety is installed; while the world holds none, the search leaves out its walk over the entities (see vanilla_entity_walk_skip) and finds nothing, as it would have found nothing. With one anywhere in the world the search runs in full.

**Idea:** Collections Of Optimizations (goety.cacheShakeScan), idea text only

With Collections Of Optimizations: COO's goety.cacheShakeScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class-count layer and the game's own client level (Ryzen 9 3900X): 160 random worlds with shake entities (and subclasses of them) absent, far away or near, part entities and pigs: every search the same list (identity and order) and profiler count, the walk left out exactly in the 408 searches of a world holding none (part of 11,849 checks, 0 failures); shadow mode, 0 mismatches; per search with 300 pigs around and no shake entity 615.9 ns and 496 B -> 107.2 ns and 216 B (15 rounds, interleaved, median); with one elsewhere in the world (the search runs in full) against the shipped call (Core Ultra 9 285K): 279.8 -> 278.8 ns beside 300 pigs, 67.8 -> 68.8 ns beside 10 (the shipped call timed again: 284.8 and 68.0 ns).

---

### goety_wight_scan_presence_gate

**Since:** 1.0.49 · **Target:** Goety 2.5.60.0 (and 2.5.58.4) · **Side:** BOTH (Goety searches on the client) · **Kind:** opt

**Mixin:** [`GoetyWightGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goety_coo49/GoetyWightGateMixin.java)

**Goety: the Wight search skips its walk while no Wight exists.** Goety looks for a Wight within 64 blocks of the player on the client every tick and every frame (its fog, its dread overlay and its client tick), searching every creature in that box each time. vanilla_entity_class_count_layer now counts Wights while Goety is installed; while a world holds none, the search leaves out its walk over the creatures (see vanilla_entity_walk_skip) and finds nothing, as it would have found nothing. With a Wight anywhere in that world the search runs in full.

**Idea:** Collections Of Optimizations (goety.cacheFogWightScan), idea text only

With Collections Of Optimizations: COO's goety.cacheFogWightScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class-count layer and the game's own client and server levels (Ryzen 9 3900X): 160 random worlds with Wights (and subclasses of them) absent, far away or near, part entities and pigs: every search the same list (identity and order) and profiler count, the walk left out exactly in the 888 searches of a world holding none (11,849 checks with the shake searches, 0 failures); shadow mode 320 comparisons with the shake searches, 0 mismatches; per search with 300 pigs around and no Wight 1,992.1 ns and 1,448 B -> 89.4 ns and 224 B (15 rounds, interleaved, median); with a Wight elsewhere in the world (the search runs in full) against the shipped call (Core Ultra 9 285K): 1,250.7 -> 1,258.6 ns beside 300 pigs, 162.6 -> 162.7 ns beside 10 (the shipped call timed again: 1,270.1 and 160.7 ns).

---

### goety_summon_goal_scan_after_check

**Since:** 1.0.49 · **Target:** Goety 2.5.60.0 (and 2.5.58.4) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`GoetySummonScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goety_summon_coo49/GoetySummonScanMixin.java)

**Goety: an idle necromancer's summon check skips its servant count.** Goety's necromancers (and the Cairn, Mossy, Wither and Drowned kinds) ask on every AI check whether to summon servants. They first count every living servant of theirs within 64 blocks (16 up and down), walking every creature around them, and only then ask the rest of the test (a living target within 12 blocks, no spell being cast, no cooldown), which answers no whenever the necromancer is idle. With the switch the rest of the test is asked first, once, and its answer is used where the goal asks it; when it answers no, the count still runs (the level's own hooks and counters see it) but leaves out its walk over the creatures (see vanilla_entity_walk_skip), and the check answers no as before. When it answers yes the count runs as before.

**Idea:** Collections Of Optimizations (goetycataclysm.leanNecromancerSummonCheck, here for Goety's own necromancers), idea text only

**Measured:** offline on the real goals and Goety's own necromancer classes on the game's own level (Core Ultra 9 285K): the code of all five goals and of Goety 2.5.58.4's checked, every owner lookup and alive check of the Goety mods only reading; 400 random states per goal (targets near, far, dead or none, casting, cooldowns, owned and stray servants): the same answers as an independent model and as the original, the same profiler counts, the walk left out exactly when the rest of the test answers no, that rest asked as often as by the original (16,861 checks for all six goals, 0 failures); against the shipped goal (three copies each, Ryzen 9 3900X, 9 rounds, interleaved, median): an idle necromancer among 300 creatures 6,606.4 -> 37.1 ns per check, among 10 693.6 -> 37.2 ns; with a target close by (everything runs) 6,549.5 -> 6,494.8 ns and 710.3 -> 714.1 ns.
