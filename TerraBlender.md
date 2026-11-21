# TerraBlender

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Seven controls for **TerraBlender 3.0.1.10** (mod id `terrablender`; four of them also 3.0.1.11), all world-generation controls: the surface rule is picked once per biome, and only the surface rules a chunk uses are built (since 1.0.45 also with C2ME). Since 1.0.45 stacked copies of its surface rules are skipped, and a fix stops level.dat from saving one more copy at every world open; since 1.0.46 its biome searches reuse the distances they already know, and since 1.0.47 a fix skips saved copies of its rules that need a noise no installed mod provides any more. Since 1.0.49 each world generation thread keeps its own table of region answers in front of every layer, so a spot it asked about before is answered without the lock that all generation threads share. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`terrablender_area_thread_memo`](#terrablender_area_thread_memo) | TerraBlender 3.0.1.10 | SERVER | 1.0.49 | opt |
| [`terrablender_climate_search_distance_reuse`](#terrablender_climate_search_distance_reuse) | TerraBlender 3.0.1.10 with Minecraft 1.20.1 | BOTH | 1.0.46 | opt |
| [`terrablender_lazy_namespace_rules`](#terrablender_lazy_namespace_rules) | TerraBlender 3.0.1.10 and 3.0.1.11 | SERVER | 1.0.28 | opt |
| [`terrablender_namespace_rule_memo`](#terrablender_namespace_rule_memo) | TerraBlender 3.0.1.10 | SERVER | 1.0.28 | opt |
| [`terrablender_stacked_layer_dedupe`](#terrablender_stacked_layer_dedupe) | TerraBlender 3.0.1.10 and 3.0.1.11 | SERVER | 1.0.45 | opt |
| [`terrablender_stacked_layer_save`](#terrablender_stacked_layer_save) | TerraBlender 3.0.1.10 and 3.0.1.11 | SERVER | 1.0.45 | fix |
| [`terrablender_stale_layer_guard`](#terrablender_stale_layer_guard) | TerraBlender 3.0.1.10 and 3.0.1.11 | SERVER | 1.0.47 | fix |

---

### terrablender_namespace_rule_memo

**Since:** 1.0.28 · **Target:** TerraBlender 3.0.1.10 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`NamespacedRuleMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrablender/NamespacedRuleMemoMixin.java)

**TerraBlender surface rule picked once per biome.** TerraBlender's surface rule runs for every stone block a chunk's surface pass visits (about 150,000 per 768-high chunk) and each time works out the biome's namespace again: a lambda, two string lookups and an Optional. Its map is fixed for the rule's lifetime and a biome's key never changes, so the rule now keeps the last biome object and the namespace rule picked for it, and picks again only when the biome object changes.

**Measured:** 38.9 -> 13.4 ns per stone block on real classes (5.8 -> 2.0 ms per 768-high chunk); 2,783,033 checks identical.

**Since 1.0.34.** The values this control keeps on a record class are skipped by Gson. Up to 1.0.33 a mod that saves such a record with Gson failed with a `NoSuchMethodException`, because Gson asks a record for an accessor for every field it holds (reported with Dragon Mounts Remastered on Minecraft 1.21.1; no case is confirmed on Forge 1.20.1). Nothing else changes.

**Since 1.0.48.** Lithoform 2.0.0 (alpha8 and later) changes a call inside `NamespacedRule.tryApply`, the method this control replaces, and the two changes cannot be applied together: with 1.0.30 to 1.0.47, world generation stopped at the first new chunk next to it. This control now steps aside whenever Lithoform has that change, with one log line, and Lithoform's version runs. Lithoform 0.45.1 does not have it. On 1.0.30 to 1.0.47, `terrablender_namespace_rule_memo=false` avoids the crash.

---

### terrablender_lazy_namespace_rules

**Since:** 1.0.28 · **Target:** TerraBlender 3.0.1.10 and 3.0.1.11 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`NamespacedSourceDeferMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrablender/NamespacedSourceDeferMixin.java)

**TerraBlender builds only the surface rules a chunk uses.** For every chunk's surface pass TerraBlender builds the full surface rule tree of every namespace it knows (Minecraft plus every mod that registered surface rules), hundreds of objects each, although a chunk normally reaches one or two of them. A namespace made only of rule sources this switch has verified is now built at its first use in the chunk, with the very same call; one with anything else is built up front as before. Since 1.0.45 the verified set includes C2ME's surface-rule changes (before, the switch stood down wherever C2ME was installed, this pack included), Oh The Biomes We've Gone's three rule types, and TerraBlender 3.0.1.11 beside 3.0.1.10.

**Measured:** this pack's live surface rule on real chunks 214.2 -> 33.7 us and 605.1 -> 58.9 KB per chunk (Core Ultra 9 285K, 15 interleaved rounds); 12,683,179 in-game per-block comparisons with C2ME and Oh The Biomes We've Gone, all identical (shadow mode, 512 new chunks); offline 120,756,010 block positions and 22,692,994 rule answers identical.

---

### terrablender_stacked_layer_dedupe

**Since:** 1.0.45 · **Target:** TerraBlender 3.0.1.10 and 3.0.1.11 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`NamespacedSourceLayersMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrablender_layers/NamespacedSourceLayersMixin.java)

**TerraBlender skips stacked copies of its surface rules.** When level.dat keeps TerraBlender's wrapped overworld or nether surface rule (old MCreator biome mods such as Terramity or Under the Moon, Lithostitched surface rule modifiers, inline presets, with no data pack replacing the saved dimension), TerraBlender wraps it again at every world open, so each chunk builds and walks one more full copy of every namespace's rules per open. A namespace entry equal to one in an outer copy is now skipped: it is asked only after the outer copy answered nothing, and would answer nothing again. Only rules this mod has proven pure are compared. Generated blocks and level.dat stay exactly as before.

**Idea:** Collections Of Optimizations, idea text only

**Measured:** surface pass at 10 stacked copies 8,875 -> 3,201 us and 1,350 -> 364 KB per chunk (Core Ultra 9 285K); 62,914,560 block positions and 31,360,681 rule answers identical offline; 2,083,890 in-game rule answers identical on a world stacked four times.

**Known (1.0.47).** Next to VanillaBackport 1.1.7 and newer this control and `terrablender_stacked_layer_save` do not act: VanillaBackport puts its own rules in front of the overworld surface rules each time the world's settings are loaded, so the saved copy no longer sits where these controls look for it, and level.dat still keeps one more copy at every world open (checked on a dedicated server with VanillaBackport 1.2 and 1.1.7.10). Since 1.0.47 `terrablender_stale_layer_guard` keeps such worlds generating when one of those copies needs a noise that is gone.

---

### terrablender_stacked_layer_save

**Since:** 1.0.45 · **Target:** TerraBlender 3.0.1.10 and 3.0.1.11 · **Side:** SERVER · **Kind:** fix

**Mixin:** [`SurfaceRuleManagerLayersMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrablender_layers/SurfaceRuleManagerLayersMixin.java)

**level.dat stops growing at every world open (TerraBlender).** In the worlds described above, level.dat grows by a full copy of every namespace's surface rules each time the world is opened, and world generation gets one copy slower each time (TerraBlender, Terramity and Biomes O' Plenty: 48 KB more per open). Copies equal to the current rules are now dropped before TerraBlender caches its rule, so the world generates from one copy and saves one copy; a world already stacked is repaired at its next save. Generated blocks are identical. With the switch off, stacking resumes from wherever the world is.

**Idea:** Collections Of Optimizations, idea text only

With Collections Of Optimizations (tested 5.1): its option terrablender.dedupeStackedLayers flattens the same repeated layers in getNamespacedRules. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** dedicated server, 3 starts: 1/2/3 copies in level.dat -> 1/1/1, chunk digests identical at every start; a world stacked 3 times kept 1 copy at its next save, chunks identical to the stacked run (Core Ultra 9 285K).

**Known (1.0.47).** Next to VanillaBackport 1.1.7 and newer this control and `terrablender_stacked_layer_dedupe` do not act: VanillaBackport puts its own rules in front of the overworld surface rules each time the world's settings are loaded, so the saved copy no longer sits where these controls look for it, and level.dat still keeps one more copy at every world open (checked on a dedicated server with VanillaBackport 1.2 and 1.1.7.10). Since 1.0.47 `terrablender_stale_layer_guard` keeps such worlds generating when one of those copies needs a noise that is gone.

---

### terrablender_climate_search_distance_reuse

**Since:** 1.0.46 · **Target:** TerraBlender 3.0.1.10 with Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ClimateDistanceTerraBlenderSiteMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_climate_distance/ClimateDistanceTerraBlenderSiteMixin.java)

**TerraBlender's biome searches reuse known distances too.** TerraBlender searches its regions' climate trees from its own code, with the game's own distance function. This switch lets vanilla_climate_search_distance_reuse recognise those searches: it notes the function where TerraBlender creates it and changes nothing else, so the faster search above covers them too (97% of all biome searches in this pack). It does nothing while vanilla_climate_search_distance_reuse is off.

**Idea:** Moonrise, idea text only

**Measured:** In a pack pregen (Core Ultra 9 285K) 12,928,269 of 13,358,836 biome searches came from TerraBlender's two call sites; with both switches on, TerraBlender's merged lookup gives vanilla's biome in 40,000 offline lookups, and its searches take the timing of the switch above.

---

### terrablender_stale_layer_guard

**Since:** 1.0.47 · **Target:** TerraBlender 3.0.1.10 and 3.0.1.11 · **Side:** SERVER · **Kind:** fix

**Mixin:** [`NamespacedSourceStaleGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrablender_stale/NamespacedSourceStaleGuardMixin.java)

**Skip saved TerraBlender rules that need a noise no mod provides any more.** In worlds whose overworld settings are stored in level.dat (see terrablender_stacked_layer_save), TerraBlender keeps an older copy of its surface rules for every time the world was opened, and rebuilds all of them for every new chunk. When a mod whose rules use a noise was removed, or changed to a version without that noise, an old copy asks for a noise that no longer exists and every new chunk of that dimension crashes with "Missing element ResourceKey[minecraft:worldgen/noise / ...]" (for example minecraft:small_patch after going from VanillaBackport 1.2 back to 1.1.7.10). That saved copy's rules for that mod are now skipped, with one warning naming the noise; the current rules and every other saved rule still apply, and the current rules are never skipped. Worlds without such a copy generate exactly as before.

**Idea:** ours

**Measured:** offline on TerraBlender 3.0.1.10 and 3.0.1.11 (Core Ultra 9 285K): saved stacks without such a copy gave the same blocks with and without the switch (6.7 M positions per build); a saved copy that needs minecraft:small_patch failed 16 of 16 chunks without it and generated all of them with it, identical to the same stack without that copy. Dedicated server, VanillaBackport 1.2 for two starts and then 1.1.7.10: 1.0.46 generated no new chunk, 1.0.47 all.

The skipped copy stays in level.dat as it is, so installing the mod version that has the noise again brings its rules back. The crash itself also happens without Bons and Furious: in its stack trace `bons$deferNamespaces` ([`terrablender_lazy_namespace_rules`](#terrablender_lazy_namespace_rules)) and `bons$flattenStackedBase` ([`terrablender_stacked_layer_dedupe`](#terrablender_stacked_layer_dedupe)) only hand the call on. The log line is listed on [[Troubleshooting and log messages]].

---

### terrablender_area_thread_memo

**Since:** 1.0.49 · **Target:** TerraBlender 3.0.1.10 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`AreaThreadMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrablender_area_memo/AreaThreadMemoMixin.java)

**TerraBlender region lookups answered per thread without the lock.** TerraBlender decides which biome region every spot of a new world belongs to through a stack of layers, and every layer answers through a small table behind one lock that all world generation threads share. Each thread now keeps its own table in front of every layer: a spot that thread asked about before is answered from there without the lock, anything else is asked of TerraBlender exactly as before and its answer kept. A layer's answer depends only on the spot and the world seed, so the answers are the same. About 64 KB per world generation thread.

**Idea:** Collections Of Optimizations (terrablender.threadLocalAreaCache), idea text only

With Collections Of Optimizations: COO's terrablender.threadLocalAreaCache makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on TerraBlender's real classes (Ryzen 9 3900X): 2 million lookups on one thread and 3.2 million on 8 threads, every answer equal to a fresh unmodified layer stack; one lookup 21.69 -> 18.00 ns on one thread and 92.83 -> 79.63 ns with 8 threads (11 rounds, interleaved, median).
