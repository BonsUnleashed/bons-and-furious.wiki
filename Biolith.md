# Biolith

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Biolith 1.0.1-beta.1** (mod id `biolith`): once Biolith has built its biome list for a world, biome lookups get it without taking a lock, so world generation threads no longer wait for each other. One is a fix: Biolith gets the server's registries at the start of world setup instead of at its end, so older BCLib builds that ask for biomes in the middle of it no longer make Biolith throw and stop the world from loading. A gameplay fix that ships switched off brings Biolith's biome replacements and sub-biomes back in newly generated chunks of packs where a mod swaps a biome source while the server starts, as MCreator's older overworld-biome template does. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`biolith_biome_entries_lock_free`](#biolith_biome_entries_lock_free) | Biolith 1.0.1-beta.1 | BOTH | 1.0.49 | opt |
| [`biolith_early_registry_capture`](#biolith_early_registry_capture) | Biolith 1.0.1-beta.1 | BOTH | 1.0.49 | fix |
| [`biolith_swapped_source_restamp`](#biolith_swapped_source_restamp) | Biolith 1.0.1-beta.1 | SERVER | 1.0.49 | change |

---

### biolith_biome_entries_lock_free

**Since:** 1.0.49 · **Target:** Biolith 1.0.1-beta.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`BiolithEntriesLockFreeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/biolith_c49/BiolithEntriesLockFreeMixin.java)

**Biolith's biome list is read without its lock.** Biolith takes a lock on the biome source for every single biome lookup to hand out its biome list, and world generation runs those lookups on several threads at once, so the threads wait for each other. Once Biolith has built the list (it does that once per world), it is now handed out without the lock; until then Biolith's own locked code builds it as before. It is the same list object, fully built, so every biome comes out the same.

**Idea:** Collections Of Optimizations (biolith.reuseBiomeEntries), idea text only

With Collections Of Optimizations: COO's biolith.reuseBiomeEntries makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Biolith 1.0.1-beta.1 (Core Ultra 9 285K): eight threads asking at once, before and after the list was built, always got Biolith's one list; a lookup 6.3 -> 3.2 ns on one thread and 358.5 -> 3.4 ns on each of eight.

---

### biolith_early_registry_capture

**Since:** 1.0.49 · **Target:** Biolith 1.0.1-beta.1 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`BiolithEarlyRegistryMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/biolith_c49/BiolithEarlyRegistryMixin.java)

**Biolith gets the registries before BCLib asks for biomes.** Biolith learns the server's registries only at the very end of setting up a world, but BCLib (older builds such as 20.0.7) asks every biome source for its biomes in the middle of that step, Biolith throws and the world does not load. Biolith now gets the same registries at the start of that step; at the end it stores them again exactly as before, so a world that already loaded loads the same way. BCLib 20.0.16 primes Biolith itself; this covers older builds and any other mod that asks that early.

**Idea:** Collections Of Optimizations (biolith.earlyRegistryCapture), idea text only

With Collections Of Optimizations: COO's biolith.earlyRegistryCapture makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline with Biolith 1.0.1-beta.1 and BCLib 20.0.16's hook applied: without the fix Biolith throws when asked before the end of the step (the crash); with it the handover runs first, before BCLib's, and Biolith ends holding the same registries object its own capture stores.

---

### biolith_swapped_source_restamp

**Since:** 1.0.49 · **Target:** Biolith 1.0.1-beta.1 · **Side:** SERVER · **Kind:** change

**Mixin:** [`CreateLevelsRestampMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/biolith_restamp_c49/CreateLevelsRestampMixin.java)

**Biolith: biome placements come back after a mod swapped a biome source.** Biolith learns which dimension a biome source belongs to only when the dimension is built, and places no biome replacement or sub-biome in a source it cannot place. Some mods replace the overworld's biome source while the server starts (MCreator's older overworld-biome template does), after that point, so all of Biolith's placements silently stop in such packs. With the switch on, just before the worlds are created, every dimension whose biome source Biolith still does not know is tagged with that dimension's type through Biolith's own setter; sources Biolith knows stay as they are.

**Gameplay fix** (off by default): in packs where a mod swaps a biome source, Biolith's biome replacements and sub-biomes appear again in newly generated chunks; without such a swap nothing changes.

**Idea:** Collections Of Optimizations (biolith.restampSwappedBiomeSource), idea text only

With Collections Of Optimizations: COO's biolith.restampSwappedBiomeSource makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline with Biolith's own mixins applied (Ryzen 9 3900X): a source swapped in after its dimension was built stays untagged (the bug); over 3,000 random dimension registries (swapped, shared and untouched sources, a dimension type without a name) every swapped source got its dimension's type, every tagged source kept its tag and a second run tagged nothing (33,196 checks, 0 failures); it runs once per server start.

**Ships switched off.** Set the key to `true` to use it.
