# Hostile Neural Networks

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Hostile Neural Networks 5.3.3 (with Placebo 8.6.3 for one control)** (mod id `hostilenetworks`): data model items remember which model each stored id names, instead of parsing the id and asking the model registry again on every question (the loot fabricator every tick, every drawn model every frame, tooltips), and on the client the display mob cache is aged with plain loops and answers cached mobs with two map reads. One is a fix: on a kill, a data model whose id is no longer registered (after a mob mod or datapack model was removed) is skipped instead of throwing an error that kept every model in that deep learner from gaining data. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`hostilenetworks_client_entity_cache_lean`](#hostilenetworks_client_entity_cache_lean) | Hostile Neural Networks 5.3.3 | CLIENT | 1.0.49 | opt |
| [`hostilenetworks_model_holder_memo`](#hostilenetworks_model_holder_memo) | Hostile Neural Networks 5.3.3 (with Placebo 8.6.3) | BOTH | 1.0.49 | opt |
| [`hostilenetworks_unbound_model_kill_fix`](#hostilenetworks_unbound_model_kill_fix) | Hostile Neural Networks 5.3.3 | SERVER | 1.0.49 | fix |

---

### hostilenetworks_model_holder_memo

**Since:** 1.0.49 · **Target:** Hostile Neural Networks 5.3.3 (with Placebo 8.6.3) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`HnnStoredModelMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/hostilenetworks_coo49/HnnStoredModelMixin.java)

**Hostile Neural Networks: data model items find their model without parsing the id again.** Every question about a data model item (the loot fabricator every tick, every drawn model every frame, the deep learner's display, tooltips and recipe viewers) reads the model id stored in the item, builds a new id object from that text and asks Placebo's registry for the model's holder through a new lambda. Placebo keeps exactly one holder per id and never drops it (a datapack reload only empties and refills it), so the holder for a given id text never changes. The switch remembers, per id text, the holder the registry handed out the first time (at most 4,096 ids) and returns that same object; empty or untagged items and malformed ids take the original path, so they behave exactly as before.

**Idea:** Collections Of Optimizations (hostilenetworks.cacheModelHolder), idea text only

With Collections Of Optimizations: COO's hostilenetworks.cacheModelHolder makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Ryzen 9 3900X, Ryzen 9 3900X): 60,000 random lookups between datapack reloads (registered, removed, never registered and malformed ids, one id spelled two ways, untagged and empty items) gave the same holder object or the same exception with the switch on and off, 60,011 checks; shadow mode 14,069 checks, 0 mismatches; a lookup 198.2 -> 71.6 ns and 144 -> 0 bytes.

---

### hostilenetworks_client_entity_cache_lean

**Since:** 1.0.49 · **Target:** Hostile Neural Networks 5.3.3 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`HnnClientEntityCacheMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/hostilenetworks_coo49/HnnClientEntityCacheMixin.java)

**Hostile Neural Networks: lean display entity cache on the client.** The client keeps one display mob per data model type to draw inside data model items. Every client tick it walks that cache through a four-step stream (even when it is empty) to age the mobs by one tick, and every lookup builds a new lambda. The switch ages the same mobs with two plain loops (nothing to do when the cache is empty) and answers a lookup of a mob that is already cached with two map reads; everything else runs as before. The same mobs, the same cache contents, the same tick counts.

**Idea:** Collections Of Optimizations (hostilenetworks.leanEntityCache), idea text only

With Collections Of Optimizations: COO's hostilenetworks.leanEntityCache makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Ryzen 9 3900X, Ryzen 9 3900X): 4,000 random lookups (cached mobs, new types, new levels: real pigs made and loaded by the original path) and the start and end ticks gave the same objects, cache and tick counts with the switch on and off, 8,044 checks; a client tick with 24 cached mobs 352.8 -> 97.5 ns and 624 -> 0 bytes, with an empty cache 69.3 -> 5.3 ns and 272 -> 0 bytes; a cached lookup 7.8 -> 7.4 ns (no allocation either way).

---

### hostilenetworks_unbound_model_kill_fix

**Since:** 1.0.49 · **Target:** Hostile Neural Networks 5.3.3 · **Side:** SERVER · **Kind:** fix

**Mixin:** [`HnnUnboundModelKillMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/hostilenetworks_coo49/HnnUnboundModelKillMixin.java)

**Hostile Neural Networks: a broken data model no longer breaks every kill.** When a player kills something, Hostile Neural Networks adds data to the models in every deep learner the player carries. A missing pair of brackets in its check makes a model whose id is no longer registered (a removed mob mod or datapack model) throw an error out of the death event on every kill, so none of the learner's models gain data. With the switch, such a model is skipped and the learner's other models gain their data; learners without a broken model are handled by the original code, unchanged.

**Idea:** Collections Of Optimizations (hostilenetworks.skipBrokenModelOnKill), idea text only

With Collections Of Optimizations: COO's hostilenetworks.skipBrokenModelOnKill makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Ryzen 9 3900X, Ryzen 9 3900X): 6,000 random learners and kills; the 4,595 learners without a broken model ended identical with the switch on and off; for all 1,405 with one, the original threw "Trying to access unbound value" and the switch gave every other model exactly its intended data, 7,408 checks.
